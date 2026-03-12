<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📊 설계 vs 이행 비교 분석</h1>
<blockquote>
<p>초기 설계 계획과 실제 구현 내용의 차이점을 비교 분석하여 향후 프로젝트에 반영</p>
</blockquote>
<hr>
<h2>🎯 문서 목적</h2>
<h3>왜 설계와 이행을 분리하는가?</h3>
<p><strong>핵심 원칙:</strong></p>
<ul>
<li>✅ <strong>설계 문서</strong>: 최초 계획, 수정 금지 (기준점)</li>
<li>✅ <strong>이행 문서</strong>: 실제 구현, 변경 이력 기록</li>
<li>✅ <strong>비교 분석</strong>: 차이점과 이유 명확화</li>
</ul>
<p><strong>목적:</strong></p>
<ol>
<li>초기 설계 의도 보존</li>
<li>실제 구현 과정에서의 학습 기록</li>
<li>차기 프로젝트 개선점 도출</li>
<li>기술 의사결정 근거 문서화</li>
</ol>
<hr>
<h2>📐 아키텍처 비교</h2>
<h3>1. 노드 구성</h3>
<h4>설계 (초기 계획)</h4>
<pre><code>┌──────────────────────┐
│   단일 노드 k3s      │
│   192.168.10.99      │
│   2 vCPU, 12GB RAM   │
└──────────────────────┘
</code></pre>
<p><strong>설계 근거:</strong></p>
<ul>
<li>학습 목적의 프로토타입</li>
<li>비용 절감 (VM 1개)</li>
<li>빠른 구축</li>
</ul>
<h4>이행 (실제 구현)</h4>
<pre><code>┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   Master    │ │  Worker-1   │ │  Worker-2   │
│ 192.168.10  │ │ 192.168.10  │ │ 192.168.10  │
│     .99     │ │    .101     │ │    .102     │
│ 2vCPU, 8GB  │ │ 4vCPU, 16GB │ │ 4vCPU, 16GB │
└─────────────┘ └─────────────┘ └─────────────┘
</code></pre>
<p><strong>변경 이유:</strong></p>
<ul>
<li>❌ <strong>문제</strong>: 5,000 VU 부하 시 p95 850ms (목표 200ms 미달)</li>
<li>❌ <strong>문제</strong>: CPU 95%+, OOMKilled 발생</li>
<li>✅ <strong>해결</strong>: 3 노드로 확장 → CPU/메모리 분산</li>
</ul>
<p><strong>변경 시점:</strong> Phase 6 부하 테스트 후</p>
<hr>
<h3>2. 스토리지</h3>
<h4>설계</h4>

항목 | 값
-- | --
Provisioner | local-path
복제 | 없음 (단일 노드)
백업 | 수동 (mysqldump)


<hr>
<h2>📚 관련 문서</h2>
<p><strong>설계 문서:</strong></p>
<ul>
<li><a href="https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98">전체 아키텍처</a></li>
<li><a href="https://claude.ai/chat/%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%98%88%EC%82%B0-%EA%B3%84%ED%9A%8D">리소스 예산 계획</a></li>
</ul>
<p><strong>이행 문서:</strong></p>
<ul>
<li><a href="https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-%ED%99%95%EC%9E%A5">단일 노드 → 멀티 노드 확장</a></li>
<li><a href="https://claude.ai/chat/%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D-%EB%B0%8F-%ED%95%B4%EA%B2%B0">병목 지점 분석 및 해결</a></li>
</ul>
<p><strong>비교 분석:</strong></p>
<ul>
<li><a href="https://claude.ai/chat/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%B3%80%EA%B2%BD-%EB%A1%9C%EA%B7%B8">아키텍처 변경 로그</a></li>
<li><a href="https://claude.ai/chat/%EC%84%B1%EB%8A%A5-%ED%8A%9C%EB%8B%9D-%EC%A0%81%EC%9A%A9-%EC%82%AC%ED%95%AD">성능 튜닝 적용 사항</a></li>
</ul>
<hr>
<p><a href="https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98">← 설계 문서</a> | <a href="https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-%ED%99%95%EC%9E%A5">이행 문서 →</a></p></body></html><!--EndFragment-->
</body>
</html># 📊 설계 vs 이행 비교 분석

