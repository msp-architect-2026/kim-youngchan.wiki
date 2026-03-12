# FastAPI 앱 개발

## 프로젝트 구조
```
kim-youngchan/
├── .gitlab-ci.yml              # 단일 루트 CI/CD 파이프라인
├── dropx-chart/                # Helm 차트 (GitOps 소스)
│   ├── values.yaml
│   └── templates/
├── auth-service/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       ├── main.py
│       ├── api/
│       ├── core/
│       ├── models/
│       └── schemas/
├── product-service/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       ├── main.py
│       ├── start.sh
│       ├── api/
│       ├── core/
│       ├── models/
│       └── schemas/
├── order-service/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       ├── main.py
│       ├── metrics.py
│       ├── api/
│       ├── core/
│       ├── models/
│       └── schemas/
└── frontend-service/
    ├── Dockerfile
    └── nginx/
```

---

## 공통 설계 원칙

모든 서비스는 아래 원칙을 공통으로 따른다:

- **FastAPI** 기반 비동기 REST API
- **Pydantic v2** 기반 요청/응답 스키마 검증
- **SQLAlchemy 2.0 async** + **aiomysql** 비동기 DB 접근
- **redis.asyncio** 비동기 Redis 접근
- **python-jose** JWT 인증 (HS256)
- **Prometheus** 메트릭 포트 8001 별도 서빙
- **비루트 사용자(appuser, UID 1000)** 컨테이너 실행

---

## Auth Service

### 의존성
```
fastapi==0.111.0
uvicorn[standard]==0.30.1
aiomysql==0.2.0
redis[asyncio]==5.0.6
passlib[bcrypt]==1.7.4
python-jose[cryptography]==3.3.0
pydantic[email]==2.7.2
pydantic-settings==2.3.1
prometheus-client==0.20.0
python-multipart==0.0.9
sqlalchemy==2.0.30
bcrypt==4.0.1
```

### 핵심 구현

**JWT 발급**:
```python
# python-jose HS256
# JTI 포함 (로그아웃 블랙리스트 추적)
# TTL: 43200분 (30일)
payload = {
    "sub": str(user.id),
    "jti": str(uuid.uuid4()),
    "exp": datetime.utcnow() + timedelta(minutes=settings.access_token_expire_minutes)
}
token = jwt.encode(payload, settings.secret_key, algorithm="HS256")
```

**로그아웃 블랙리스트**:
```python
# JTI 기반 Redis 블랙리스트
# TTL = 토큰 잔여 만료시간
jti = payload.get("jti")
ttl = exp - datetime.utcnow()
await redis.setex(f"blacklist:{jti}", int(ttl.total_seconds()), "1")
```

**비밀번호 해시**:
```python
# passlib bcrypt (rounds=12)
from passlib.context import CryptContext
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
password_hash = pwd_context.hash(plain_password)
```

**Prometheus 메트릭**:
```python
# 포트 8000: FastAPI API
# 포트 8001: Prometheus metrics
# uvicorn 듀얼 포트 실행
CMD uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4 &
    uvicorn app.metrics:metrics_app --host 0.0.0.0 --port 8001 --workers 1
```

---

## Product Service

### 의존성
```
fastapi==0.109.0
uvicorn[standard]==0.27.0
hypercorn==0.16.0
pydantic==2.5.3
pydantic-settings==2.1.0
sqlalchemy==2.0.25
aiomysql==0.2.0
pymysql==1.1.0
redis==5.0.1
hiredis==2.3.2
prometheus-client==0.19.0
cryptography==41.0.7
```

### 핵심 구현

**캐시 우선 조회 (Cache-First)**:
```python
# sneakers:list:active → Redis HIT → 반환
# MISS → MySQL 조회 → Redis 캐시 저장(TTL 300s)
cache_key = RedisKeyBuilder.sneaker_list_key()
cached = await self.redis.get(cache_key)
if cached:
    return json.loads(cached)

result = await self.db.execute(query)
await self.redis.setex(cache_key, 300, json.dumps(data))
```

**상세 조회 캐시**:
```python
# sneaker:detail:{id} → Redis HIT → 반환
# MISS → MySQL + Redis stock 조회 → 캐시 저장
cache_key = RedisKeyBuilder.sneaker_detail_key(sneaker_id)
```

**Circuit Breaker**:
```python
# Redis 장애 시 DB fallback
try:
    cached = await self.redis.get(cache_key)
except (RedisError, ConnectionError, TimeoutError):
    pass  # DB fallback
```

**듀얼 포트 서빙 (start.sh)**:
```bash
#!/bin/bash
set -e
# 메트릭 서버 8001 (hypercorn, background)
python3 -c "
import asyncio
from hypercorn.asyncio import serve
from hypercorn.config import Config
from app.main import metrics_app
async def run_metrics():
    config = Config()
    config.bind = ['0.0.0.0:8001']
    await serve(metrics_app, config)
asyncio.run(run_metrics())
" &
sleep 2
# API 서버 8000 (uvicorn, foreground)
exec uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

---

## Order Service

### 의존성
```
fastapi==0.109.0
uvicorn[standard]==0.27.0
pydantic==2.5.3
pydantic-settings==2.1.0
python-jose[cryptography]==3.3.0
aiomysql==0.2.0
redis[hiredis]==5.0.1
sqlalchemy==2.0.25
prometheus-client==0.19.0
python-multipart==0.0.6
python-dotenv==1.0.0
```

### 핵심 구현

**재고 선점 (Lua Script)**:
```python
STOCK_DECR_SCRIPT = """
local key   = KEYS[1]
local stock = redis.call('GET', key)
if stock == false then return -2 end
stock = tonumber(stock)
if stock <= 0 then return -1 end
redis.call('DECRBY', key, 1)
return stock - 1
"""

result = await redis.eval(STOCK_DECR_SCRIPT, 1, stock_key)
```

**중복 주문 방지 (SET NX)**:
```python
lock_key = f"order_lock:{user_id}:{sneaker_id}"
locked = await redis.set(lock_key, "1", nx=True, ex=300)
if not locked:
    raise HTTPException(status_code=409, detail="already ordered")
```

**JWT 검증 미들웨어**:
```python
# python-jose HS256 검증
# Redis blacklist:{jti} 확인
payload = jwt.decode(token, settings.secret_key, algorithms=["HS256"])
jti = payload.get("jti")
if await redis.get(f"blacklist:{jti}"):
    raise HTTPException(status_code=401, detail="logged out token")
```

**사이즈 정규화**:
```python
# "265.0" → 265 통일 처리
size = int(float(size))
```

---

## 공통 설정 관리

모든 서비스는 `pydantic-settings`로 환경변수를 관리한다.
`.env` 파일은 커밋하지 않으며 K8s ConfigMap/Secret으로 주입된다.
```python
# app/core/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    mysql_host: str
    mysql_port: int = 3306
    mysql_db: str
    redis_host: str
    redis_port: int = 6379
    secret_key: str
    access_token_expire_minutes: int = 43200

    class Config:
        env_file = ".env"

settings = Settings()
```

K8s ConfigMap 주입:
```yaml
env:
  - name: MYSQL_HOST
    valueFrom:
      configMapKeyRef:
        name: dropx-config
        key: MYSQL_HOST
  - name: SECRET_KEY
    valueFrom:
      secretKeyRef:
        name: dropx-secret
        key: SECRET_KEY
```