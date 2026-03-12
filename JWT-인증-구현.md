# JWT 인증 구현

> **적용 서비스**: auth-service · order-service · product-service (공통)  
> **라이브러리**: `python-jose` · `passlib[bcrypt]` · `redis.asyncio`  
> **알고리즘**: HS256


- [[토큰 구조](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#%ED%86%A0%ED%81%B0-%EA%B5%AC%EC%A1%B0)](#토큰-구조)
- [[JTI 블랙리스트 로그아웃](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#jti-%EB%B8%94%EB%9E%99%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EB%A1%9C%EA%B7%B8%EC%95%84%EC%9B%83)](#jti-블랙리스트-로그아웃)
- [[주의사항](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD)](#주의사항)

---

## 전체 인증 흐름

```
┌──────────────────────────────────────────────────────────────┐
│ 1. 로그인                                                     │
│                                                              │
│  Client ──POST /auth/login──▶ auth-service                  │
│                                    │                         │
│                                    ├─ DB에서 사용자 조회      │
│                                    ├─ bcrypt verify          │
│                                    ├─ JWT 생성               │
│                                    │   { sub, jti, exp }     │
│                                    └─▶ 200 { access_token }  │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ 2. 인증이 필요한 요청                                          │
│                                                              │
│  Client ──GET /orders──▶ order-service                       │
│   Authorization: Bearer {token}                              │
│                               │                              │
│                               ├─ HTTPBearer → 토큰 추출      │
│                               ├─ python-jose decode          │
│                               ├─ Redis GET blacklist:{jti}   │
│                               │   존재하면 → 401             │
│                               └─ current_user dict 반환      │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ 3. 로그아웃                                                   │
│                                                              │
│  Client ──POST /auth/logout──▶ auth-service                  │
│                                    │                         │
│                                    ├─ JWT 디코딩 → jti 추출  │
│                                    ├─ Redis SET               │
│                                    │   blacklist:{jti}        │
│                                    │   EX {토큰 남은 TTL}     │
│                                    └─▶ 200 { message }       │
└──────────────────────────────────────────────────────────────┘
```

---

## 의존성 및 설정

```toml
# requirements.txt
fastapi
uvicorn
python-jose[cryptography]
passlib[bcrypt]
redis[asyncio]
pydantic-settings
aiomysql
sqlalchemy[asyncio]
hypercorn
```

---

## core/config.py

```python
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    # JWT
    SECRET_KEY: str
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30

    # Database
    DB_HOST: str
    DB_PORT: int = 3306
    DB_NAME: str
    DB_USER: str
    DB_PASSWORD: str

    # Redis
    REDIS_HOST: str
    REDIS_PORT: int = 6379

    @property
    def DATABASE_URL(self) -> str:
        return (
            f"mysql+aiomysql://{self.DB_USER}:{self.DB_PASSWORD}"
            f"@{self.DB_HOST}:{self.DB_PORT}/{self.DB_NAME}"
        )

    class Config:
        env_file = ".env"


settings = Settings()
```

---

## core/security.py

JWT 발급과 검증을 담당한다. 토큰 추출은 반드시 `HTTPBearer`를 통해 처리한다.

```python
from datetime import datetime, timedelta, timezone
from uuid import uuid4

from fastapi import HTTPException, status
from fastapi.security import HTTPBearer
from jose import JWTError, jwt

from app.core.config import settings

# Bearer 토큰 추출 의존성
# auto_error=True: Authorization 헤더 없으면 자동으로 403 반환
security = HTTPBearer(auto_error=True)


def create_access_token(subject: str) -> tuple[str, str]:
    """
    JWT 발급.

    Returns:
        token: 서명된 JWT 문자열
        jti:   토큰 고유 ID (로그아웃 블랙리스트 키로 사용)
    """
    jti = str(uuid4())
    expire = datetime.now(timezone.utc) + timedelta(
        minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES
    )
    payload = {
        "sub": subject,       # 사용자 식별자 (user_id)
        "jti": jti,           # JWT ID — 블랙리스트 키
        "exp": expire,
        "iat": datetime.now(timezone.utc),
    }
    token = jwt.encode(payload, settings.SECRET_KEY, algorithm=settings.ALGORITHM)
    return token, jti


def decode_access_token(token: str) -> dict:
    """
    JWT 검증 및 payload 반환.

    Args:
        token: 순수 토큰 문자열 (Bearer 접두사 제거된 상태)

    Raises:
        HTTPException 401: 만료, 서명 불일치, 형식 오류
    """
    try:
        payload = jwt.decode(
            token,
            settings.SECRET_KEY,
            algorithms=[settings.ALGORITHM],
        )
        return payload
    except JWTError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
            headers={"WWW-Authenticate": "Bearer"},
        )
```

---

## core/dependencies.py

라우터에 `Depends(get_current_user)`로 주입한다.  
블랙리스트 조회까지 수행하므로 로그아웃된 토큰은 이 단계에서 차단된다.

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials

from app.core.redis import get_redis
from app.core.security import decode_access_token, security


async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    redis=Depends(get_redis),
) -> dict:
    """
    JWT 검증 + Redis 블랙리스트 확인.

    Returns:
        { "sub": user_id, "jti": jti, ... }

    Raises:
        HTTPException 401: 토큰 무효 또는 로그아웃된 토큰
    """
    # HTTPBearer가 "Bearer eyJ..." 에서 순수 토큰만 추출
    token = credentials.credentials
    payload = decode_access_token(token)

    jti = payload.get("jti")
    if jti is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token missing jti",
        )

    # 로그아웃 여부 확인
    blacklisted = await redis.get(f"blacklist:{jti}")
    if blacklisted:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token has been revoked",
        )

    return payload
```

---

## core/redis.py

```python
from redis.asyncio import Redis, ConnectionPool

from app.core.config import settings

_pool: ConnectionPool | None = None


def get_pool() -> ConnectionPool:
    global _pool
    if _pool is None:
        _pool = ConnectionPool.from_url(
            f"redis://{settings.REDIS_HOST}:{settings.REDIS_PORT}",
            max_connections=20,
            decode_responses=True,
        )
    return _pool


async def get_redis() -> Redis:
    return Redis(connection_pool=get_pool())
```

---

## 라우터 적용 예시

### 인증이 필요한 엔드포인트

```python
from fastapi import APIRouter, Depends
from app.core.dependencies import get_current_user

router = APIRouter()


@router.get("/orders")
async def list_orders(
    current_user: dict = Depends(get_current_user),  # 인증 필수
    db: AsyncSession = Depends(get_db),
):
    user_id = current_user["sub"]
    # 본인 주문만 조회
    stmt = select(Order).where(Order.user_id == user_id)
    ...
```

### 인증이 불필요한 엔드포인트

```python
@router.get("/products/{product_id}")
async def get_product(
    product_id: int,
    db: AsyncSession = Depends(get_db),
    # get_current_user 없음 → 인증 불필요
):
    ...
```

### 로그인 — 토큰 발급

```python
from app.core.security import create_access_token
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


@router.post("/auth/login")
async def login(
    form: LoginRequest,
    db: AsyncSession = Depends(get_db),
):
    user = await get_user_by_email(db, form.email)
    if not user or not pwd_context.verify(form.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid credentials",
        )

    token, jti = create_access_token(subject=str(user.id))
    return {"access_token": token, "token_type": "bearer"}
```

### 로그아웃 — JTI 블랙리스트 등록

```python
from datetime import datetime, timezone


@router.post("/auth/logout")
async def logout(
    current_user: dict = Depends(get_current_user),
    redis=Depends(get_redis),
):
    jti = current_user["jti"]
    exp = current_user["exp"]

    # 토큰 남은 유효 시간만큼 블랙리스트 TTL 설정
    ttl = int(exp - datetime.now(timezone.utc).timestamp())
    if ttl > 0:
        await redis.setex(f"blacklist:{jti}", ttl, "1")

    return {"message": "Successfully logged out"}
```

---

## 토큰 구조

```json
// Header
{
  "alg": "HS256",
  "typ": "JWT"
}

// Payload
{
  "sub": "42",               // 사용자 ID
  "jti": "550e8400-...",     // 토큰 고유 ID (UUID4)
  "exp": 1748000000,         // 만료 시각 (Unix timestamp)
  "iat": 1747998200          // 발급 시각
}
```

**Redis 블랙리스트 키 구조**

```
blacklist:{jti}
  value : "1"
  TTL   : 토큰 만료까지 남은 초 (exp - now)
```

---

## JTI 블랙리스트 로그아웃

JWT는 stateless이므로 서버가 발급 후 단독으로 무효화할 수 없다.  
JTI 블랙리스트 방식은 만료 전 토큰을 즉시 차단하는 가장 간단한 구현이다.

```
로그아웃 요청
    │
    ▼
JWT 디코딩 → jti, exp 추출
    │
    ▼
TTL = exp - now
    │
    ├─ TTL ≤ 0  → 이미 만료된 토큰, 처리 불필요
    │
    └─ TTL > 0  → Redis SETEX blacklist:{jti} {TTL} "1"

이후 동일 토큰으로 요청 시
    │
    ▼
get_current_user
    │
    ├─ decode_access_token → payload 추출
    │
    └─ Redis GET blacklist:{jti}
            │
            ├─ 존재 → 401 Token has been revoked
            └─ 없음 → 통과
```

**TTL을 토큰 만료 시간에 맞추는 이유**  
토큰이 자연 만료된 이후에도 블랙리스트 키가 남아 있으면 Redis 메모리를 낭비한다.  
`TTL = exp - now`로 설정하면 토큰 만료와 동시에 Redis 키도 자동 삭제된다.

---

## 주의사항

**`python-jose`는 Bearer 접두사를 자동으로 제거하지 않는다**

```python
# ❌ 잘못된 방식 — "Bearer eyJ..." 전체를 decode에 전달하면 JWTError 발생
token = request.headers.get("Authorization")
jwt.decode(token, ...)

# ✅ 올바른 방식 — HTTPBearer가 순수 토큰만 추출
credentials = await security(request)
token = credentials.credentials  # "eyJ..." 만 포함
jwt.decode(token, ...)
```

**`get_current_user`는 모든 인증 필요 라우트에 명시적으로 선언해야 한다**

FastAPI는 `Depends`가 없는 라우트에 자동으로 인증을 적용하지 않는다.  
라우트 추가 시 `Depends(get_current_user)` 포함 여부를 반드시 확인한다.

**`jti`는 UUID4로 생성한다**

순차적 ID나 예측 가능한 값을 사용하면 블랙리스트 우회 공격에 노출될 수 있다.  
`uuid4()`는 128비트 무작위 값으로 충돌 가능성이 사실상 없다.

**SECRET_KEY는 환경 변수로만 주입한다**

코드에 하드코딩하거나 `.env` 파일을 커밋하면 안 된다.  
운영 환경에서는 반드시 Kubernetes Secret으로 주입한다.

```yaml
# deployment.yaml
env:
  - name: SECRET_KEY
    valueFrom:
      secretKeyRef:
        name: auth-secret
        key: SECRET_KEY
```