> 초기 설계 계획과 실제 구현 내용의 차이점을 비교 분석하여 향후 프로젝트에 반영

---

## 🎯 문서 목적

### 왜 설계와 이행을 분리하는가?

**핵심 원칙:**
- ✅ **설계 문서**: 최초 계획, 수정 금지 (기준점)
- ✅ **이행 문서**: 실제 구현, 변경 이력 기록
- ✅ **비교 분석**: 차이점과 이유 명확화

**목적:**
1. 초기 설계 의도 보존
2. 실제 구현 과정에서의 학습 기록
3. 차기 프로젝트 개선점 도출
4. 기술 의사결정 근거 문서화

---

## 📐 아키텍처 비교

### 1. 노드 구성

#### 설계 (초기 계획)
```
┌──────────────────────┐
│   단일 노드 k3s      │
│   192.168.10.99      │
│   2 vCPU, 12GB RAM   │
└──────────────────────┘
```

**설계 근거:**
- 학습 목적의 프로토타입
- 비용 절감 (VM 1개)
- 빠른 구축

#### 이행 (실제 구현)
```
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   Master    │ │  Worker-1   │ │  Worker-2   │
│ 192.168.10  │ │ 192.168.10  │ │ 192.168.10  │
│     .99     │ │    .101     │ │    .102     │
│ 2vCPU, 8GB  │ │ 4vCPU, 16GB │ │ 4vCPU, 16GB │
└─────────────┘ └─────────────┘ └─────────────┘
```

**변경 이유:**
- ❌ **문제**: 5,000 VU 부하 시 p95 850ms (목표 200ms 미달)
- ❌ **문제**: CPU 95%+, OOMKilled 발생
- ✅ **해결**: 3 노드로 확장 → CPU/메모리 분산

**변경 시점:** Phase 6 부하 테스트 후

---

### 2. 스토리지

#### 설계
| 항목 | 값 |
|------|-----|
| **Provisioner** | local-path |
| **복제** | 없음 (단일 노드) |
| **백업** | 수동 (mysqldump) |

**설계 근거:**
- k3s 기본 제공 (별도 설치 불필요)
- 단일 노드에서는 복제 의미 없음

#### 이행
| 항목 | 값 |
|------|-----|
| **Provisioner** | Longhorn |
| **복제** | 2 replica |
| **백업** | 자동 스냅샷 (매 1시간) |

**변경 이유:**
- ❌ **문제**: Worker-1 장애 시 MySQL 데이터 접근 불가
- ✅ **해결**: Longhorn으로 데이터 복제 → 노드 장애 내성

**변경 시점:** 멀티 노드 확장 시

---

### 3. HPA 설정

#### 설계
```yaml
spec:
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 70
```

**설계 근거:**
- 단일 노드에서 최대 5개 Pod 구동 가능 예상

#### 이행
```yaml
spec:
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 60
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15
```

**변경 이유:**
- ❌ **문제**: 70% CPU에서 스케일링 시작 → 늦음
- ❌ **문제**: 5개 replica로는 5,000 VU 처리 불가
- ✅ **해결**: 60% 트리거 + 최대 10개 + 빠른 스케일업

**변경 시점:** Phase 6 부하 테스트 후

---

## 🚀 배포 프로세스 비교

### 1. CI/CD 파이프라인

#### 설계
```yaml
stages:
  - build
  - push
  - deploy

deploy:
  script:
    - kubectl apply -f manifests/
```

**설계 근거:**
- 간단한 kubectl apply로 배포
- GitLab CI에서 직접 배포

#### 이행
```yaml
stages:
  - build
  - push
  - update-manifest

update-manifest:
  script:
    - sed -i "s|image:.*|image: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA|" values.yaml
    - git commit -m "Update image tag"
    - git push
```

**변경 이유:**
- ❌ **문제**: kubectl apply는 GitOps 원칙 위배
- ✅ **해결**: ArgoCD가 Git을 watch → 자동 배포

**변경 시점:** Phase 4 ArgoCD 연동 시

---

### 2. Secret 관리

