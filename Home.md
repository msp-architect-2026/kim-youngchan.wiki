# 🚀 DropX

> **"대량의 동시 접속자가 100개의 한정판 상품을 구매하는 순간, 재고의 음수 없이 데이터 정합성을 보장하는 Kubernetes 기반 GitOps 주문 인프라 플랫폼"**

본 시스템은 한정판 재고 판매 시나리오를 기반으로 **Redis Atomic 연산**을 통해 재고 정합성을 보장하고, **Kubernetes HPA 및 Pod 장애 상황**에서도 서비스 가용성과 성공률을 유지하는 것을 목표로 합니다.

---

## 1️⃣ Why DropX Exists (기획 배경)
한정판 상품 드롭(Drop) 상황에서는 일반적인 쇼핑몰 아키텍처로 감당할 수 없는 다음 문제들이 발생합니다:
*  **순간 트래픽 폭증 (Spike Traffic)**
*  **DB Lock 경합 및 커넥션 풀 고갈**
*  **재고 음수 발생 (Race Condition)**
*  **Pod 과부하 및 연쇄 장애**
*  **배포 중 서비스 중단**

DropX는 단순한 기능 구현을 넘어, **위의 인프라/동시성 문제들을 아키텍처 관점에서 어떻게 해결하는지 증명**하기 위해 설계되었습니다.

---

## 2️⃣ Core Problem & Goals (목표 지표)
* **동시 접속자:** 5,000 VU (Virtual Users)
* **한정판 재고:** 100개
* **재고 음수:** **0건**
* **평균 응답속도:** 200ms 이하 보장
* **장애 대응:** Pod 강제 종료 시 자동 복구 및 성공률 유지

---

## 3️⃣ 핵심 해결 전략 (Core Strategies)

### 3-1. 재고 정합성 보장 (Data Integrity)
* **문제:** 동시에 5,000명이 `UPDATE stock = stock - 1`을 요청하면 Race Condition이 발생하여 재고가 음수가 됨.
* **해결 방식: Redis Atomic 연산 + Lua Script**
  1. Redis에서 재고 `DECR` (원자적 처리)
  2. 성공(0 이상)한 요청만 MySQL Insert (비동기/배치)
  3. 실패(음수)한 요청은 즉시 품절 반환 및 `INCR` 복구
  * **효과:** DB Lock 최소화, 초저지연 처리, 재고 음수 0 보장.



### 3-2. 트래픽 폭증 대응 (Auto Scaling)
* **Kubernetes HPA (Horizontal Pod Autoscaler)** 적용
* CPU 사용률 60% 초과 시 `Order Service` Pod을 1개에서 최대 5개로 자동 Scale-out.

### 3-3. 장애 대응 (Self-Healing)
* 관리자 API를 통한 **Pod 강제 종료(Kill Pod)** 테스트 환경 구축.
* `StatefulSet` 기반 DB/Redis 영속성 복구.
* `ReplicaSet` 기반 서비스 자동 복구 및 트래픽 재조정.

### 3-4. GitOps 기반 배포 자동화
```text
Git Push → GitLab CI(Build) → Helm Update → ArgoCD Sync → K8s Rollout
```
* Git이 인프라의 Source of Truth 역할을 수행.
* 완벽한 Rollback 실습 및 선언적 배포 구현.

---

## 4️⃣ System Architecture

아래는 본 프로젝트의 전체 시스템 구조도입니다.

<img width="2112" height="1578" alt="최종 아키텍처 이미지 drawio" src="https://github.com/user-attachments/assets/14ac94c6-6bba-46db-bf5b-a09dadf1bd0e" />

### 질문 후 수정 사항

| Node | Role | 주요 구성 |
|------|------|----------|
| PC #1 | k3s Cluster | App, Redis, MySQL, Prometheus, Grafana |
| PC #2 | External Tools | GitLab, Runner, k6 |

> 제한된 로컬 리소스 환경(16GB RAM) 에서도 실제 Kubernetes 동작을 검증하기 위해 경량 배포판인 k3s를 채택했습니다.
> k8s -> k3s 로 변경되면 내장된 Klipper LB를 쓰는게 아닌 기존 컨셉의 MetalLB로 유지하겠습니다. 
> 멘토링 후 확정이 된다면 위의 이미지를 환경 구성에 맞게 수정하여 변경하겠습니다.
---

##  5️⃣ Kubernetes Workload 설계

---

### 📦 Workload 구성 표

