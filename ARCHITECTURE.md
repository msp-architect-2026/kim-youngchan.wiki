# Coin-Ops 플랫폼 아키텍처

## 1. 프로젝트 목표

이 프로젝트는 온프레미스 환경에서 3-Tier 마이크로서비스 워크로드를 배포, 확장 및 관리할 수 있는 GitOps 기반 Kubernetes 플랫폼을 구축하는 것을 목표로 한다.

이 프로젝트의 초점은 애플리케이션 개발이 아닌 인프라 구축에 있다.

---

## 2. 클러스터 개요

- Kubernetes 클러스터: Master 1대 / Worker 2대
- CI/CD: GitLab CI
- GitOps: ArgoCD
- LoadBalancer: MetalLB
- Ingress Controller: Nginx

---

## 3. 네임스페이스 설계

애플리케이션 네임스페이스:  
coin-platform  

모니터링 네임스페이스 (2단계):  
monitoring  

---

## 4. 워크로드 아키텍처

### 4.1 Frontend (Deployment)

- Stateless 구조
- Ingress를 통해 외부 노출
- 내부 통신은 ClusterIP Service 사용
- HPA 적용 대상

---

### 4.2 Backend (Deployment)

- REST API 서버
- `/metrics` 엔드포인트 제공
- ClusterIP를 통해 MySQL과 통신
- HPA 적용 대상

---

### 4.3 Worker (CronJob)

- 주기적으로 실행되는 배치 작업
- MySQL에 데이터 기록
- Kubernetes Job 라이프사이클을 보여주기 위한 구성

---

### 4.4 Database (StatefulSet)

- MySQL
- PersistentVolumeClaim 연결
- 데이터 영속성 보장
- 내부 전용 접근 (ClusterIP Service)

---

## 5. 트래픽 흐름

외부 트래픽:

User → MetalLB External IP → Nginx Ingress Controller → Frontend Service → Frontend Pod

내부 트래픽:

Frontend → Backend Service → Backend Pod  

Backend / Worker → MySQL Service → MySQL Pod  

---

## 6. 배포 흐름 (GitOps)

1. 개발자가 GitLab에 코드 Push
2. GitLab CI가 Docker 이미지 빌드
3. 이미지가 GitLab Registry에 Push
4. Helm Chart 버전 업데이트
5. ArgoCD가 변경 사항 감지
6. Kubernetes 클러스터가 자동으로 동기화

---

## 7. 확장 전략

- Frontend & Backend: Horizontal Pod Autoscaler
- MySQL: StatefulSet (단일 인스턴스)
- Worker: CronJob (스케줄 기반 실행)

---

## 8. 보안 모델

- 내부 서비스는 ClusterIP 사용
- 외부 노출은 Ingress를 통해서만 허용
- DB 계정 정보는 Kubernetes Secret에 저장
- 향후: NetworkPolicy 적용 예정

---

## 9. 장애 시나리오 (계획된 테스트)

- MySQL Pod 삭제 → 데이터 영속성 확인
- 오류가 있는 이미지 배포 → ArgoCD 롤백 확인
- CPU 부하 테스트 → HPA 자동 확장 확인

---

## 10. 향후 확장 계획

- Prometheus + Grafana 모니터링 스택 구축
- Loki 로그 수집
- Alertmanager + Slack 연동
- NetworkPolicy 적용
