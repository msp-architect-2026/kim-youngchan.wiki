# 🚀 Vibe-Bridge

AI 기반 소통 유형 분석 플랫폼  
(Kubernetes GitOps 기반 MSA 인프라 프로젝트)

---

## 📌 프로젝트 개요

Vibe-Bridge는 사용자의 말하기 방식, 소통 스타일, 반응 유형을 분석하여  
개인별 "대화 성향 프로파일"과 유형 간 상호작용을 제시하는 플랫폼입니다.

이 프로젝트의 핵심 목적은 단순한 웹 개발이 아니라,

- AI 기반 분석 워크로드 구성
- 마이크로서비스 아키텍처 설계
- Kubernetes 기반 워크로드 배포
- GitOps 기반 자동화 운영
- 확장성 및 장애 대응 검증

을 통해 실무 수준의 인프라 설계를 증명하는 것입니다.

---

## 🏗 아키텍처 요약

### External Layer

User  
→ MetalLB  
→ Nginx Ingress Controller  

### Application Layer

- Frontend: Vibe-Check UI (Deployment / Stateless / HPA)
- Backend: Analysis Engine (Deployment / LLM 연동 / HPA)
- Worker: Global Stat Analyzer (CronJob 기반 Batch 처리)

### Data Layer

- MySQL: User & Vibe Data (StatefulSet + PVC)

---

## 🌐 트래픽 흐름

### 🔹 외부 트래픽

User  
→ MetalLB External IP  
→ Nginx Ingress Controller  
→ Frontend Service  
→ Frontend Pod  

### 🔹 내부 통신

Frontend  
→ Backend Service (ClusterIP)  
→ Backend Pod  

Backend / Worker  
→ MySQL Service (ClusterIP)  
→ MySQL Pod  

---

## 🔄 GitOps 배포 흐름

1. 코드 GitLab Push
2. GitLab CI에서 Docker 이미지 빌드
3. GitLab Registry Push
4. Helm Chart 버전 업데이트
5. ArgoCD가 변경 감지
6. Kubernetes 자동 동기화 및 배포

Git을 Single Source of Truth로 유지합니다.

---

## ⚙️ 확장 및 운영 전략

- Frontend / Backend → HPA 기반 자동 확장
- MySQL → StatefulSet + PVC 기반 데이터 영속성
- CronJob → 배치 분석 수행 후 자동 종료
- ArgoCD 기반 롤백 가능 구조
- Prometheus / Grafana / Loki 연계 예정
- NetworkPolicy 적용 예정

---

## 🎯 프로젝트를 통해 검증한 역량

- AI API 연동 백엔드 설계
- MSA 구조 설계 및 서비스 분리
- Stateful vs Stateless 워크로드 구분
- GitOps 기반 운영 모델 구현
- 장애 대응 및 오토스케일링 검증
- Kubernetes 워크로드 설계 능력
- 관측성 및 보안 설계 이해

---

## 📂 상세 문서

- [Architecture 상세 설계](./ARCHITECTURE.md)
- Deployment & GitOps 흐름
- Monitoring 설계
- Troubleshooting 기록