| 리소스 타입 | 대상 컴포넌트 | 설계 의도 |
|------------|--------------|-----------|
| Deployment | Auth Service | 인증 JWT 기반 HPA의 확장 대응 |
| Deployment | Product Service | 읽기 중심 트래픽 처리 및 HPA 확장 대응 |
| Deployment | Order Service | 고동시성 주문 처리, HPA 기반 자동 확장 |
| StatefulSet | MySQL | 데이터 영속성 및 쓰기 일관성 보장, Redis 기반 선점 처리 이후 후단 저장 |
| StatefulSet | Redis | 초고속 재고 처리 및 상태 복구  |
| HPA | order Service | CPU/Memory 기준 동적 Pod 확장 |
| ConfigMap | 공통 설정 값 | 코드와 설정 분리 (환경 변수 관리) |
| Secret | DB, JWT Secret | 민감 정보 암호화 및 사용자 및 권한 식 |
| PV | MySQL, Redis Storage | 영구 스토리지 제공 |
| PVC | MySQL, Redis Claim | Pod와 스토리지 바인딩 |
| Ingress | API Gateway | 외부 트래픽 클러스터 내부 라우팅 |
| CronJob | Job Pod | Redis–MySQL 정합성 검증 및 주문 상태 보정 |
| RBAC | Admin API Pod | 애플리케이션 Pod 권한 격리 및 admin kill-pod 권한 분|
| PDB | Order Service | 자발적 Pod 축출 시 최소 가용 Pod 보장|
#### 설계 핵심 포인트

- **Stateless vs Stateful 분리**
  - Deployment → 애플리케이션 계층
  - StatefulSet → 데이터 계층

- **확장 전략**
  - HPA 기반 Order Service 자동 스케일
  - Redis Atomic 연산으로 재고 정합성 보장

- **구성 관리**
  - ConfigMap / Secret로 설정 외부화
  - GitOps 적용 시 선언형 관리 가능

- **관측 가능성(Observability)**
  - Prometheus + Grafana → 메트릭
  - k6 → 부하 테스트

---

##  6️⃣ Tech Stack & Why

### Container & Orchestration

| 범주 | 기술 / 도구 | 역할 / 설명 |

| :--- | :--- | :--- |

| **Orchestration** | ![K3s](https://img.shields.io/badge/K3s-FFC61C?style=for-the-badge&logo=kubernetes&logoColor=black) | 경량 Kubernetes 클러스터 (control + worker) |

| **Runtime** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=Docker&logoColor=white) | 애플리케이션 컨테이너화 |



### 데이터 스토리지

| 범주 | 기술 / 도구 | 역할 / 설명 |

| :--- | :--- | :--- |

| **RDBMS** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=MySQL&logoColor=white) | 영속성 계층, 주문 데이터 저장, ACID 보장 |

| **In-Memory DB** | ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=Redis&logoColor=white) | 재고 선점, Race Condition 방지, 실시간 처리 |



### 백엔드

| 범주 | 기술 / 도구 | 역할 / 설명 |

| :--- | :--- | :--- |

| **Web Framework** | ![FastAPI](https://img.shields.io/badge/FastAPI-009485?style=for-the-badge&logo=FastAPI&logoColor=white) | Auth, Product, Order 서비스 |

| **API 보안** | ![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens) | 인증/권한 관리, 최소 payload(sub, role, exp) |



### 프론트엔드 / UI

| 범주 | 기술 / 도구 | 역할 / 설명 |

| :--- | :--- | :--- |

| **Framework** | ![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=React&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=Next.js&logoColor=white) | 사용자 및 관리자 화면 구현 |

| **Styling** | ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=Tailwind-CSS&logoColor=white) | UI 컴포넌트 스타일링 |

| **Visualization** | ![Recharts](https://img.shields.io/badge/Recharts-22b5bf?style=for-the-badge) | 실시간 메트릭/그래프 표시 |



### Observability / Monitoring

| 범주 | 기술 / 도구 | 역할 / 설명 |

| :--- | :--- | :--- |

| **Metrics** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white) | Pod / App / Redis / MySQL 모니터링 |

| **Dashboard** | ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=Grafana&logoColor=white) | 실시간 KPI 시각화 |

| **Alerting** | ![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white) | 장애 / 이상 징후 알림 |



### 운영 / 배포 관리

| 범주 | 기술 / 도구 | 역할 / 설명 |

| :--- | :--- | :--- |

| **CI/CD** | ![GitLab](https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=GitLab&logoColor=white) | Git 기반 파이프라인, Helm Chart 빌드 |