#### 설계
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: dropx-secret
type: Opaque
data:
  mysql-root-password: <base64>
```

**설계 근거:**
- Kubernetes 기본 Secret 사용
- Git에 커밋하지 않음 (수동 적용)

#### 이행
```bash
# Sealed Secrets 사용
kubeseal --format=yaml < secret.yaml > sealed-secret.yaml
git add sealed-secret.yaml
git commit -m "Add sealed secret"
```

**변경 이유:**
- ❌ **문제**: Secret을 수동으로 각 환경에 적용 → 휴먼 에러
- ✅ **해결**: Sealed Secrets로 암호화하여 Git에 커밋 가능

**변경 시점:** Phase 4 GitOps 연동 시

---

## 📊 성능 목표 비교

### 부하 테스트 결과

| 메트릭 | 설계 목표 | 단일 노드 결과 | 멀티 노드 결과 | 달성 여부 |
|--------|----------|---------------|---------------|-----------|
| **p95 응답 시간** | ≤ 200ms | 850ms | 185ms | ✅ |
| **동시 사용자** | 5,000 VU | 3,000 VU | 5,000 VU | ✅ |
| **재고 음수** | 0건 | 0건 | 0건 | ✅ |
| **Pod 복구** | ≤ 30초 | 45초 | 28초 | ✅ |

**분석:**
- 단일 노드에서는 성능 목표 미달
- 멀티 노드 확장 후 모든 목표 달성

---

## 🔄 리소스 예산 비교

### 설계 (단일 노드)
| 컴포넌트 | CPU Request | Memory Request |
|---------|------------|----------------|
| MySQL | 250m | 512Mi |
| Redis | 100m | 256Mi |
| order-service × 5 | 1000m | 1280Mi |
| **합계** | ~2270m | ~4.1Gi |

**설계 근거:**
- 12GB RAM 내 여유 있게 배치

### 이행 (멀티 노드)
| 컴포넌트 | CPU Request | Memory Request | 배치 노드 |
|---------|------------|----------------|----------|
| MySQL | 500m | 1Gi | Worker-1 |
| Redis | 200m | 512Mi | Worker-2 |
| order-service × 10 | 2000m | 2560Mi | Worker-1, 2 분산 |
| **합계** | ~5000m | ~8Gi | - |

**변경 이유:**
- 멀티 노드 환경에서 리소스 여유 생김
- MySQL, Redis 성능 향상을 위해 Request 증량

---

## 📝 교훈 및 개선점

### 설계 단계에서 놓친 점

| 항목 | 문제 | 향후 개선 |
|------|------|----------|
| **용량 계획** | 이론상 계산만 함 → 실제 부하 테스트 없음 | 설계 단계에 Proof of Concept 포함 |
| **확장성** | 단일 노드 전제 → 확장 시나리오 부재 | 초기부터 멀티 노드 고려 |
| **백업 전략** | 수동 백업만 계획 | 자동화된 백업 솔루션 필수 |
| **모니터링** | 기본 메트릭만 수집 | 비즈니스 메트릭 (재고, 주문 성공률) 포함 |

---

### 잘한 점

| 항목 | 내용 |
|------|------|
| **재고 정합성** | Redis Lua Script 설계 → 음수 재고 0건 달성 |
| **GitOps** | 초기부터 ArgoCD 계획 → 배포 자동화 성공 |
| **메트릭 수집** | Prometheus 통합 → 병목 지점 빠르게 파악 |
| **API 설계** | JWT 인증, RESTful 설계 → 변경 없이 그대로 사용 |

---

## 🎓 차기 프로젝트 적용 사항

### 설계 단계 체크리스트

- [ ] **성능 목표 명확화**: p95, TPS, 동시 사용자 수치화
- [ ] **PoC 실시**: 핵심 기능 프로토타입으로 검증
- [ ] **부하 테스트 시나리오 사전 작성**: k6 스크립트 먼저 작성
- [ ] **확장 시나리오 포함**: 멀티 노드 전제로 설계
- [ ] **백업/복구 절차 문서화**: RTO/RPO 목표 설정
- [ ] **모니터링 메트릭 정의**: 비즈니스 메트릭 포함

### 기술 스택 재검토

| 기술 | 유지 | 변경 고려 | 이유 |
|------|------|----------|------|
| **k3s** | ✅ | - | 경량, 충분한 기능 |
| **FastAPI** | ✅ | - | 비동기 성능 우수 |
| **Redis** | ✅ | - | Lua Script 완벽 동작 |
| **MySQL** | ✅ | PostgreSQL 검토 | JSON 필드 필요 시 |
| **local-path** | ❌ | Longhorn ✅ | 고가용성 필수 |
| **Sealed Secrets** | ✅ | External Secrets 검토 | AWS Secrets Manager 연동 |

---

## 📚 관련 문서

**설계 문서:**
- [[전체 아키텍처](https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](전체-아키텍처)
- [[리소스 예산 계획](https://claude.ai/chat/%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%98%88%EC%82%B0-%EA%B3%84%ED%9A%8D)](리소스-예산-계획)

**이행 문서:**
- [[단일 노드 → 멀티 노드 확장](https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-%ED%99%95%EC%9E%A5)](단일-노드-멀티-노드-확장)
- [[병목 지점 분석 및 해결](https://claude.ai/chat/%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D-%EB%B0%8F-%ED%95%B4%EA%B2%B0)](병목-지점-분석-및-해결)

**비교 분석:**
- [[아키텍처 변경 로그](https://claude.ai/chat/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%B3%80%EA%B2%BD-%EB%A1%9C%EA%B7%B8)](아키텍처-변경-로그)
- [[성능 튜닝 적용 사항](https://claude.ai/chat/%EC%84%B1%EB%8A%A5-%ED%8A%9C%EB%8B%9D-%EC%A0%81%EC%9A%A9-%EC%82%AC%ED%95%AD)](성능-튜닝-적용-사항)

---

[[← 설계 문서](https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](전체-아키텍처) | [[이행 문서 →](https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-%ED%99%95%EC%9E%A5)](단일-노드-멀티-노드-확장)<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📊 설계 vs 이행 비교 분석</h1>
<blockquote>
<p>초기 설계 계획과 실제 구현 내용의 차이점을 비교 분석하여 향후 프로젝트에 반영</p>
</blockquote>
<hr>
<h2>🎯 문서 목적</h2>
<h3>왜 설계와 이행을 분리하는가?</h3>
<p><strong>핵심 원칙:</strong></p>
<ul>
<li>✅ <strong>설계 문서</strong>: 최초 계획, 수정 금지 (기준점)</li>
<li>✅ <strong>이행 문서</strong>: 실제 구현, 변경 이력 기록</li>
<li>✅ <strong>비교 분석</strong>: 차이점과 이유 명확화</li>
</ul>
<p><strong>목적:</strong></p>
<ol>
<li>초기 설계 의도 보존</li>
<li>실제 구현 과정에서의 학습 기록</li>
<li>차기 프로젝트 개선점 도출</li>
<li>기술 의사결정 근거 문서화</li>
</ol>
<hr>
<h2>📐 아키텍처 비교</h2>
<h3>1. 노드 구성</h3>
<h4>설계 (초기 계획)</h4>
<pre><code>┌──────────────────────┐
│   단일 노드 k3s      │
│   192.168.10.99      │
│   2 vCPU, 12GB RAM   │
└──────────────────────┘
</code></pre>
<p><strong>설계 근거:</strong></p>
<ul>
<li>학습 목적의 프로토타입</li>
<li>비용 절감 (VM 1개)</li>
<li>빠른 구축</li>
</ul>
<h4>이행 (실제 구현)</h4>
<pre><code>┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   Master    │ │  Worker-1   │ │  Worker-2   │
│ 192.168.10  │ │ 192.168.10  │ │ 192.168.10  │
│     .99     │ │    .101     │ │    .102     │
│ 2vCPU, 8GB  │ │ 4vCPU, 16GB │ │ 4vCPU, 16GB │
└─────────────┘ └─────────────┘ └─────────────┘
</code></pre>
<p><strong>변경 이유:</strong></p>
<ul>
<li>❌ <strong>문제</strong>: 5,000 VU 부하 시 p95 850ms (목표 200ms 미달)</li>
<li>❌ <strong>문제</strong>: CPU 95%+, OOMKilled 발생</li>
<li>✅ <strong>해결</strong>: 3 노드로 확장 → CPU/메모리 분산</li>
</ul>
<p><strong>변경 시점:</strong> Phase 6 부하 테스트 후</p>
<hr>
<h3>2. 스토리지</h3>
<h4>설계</h4>

항목 | 값
-- | --
Provisioner | local-path
복제 | 없음 (단일 노드)
백업 | 수동 (mysqldump)


<hr>
<h2>📚 관련 문서</h2>
<p><strong>설계 문서:</strong></p>
<ul>
<li><a href="https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98">전체 아키텍처</a></li>
<li><a href="https://claude.ai/chat/%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%98%88%EC%82%B0-%EA%B3%84%ED%9A%8D">리소스 예산 계획</a></li>
</ul>
<p><strong>이행 문서:</strong></p>
<ul>
<li><a href="https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-%ED%99%95%EC%9E%A5">단일 노드 → 멀티 노드 확장</a></li>
<li><a href="https://claude.ai/chat/%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D-%EB%B0%8F-%ED%95%B4%EA%B2%B0">병목 지점 분석 및 해결</a></li>
</ul>
<p><strong>비교 분석:</strong></p>
<ul>
<li><a href="https://claude.ai/chat/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%B3%80%EA%B2%BD-%EB%A1%9C%EA%B7%B8">아키텍처 변경 로그</a></li>
<li><a href="https://claude.ai/chat/%EC%84%B1%EB%8A%A5-%ED%8A%9C%EB%8B%9D-%EC%A0%81%EC%9A%A9-%EC%82%AC%ED%95%AD">성능 튜닝 적용 사항</a></li>
</ul>
<hr>
<p><a href="https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98">← 설계 문서</a> | <a href="https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-%ED%99%95%EC%9E%A5">이행 문서 →</a></p></body></html><!--EndFragment-->
</body>
</html># 📊 설계 vs 이행 비교 분석

> 초기 설계 계획과 실제 구현 내용의 차이점을 비교 분석하여 향후 프로젝트에 반영

---

## 🎯 문서 목적

### 왜 설계와 이행을 분리하는가?

**핵심 원칙:**
- ✅ **설계 문서**: 최초 계획, 수정 금지 (기준점)
- ✅ **이행 문서**: 실제 구현, 변경 이력 기록
- ✅ **비교 분석**: 차이점과 이유 명확화

**목적:**
1. 초기 설계 의도 보존
2. 실제 구현 과정에서의 학습 기록
3. 차기 프로젝트 개선점 도출
4. 기술 의사결정 근거 문서화

---

## 📐 아키텍처 비교

### 1. 노드 구성

#### 설계 (초기 계획)
```
┌──────────────────────┐
│   단일 노드 k3s      │
│   192.168.10.99      │
│   2 vCPU, 12GB RAM   │
└──────────────────────┘
```

**설계 근거:**
- 학습 목적의 프로토타입
- 비용 절감 (VM 1개)
- 빠른 구축

#### 이행 (실제 구현)
```
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   Master    │ │  Worker-1   │ │  Worker-2   │
│ 192.168.10  │ │ 192.168.10  │ │ 192.168.10  │
│     .99     │ │    .101     │ │    .102     │
│ 2vCPU, 8GB  │ │ 4vCPU, 16GB │ │ 4vCPU, 16GB │
└─────────────┘ └─────────────┘ └─────────────┘
```

**변경 이유:**
- ❌ **문제**: 5,000 VU 부하 시 p95 850ms (목표 200ms 미달)
- ❌ **문제**: CPU 95%+, OOMKilled 발생
- ✅ **해결**: 3 노드로 확장 → CPU/메모리 분산

**변경 시점:** Phase 6 부하 테스트 후

---

### 2. 스토리지

#### 설계
| 항목 | 값 |
|------|-----|
| **Provisioner** | local-path |
| **복제** | 없음 (단일 노드) |
| **백업** | 수동 (mysqldump) |

**설계 근거:**
- k3s 기본 제공 (별도 설치 불필요)
- 단일 노드에서는 복제 의미 없음

#### 이행
| 항목 | 값 |
|------|-----|
| **Provisioner** | Longhorn |
| **복제** | 2 replica |
| **백업** | 자동 스냅샷 (매 1시간) |

**변경 이유:**
- ❌ **문제**: Worker-1 장애 시 MySQL 데이터 접근 불가
- ✅ **해결**: Longhorn으로 데이터 복제 → 노드 장애 내성

**변경 시점:** 멀티 노드 확장 시

---

### 3. HPA 설정

#### 설계
```yaml
spec:
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 70
```

**설계 근거:**
- 단일 노드에서 최대 5개 Pod 구동 가능 예상

#### 이행
```yaml
spec:
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 60
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15
```

**변경 이유:**
- ❌ **문제**: 70% CPU에서 스케일링 시작 → 늦음
- ❌ **문제**: 5개 replica로는 5,000 VU 처리 불가
- ✅ **해결**: 60% 트리거 + 최대 10개 + 빠른 스케일업

**변경 시점:** Phase 6 부하 테스트 후

---

## 🚀 배포 프로세스 비교

### 1. CI/CD 파이프라인

#### 설계
```yaml
stages:
  - build
  - push
  - deploy

