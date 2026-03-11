<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 DropX Infrastructure Wiki</h1>
<blockquote>
<p><strong>한정판 운동화 드롭 상황에서 동시성 충돌을 방지하고 재고 음수 없이 주문을 처리하는 Kubernetes + GitOps 기반 초고트래픽 주문 인프라</strong></p>
</blockquote>
<p>
<hr>
<h2>📌 프로젝트 핵심 가치</h2>
<h3>🎯 해결하고자 하는 문제</h3>
<p>한정판 운동화 드롭 시나리오에서 <strong>수천 명의 사용자가 동시에 주문</strong>할 때:</p>
<ul>
<li> 재고가 음수로 떨어지는 문제</li>
<li> Race Condition으로 인한 중복 주문</li>
<li> 높은 응답 시간 (p95 &gt; 1초)</li>
<li> Pod 장애 시 서비스 중단</li>
</ul>
<h3>✅ 해결방안 </h3>
<ul>
<li> <strong>Redis Lua Script Atomic 연산</strong>으로 재고 정합성 보장</li>
<li> **HPA (Horizontal Pod Autoscaler)**로 트래픽 급증 대응</li>
<li> **PDB (Pod Disruption Budget)**로 고가용성 확보</li>
<li> <strong>Prometheus + Grafana</strong>로 실시간 메트릭 모니터링</li>
</ul>

---

## 🧭 프로젝트 방향성

```mermaid
graph LR
    A[ 1<br/>인프라 구축] --> B[ 2<br/>데이터 계층]
    B --> C[ 3<br/>앱 개발]
    C --> D[ 4<br/>GitOps]
    D --> E[ 5<br/>모니터링]
    E --> F[ 6<br/>부하 테스트]
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#ffe1f5
    style D fill:#f5e1ff
    style E fill:#e1ffe1
    style F fill:#ffe1e1
```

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
1. [프로젝트 개요](https://github.com/msp-architect-2026/kim-youngchan/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94) - 왜 이 프로젝트를 시작했는가?
2. [기술 스택](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D) - 왜 이 기술들을 선택했는가?
3. [설치 가이드](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C) - 처음부터 끝까지 단계별 가이드

### 🏗 아키텍처
1. [전체 아키텍처](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98) - 쿠버네티스 인프라
2. [서비스 흐름도](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%9D%90%EB%A6%84%EB%8F%84) - 요청 처리 흐름
3. [재고 동시성 제어](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%9E%AC%EA%B3%A0-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4) - Redis Lua Script 설계

### 🚀 배포
1. [[01. Registry 설정](https://github.com/msp-architect-2026/kim-youngchan/wiki/01-registry-%EC%84%A4%EC%A0%95)](01-Registry-설정)
2. [[02. 모니터링 설치](https://github.com/msp-architect-2026/kim-youngchan/wiki/02.-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98)](02-모니터링-설치)
3. [[03. ArgoCD 연동](https://github.com/msp-architect-2026/kim-youngchan/wiki/03.-ArgoCD-%EC%97%B0%EB%8F%99)](03-ArgoCD-연동)
4. [[04. k6 부하 테스트](https://github.com/msp-architect-2026/kim-youngchan/wiki/04.-k6-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)](04-k6-부하-테스트)

### 🛠 기술 문서
1. [API 명세서](https://github.com/msp-architect-2026/kim-youngchan/wiki/API-%EB%AA%85%EC%84%B8%EC%84%9C) - 엔드포인트
2. [ERD 및 데이터 모델](https://github.com/msp-architect-2026/kim-youngchan/wiki/ERD-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%AA%A8%EB%8D%B8%EB%A7%81) - DB 모델링
3. [트러블슈팅](https://github.com/msp-architect-2026/kim-youngchan/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85) - 자주 발생하는 문제 해결

---

### 🏆 달성 목표
- k3s 단일 노드 클러스터 구축
- MySQL + Redis StatefulSet 배포
- FastAPI 마이크로서비스 3개 개발
- GitLab CI/CD 파이프라인 구축
- ArgoCD GitOps 연동
- Prometheus + Grafana 모니터링
- k6 부하 테스트 p95 ≤ 200ms 달성
- 재고 음수 0건 검증
- Pod 장애 내성 확인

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



</div>