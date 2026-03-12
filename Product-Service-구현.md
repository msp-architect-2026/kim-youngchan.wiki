# Product Service 구현

## 디렉토리 구조
```
product-service/
├── Dockerfile
├── requirements.txt
└── app/
    ├── main.py          # FastAPI 앱, Prometheus 메트릭, lifespan
    ├── start.sh         # 듀얼 포트 서빙 (hypercorn 8001 + uvicorn 8000)
    ├── api/
    │   └── product.py   # ProductService 클래스 + 라우터
    ├── core/
    │   ├── config.py    # pydantic-settings (DB_ prefix 환경변수)
    │   ├── database.py  # SQLAlchemy async engine, session
    │   └── redis_client.py  # Redis pool, RedisKeyBuilder, Circuit Breaker
    ├── models/
    │   └── sneaker.py   # Sneakers, SneakerSizes ORM 모델
    └── schemas/
        └── product.py   # Pydantic 요청/응답 스키마
```

---

## main.py

**Prometheus 메트릭 구성**:

| 메트릭 | 타입 | 설명 |
|--------|------|------|
| `product_service_requests_total` | Counter | 요청 수 (method, endpoint, status) |
| `product_service_request_duration_seconds` | Histogram | 응답시간 |
| `product_service_cache_hits_total` | Counter | 캐시 히트 수 |
| `product_service_cache_misses_total` | Counter | 캐시 미스 수 |
| `product_service_redis_errors_total` | Counter | Redis 에러 수 |
| `product_service_active_requests` | Gauge | 현재 처리 중인 요청 수 |
| `product_service_cache_warming_success_total` | Counter | 캐시 워밍 성공 수 |

**lifespan**:
```python
await init_db()    # SQLAlchemy async engine 초기화
await init_redis() # Redis 커넥션 풀 초기화
```

---

## core/config.py
```python
class Settings(BaseSettings):
    # DB_ prefix 환경변수 매핑
    db_user: str = Field(default="dropx", alias="DB_USER")
    db_host: str = Field(default="mysql", alias="DB_HOST")
    db_pool_size: int = Field(default=20, alias="DB_POOL_SIZE")
    db_max_overflow: int = Field(default=40, alias="DB_MAX_OVERFLOW")

    redis_host: str = Field(default="redis", alias="REDIS_HOST")
    redis_max_connections: int = Field(default=100, alias="REDIS_MAX_CONNECTIONS")

    cache_ttl: int = Field(default=300, alias="CACHE_TTL")  # 5분

    @property
    def database_url(self) -> str:
        return f"mysql+aiomysql://{self.db_user}:{self.db_password}@..."
```

---

## core/database.py

SQLAlchemy async engine + session 관리:
```python
_engine = create_async_engine(
    settings.database_url,
    pool_pre_ping=True,      # 커넥션 사용 전 유효성 확인
    pool_size=20,
    max_overflow=40,
    pool_recycle=3600,       # 1시간마다 커넥션 재생성
    pool_timeout=30,
)

_async_session_maker = async_sessionmaker(
    _engine,
    class_=AsyncSession,
    expire_on_commit=False,
    autocommit=False,
    autoflush=False,
)
```

세션 컨텍스트 매니저:
```python
@asynccontextmanager
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with _async_session_maker() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

---

## core/redis_client.py
```python
_redis_client = redis.from_url(
    settings.redis_url,
    encoding="utf-8",
    decode_responses=True,
    max_connections=100,
    socket_connect_timeout=5,
    socket_timeout=5,
    socket_keepalive=True,
    health_check_interval=30,
    retry_on_timeout=True,
)
```

**RedisKeyBuilder**:
```python
class RedisKeyBuilder:
    @staticmethod
    def stock_key(sneaker_id: int, size: str) -> str:
        return f"stock:{sneaker_id}:{int(float(size))}"  # 사이즈 정규화

    @staticmethod
    def sneaker_list_key() -> str:
        return "sneakers:list:active"

    @staticmethod
    def sneaker_detail_key(sneaker_id: int) -> str:
        return f"sneaker:detail:{sneaker_id}"
```

---

## models/sneaker.py
```python
class Sneakers(Base):
    __tablename__ = "sneakers"

    id = Column(Integer, primary_key=True)
    brand = Column(String(100), index=True)
    name = Column(String(255))
    price = Column(DECIMAL(10, 2))
    drop_at = Column(DateTime, index=True)
    created_at = Column(DateTime, server_default=func.now())

    sizes = relationship(
        "SneakerSizes",
        back_populates="sneaker",
        lazy="selectin",          # N+1 방지: 자동 JOIN 로딩
        cascade="all, delete-orphan"
    )

class SneakerSizes(Base):
    __tablename__ = "sneaker_sizes"

    sneaker_id = Column(Integer, ForeignKey("sneakers.id", ondelete="CASCADE"))
    size = Column(String(10))
    stock = Column(Integer, default=0)
    updated_at = Column(DateTime, onupdate=func.now())

    __table_args__ = (
        Index('idx_sneaker_id_size', 'sneaker_id', 'size'),  # 복합 인덱스
    )
```

---

## start.sh (듀얼 포트 서빙)
```bash
#!/bin/bash
set -e

# 메트릭 서버 8001 (hypercorn, 백그라운드)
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

# API 서버 8000 (uvicorn 4 workers, 포그라운드)
exec uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

workers=4 선택 이유:
- 초기 workers=1로 운영 시 1,000 VU 부하에서 detail 200% 48% 달성
- 4로 변경 후 99%로 개선 확인