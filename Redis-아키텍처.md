# Redis 아키텍처

## 개요

DropX에서 Redis는 단순 캐시 레이어를 넘어
**재고 선점의 핵심 동시성 제어 엔진**으로 사용된다.

| 용도 | 설명 |
|------|------|
| 재고 관리 | stock 키 기반 원자적 재고 차감 |
| 캐시 | 상품 목록/상세 캐시 |
| 선점 토큰 | reserve_token TTL 관리 |
| 중복 방지 | order_lock NX 기반 중복 주문 차단 |
| JWT 블랙리스트 | 로그아웃 토큰 무효화 |

---

## Redis 설정

| 항목 | 값 |
|------|-----|
| 이미지 | redis:7.2.4-alpine |
| 타입 | StatefulSet |
| DNS | redis.dropx.svc.cluster.local:6379 |
| maxmemory | 400mb |
| 영속성 | PVC 2Gi (local-path) |
| 클라이언트 | redis.asyncio (Python) |
| 최대 커넥션 | 100 (redis_max_connections) |

---

## 키 구조 전체 맵
```
Redis
├── 재고 관리
│   └── stock:{sneaker_id}:{size}
│       예: stock:1:255 = 10
│           stock:1:260 = 20
│
├── 상품 캐시
│   ├── sneakers:list:active          (상품 목록)
│   └── sneaker:detail:{sneaker_id}   (상품 상세)
│
├── 선점 토큰
│   └── reserve:{token}               TTL: 180초
│
├── 중복 주문 방지
│   └── order_lock:{user_id}:{sneaker_id}  TTL: 300초
│
└── JWT 블랙리스트
    └── blacklist:{jti}               TTL: 토큰 잔여 만료시간
```

---

## 키별 상세

### stock:{sneaker_id}:{size}
```
타입: String (Integer)
TTL:  없음 (영구)
용도: 사이즈별 실시간 재고
관리: Lua Script로만 차감, 수동 MSET으로 초기화

예시:
  stock:1:255 = 10
  stock:1:260 = 20
  stock:1:265 = 20
  stock:1:270 = 30
  stock:1:275 = 15
  stock:1:280 = 5
```

### sneakers:list:active
```
타입: String (JSON)
TTL:  300초
용도: 상품 목록 캐시
갱신: 상품 등록/수정 시 DELETE → 다음 요청에서 재생성
```

### sneaker:detail:{sneaker_id}
```
타입: String (JSON)
TTL:  300초
용도: 상품 상세 캐시 (사이즈/재고 포함)
갱신: TTL 만료 시 자동 재생성
```

### reserve:{token}
```
타입: String (JSON)
TTL:  180초
용도: 재고 선점 임시 보관
내용: { sneaker_id, size, user_id }
만료: 180초 후 자동 삭제 → 재고 롤백 필요
```

### order_lock:{user_id}:{sneaker_id}
```
타입: String
TTL:  300초
용도: 중복 주문 방지
방식: SET NX (Not eXists) → 이미 있으면 실패
```

### blacklist:{jti}
```
타입: String
TTL:  토큰 잔여 만료시간
용도: 로그아웃된 JWT 무효화
방식: 로그아웃 시 JTI 등록 → 인증 미들웨어에서 확인
```

---

## 연결 관리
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

---

## Circuit Breaker 패턴

Redis 장애 시 서비스 전체 중단을 방지하기 위해
모든 Redis 작업에 예외 처리를 적용한다.
```python
try:
    cached = await self.redis.get(cache_key)
    if cached:
        return SneakerDetailSchema(**json.loads(cached))
except (RedisError, ConnectionError, TimeoutError):
    pass  # Redis 장애 시 DB fallback

# DB에서 직접 조회
result = await self.db.execute(query)
```

Redis 장애 시 동작:
- 캐시: DB fallback으로 서비스 유지
- 재고: Lua Script 실패 → 500 에러 (재고 선점 불가)
- JWT 블랙리스트: 확인 불가 → 보수적으로 인증 실패 처리