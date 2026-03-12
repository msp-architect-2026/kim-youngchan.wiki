# StatefulSet Anti-Affinity

## MySQL과 Redis 노드 분리

MySQL과 Redis를 서로 다른 노드에 배치하여
디스크 I/O 경합을 방지한다.
```yaml
# MySQL StatefulSet
spec:
  template:
    spec:
      nodeSelector:
        node-role: service
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values:
                      - redis
              topologyKey: kubernetes.io/hostname
```
```yaml
# Redis StatefulSet
spec:
  template:
    spec:
      nodeSelector:
        node-role: service
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values:
                      - mysql
              topologyKey: kubernetes.io/hostname
```

`requiredDuring` 사용:
- MySQL과 Redis는 반드시 다른 노드에 배치
- 두 노드 중 하나에서만 각각 실행
- 디스크 I/O 완전 분리

---

## 노드 장애 시 동작
```
Worker Node 2 (MySQL 실행 중) 장애 발생
  │
  ▼
K8s가 MySQL Pod 재스케줄 시도
  │
  ├── Longhorn 복제본이 Worker Node 1에 존재
  │   → PV 즉시 접근 가능
  │
  ▼
Worker Node 1에서 MySQL Pod 재시작
  복구 시간: ~30초 (Longhorn 마운트 포함)
```

---

## PodDisruptionBudget 재설정

멀티 노드 환경에서 롤링 업데이트 중 가용성 보장:
```yaml
# order-service PDB (현재 유지)
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: order-service-pdb
  namespace: dropx
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: order-service
```

멀티 노드 환경에서는 `minAvailable: 2`로 상향 권고:
```yaml
spec:
  minAvailable: 2  # 노드 2개에 각 1개 이상 보장
```

auth-service, product-service PDB 추가:
```yaml
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: auth-service-pdb
  namespace: dropx
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: auth-service
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: product-service-pdb
  namespace: dropx
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: product-service
```