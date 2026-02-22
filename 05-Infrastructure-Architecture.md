# 🌐 Infrastructure Architecture

## 1. HPA 기반 자동 확장
트래픽 유입 후 약 20~40초 내에 Pod가 1개에서 5개로 확장되는 것을 검증했습니다.
- **Metric**: CPU 60% 기준 스케일 아웃

## 2. StatefulSet & PVC (데이터 영속성)
Redis와 MySQL은 StatefulSet으로 구성하여 노드 장애 시에도 데이터가 유실되지 않도록 설계했습니다.
- **장애 실험**: Worker Node 종료 시 12초 내 Pod 재스케줄링 및 PVC 재마운트 성공.

## 3. Observability (모니터링)
Prometheus와 Grafana를 통해 RPS, 에러율, HPA 확장 로그를 실시간 관측합니다.

# 🌐 Infrastructure Architecture

## 전체 구조

![infra](../images/infra.png)

---

## 트래픽 흐름

1. k6 → MetalLB
2. MetalLB → Nginx Ingress
3. Ingress → API Gateway
4. Gateway → 각 서비스

---

## Auto Scaling 전략

- 대상: Order Service
- 방식: HPA (CPU 기반)
- Scale: 1 → 5 Pods

---

## Storage 전략

- MySQL: StatefulSet + PVC
- Redis: PVC 영속화
- Backend Storage: NFS

---

## GitOps Flow

1. GitLab CI 이미지 빌드
2. Registry Push
3. ArgoCD Sync
4. Kubernetes Apply