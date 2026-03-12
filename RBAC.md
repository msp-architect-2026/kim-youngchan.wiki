# RBAC 정책

## 개요

DropX는 최소 권한 원칙(Principle of Least Privilege)에 따라
서비스 계정을 역할별로 분리하고 필요한 권한만 부여한다.

---

## ServiceAccount 구성

| ServiceAccount | 용도 | 권한 |
|----------------|------|------|
| `dropx-app-sa` | 일반 앱 서비스 | 없음 (기본 SA) |
| `order-admin-sa` | Pod Kill API 전용 | pods get/list/delete |

---

## 전체 RBAC 구조
```
dropx namespace
    │
    ├── ServiceAccount: dropx-app-sa
    │     └── 권한 없음 (최소 권한)
    │         auth/product/product/frontend 서비스에 적용
    │
    ├── ServiceAccount: order-admin-sa
    │     └── RoleBinding → pod-killer-role
    │         order-service에 적용
    │
    └── Role: pod-killer-role
          └── pods: get, list, delete
              (namespace 범위 한정)
```

---

## 매니페스트

### ServiceAccount (일반 앱)
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dropx-app-sa
  namespace: dropx
  labels:
    app.kubernetes.io/part-of: dropx
```

### ServiceAccount (Admin - Pod Kill 전용)
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-admin-sa
  namespace: dropx
  labels:
    app.kubernetes.io/part-of: dropx
```

### Role (Pod 삭제 권한)
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-killer-role
  namespace: dropx
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "delete"]
```

> namespace 범위 Role 사용.
> ClusterRole 사용 시 전체 클러스터 Pod 삭제 가능 → 위험
> dropx namespace 내부 Pod만 삭제 가능하도록 제한

### RoleBinding
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: order-admin-pod-killer
  namespace: dropx
subjects:
  - kind: ServiceAccount
    name: order-admin-sa
    namespace: dropx
roleRef:
  kind: Role
  name: pod-killer-role
  apiGroup: rbac.authorization.k8s.io
```

---

## Pod Kill API 인증 이중화

Pod Kill은 RBAC 외에 애플리케이션 레벨 인증도 적용한다:
```
POST /api/admin/kill-pod
        │
        ▼
1. X-Admin-Key 헤더 검증 (애플리케이션 레벨)
   settings.ADMIN_SECRET_KEY와 비교
        │
   불일치 ─┤──→ 403 Forbidden
        │
        ▼
2. order-admin-sa ServiceAccount 권한으로 Pod 삭제
   (RBAC 레벨)
        │
        ▼
3. SIGTERM 전송 → Pod 종료
```
```python
# order-service/app/api/admin.py
async def kill_pod(_: AdminAuth):  # X-Admin-Key 검증
    asyncio.get_event_loop().call_later(
        0.5,
        lambda: os.kill(os.getpid(), signal.SIGTERM)
    )
```

---

## 네임스페이스 격리
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dropx
  labels:
    app.kubernetes.io/part-of: dropx
    env: production
```

모든 DropX 리소스는 `dropx` 네임스페이스에 격리된다.
다른 네임스페이스의 리소스와 RBAC 권한이 분리된다.

---

## PodDisruptionBudget

롤링 업데이트 및 노드 유지보수 시 최소 가용성 보장:
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: order-service-pdb
  namespace: dropx
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: order-service
```

order-service에만 PDB 적용한 이유:
- 재고 선점/확정 처리의 핵심 서비스
- 롤링 업데이트 중 가용성 보장 필수
- 항상 최소 1개 Pod가 트래픽 수신

---

## RBAC 검증
```bash
# ServiceAccount 확인
kubectl get serviceaccount -n dropx

# Role 확인
kubectl get role -n dropx
kubectl describe role pod-killer-role -n dropx

# RoleBinding 확인
kubectl get rolebinding -n dropx
kubectl describe rolebinding order-admin-pod-killer -n dropx

# 권한 테스트
kubectl auth can-i delete pods \
  --as=system:serviceaccount:dropx:order-admin-sa \
  -n dropx
# yes

kubectl auth can-i delete pods \
  --as=system:serviceaccount:dropx:dropx-app-sa \
  -n dropx
# no
```