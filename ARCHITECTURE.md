# 🏗 Coin-Ops Platform Architecture

---

## 1. 설계 목표

본 프로젝트는 다음을 동시에 달성하는 것을 목표로 한다:

1. AI 기반 웹 애플리케이션 개발
2. 마이크로서비스 아키텍처(MSA) 설계
3. Kubernetes 기반 워크로드 구성
4. GitOps 기반 지속적 배포 자동화
5. 확장성과 장애 대응을 고려한 운영 모델 구축

---

## 2. 전체 아키텍처 구조

### [External Layer]

User  
→ MetalLB (LoadBalancer)  
→ Nginx Ingress Controller  

### [Application Layer]

Frontend (Deployment / Stateless / HPA 대상)  
Backend (Deployment / Stateless / HPA 대상)  
Worker (CronJob 기반 Batch 처리)

### [Data Layer]

MySQL (StatefulSet + PersistentVolumeClaim)

---

## 3. 클러스터 구성

- Kubernetes Cluster (Master 1 / Worker 2)
- Container Runtime 기반 컨테이너 실행
- GitLab CI (이미지 빌드)
- GitLab Container Registry
- ArgoCD (GitOps 기반 선언형 배포)
- Helm Chart 기반 애플리케이션 배포 관리

---

## 4. 네임스페이스 전략

- `coin-platform` : 애플리케이션 워크로드
- `monitoring` : 관측성 스택 (2단계)
- `argocd` : GitOps 관리 영역

네임스페이스 분리를 통해:

- 리소스 격리
- RBAC 관리 용이성
- 환경별 확장 가능성 확보

---

## 5. 컴포넌트별 상세 설명

### 5.1 Frontend

- AI 기반으로 개발된 Web UI
- Stateless 구조
- Deployment 기반 배포
- 기본 Replica 2 이상 구성 (무중단 업데이트 고려)
- HPA 적용 대상
- Ingress를 통해 외부 노출
- Liveness / Readiness Probe 적용

---

### 5.2 Backend

- REST API 서버
- `/metrics` 엔드포인트 제공 (모니터링 연계 목적)
- Deployment 기반
- Frontend와 내부 통신
- MySQL과 ClusterIP 기반 통신
- HPA 적용 대상
- Resource Requests / Limits 설정
- Liveness / Readiness Probe 적용

---

### 5.3 Worker

- CronJob 기반 배치 처리
- 일정 주기로 실행
- MySQL에 데이터 기록
- Job → Pod 생성 → 작업 완료 후 종료
- concurrencyPolicy 및 backoffLimit 설정 고려

---

### 5.4 MySQL

- StatefulSet 기반 구성
- PersistentVolumeClaim 연결
- 데이터 영속성 보장
- Pod 재시작 시에도 데이터 유지
- 외부 노출 없음 (ClusterIP)
- Secret을 통한 DB 계정 관리

현재는 단일 인스턴스이나,
향후 Replication 또는 Operator 기반 HA 구성 확장 가능.

---

## 6. 네트워크 설계

### 6.1 Service 전략

- 모든 내부 서비스는 ClusterIP
- 외부 노출은 Ingress를 통해서만 허용
- Service DNS 기반 통신

예:

http://backend-service:8080  
mysql-service:3306  

---

### 6.2 트래픽 흐름 상세

1. 사용자가 External IP로 접근
2. MetalLB가 Worker Node로 트래픽 전달
3. Ingress Controller가 Host/Path 기반 라우팅 수행
4. Frontend Service로 전달
5. Service가 Frontend Pod로 로드밸런싱
6. Frontend는 Backend Service 호출
7. Backend는 MySQL Service 호출

---

### 6.3 향후 보안 강화

- NetworkPolicy 적용 예정
  - Backend만 MySQL 접근 허용
  - Frontend의 DB 접근 차단
- TLS 적용 가능 구조
- RBAC 기반 접근 제어

---

## 7. 리소스 및 확장 전략

### 7.1 Resource Management

각 Deployment에 대해:

- requests 설정 (스케줄링 보장)
- limits 설정 (노드 과부하 방지)
- LimitRange / ResourceQuota 적용 가능

---

### 7.2 Horizontal Pod Autoscaler (HPA)

- Frontend / Backend 대상
- CPU 기반 오토스케일링
- 부하 증가 시 Replica 자동 증가
- 부하 감소 시 자동 축소

---

### 7.3 Stateful 워크로드

- MySQL은 StatefulSet 사용
- PVC를 통해 데이터 유지
- 스토리지 기반 장애 대응 구조

---

## 8. GitOps 운영 모델

- Git이 Single Source of Truth
- Helm Chart 기반 선언형 배포
- ArgoCD가 클러스터 상태와 Git 상태를 지속적으로 비교
- Drift 발생 시 자동 동기화
- 롤백 가능 구조 유지

---

## 9. 관측성 (Observability) 전략

향후 구성 예정:

- Prometheus (메트릭 수집)
- Grafana (대시보드 시각화)
- Loki (로그 수집)
- Alertmanager (이벤트 알림)

Backend의 `/metrics` 엔드포인트 활용 예정.

---

## 10. 장애 대응 전략

- Pod 장애 → Replica 기반 자동 복구
- MySQL Pod 삭제 → PVC 기반 데이터 유지 확인
- 고부하 상황 → HPA 자동 확장
- 잘못된 이미지 배포 → ArgoCD Rollback
- Node 장애 → Replica 재스케줄링

---

## 11. 보안 모델

- 내부 통신은 ClusterIP
- 외부 접근은 Ingress 경유
- DB 인증 정보는 Kubernetes Secret 관리
- 향후 NetworkPolicy 및 TLS 적용 예정
- RBAC 기반 권한 분리

---

## 12. 향후 개선 사항

- MySQL Replication 구성
- DB Backup 자동화
- PodDisruptionBudget 적용
- Blue/Green 또는 Canary 배포 전략
- Multi-Environment (dev / staging / prod) 분리
- Service Mesh 도입 검토
