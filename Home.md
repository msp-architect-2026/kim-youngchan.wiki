<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 DropX Infrastructure Wiki</h1>
<blockquote>
<p><strong>한정판 운동화 드롭 상황에서 동시성 충돌을 방지하고 재고 음수 없이 주문을 처리하는 Kubernetes + GitOps 기반 초고트래픽 주문 인프라</strong></p>
</blockquote>
<p><a href="https://k3s.io/"><img src="https://img.shields.io/badge/K3s-v1.34.4-FFC61C?style=flat-square&amp;logo=kubernetes&amp;logoColor=black" alt="k3s"></a>
<a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-0.110+-009688?style=flat-square&amp;logo=FastAPI&amp;logoColor=white" alt="FastAPI"></a>
<a href="https://redis.io/"><img src="https://img.shields.io/badge/Redis-7.2-DC382D?style=flat-square&amp;logo=Redis&amp;logoColor=white" alt="Redis"></a>
<a href="https://argo-cd.readthedocs.io/"><img src="https://img.shields.io/badge/ArgoCD-2.10+-EF7B4D?style=flat-square&amp;logo=Argo&amp;logoColor=white" alt="ArgoCD"></a></p>
<hr>
<h2>📌 프로젝트 핵심 가치</h2>
<h3>🎯 해결하고자 하는 문제</h3>
<p>한정판 운동화 드롭 시나리오에서 <strong>수천 명의 사용자가 동시에 주문</strong>할 때:</p>
<ul>
<li>❌ 재고가 음수로 떨어지는 문제</li>
<li>❌ Race Condition으로 인한 중복 주문</li>
<li>❌ 높은 응답 시간 (p95 &gt; 1초)</li>
<li>❌ Pod 장애 시 서비스 중단</li>
</ul>
<h3>✅ 우리의 솔루션</h3>
<ul>
<li>✅ <strong>Redis Lua Script Atomic 연산</strong>으로 재고 정합성 보장</li>
<li>✅ **HPA (Horizontal Pod Autoscaler)**로 트래픽 급증 대응</li>
<li>✅ **PDB (Pod Disruption Budget)**로 고가용성 확보</li>
<li>✅ <strong>Prometheus + Grafana</strong>로 실시간 메트릭 모니터링</li>
</ul>
<hr>
<h2>🧭 프로젝트 방향성</h2>
<pre><code class="language-mermaid">graph LR
    A[Phase 1&lt;br/&gt;인프라 구축] --&gt; B[Phase 2&lt;br/&gt;데이터 계층]
    B --&gt; C[Phase 3&lt;br/&gt;앱 개발]
    C --&gt; D[Phase 4&lt;br/&gt;GitOps]
    D --&gt; E[Phase 5&lt;br/&gt;모니터링]
    E --&gt; F[Phase 6&lt;br/&gt;부하 테스트]
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#ffe1f5
    style D fill:#f5e1ff
    style E fill:#e1ffe1
    style F fill:#ffe1e1
</code></pre>

Phase | 목표 | 상태
-- | -- | --
Phase 1 | k3s 클러스터 + MetalLB + Registry 설정 | ✅ 완료
Phase 2 | MySQL + Redis StatefulSet 배포 | 🚧 진행 중
Phase 3 | FastAPI 마이크로서비스 개발 | 📝 예정
Phase 4 | GitLab CI + ArgoCD GitOps | 📝 예정
Phase 5 | Prometheus + Grafana 구성 | 📝 예정
Phase 6 | k6 부하 테스트 (5,000 VU) | 📝 예정


<hr>
&lt;div align="center"&gt;
<p><strong>⭐ 이 프로젝트가 도움이 되셨다면 Star를 눌러주세요!</strong></p>
<p>Made with ❤️ by DropX Team</p>
&lt;/div&gt;</body></html><!--EndFragment-->
</body>
</html># 🚀 DropX Infrastructure Wiki

> **한정판 운동화 드롭 상황에서 동시성 충돌을 방지하고 재고 음수 없이 주문을 처리하는 Kubernetes + GitOps 기반 초고트래픽 주문 인프라**

