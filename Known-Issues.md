<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Known Issues</h1>
<blockquote>
<p><strong>프로젝트</strong>: DropX — 고트래픽 스니커 이커머스 플랫폼<br>
<strong>범위</strong>: 부하 테스트 · 인프라 · 검증 전 과정에서 발생한 실제 이슈 기록<br>
<strong>상태 기준</strong>: 🔴 미해결 · 🟡 우회 중 · 🟢 해결 완료</p>
</blockquote>
<hr>
<h2>목차</h2>
<ul>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#application-layer">Application Layer</a>
<ul>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-001--get-apiorders-500-internal-server-error">ISSUE-001 · GET /api/orders 500 Internal Server Error</a></li>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-002--get-apiorders-%EC%9D%B8%EC%A6%9D-%EB%AF%B8%EC%A0%81%EC%9A%A9">ISSUE-002 · GET /api/orders 인증 미적용</a></li>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-003--%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%88%9C%EC%84%9C-%EC%97%AD%EC%A0%84--%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A0%95%ED%95%A9%EC%84%B1-%EC%98%A4%EB%A5%98">ISSUE-003 · 트랜잭션 순서 역전 — 데이터 정합성 오류</a></li>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-004--redis-%EC%9E%AC%EA%B3%A0-%EB%A1%A4%EB%B0%B1-%EB%88%84%EB%9D%BD">ISSUE-004 · Redis 재고 롤백 누락</a></li>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-005--%EC%9E%AC%EA%B3%A0-%ED%82%A4-%EB%B6%88%EC%9D%BC%EC%B9%98--%EC%82%AC%EC%9D%B4%EC%A6%88-%EC%A0%95%EA%B7%9C%ED%99%94-%EB%88%84%EB%9D%BD">ISSUE-005 · 재고 키 불일치 — 사이즈 정규화 누락</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#infrastructure-layer">Infrastructure Layer</a>
<ul>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-006--metallb-specloadbalancerip-%EA%B1%B0%EB%B6%80">ISSUE-006 · MetalLB spec.loadBalancerIP 거부</a></li>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-007--argocd-imagetag-%EB%AF%B8%EB%8F%99%EA%B8%B0%ED%99%94">ISSUE-007 · ArgoCD imageTag 미동기화</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#load-test--validation">Load Test &amp; Validation</a>
<ul>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-008--p95-%EC%9D%91%EB%8B%B5%EC%8B%9C%EA%B0%84-200ms-%EC%B4%88%EA%B3%BC">ISSUE-008 · p95 응답시간 200ms 초과</a></li>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-009--%EA%B3%A0%EB%B6%80%ED%95%98-%ED%99%98%EA%B2%BD-%EC%9E%AC%EA%B3%A0-%EC%9D%8C%EC%88%98-%EB%B0%9C%EC%83%9D">ISSUE-009 · 고부하 환경 재고 음수 발생</a></li>
<li><a href="https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-010--pod-%EA%B0%95%EC%A0%9C-%EC%A2%85%EB%A3%8C-%ED%9B%84-%ED%8A%B8%EB%9E%98%ED%94%BD-%EB%8B%A8%EC%A0%88">ISSUE-010 · Pod 강제 종료 후 트래픽 단절</a></li>
</ul>
</li>
</ul>
<hr>
<h2>Application Layer</h2>
<hr>
<h3>ISSUE-001 · GET /api/orders 500 Internal Server Error</h3>

항목 | 내용
-- | --
상태 | 🟢 해결 완료
서비스 | order-service
엔드포인트 | GET /api/orders
심각도 | Critical
발생 조건 | 유효한 JWT를 포함한 모든 요청


<hr>
&lt;div align="center"&gt;
<p>모든 이슈 해결 완료 · 최종 검증: p95 ≤ 200ms · 재고 음수 0건 · Pod 장애 내성 확인</p>
&lt;/div&gt;</body></html><!--EndFragment-->
</body>
</html># Known Issues

> **프로젝트**: DropX — 고트래픽 스니커 이커머스 플랫폼  
> **범위**: 부하 테스트 · 인프라 · 검증 전 과정에서 발생한 실제 이슈 기록  
> **상태 기준**: 🔴 미해결 · 🟡 우회 중 · 🟢 해결 완료

---

## 목차

