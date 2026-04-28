# Alert 정책

## Alert 계층 구조

| severity | 채널 | 의미 |
|----------|------|------|
| critical | #dropx-critical | 즉각 대응 필요. 서비스 중단 또는 데이터 정합성 위협 |
| warning | #dropx-alerts | 모니터링 강화 필요. 성능 저하 또는 리소스 임박 |

---

## PrometheusRule 전체 규칙

### dropx.critical
```yaml
- alert: OrderServiceDown
  expr: up{job="order-service"} == 0
  for: 1m
  labels:
    severity: critical
  annotations:
    summary: "Order Service 다운"
    description: "order-service Pod가 1분 이상 응답 없음"

- alert: RedisStockNegative
  expr: dropx_stock_gauge < 0
  for: 0m                  # 즉시 발화
  labels:
    severity: critical
  annotations:
    summary: "재고 음수 감지"
    description: "Redis 재고가 음수로 감소 — 즉시 확인 필요"
```

### dropx-pod-health
```yaml
- alert: DropXPodDown
  expr: up{job="dropx-services"} == 0
  for: 1m
  labels:
    severity: critical

- alert: DropXPodRestarting
  expr: rate(kube_pod_container_status_restarts_total{namespace="dropx"}[15m]) > 0
  for: 5m
  labels:
    severity: warning
```

### dropx-performance
```yaml
- alert: DropXHighLatency
  expr: >
    histogram_quantile(0.95,
      rate(http_request_duration_seconds_bucket{job="dropx-services"}[5m])
    ) > 1
  for: 5m
  labels:
    severity: warning
  annotations:
    description: "p95 응답시간 1초 초과 (현재: {{ $value }}s)"

- alert: DropXHighErrorRate
  expr: >
    rate(http_requests_total{job="dropx-services",status=~"5.."}[5m]) > 0.05
  for: 5m
  labels:
    severity: critical
  annotations:
    description: "5xx 에러율 5% 초과"
```

### dropx-resources
```yaml
- alert: DropXHighCPU
  expr: >
    rate(container_cpu_usage_seconds_total{namespace="dropx",container!=""}[5m])
    > 0.8
  for: 10m
  labels:
    severity: warning

- alert: DropXHighMemory
  expr: >
    container_memory_usage_bytes{namespace="dropx",container!=""}
    / container_spec_memory_limit_bytes{namespace="dropx",container!=""}
    > 0.9
  for: 10m
  labels:
    severity: warning
```

---

## Alertmanager 라우팅
```yaml
route:
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 10s        # 같은 그룹 Alert 묶는 대기 시간
  group_interval: 10s    # 새 Alert 추가 시 재발송 간격
  repeat_interval: 12h   # 동일 Alert 반복 알림 간격
  receiver: 'slack-notifications'
  routes:
    - match:
        severity: critical
      receiver: 'slack-critical'
    - match:
        severity: warning
      receiver: 'slack-notifications'
```

---

## Slack 알림 포맷

### warning (#dropx-alerts)
```
[FIRING] DropXHighLatency

Summary: DropX 서비스 응답 시간이 느립니다
Description: dropx/order-service-xxx의 p95 응답시간이 1초를 초과합니다 (현재: 1.24s)

Details:
  • Alert: DropXHighLatency
  • Severity: warning
  • Namespace: dropx
  • Pod: order-service-xxx
  • Started: 2026-03-03 18:30:00
```

### critical (#dropx-critical)
```
🚨 [CRITICAL] OrderServiceDown

Summary: Order Service 다운
Description: order-service Pod가 1분 이상 응답 없음

Details:
  • Alert: OrderServiceDown
  • Severity: critical
  • Namespace: dropx
  • Pod: order-service-xxx
  • Started: 2026-03-03 18:30:00
```

---

## Slack Webhook 설정

1. https://api.slack.com/apps 접속
<img width="924" height="988" alt="image" src="https://github.com/user-attachments/assets/fbb47d18-9480-4e34-a5f8-ae7a35be91c9" />

2. **Create New App** → **From scratch**
3. **Incoming Webhooks** 활성화
4. **Add New Webhook to Workspace** → 채널 선택
5. Webhook URL 복사
<img width="809" height="874" alt="image" src="https://github.com/user-attachments/assets/bec592e5-fe69-4a8b-893e-90adf6a3648d" />
<br>
<img width="742" height="857" alt="image" src="https://github.com/user-attachments/assets/73953c75-a854-45c8-95ac-d90494eeeea8" />


---

## Alert 동작 확인
```bash
# Alertmanager 상태 확인
kubectl port-forward svc/prometheus-kube-prometheus-alertmanager \
  -n monitoring 9093:9093
# http://localhost:9093

# 발화 중인 Alert 확인
kubectl port-forward svc/prometheus-kube-prometheus-prometheus \
  -n monitoring 9090:9090
# http://localhost:9090/alerts

# PrometheusRule 적용 확인
kubectl get prometheusrule -n dropx
kubectl describe prometheusrule dropx-alerts -n dropx
```

---

## Alert 임계값 설정 근거

| Alert | 임계값 | 근거 |
|-------|--------|------|
| HighLatency | p95 > 1s | 성능 목표 200ms의 5배 — 명확한 이상 신호 |
| HighErrorRate | 5xx > 5% | 정상 운영 시 0.02% — 5% 초과는 장애 수준 |
| HighCPU | > 80% | HPA 트리거(80%)와 동일 — 스케일아웃 지연 감지 |
| HighMemory | > 90% | OOMKilled 직전 단계 조기 감지 |
| PodRestarting | 15분 내 발생 | CrashLoopBackOff 조기 감지 |
| RedisStockNegative | < 0 즉시 | Lua Script 우회 가능성 — 즉각 대응 |