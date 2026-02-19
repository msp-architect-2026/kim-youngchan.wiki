# 🏗 Vibe-Bridge Architecture

---

## 1. 설계 목표

본 프로젝트는 다음을 동시에 달성하는 것을 목표로 한다:

- AI 기반 대화 성향 분석 서비스 구축
- MSA 기반 서비스 분리 설계
- Kubernetes 워크로드 구성 및 확장 전략 검증
- GitOps 기반 선언형 배포 자동화
- 운영 관점의 장애 대응 및 관측성 확보

---

## 2. 전체 아키텍처 구조

### External Layer

User  
→ MetalLB (LoadBalancer)  
→ Nginx Ingress Controller  

### Application Layer

- **Frontend**
  - Deployment
  - Stateless
  - HPA 적용

- **Backend**
  - Deployment
  - LLM API 연동
  - HPA 적용

- **Worker**
  - CronJob 기반 통계 분석

### Data Layer

- **MySQL**
  - StatefulSet
  - PersistentVolumeClaim 연결

---

## 3. 네임스페이스 전략

- `vibe-bridge` : 메인 애플리케이션 워크로드
- `monitoring` : Prometheus / Grafana / Loki
- `argocd` : GitOps 관리 영역

네임스페이스 분리를 통해 리소스 격리 및 보안 경계를 확보한다.

---

## 4. 컴포넌트 상세 설명

### 4.1 Frontend (Vibe-Check UI)

- 사용자 응답 수집 및 결과 시각화
- Stateless 구조
- Deployment 기반 (Replica 2 이상)
- HPA 적용
- Liveness / Readiness Probe 구성

---

### 4.2 Backend (Analysis Engine)

- 사용자 응답 분석 로직 수행
- LLM API 연동
- `/metrics` 엔드포인트 제공
- Resource requests / limits 설정
- HPA 기반 자동 확장
- 내부 통신은 ClusterIP

---

### 4.3 Worker (Stat Analyzer)

- 매일 자정 통계 계산
- CronJob 기반 실행
- `concurrencyPolicy: Forbid`
- 완료 후 Pod 종료

---

### 4.4 MySQL (Vibe Store)

- StatefulSet 기반
- PersistentVolumeClaim 연결
- ClusterIP 전용 접근
- Secret 기반 인증 정보 주입

현재 단일 인스턴스이며,  
향후 Replication 또는 Operator 기반 HA 확장 가능.

---

## 5. 네트워크 설계

### 트래픽 흐름

User  
→ Ingress Controller  
→ Frontend Service  
→ Backend Service  
→ MySQL Service  

### 내부 통신 방식

- Frontend → `http://vibe-backend:8080`
- Backend/Worker → `mysql-service:3306`

향후 NetworkPolicy 적용 예정.

---

## 6. 리소스 및 확장 전략

- HPA: CPU 60% 기준 확장
- requests / limits 설정
- Pod 장애 시 Self-Healing
- Node 장애 시 자동 재스케줄링

---

## 7. GitOps 운영 모델

- Git = Single Source of Truth
- Helm Chart 기반 선언형 관리
- ArgoCD Auto-Sync
- Drift 발생 시 자동 복구
- Rollback 지원

---

## 8. 관측성 전략

- Prometheus: 메트릭 수집
- Grafana: 시각화
- Loki: 로그 수집
- Alertmanager: 실패율 급증 시 알림

---

## 9. 장애 대응 시나리오

- Pod 삭제 → 자동 재생성 확인
- MySQL Pod 삭제 → PVC 기반 데이터 유지 확인
- 잘못된 이미지 배포 → ArgoCD Rollback
- 부하 테스트 → HPA 자동 확장 검증

---

## 10. 향후 확장 계획

- MySQL Replication
- Canary 배포 (Argo Rollouts)
- Multi-Environment 분리
- Service Mesh 도입 검토
- Backup 자동화
