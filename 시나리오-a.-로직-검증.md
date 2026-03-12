# Scenario A: 로직 및 인증 검증 (100 VU)

## 1. 성능 테스트

### 테스트 계획

**목적**: 기본 유저 플로우 전체 검증 및 응답시간 측정

**유저 시나리오**:
```
로그인 (사전 토큰) → 상품 목록 조회 → 상품 상세 조회 → 재고 선점 → 주문 확정
```

**테스트 설정**:

| 항목 | 내용 |
|------|------|
| VU | 최대 100 |
| 실행 방식 | ramping-vus: 0 → 100 → 0 (50s) |
| 토큰 | `tokens-rampup.json` 5,000개 SharedArray |
| 재고 | sneaker_id=1, 총 100개 |
| 성능 목표 | p(95) ≤ 200ms |

**thresholds**:
```javascript
thresholds: {
  'http_req_duration':        ['p(95)<200'],
  'dropx_real_error_rate':    ['rate<0.05'],
  'dropx_reserve_duration':   ['p(95)<200'],
  'dropx_confirm_duration':   ['p(95)<200'],
}
```

---

### 테스트 진행

**1차 테스트** — 초기 상태

| 메트릭 | 결과 | 목표 | 상태 |
|--------|------|------|------|
| http_req_duration p(95) | 1.72s | < 200ms | ❌ |
| dropx_detail_duration p(95) | 2.01s | - | - |
| dropx_list_duration p(95) | 1.01s | - | - |
| dropx_real_error_rate | 0.06% | < 5% | ✅ |
| checks | 100% | 100% | ✅ |

**원인 분석**: `get_sneaker_detail` 매 요청마다 DB 직접 조회. Redis 캐시 미적용.

---

**2차 테스트** — product-service detail Redis 캐시 적용
```python
# get_sneaker_detail 캐시 레이어 추가
cache_key = RedisKeyBuilder.sneaker_detail_key(sneaker_id)
cached = await self.redis.get(cache_key)
if cached:
    return SneakerDetailSchema(**json.loads(cached))
```

| 메트릭 | 1차 | 2차 | 개선율 |
|--------|-----|-----|--------|
| http_req_duration p(95) | 1.72s | 549ms | -68% |
| dropx_detail_duration p(95) | 2.01s | 586ms | -71% |
| dropx_real_error_rate | 0.06% | 0.00% | - |

**문제**: 캐시 적용 후에도 p(95) 500ms대 유지. 추가 병목 존재.

---

**3차 테스트** — Ingress 튜닝 + 캐시 워밍

변경 사항:
- Ingress proxy-buffering on
- upstream keepalive connections=100, requests=1000
- externalTrafficPolicy: Local
- 재고 리셋 시 FLUSHDB → stock 키만 삭제 (캐시 보존)
- 테스트 전 캐시 워밍

| 메트릭 | 2차 | 3차 | 개선율 |
|--------|-----|-----|--------|
| http_req_duration p(95) | 549ms | 467ms | -14% |
| dropx_confirm_duration p(95) | 155ms | 109ms | -29% |
| dropx_real_error_rate | 0.00% | 0.00% | - |

**문제**: WSL → Host → VM → Ingress 네트워크 홉 오버헤드 200~300ms 확인.

---

**4차 테스트** — k3s 내부 측정 (네트워크 오버헤드 제거)

**목적**: 외부 네트워크 오버헤드 제거 후 순수 인프라 성능 측정

| 메트릭 | 결과 | 목표 | 상태 |
|--------|------|------|------|
| http_req_duration min | **7.93ms** | - | ✅ |
| http_req_duration avg | **195ms** | - | - |
| http_req_duration p(95) | 465ms | < 200ms | ❌ |
| dropx_detail_duration p(95) | 479ms | - | - |
| dropx_reserve_duration p(95) | 241ms | - | - |
| dropx_confirm_duration p(95) | 109ms | < 200ms | ✅ |
| dropx_real_error_rate | 0.02% | < 5% | ✅ |
| checks | 100% | 100% | ✅ |