deploy:
  script:
    - kubectl apply -f manifests/
```

**설계 근거:**
- 간단한 kubectl apply로 배포
- GitLab CI에서 직접 배포

#### 이행
```yaml
stages:
  - build
  - push
  - update-manifest

update-manifest:
  script:
    - sed -i "s|image:.*|image: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA|" values.yaml
    - git commit -m "Update image tag"
    - git push
```

**변경 이유:**
- ❌ **문제**: kubectl apply는 GitOps 원칙 위배
- ✅ **해결**: ArgoCD가 Git을 watch → 자동 배포

**변경 시점:** Phase 4 ArgoCD 연동 시

---

### 2. Secret 관리

#### 설계
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: dropx-secret
type: Opaque
data:
  mysql-root-password: <base64>
```

**설계 근거:**
- Kubernetes 기본 Secret 사용
- Git에 커밋하지 않음 (수동 적용)

#### 이행
```bash
# Sealed Secrets 사용
kubeseal --format=yaml < secret.yaml > sealed-secret.yaml
git add sealed-secret.yaml
git commit -m "Add sealed secret"
```

**변경 이유:**
- ❌ **문제**: Secret을 수동으로 각 환경에 적용 → 휴먼 에러
- ✅ **해결**: Sealed Secrets로 암호화하여 Git에 커밋 가능

