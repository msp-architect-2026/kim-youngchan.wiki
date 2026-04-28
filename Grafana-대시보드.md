# Grafana 대시보드

> DropX 운영 모니터링을 위한 실시간 메트릭 대시보드입니다.
> kube-prometheus-stack으로 배포된 Grafana에 커스텀 대시보드를 구성했습니다.

---

## 접근 정보

| 항목 | 값 |
|------|-----|
| URL | http://192.168.10.235 |
| 사용자 | admin |
| 비밀번호 | values.yaml에서 설정 (`adminPassword`) |

```bash
# 비밀번호 확인
kubectl get secret -n monitoring prometheus-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d
```

---

## 대시보드 Import

1. Grafana 접속 → 좌측 메뉴 → **Dashboards** → **Import**
2. **Upload dashboard JSON file** → `dropx-dashboard.json` 업로드
3. Datasource → **Prometheus** 선택 → **Import**

---

## 대시보드 구성

<img width="1775" height="860" alt="image" src="https://github.com/user-attachments/assets/72ece3fb-144f-425c-8095-914eb49e44ec" />

대시보드는 4개 Row로 구성됩니다.

### Row 1 · Overview

서비스 전체 상태를 한눈에 파악하는 핵심 지표입니다.

<img width="1495" height="199" alt="image" src="https://github.com/user-attachments/assets/46670b98-492a-4f31-ad18-7272e6c20e93" />


| 패널 | 설명 | 쿼리 |
|------|------|------|
| Total RPS | 전체 초당 요청 수 | `sum(rate(http_requests_total[1m]))` |
| p95 Latency | 상위 5% 응답시간 | `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))` |
| Error Rate | 5xx 오류 비율 | `rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m])` |
| Active Reservations | 현재 TTL 내 선점 중인 수량 | `active_reservations` |

---

### Row 2 · Order Pipeline

주문 처리 흐름의 각 단계별 성공/실패를 추적합니다.
드롭 이벤트 중 병목 구간을 실시간으로 파악할 수 있습니다.

<img width="1485" height="607" alt="image" src="https://github.com/user-attachments/assets/70d6868e-e9ac-4147-a641-bc7ee78670aa" />

| 패널 | 설명 |
|------|------|
| Reserve 성공/실패/충돌 | Redis Lua Script 처리 결과별 rate |
| Confirm 성공/실패 | MySQL 트랜잭션 완료 결과 |
| Stock Operations | 재고 차감(reserve) vs 롤백(rollback) 비율 |
| Order Totals | 누적 Reserve / Confirm 카운트 |

> 롤백 비율이 높게 나타날 경우 MySQL 트랜잭션 실패가 빈발하는 신호입니다.

---

### Row 3 · HTTP Performance

서비스별, 엔드포인트별 응답 성능을 분석합니다.
<img width="1490" height="600" alt="image" src="https://github.com/user-attachments/assets/bf28de79-a7ad-41e6-8852-b346f1c8b2c7" />


| 패널 | 설명 |
|------|------|
| 서비스별 RPS | auth / product / order Pod별 요청 분산 |
| 엔드포인트별 p95 | `/api/orders/reserve` 등 핵심 엔드포인트 응답시간 |
| HTTP Status Codes | 200 / 4xx / 5xx 분포 |

---

### Row 4 · Pod Resources

<img width="1498" height="481" alt="image" src="https://github.com/user-attachments/assets/c64b43e8-aea5-4006-b81e-13b163280359" />


| 패널 | 설명 |
|------|------|
| Pod Memory Usage | dropx 네임스페이스 컨테이너별 메모리 |
| Pod CPU Usage | 컨테이너별 CPU 사용량 |
| Order Service Pods | order-service 현재 replica 수 (HPA 연동) |
| Pod Restarts | 재시작 누적 횟수 |

> Pod Restarts 수치는 개발 과정 중 반복 배포로 인한 누적값입니다.

---

## 재고 현황 패널

재고 상태를 실시간으로 추적하는 전용 패널입니다.
드롭 이벤트 진행 중 재고 소진 시점을 감지하는 데 활용합니다.

| 패널 | 의미 | 임계값 |
|------|------|--------|
| Active Reservations | 현재 TTL 내 선점 수 | 50↑ 노란색 / 80↑ 빨간색 |
| 재고 차감 vs 롤백 비율 | 롤백 급등 시 MySQL 트랜잭션 실패 신호 | — |
| 재고 소진 감지 | `out_of_stock` rate 급등 시 드롭 이벤트 종료 임박 | — |
| 중복 선점 시도 | 동일 사용자 중복 시도, 급등 시 재시도 루프 의심 | — |

---

## Grafana 리소스 설정

`dropx-chart/monitoring/prometheus-values.yaml`에서 관리합니다.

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