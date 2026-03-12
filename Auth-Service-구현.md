# Auth Service 구현

## 디렉토리 구조
```
auth-service/
├── Dockerfile
├── requirements.txt
└── app/
    ├── main.py          # FastAPI 앱, Prometheus 미들웨어, 메트릭 서버
    ├── api/
    │   └── auth.py      # 라우터 (signup, login, me, logout)
    ├── core/
    │   ├── config.py    # pydantic-settings 환경변수
    │   ├── database.py  # MySQL pool, Redis client, lifespan
    │   ├── dependencies.py  # JWT 검증, get_current_user
    │   └── security.py  # bcrypt, JWT 생성/검증
    ├── models/
    │   └── user.py      # SQLAlchemy ORM (스키마 문서화용)
    └── schemas/
        └── auth.py      # Pydantic 요청/응답 모델
```

---

## main.py

**핵심 구성**:
- FastAPI 앱 생성 (production 환경에서 docs 비활성화)
- Prometheus 격리 레지스트리 (`CollectorRegistry`)
- HTTP 미들웨어로 요청 수/지연 자동 수집
- lifespan으로 MySQL pool, Redis client 초기화/종료
- 포트 8001에 metrics_app 별도 서빙 (`_serve_metrics` 태스크)
```python
# Prometheus 격리 레지스트리
REGISTRY = CollectorRegistry(auto_describe=True)

http_requests_total = Counter(
    "http_requests_total", "Total HTTP requests",
    ["method", "endpoint", "status_code"],
    registry=REGISTRY,
)

http_request_duration_seconds = Histogram(
    "http_request_duration_seconds", "HTTP request latency",
    ["method", "endpoint"],
    buckets=(0.005, 0.01, 0.025, 0.05, 0.1, 0.2, 0.5, 1.0, 2.5),
    registry=REGISTRY,
)

metrics_app = make_asgi_app(registry=REGISTRY)
```

**Health Check 엔드포인트**:

| 경로 | 용도 | 검사 항목 |
|------|------|-----------|
| `GET /health/live` | livenessProbe | 프로세스 생존 여부 |
| `GET /health/ready` | readinessProbe | MySQL + Redis 연결 |
```python
@app.get("/health/ready")
async def readiness():
    # MySQL SELECT 1 + Redis PING 동시 검사
    # 하나라도 실패 시 503 반환
```

---

## core/config.py
```python
class Settings(BaseSettings):
    # JWT
    jwt_secret_key: str = "CHANGE_ME_IN_PRODUCTION_USE_256BIT_SECRET"
    jwt_algorithm: str = "HS256"
    access_token_expire_minutes: int = 43200  # 30일

    # MySQL
    mysql_host: str = "mysql"
    mysql_port: int = 3306
    mysql_user: str = "dropx"
    mysql_password: str = "dropx_pass"
    mysql_db: str = "dropx"
    mysql_pool_minsize: int = 5
    mysql_pool_maxsize: int = 20

    # Redis
    redis_host: str = "redis"
    redis_port: int = 6379
    redis_db: int = 0

    # App
    app_env: str = "production"
    metrics_port: int = 8001
```

`@lru_cache` 로 싱글톤 인스턴스 유지.

---

## core/database.py

**MySQL 커넥션 풀**:
```python
_mysql_pool = await aiomysql.create_pool(
    host=settings.mysql_host,
    minsize=5,
    maxsize=20,
    autocommit=False,
    charset="utf8mb4",
    connect_timeout=5,
)
```

**Redis 클라이언트**:
```python
_redis_client = aioredis.Redis(
    host=settings.redis_host,
    decode_responses=True,
    max_connections=100,
    socket_connect_timeout=3,
    retry_on_timeout=True,
)
```

**스키마 자동 생성**:
- 앱 시작 시 `_ensure_schema()` 실행
- `users` 테이블 없으면 `CREATE TABLE IF NOT EXISTS` 자동 실행

---

## core/security.py
```python
# bcrypt 해시 (passlib)
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(plain: str) -> str:
    return pwd_context.hash(plain)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

# JWT 생성 (python-jose HS256)
def create_access_token(user_id: int, role: str) -> tuple[str, str, int]:
    now = int(time.time())
    exp = now + settings.access_token_expire_minutes * 60
    jti = str(uuid.uuid4())  # 블랙리스트 추적용 고유 ID

    payload = {
        "sub": str(user_id),
        "role": role,
        "jti": jti,
        "iat": now,
        "exp": exp,
    }
    token = jwt.encode(payload, settings.jwt_secret_key, algorithm="HS256")
    return token, jti, exp
```

---

## core/dependencies.py (JWT 미들웨어)
```python
async def get_current_user(credentials, redis, pool) -> dict:
    # 1. python-jose 서명/만료 검증
    payload = decode_token(token)

    # 2. Redis 블랙리스트 O(1) 확인
    jti = payload.get("jti", "")
    if await redis.exists(f"blacklist:{jti}"):
        raise HTTPException(401, "Token has been revoked")

    # 3. DB에서 유저 조회
    user = await cursor.fetchone()

    # 내부 전용 필드 추가 (logout에서 사용)
    user["_token"] = token
    user["_payload"] = payload
    return user
```

---

## models/user.py

SQLAlchemy ORM 모델 — 런타임은 aiomysql raw query 사용,
이 모델은 스키마 문서화 및 Alembic 마이그레이션 기준으로 활용:
```python
class User(Base):
    __tablename__ = "users"

    id: Mapped[int]           # BIGINT PK
    email: Mapped[str]        # VARCHAR(255) UNIQUE
    password_hash: Mapped[str] # VARCHAR(255)
    name: Mapped[str]          # VARCHAR(100)
    role: Mapped[UserRole]     # ENUM('USER','ADMIN')
    created_at: Mapped[datetime]
```

---

## schemas/auth.py
```python
class SignupRequest(BaseModel):
    email: EmailStr
    password: str   # 8자 이상 검증
    name: str

class LoginRequest(BaseModel):
    email: EmailStr
    password: str

class TokenResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"
    expires_in: int  # 잔여 초

class UserResponse(BaseModel):
    id: int
    email: str
    name: str
    role: str
    created_at: datetime

class MessageResponse(BaseModel):
    message: str
```