[![k3s](https://img.shields.io/badge/K3s-v1.34.4-FFC61C?style=flat-square&logo=kubernetes&logoColor=black)](https://k3s.io/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?style=flat-square&logo=FastAPI&logoColor=white)](https://fastapi.tiangolo.com/)
[![Redis](https://img.shields.io/badge/Redis-7.2-DC382D?style=flat-square&logo=Redis&logoColor=white)](https://redis.io/)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-2.10+-EF7B4D?style=flat-square&logo=Argo&logoColor=white)](https://argo-cd.readthedocs.io/)

---

## 📌 프로젝트 핵심 가치

### 🎯 해결하고자 하는 문제
한정판 운동화 드롭 시나리오에서 **수천 명의 사용자가 동시에 주문**할 때:
- ❌ 재고가 음수로 떨어지는 문제
- ❌ Race Condition으로 인한 중복 주문
- ❌ 높은 응답 시간 (p95 > 1초)
- ❌ Pod 장애 시 서비스 중단

### ✅ 우리의 솔루션
- ✅ **Redis Lua Script Atomic 연산**으로 재고 정합성 보장
- ✅ **HPA (Horizontal Pod Autoscaler)**로 트래픽 급증 대응
- ✅ **PDB (Pod Disruption Budget)**로 고가용성 확보
- ✅ **Prometheus + Grafana**로 실시간 메트릭 모니터링

---

## 🧭 프로젝트 방향성

```mermaid
graph LR
    A[Phase 1<br/>인프라 구축] --> B[Phase 2<br/>데이터 계층]
    B --> C[Phase 3<br/>앱 개발]
    C --> D[Phase 4<br/>GitOps]
    D --> E[Phase 5<br/>모니터링]
    E --> F[Phase 6<br/>부하 테스트]
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#ffe1f5
    style D fill:#f5e1ff
    style E fill:#e1ffe1
    style F fill:#ffe1e1
```

| Phase | 목표 | 상태 |
|-------|------|------|
| **Phase 1** | k3s 클러스터 + MetalLB + Registry 설정 | ✅ 완료 |
| **Phase 2** | MySQL + Redis StatefulSet 배포 | 🚧 진행 중 |
| **Phase 3** | FastAPI 마이크로서비스 개발 | 📝 예정 |
| **Phase 4** | GitLab CI + ArgoCD GitOps | 📝 예정 |
| **Phase 5** | Prometheus + Grafana 구성 | 📝 예정 |
| **Phase 6** | k6 부하 테스트 (5,000 VU) | 📝 예정 |

---

## 📐 인프라 환경

### 🖥️ 하드웨어 스펙
```
┌─────────────────────────────────┐
│  VM (Ubuntu 22.04.5 LTS)       │
│  ─────────────────────────────  │
│  CPU: 2 vCPU (i7-11700 기반)   │
│  RAM: 12GB                      │
│  Disk: 110GB SSD                │
│  Network: 192.168.10.99         │
└─────────────────────────────────┘
```

### 🌐 네트워크 구성
| 항목 | IP/값 | 용도 |
|------|-------|------|
| **k3s Node** | 192.168.10.99 | 쿠버네티스 클러스터 |
| **GitLab** | 192.168.10.100 | CI/CD + Registry |
| **Nginx Ingress** | 192.168.10.230 | 외부 트래픽 진입점 (k6 타겟) |
| **Grafana** | 192.168.10.231 | 모니터링 대시보드 |
| **ArgoCD** | 192.168.10.232 | GitOps 관리 UI |

---

## 🚀 빠른 시작 가이드

### 1️⃣ 사전 준비
```bash
# k3s 설치 확인
kubectl version --short

# MetalLB 확인
kubectl get svc -n metallb-system

# local-path provisioner 확인
kubectl get storageclass
```

### 2️⃣ Registry 설정
```bash
# HTTP Registry 허용 설정
sudo vi /etc/rancher/k3s/registries.yaml

# imagePullSecret 생성
kubectl create secret docker-registry gitlab-registry \
  --docker-server=192.168.10.100 \
  --docker-username=your-username \
  --docker-password=your-token \
  -n dropx
```
📖 자세한 내용: [[01. Registry 설정](https://claude.ai/chat/01-Registry-%EC%84%A4%EC%A0%95)](01-Registry-설정)

### 3️⃣ 모니터링 설치
```bash
# kube-prometheus-stack 설치
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f monitoring/prometheus-values.yaml
```
📖 자세한 내용: [[02. 모니터링 설치](https://claude.ai/chat/02-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98)](02-모니터링-설치)

### 4️⃣ 매니페스트 적용
```bash
# 순서대로 적용
kubectl apply -f namespace/namespace.yaml
kubectl apply -f rbac/rbac.yaml
kubectl apply -f secret/secret.yaml  # 실 값 입력 후
kubectl apply -f configmap/configmap.yaml
kubectl apply -f storage/pvc.yaml
kubectl apply -f mysql/mysql.yaml
kubectl apply -f redis/redis.yaml

# MySQL 준비 대기
kubectl wait --for=condition=ready pod/mysql-0 -n dropx --timeout=120s
```
📖 자세한 내용: [[매니페스트 적용 순서](https://claude.ai/chat/%EB%A7%A4%EB%8B%88%ED%8E%98%EC%8A%A4%ED%8A%B8-%EC%A0%81%EC%9A%A9-%EC%88%9C%EC%84%9C)](매니페스트-적용-순서)

---

## 📊 핵심 메트릭 목표

| 메트릭 | 목표 | 측정 방법 |
|--------|------|----------|
| **p95 응답 시간** | ≤ 200ms | k6 + Prometheus |
| **재고 음수 발생** | 0건 | Redis 검증 스크립트 |
| **주문 성공률** | ≥ 99% | order_success_total / order_requests_total |
| **Pod 복구 시간** | ≤ 30초 | kill-pod 테스트 |
| **HPA 스케일링** | 2 → 5 replicas | CPU 70% 도달 시 |

---

## 🗂 주요 문서

### 📖 시작하기
1. [[프로젝트 개요](https://claude.ai/chat/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94)](프로젝트-개요) - 왜 이 프로젝트를 시작했는가?
2. [[기술 스택](https://claude.ai/chat/%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)](기술-스택) - 왜 이 기술들을 선택했는가?
3. [[설치 가이드](https://claude.ai/chat/%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C)](설치-가이드) - 처음부터 끝까지 단계별 가이드

### 🏗 아키텍처
1. [[전체 아키텍처](https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](전체-아키텍처) - 쿠버네티스 인프라 다이어그램
2. [[서비스 흐름도](https://claude.ai/chat/%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%9D%90%EB%A6%84%EB%8F%84)](서비스-흐름도) - 요청 처리 흐름
3. [[재고 동시성 제어](https://claude.ai/chat/%EC%9E%AC%EA%B3%A0-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4)](재고-동시성-제어) - Redis Lua Script 설계

### 🚀 배포
1. [[01. Registry 설정](https://claude.ai/chat/01-Registry-%EC%84%A4%EC%A0%95)](01-Registry-설정)
2. [[02. 모니터링 설치](https://claude.ai/chat/02-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98)](02-모니터링-설치)
3. [[03. ArgoCD 연동](https://claude.ai/chat/03-ArgoCD-%EC%97%B0%EB%8F%99)](03-ArgoCD-연동)
4. [[04. k6 부하 테스트](https://claude.ai/chat/04-k6-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)](04-k6-부하-테스트)

### 🛠 기술 문서
1. [[API 명세서](https://claude.ai/chat/API-%EB%AA%85%EC%84%B8%EC%84%9C)](API-명세서) - REST API 엔드포인트
2. [[ERD 및 데이터 모델](https://claude.ai/chat/ERD-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%AA%A8%EB%8D%B8)](ERD-및-데이터-모델) - MySQL 스키마
3. [[트러블슈팅](https://claude.ai/chat/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)](트러블슈팅) - 자주 발생하는 문제 해결

---

## 🎯 성과 지표

### 🏆 달성 목표
- [ ] k3s 단일 노드 클러스터 구축
- [ ] MySQL + Redis StatefulSet 배포
- [ ] FastAPI 마이크로서비스 3개 개발
- [ ] GitLab CI/CD 파이프라인 구축
- [ ] ArgoCD GitOps 연동
- [ ] Prometheus + Grafana 모니터링
- [ ] k6 부하 테스트 p95 ≤ 200ms 달성
- [ ] 재고 음수 0건 검증
- [ ] Pod 장애 내성 확인

---

## 📞 기여 및 문의

### 🐛 이슈 제기
문제를 발견하셨나요? [[GitHub Issues](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크)에 등록해주세요.

### 💬 질문 및 토론
기술적 질문은 [[Discussions](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크)에서 나눠주세요.

### 📝 문서 개선
문서 오타나 개선 사항은 Pull Request를 보내주세요!

---

## 📚 참고 자료

| 카테고리 | 링크 |
|---------|------|
| **Kubernetes** | [[k3s 공식 문서](https://docs.k3s.io/)](https://docs.k3s.io/) |
| **GitOps** | [[ArgoCD 공식 문서](https://argo-cd.readthedocs.io/)](https://argo-cd.readthedocs.io/) |
| **모니터링** | [[Prometheus Operator](https://prometheus-operator.dev/)](https://prometheus-operator.dev/) |
| **부하 테스트** | [[k6 가이드](https://k6.io/docs/)](https://k6.io/docs/) |
| **FastAPI** | [[FastAPI 문서](https://fastapi.tiangolo.com/)](https://fastapi.tiangolo.com/) |
| **Redis** | [[Redis Lua Scripting](https://redis.io/docs/manual/programmability/eval-intro/)](https://redis.io/docs/manual/programmability/eval-intro/) |

---

<div align="center">

**⭐ 이 프로젝트가 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by DropX Team

</div>