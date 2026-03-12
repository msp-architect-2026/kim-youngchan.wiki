# JWT 토큰 발급

## JWT 구조

DropX Auth Service는 `python-jose` 라이브러리로 HS256 알고리즘 JWT를 발급한다.
```
Header.Payload.Signature

Header:
{
  "alg": "HS256",
  "typ": "JWT"
}

Payload:
{
  "sub": "42",           # user_id (문자열)
  "role": "USER",        # USER | ADMIN
  "jti": "uuid-v4",     # 고유 토큰 ID (블랙리스트 추적)
  "iat": 1710000000,     # 발급 시각 (unix timestamp)
  "exp": 1712592000      # 만료 시각 (iat + 30일)
}
```

---

## 토큰 발급 코드
```python
def create_access_token(user_id: int, role: str) -> tuple[str, str, int]:
    now = int(time.time())
    exp = now + settings.access_token_expire_minutes * 60  # 43200분 = 30일
    jti = str(uuid.uuid4())

    payload = {
        "sub": str(user_id),
        "role": role,
        "jti": jti,
        "iat": now,
        "exp": exp,
    }
    token = jwt.encode(
        payload,
        settings.jwt_secret_key,
        algorithm=settings.jwt_algorithm,  # HS256
    )
    return token, jti, exp
```

---

## 토큰 검증 흐름

모든 인증 필요 API에서 `get_current_user` 의존성이 실행된다:
```
Authorization: Bearer {token}
        │
        ▼
1. HTTPBearer로 토큰 추출
        │
        ▼
2. jwt.decode(token, secret, algorithms=["HS256"])
        │
   서명 오류 ─┤──→ 401 "Invalid or expired token"
   만료 오류  ─┤──→ 401 "Invalid or expired token"
        │
        ▼
3. Redis EXISTS blacklist:{jti}
        │
   있음 ──────┤──→ 401 "Token has been revoked"
        │
        ▼
4. SELECT * FROM users WHERE id = {sub}
        │
   없음 ──────┤──→ 401 "Invalid or expired token"
        │
        ▼
5. 핸들러에 user dict 전달
```

---

## JTI 기반 블랙리스트

로그아웃 시 토큰을 무효화하는 메커니즘.
JWT는 stateless라 서버에서 직접 만료할 수 없으므로
Redis에 JTI를 등록하여 선제 차단한다.
```python
# 로그아웃 시
jti = payload["jti"]
ttl = remaining_ttl(payload["exp"])  # 잔여 만료시간

await redis.set(f"blacklist:{jti}", "1", ex=ttl)
```
```
Redis 블랙리스트 키:
  blacklist:{jti}
  TTL: 토큰 잔여 만료시간

동작:
  토큰 유효 기간 동안만 블랙리스트 유지
  TTL 만료 시 Redis에서 자동 삭제 (만료된 토큰은 어차피 검증 실패)
```

---

## TTL 설계

| 항목 | 값 | 설명 |
|------|-----|------|
| access_token_expire_minutes | 43200 | 30일 |
| 블랙리스트 TTL | 토큰 잔여 만료시간 | 로그아웃 시점부터 원래 만료까지 |

30일 TTL 선택 이유:
- 부하테스트용 토큰 5,000개 사전 발급 필요
- 매 테스트마다 로그인 요청 시 auth-service 불필요한 부하 발생
- SharedArray로 토큰 공유하여 부하테스트 효율화

---

## order-service JWT 검증

order-service는 auth-service와 동일한 시크릿 키로 독립 검증한다.
서비스 간 직접 통신 없이 JWT만으로 인증.
```python
# order-service/app/core/auth.py
payload = jwt.decode(
    token,
    settings.JWT_SECRET_KEY,   # auth-service와 동일한 키
    algorithms=[settings.JWT_ALGORITHM]  # HS256
)

user_id = int(payload.get("sub"))
role = UserRole(payload.get("role", "USER"))
```

> order-service는 Redis 블랙리스트를 별도로 확인하지 않는다.
> auth-service에서만 블랙리스트를 관리한다.

---

## 에러 코드 정리

| 상황 | 상태코드 | 메시지 |
|------|----------|--------|
| Authorization 헤더 없음 | 401 | Authorization header missing |
| 헤더 형식 오류 | 401 | Invalid authorization header format |
| 서명/만료 오류 | 401 | Invalid or expired token |
| 블랙리스트 등록 | 401 | Token has been revoked |
| 유저 없음 | 401 | Invalid or expired token |
| ADMIN 아닌데 ADMIN API | 403 | Admin access required |