- [[Application Layer](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#application-layer)](#application-layer)
  - [[ISSUE-001 · GET /api/orders 500 Internal Server Error](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-001--get-apiorders-500-internal-server-error)](#issue-001--get-apiorders-500-internal-server-error)
  - [[ISSUE-002 · GET /api/orders 인증 미적용](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-002--get-apiorders-%EC%9D%B8%EC%A6%9D-%EB%AF%B8%EC%A0%81%EC%9A%A9)](#issue-002--get-apiorders-인증-미적용)
  - [[ISSUE-003 · 트랜잭션 순서 역전 — 데이터 정합성 오류](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-003--%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%88%9C%EC%84%9C-%EC%97%AD%EC%A0%84--%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A0%95%ED%95%A9%EC%84%B1-%EC%98%A4%EB%A5%98)](#issue-003--트랜잭션-순서-역전--데이터-정합성-오류)
  - [[ISSUE-004 · Redis 재고 롤백 누락](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-004--redis-%EC%9E%AC%EA%B3%A0-%EB%A1%A4%EB%B0%B1-%EB%88%84%EB%9D%BD)](#issue-004--redis-재고-롤백-누락)
  - [[ISSUE-005 · 재고 키 불일치 — 사이즈 정규화 누락](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-005--%EC%9E%AC%EA%B3%A0-%ED%82%A4-%EB%B6%88%EC%9D%BC%EC%B9%98--%EC%82%AC%EC%9D%B4%EC%A6%88-%EC%A0%95%EA%B7%9C%ED%99%94-%EB%88%84%EB%9D%BD)](#issue-005--재고-키-불일치--사이즈-정규화-누락)
- [[Infrastructure Layer](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#infrastructure-layer)](#infrastructure-layer)
  - [[ISSUE-006 · MetalLB spec.loadBalancerIP 거부](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-006--metallb-specloadbalancerip-%EA%B1%B0%EB%B6%80)](#issue-006--metallb-specloadbalancerip-거부)
  - [[ISSUE-007 · ArgoCD imageTag 미동기화](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-007--argocd-imagetag-%EB%AF%B8%EB%8F%99%EA%B8%B0%ED%99%94)](#issue-007--argocd-imagetag-미동기화)
- [[Load Test & Validation](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#load-test--validation)](#load-test--validation)
  - [[ISSUE-008 · p95 응답시간 200ms 초과](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-008--p95-%EC%9D%91%EB%8B%B5%EC%8B%9C%EA%B0%84-200ms-%EC%B4%88%EA%B3%BC)](#issue-008--p95-응답시간-200ms-초과)
  - [[ISSUE-009 · 고부하 환경 재고 음수 발생](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-009--%EA%B3%A0%EB%B6%80%ED%95%98-%ED%99%98%EA%B2%BD-%EC%9E%AC%EA%B3%A0-%EC%9D%8C%EC%88%98-%EB%B0%9C%EC%83%9D)](#issue-009--고부하-환경-재고-음수-발생)
  - [[ISSUE-010 · Pod 강제 종료 후 트래픽 단절](https://claude.ai/chat/ab9c8da2-36e0-4f52-9bf2-d49a54bb9a3a#issue-010--pod-%EA%B0%95%EC%A0%9C-%EC%A2%85%EB%A3%8C-%ED%9B%84-%ED%8A%B8%EB%9E%98%ED%94%BD-%EB%8B%A8%EC%A0%88)](#issue-010--pod-강제-종료-후-트래픽-단절)

---

## Application Layer

---

### ISSUE-001 · GET /api/orders 500 Internal Server Error

| 항목 | 내용 |
|------|------|
| **상태** | 🟢 해결 완료 |
| **서비스** | order-service |
| **엔드포인트** | `GET /api/orders` |
| **심각도** | Critical |
| **발생 조건** | 유효한 JWT를 포함한 모든 요청 |

**증상**

```
HTTP/1.1 500 Internal Server Error
```

정상 토큰을 담아 요청해도 500이 반환되고 서비스 로그에 JWT 디코딩 예외가 출력됐다.

**원인**

`Authorization` 헤더를 직접 파싱하는 방식으로 구현되어 `"Bearer eyJ..."` 전체 문자열이 `jose.jwt.decode()`에 전달됐다. `python-jose`는 순수 토큰 문자열만 허용하므로 디코딩 단계에서 예외가 발생했다.

```python
# 문제 코드
token = request.headers.get("Authorization")  # "Bearer eyJ..." 전체
payload = jose.jwt.decode(token, SECRET_KEY, algorithms=["HS256"])  # 예외
```

**해결**

`HTTPBearer` 의존성을 통해 Bearer 접두사를 제거한 순수 토큰만 추출하도록 수정했다.

```python
credentials = await security(request)
token = credentials.credentials  # 순수 토큰만 추출
payload = jose.jwt.decode(token, settings.SECRET_KEY, algorithms=["HS256"])
```

**재발 방지**

- 모든 서비스에서 JWT 추출은 반드시 `HTTPBearer` 의존성을 통해 처리한다.
- `python-jose`는 `Bearer` 접두사를 자동으로 제거하지 않는다. PyJWT와 혼동 주의.

---

### ISSUE-002 · GET /api/orders 인증 미적용

| 항목 | 내용 |
|------|------|
| **상태** | 🟢 해결 완료 |
| **서비스** | order-service |
| **엔드포인트** | `GET /api/orders` |
| **심각도** | Critical |
| **발생 조건** | 토큰 없이 엔드포인트 호출 |

**증상**

인증 없이 `GET /api/orders`를 호출했을 때 200 응답과 함께 전체 주문 목록이 반환됐다. 타 사용자 주문까지 노출되는 상태였다.

**원인**

라우트 핸들러에 `Depends(get_current_user)`가 누락되어 있었고, `WHERE user_id = ?` 필터 없이 전체 주문을 조회했다.

```python
# 문제 코드
@router.get("/orders")
async def list_orders(db: AsyncSession = Depends(get_db)):
    stmt = select(Order)  # 전체 주문 반환
```

**해결**

인증 의존성 추가 및 본인 주문만 조회하도록 필터를 적용했다.

```python
@router.get("/orders")
async def list_orders(
    current_user: dict = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    stmt = select(Order).where(Order.user_id == current_user["sub"])
```

**재발 방지**

- 라우트 추가 시 `Depends(get_current_user)` 포함 여부를 코드 리뷰 체크리스트 항목으로 관리한다.
- 인증 누락은 정적 분석으로 감지되지 않으므로 반드시 통합 테스트로 검증해야 한다.

---

### ISSUE-003 · 트랜잭션 순서 역전 — 데이터 정합성 오류

| 항목 | 내용 |
|------|------|
| **상태** | 🟢 해결 완료 |
| **서비스** | order-service |
| **엔드포인트** | `POST /api/orders` |
| **심각도** | Critical |
| **발생 조건** | 주문 생성 중 Redis 오류 발생 시 |

**증상**

Redis 오류 발생 시 DB에는 주문이 기록됐으나 재고는 차감되지 않은 상태로 남았다. 반복 시 실제 재고보다 많은 주문이 생성될 수 있었다.

**원인**

`db.commit()`이 `redis.decrby()` 보다 먼저 실행됐다. Redis 작업 실패 시 이미 커밋된 DB를 롤백할 수 없는 구조였다.

```python
# 문제 코드 — 잘못된 실행 순서
await db.commit()                    # 1. DB 먼저 커밋
await redis.decrby(key, quantity)    # 2. 이후 Redis 차감 → 실패 시 DB 롤백 불가
```

**해결**

Redis 차감을 선행하고 성공 시에만 DB를 커밋하도록 순서를 재정렬했다.

```python
# 수정 코드 — 올바른 실행 순서
await redis.decrby(stock_key, quantity)  # 1. Redis 먼저
await db.commit()                        # 2. 성공 시에만 커밋
```

**재발 방지**

- 멀티 스토리지 트랜잭션에서는 롤백 가능한 작업(Redis)을 먼저, 롤백 불가한 작업(DB commit)을 나중에 배치한다.

---

### ISSUE-004 · Redis 재고 롤백 누락

| 항목 | 내용 |
|------|------|
| **상태** | 🟢 해결 완료 |
| **서비스** | order-service |
| **엔드포인트** | `POST /api/orders` |
| **심각도** | High |
| **발생 조건** | 주문 생성 중 DB 오류 발생 시 |

**증상**

주문 실패 후 Redis 재고 수량이 차감된 채 유지됐다. 반복 실패 시 실제 재고 없이 재고 숫자가 소진되는 상태로 수렴했다.

**원인**

`except` 블록에서 `db.rollback()`만 수행하고 Redis 재고 복구 로직이 없었다.

```python
# 문제 코드
except Exception:
    await db.rollback()
    # Redis 재고 복구 없음 → 재고 영구 소실
    raise
```

**해결**

DB 롤백 시 Redis `incrby`로 재고를 복구하고, Redis 복구 자체가 실패하는 경우도 별도 로깅하도록 처리했다.

```python
except Exception as e:
    await db.rollback()
    try:
        await redis.incrby(stock_key, quantity)
    except Exception as redis_err:
        logger.error(f"Redis rollback failed: {redis_err}")
    raise HTTPException(status_code=500, detail="Order creation failed")
```

**재발 방지**

- Redis와 DB를 함께 쓰는 구조에서는 각 작업의 실패 경로마다 보상 로직을 명시적으로 작성한다.
- Redis 복구 실패는 silent fail하기 쉬우므로 반드시 별도 로깅 처리가 필요하다.

---

### ISSUE-005 · 재고 키 불일치 — 사이즈 정규화 누락

| 항목 | 내용 |
|------|------|
| **상태** | 🟢 해결 완료 |
| **서비스** | order-service |
| **엔드포인트** | `POST /api/orders` |
| **심각도** | Medium |
| **발생 조건** | `"l"`, `" L "`, `"L"` 등 소문자/공백 포함 사이즈 입력 시 |

**증상**

동일 사이즈 입력임에도 Redis 재고 키가 달라 재고 차감이 올바르게 이뤄지지 않았다. `stock:1:L`과 `stock:1:l`이 별개의 키로 취급됐다.

**원인**

주문 요청에서 받은 `size` 값을 정규화 없이 그대로 Redis 키에 사용했다.

```python
# 문제 코드
stock_key = f"stock:{product_id}:{order_in.size}"  # 입력값 그대로 사용
```

**해결**

Redis 키 생성 전 `strip().upper()`로 정규화했다.

```python
size = order_in.size.strip().upper()
stock_key = f"stock:{product_id}:{size}"
```

**재발 방지**

- 외부 입력값을 스토리지 키로 사용할 때는 입력 단계(Pydantic validator)와 서비스 레이어 양쪽에서 정규화를 적용한다.

---

## Infrastructure Layer

---

### ISSUE-006 · MetalLB spec.loadBalancerIP 거부

| 항목 | 내용 |
|------|------|
| **상태** | 🟢 해결 완료 |
| **컴포넌트** | MetalLB v0.13+ |
| **심각도** | High |
| **발생 조건** | Service 생성 시 `spec.loadBalancerIP` 필드 사용 |

**증상**

Service에 `spec.loadBalancerIP`를 지정해도 External IP가 할당되지 않고 `<pending>` 상태가 지속됐다.

```bash
kubectl get svc -n dropx
# NAME           TYPE           CLUSTER-IP    EXTERNAL-IP   PORT(S)
# auth-service   LoadBalancer   10.43.12.34   <pending>     8000:30001/TCP
```

**원인**

MetalLB v0.13부터 `spec.loadBalancerIP`는 deprecated 처리됐다. annotation 방식으로 전환됐으나 기존 방식으로 설정했다.

**해결**

`spec.loadBalancerIP`를 제거하고 annotation만 사용하도록 수정했다.

```yaml
# 문제 설정 — 사용 금지
spec:
  type: LoadBalancer
  loadBalancerIP: 192.168.10.231  # ❌ deprecated

# 올바른 설정 — annotation only
metadata:
  annotations:
    metallb.universe.tf/loadBalancerIPs: 192.168.10.231  # ✅
spec:
  type: LoadBalancer
  # loadBalancerIP 필드 완전 제거
```

**재발 방지**

- MetalLB v0.13+ 에서는 `spec.loadBalancerIP`와 annotation을 혼용하는 것도 거부된다. annotation만 단독으로 사용해야 한다.
- Helm values.yaml에서 `loadBalancerIP` 필드가 포함되지 않도록 템플릿을 점검한다.

---

### ISSUE-007 · ArgoCD imageTag 미동기화

| 항목 | 내용 |
|------|------|
| **상태** | 🟢 해결 완료 |
| **컴포넌트** | ArgoCD · GitLab CI |
| **심각도** | High |
| **발생 조건** | CI 파이프라인 완료 후에도 이전 이미지로 배포되는 경우 |

**증상**

GitLab CI에서 새 이미지를 빌드하고 push했음에도 ArgoCD가 이전 `imageTag`로 배포를 유지했다.

**원인**

`sed`로 `values.yaml`의 `imageTag`를 업데이트한 후 Git commit·push를 하지 않았거나, commit 메시지에 `[skip ci]`가 누락되어 무한 파이프라인이 트리거됐다.

```bash
# 문제 — push 누락 또는 [skip ci] 누락
sed -i "s/imageTag:.*/imageTag: $IMAGE_TAG/" helm/$SERVICE/values.yaml
git add . && git commit -m "update imageTag"
# git push 없음 → ArgoCD가 변경 감지 불가
```

**해결**

commit 후 반드시 push하고, `[skip ci]` 태그를 추가해 재귀 트리거를 방지했다.

```bash
sed -i "s/imageTag:.*/imageTag: $IMAGE_TAG/" helm/$SERVICE/values.yaml
git config user.email "ci@dropx.io"
git config user.name "DropX CI"
git add helm/*/values.yaml
git commit -m "ci: update imageTag to $IMAGE_TAG [skip ci]"
git push origin $CI_COMMIT_BRANCH  # push 필수
```

**재발 방지**

- CI deploy stage에서 `git push` 성공 여부를 exit code로 검증한다.
- ArgoCD App의 Sync 상태를 파이프라인 완료 후 폴링으로 확인하는 단계를 추가한다.

---

## Load Test & Validation

---

### ISSUE-008 · p95 응답시간 200ms 초과

| 항목 | 내용 |
|------|------|
| **상태** | 🟢 해결 완료 |
| **컴포넌트** | product-service · order-service |
| **심각도** | High |
| **발생 조건** | k6 5,000 VU 부하 구간 |

**증상**

k6 부하 테스트에서 VU가 3,000을 초과하는 시점부터 p95 응답시간이 200ms를 초과했다.

```
✗ p(95) < 200ms
  ↳ 34% — ✓ 18234 / ✗ 9443
```

**원인**

두 가지 병목이 복합적으로 작용했다.

1. **DB 커넥션 풀 고갈** — SQLAlchemy async 세션의 `pool_size`가 기본값(5)으로 설정되어 있어 고부하 시 커넥션 대기가 발생했다.
2. **캐시 미적용 구간** — Product Service의 상품 상세 조회가 매 요청마다 DB를 hit하고 있었다.

**해결**

```python
# 1. DB 커넥션 풀 확장
engine = create_async_engine(
    DATABASE_URL,
    pool_size=20,
    max_overflow=10,
    pool_timeout=30,
)

# 2. Cache-First 전략 적용
async def get_product(product_id: int):
    cache_key = f"product:{product_id}"
    cached = await redis.get(cache_key)
    if cached:
        return json.loads(cached)
    product = await db_fetch(product_id)
    await redis.setex(cache_key, 300, json.dumps(product))
    return product
```

**재발 방지**

- 부하 테스트 전 DB 커넥션 풀 설정을 예상 VU 기준으로 사전 산정한다.
- 조회 빈도가 높은 엔드포인트는 반드시 캐시 레이어를 거치도록 설계한다.

---

### ISSUE-009 · 고부하 환경 재고 음수 발생

| 항목 | 내용 |
|------|------|
| **상태** | 🟢 해결 완료 |
| **컴포넌트** | order-service · Redis |
| **심각도** | Critical |
| **발생 조건** | 동일 상품·사이즈에 대한 동시 주문 폭주 |

**증상**

k6 고부하 구간에서 재고가 0임에도 주문이 생성되며 재고가 음수로 진입했다.

```
재고 최솟값 관측: -14
재고 음수 발생 건수: 23건 (5,000 VU / 5분 구간)
```

**원인**

재고 잔량 확인(GET)과 차감(DECRBY)이 별도 명령으로 분리되어 있어 두 연산 사이에 다른 요청이 개입하는 레이스 컨디션이 발생했다.

```python
# 문제 코드 — GET과 DECRBY 사이에 경쟁 조건 존재
stock = await redis.get(stock_key)
if int(stock) < quantity:
    raise HTTPException(status_code=409, detail="Out of stock")
await redis.decrby(stock_key, quantity)  # 이 사이에 다른 요청이 차감 가능
```

**해결**

Lua 스크립트로 잔량 확인과 차감을 단일 atomic 연산으로 묶었다.

```python
LUA_DEDUCT_STOCK = """
local stock = tonumber(redis.call('GET', KEYS[1]))
if stock == nil or stock < tonumber(ARGV[1]) then
    return -1
end
return redis.call('DECRBY', KEYS[1], ARGV[1])
"""

result = await redis.eval(LUA_DEDUCT_STOCK, 1, stock_key, quantity)
if result == -1:
    raise HTTPException(status_code=409, detail="Out of stock")
```

**재발 방지**

- 재고 차감 로직은 반드시 Redis Lua 스크립트 또는 `WATCH`/`MULTI`/`EXEC` 트랜잭션으로 원자성을 보장한다.
- 부하 테스트 완료 후 `redis.get(stock_key)` 값이 0 미만인지 검증하는 assertion을 k6 teardown에 추가한다.

---

### ISSUE-010 · Pod 강제 종료 후 트래픽 단절

| 항목 | 내용 |
|------|------|
| **상태** | 🟢 해결 완료 |
| **컴포넌트** | order-service · k3s |
| **심각도** | High |
| **발생 조건** | `kubectl delete pod` 강제 종료 후 재스케줄링 구간 |

**증상**

Pod를 강제 종료하면 새 Pod가 Ready 상태가 되기 전까지 약 20~30초간 해당 서비스로의 요청이 503으로 반환됐다.

```
✗ http_req_failed
  ↳ 503 Service Unavailable (재스케줄링 구간 중 발생)
```

**원인**

Readiness Probe가 설정되지 않아 새 Pod가 실제로 요청을 처리할 준비가 되기 전에 Service가 트래픽을 라우팅했다. 또한 Liveness Probe 미설정으로 비정상 Pod가 즉시 교체되지 않았다.

**해결**

각 서비스 Helm Chart에 Liveness/Readiness Probe를 추가했다.

```yaml
# helm/order-service/values.yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 10
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 3
```

```python
# app/main.py — health check 엔드포인트 추가
@app.get("/health")
async def health():
    return {"status": "ok"}
```

**재발 방지**

- 모든 서비스에 `/health` 엔드포인트를 표준으로 구현하고 Helm Chart 템플릿에 Probe를 기본 포함시킨다.
- Pod Fault Tolerance 검증은 부하 테스트 중 `kubectl delete pod`를 실행하여 에러율이 임계치(1%) 이하인지 k6 결과로 확인한다.

---

## 이슈 요약

| ID | 레이어 | 심각도 | 상태 | 한 줄 요약 |
|----|--------|--------|------|------------|
| ISSUE-001 | Application | Critical | 🟢 | JWT Bearer 접두사 미제거로 500 발생 |
| ISSUE-002 | Application | Critical | 🟢 | GET /orders 인증 미적용 — 전체 주문 노출 |
| ISSUE-003 | Application | Critical | 🟢 | DB commit → Redis decrby 순서 역전 |
| ISSUE-004 | Application | High | 🟢 | Redis 재고 롤백 누락 |
| ISSUE-005 | Application | Medium | 🟢 | 사이즈 정규화 미처리로 키 불일치 |
| ISSUE-006 | Infrastructure | High | 🟢 | MetalLB v0.13+ spec.loadBalancerIP deprecated |
| ISSUE-007 | Infrastructure | High | 🟢 | ArgoCD imageTag 미동기화 — push 누락 |
| ISSUE-008 | Load Test | High | 🟢 | p95 > 200ms — DB 풀 고갈 + 캐시 미적용 |
| ISSUE-009 | Load Test | Critical | 🟢 | 동시성 레이스 컨디션으로 재고 음수 발생 |
| ISSUE-010 | Load Test | High | 🟢 | Probe 미설정으로 Pod 재스케줄링 중 503 |

---

<div align="center">

모든 이슈 해결 완료 · 최종 검증: p95 ≤ 200ms · 재고 음수 0건 · Pod 장애 내성 확인

</div>