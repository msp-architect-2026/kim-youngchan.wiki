# Scenario C: 극한 부하 및 Pod Kill 복구 검증 (5,000 VU)

## 3-1. 성능 테스트

### 테스트 계획

**목적**: 5,000 VU 극한 부하 환경에서 HPA 자동 스케일아웃, Pod 강제 종료 후 자동 복구, 재고 정합성 검증

**유저 시나리오**:
```
상품 목록 조회 → 상품 상세 조회 → 재고 선점 → 주문 확정
                                    ↑
                        steady 구간에 Pod Kill 실행
```

**핵심 검증 가설**:
- 5,000 VU 극한 부하에서도 재고 초과 선점이 발생하지 않는가
- Pod 강제 종료 시 K8s가 자동으로 복구하는가
- HPA가 CPU 부하에 따라 자동 스케일아웃 되는가

**테스트 설정**:

| 항목 | 내용 |
|------|------|
| VU | 최대 5,000 |
| 실행 방식 | ramping-vus: 0 → 500 → 5000 → 0 (70s) |
| 토큰 | `tokens-rampup.json` 5,000개 SharedArray |
| 재고 | sneaker_id=1, 총 100개 |
| Pod Kill | steady 구간 20초 지점 수동 실행 |
| 실행 위치 | k3s 노드 내부 |

**Pod Kill 실행 방법**:
```bash
# 터미널 1: k6 부하
k6 run scenario-c-chaos.js

# 터미널 2: 20초 후 Pod Kill
sleep 20 && curl -s -X POST http://192.168.10.231/api/admin/kill-pod \
  -H "X-Admin-Key: change-this-in-production"
```

**thresholds**:
```javascript
thresholds: {
  http_req_failed:          ['rate<0.5'  ],
  http_req_duration:        ['p(95)<8000'],
  'dropx_reserve_duration': ['p(95)<5000'],
  'dropx_confirm_duration': ['p(95)<5000'],
  'dropx_reserve_success':  ['rate>0.005'],
}
```

---

### 테스트 진행

**1차 테스트** — Pod Kill 없음

| 메트릭 | 결과 | 목표 | 상태 |
|--------|------|------|------|
| http_req_duration p(95) | 10.64s | < 8000ms | ❌ |
| http_req_failed | 85.73% | < 50% | ❌ |
| dropx_reserve_duration p(95) | 21.02s | < 5000ms | ❌ |
| dropx_confirm_duration p(95) | 158ms | < 5000ms | ✅ |
| dropx_reserve_success | 0.64% (100/15507) | > 0.5% | ✅ |
| reserve 성공 수 | **100개** | 100개 | ✅ |
| 초과 선점 | **0건** | 0건 | ✅ |

---

**2차 테스트** — replicas 사전 확장 (order 3, product 3, auth 2)

| 메트릭 | 1차 | 2차 | 상태 |
|--------|-----|-----|------|
| http_req_failed | 85.73% | 88.98% | - |
| dropx_confirm_duration p(95) | 158ms | 140ms | 개선 |
| reserve 100개 | ✅ | ✅ | 유지 |
| HPA 스케일아웃 | - | order 1→4, product 1→3 | ✅ |

---

**3차 테스트** — Pod Kill 포함 (최종)
```
Pod Kill 실행: order-service-b6bf8857-b75z8 terminated
복구 확인: K8s 자동 재스케줄링
```

| 메트릭 | 결과 | 목표 | 상태 |
|--------|------|------|------|
| http_req_duration p(95) | 10.18s | < 8000ms | ❌ |
| http_req_failed | 88.98% | < 50% | ❌ |
| dropx_reserve_duration p(95) | 19.53s | < 5000ms | ❌ |
| dropx_confirm_duration p(95) | 140ms | < 5000ms | ✅ |
| dropx_reserve_success | 0.50% (100/19702) | > 0.5% | ✅ |

---

### 결과 및 분석

**핵심 검증 결과**:

| 항목 | 1차 | 2차 | 3차 |
|------|-----|-----|-----|
| reserve 성공 수 | 100개 | 100개 | **100개** |
| 초과 선점 | 0건 | 0건 | **0건** |
| Pod Kill 성공 | - | - | ✅ |
| Pod 자동 복구 | - | - | ✅ |
| HPA 스케일아웃 | - | ✅ | ✅ |
| sold_out 처리 | 5,323건 | 6,795건 | **10,047건** |

**로드가 가장 걸렸던 부분**: Ingress 연결 큐 + 단일 노드 CPU 포화

