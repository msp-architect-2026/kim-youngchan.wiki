# Redis Lua Script

## 개요

Redis Lua Script는 Redis 서버에서 단일 스레드로 원자적으로 실행되는 스크립트다.
GET → 판단 → DECRBY 사이에 다른 명령어가 끼어들 수 없어
Race Condition을 원천 차단한다.

---

## 재고 차감 Lua Script
```lua
-- KEYS[1]: stock:{sneaker_id}:{size}
local key   = KEYS[1]
local stock = redis.call('GET', key)

-- 키 없음: 상품 또는 사이즈 없음
if stock == false then
    return -2
end

stock = tonumber(stock)

-- 재고 소진
if stock <= 0 then
    return -1
end

-- 원자적 재고 차감
redis.call('DECRBY', key, 1)
return stock - 1
```

---

## 반환값 처리

| 반환값 | 의미 | 서비스 처리 |
|--------|------|-------------|
| -2 | 키 없음 (상품/사이즈 없음) | 404 Not Found |
| -1 | 재고 소진 | 409 Conflict (sold_out) |
| ≥ 0 | 차감 성공 (잔여 재고) | 200 OK + reserve_token 발급 |

---

## Python 호출 코드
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

async def decr_stock(self, sneaker_id: int, size: str) -> int:
    key = RedisKeyBuilder.stock_key(sneaker_id, size)
    result = await self.redis.eval(
        STOCK_DECR_SCRIPT,
        1,      # KEYS 개수
        key     # KEYS[1]
    )
    return int(result)
```

---

## 키 빌더
```python
class RedisKeyBuilder:
    @staticmethod
    def stock_key(sneaker_id: int, size: str) -> str:
        return f"stock:{sneaker_id}:{int(float(size))}"

    @staticmethod
    def sneaker_list_key() -> str:
        return "sneakers:list:active"

    @staticmethod
    def sneaker_detail_key(sneaker_id: int) -> str:
        return f"sneaker:detail:{sneaker_id}"
```

---

## 원자성 보장 원리
```
일반적인 방식 (Race Condition 발생 가능)

Thread 1: GET stock:1:255  → 1
Thread 2: GET stock:1:255  → 1   ← 같은 값 읽음
Thread 1: DECRBY stock:1:255 1  → 0
Thread 2: DECRBY stock:1:255 1  → -1  ← 음수 발생!


Lua Script 방식 (원자성 보장)

Thread 1: EVAL script → 실행 중...
Thread 2: EVAL script → 대기 (Redis 단일 스레드)
Thread 1: GET → DECRBY → return 0  완료
Thread 2: GET → 0 → return -1 (소진)  ← 정확한 처리
```

---

## 성능

| 항목 | 값 |
|------|-----|
| 실행 위치 | Redis 서버 내부 |
| 네트워크 왕복 | 1회 (스크립트 전송 + 결과 수신) |
| 잠금 방식 | Redis 단일 스레드 (별도 Lock 불필요) |
| 부하 테스트 검증 | 5,000 VU에서 초과 선점 0건 |