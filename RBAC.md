# 🔑 RBAC 정책 관리

## 도입 배경

DropX는 멀티 서비스(Auth / Order / Product) 구조로, 각 서비스가 클러스터 리소스에 접근하는 권한을 최소화할 필요가 있다.  
특히 Order 서비스는 재고 초과 주문 방지를 위해 **Pod 강제 재시작(kill-pod)** 기능이 필요하여 일반 앱 권한과 분리된 별도 SA를 구성했다.

> 원칙: **최소 권한(Least Privilege)** — 서비스에 필요한 권한만 부여, 불필요한 클러스터 전체 권한 부여 금지

---

## 구성 요소

```
dropx-app-sa          일반 앱용 ServiceAccount (최소 권한)
order-admin-sa        Order 서비스 전용 ServiceAccount (kill-pod 권한)
pod-killer-role       Pod get/list/delete Role (namespace 범위)
order-admin-pod-killer  order-admin-sa ↔ pod-killer-role RoleBinding
```

---

## ServiceAccount

### `dropx-app-sa` — 일반 앱용

Auth / Product 서비스 등 클러스터 리소스 접근이 불필요한 서비스에 할당.  
Kubernetes 기본 SA 대신 명시적으로 선언하여 자동 마운트 토큰 추적이 가능하다.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dropx-app-sa
  namespace: dropx
  labels:
    app.kubernetes.io/part-of: dropx
```

### `order-admin-sa` — Order 서비스 전용

Pod 삭제 권한이 필요한 Order 서비스에만 할당.  
`pod-killer-role`과 바인딩되어 namespace 범위 내 Pod를 제어할 수 있다.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-admin-sa
  namespace: dropx
  labels:
    app.kubernetes.io/part-of: dropx
```

---

## Role

### `pod-killer-role`

namespace 범위(`Role`) — 클러스터 전체가 아닌 `dropx` namespace 내 Pod에만 적용된다.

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

| verb | 목적 |
|---|---|
| `get` | 특정 Pod 상태 조회 |
| `list` | namespace 내 Pod 목록 조회 |
| `delete` | Pod 강제 삭제 (재시작 트리거) |

> `ClusterRole`이 아닌 `Role`을 사용하여 권한 범위를 `dropx` namespace로 제한한다.

---

## RoleBinding

### `order-admin-pod-killer`

`order-admin-sa` → `pod-killer-role` 연결.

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

## 서비스별 SA 할당

| 서비스 | ServiceAccount | 이유 |
|---|---|---|
| auth-service | `dropx-app-sa` | 클러스터 리소스 접근 불필요 |
| product-service | `dropx-app-sa` | 클러스터 리소스 접근 불필요 |
| order-service | `order-admin-sa` | kill-pod 권한 필요 |

Deployment `spec.serviceAccountName`에 명시:

```yaml
spec:
  template:
    spec:
      serviceAccountName: order-admin-sa  # order-service
      # serviceAccountName: dropx-app-sa  # 그 외 서비스
```

---

## 권한 구조 한눈에 보기

```
[order-service Pod]
        │
        ▼
  order-admin-sa
        │  (RoleBinding: order-admin-pod-killer)
        ▼
  pod-killer-role
        │
        ▼
  pods: get, list, delete  (dropx namespace 한정)


[auth-service / product-service Pod]
        │
        ▼
  dropx-app-sa
  (추가 권한 없음)
```

---

## 확인 명령

```bash
# SA 목록 확인
kubectl get sa -n dropx

# RoleBinding 확인
kubectl get rolebinding -n dropx

# order-admin-sa 권한 검증
kubectl auth can-i delete pods \
  --as=system:serviceaccount:dropx:order-admin-sa \
  -n dropx

# dropx-app-sa 권한 검증 (delete 불가 확인)
kubectl auth can-i delete pods \
  --as=system:serviceaccount:dropx:dropx-app-sa \
  -n dropx
```

기대 결과:
```
order-admin-sa  → yes
dropx-app-sa    → no
```

---

## 주의사항

- `pod-killer-role`은 `Role`(namespace 범위)이므로 다른 namespace의 Pod는 삭제 불가.
- SA 변경 시 해당 Deployment를 **롤링 재시작**해야 새 SA가 적용된다.
  ```bash
  kubectl rollout restart deployment/order-service -n dropx
  ```
- `order-admin-sa`를 다른 서비스에 오용하지 않는다. kill-pod는 Order 서비스 전용 기능이다.