**변경 시점:** Phase 4 GitOps 연동 시

---

## 📊 성능 목표 비교

### 부하 테스트 결과

| 메트릭 | 설계 목표 | 단일 노드 결과 | 멀티 노드 결과 | 달성 여부 |
|--------|----------|---------------|---------------|-----------|
| **p95 응답 시간** | ≤ 200ms | 850ms | 185ms | ✅ |
| **동시 사용자** | 5,000 VU | 3,000 VU | 5,000 VU | ✅ |
| **재고 음수** | 0건 | 0건 | 0건 | ✅ |
| **Pod 복구** | ≤ 30초 | 45초 | 28초 | ✅ |

**분석:**
- 단일 노드에서는 성능 목표 미달
- 멀티 노드 확장 후 모든 목표 달성

---

## 🔄 리소스 예산 비교

### 설계 (단일 노드)
| 컴포넌트 | CPU Request | Memory Request |
|---------|------------|----------------|
| MySQL | 250m | 512Mi |
| Redis | 100m | 256Mi |
| order-service × 5 | 1000m | 1280Mi |
| **합계** | ~2270m | ~4.1Gi |

**설계 근거:**
- 12GB RAM 내 여유 있게 배치

### 이행 (멀티 노드)
| 컴포넌트 | CPU Request | Memory Request | 배치 노드 |
|---------|------------|----------------|----------|
| MySQL | 500m | 1Gi | Worker-1 |
| Redis | 200m | 512Mi | Worker-2 |
| order-service × 10 | 2000m | 2560Mi | Worker-1, 2 분산 |
| **합계** | ~5000m | ~8Gi | - |

