# 🚀 Coin-Ops Platform

AI 기반 Web 개발 + Kubernetes GitOps 운영을 결합한 MSA 플랫폼 프로젝트

---

## 📌 프로젝트 개요

Coin-Ops Platform은 AI(바이브 코딩)를 활용하여 Web 애플리케이션을 개발하고,  
이를 Kubernetes 기반 GitOps 환경에서 운영하는 End-to-End 마이크로서비스 아키텍처 프로젝트입니다.

본 프로젝트는 단순한 애플리케이션 개발이나 클러스터 구축이 아닌,

- AI 기반 웹 개발
- 컨테이너화 및 MSA 분리
- Kubernetes 워크로드 설계
- GitOps 기반 자동 배포
- 확장성과 장애 대응 전략 검증
- 관측성 및 보안 구조 설계

까지 포함하는 플랫폼 구축을 목표로 합니다.

---

## 🏗 아키텍처 요약

### External Layer

User  
→ MetalLB  
→ Nginx Ingress Controller  

### Application Layer

- Frontend (Deployment / Stateless / HPA)
- Backend (Deployment / REST API / HPA)
- Worker (CronJob 기반 Batch 처리)

### Data Layer

- MySQL (StatefulSet + PersistentVolumeClaim)

---

## 🌐 트래픽 흐름

### 🔹 외부 트래픽

User  
→ MetalLB External IP  
→ Nginx Ingress Controller  
→ Frontend Service  
→ Frontend Pod  

### 🔹 내부 서비스 통신

Frontend  
→ Backend Service (ClusterIP)  
→ Backend Pod  

Backend / Worker  
→ MySQL Service (ClusterIP)  
→ MySQL Pod  

---

## 🔄 GitOps 배포 흐름

1. AI 기반 Web 코드 개발
2. GitLab Push
3. GitLab CI에서 Docker 이미지 빌드
4. GitLab Registry Push
5. Helm Chart 업데이트
6. ArgoCD가 변경 감지
7. Kubernetes 자동 동기화

Git을 Single Source of Truth로 유지하며  
클러스터 상태와 선언 상태의 Drift를 최소화합니다.

---

## ⚙️ 확장 및 운영 전략

- Frontend / Backend → HPA 기반 자동 확장
- MySQL → StatefulSet + PVC 기반 데이터 영속성
- Pod 장애 시 자동 복구
- ArgoCD 기반 롤백 지원
- 향후 Prometheus / Grafana / Loki 도입 예정
- NetworkPolicy 적용 예정

---

## 🎯 프로젝트를 통해 검증한 역량

- AI 기반 웹 개발 경험
- Kubernetes 워크로드 설계 능력
- MSA 서비스 분리 전략 이해
- Stateful vs Stateless 아키텍처 구분
- GitOps 기반 운영 모델 이해
- 확장성과 장애 대응 설계 경험

---

## 📂 상세 문서

- [Architecture 상세 설계](./ARCHITECTURE.md)
- Deployment & GitOps 흐름
- Monitoring 설계
- Troubleshooting 기록

---

## 🚀 향후 확장 계획

- DB Replication 구성
- Backup 자동화
- Multi-Environment 분리 (dev / staging / prod)
- Canary / Blue-Green 배포 전략 적용
- Service Mesh 도입 검토
