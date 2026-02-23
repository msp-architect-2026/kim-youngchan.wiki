# 🌐 Infrastructure Architecture

대규모 트래픽 스파이크에 대응하고, 데이터의 가용성을 보장하기 위한 하이레벨 인프라 설계입니다.

---

## 1. 전체 구조도 (High-Level Design)

![DropX Infra Architecture](https://github.com/msp-architect-2026/kim-youngchan/blob/main/docs/%EC%B5%9C%EC%A2%85%20%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%20%EC%9D%B4%EB%AF%B8%EC%A7%80.drawio.png?raw=true)

---

## 2. 핵심 설계 디테일

### 🚀 HPA 기반 자동 확장 (Scalability)
트래픽 유입 후 **약 20~40초 내에 Pod가 1개에서 5개로 확장**되는 것을 검증했습니다.
- **대상**: Order Service (트래픽 집중 서비스)
- **방식**: Metrics Server를 이용한 CPU 사용량 모니터링 (60% 임계치)

### 💾 Storage & Data Persistence (Reliability)
- **MySQL & Redis**: `StatefulSet`으로 관리하여 고유한 네트워크 ID와 스토리지를 유지합니다.
- **복구 검증**: Worker Node 강제 종료 실험 결과, **12초 내 Pod 재스케줄링 및 PVC 재마운트**를 통해 데이터 유실 0건을 달성했습니다.

### 🔍 Observability (Monitoring)
- **Prometheus & Grafana**: RPS, 에러율, HPA 확장 이벤트를 실시간 시각화합니다.
- **Slack Alert**: 임계치 초과 시 즉각적인 장애 알림을 전송합니다.

---

## 🔄 트래픽 흐름 (Traffic Flow)

1. **인입**: `k6` 부하 발생기 → `MetalLB` (L2 LoadBalancer)
2. **라우팅**: `MetalLB` → `Nginx Ingress Controller` (L7 Routing)
3. **분산**: `Ingress` → `API Gateway`
4. **처리**: `Gateway` → 각 Microservices (`Auth`, `Product`, `Order`)

---

## ⚙️ GitOps 배포 파이프라인 (CI/CD)

1. **CI**: `GitLab CI`를 통한 이미지 빌드 및 `Container Registry` 푸시.
2. **CD**: `ArgoCD`가 GitOps Repo의 변경 사항을 감지하여 클러스터에 자동 동기화(Sync).