**변경 이유:**
- 멀티 노드 환경에서 리소스 여유 생김
- MySQL, Redis 성능 향상을 위해 Request 증량

---

## 📝 교훈 및 개선점

### 설계 단계에서 놓친 점

| 항목 | 문제 | 향후 개선 |
|------|------|----------|
| **용량 계획** | 이론상 계산만 함 → 실제 부하 테스트 없음 | 설계 단계에 Proof of Concept 포함 |
| **확장성** | 단일 노드 전제 → 확장 시나리오 부재 | 초기부터 멀티 노드 고려 |
| **백업 전략** | 수동 백업만 계획 | 자동화된 백업 솔루션 필수 |
| **모니터링** | 기본 메트릭만 수집 | 비즈니스 메트릭 (재고, 주문 성공률) 포함 |

---

### 잘한 점

| 항목 | 내용 |
|------|------|
| **재고 정합성** | Redis Lua Script 설계 → 음수 재고 0건 달성 |
| **GitOps** | 초기부터 ArgoCD 계획 → 배포 자동화 성공 |
| **메트릭 수집** | Prometheus 통합 → 병목 지점 빠르게 파악 |
| **API 설계** | JWT 인증, RESTful 설계 → 변경 없이 그대로 사용 |

---

## 🎓 차기 프로젝트 적용 사항

