<html>
<body>
<!--StartFragment--><html><head></head><body><h1> 🚀 DropX Infrastructure Wiki</h1>
<p>이 위키는 <strong>한정판 운동화 드롭 상황에서 동시성 충돌을 방지하고 재고 음수 없이 주문을 처리하는 Kubernetes + GitOps 기반 초고트래픽 주문 인프라</strong>의 전반적인 구성요소를 문서화한 공간입니다.</p>
<p>각 항목은 실무 적용을 전제로 설계되었으며, 실제 구성 시 참고 가능한 정책, 구성 예시, 도구 기준, 시나리오 등을 포함합니다.</p>
<hr>
<h2>🧭 프로젝트 방향성</h2>
<ul>
<li><strong>Phase 1 (기초)</strong>: k3s 단일 노드 클러스터 구축 + 매니페스트 기반 수동 배포</li>
<li><strong>Phase 2 (자동화)</strong>: GitLab CI/CD 파이프라인 구축 + ArgoCD GitOps 연동</li>
<li><strong>Phase 3 (검증)</strong>: k6 부하 테스트로 p95 ≤ 200ms, 재고 음수 0건 달성</li>
<li><strong>Phase 4 (고도화)</strong>: Rate Limiting, Waiting Room, Distributed Tracing 추가</li>
<li><strong>장기 목표</strong>: 5,000 동시 사용자 + Pod 장애 내성 + 실시간 메트릭 모니터링 환경 구축</li>
</ul>
<hr>
<h2>🧱 단계별 설계 문서</h2>
<h3>💥 Phase 1: 인프라 기반 구축</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">k3s 클러스터 구성</a> - 단일 VM에 k3s 설치 및 MetalLB 설정</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">Registry 설정</a> - HTTP GitLab Registry 연동 및 imagePullSecret 구성</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">Storage 전략</a> - local-path provisioner 활용 및 PVC 설계</li>
</ul>
<h3>🐳 Phase 2: 데이터 계층 구축</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">MySQL StatefulSet 설계</a> - 영속성 계층, 주문 데이터 저장</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">Redis StatefulSet 설계</a> - 재고 선점, Lua Script 기반 Atomic 연산</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">DDL 및 초기 데이터 세팅</a> - 스키마 설계 및 초기 재고 투입</li>
</ul>
<h3>⚡ Phase 3: 마이크로서비스 개발</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">FastAPI 아키텍처</a> - auth, product, order 서비스 설계</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">JWT 인증 구현</a> - 최소 payload(sub, role, exp) 전략</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">주문 처리 로직</a> - Redis Lua Script로 재고 차감 및 동시성 제어</li>
</ul>
<h3>🚀 Phase 4: CI/CD 및 GitOps</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">GitLab CI 파이프라인</a> - 이미지 빌드 및 Registry push 자동화</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">ArgoCD 연동</a> - Git 기반 선언적 배포 및 자동 동기화</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">Helm Chart 구성</a> - 환경별 values 분리 및 버전 관리</li>
</ul>
<h3>📊 Phase 5: Observability</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">Prometheus 구성</a> - kube-prometheus-stack 설치 및 메트릭 수집</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">Grafana 대시보드</a> - 실시간 KPI 시각화 (재고, 주문, 레이턴시)</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">Alertmanager 설정</a> - Pod OOM, CPU Throttling 알림</li>
</ul>
<h3>🔥 Phase 6: 부하 테스트</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">k6 시나리오 설계</a> - 5,000 VU 램프업 시나리오</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">성능 목표 검증</a> - p95 ≤ 200ms 달성 확인</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">재고 정합성 검증</a> - 음수 재고 0건 확인 스크립트</li>
</ul>
<hr>
<h2>📐 01. 아키텍처 개요</h2>
<h3>인프라 환경</h3>
<ul>
<li><strong>Orchestration</strong>: k3s v1.34.4+k3s1 (단일 노드)</li>
<li><strong>VM 스펙</strong>: 2 vCPU (i7-11700), 12GB RAM, 110GB SSD</li>
<li><strong>Network</strong>: MetalLB (192.168.10.230-235), Bridge enp0s8</li>
<li><strong>Storage</strong>: local-path provisioner (rancher.io)</li>
</ul>
<h3>서비스 구성</h3>
<pre><code>[외부 PC #2 - k6 부하 테스트]
         ↓
[192.168.10.230 - Nginx Ingress]
         ↓
┌────────────────────────────────┐
│   Kubernetes Cluster (k3s)     │
│                                │
│  ┌─────────────────────────┐  │
│  │  auth-service (JWT)     │  │
│  │  product-service (조회) │  │
│  │  order-service (HPA 5)  │  │
│  └─────────────────────────┘  │
│            ↓                   │
│  ┌─────────────────────────┐  │
│  │  Redis (재고 선점)      │  │
│  │  MySQL (주문 저장)      │  │
│  └─────────────────────────┘  │
│                                │
│  ┌─────────────────────────┐  │
│  │  Prometheus + Grafana   │  │
│  └─────────────────────────┘  │
└────────────────────────────────┘
         ↓
[GitLab (192.168.10.100) - CI/CD + Registry]
</code></pre>
<h3>핵심 설계 원칙</h3>
<ol>
<li><strong>재고 정합성</strong>: Redis Lua Script Atomic 연산으로 Race Condition 방지</li>
<li><strong>고가용성</strong>: HPA (2-5 replicas) + PDB로 Pod 장애 대응</li>
<li><strong>관찰 가능성</strong>: Prometheus 메트릭 + Grafana 실시간 대시보드</li>
<li><strong>선언적 배포</strong>: ArgoCD GitOps로 Git 기반 배포 자동화</li>
</ol>
<hr>
<h2>🧪 02. 환경 구성</h2>

환경 | 목적 | 특징
-- | -- | --
Dev | 개발 | 단일 replica, 빠른 배포 테스트
Prod | 운영 | HPA 활성화, 재고 정합성 검증


<h3>장애 시나리오</h3>
<ol>
<li><strong>Pod OOMKilled</strong>: HPA가 자동 스케일링, PDB로 최소 replica 보장</li>
<li><strong>MySQL 다운</strong>: StatefulSet 자동 재시작, PVC로 데이터 유지</li>
<li><strong>Redis 메모리 부족</strong>: 재고 초기화 CronJob 실행</li>
<li><strong>노드 장애</strong>: 단일 노드 환경으로 수동 복구 (추후 멀티 노드 확장)</li>
</ol>
<hr>
<h2>📎 참고 문서</h2>
<ul>
<li><a href="https://docs.k3s.io/">k3s 공식 문서</a></li>
<li><a href="https://argo-cd.readthedocs.io/">ArgoCD 공식 문서</a></li>
<li><a href="https://prometheus-operator.dev/">Prometheus Operator</a></li>
<li><a href="https://k6.io/docs/">k6 부하 테스트 가이드</a></li>
<li><a href="https://fastapi.tiangolo.com/">FastAPI 공식 문서</a></li>
<li><a href="https://redis.io/docs/manual/programmability/eval-intro/">Redis Lua Scripting</a></li>
</ul>
<hr>
<h2>📚 Wiki 페이지 목록</h2>
<h3>🛠 기술 문서</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">API 명세</a> - REST API 엔드포인트 및 Request/Response</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">ERD 및 데이터 모델</a> - MySQL 스키마 설계</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">환경 설정 가이드</a> - k3s 설치부터 ArgoCD 연동까지</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">트러블슈팅</a> - 자주 발생하는 문제 및 해결 방법</li>
</ul>
<h3>🏗 아키텍처 문서</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">전체 아키텍처</a> - 쿠버네티스 인프라 다이어그램</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">서비스 흐름도</a> - 요청 처리 흐름</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">재고 동시성 제어</a> - Redis Lua Script 설계</li>
</ul>
<h3>🚀 배포 가이드</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">01. Registry 설정</a> - GitLab Registry HTTP 연동</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">02. 모니터링 설치</a> - Prometheus + Grafana</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">03. ArgoCD 연동</a> - GitOps 구성</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">04. k6 부하 테스트</a> - 성능 검증</li>
</ul>
<h3>📊 운영 문서</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">HPA 운영 가이드</a> - 오토스케일링 정책</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">백업 및 복구</a> - 데이터 백업 전략</li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">메트릭 수집 가이드</a> - Prometheus 메트릭 정의</li>
</ul>
<h3>🙋 회고 및 피드백</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">Sprint 회고</a> - 단계별 진행 상황 및 개선 사항</li>
</ul></body></html><!--EndFragment-->
</body>
</html># ☁️ DropX Infrastructure Wiki

이 위키는 **한정판 운동화 드롭 상황에서 동시성 충돌을 방지하고 재고 음수 없이 주문을 처리하는 Kubernetes + GitOps 기반 초고트래픽 주문 인프라**의 전반적인 구성요소를 문서화한 공간입니다.

각 항목은 실무 적용을 전제로 설계되었으며, 실제 구성 시 참고 가능한 정책, 구성 예시, 도구 기준, 시나리오 등을 포함합니다.

---

## 🧭 프로젝트 방향성

- **Phase 1 (기초)**: k3s 단일 노드 클러스터 구축 + 매니페스트 기반 수동 배포
- **Phase 2 (자동화)**: GitLab CI/CD 파이프라인 구축 + ArgoCD GitOps 연동
- **Phase 3 (검증)**: k6 부하 테스트로 p95 ≤ 200ms, 재고 음수 0건 달성
- **Phase 4 (고도화)**: Rate Limiting, Waiting Room, Distributed Tracing 추가
- **장기 목표**: 5,000 동시 사용자 + Pod 장애 내성 + 실시간 메트릭 모니터링 환경 구축

---

## 🧱 단계별 설계 문서

### 💥 Phase 1: 인프라 기반 구축
- [[k3s 클러스터 구성](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 단일 VM에 k3s 설치 및 MetalLB 설정
- [[Registry 설정](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - HTTP GitLab Registry 연동 및 imagePullSecret 구성
- [[Storage 전략](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - local-path provisioner 활용 및 PVC 설계

### 🐳 Phase 2: 데이터 계층 구축
- [[MySQL StatefulSet 설계](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 영속성 계층, 주문 데이터 저장
- [[Redis StatefulSet 설계](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 재고 선점, Lua Script 기반 Atomic 연산
- [[DDL 및 초기 데이터 세팅](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 스키마 설계 및 초기 재고 투입

### ⚡ Phase 3: 마이크로서비스 개발
- [[FastAPI 아키텍처](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - auth, product, order 서비스 설계
- [[JWT 인증 구현](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 최소 payload(sub, role, exp) 전략
- [[주문 처리 로직](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - Redis Lua Script로 재고 차감 및 동시성 제어

### 🚀 Phase 4: CI/CD 및 GitOps
- [[GitLab CI 파이프라인](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 이미지 빌드 및 Registry push 자동화
- [[ArgoCD 연동](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - Git 기반 선언적 배포 및 자동 동기화
- [[Helm Chart 구성](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 환경별 values 분리 및 버전 관리

### 📊 Phase 5: Observability
- [[Prometheus 구성](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - kube-prometheus-stack 설치 및 메트릭 수집
- [[Grafana 대시보드](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 실시간 KPI 시각화 (재고, 주문, 레이턴시)
- [[Alertmanager 설정](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - Pod OOM, CPU Throttling 알림

### 🔥 Phase 6: 부하 테스트
- [[k6 시나리오 설계](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 5,000 VU 램프업 시나리오
- [[성능 목표 검증](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - p95 ≤ 200ms 달성 확인
- [[재고 정합성 검증](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 음수 재고 0건 확인 스크립트

---

## 📐 01. 아키텍처 개요

### 인프라 환경
- **Orchestration**: k3s v1.34.4+k3s1 (단일 노드)
- **VM 스펙**: 2 vCPU (i7-11700), 12GB RAM, 110GB SSD
- **Network**: MetalLB (192.168.10.230-235), Bridge enp0s8
- **Storage**: local-path provisioner (rancher.io)

### 서비스 구성
```
[외부 PC #2 - k6 부하 테스트]
         ↓
[192.168.10.230 - Nginx Ingress]
         ↓
┌────────────────────────────────┐
│   Kubernetes Cluster (k3s)     │
│                                │
│  ┌─────────────────────────┐  │
│  │  auth-service (JWT)     │  │
│  │  product-service (조회) │  │
│  │  order-service (HPA 5)  │  │
│  └─────────────────────────┘  │
│            ↓                   │
│  ┌─────────────────────────┐  │
│  │  Redis (재고 선점)      │  │
│  │  MySQL (주문 저장)      │  │
│  └─────────────────────────┘  │
│                                │
│  ┌─────────────────────────┐  │
│  │  Prometheus + Grafana   │  │
│  └─────────────────────────┘  │
└────────────────────────────────┘
         ↓
[GitLab (192.168.10.100) - CI/CD + Registry]
```

### 핵심 설계 원칙
1. **재고 정합성**: Redis Lua Script Atomic 연산으로 Race Condition 방지
2. **고가용성**: HPA (2-5 replicas) + PDB로 Pod 장애 대응
3. **관찰 가능성**: Prometheus 메트릭 + Grafana 실시간 대시보드
4. **선언적 배포**: ArgoCD GitOps로 Git 기반 배포 자동화

---

## 🧪 02. 환경 구성

| 환경 | 목적 | 특징 |
|------|------|------|
| **Dev** | 개발 | 단일 replica, 빠른 배포 테스트 |
| **Prod** | 운영 | HPA 활성화, 재고 정합성 검증 |

### 리소스 예산 (12GB VM)
| 컴포넌트 | CPU Request | Memory Request | 비고 |
|---------|------------|----------------|------|
| MySQL | 250m | 512Mi | StatefulSet |
| Redis | 100m | 256Mi | StatefulSet |
| auth-service | 100m | 128Mi | Deployment |
| product-service | 100m | 128Mi | Deployment |
| order-service × 5 | 1000m | 1280Mi | HPA max |
| kube-prometheus-stack | 420m | 800Mi | monitoring NS |
| k3s system + ArgoCD | ~300m | ~1Gi | 시스템 |
| **합계 (최대)** | **~2270m** | **~4.1Gi** | 12GB 내 여유 |

---

## 🚀 03. 배포 전략 및 CI/CD

### 파이프라인 개요

```
개발자 Git Push
       ↓
GitLab CI (빌드)
   - Docker 이미지 Build
   - GitLab Registry Push
   - manifest repo에 이미지 태그 업데이트
       ↓
ArgoCD 자동 동기화 (GitOps)
       ↓
k3s 클러스터에 자동 배포
       ↓
Prometheus 메트릭 수집
```

| 단계 | 도구 | 기능 |
|------|------|------|
| **CI** | GitLab CI | FastAPI 앱 빌드, 이미지 push |
| **CD** | ArgoCD | GitOps 방식 배포, Health 기반 롤백 |
| **테스트** | k6 | 외부 PC에서 부하 시뮬레이션 |

### 배포 전략
- **Development**: Rolling update (다운타임 허용)
- **Production**: Blue-Green (무중단 배포, 추후 적용)

### 이미지 태그 전략
- **개발**: `latest` (빠른 반복)
- **운영**: `$CI_COMMIT_SHORT_SHA` (롤백 가능)

---

## 📦 04. IaC 구성 전략

### 매니페스트 구조
```
dropx-manifests/
├── namespace/          # dropx namespace
├── rbac/               # ServiceAccount, Role, RoleBinding
├── configmap/          # 환경 변수
├── secret/             # DB 비밀번호, JWT Secret (Git 제외)
├── storage/            # PVC (local-path 자동 PV 생성)
├── mysql/              # StatefulSet
├── redis/              # StatefulSet
├── auth-service/       # Deployment
├── product-service/    # Deployment
├── order-service/      # Deployment + HPA
├── ingress/            # Nginx Ingress (192.168.10.230)
├── hpa/                # HorizontalPodAutoscaler
├── pdb/                # PodDisruptionBudget
├── cronjob/            # 재고 초기화 작업
└── monitoring/         # Prometheus Helm values
```

### 적용 순서
1. **Infrastructure**: namespace → rbac → secret → configmap → pvc
2. **Data Layer**: mysql → redis (DDL 적용 대기)
3. **Application**: auth → product → order (이미지 빌드 후)
4. **Networking**: ingress → hpa → pdb
5. **Observability**: monitoring (Helm 설치)

---

## 🩺 05. 모니터링 및 부하테스트 구성

### 모니터링 스택

| 목적 | 도구 | 메트릭 |
|------|------|--------|
| **Metrics** | Prometheus | Pod CPU/Memory, Request Rate, Latency |
| **Dashboard** | Grafana (192.168.10.231) | 실시간 KPI, 재고 현황, 주문 성공률 |
| **Alerting** | Alertmanager | OOMKilled, CPU Throttling, Pod Down |

### 핵심 메트릭
- `order_requests_total`: 주문 요청 총 개수
- `order_success_total`: 주문 성공 개수
- `redis_stock_remaining`: 실시간 재고 수량
- `http_request_duration_seconds`: p50, p95, p99 레이턴시

### 부하 테스트 전략

| 시나리오 | VU | Duration | 목표 |
|---------|-----|----------|------|
| **Scenario A** | 5,000 | 10분 | p95 ≤ 200ms |
| **Scenario B** | 10,000 | 5분 | Pod Scaling 검증 |
| **Scenario C** | Kill-pod | 3분 | 재고 음수 0건 |

**실행 위치**: 반드시 외부 PC #2에서 실행 (측정 왜곡 방지)

---

## 🔒 06. 보안 정책

### 인증 및 권한
- **JWT 토큰**: HS256, payload 최소화 (sub, role, exp)
- **Secret 관리**: Kubernetes Secret (base64), Git 커밋 금지
- **RBAC**: ServiceAccount 기반 최소 권한 부여

### 네트워크 보안
- **Ingress**: Nginx Ingress Controller (192.168.10.230)
- **NetworkPolicy**: 추후 적용 (Pod 간 통신 제한)
- **Registry**: HTTP 허용 (insecure-registries), 내부망 전용

### 이미지 보안
- **Base Image**: Python 3.11-slim (최소 공격 표면)
- **Scan**: GitLab CI에서 Trivy 스캔 (추후 적용)

---

## 💥 07. 장애 대응 및 백업

### 복구 목표
- **RTO (복구 시간)**: 5분 (Pod 재시작)
- **RPO (복구 시점)**: 0분 (Redis 메모리 + MySQL 트랜잭션)

### 백업 전략
| 대상 | 방법 | 주기 |
|------|------|------|
| **MySQL 데이터** | mysqldump + PVC snapshot | 매일 0시 |
| **Redis 재고** | RDB snapshot | 매 1시간 |
| **매니페스트** | Git 버전 관리 | 커밋 단위 |

### 장애 시나리오
1. **Pod OOMKilled**: HPA가 자동 스케일링, PDB로 최소 replica 보장
2. **MySQL 다운**: StatefulSet 자동 재시작, PVC로 데이터 유지
3. **Redis 메모리 부족**: 재고 초기화 CronJob 실행
4. **노드 장애**: 단일 노드 환경으로 수동 복구 (추후 멀티 노드 확장)

---

## 📎 참고 문서

- [[k3s 공식 문서](https://docs.k3s.io/)](https://docs.k3s.io/)
- [[ArgoCD 공식 문서](https://argo-cd.readthedocs.io/)](https://argo-cd.readthedocs.io/)
- [[Prometheus Operator](https://prometheus-operator.dev/)](https://prometheus-operator.dev/)
- [[k6 부하 테스트 가이드](https://k6.io/docs/)](https://k6.io/docs/)
- [[FastAPI 공식 문서](https://fastapi.tiangolo.com/)](https://fastapi.tiangolo.com/)
- [[Redis Lua Scripting](https://redis.io/docs/manual/programmability/eval-intro/)](https://redis.io/docs/manual/programmability/eval-intro/)

---

## 📚 Wiki 페이지 목록

### 🛠 기술 문서
- [[API 명세](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - REST API 엔드포인트 및 Request/Response
- [[ERD 및 데이터 모델](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - MySQL 스키마 설계
- [[환경 설정 가이드](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - k3s 설치부터 ArgoCD 연동까지
- [[트러블슈팅](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 자주 발생하는 문제 및 해결 방법

### 🏗 아키텍처 문서
- [[전체 아키텍처](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 쿠버네티스 인프라 다이어그램
- [[서비스 흐름도](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 요청 처리 흐름
- [[재고 동시성 제어](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - Redis Lua Script 설계

### 🚀 배포 가이드
- [[01. Registry 설정](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - GitLab Registry HTTP 연동
- [[02. 모니터링 설치](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - Prometheus + Grafana
- [[03. ArgoCD 연동](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - GitOps 구성
- [[04. k6 부하 테스트](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 성능 검증

### 📊 운영 문서
- [[HPA 운영 가이드](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 오토스케일링 정책
- [[백업 및 복구](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 데이터 백업 전략
- [[메트릭 수집 가이드](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - Prometheus 메트릭 정의

### 🙋 회고 및 피드백
- [[Sprint 회고](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크) - 단계별 진행 상황 및 개선 사항