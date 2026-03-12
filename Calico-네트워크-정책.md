# Calico 네트워크 정책

## k3s 기본 CNI (Flannel) vs Calico

k3s는 기본적으로 Flannel을 CNI로 사용한다.
NetworkPolicy 리소스는 Flannel에서도 정의 가능하지만
실제 시행(enforcement)은 Calico가 필요하다.

| 항목 | Flannel | Calico |
|------|---------|--------|
| NetworkPolicy 시행 | ❌ | ✅ |
| eBPF 지원 | ❌ | ✅ |
| 설치 복잡도 | 기본 내장 | 추가 설치 |
| 멀티 노드 지원 | ✅ | ✅ |

---

## Calico 설치 (Flannel 교체)
```bash
# k3s 재설치 (Flannel 비활성화)
curl -sfL https://get.k3s.io | \
  INSTALL_K3S_EXEC="--flannel-backend=none \
                    --disable-network-policy \
                    --cluster-cidr=10.42.0.0/16" \
  sh -

# Calico 설치
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
```

---

## DropX NetworkPolicy 설계

### 네임스페이스 기본 차단
```yaml
# dropx 네임스페이스: 기본 모든 Ingress 차단
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: dropx
spec:
  podSelector: {}  # 모든 Pod
  policyTypes:
    - Ingress
```

### Ingress → 서비스 허용
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-ingress
  namespace: dropx
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/part-of: dropx
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
```

### 서비스 → DB 허용
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-service-to-db
  namespace: dropx
spec:
  podSelector:
    matchLabels:
      app: mysql
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/part-of: dropx
      ports:
        - protocol: TCP
          port: 3306
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-service-to-redis
  namespace: dropx
spec:
  podSelector:
    matchLabels:
      app: redis
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/part-of: dropx
      ports:
        - protocol: TCP
          port: 6379
```

### Prometheus → 메트릭 수집 허용
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prometheus-scrape
  namespace: dropx
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/part-of: dropx
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
      ports:
        - protocol: TCP
          port: 8001
```

---

## 현재 적용 상태

k3s 기본 Flannel 환경에서는 NetworkPolicy가 정의되어 있어도
실제로 시행되지 않는다. 위 정책은 Calico 설치 후 적용 예정.

현재 네트워크 보안은 다음으로 대체:
- Ingress 단일 진입점
- ClusterIP (외부 노출 없음)
- RBAC 최소 권한
- 애플리케이션 레벨 JWT / Admin Key 인증