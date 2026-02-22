# ⚙️ API Specification

| 서비스 | 메서드 | 엔드포인트 | 설명 |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST` | `/api/v1/auth/login` | JWT 발급 및 로그인 |
| **Product** | `GET` | `/api/v1/products` | 전체 상품 조회 (Cache 적용) |
| **Product** | `GET` | `/api/v1/products/{id}` | 특정 상품 상세 조회 |
| **Order** | `POST` | `/api/v1/orders` | **핵심:** Redis 재고 선차감 및 주문 생성 |
| **Order** | `GET` | `/api/v1/orders/me` | 내 주문 내역 확인 |

### 핵심 로직: POST /api/v1/orders
1. 요청 인입 시 API Gateway에서 JWT 유효성 검사.
2. Order Service에서 **Redis `DECR`** 명령으로 재고 확인.
3. 재고가 있으면 MySQL에 데이터 기록(Async) 후 201 Created 반환.
4. 재고가 없으면 즉시 409 Conflict(Sold Out) 반환.