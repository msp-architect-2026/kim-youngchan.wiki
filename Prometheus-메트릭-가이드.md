# Prometheus 메트릭 가이드

## 구성 개요

| 컴포넌트 | 역할 | 설치 방식 |
|----------|------|-----------|
| kube-prometheus-stack | Prometheus + Grafana + Alertmanager | Helm |
| metrics-server | HPA CPU 기준 | kubectl apply |
| ServiceMonitor | Pod 자동 수집 설정 | Helm chart 포함 |
| PrometheusRule | Alert 규칙 | Helm chart 포함 |

---

## 설치
```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
helm repo update

kubectl create namespace monitoring

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --values dropx-chart/monitoring/prometheus-values.yaml \
  --timeout 10m \
  --wait
```

설치 확인:
```bash
kubectl get pods -n monitoring
kubectl get crd | grep monitoring.coreos.com
```

업그레이드:
```bash
helm upgrade prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f dropx-chart/monitoring/prometheus-values.yaml
```

---

## Prometheus 설정 (prometheus-values.yaml)
```yaml
prometheus:
  prometheusSpec:
    replicas: 1
    retention: 7d
    retentionSize: "5GB"
    resources:
      requests:
        cpu: 200m
        memory: 512Mi
      limits:
        cpu: 500m
        memory: 1Gi
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: local-path
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 5Gi
```

비활성화 항목 (k3s 단일 노드 미지원):
```yaml
kubeEtcd:
  enabled: false
kubeControllerManager:
  enabled: false
kubeScheduler:
  enabled: false
kubeProxy:
  enabled: false
```

---

## ServiceMonitor

Pod annotation 기반 자동 수집 대신
ServiceMonitor CRD로 수집 대상을 선언한다:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: dropx-services
  namespace: dropx
  labels:
    release: prometheus   # kube-prometheus-stack이 인식하는 레이블
spec:
  selector:
    matchLabels:
      app.kubernetes.io/part-of: dropx  # 모든 dropx 서비스 자동 포함
  namespaceSelector:
    matchNames:
      - dropx
  endpoints:
    - port: metrics   # Service spec.ports[name=metrics] → 8001
      path: /metrics
      interval: 15s
```

각 서비스 K8s Service에 `metrics` 포트가 정의되어 있어야 한다:
```yaml
ports:
  - name: http
    port: 80
    targetPort: 8000
  - name: metrics
    port: 8001
    targetPort: 8001
```

---

## 수집 대상 확인
```bash
# Prometheus targets 확인
kubectl port-forward svc/prometheus-kube-prometheus-prometheus \
  -n monitoring 9090:9090

# http://localhost:9090/targets
# dropx-services 항목에서 3개 서비스 UP 확인

# 메트릭 직접 확인
kubectl exec -n monitoring \
  $(kubectl get pods -n monitoring \
    -l app.kubernetes.io/name=prometheus -o name | head -1) \
  -c prometheus -- \
  wget -qO- http://{pod-ip}:8001/metrics
```

---

## 듀얼 포트 서빙 방식

서비스별로 메트릭 포트(8001) 서빙 방식이 다르다:

| 서비스 | 방식 |
|--------|------|
| auth-service | `asyncio.create_task(_serve_metrics())` — uvicorn 내부 태스크 |
| product-service | `start.sh` — hypercorn 백그라운드 프로세스 |
| order-service | `metrics.py` FastAPI 앱 — 별도 uvicorn 프로세스 |

모두 포트 8000(API)과 포트 8001(메트릭)을 분리하여 서빙한다.
메트릭 포트는 ClusterIP로만 노출되며 외부 접근 불가.