### 설계 단계 체크리스트

- [ ] **성능 목표 명확화**: p95, TPS, 동시 사용자 수치화
- [ ] **PoC 실시**: 핵심 기능 프로토타입으로 검증
- [ ] **부하 테스트 시나리오 사전 작성**: k6 스크립트 먼저 작성
- [ ] **확장 시나리오 포함**: 멀티 노드 전제로 설계
- [ ] **백업/복구 절차 문서화**: RTO/RPO 목표 설정
- [ ] **모니터링 메트릭 정의**: 비즈니스 메트릭 포함

### 기술 스택 재검토

| 기술 | 유지 | 변경 고려 | 이유 |
|------|------|----------|------|
| **k3s** | ✅ | - | 경량, 충분한 기능 |
| **FastAPI** | ✅ | - | 비동기 성능 우수 |
| **Redis** | ✅ | - | Lua Script 완벽 동작 |
| **MySQL** | ✅ | PostgreSQL 검토 | JSON 필드 필요 시 |
| **local-path** | ❌ | Longhorn ✅ | 고가용성 필수 |
| **Sealed Secrets** | ✅ | External Secrets 검토 | AWS Secrets Manager 연동 |

---

## 📚 관련 문서

**설계 문서:**
- [[전체 아키텍처](https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](전체-아키텍처)
- [[리소스 예산 계획](https://claude.ai/chat/%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%98%88%EC%82%B0-%EA%B3%84%ED%9A%8D)](리소스-예산-계획)

**이행 문서:**
- [[단일 노드 → 멀티 노드 확장](https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-%ED%99%95%EC%9E%A5)](단일-노드-멀티-노드-확장)
- [[병목 지점 분석 및 해결](https://claude.ai/chat/%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D-%EB%B0%8F-%ED%95%B4%EA%B2%B0)](병목-지점-분석-및-해결)

**비교 분석:**
- [[아키텍처 변경 로그](https://claude.ai/chat/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%B3%80%EA%B2%BD-%EB%A1%9C%EA%B7%B8)](아키텍처-변경-로그)
- [[성능 튜닝 적용 사항](https://claude.ai/chat/%EC%84%B1%EB%8A%A5-%ED%8A%9C%EB%8B%9D-%EC%A0%81%EC%9A%A9-%EC%82%AC%ED%95%AD)](성능-튜닝-적용-사항)

---

[[← 설계 문서](https://claude.ai/chat/%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](전체-아키텍처) | [[이행 문서 →](https://claude.ai/chat/%EB%8B%A8%EC%9D%BC-%EB%85%B8%EB%93%9C-%EB%A9%80%ED%8B%B0-%EB%85%B8%EB%93%9C-%ED%99%95%EC%9E%A5)](단일-노드-멀티-노드-확장)