| **Helm** | ![Helm](https://img.shields.io/badge/Helm-0F1628?style=for-the-badge&logo=Helm&logoColor=white) | 환경별 앱 배포 템플릿 |

| **CD** | ![ArgoCD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=Argo-CD&logoColor=white) | GitOps 기반 지속적 배포 |



### 테스트 & 부하 시뮬레이션

| 범주 | 기술 / 도구 | 역할 / 설명 |

| :--- | :--- | :--- |

| **Load Testing** | ![k6](https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white) | 외부 PC에서 5,000 VU 시뮬레이션 |

| **Performance** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white) | p95, Pod scaling, CPU/Memory 확인 |



<br>
### 인프라 및 모니터링
* **Kubernetes (Bare-Metal):** MSA 운영 최적화, Self-Healing, HPA 자동 확장 (VM 3대 클러스터링)
* **MetalLB + Nginx Ingress:** 베어메탈 환경의 L4/L7 라우팅 및 TLS 시뮬레이션
* **GitLab CI + ArgoCD:** 선언적 배포(GitOps), Sync History 관리
* **Helm Chart:** 환경별(Dev/Prod) `values.yaml` 관리
* **Observability (PLG Stack):** Prometheus(메트릭), Grafana(대시보드), Alertmanager

### 개발 스택 선택 이유

| Component | 선택 기술 | 선택 이유 (Why?) |
| :--- | :--- | :--- |
| **Backend** | **Python (FastAPI)** | JVM 대비 컨테이너 초기 구동(Cold Start) 시간이 짧아 HPA 확장에 유리함. 비동기(Async) 처리와 Redis Lua Script 연동이 매우 간결함. |
| **Frontend** | **React** | SPA 기반 사용자 구매 UI 및 WebSocket을 통한 실시간 지표 렌더링. |
| **Database** | **MySQL 8.0** | 트랜잭션 지원, 정규화 기반 주문 데이터 영속성 보장 (StatefulSet). |
| **Cache** | **Redis** | 메모리 기반 고속 처리, 원자적 재고 관리 (StatefulSet). |

---

##  7️⃣ API 명세서 (v1.0 Draft)

**Base URL:** `/api`

###  7-1. 인증 (Auth)

| Method | Endpoint | Description | Request Body | Response (Success) |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/signup` | 회원가입 | `{"email": "...", "password": "...", "name": "..."}` | `{"message": "회원가입이 완료되었습니다."}` |
| `POST` | `/login` | 로그인 | `{"email": "...", "password": "..."}` | `{"accessToken": "...", "userId": 1, "name": "..."}` |
| `GET` | `/me` | 내 정보 조회 | `Header: Authorization: Bearer {token}` | `{"id": 1, "email": "...", "name": "..."}` |

###  7-2. 운동화 상품 (Sneaker Product)

| Method | Endpoint | Description | Request Body | Response (Success) |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/sneakers` | 드롭 예정/진행 상품 목록 | `-` | `[{"id": 1, "brand": "Nike", "name": "Jordan 1", "price": 199000, "dropAt": "2024-12-25T10:00:00Z"}]` |
| `GET` | `/sneakers/{id}` | 상품 상세 및 사이즈별 잔여 재고 | `-` | `{"id": 1, "name": "...", "sizes": [{"size": 260, "stock": 10}, {"size": 270, "stock": 45}]}` |
| `POST` | `/admin/sneakers` | 한정판 운동화 등록 (관리자) | `{"name": "..", "brand": "..", "sizes": [260, 270], "dropAt": "..."}` | `{"message": "드롭 상품 등록 완료"}` |
| `DELETE` | `/admin/sneakers/{id}` | 상품 삭제 (관리자) | `-` | `{"message": "삭제 완료"}` |

###  7-3. 재고 선점

> **Redis 기반 원자적 감소 처리 및 동시성 제어 핵심 구간**

| Method | Endpoint | Description | Request Body | Response (Success) |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/orders/reserve` | 특정 사이즈 재고 선점 요청 | `{"productId": 1, "size": 270}` | `{"success": true, "token": "res_v1_abc123"}` |
| `POST` | `/orders/confirm` | 선점 성공 후 최종 주문 확정 | `{"token": "res_v1_abc123"}` | `{"orderId": 101, "status": "CONFIRMED"}` |

#### 선점 실패 시 응답
```json
{
  "success": false,
  "message": "재고가 부족합니다."
}
```

###  7-4. 주문 (Order)

| Method | Endpoint | Description | Request | Response (Success) |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/orders` | 내 주문 목록 조회 | `Header: Authorization` | `[{"orderId": 101, "productId": 1, "status": "CONFIRMED"}]` |
| `GET` | `/orders/{orderId}` | 주문 상세 조회 | `-` | `{"orderId": 101, "productId": 1, "status": "CONFIRMED"}` |


