# Scenario A: 로직 및 인증 검증 (100 VU)

## 테스트 개요

| 항목 | 내용 |
|------|------|
| 목표 VU | 100 |
| 실행 방식 | ramping-vus: 0 → 100 → 0 (50s) |
| 토큰 | `tokens-rampup.json` 5,000개 (SharedArray) |
| 테스트 흐름 | list → detail → reserve → confirm |

**테스트 목적**
- 100 VU 소규모 부하에서 전체 API 로직 정상 동작 여부 확인
- JWT 인증 프로세스 안정성 검증
- reserve/confirm 비즈니스 로직 (Redis 재고 선점, DB 주문 확정) 검증

---

## 1차 테스트 결과 ❌

**실행 일자**: 2026-03-11

### 결과 요약

| 메트릭 | 결과 | 목표 | 상태 |
|--------|------|------|------|
| checks | 100% (3502/3502) | 100% | ✅ |
| dropx_real_error_rate | 0.06% | < 5% | ✅ |
| dropx_reserve_duration p(95) | 59ms | - | - |
| dropx_confirm_duration p(95) | 69ms | - | - |
| dropx_list_duration p(95) | 1.01s | - | ⚠️ |
| dropx_detail_duration p(95) | 2.01s | - | ⚠️ |
| http_req_duration p(95) | **1.72s** | < 1000ms | ❌ |

### 상세 수치
```
checks_total.......: 3502    69.808475/s
checks_succeeded...: 100.00%

dropx_confirm_duration: avg=37ms  p(95)=69ms
dropx_detail_duration:  avg=1.2s  p(95)=2.01s   ← 병목
dropx_list_duration:    avg=669ms p(95)=1.01s
dropx_reserve_duration: avg=30ms  p(95)=59ms
dropx_real_error_rate:  0.06% (1/1651)
dropx_sold_out:         1508 (재고 소진 - 정상)
http_req_duration:      avg=621ms p(95)=1.72s    ← threshold 초과
iterations:             1609
```

---

## 원인 분석

### 1. Product Detail API 병목 (주원인)

`dropx_detail_duration` p(95) = **2.01s**

- Redis 캐시 워밍(Warm-up) 미적용 상태
- 100 VU 동시 요청이 전부 DB로 직접 전달
- product-service 캐시 히트율 0% 추정

### 2. 재고 선점/확정은 정상

- `dropx_reserve_duration` p(95) = 59ms ✅
- `dropx_confirm_duration` p(95) = 69ms ✅
- Redis Lua Script 원자적 재고 차감 정상 동작
- 1508건 재고 소진(409) → 정상 비즈니스 로직으로 처리

---

## 후속 조치 (Action Plan)

| 항목 | 내용 | 상태 |
|------|------|------|
| Redis 캐시 키 확인 | `sneaker:*` 키 존재 여부 | 🔄 진행 중 |
| Cache Warm-up 적용 | 테스트 전 상품 데이터 Redis 선적재 | ⏳ |
| product-service 캐시 히트율 확인 | Prometheus 메트릭 확인 | ⏳ |

---

## 다음 단계

- [ ] Redis 캐시 확인 및 Warm-up 적용 후 **2차 테스트** 진행
- [ ] `http_req_duration` p(95) < 1000ms 달성 목표

---

## 2차 테스트 결과 ✅ PASS

**실행 일자**: 2026-03-11  
**개선 사항**: product-service `get_sneaker_detail` Redis 캐시 적용

### 결과 요약

| 메트릭 | 1차 | 2차 | 상태 |
|--------|-----|-----|------|
| http_req_duration p(95) | 1.72s | **549ms** | ✅ |
| dropx_detail_duration p(95) | 2.01s | **586ms** | ✅ |
| dropx_list_duration p(95) | 1.01s | **578ms** | ✅ |
| dropx_reserve_duration p(95) | 59ms | 314ms | ✅ |
| dropx_confirm_duration p(95) | 69ms | 155ms | ✅ |
| dropx_real_error_rate | 0.06% | **0.00%** | ✅ |
| checks | 100% | 100% | ✅ |

### 상세 수치
```
checks_total.......: 6728    133.005365/s
checks_succeeded...: 100.00%

dropx_confirm_duration: avg=67ms   p(95)=155ms
dropx_detail_duration:  avg=274ms  p(95)=586ms
dropx_list_duration:    avg=266ms  p(95)=578ms
dropx_reserve_duration: avg=92ms   p(95)=314ms
dropx_real_error_rate:  0.00% (0/3264)
dropx_sold_out:         3124 (재고 소진 - 정상)
http_req_duration:      avg=209ms  p(95)=549ms  ← threshold 통과
iterations:             3224
```

### 개선 분석

**원인**: `get_sneaker_detail`이 매 요청마다 DB 조회 수행  
**조치**: Redis detail 캐시 적용 (`sneaker:detail:{sneaker_id}`)
```
캐시 적용 전 후 비교
detail p(95): 2.01s → 586ms  (-71%)
http_req p(95): 1.72s → 549ms  (-68%)
에러율: 0.06% → 0.00%
```

**캐시 동작 확인**
```bash
$ kubectl exec -i redis-0 -n dropx -- redis-cli KEYS "sneaker:detail:*"
sneaker:detail:1
```

---

## Scenario A 최종 결론 ✅ PASS

| 항목 | 결과 |
|------|------|
| checks | 100% (6728/6728) |
| 실제 에러율 | 0.00% |
| http_req_duration p(95) | 549ms (< 1000ms) |
| 재고 선점 로직 | 정상 (Redis Lua Script) |
| 재고 소진 처리 | 정상 (409 → 비실패 처리) |