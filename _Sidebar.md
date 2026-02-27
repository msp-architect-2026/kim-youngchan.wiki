**🚀 DropX Wiki**

### ✨ 프로젝트 소개
* __📄 [[프로젝트 개요](https://github.com/msp-architect-2026/kim-youngchan/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94)](프로젝트-개요)__
* __🧱 [[기술 스택](https://claude.ai/chat/%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)](기술-스택)__
* __⚙️ [[설치 가이드](https://claude.ai/chat/%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C)](설치-가이드)__
* __🎯 [[프로젝트 목표](https://claude.ai/chat/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%AA%A9%ED%91%9C)](프로젝트-목표)__

---

### 🏗 아키텍처 & 설계
* __📐 [[전체 아키텍처](https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](전체-아키텍처)__
* __🔄 [[서비스 흐름도](https://claude.ai/chat/%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%9D%90%EB%A6%84%EB%8F%84)](서비스-흐름도)__
* __⚡ [[재고 동시성 제어](https://claude.ai/chat/%EC%9E%AC%EA%B3%A0-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4)](재고-동시성-제어)__
* __📦 [[리소스 예산 계획](https://claude.ai/chat/%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%98%88%EC%82%B0-%EA%B3%84%ED%9A%8D)](리소스-예산-계획)__
* __🗂 [[디렉토리 구조](https://claude.ai/chat/%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EA%B5%AC%EC%A1%B0)](디렉토리-구조)__

---

### 🛠 기술 문서
* __🧾 [[API 명세서](https://claude.ai/chat/API-%EB%AA%85%EC%84%B8%EC%84%9C)](API-명세서)__
* __📊 [[ERD 및 데이터 모델](https://claude.ai/chat/ERD-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%AA%A8%EB%8D%B8)](ERD-및-데이터-모델)__
* __🔧 [[MySQL DDL](https://claude.ai/chat/MySQL-DDL)](MySQL-DDL)__
* __📝 [[Redis Lua Script](https://claude.ai/chat/Redis-Lua-Script)](Redis-Lua-Script)__
* __🔐 [[JWT 인증 구현](https://claude.ai/chat/JWT-%EC%9D%B8%EC%A6%9D-%EA%B5%AC%ED%98%84)](JWT-인증-구현)__
* __🔨 [[트러블슈팅](https://claude.ai/chat/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)](트러블슈팅)__

---

### 🚀 배포 & 운영 가이드
#### Phase 1: 인프라 구축
* __[[01. Registry 설정](https://claude.ai/chat/01-Registry-%EC%84%A4%EC%A0%95)](01-Registry-설정)__
* __[[02. 모니터링 설치](https://claude.ai/chat/02-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98)](02-모니터링-설치)__
* __[[03. ArgoCD 연동](https://claude.ai/chat/03-ArgoCD-%EC%97%B0%EB%8F%99)](03-ArgoCD-연동)__
* __[[04. k6 부하 테스트](https://claude.ai/chat/04-k6-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)](04-k6-부하-테스트)__

#### Phase 2: 서비스 배포
* __[[FastAPI 앱 개발](https://claude.ai/chat/FastAPI-%EC%95%B1-%EA%B0%9C%EB%B0%9C)](FastAPI-앱-개발)__
* __[[Docker 이미지 빌드](https://claude.ai/chat/Docker-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B9%8C%EB%93%9C)](Docker-이미지-빌드)__
* __[[GitLab CI 파이프라인](https://claude.ai/chat/GitLab-CI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](GitLab-CI-파이프라인)__
* __[[매니페스트 적용 순서](https://claude.ai/chat/%EB%A7%A4%EB%8B%88%ED%8E%98%EC%8A%A4%ED%8A%B8-%EC%A0%81%EC%9A%A9-%EC%88%9C%EC%84%9C)](매니페스트-적용-순서)__

#### 운영
* __[[HPA 운영 가이드](https://claude.ai/chat/HPA-%EC%9A%B4%EC%98%81-%EA%B0%80%EC%9D%B4%EB%93%9C)](HPA-운영-가이드)__
* __[[백업 및 복구](https://claude.ai/chat/%EB%B0%B1%EC%97%85-%EB%B0%8F-%EB%B3%B5%EA%B5%AC)](백업-및-복구)__
* __[[롤백 전략](https://claude.ai/chat/%EB%A1%A4%EB%B0%B1-%EC%A0%84%EB%9E%B5)](롤백-전략)__

---

### 📊 모니터링 & 테스트
* __📈 [[Prometheus 메트릭 가이드](https://claude.ai/chat/Prometheus-%EB%A9%94%ED%8A%B8%EB%A6%AD-%EA%B0%80%EC%9D%B4%EB%93%9C)](Prometheus-메트릭-가이드)__
* __📊 [[Grafana 대시보드](https://claude.ai/chat/Grafana-%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C)](Grafana-대시보드)__
* __🚨 [[Alert 정책](https://claude.ai/chat/Alert-%EC%A0%95%EC%B1%85)](Alert-정책)__
* __🔥 [[k6 시나리오 설계](https://claude.ai/chat/k6-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EC%84%A4%EA%B3%84)](k6-시나리오-설계)__
* __✅ [[성능 목표 검증](https://claude.ai/chat/%EC%84%B1%EB%8A%A5-%EB%AA%A9%ED%91%9C-%EA%B2%80%EC%A6%9D)](성능-목표-검증)__
* __🧪 [[재고 정합성 검증](https://claude.ai/chat/%EC%9E%AC%EA%B3%A0-%EC%A0%95%ED%95%A9%EC%84%B1-%EA%B2%80%EC%A6%9D)](재고-정합성-검증)__

---

### 🔒 보안 & 정책
* __🔐 [[Secret 관리 가이드](https://claude.ai/chat/Secret-%EA%B4%80%EB%A6%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)](Secret-관리-가이드)__
* __🛡 [[RBAC 정책](https://claude.ai/chat/RBAC-%EC%A0%95%EC%B1%85)](RBAC-정책)__
* __🔒 [[이미지 보안](https://claude.ai/chat/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B3%B4%EC%95%88)](이미지-보안)__
* __🌐 [[네트워크 보안](https://claude.ai/chat/%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EB%B3%B4%EC%95%88)](네트워크-보안)__

---

### 📝 개발 일지 & 회고
#### 📅 Phase별 회고
* __[[Phase 1 회고](https://claude.ai/chat/Phase-1-%ED%9A%8C%EA%B3%A0)](Phase-1-회고)__
* __[[Phase 2 회고](https://claude.ai/chat/Phase-2-%ED%9A%8C%EA%B3%A0)](Phase-2-회고)__
* __[[Phase 3 회고](https://claude.ai/chat/Phase-3-%ED%9A%8C%EA%B3%A0)](Phase-3-회고)__

#### 📌 릴리즈 노트
* __[[v1.0.0 릴리즈](https://claude.ai/chat/v1.0.0-%EB%A6%B4%EB%A6%AC%EC%A6%88)](v1.0.0-릴리즈)__
* __[[Known Issues](https://claude.ai/chat/Known-Issues)](Known-Issues)__

#### 🙋 회의록
* __[[Sprint Planning](https://claude.ai/chat/Sprint-Planning)](Sprint-Planning)__
* __[[Weekly Sync](https://claude.ai/chat/Weekly-Sync)](Weekly-Sync)__

---

### 📚 참고 자료
* __[[k3s 공식 문서](https://docs.k3s.io/)](https://docs.k3s.io/)__
* __[[ArgoCD 공식 문서](https://argo-cd.readthedocs.io/)](https://argo-cd.readthedocs.io/)__
* __[[Prometheus Operator](https://prometheus-operator.dev/)](https://prometheus-operator.dev/)__
* __[[k6 가이드](https://k6.io/docs/)](https://k6.io/docs/)__
* __[[FastAPI 문서](https://fastapi.tiangolo.com/)](https://fastapi.tiangolo.com/)__