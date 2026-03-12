# 설계 리소스 vs 실제 리소스

## 서비스별 리소스 비교

### Auth Service

| 항목 | 설계 | 실제 |
|------|------|------|
| CPU Request | 100m | 200m |
| CPU Limit | 500m | 800m |
| Memory Request | 128Mi | 256Mi |
| Memory Limit | 256Mi | 512Mi |
| replicas | 1 | 2 |

변경 이유: 부하테스트 중 단일 Pod 처리 한계 확인

---

### Product Service

| 항목 | 설계 | 실제 |
|------|------|------|
| CPU Request | 200m | 300m |
| CPU Limit | 500m | 1000m |
| Memory Request | 256Mi | 256Mi |
| Memory Limit | 512Mi | 512Mi |
| workers | 1 | **4** |

변경 이유: workers=1에서 detail 성공률 48% → workers=4로 상향

---

### Order Service

| 항목 | 설계 | 실제 |
|------|------|------|
| CPU Request | 300m | 400m |
| CPU Limit | **1200m** | **2000m** |
| Memory Request | 256Mi | 384Mi |
| Memory Limit | 512Mi | 768Mi |
| HPA min | 2 | 2 |
| HPA max | 5 | 5 |
| HPA 트리거 | 70% | 80% |

변경 이유: CPU 991m / 1200m (83%) 실측 후 limit 상향

---

### MySQL

| 항목 | 설계 | 실제 |
|------|------|------|
| CPU Request | 250m | 500m |
| CPU Limit | 1000m | 1500m |
| Memory Request | 512Mi | 768Mi |
| Memory Limit | 1Gi | 1536Mi |
| Storage | 5Gi | 5Gi |
| StorageClass | local-path | local-path |

변경 이유: 부하테스트 중 쿼리 지연 실측 후 상향

---

### Redis

| 항목 | 설계 | 실제 |
|------|------|------|
| CPU Request | 100m | 200m |
| CPU Limit | 300m | 500m |
| Memory Request | 128Mi | 256Mi |
| Memory Limit | 256Mi | 512Mi |
| maxmemory | 200mb | **400mb** |

변경 이유: stock 키 + detail 캐시 + blacklist 동시 운용으로 메모리 소요 증가

---

## HPA 설정 비교

| 항목 | 설계 | 실제 |
|------|------|------|
| minReplicas | 1 | 2 |
| maxReplicas | 5 | 5 |
| CPU 트리거 | 70% | 80% |
| scaleUp window | 기본값 | 60s |
| scaleDown window | 기본값 | 300s |

변경 이유:
- min=1에서 단일 Pod 장애 시 순간 다운타임 발생
- 70% 트리거 → 스케일아웃 전 이미 응답 지연
- scaleDown window 300s → 급격한 트래픽 감소 시 Pod 과다 종료 방지

---

## 전체 리소스 예산 비교

| 항목 | 설계 (단일 노드) | 실제 (단일 노드) |
|------|----------------|----------------|
| CPU Request 합계 | 약 1050m | **1650m** |
| CPU Limit 합계 | 약 3500m | **6000m** |
| Memory Request 합계 | 약 1.3Gi | **1984Mi** |
| Memory Limit 합계 | 약 2.5Gi | **3968Mi** |