# Longhorn vs NFS

## 비교 분석

### Longhorn
```
장점:
  - 블록 스토리지 복제 (replica=2 기본)
  - 노드 장애 시 다른 노드에서 즉시 마운트
  - Helm으로 설치, k3s 공식 지원
  - 자동 스냅샷, 백업 정책 설정 가능
  - Grafana 대시보드 내장

단점:
  - NFS 대비 메모리 사용량 높음 (~300Mi)
  - iscsi 커널 모듈 필요 (Ubuntu 기본 포함)
  - 소규모 클러스터에서 오버헤드 있음
```

### NFS
```
장점:
  - 설정 단순 (apt install nfs-server)
  - ReadWriteMany 지원 (Longhorn은 RWO만)
  - 운영 오버헤드 낮음

단점:
  - NFS 서버 자체가 단일 장애점
  - 네트워크 레이턴시 추가
  - 백업/복구 수동 관리
  - 데이터 복제 없음
```

---

## DropX 선택: Longhorn

DropX에서 NFS 대신 Longhorn을 선택한 이유:
```
1. MySQL 데이터 복제 필수
   NFS는 단일 서버 → 장애 시 MySQL 접근 불가
   Longhorn은 replica=2 → 노드 1개 장애 허용

2. RWO로 충분
   MySQL/Redis는 단일 Pod 접근
   ReadWriteMany 불필요

3. k3s 생태계 통합
   Rancher + k3s + Longhorn 공식 스택
   모니터링 통합 용이
```

---

## Longhorn 복제 동작
```
MySQL Pod (Worker Node 2)
  │ 쓰기 요청
  ▼
Longhorn Volume
  ├── Primary Replica → Worker Node 2 디스크
  └── Secondary Replica → Worker Node 1 디스크 (자동 동기화)

Worker Node 2 장애 시:
  K8s MySQL Pod 재스케줄 → Worker Node 1
  Longhorn → Secondary Replica를 Primary로 승격
  MySQL 재시작 → 데이터 손실 없음
```