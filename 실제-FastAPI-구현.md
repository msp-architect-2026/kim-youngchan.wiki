# 실제 FastAPI 구현

## 설계 대비 실제 구현 차이

| 항목 | 설계 | 실제 구현 | 비고 |
|------|------|-----------|------|
| JWT 라이브러리 | python-jose | python-jose ✅ | 설계 동일 |
| DB 드라이버 | aiomysql | aiomysql ✅ | 설계 동일 |
| Redis 드라이버 | redis.asyncio | redis.asyncio ✅ | 설계 동일 |
| 비밀번호 해시 | passlib[bcrypt] | passlib[bcrypt] ✅ | 설계 동일 |
| Metrics 포트 | 8001 | 8001 ✅ | 설계 동일 |
| Auth workers | 1 | 1 (uvloop+httptools) | 추가 최적화 |
| Product workers | 1 | **4** | 부하테스트 후 변경 |
| Order workers | 1 | **4** | 부하테스트 후 변경 |

---

## Auth Service 실제 구현 특이사항

**격리 레지스트리 (`CollectorRegistry`)**:
- 기본 REGISTRY 대신 격리된 레지스트리 사용
- 멀티 워커 환경에서 메트릭 충돌 방지
````python
REGISTRY = CollectorRegistry(auto_describe=True)
metrics_app = make_asgi_app(registry=REGISTRY)
````

**스키마 자동 생성**:
- 앱 시작 시 `_ensure_schema()` 실행
- 운영 환경에서도 테이블 없으면 자동 생성

**TTL 43200분 (30일)**:
- 설계 시 60분 → 부하테스트 요구로 30일로 변경
- SharedArray 토큰 사전 발급 방식 채택

---

## Product Service 실제 구현 특이사항

**SQLAlchemy async + aiomysql 조합**:
- SQLAlchemy ORM으로 쿼리 작성
- aiomysql 드라이버로 비동기 실행
- `lazy="selectin"` 으로 N+1 문제 방지
````python
sizes = relationship(
    "SneakerSizes",
    back_populates="sneaker",
    lazy="selectin",  # 자동 JOIN 로딩
    cascade="all, delete-orphan"
)
````

**Circuit Breaker 인스턴스 변수**:
````python
class ProductService:
    def __init__(self, ...):
        self._redis_available = True  # 요청마다 초기화됨
````

> 주의: `_redis_available`은 요청마다 새 인스턴스가 생성되므로
> 영구적인 Circuit Breaker가 아닌 단일 요청 내 fallback 역할을 한다.

---

## Order Service 실제 구현 특이사항

**Lua Script SHA 캐싱**:
- 앱 시작 시 `script_load`로 Redis에 등록
- 이후 `EVALSHA`로 SHA 해시만 전송 (네트워크 최소화)
````python
self.reserve_sha  = await self.client.script_load(self.lua_reserve)
self.rollback_sha = await self.client.script_load(self.lua_rollback)

# 사용 시
await redis.evalsha(redis_client.reserve_sha, 1, stock_key, "1")
````

**사이즈 정규화**:
````python
# 270.0 → "270" 변환 (Redis 키 통일)
size_key = str(int(request.size)) if request.size == int(request.size) \
           else str(request.size)
````

**트랜잭션 실패 시 Redis 롤백**:
````python
# MySQL rollback 후 Redis stock도 복구
await redis.evalsha(redis_client.rollback_sha, 1, stock_key, "1")
````

**Admin API X-Admin-Key 인증**:
- JWT 대신 단순 헤더 키로 관리
- `ADMIN_SECRET_KEY` 환경변수로 주입

