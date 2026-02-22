# 🧪 Performance Test & Scenarios

본 프로젝트는 k6를 활용하여 세 가지 시나리오를 검증했습니다.

### 🔴 Scenario: 드롭 이벤트 (Traffic Spike)
- **상황**: 오후 8시, 5,000명 유저가 300개 재고를 동시 구매 시도
- **대응**: MetalLB 진입 → HPA 확장 → Redis 차감으로 DB 부하 차단
- **결과**: 재고 300개 정확히 소진, 시스템 다운 없음.

### 🟡 Scenario: 장애 복구 (Chaos Test)
- **상황**: 부하 상황 중 특정 Worker Node 강제 종료
- **대응**: Liveness Probe 감지 → 다른 노드에 Pod 재생성 → PVC 연결