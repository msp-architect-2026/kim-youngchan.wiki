# Grafana 대시보드

## 접근
```bash
# External IP 확인
kubectl get svc -n monitoring prometheus-grafana
# EXTERNAL-IP: 192.168.10.235

# 초기 비밀번호
kubectl get secret -n monitoring prometheus-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d
```

| 항목 | 값 |
|------|-----|
| URL | http://192.168.10.235 |
| 사용자 | admin |
| 비밀번호 | dropx1234 (values.yaml 설정) |

---

## 대시보드 Import

1. Grafana 접속 → 좌측 메뉴 → **Dashboards** → **Import**
2. **Upload dashboard JSON file** → `dropx-dashboard.json` 업로드
3. Datasource → **Prometheus** 선택 → **Import**

---

## 대시보드 패널 구성

### Row 1: Overview

| 패널 | 쿼리 | 시각화 |
|------|------|--------|
| Total RPS | `sum(rate(http_requests_total[1m]))` | Stat |
| p95 Latency | `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))` | Stat |
| Error Rate | `rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m])` | Stat |
| Active Reservations | `active_reservations` | Stat |

### Row 2: Order Pipeline

| 패널 | 쿼리 | 시각화 |
|------|------|--------|
| Reserve 성공/실패/충돌 | `rate(order_reserve_total[5m])` by status | Time series |
| Confirm 성공/실패 | `rate(order_confirm_total[5m])` by status | Time series |
| Stock Operations (차감/롤백) | `rate(stock_operations_total[5m])` by operation | Time series |
| Order Totals | `sum(order_reserve_total)` / `sum(order_confirm_total)` | Stat |

### Row 3: HTTP Performance

| 패널 | 쿼리 | 시각화 |
|------|------|--------|
| 서비스별 RPS | `rate(http_requests_total[1m])` by pod | Time series |
| 엔드포인트별 p95 | `histogram_quantile(0.95, rate(...bucket[5m]))` by endpoint | Time series |
| HTTP Status Codes | `rate(http_requests_total[5m])` by status | Bar chart |

### Row 4: Pod Resources

| 패널 | 쿼리 | 시각화 |
|------|------|--------|
| Pod Memory | `container_memory_usage_bytes{namespace="dropx"}` | Time series |
| Pod CPU | `rate(container_cpu_usage_seconds_total{namespace="dropx"}[5m])` | Time series |
| Order Pod 수 | `kube_deployment_status_replicas{namespace="dropx",deployment="order-service"}` | Stat |
| Pod Restarts | `kube_pod_container_status_restarts_total{namespace="dropx"}` | Stat |

---

## Grafana 리소스 설정
```yaml
grafana:
  enabled: true
  replicas: 1
  adminPassword: "dropx1234"
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 300m
      memory: 256Mi
  service:
    type: LoadBalancer
  persistence:
    enabled: true
    storageClassName: local-path
    size: 2Gi
```

---

## 재고 현황 패널

재고 상태를 실시간으로 모니터링하는 전용 패널:

### 패널 1: 활성 선점 수
```promql
active_reservations
```
- Gauge: 현재 TTL 내 선점 중인 수량
- 임계값: 50 이상 → 노란색, 80 이상 → 빨간색

### 패널 2: 재고 차감 vs 롤백 비율
```promql
# 차감
rate(stock_operations_total{operation="reserve", result="success"}[5m])

# 롤백 (MySQL 트랜잭션 실패로 인한 복구)
rate(stock_operations_total{operation="rollback", result="success"}[5m])
```

롤백 비율이 높으면 MySQL 트랜잭션 실패가 빈발하는 신호.

### 패널 3: 재고 소진 감지
```promql
rate(order_reserve_total{status="out_of_stock"}[1m])
```

`out_of_stock` 비율이 급등하면 재고 소진 드롭 이벤트 진행 중.

### 패널 4: 중복 선점 시도
```promql
rate(order_reserve_total{status="duplicate"}[5m])
```

동일 사용자의 중복 선점 시도 횟수.
정상 드롭 시 소폭 발생하며, 급등 시 재시도 루프 의심.