# 🛒 DropX Wiki

> 대규모 선착순 주문 시스템 설계 문서

---

## 📌 프로젝트 개요

DropX는 5,000명의 User 동시 접속 환경에서도 재고 정합성을 보장하기 위해 설계된 Kubernetes 기반 MSA 주문 시스템입니다.

---

## 🧭 문서 목차

- [Screen Composition](./01-Screen-Composition)
- [API Specification](./02-API-Specification)
- [ERD](./03-ERD)
- [Application Architecture](./04-Application-Architecture)
- [Infrastructure Architecture](./05-Infrastructure-Architecture)
- [Performance Test](./06-Performance-Test)
- [Troubleshooting](./07-Troubleshooting)

---

## 🎯 핵심 설계 포인트

- Redis Atomic 연산 기반 재고 보호
- HPA 기반 트래픽 자동 확장
- ArgoCD GitOps 배포
- Prometheus/Grafana 관측
- StatefulSet을 활용한 데이터 영속성 보장
- Ingress Controller를 통한 L7 로드밸런싱 및 보안
- 가용성 검증을 위한 Chaos Engineering
---

## 🔗 Repository

- Main Repo: (여기에 링크)
- Kanban: (여기에 링크)