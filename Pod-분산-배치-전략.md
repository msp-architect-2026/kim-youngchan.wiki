# Pod 분산 배치 전략

## 배치 원칙
```
Master Node (192.168.10.99):
  Control Plane, ArgoCD, Prometheus, Grafana
  → 관리 컴포넌트 전용, 서비스 트래픽 없음

Worker Node 1 (dropx-worker-1, node-role=ingress):
  ingress-nginx
  → TCP 연결 수락 전담, CPU 독립 확보

Worker Node 2 (dropx-worker-2, node-role=service):
  auth-service, product-service, order-service
  MySQL, Redis
  → 비즈니스 로직과 DB 동일 노드, 네트워크 홉 최소화
```

---

## Ingress nginx → Worker Node 1
```bash
# ingress-nginx DaemonSet에 nodeSelector 추가
kubectl patch daemonset ingress-nginx-controller \
  -n ingress-nginx \
  --type='json' \
  -p='[{
    "op": "add",
    "path": "/spec/template/spec/nodeSelector",
    "value": {"node-role": "ingress"}
  }]'
```

---

## 애플리케이션 서비스 → Worker Node 2

`dropx-chart/values.yaml`에 nodeSelector 추가:
```yaml
authService:
  nodeSelector:
    node-role: service

productService:
  nodeSelector:
    node-role: service

orderService:
  nodeSelector:
    node-role: service
```

Deployment template에서 참조:
```yaml
spec:
  template:
    spec:
      nodeSelector:
        {{- toYaml .Values.authService.nodeSelector | nindent 8 }}
```

---

## MySQL, Redis → Worker Node 2
```yaml
# values.yaml
mysql:
  nodeSelector:
    node-role: service

redis:
  nodeSelector:
    node-role: service
```

서비스와 DB를 같은 노드에 배치하여
Pod → DB 네트워크 홉을 노드 내부로 제한.

---

## order-service Anti-Affinity (HPA 대응)

HPA 스케일아웃 시 replica를 여러 노드에 분산:
```yaml
spec:
  template:
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchExpressions:
                    - key: app
                      operator: In
                      values:
                        - order-service
                topologyKey: kubernetes.io/hostname
```

`preferredDuring` 사용 이유:
- `requiredDuring`은 노드 수보다 replica가 많으면 Pending 발생
- `preferredDuring`은 불가능할 경우 같은 노드에 배치 허용

---

## 배치 결과 확인
```bash
# Pod가 어느 노드에 배치됐는지 확인
kubectl get pods -n dropx -o wide

# 노드별 Pod 수 확인
kubectl get pods -n dropx -o wide | awk '{print $7}' | sort | uniq -c
```