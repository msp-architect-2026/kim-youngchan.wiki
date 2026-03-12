# HPA 운영 가이드

## 개요

DropX는 드롭 이벤트 특성상 트래픽이 특정 시간에 급격히 증가한다.
HPA(Horizontal Pod Autoscaler)를 통해 CPU 사용률 기반으로
자동 스케일아웃/인을 수행하여 안정적인 서비스를 유지한다.

---

## HPA 구성

| 서비스 | minReplicas | maxReplicas | CPU 임계값 |
|--------|-------------|-------------|------------|
| auth-service | 1 | 3 | 80% |
| product-service | 1 | 5 | 80% |
| order-service | 1 | 5 | 80% |

---

## Helm values.yaml 설정
```yaml
hpa:
  minReplicas: 1
  maxReplicas: 5
  cpuUtilization: 80
  auth:
    maxReplicas: 3
  product:
    maxReplicas: 5
  order:
    maxReplicas: 5
```

---

## HPA 동작 원리
```
metrics-server
    │ CPU 사용률 수집 (15초 간격)
    ▼
HPA Controller
    │
    │ 현재 CPU > 80%
    ▼
목표 replicas 계산
  = ceil(현재replicas × (현재CPU / 목표CPU))
    │
    ▼
Deployment replicas 업데이트
    │
    ▼
새 Pod 스케줄링
    │
    ▼
readinessProbe 통과 후 트래픽 수신
```

---

## 스케일 정책

### Scale Up

| 항목 | 값 | 설명 |
|------|-----|------|
| 안정화 윈도우 | 30초 | CPU 급등 후 30초 유지 시 스케일업 |
| 증가 단위 | 30초당 최대 2개 | 급격한 Pod 증가 방지 |
| 트리거 | CPU > 80% | Request 기준 사용률 |

### Scale Down

| 항목 | 값 | 설명 |
|------|-----|------|
| 안정화 윈도우 | 120초 | 부하 감소 후 120초 유지 시 스케일다운 |
| 감소 단위 | 60초당 최대 1개 | 급격한 Pod 감소 방지 |
| 트리거 | CPU < 80% | 안정화 윈도우 통과 시 |

> Scale Down을 느리게 설정한 이유:
> 드롭 이벤트는 짧은 주기로 트래픽이 반복될 수 있어
> 섣불리 Pod를 줄이면 다음 급증 시 대응이 늦어진다.

---

## PodDisruptionBudget

스케일다운 및 롤링 업데이트 시 최소 가용성 보장:
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: order-service
```

| 서비스 | minAvailable |
|--------|-------------|
| auth-service | 1 |
| product-service | 1 |
| order-service | 1 |

---

## 드롭 이벤트 대응 절차

### 이벤트 전 사전 스케일아웃

HPA 자동 스케일보다 빠른 대응이 필요할 경우 수동으로 사전 확장:
```bash
# 이벤트 30분 전 수동 스케일아웃
kubectl scale deployment order-service -n dropx --replicas=3
kubectl scale deployment product-service -n dropx --replicas=3
kubectl scale deployment auth-service -n dropx --replicas=2
```

### 이벤트 중 모니터링
```bash
# HPA 상태 실시간 확인
kubectl get hpa -n dropx -w

# Pod 상태 확인
kubectl get pods -n dropx -w

# CPU 사용률 확인
kubectl top pods -n dropx
```

### 이벤트 후 정리
```bash
# HPA에 의해 자동 스케일다운 (120초 안정화 후)
# 또는 수동 복구
kubectl scale deployment order-service -n dropx --replicas=1
kubectl scale deployment product-service -n dropx --replicas=1
kubectl scale deployment auth-service -n dropx --replicas=1
```

---

## 부하 테스트 실측 HPA 동작

Scenario C (5,000 VU) 중 HPA 자동 스케일아웃 확인:

| 서비스 | 초기 | 최대 | 트리거 시점 |
|--------|------|------|-------------|
| order-service | 1 | 4 | CPU 80% 초과 |
| product-service | 1 | 3 | CPU 80% 초과 |
| auth-service | 1 | 1 | 미트리거 |

---

## 멀티 노드 확장 시 HPA 변경 계획

3노드 아키텍처에서 노드별 독립 CPU 확보 시
HPA 임계값을 낮춰 더 민감하게 스케일아웃 가능:

| 항목 | 현재 (단일 노드) | 확장 후 (3노드) |
|------|-----------------|----------------|
| CPU 임계값 | 80% | 60% |
| order maxReplicas | 5 | 10 |
| product maxReplicas | 5 | 10 |
| 스케일업 안정화 | 30초 | 15초 |