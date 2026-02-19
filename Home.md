# 🚀 Coin-Ops Platform

온프레미스 Kubernetes 기반 MSA 3-Tier 아키텍처 플랫폼

---

## 📌 프로젝트 소개

Coin-Ops Platform은 Kubernetes 기반으로 구성된 마이크로서비스 아키텍처(MSA) 인프라 프로젝트입니다.

이 프로젝트의 목적은 애플리케이션 개발이 아닌 **클러스터 설계, 네트워크 구조 이해, GitOps 배포 전략, 확장성과 장애 대응 설계 능력**을 증명하는 것입니다.

구성 요소:

- Kubernetes (Master 1 / Worker 2)
- MetalLB (온프레미스 LoadBalancer)
- Nginx Ingress Controller
- Frontend / Backend / Worker (MSA)
- MySQL (StatefulSet + PVC)
- GitLab CI
- ArgoCD (GitOps)

---

## 🏗 아키텍처 한 줄 설명

> 외부 트래픽은 MetalLB + Ingress를 통해 유입되며,  
> 내부 서비스는 ClusterIP 기반으로 통신하고,  
> 데이터는 StatefulSet + PersistentVolume으로 영속성을 보장하는 3-Tier MSA 구조

---

## 🖼 전체 아키텍처 다이어그램

> draw.io XML 기반으로 구성됨

(여기에 다이어그램 이미지 업로드 후 아래처럼 첨부)

![Architecture Diagram](./images/architecture.png)

---

## 🌐 트래픽 흐름 요약

### 🔹 외부 트래픽

User  
→ MetalLB External IP  
→ Nginx Ingress Controller  
→ Frontend Service  
→ Frontend Pod  

---

### 🔹 내부 API 통신

Frontend Pod  
→ Backend Service (ClusterIP)  
→ Backend Pod  

---

### 🔹 데이터베이스 통신

Backend / Worker  
→ MySQL Service (ClusterIP)  
→ MySQL Pod (StatefulSet + PVC)  

---

## 🧠 핵심 설계 포인트

### 1️⃣ Service 기반 통신 구조

- Pod IP는 고정되지 않음
- Service가 고정 진입점 역할 수행
- 내부 DNS 기반 서비스 디스커버리

---

### 2️⃣ Stateless / Stateful 분리

Frontend / Backend  
→ Deployment (Stateless)  
→ HPA 적용 가능  

MySQL  
→ StatefulSet  
→ PersistentVolumeClaim 연결  

---

### 3️⃣ GitOps 기반 배포 흐름

1. 개발자 Git Push
2. GitLab CI에서 이미지 빌드
3. GitLab Registry Push
4. Helm Chart 버전 업데이트
5. ArgoCD가 변경 감지
6. Kubernetes 자동 동기화

---

## 📂 문서 목록

- [Architecture 상세 문서](./ARCHITECTURE.md)
- [Deployment & GitOps 흐름](./DEPLOYMENT.md)
- [Monitoring 설계](./MONITORING.md)
- [Troubleshooting 기록](./TROUBLESHOOTING.md)

---

## 🎯 설계 목표

- Kubernetes 네트워크 구조 이해
- Service / Ingress 동작 원리 학습
- StatefulSet과 Deployment 차이 명확화
- GitOps 기반 운영 모델 구축
- 장애 대응 및 확장 전략 검증

---

## 🧪 테스트 시나리오

- MySQL Pod 삭제 → PVC 기반 데이터 유지 확인
- Backend 부하 테스트 → HPA 자동 확장 확인
- 잘못된 이미지 배포 → ArgoCD 롤백 확인

---

## 🔜 향후 확장 계획

- Prometheus + Grafana 모니터링 스택 구축
- Loki 로그 수집
- Alertmanager 연동
- NetworkPolicy 적용
