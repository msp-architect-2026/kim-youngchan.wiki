# 🌐 Infrastructure Architecture

대규모 트래픽 스파이크에 대응하고, 데이터의 가용성을 보장하기 위한 하이레벨 인프라 설계입니다.

---

## 1. 전체 구조도 (High-Level Design)



![Infra Architecture](<img width="2112" height="1578" alt="최종 아키텍처 이미지 drawio" src="https://github.com/user-attachments/assets/007d7e4b-3fc2-45d1-81f8-825feb3fc55e" />)

---

## 2. 핵심 설계 디테일

### 🚀 HPA 기반 자동 확장 (Scalability)
트래픽 유입 후 **약 20~40초 내에 Pod가 1개에서 5개로 확장**되는 것을 검증했습니다.
- **대상**: Order Service (트래픽 집중 서비스)
- **방식**: Metrics Server를 이용한 CPU 사용량 모니터링
- **임계치**: CPU 사용량 60% 도달 시 즉시 Scale-out 수행

### 💾 Storage & Data Persistence (Reliability)
데이터 유실을 방지하기 위해 Stateful 워크로드를 격리 설계했습니다.
- **MySQL & Redis**: `StatefulSet`으로 관리하여 고유한 네트워크 ID와 스토리지를 유지합니다.
- **Storage 전략**: `NFS` 서버를 백엔드로 한 동적 프로비저닝(`StorageClass`) 및 `PVC` 활용.
- **복구 검증**: Worker Node 강제 종료 실험 결과, **12초 내 Pod 재스케줄링 및 PVC 재마운트**를 통해 데이터 유실 0건을 달성했습니다.

### 🔍 Observability (Monitoring)
시스템의 상태를 수치로 증명하기 위해 풀-스택 모니터링을 구축했습니다.
- **Prometheus**: 서비스 메트릭(RPS, 응답 속도, 에러율) 수집.
- **Grafana**: HPA 확장 이벤트 및 인프라 부하 실시간 시각화.
- **AlertManager**: 임계치 초과 시 Slack 실시간 알림 전송.

---

## 🔄 트래픽 흐름 (Traffic Flow)

1. **인입**: `k6` 부하 발생기 → `MetalLB` (External IP)
2. **라우팅**: `MetalLB` → `Nginx Ingress Controller` (L7 Routing)
3. **분산**: `Ingress` → `API Gateway` (Service Mesh/Proxy 역할)
4. **처리**: `Gateway` → 각 Microservices (`Auth`, `Product`, `Order`)

---

## ⚙️ GitOps 배포 파이프라인 (CI/CD)

선언적 인프라 관리를 위해 GitOps 모델을 채택했습니다.
1. **CI**: `GitLab CI`를 통한 이미지 빌드 및 `Container Registry` 푸시.
2. **Registry**: 빌드된 이미지 버전 관리.
3. **CD**: `ArgoCD`가 GitOps Repo의 매니페스트 변경을 감지.
4. **Sync**: `Kubernetes` 클러스터에 최종 상태 반영 (Auto Sync).