# UI 대시보드

> DropX 웹 프론트엔드의 주요 화면 구성을 정리한 문서입니다.
> **Tech Stack**: React + Next.js + Tailwind CSS + Recharts

---

## 1. 홈 — Drop Landing

**목적**: 드롭 이벤트 진입 유도 및 실시간 재고 상황 가시화

<img width="1793" height="906" alt="image" src="https://github.com/user-attachments/assets/e0342e51-69a7-43a8-a37a-bd9270b1ba32" />

| 컴포넌트 | 설명 |
|---------|------|
| 히어로 배너 | 드롭 이벤트 안내, 실시간 남은 수량, LIVE 배지 |
| 상품 카드 | 이미지, 가격, 사이즈 옵션, 실시간 재고 수 |
| 구매 버튼 | 재고 소진 시 즉시 SOLD OUT 배지로 전환 |

---

## 2. 상품 상세 — Drop Detail

**목적**: 사용자 구매 요청 시 Redis Lua Script 원자적 재고 선점 수행

![상품 상세 화면 — 구매 버튼 활성 상태](이미지_경로)

![상품 상세 화면 — 품절 상태](이미지_경로)

| 단계 | 설명 |
|------|------|
| 1 | `[구매하기]` 클릭 |
| 2 | `POST /api/orders/reserve` 호출 (Redis Atomic Decr) |
| 3 | 성공 → 주문 확정 / 실패 → 품절 메시지 노출 |

---

## 3. 주문 결과

**목적**: 최종 주문 처리 결과 확인 및 MySQL 영속성 저장 증명

![주문 완료 화면 — CONFIRMED 상태](이미지_경로)

- 주문번호 (ORD-xxxx) 및 `CONFIRMED` 상태 표시
- `POST /api/orders/confirm` 처리 완료 후 노출

---

## 4. 내 주문 내역

**목적**: MySQL에 저장된 주문 데이터 조회 — 영속성 계층 증명

![내 주문 내역 화면](이미지_경로)

---

## 5. 관리자 대시보드

**목적**: 시스템 관측성(Observability) 및 인프라 운영 능력 실시간 증명

![관리자 대시보드 — KPI 카드 + 실시간 그래프](이미지_경로)

| 컴포넌트 | 설명 |
|---------|------|
| KPI 카드 | 현재 RPS, 성공률, p95 응답시간, Redis 잔여 재고 |
| 실시간 그래프 | HPA Pod 수 변화 추이, Redis Ops/sec (Recharts) |
| 서비스 상태 | auth / product / order Pod Health |

---

## 6. Pod 제어 — Kill Pod

**목적**: 장애 주입 및 Self-healing 시연

![Pod 제어 화면 — Kill Pod 버튼](이미지_경로)

![Pod 제어 화면 — Self-healing 복구 완료](이미지_경로)

**데모 시나리오**

| 단계 | 설명 |
|------|------|
| 1 | k6 부하 테스트로 트래픽 유입 (order-service 5 Pod 확장 상태) |
| 2 | `[Kill Pod]` 버튼으로 실행 중인 Order Pod 임의 제거 |
| 3 | 쿠버네티스 Self-healing — 새 Pod 즉시 생성 |
| 4 | Pod 종료 중에도 주문 성공률 유지 확인 |

---

## 7. 재고 모니터링

**목적**: Redis(속도)와 MySQL(영속성) 간 재고 정합성 실시간 가시화

![재고 모니터링 화면 — 정합성 OK 상태](이미지_경로)

![재고 모니터링 화면 — MISMATCH 상태](이미지_경로)

| 항목 | 설명 |
|------|------|
| Redis 재고 | 현재 선점 가능한 수량 |
| MySQL 재고 | DB에 확정된 수량 |
| 정합성 상태 | ✅ OK (일치) / ❌ MISMATCH (불일치) |
| 정합성 로그 | CronJob 보정 이력 테이블 |