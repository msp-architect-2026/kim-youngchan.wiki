# 상품 조회 API

## API 목록

| 메서드 | 경로 | 인증 | 설명 |
|--------|------|------|------|
| GET | `/api/sneakers` | 불필요 | 상품 목록 조회 |
| GET | `/api/sneakers/{id}` | 불필요 | 상품 상세 조회 |
| GET | `/api/sneakers/{id}/stock/live` | 불필요 | 실시간 재고 조회 |
| POST | `/api/admin/sneakers` | Admin Key | 상품 등록 + 캐시 워밍 |

---

## ProductService 클래스

모든 비즈니스 로직은 `ProductService` 클래스에 캡슐화된다.
Circuit Breaker 상태(`_redis_available`)를 인스턴스 변수로 관리한다.
```python
class ProductService:
    def __init__(self, db_session: AsyncSession, redis_client: Redis):
        self.db = db_session
        self.redis = redis_client
        self._redis_available = True  # Circuit Breaker 상태
```

---

## GET /api/sneakers (목록 조회)

**캐시 우선 전략 (Cache-First)**:
```
GET /api/sneakers
        │
        ▼
Redis GET sneakers:list:active
        │
   HIT ─┤──→ JSON 파싱 → SneakerListResponse(cached=True) 반환
        │
   MISS─┤
        ▼
MySQL SELECT * FROM sneakers ORDER BY drop_at DESC
        │
        ▼
Redis SETEX sneakers:list:active {data} 300
        │
        ▼
SneakerListResponse(cached=False) 반환
```

**응답**:
```json
{
  "total": 1,
  "items": [
    {
      "id": 1,
      "brand": "Nike",
      "name": "Air Jordan 1 Retro High OG",
      "price": 229000,
      "drop_at": "2026-03-15T10:00:00",
      "created_at": "2026-03-01T00:00:00"
    }
  ],
  "cached": true
}
```

---

## GET /api/sneakers/{id} (상세 조회)

**캐시 우선 전략 + Redis stock 병합**:
```
GET /api/sneakers/1
        │
        ▼
Redis GET sneaker:detail:1
        │
   HIT ─┤──→ SneakerDetailSchema 반환 (즉시)
        │
   MISS─┤
        ▼
MySQL SELECT * FROM sneakers WHERE id = 1
        │
        ▼
Redis Pipeline GET stock:1:{size} (전 사이즈)
        │
   HIT ─┤──→ Redis stock 사용
        │
   MISS─┤──→ MySQL stock fallback
        │
        ▼
Redis SETEX sneaker:detail:1 {data} 300
        │
        ▼
SneakerDetailSchema 반환
```

**응답**:
```json
{
  "id": 1,
  "brand": "Nike",
  "name": "Air Jordan 1 Retro High OG",
  "price": 229000,
  "drop_at": "2026-03-15T10:00:00",
  "created_at": "2026-03-01T00:00:00",
  "sizes": [
    { "size": 255, "stock": 10 },
    { "size": 260, "stock": 20 },
    { "size": 265, "stock": 20 },
    { "size": 270, "stock": 30 },
    { "size": 275, "stock": 15 },
    { "size": 280, "stock": 5  }
  ]
}
```

---

## GET /api/sneakers/{id}/stock/live (실시간 재고)

캐시 없이 Redis stock 키를 직접 조회:
```python
size_stocks = await self.get_stock_from_redis(sneaker_id)
source = "redis"

if size_stocks is None:  # Redis 장애
    size_stocks = [SizeStockSchema(...) for s in sneaker.sizes]
    source = "mysql"     # DB fallback
```

**응답**:
```json
{
  "sneaker_id": 1,
  "total_stock": 72,
  "sizes": [...],
  "timestamp": "2026-03-12T10:00:00",
  "source": "redis"
}
```

---

## POST /api/admin/sneakers (상품 등록)

상품 등록과 동시에 Redis stock 캐시를 워밍한다.
캐시 워밍 실패 시에도 상품은 등록되며 로그로 경고를 남긴다.
```python
async def create_sneaker(self, sneaker_data):
    # 1. MySQL INSERT sneakers
    sneaker = Sneakers(brand=..., name=..., price=..., drop_at=...)
    self.db.add(sneaker)
    await self.db.flush()

    # 2. MySQL INSERT sneaker_sizes (전 사이즈)
    for size_data in sneaker_data.sizes:
        self.db.add(SneakerSizes(sneaker_id=sneaker.id, ...))
    await self.db.commit()

    # 3. Redis 캐시 워밍 (CRITICAL)
    pipeline = self.redis.pipeline()
    for size_info in sizes:
        pipeline.set(f"stock:{sneaker.id}:{size_info.size}", size_info.stock)
    await pipeline.execute()

    # 4. 목록 캐시 무효화
    await self.redis.delete("sneakers:list:active")
```

**요청**:
```json
{
  "brand": "Nike",
  "name": "Air Jordan 1 Retro High OG",
  "price": 229000,
  "drop_at": "2026-03-15T10:00:00",
  "sizes": [
    { "size": 255, "stock": 10 },
    { "size": 260, "stock": 20 }
  ]
}
```

**응답** `201 Created`:
```json
{
  "id": 1,
  "message": "Sneaker created successfully: Air Jordan 1 Retro High OG",
  "cache_warmed": true
}
```

---

## Circuit Breaker 패턴

Redis 장애 시 서비스 전체 중단을 방지:
```python
async def get_stock_from_redis(self, sneaker_id):
    if not self._redis_available:
        logger.warning("Redis circuit breaker open")
        return None  # DB fallback으로 전환

    try:
        # Redis 조회
        self._redis_available = True
        return size_stocks
    except (RedisError, ConnectionError, TimeoutError):
        self._redis_available = False  # Circuit Breaker OPEN
        return None
```

| 상황 | 동작 |
|------|------|
| Redis 정상 | Redis에서 stock 조회 |
| Redis 장애 | `_redis_available=False` → DB fallback |
| 캐시 MISS | DB 조회 후 Redis에 캐시 저장 |
| 캐시 저장 실패 | 조용히 무시 (서비스 지속) |