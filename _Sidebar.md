**🚀 DropX Wiki**

### ✨ 프로젝트 소개
*  [프로젝트 개요](https://github.com/msp-architect-2026/kim-youngchan/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94)
*  [기술 스택](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)
*  [설치 가이드](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C)
*  [프로젝트 목표](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EB%AA%A9%ED%91%9C)

---

### 🏗 아키텍처 & 설계
*  [전체 아키텍처](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)
*  [서비스 흐름도](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%9D%90%EB%A6%84%EB%8F%84)
*  [재고 동시성 제어](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%9E%AC%EA%B3%A0-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4)
*  [리소스 예산 계획](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%98%88%EC%82%B0-%EA%B3%84%ED%9A%8D)
*  [디렉토리 구조](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EA%B5%AC%EC%A1%B0)

---

### 🛠 기술 문서
*  [API 명세서](https://github.com/msp-architect-2026/kim-youngchan/wiki/API-%EB%AA%85%EC%84%B8%EC%84%9C)
*  [ERD 및 데이터 모델](https://github.com/msp-architect-2026/kim-youngchan/wiki/ERD-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%AA%A8%EB%8D%B8%EB%A7%81)
*  [MySQL DDL](https://claude.ai/chat/MySQL-DDL)
*  [Redis Lua Script](https://claude.ai/chat/Redis-Lua-Script)
*  [JWT 인증 구현](https://claude.aiA6%9D-%EA%B5%AC%ED%98%84)
*  [트러블슈팅](https://github.com/msp-architect-2026/kim-youngchan/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)
*  [Known Issues](https://github.com/msp-architect-2026/kim-youngchan/wiki/Known-Issues)

---

### 🚀 배포 & 운영 가이드
#### Phase 1: 인프라 구축
* [01. Registry 설정](https://github.com/msp-architect-2026/kim-youngchan/wiki/01-registry-%EC%84%A4%EC%A0%95)
* [02. 모니터링 설치](https://github.com/msp-architect-2026/kim-youngchan/wiki/02.-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98)
* [03. ArgoCD 연동](https://github.com/msp-architect-2026/kim-youngchan/wiki/03.-ArgoCD-%EC%97%B0%EB%8F%99)
* [04. k6 부하 테스트](https://github.com/msp-architect-2026/kim-youngchan/wiki/04.-k6-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)

#### Phase 2: 서비스 배포
* [FastAPI 앱 개발](https://claude.ai/chat/Fa0%9C%EB%B0%9C)
* [Docker 이미지 빌드](https://claude.ai/chat/DockB9%8C%EB%93%9C)
* [GitLab CI 파이프라인](https://claude.ai/chat/GitLabED%94%84%EB%9D%BC%EC%9D%B8)
* [매니페스트 적용 순서](https://claude.ai/chat/%EB%A7%A4%EB%8B0%81%EC%9A%A9-%EC%88%9C%EC%84%9C)

#### 운영
* [HPA 운영 가이드](https://claude.ai/chat/HPA-%E80%EC%9D%B4%EB%93%9C)
* [백업 및 복구](https://claude.ai/chat/%EB%%EB%B3%B5%EA%B5%AC)
* [롤백 전략](https://claude.ai/chat/%EBB%9E%B5)

---

### 📊 모니터링 & 테스트
*  [Prometheus 메트릭 가이드](https://claude.ai/chat/Prometheus-%%AD-%EA%B0%80%EC%9D%B4%EB%93%9C)
*  [Grafana 대시보드](https://claude.ai/chat/Grafana-%EB%B3%B4%EB%93%9C)
*  [Alert 정책](https://claude.ai/chat/A0%95%EC%B1%85)
*  [k6 시나리오 설계](https://claude.ai/chat/k6-6%AC%EC%98%A4-%EC%84%A4%EA%B3%84)
*  [성능 목표 검증](https://claude.ai/chat/%EA9%ED%91%9C-%EA%B2%80%EC%A6%9D)
   *  [Scenario A: 로직 및 리소스 검증](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-a.-%EB%A1%9C%EC%A7%81-%EA%B2%80%EC%A6%9D)
    *  [Scenario B: 재고 소진 및 정합성](링크주소)
    *  [Scenario C: 최대 부하 및 5000 vu ](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-C.)
*  [재고 정합성 검증](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EC%9E%AC%EA%B3%A0-%EC%A0%95%ED%95%A9%EC%84%B1)

---

### 🔒 보안 & 정책
*  [Seaeld Secret 관리 가이드](https://github.com/msp-architect-2026/kim-youngchan/wiki/sealed)
*  [RBAC 정책](https://github.com/msp-architect-2026/kim-youngchan/wiki/RBAC)
*  [이미지 보안](https://claude.ai/chat/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B3%B4%EC%95%88)
*  [네트워크 보안](https://claude.ai/chat/%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EB%B3%B4%EC%95%88)

---

### 📝 개발 일지 & 회고
####  Phase별 회고
* [Phase 1 회고](https://claude.ai/chat/Phase-1-%ED%9A%8C%EA%B3%A0)


#### 📌 릴리즈 노트
* [v1.0.0 릴리즈](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EB%A6%B4%EB%A6%AC%EC%A6%88-%EB%85%B8%ED%8A%B8)


#### 🙋 회의록 & 멘토링
* 멘토링
  * [1주차 1차 멘토링](https://github.com/msp-architect-2026/kim-youngchan/wiki/%EB%A9%98%ED%86%A0%EB%A7%81)
  * [1주차 중간점검 및 멘토링](https://github.com/msp-architect-2026/kim-youngchan/wiki/2026.03.04-%EC%A4%91%EA%B0%84%EC%A0%90%EA%B2%80-%EB%B0%8F-%EB%A9%98%ED%86%A0%EB%A7%81)
* [스프린트 회고]

---
