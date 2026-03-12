## 2. 설계 리소스 vs 실제 리소스
 
### 설계 (초기 리소스 예산)
 
| 서비스 | CPU Request | CPU Limit | Memory Request | Memory Limit |
|--------|------------|-----------|----------------|--------------|
| auth-service × 1 | 200m | 500m | 256Mi | 512Mi |
| product-service × 1 | 250m | 500m | 256Mi | 512Mi |
| order-service × 1 | 400m | 1200m | 384Mi | 768Mi |
| MySQL × 1 | 500m | 1000m | 768Mi | 1536Mi |
| Redis × 1 | 200m | 500m | 256Mi | 512Mi |
| **합계 (min)** | **1550m** | **3700m** | **1920Mi** | **3840Mi** |
 
**설계 근거:** 단일 노드 10Gi 내 여유 배치, HPA minReplicas: 2, maxReplicas: 5
 
---
 
### 이행 (실제 리소스 현황)
 
| 서비스 | CPU Request | CPU Limit | Memory Request | Memory Limit | 변경 이유 |
|--------|------------|-----------|----------------|--------------|---------|
| auth-service × 1 | 200m | **800m** | 256Mi | 512Mi | 부하테스트 중 소폭 상향 |
| product-service × 1 | 300m | **1000m** | 256Mi | 512Mi | workers 4로 증가 대응 |
| order-service × 1 | 400m | **2000m** | 384Mi | 768Mi | CPU 포화 실측 후 상향 |
| MySQL × 1 | 500m | **1500m** | 768Mi | 1536Mi | 안정적 운영 확인 후 조정 |
| Redis × 1 | 200m | 500m | 256Mi | 512Mi | 변경 없음 |
| **합계 (min)** | **1600m** | **5800m** | **1920Mi** | **3840Mi** | - |
 
**order-service 2000m 상향 근거:**
 
```
Scenario B 부하 중 실측:
CPU 사용: 991m / 1200m (83%) → Throttling 발생
→ reserve 처리 지연
→ limit 2000m 상향
→ 실제 최대 사용: ~1400m (여유 확보)
```
 
**product-service 1000m 유지 근거:**
 
```
workers=1: CPU ~250m
workers=4: CPU ~555m (Scenario B 기준)
→ limit 1000m 충분한 여유 → 유지
```
 
**HPA 설정 변경:**
 
| 항목 | 설계 | 이행 | 변경 이유 |
|------|------|------|---------|
| minReplicas | 2 | 3 | 고가용성 확보 |
| maxReplicas | 5 | 10 | 5개 replica로 5,000 VU 처리 불가 |
| CPU 트리거 | 70% | 60% | 70%에서 시작 → 너무 늦음 |
| scaleUp 정책 | 기본 | Percent: 100 / 15s | 빠른 스케일업 |
 
**HPA 실제 동작 데이터 (Scenario C):**
 
```
order-service:
  1 Pod → 4 Pod (CPU 80% 초과 후 약 45초)
  CPU per Pod: ~350m (4개 합산 ~1400m)
 
product-service:
  1 Pod → 3 Pod (CPU 80% 초과 후 약 45초)
  CPU per Pod: ~370m (3개 합산 ~1110m)
 
auth-service:
  스케일아웃 미발생 (토큰 사전 발급으로 로그인 부하 없음)
```
 
**HPA 최대 스케일아웃 시 총 리소스:**
 
```
order × 5:   400m × 5 = 2000m Request
product × 5: 300m × 5 = 1500m Request
auth × 3:    200m × 3 = 600m  Request
→ 총 Request: 4100m / 6코어 (68%)
```
 
---