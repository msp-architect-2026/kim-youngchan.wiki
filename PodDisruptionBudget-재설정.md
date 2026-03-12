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