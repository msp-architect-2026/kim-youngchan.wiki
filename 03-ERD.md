# 🗄️ Database ERD

재고 정합성을 최우선으로 고려한 데이터 모델입니다.

```mermaid
erDiagram
    USERS {
        bigint id PK
        varchar email UK
        varchar password
        varchar name
    }
    PRODUCTS {
        bigint id PK
        varchar name
        int price
        int total_stock "총 재고량"
    }
    ORDERS {
        bigint id PK
        bigint user_id FK
        bigint product_id FK
        varchar status "SUCCESS / FAILED"
        datetime created_at
    }
    
    USERS ||--o{ ORDERS : "places"
    PRODUCTS ||--o{ ORDERS : "contains"