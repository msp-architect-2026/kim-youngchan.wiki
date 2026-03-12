**🚀 DropX Wiki**

### ✨ 프로젝트 소개
* [[프로젝트 개요](https://claude.ai/chat/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94)](프로젝트-개요)
* [[기술 스택](https://claude.ai/chat/%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)](기술-스택)
* [[설치 가이드](https://claude.ai/chat/%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C)](설치-가이드)
* [[목표](https://claude.ai/chat/%EB%AA%A9%ED%91%9C)](목표)

---

<details>
<summary>🏗 <b>아키텍처 & 설계</b></summary>

* [[전체 아키텍처](https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](전체-아키텍처)
* [[서비스 흐름도](https://claude.ai/chat/%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%9D%90%EB%A6%84%EB%8F%84)](서비스-흐름도)
* [[재고 동시성 제어](https://claude.ai/chat/%EC%9E%AC%EA%B3%A0-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4)](재고-동시성-제어)
* [[리소스 예산 계획](https://claude.ai/chat/%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%98%88%EC%82%B0-%EA%B3%84%ED%9A%8D)](리소스-예산-계획)
* [[네트워크 구성](https://claude.ai/chat/%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EA%B5%AC%EC%84%B1)](네트워크-구성)
* [[디렉토리 구조](https://claude.ai/chat/%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EA%B5%AC%EC%A1%B0)](디렉토리-구조)

</details>

---

<details>
<summary>💾 <b>데이터 계층</b></summary>

**MySQL**
* [[MySQL 스키마 설계](https://claude.ai/chat/MySQL-%EC%8A%A4%ED%82%A4%EB%A7%88-%EC%84%A4%EA%B3%84)](MySQL-스키마-설계)
* [[MySQL DDL](https://claude.ai/chat/MySQL-DDL)](MySQL-DDL)
* [[MySQL 초기화 가이드](https://claude.ai/chat/MySQL-%EC%B4%88%EA%B8%B0%ED%99%94-%EA%B0%80%EC%9D%B4%EB%93%9C)](MySQL-초기화-가이드)

**Redis**
* [[Redis 아키텍처](https://claude.ai/chat/Redis-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](Redis-아키텍처)
* [[Redis Lua Script](https://claude.ai/chat/Redis-Lua-Script)](Redis-Lua-Script)
* [[재고 선점 메커니즘](https://claude.ai/chat/%EC%9E%AC%EA%B3%A0-%EC%84%A0%EC%A0%90-%EB%A9%94%EC%BB%A4%EB%8B%88%EC%A6%98)](재고-선점-메커니즘)

**데이터 모델**
* [[ERD 및 데이터 모델링](https://claude.ai/chat/ERD-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%AA%A8%EB%8D%B8%EB%A7%81)](ERD-및-데이터-모델링)

</details>

---

<details>
<summary>⚙️ <b>FastAPI 마이크로서비스</b></summary>

**Auth Service**
* [[Auth Service 구현](https://claude.ai/chat/Auth-Service-%EA%B5%AC%ED%98%84)](Auth-Service-구현)
* [[회원가입 및 로그인](https://claude.ai/chat/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-%EB%B0%8F-%EB%A1%9C%EA%B7%B8%EC%9D%B8)](회원가입-및-로그인)
* [[JWT 토큰 발급](https://claude.ai/chat/JWT-%ED%86%A0%ED%81%B0-%EB%B0%9C%EA%B8%89)](JWT-토큰-발급)

**Product Service**
* [[Product Service 구현](https://claude.ai/chat/Product-Service-%EA%B5%AC%ED%98%84)](Product-Service-구현)
* [[상품 조회 API](https://claude.ai/chat/%EC%83%81%ED%92%88-%EC%A1%B0%ED%9A%8C-API)](상품-조회-API)

**Order Service**
* [[Order Service 구현](https://claude.ai/chat/Order-Service-%EA%B5%AC%ED%98%84)](Order-Service-구현)
* [[주문 생성 플로우](https://claude.ai/chat/%EC%A3%BC%EB%AC%B8-%EC%83%9D%EC%84%B1-%ED%94%8C%EB%A1%9C%EC%9A%B0)](주문-생성-플로우)

**공통**
* [[JWT 인증 구현](https://claude.ai/chat/JWT-%EC%9D%B8%EC%A6%9D-%EA%B5%AC%ED%98%84)](JWT-인증-구현)
* [[API 명세서](https://claude.ai/chat/API-%EB%AA%85%EC%84%B8%EC%84%9C)](API-명세서)

</details>

---

<details>
<summary>🚀 <b>배포 가이드 (설계)</b></summary>

**Phase 1: 인프라 구축**
* [[01. Registry 설정](https://claude.ai/chat/01-registry-%EC%84%A4%EC%A0%95)](01-registry-설정)
* [[02. 모니터링 설치](https://claude.ai/chat/02.-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98)](02.-모니터링-설치)
* [[03. ArgoCD 연동](https://claude.ai/chat/03.-ArgoCD-%EC%97%B0%EB%8F%99)](03.-ArgoCD-연동)
* [[04. k6 부하 테스트](https://claude.ai/chat/04.-k6-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)](04.-k6-부하-테스트)

**Phase 2: 서비스 배포**
* [[FastAPI 앱 개발](https://claude.ai/chat/FastAPI-%EC%95%B1-%EA%B0%9C%EB%B0%9C)](FastAPI-앱-개발)
* [[Docker 이미지 빌드](https://claude.ai/chat/Docker-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B9%8C%EB%93%9C)](Docker-이미지-빌드)
* [[GitLab CI 파이프라인](https://claude.ai/chat/GitLab-CI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](GitLab-CI-파이프라인)
* [[매니페스트 적용 순서](https://claude.ai/chat/%EB%A7%A4%EB%8B%88%ED%8E%98%EC%8A%A4%ED%8A%B8-%EC%A0%81%EC%9A%A9-%EC%88%9C%EC%84%9C)](매니페스트-적용-순서)

**운영 (설계)**
* [[HPA 운영 가이드](https://claude.ai/chat/HPA-%EC%9A%B4%EC%98%81-%EA%B0%80%EC%9D%B4%EB%93%9C)](HPA-운영-가이드)
* [[백업 및 복구](https://claude.ai/chat/%EB%B0%B1%EC%97%85-%EB%B0%8F-%EB%B3%B5%EA%B5%AC)](백업-및-복구)
* [[롤백 전략](https://claude.ai/chat/%EB%A1%A4%EB%B0%B1-%EC%A0%84%EB%9E%B5)](롤백-전략)

</details>

---

<details>
<summary>📝 <b>이행 문서 (실제 구현)</b></summary>

**인프라 이행**
* [[단일 노드 → 멀티 노드 확장](https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-%ED%99%95%EC%9E%A5)](단일-노드-멀티-노드-확장)
* [[병목 지점 분석 및 해결](https://claude.ai/chat/%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D-%EB%B0%8F-%ED%95%B4%EA%B2%B0)](병목-지점-분석-및-해결)
* [[실제 Registry 설정](https://claude.ai/chat/%EC%8B%A4%EC%A0%9C-Registry-%EC%84%A4%EC%A0%95)](실제-Registry-설정)
* [[실제 모니터링 구성](https://claude.ai/chat/%EC%8B%A4%EC%A0%9C-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EA%B5%AC%EC%84%B1)](실제-모니터링-구성)

**서비스 이행**
* [[실제 FastAPI 구현](https://claude.ai/chat/%EC%8B%A4%EC%A0%9C-FastAPI-%EA%B5%AC%ED%98%84)](실제-FastAPI-구현)
* [[실제 CI/CD 파이프라인](https://claude.ai/chat/%EC%8B%A4%EC%A0%9C-CI-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](실제-CI-CD-파이프라인)
* [[실제 배포 절차](https://claude.ai/chat/%EC%8B%A4%EC%A0%9C-%EB%B0%B0%ED%8F%AC-%EC%A0%88%EC%B0%A8)](실제-배포-절차)

**설계 대비 변경사항**
* [[아키텍처 변경 이력](https://claude.ai/chat/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%B3%80%EA%B2%BD-%EC%9D%B4%EB%A0%A5)](아키텍처-변경-이력)
* [[리소스 예산 재조정](https://claude.ai/chat/%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%98%88%EC%82%B0-%EC%9E%AC%EC%A1%B0%EC%A0%95)](리소스-예산-재조정)
* [[성능 튜닝 적용 사항](https://claude.ai/chat/%EC%84%B1%EB%8A%A5-%ED%8A%9C%EB%8B%9D-%EC%A0%81%EC%9A%A9-%EC%82%AC%ED%95%AD)](성능-튜닝-적용-사항)

</details>

---

<details>
<summary>🔄 <b>멀티 노드 확장 설계</b></summary>

**확장 배경**
* [[단일 노드 병목 분석](https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-%EB%B3%91%EB%AA%A9-%EB%B6%84%EC%84%9D)](단일-노드-병목-분석)
* [[멀티 노드 확장 필요성](https://claude.ai/chat/%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-%ED%99%95%EC%9E%A5-%ED%95%84%EC%9A%94%EC%84%B1)](멀티-노드-확장-필요성)

**멀티 노드 아키텍처**
* [[3 노드 클러스터 구성](https://claude.ai/chat/3-%EB%85%B8%EB%93%9C-%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0-%EA%B5%AC%EC%84%B1)](3-노드-클러스터-구성)
* [[워커 노드 추가 절차](https://claude.ai/chat/%EC%9B%8C%EC%BB%A4-%EB%85%B8%EB%93%9C-%EC%B6%94%EA%B0%80-%EC%A0%88%EC%B0%A8)](워커-노드-추가-절차)
* [[Pod 분산 배치 전략](https://claude.ai/chat/Pod-%EB%B6%84%EC%82%B0-%EB%B0%B0%EC%B9%98-%EC%A0%84%EB%9E%B5)](Pod-분산-배치-전략)

**고가용성 구성**
* [[StatefulSet Anti-Affinity](https://claude.ai/chat/StatefulSet-Anti-Affinity)](StatefulSet-Anti-Affinity)
* [[PodDisruptionBudget 재설정](https://claude.ai/chat/PodDisruptionBudget-%EC%9E%AC%EC%84%A4%EC%A0%95)](PodDisruptionBudget-재설정)
* [[NodeSelector 및 Taint](https://claude.ai/chat/NodeSelector-%EB%B0%8F-Taint)](NodeSelector-및-Taint)

**스토리지 확장**
* [[분산 스토리지 전략](https://claude.ai/chat/%EB%B6%84%EC%82%B0-%EC%8A%A4%ED%86%A0%EB%A6%AC%EC%A7%80-%EC%A0%84%EB%9E%B5)](분산-스토리지-전략)
* [[Longhorn vs NFS](https://claude.ai/chat/Longhorn-vs-NFS)](Longhorn-vs-NFS)
* [[PV 마이그레이션](https://claude.ai/chat/PV-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98)](PV-마이그레이션)

**네트워크 재구성**
* [[멀티 노드 MetalLB](https://claude.ai/chat/%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-MetalLB)](멀티-노드-MetalLB)
* [[Calico 네트워크 정책](https://claude.ai/chat/Calico-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EC%A0%95%EC%B1%85)](Calico-네트워크-정책)

</details>

---

<details>
<summary>📊 <b>모니터링 & 테스트</b></summary>

**Prometheus**
* [[Prometheus 메트릭 가이드](https://claude.ai/chat/Prometheus-%EB%A9%94%ED%8A%B8%EB%A6%AD-%EA%B0%80%EC%9D%B4%EB%93%9C)](Prometheus-메트릭-가이드)
* [[커스텀 메트릭](https://claude.ai/chat/%EC%BB%A4%EC%8A%A4%ED%85%80-%EB%A9%94%ED%8A%B8%EB%A6%AD)](커스텀-메트릭)

**Grafana**
* [[Grafana 대시보드](https://claude.ai/chat/Grafana-%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C)](Grafana-대시보드)
* [[재고 현황 패널](https://claude.ai/chat/%EC%9E%AC%EA%B3%A0-%ED%98%84%ED%99%A9-%ED%8C%A8%EB%84%90)](재고-현황-패널)

**Alert**
* [[Alert 정책](https://claude.ai/chat/Alert-%EC%A0%95%EC%B1%85)](Alert-정책)

**부하 테스트**
* [[k6 시나리오 설계](https://claude.ai/chat/k6-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EC%84%A4%EA%B3%84)](k6-시나리오-설계)
* [[Scenario A: 로직 및 리소스 검증](https://claude.ai/chat/%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-a.-%EB%A1%9C%EC%A7%81-%EA%B2%80%EC%A6%9D)](시나리오-a.-로직-검증)
* [[Scenario B: 재고 소진 및 정합성](https://claude.ai/chat/Scenario-B-%EC%9E%AC%EA%B3%A0-%EC%86%8C%EC%A7%84-%EB%B0%8F-%EC%A0%95%ED%95%A9%EC%84%B1)](Scenario-B-재고-소진-및-정합성)
* [[Scenario C: 최대 부하 및 5000 VU](https://claude.ai/chat/%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-C.)](시나리오-C.)
* [[성능 목표 검증](https://claude.ai/chat/%EC%84%B1%EB%8A%A5-%EB%AA%A9%ED%91%9C-%EA%B2%80%EC%A6%9D)](성능-목표-검증)
* [[재고 정합성](https://claude.ai/chat/%EC%9E%AC%EA%B3%A0-%EC%A0%95%ED%95%A9%EC%84%B1)](재고-정합성)

</details>

---

<details>
<summary>🔒 <b>보안 & 정책</b></summary>

* [[Sealed Secret 관리 가이드](https://claude.ai/chat/sealed)](sealed)
* [[RBAC 정책](https://claude.ai/chat/RBAC)](RBAC)
* [[이미지 보안](https://claude.ai/chat/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B3%B4%EC%95%88)](이미지-보안)
* [[네트워크 보안](https://claude.ai/chat/%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EB%B3%B4%EC%95%88)](네트워크-보안)

</details>

---

<details>
<summary>🔧 <b>트러블슈팅</b></summary>

**일반 문제**
* [[트러블슈팅 가이드](https://claude.ai/chat/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)](트러블슈팅)
* [[Known Issues](https://claude.ai/chat/Known-Issues)](Known-Issues)

**Pod 문제**
* [[ImagePullBackOff](https://claude.ai/chat/ImagePullBackOff)](ImagePullBackOff)
* [[CrashLoopBackOff](https://claude.ai/chat/CrashLoopBackOff)](CrashLoopBackOff)
* [[OOMKilled](https://claude.ai/chat/OOMKilled)](OOMKilled)
* [[Pending 상태](https://claude.ai/chat/Pending-%EC%83%81%ED%83%9C)](Pending-상태)

**네트워크 문제**
* [[Ingress 502 오류](https://claude.ai/chat/Ingress-502-%EC%98%A4%EB%A5%98)](Ingress-502-오류)
* [[Service 연결 실패](https://claude.ai/chat/Service-%EC%97%B0%EA%B2%B0-%EC%8B%A4%ED%8C%A8)](Service-연결-실패)

**데이터베이스 문제**
* [[MySQL 연결 실패](https://claude.ai/chat/MySQL-%EC%97%B0%EA%B2%B0-%EC%8B%A4%ED%8C%A8)](MySQL-연결-실패)
* [[Redis 연결 실패](https://claude.ai/chat/Redis-%EC%97%B0%EA%B2%B0-%EC%8B%A4%ED%8C%A8)](Redis-연결-실패)

</details>

---

<details>
<summary>📝 <b>회고 & 릴리즈</b></summary>

**Phase별 회고**
* [[Phase 1 회고](https://claude.ai/chat/Phase-1-%ED%9A%8C%EA%B3%A0)](Phase-1-회고)
* [[Phase 2 회고](https://claude.ai/chat/Phase-2-%ED%9A%8C%EA%B3%A0)](Phase-2-회고)
* [[Phase 3 회고](https://claude.ai/chat/Phase-3-%ED%9A%8C%EA%B3%A0)](Phase-3-회고)

**릴리즈 노트**
* [[v1.0.0 릴리즈](https://claude.ai/chat/%EB%A6%B4%EB%A6%AC%EC%A6%88-%EB%85%B8%ED%8A%B8)](릴리즈-노트)

**멘토링 & 회의록**
* [[1주차 1차 멘토링](https://claude.ai/chat/%EB%A9%98%ED%86%A0%EB%A7%81)](멘토링)
* [[1주차 중간점검 및 멘토링](https://claude.ai/chat/2026.03.04-%EC%A4%91%EA%B0%84%EC%A0%90%EA%B2%80-%EB%B0%8F-%EB%A9%98%ED%86%A0%EB%A7%81)](2026.03.04-중간점검-및-멘토링)
* [[스프린트 회고](https://claude.ai/chat/%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-%ED%9A%8C%EA%B3%A0)](스프린트-회고)

</details>

---

<details>
<summary>📊 <b>설계 vs 이행 비교 분석</b></summary>

**아키텍처 비교**
* [[단일 노드 vs 멀티 노드](https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-vs-%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C)](단일-노드-vs-멀티-노드)
* [[설계 리소스 vs 실제 리소스](https://claude.ai/chat/%EC%84%A4%EA%B3%84-%EB%A6%AC%EC%86%8C%EC%8A%A4-vs-%EC%8B%A4%EC%A0%9C-%EB%A6%AC%EC%86%8C%EC%8A%A4)](설계-리소스-vs-실제-리소스)

**성능 비교**
* [[설계 목표 vs 실제 성능](https://claude.ai/chat/%EC%84%A4%EA%B3%84-%EB%AA%A9%ED%91%9C-vs-%EC%8B%A4%EC%A0%9C-%EC%84%B1%EB%8A%A5)](설계-목표-vs-실제-성능)
* [[병목 지점 분석](https://claude.ai/chat/%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D)](병목-지점-분석)

**변경 이력**
* [[아키텍처 변경 로그](https://claude.ai/chat/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%B3%80%EA%B2%BD-%EB%A1%9C%EA%B7%B8)](아키텍처-변경-로그)
* [[스토리지 전략 변경](https://claude.ai/chat/%EC%8A%A4%ED%86%A0%EB%A6%AC%EC%A7%80-%EC%A0%84%EB%9E%B5-%EB%B3%80%EA%B2%BD)](스토리지-전략-변경)
* [[네트워크 구성 변경](https://claude.ai/chat/%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EA%B5%AC%EC%84%B1-%EB%B3%80%EA%B2%BD)](네트워크-구성-변경)

**교훈 및 개선**
* [[설계 단계 개선점](https://claude.ai/chat/%EC%84%A4%EA%B3%84-%EB%8B%A8%EA%B3%84-%EA%B0%9C%EC%84%A0%EC%A0%90)](설계-단계-개선점)
* [[차기 프로젝트 적용 사항](https://claude.ai/chat/%EC%B0%A8%EA%B8%B0-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%A0%81%EC%9A%A9-%EC%82%AC%ED%95%AD)](차기-프로젝트-적용-사항)

</details>

---

### 📚 참고 자료
* [[k3s 공식 문서](https://docs.k3s.io/)](https://docs.k3s.io/)
* [[ArgoCD 공식 문서](https://argo-cd.readthedocs.io/)](https://argo-cd.readthedocs.io/)
* [[Prometheus Operator](https://prometheus-operator.dev/)](https://prometheus-operator.dev/)
* [[k6 가이드](https://k6.io/docs/)](https://k6.io/docs/)
* [[FastAPI 문서](https://fastapi.tiangolo.com/)](https://fastapi.tiangolo.com/)
* [[Redis Lua Scripting](https://redis.io/docs/manual/programmability/)](https://redis.io/docs/manual/programmability/)