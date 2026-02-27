## 데이터 모델링 (MySQL + Redis)

> DropX는 대규모 트래픽 환경에서 한정판 상품(Drop)을 안정적으로 판매하기 위해 **영구 저장소(MySQL)**와 **고속 정합성 레이어(Redis)**를 분리하여 설계되었습니다. 또한 Redis 선점 성공 후 MySQL 저장 실패에 대비하여, 주문 상태 보정 및 재처리를 위한 CronJob 기반 정합성 검증 작업을 설계했습니다.

###  MySQL: 관계형 데이터베이스 (Persistence Layer)

#### 📌 Table 1: `users` (사용자)
| 컬럼 | 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| **id** | BIGINT | PK, AUTO_INCREMENT | 유저 식별자 |
| **email** | VARCHAR(255) | UNIQUE, NOT NULL | 로그인 이메일 |
| **password_hash** | VARCHAR(255) | NOT NULL | 해시된 비밀번호 |
| **name** | VARCHAR(100) | NOT NULL | 회원 이름 |
| **role** | ENUM | 'USER', 'ADMIN' | 권한 구분 (Default: 'USER') |
| **created_at** | DATETIME | DEFAULT CURRENT_TIMESTAMP | 생성일 |

* **JWT Payload:** `sub: id`, `role: role`, `exp: timestamp`

#### 📌 Table 2: `Sneakers` (상품 정보)
| 컬럼 | 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| **id** | BIGINT | PK, AUTO_INCREMENT | 상품 ID |
| **brand** | VARCHAR(50) | NOT NULL | 브랜드 (Nike, Adidas 등) |
| **name** | VARCHAR(100) | NOT NULL | 모델명 |
| **price** | INT | NOT NULL | 판매 가격 |
| **drop_at** | DATETIME | NOT NULL | 드롭 예정 시간 |
| **created_at** | DATETIME | DEFAULT CURRENT_TIMESTAMP | 등록일 |

#### 📌 Table 3: `SneakerSizes` (사이즈별 재고)
| 컬럼 | 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| **id** | BIGINT | PK, AUTO_INCREMENT | PK |
| **sneaker_id** | BIGINT | FK → Sneakers.id | 상품 외래키 |
| **size** | INT | NOT NULL | 사이즈 (ex: 260) |
| **stock** | INT | NOT NULL | MySQL 최종 재고 |
| **updated_at** | DATETIME | ON UPDATE CURRENT_TIMESTAMP | 마지막 수정 시점 |
> **Redis Mapping:** `stock:{sneaker_id}:{size}` 키로 실시간 재고 관리

#### 📌 Table 4: `orders` (주문 내역)
| 컬럼 | 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| **id** | BIGINT | PK, AUTO_INCREMENT | 주문 ID |
| **user_id** | BIGINT | FK → Users.id | 주문자 외래키 |
| **sneaker_id** | BIGINT | FK → Sneakers.id | 상품 외래키 |
| **size** | INT | NOT NULL | 선택 사이즈 |
| **status** | ENUM | RESERVED, CONFIRMED, CANCELLED | 주문 상태 |
| **reserve_token** | VARCHAR(255) | UNIQUE, NOT NULL | Redis 선점 검증 토큰 |
| **created_at** | DATETIME | DEFAULT CURRENT_TIMESTAMP | 주문 시간 |

> **인덱스 전략** > `UNIQUE KEY uk_user_product (user_id, product_id)` : 1인 1개 구매 제한 방어

#### 📌 Table 5: `System Logs` (Infra & Consistency)
| 컬럼 | 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| **id** | BIGINT | PK, AUTO_INCREMENT | 로그 ID |
| **type** | VARCHAR(50) | NOT NULL | EVENT, CONSISTENCY, METRIC |
| **message** | TEXT | NOT NULL | 상세 로그 (JSON 등) |
| **created_at** | DATETIME | DEFAULT CURRENT_TIMESTAMP | 기록 시간 |

---

###  Redis: 인메모리 데이터 (Speed Layer)

| 기능 분류 | Key 패턴 | Type | 설명 |
| :--- | :--- | :--- | :--- |
| **실시간 재고** | `stock:product:{id}` | String | Lua Script 기반 원자적 차감 |
| **중복 방지** | `order:lock:{pId}:{uId}` | String | SETNX 기반 락 (TTL 5분) |
| **실시간 지표** | `metrics:drop:{status}` | String | 성공/실패 INCR 통계 수집 |

---

###  주문 처리 시나리오 (Order Process)

1. **중복 체크**: `SETNX order:lock:{pId}:{uId}` 성공 시 진행
2. **재고 차감**: Lua Script를 통한 원자적 수량 체크 및 `DECR`
   ```lua
   local stock = tonumber(redis.call("get", KEYS[1]) or "0")
   if stock > 0 then redis.call("decr", KEYS[1]) return 1 else return 0 end

---