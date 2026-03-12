# NodeSelector 및 Taint

## NodeSelector 전체 맵

| 컴포넌트 | nodeSelector |
|----------|-------------|
| ingress-nginx | `node-role: ingress` |
| auth-service | `node-role: service` |
| product-service | `node-role: service` |
| order-service | `node-role: service` |
| mysql | `node-role: service` |
| redis | `node-role: service` |
| prometheus | `node-role: master` |
| grafana | `node-role: master` |
| argocd | `node-role: master` |

---

## Taint 설정

마스터 노드에 Taint를 추가하여
서비스 Pod가 마스터에 스케줄되지 않도록 한다:
```bash
# 마스터 노드 Taint 추가
kubectl taint nodes dropx-master \
  node-role=master:NoSchedule

# 워커 노드 1 Taint (Ingress 전용)
kubectl taint nodes dropx-worker-1 \
  node-role=ingress:NoSchedule
```

Ingress 전용 노드에 서비스 Pod 스케줄 방지:
```bash
# ingress-nginx만 허용 (Toleration 추가)
kubectl patch daemonset ingress-nginx-controller \
  -n ingress-nginx \
  --type='json' \
  -p='[{
    "op": "add",
    "path": "/spec/template/spec/tolerations",
    "value": [{"key": "node-role", "value": "ingress", "effect": "NoSchedule"}]
  }]'
```

---

## Toleration 설정

마스터 노드 전용 컴포넌트 (ArgoCD, Prometheus):
```yaml
spec:
  template:
    spec:
      tolerations:
        - key: node-role
          value: master
          effect: NoSchedule
      nodeSelector:
        node-role: master
```

---

## 적용 후 검증
```bash
# Taint 확인
kubectl describe node dropx-master | grep Taint

# 스케줄링 시뮬레이션 (dry-run)
kubectl run test --image=nginx \
  --dry-run=server \
  --overrides='{"spec":{"nodeSelector":{"node-role":"service"}}}'

# 실제 배치 결과
kubectl get pods -n dropx -o wide
kubectl get pods -n ingress-nginx -o wide
kubectl get pods -n monitoring -o wide
```