###  7-5. 관리자 영역 (Infra + 운영 시뮬레이션)

| Method | Endpoint | Description | Request Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/admin/kill-pod` | Pod 강제 종료 시뮬레이션 | `{"podName": "app-1234"}` | `{"message": "Pod 종료 요청 완료"}` |
| `GET` | `/admin/metrics` | 시스템 지표 요약 조회 | `-` | `{"activeUsers": 3000, "successRate": 92.1}` |
| `GET` | `/admin/orders` | 전체 주문 조회 | `-` | `[{"orderId": 101, "status": "CONFIRMED"}]` |

###  7-6. 실시간 드롭 현황 (Sneaker Drop Live)

| Method | Endpoint | Description | Response (Success) |
| :--- | :--- | :--- | :--- |
| `GET` | `/sneakers/{id}/stock/live` | 특정 상품의 실시간 총 잔여 재고 (Redis 직접 조회) | `{"productId": 1, "totalStock": 100, "status": "LIVE"}` |
| `GET` | `/admin/sneakers/{id}/metrics` | 드롭 진행 중 사이즈별 판매 속도/경쟁률 | `{"260": {"sold": 10, "waiting": 150}, "270": {"sold": 45, "waiting": 1200}}` |


### 🛡️ 인증 / 권한 정책
* **일반 API:** 로그인 사용자 전용 (`Bearer Token` 필요)
* **`/api/admin/*`:** `ADMIN` Role 권한 필요
* **`kill-pod` API:** Kubernetes RBAC 연동 및 인프라 관리자 권한 필수

---

## 8️⃣ Observability Stack (관측성)
단순한 로그 확인을 넘어 시스템의 수치(Metric)를 시각화하여 모니터링합니다.

* **Prometheus:** 실시간 RPS, 응답 시간(p95), Pod 상태 메트릭 수집
* **Grafana:** 수집된 메트릭을 바탕으로 'DropX 통합 대시보드' 구축
* **Alertmanager:** 임계치 초과(예: 재고 0, Pod Restart) 시 Slack 실시간 알림
* **k6:** 부하 테스트(k6) 결과와 Prometheus 메트릭을 연계하여 HPA 스케일 아웃 타이밍과 응답 지연(p95)의 상관관계를 분석했습니다.
---

## 9️⃣ 데이터 모델링 (MySQL + Redis)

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

## 🔟 향후 확장 계획

DropX는 현재 고동시성 주문 환경에서의 데이터 정합성과 자동 확장성을 검증하는 데 초점을 맞추고 있습니다.  
향후 Production Readiness 강화를 위해 아래 항목들을 단계적으로 확장할 계획입니다.

---

### 10-1 Loki 기반 중앙 로그 수집

- Grafana Loki를 도입하여 분산 환경의 애플리케이션 로그를 중앙 집중화
- Prometheus 메트릭과 연계한 통합 장애 분석 환경 구축
- 장애 발생 시 Metrics → Logs → Trace 순의 추적 체계 확립

### 10-2 Rate Limiting

Ingress 및 Redis 기반 요청 속도 제한 적용.

**Expected Impact**

- Bot 트래픽 방어  
- API 남용 방지  
- 웨이팅 룸 이전 1차 보호 계층 확보

> 본 프로젝트는 시스템의 한계 상황과 Self-Healing 능력을 검증하기 위해 초기 단계에서는 Rate Limiting을 의도적으로 적용하지 않았습니다.

### 10-3 Redis 기반 Waiting Room (Queue Gate)

대량 트래픽 유입 시 주문 API 앞단에서 사용자 유입을 제어하는 대기열 시스템 도입 예정.

**Goals**

- 순간 트래픽 평탄화
- 시스템 과부하 사전 차단
- 공정한 선착순 처리 보장

### 10-4 배포 전략 고도화 (Canary / Blue-Green)

GitOps 파이프라인과 연계한 점진적 배포 전략 도입.

**Goals**

- 무중단 배포 안정성 향상  
- 배포 리스크 최소화  
- 빠른 롤백 지원  

---

# 결론
DropX는 단순 이커머스가 아닌 동시성 충돌 상황에서 재고 정합성을 보장하는 실무형 kubernetes GitOps 기반 운영 시스템이다.

