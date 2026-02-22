---

### 📄 04-Application-Architecture (앱 아키텍처)
MSA 구조와 내부 로직 흐름을 기술합니다.

```markdown
# 🏗️ Application Architecture

DropX는 서비스 간 결합도를 낮추고 고가용성을 유지하기 위해 MSA 구조를 채택했습니다.

```mermaid
graph TD
    Client[Client / Browser] --> API_GW[API Gateway]
    API_GW --> Auth[Auth Service]
    API_GW --> Product[Product Service]
    API_GW --> Order[Order Service]
    
    Auth -.->|JWT 발급| API_GW
    Product --> Cache[(Redis: 정보 캐싱)]
    Order --> Redis_Stock[(Redis: Atomic 재고 관리)]
    Redis_Stock -->|성공 시| MySQL[(MySQL: 최종 주문 저장)]
```