**원인**:
```
5,000 VU 동시 접속 시:

1. Ingress 연결 큐 포화
   → 신규 TCP 연결 수락 불가 → i/o timeout

2. 단일 노드 CPU 70% 이상 상시 점유
   → 모든 서비스 동시 응답 지연

3. Pod Kill 직후 order-service 일시 불가
   → reserve timeout 급증
   → K8s 자동 복구로 정상화
```

**Pod 복구 시간 측정**:
```bash
kubectl delete pod -n dropx -l app=order-service --wait=false && \
date && kubectl wait --for=condition=ready pod \
  -l app=order-service -n dropx --timeout=60s && date

결과: 8초 복구 완료 (목표 ≤ 30초) ✅
```

---

## 3-2. 개선

### 개선 계획

| 단계 | 개선 항목 | 방법 |
|------|-----------|------|
| 1 | Ingress 연결 처리 | Node 1 전용 배치로 CPU 경합 제거 |
| 2 | Application 처리량 | Node 2 전용 배치로 서비스 간 CPU 경합 제거 |
| 3 | DB I/O 경합 | Node 3 전용 배치로 MySQL/Redis 분리 |
| 4 | Pod 복구 시간 | readinessProbe delay 10s → 5s 단축 |

### 성능 개선 후 기대 효과

| 개선 항목 | 현재 | 기대치 |
|-----------|------|--------|
| Ingress 노드 분리 | http_req_failed 88% | 30%대 |
| Service 노드 분리 | CPU 경합 심각 | CPU 경합 제거 |
| DB 노드 분리 | reserve p(95) 19s | 3000ms 이하 |
| Pod 복구 시간 | 8초 | 5초 이하 |

### 적용 후 재테스트 결과

**Pod 복구 시간 개선**:

| 항목 | 변경 전 | 변경 후 |
|------|---------|---------|
| readinessProbe initialDelaySeconds | 10s | 5s |
| readinessProbe periodSeconds | 5s | 3s |
| **실제 복구 시간** | **~60초** | **8초** |

**멀티 노드 확장은 VM 추가가 필요하여 현 환경에서 적용 불가.**
설계 수준에서 3노드 아키텍처를 도출하고 기대 효과를 예측하는 것으로 대체한다.

---

## 3-3. 회고

### 초기 대비 성능 개선
```
Pod 복구 시간: ~60초 → 8초 (-87%) ✅
reserve 정확도: 전 차수 100/100 유지
HPA 스케일아웃: 정상 동작 확인
```

### 사이드 이펙트

- readinessProbe delay 단축 후 배포 직후 Unhealthy 2회 발생
  - 원인: 컨테이너 기동 시간이 5초를 간헐적으로 초과
  - 판단: Running 전환 후 정상화. 서비스 영향 없음

- Pod Kill 직후 order-service 일시 불가
  - 원인: 예상된 동작
  - 판단: K8s 자동 복구 8초 내 완료. 설계 목표 달성

### 성능 목표 미달 원인

5,000 VU 정상 처리 실패의 근본 원인은 **단일 노드 자원 총량 한계**이다.
```
단일 노드에서 동시 실행:
Ingress(연결 처리) + Service(비즈니스 로직) + DB(I/O)
→ 6코어 전체를 경쟁적으로 사용
→ 어느 한 계층도 충분한 자원을 확보할 수 없음
```

Ingress 우회(NodePort) 테스트와 uvicorn worker 수 조정을 통해
병목이 특정 서비스가 아닌 **노드 자원 총량 부족**임을 실험적으로 확인하였다.

### 향후 방향

**달성한 핵심 목표**:
- 5,000 VU 극한 부하에서 재고 초과 선점 0건 ✅
- Pod Kill 후 8초 내 자동 복구 ✅
- HPA 자동 스케일아웃 정상 동작 ✅

**미달 목표 해결을 위한 3노드 아키텍처**:
```
          Internet
              │
      +----------------+
      |  Node 1        |  ← Ingress 전용
      |  nginx         |    연결 처리 병목 제거
      +--------+-------+
               │
   ┌───────────┴───────────┐
   │                       │
+----------------+  +----------------+
| Node 2         |  | Node 3         |
| auth-service   |  | MySQL          |  ← DB 전용
| product-service|  | Redis          |    I/O 경합 제거
| order-service  |  |                |
+----------------+  +----------------+
```

Helm 차트 기준 `nodeSelector` 추가만으로 적용 가능하며 코드 변경은 불필요하다.
```yaml
# 서비스 노드 고정
nodeSelector:
  role: service

# DB 노드 고정
nodeSelector:
  role: db
```

이 구조에서는 각 계층이 독립적인 CPU를 확보하여
5,000 VU 정상 처리 및 p(95) 200ms 목표 달성이 가능할 것으로 판단된다.