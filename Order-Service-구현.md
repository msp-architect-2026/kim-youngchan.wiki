# Order Service 구현

## 디렉토리 구조
```
order-service/
├── Dockerfile
├── requirements.txt
└── app/
    ├── main.py              # FastAPI 앱, lifespan, CORS
    ├── metrics.py           # MetricsMiddleware, Prometheus Counter
    ├── api/
    │   ├── order.py         # reserve, confirm, GET /orders
    │   └── admin.py         # kill-pod, metrics, admin orders
    ├── core/
    │   ├── auth.py          # JWT 검증, CurrentUser, AdminAuth
    │   ├── config.py        # pydantic-settings
    │   ├── database.py      # aiomysql 커넥션 풀
    │   ├── dependencies.py  # DBConnection, RedisClient Annotated
    │   └── redis_client.py  # RedisClient 클래스, Lua Script 로딩
    ├── db/
    │   └── queries.py       # SQL 쿼리 상수
    ├── jobs/
    │   └── consistency_check.py  # 재고 정합성 검증
    ├── models/
    │   └── order.py         # SQLAlchemy Order 모델
    └── schemas/
        └── order.py         # Pydantic 스키마
```

---

## main.py
```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    await db.connect()          # aiomysql 커넥션 풀 초기화
    await redis_client.connect() # Redis 풀 + Lua Script 로딩
    yield
    await db.disconnect()
    await redis_client.disconnect()

app = FastAPI(title="dropx-order-service", lifespan=lifespan)
app.add_middleware(MetricsMiddleware)   # Prometheus 미들웨어
app.add_middleware(CORSMiddleware, allow_origins=["*"])
app.include_router(order_router, prefix="/api")
app.include_router(admin_router, prefix="/api")
```

**Health Check**:

| 경로 | 용도 |
|------|------|
| `GET /health` | livenessProbe + readinessProbe |
| `GET /live` | livenessProbe |
| `GET /ready` | readinessProbe |

---

## core/config.py
```python
class Settings(BaseSettings):
    APP_NAME: str = "dropx-order-service"

    # MySQL
    MYSQL_HOST: str = "mysql"
    MYSQL_POOL_SIZE: int = 20
    MYSQL_MAX_OVERFLOW: int = 10

    # Redis
    REDIS_HOST: str = "redis"
    REDIS_POOL_SIZE: int = 50

    # 주문 설정
    RESERVE_TOKEN_TTL: int = 180   # 선점 토큰 3분
    ORDER_LOCK_TTL: int = 300      # 중복 방지 락 5분

    # 인증
    ADMIN_SECRET_KEY: str = "change-this-in-production"
    JWT_SECRET_KEY: str = "your-jwt-secret-key"
    JWT_ALGORITHM: str = "HS256"
```

---

## core/redis_client.py

Lua Script를 앱 시작 시 Redis에 로드하고 SHA 해시로 호출한다:
```python
class RedisClient:
    def __init__(self):
        self.reserve_sha: str = ""   # EVALSHA용 SHA
        self.rollback_sha: str = ""

    async def connect(self):
        self.client = aioredis.Redis(connection_pool=self.pool)
        await self.client.ping()

        # Lua 스크립트 파일 로드
        self._load_lua_scripts()
        self.reserve_sha  = await self.client.script_load(self.lua_reserve)
        self.rollback_sha = await self.client.script_load(self.lua_rollback)
```

Lua 스크립트 파일:
```
app/lua/
  reserve_stock.lua   # 재고 원자적 차감
  rollback_stock.lua  # 트랜잭션 실패 시 재고 복구
```

---

## core/auth.py (JWT 검증)
```python
async def get_current_user(authorization: str = Header()) -> CurrentUser:
    # 1. "Bearer {token}" 파싱
    parts = authorization.split()
    token = parts[1]

    # 2. JWT 검증 (python-jose)
    payload = jwt.decode(token, settings.JWT_SECRET_KEY, algorithms=["HS256"])

    user_id = int(payload.get("sub"))
    role = UserRole(payload.get("role", "USER"))

    return CurrentUser(user_id=user_id, role=role)

# Admin API 보호
async def get_admin_user(current_user: CurrentUser) -> CurrentUser:
    if not current_user.is_admin():
        raise HTTPException(403, "Admin access required")
    return current_user

# Annotated 타입 별칭
AuthUser  = Annotated[CurrentUser, Depends(get_current_user)]
AdminUser = Annotated[CurrentUser, Depends(get_admin_user)]
```

---

## models/order.py
```python
class Order(Base):
    __tablename__ = "orders"

    id           = Column(Integer, primary_key=True)
    user_id      = Column(Integer, nullable=False, index=True)
    sneaker_id   = Column(Integer, nullable=False, index=True)
    size         = Column(DECIMAL(3, 1), nullable=False)
    status       = Column(Enum(OrderStatusEnum), default=CONFIRMED)
    reserve_token = Column(String(64), unique=True)
    created_at   = Column(DateTime, default=func.now(), index=True)
    updated_at   = Column(DateTime, onupdate=func.now())

    __table_args__ = (
        # 동일 유저의 동일 상품/사이즈 중복 주문 DB 레벨 차단
        Index('uk_user_product_size', 'user_id', 'sneaker_id', 'size', unique=True),
    )
```

---

## schemas/order.py
```python
class ReserveRequest(BaseModel):
    sneaker_id: int = Field(..., gt=0)
    size: float = Field(..., ge=220, le=300)  # 사이즈 범위 검증

class ReserveResponse(BaseModel):
    success: bool
    message: str
    reserve_token: Optional[str] = None
    expires_in: Optional[int] = None  # 180초

class ConfirmRequest(BaseModel):
    reserve_token: str = Field(..., min_length=20, max_length=64)

class ConfirmResponse(BaseModel):
    success: bool
    message: str
    order_id: Optional[int] = None

class OrderStatus(str, Enum):
    RESERVED  = "RESERVED"
    CONFIRMED = "CONFIRMED"
    CANCELLED = "CANCELLED"
    FAILED    = "FAILED"
```