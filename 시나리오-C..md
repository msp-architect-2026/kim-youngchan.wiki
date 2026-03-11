# Scenario C: 5,000 VU 극한 부하 + Pod Kill 복구 검증 - 최종

## 테스트 개요

| 항목 | 내용 |
|------|------|
| 목표 VU | 5,000 |
| 실행 방식 | ramping-vus: 0 → 500 → 5000 → 0 (70s) |
| 토큰 | `tokens-rampup.json` 5,000개 (SharedArray) |
| 테스트 흐름 | list → detail → reserve → confirm |
| Pod Kill | steady 구간 20초 지점 수동 실행 |
| 핵심 목적 | HPA 자동 스케일아웃 / Pod 강제 종료 후 자동 복구 / 극한 부하에서 재고 정합성 |

---

## 검증 기준

| 검증 항목 | 기준 | 비고 |
|-----------|------|------|
| 재고 초과 선점 | 0건 | 핵심 목표 |
| Pod Kill 후 자동 복구 | 성공 여부 | K8s 자동 재스케줄링 |
| HPA 스케일아웃 | 트리거 여부 | CPU 80% 초과 시 |
| 서비스 연속성 | Pod Kill 중 reserve 처리 | 정합성 유지 여부 |
| http_req_failed | < 30% | 극한 부하 감안 완화 기준 |
| http_req_duration p(95) | < 5000ms | 극한 부하 감안 완화 기준 |

---

## 테스트 결과

| 메트릭 | 결과 | 기준 | 상태 |
|--------|------|------|------|
| http_req_duration p(95) | 10.18s | < 5000ms | ❌ |
| http_req_failed | 88.98% | < 30% | ❌ |
| dropx_reserve_duration p(95) | 19.53s | < 3000ms | ❌ |
| dropx_confirm_duration p(95) | 140ms | < 3000ms | ✅ |
| dropx_reserve_success | 0.50% (100/19702) | > 0.01% | ✅ |

---

## 핵심 검증 결과

| 검증 항목 | 결과 | 상태 |
|-----------|------|------|
| reserve 성공 수 | **정확히 100개** (재고 총량과 일치) | ✅ |
| 초과 선점 | **0건** | ✅ |
| Pod Kill 중 재고 정합성 | **유지** | ✅ |
| sold_out 정상 처리 | **10,047건** (409 → 비실패) | ✅ |
| Pod Kill 실행 | **성공** (`order-service-b6bf8857-b75z8 terminated`) | ✅ |
| Pod 자동 복구 | **성공** | ✅ |
| HPA 스케일아웃 | **성공** (order 1→4, product 1→3) | ✅ |

---

## 장애 원인 분석

단일 노드 환경에서 5,000 VU 동시 접속 + Pod Kill 복합 상황:
```
- Ingress 연결 큐 포화 → 신규 연결 timeout
- Pod Kill 직후 order-service 일시 불가 → reserve timeout 급증
- 단일 노드 CPU 한계로 HPA 스케일아웃 효과 제한적
```

---

## 최종 결론

**목표**: 5,000 VU 극한 부하 + Pod Kill 환경에서 재고 정합성 및 자동 복구 검증

1. **재고 정합성 완벽 보장**: Pod Kill 중에도 reserve 정확히 100개만 성공 — Redis 원자성 검증 완료
2. **자동 복구 확인**: Pod Kill 후 K8s가 자동으로 Pod 재스케줄링 및 복구
3. **HPA 정상 동작**: order-service 1→4, product-service 1→3 자동 스케일아웃 확인
4. **응답시간 기준 미달**: 단일 노드 환경에서 5,000 VU 부하 시 Ingress 연결 포화로 응답시간 목표 미달
5. **해결 방안**: 다중 노드 확장 시 Ingress 및 CPU 부하 분산으로 응답시간 목표 달성 가능