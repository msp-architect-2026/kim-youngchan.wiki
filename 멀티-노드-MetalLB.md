# 멀티 노드 MetalLB

## 기존 설정 (단일 노드)
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: dropx-ip-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.168.10.230-192.168.10.235  # 6개 IP
```

---

## 멀티 노드 설정

IP Pool 확장 및 L2Advertisement 노드 범위 지정:
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: dropx-ip-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.168.10.230-192.168.10.240  # 11개 IP로 확장
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: dropx-l2
  namespace: metallb-system
spec:
  ipAddressPools:
    - dropx-ip-pool
  nodeSelectors:
    - matchLabels:
        node-role: ingress  # Worker Node 1만 ARP 응답
```

---

## L2Advertisement nodeSelector 이유
```
단일 노드:
  모든 노드가 ARP 응답 가능 (문제 없음)

멀티 노드:
  여러 노드가 동일 IP로 ARP 응답 → 충돌
  → nodeSelector로 Ingress 전용 노드만 ARP 응답
  → 외부 트래픽이 Ingress 노드로만 유입
  → Ingress에서 내부 Service로 라우팅
```

---

## IP 할당 계획

| IP | 서비스 | 노드 |
|----|--------|------|
| 192.168.10.230 | 예비 | - |
| 192.168.10.231 | ingress-nginx | Worker Node 1 |
| 192.168.10.232 | ArgoCD | Master |
| 192.168.10.233 | 예비 | - |
| 192.168.10.234 | 예비 | - |
| 192.168.10.235 | Grafana | Master |
| 192.168.10.236-240 | 확장용 예비 | - |

---

## 적용 및 검증
```bash
kubectl apply -f metallb-config.yaml

# IP 할당 확인
kubectl get svc -A | grep LoadBalancer

# ARP 응답 노드 확인
kubectl describe l2advertisement dropx-l2 -n metallb-system
```