---

### 결과 및 분석

**테스트 이력 요약**:

| 차수 | 주요 변경 | http_req p(95) | 에러율 |
|------|-----------|----------------|--------|
| 1차 | 초기 상태 | 1.72s | 0.06% |
| 2차 | detail Redis 캐시 적용 | 549ms | 0.00% |
| 3차 | Ingress 튜닝 + 캐시 워밍 | 467ms | 0.00% |
| 4차 | k3s 내부 측정 | 465ms | 0.02% |

**로드가 가장 걸렸던 부분**: product-service detail API

**원인**:
1. 초기 캐시 미적용으로 매 요청 DB 직접 조회 → 1차 2.01s
2. 캐시 적용 후 개선되었으나 단일 노드 CPU 경합 잔존
3. Pod 직접 호출 시 avg=11ms → 서비스 자체 성능은 충분
4. Ingress 경유 시 200~300ms 오버헤드 추가 발생

---

## 2. 개선

### 개선 계획

| 단계 | 개선 항목 | 방법 |
|------|-----------|------|
| 1 | detail API 캐시 | Redis `sneaker:detail:{id}` 캐시 적용 |
| 2 | Ingress 튜닝 | proxy-buffering, keepalive, externalTrafficPolicy |
| 3 | 캐시 워밍 | 테스트 전 list/detail 캐시 사전 적재 |
| 4 | 멀티 노드 확장 | Ingress/Service/DB 노드 분리 |

### 성능 개선 후 기대 효과

| 개선 항목 | 현재 | 기대치 |
|-----------|------|--------|
| detail Redis 캐시 | 2.01s | < 50ms (캐시 히트) |
| Ingress 튜닝 | 549ms | 400ms대 |
| 멀티 노드 분리 | 465ms | < 200ms |

멀티 노드 환경에서 CPU 경합이 제거되면 Pod 직접 호출 성능(avg=11ms)에 근접한 결과 달성 가능.

### 적용 후 재테스트 결과

| 개선 항목 | 적용 전 | 적용 후 | 효과 |
|-----------|---------|---------|------|
| detail 캐시 | 2.01s | 586ms | -71% |
| Ingress 튜닝 | 586ms | 467ms | -14% |
| k3s 내부 측정 | 467ms | 465ms | 네트워크 홉 제거 확인 |
| **전체 개선** | **1.72s** | **465ms** | **-73%** |

---

## 3. 회고

### 초기 대비 성능 개선
```
1차 (초기): http_req p(95) = 1.72s
4차 (최종): http_req p(95) = 465ms
개선율: -73%
```

### 사이드 이펙트

- 재고 리셋 시 FLUSHDB → stock 키만 삭제로 변경 필요
  - FLUSHDB 사용 시 detail/list 캐시도 함께 삭제되어 매 테스트 캐시 미스 발생
  - stock 키만 삭제하는 방식으로 변경하여 해결

### 성능 목표 미달 원인

p(95) 200ms 미달의 근본 원인은 **단일 노드 CPU 경합**이다.
```
단일 노드 6코어에서 동시 실행:
Ingress nginx + auth + product + order + MySQL + Redis
→ CPU 경합으로 모든 서비스 동시 지연
```

Pod 직접 호출 avg=11ms로 서비스 자체 성능은 충분히 목표를 달성할 수 있음을 확인하였다.

### 향후 방향

**3노드 아키텍처 도입**으로 p(95) 200ms 달성 가능:
```
Node 1 (Ingress): nginx 전용 → 연결 처리 병목 제거
Node 2 (Service): auth/product/order → CPU 경합 제거
Node 3 (DB):      MySQL/Redis → I/O 경합 제거
```

Helm 차트 기준 `nodeSelector` 추가만으로 적용 가능하며 코드 변경은 불필요하다.