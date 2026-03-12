# MySQL 스키마 설계

## 설계 원칙

1. **정규화**: 상품과 사이즈/재고를 분리하여 유연한 재고 관리
2. **무결성**: Foreign Key로 참조 무결성 보장
3. **중복 방지**: Unique Key로 중복 주문 DB 레벨 차단
4. **감사 추적**: created_at, updated_at으로 변경 이력 관리

---

## ERD
```
users
├── id (PK)
├── email (UNIQUE)
├── password_hash
├── name
├── role (USER/ADMIN)
└── created_at

sneakers
├── id (PK)
├── brand
├── name
├── price
├── drop_at
└── created_at

sneaker_sizes
├── id (PK)
├── sneaker_id (FK → sneakers.id)
├── size
├── stock
└── updated_at

orders
├── id (PK)
├── user_id (FK → users.id)
├── sneaker_id (FK → sneakers.id)
├── size
├── status (RESERVED/CONFIRMED/CANCELLED)
├── reserve_token (UNIQUE)
├── created_at
└── updated_at

system_logs
└── 시스템 이벤트 로그
```

---

## 테이블별 설계 의도

### users

| 컬럼 | 타입 | 설계 의도 |
|------|------|-----------|
| id | BIGINT AUTO_INCREMENT | 대용량 유저 대비 BIGINT |
| email | VARCHAR(255) UNIQUE | 로그인 식별자, 중복 불가 |
| password_hash | VARCHAR(255) | bcrypt 해시 저장 |
| role | ENUM('USER','ADMIN') | 권한 분리 |
| created_at | DATETIME | 가입 시간 추적 |

### sneakers

| 컬럼 | 타입 | 설계 의도 |
|------|------|-----------|
| id | BIGINT AUTO_INCREMENT | 상품 식별자 |
| brand | VARCHAR(50) | 브랜드명 |
| name | VARCHAR(100) | 상품명 |
| price | INT | 가격 (원 단위) |
| drop_at | DATETIME | 드롭 이벤트 시작 시간 |

### sneaker_sizes

| 컬럼 | 타입 | 설계 의도 |
|------|------|-----------|
| sneaker_id | BIGINT FK | 상품과 1:N 관계 |
| size | INT | 사이즈 (255, 260 ...) |
| stock | INT | DB 기준 재고 (Redis 동기화 대상) |
| updated_at | DATETIME ON UPDATE | 재고 변경 시간 자동 기록 |

> sneakers와 sneaker_sizes 분리 이유:
> 동일 상품이 여러 사이즈를 가지며 사이즈별 재고가 독립적으로 관리되어야 하기 때문

### orders

| 컬럼 | 타입 | 설계 의도 |
|------|------|-----------|
| user_id | BIGINT FK | 주문 유저 |
| sneaker_id | BIGINT FK | 주문 상품 |
| size | INT | 주문 사이즈 |
| status | ENUM | 주문 상태 관리 |
| reserve_token | VARCHAR(255) UNIQUE | Redis reserve_token과 동기화, 중복 확정 방지 |
| uk_user_product_size | UNIQUE(user_id, sneaker_id, size) | 동일 유저의 동일 상품/사이즈 중복 주문 DB 레벨 차단 |

---

## 주문 상태 흐름
```
RESERVED ──→ CONFIRMED
     │
     └──→ CANCELLED (TTL 만료 / 취소)
```

| 상태 | 의미 |
|------|------|
| RESERVED | 재고 선점 완료, 확정 대기 중 (TTL 180초) |
| CONFIRMED | 주문 확정 완료 |
| CANCELLED | 취소 또는 TTL 만료 |

---

## 인덱스 설계

| 테이블 | 인덱스 | 용도 |
|--------|--------|------|
| users | UNIQUE(email) | 로그인 시 이메일 조회 |
| sneaker_sizes | KEY(sneaker_id) | 상품별 사이즈/재고 조회 |
| orders | UNIQUE(reserve_token) | 확정 시 토큰 조회 |
| orders | UNIQUE(user_id, sneaker_id, size) | 중복 주문 방지 |
| orders | KEY(sneaker_id) | 상품별 주문 조회 |