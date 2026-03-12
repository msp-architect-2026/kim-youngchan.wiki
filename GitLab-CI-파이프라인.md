# GitLab CI 파이프라인

## 개요

DropX는 모노레포 구조의 단일 `.gitlab-ci.yml`로 전체 서비스를 관리한다.
변경된 서비스만 선택적으로 빌드하고 ArgoCD sync를 트리거하는
**DooD(Docker-outside-of-Docker)** 방식의 파이프라인이다.

---

## 파이프라인 구조
```
git push (main)
      │
      ▼
┌─────────────────────────────────────────────┐
│  Stage 1: build (병렬 실행)                  │
│                                             │
│  build-auth     (auth-service/** 변경 시)   │
│  build-product  (product-service/** 변경 시)│
│  build-order    (order-service/** 변경 시)  │
│  build-frontend (frontend-service/** 변경 시)│
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│  Stage 2: deploy                            │
│                                             │
│  1. built_*.txt artifact 확인               │
│  2. values.yaml imageTag sed 업데이트        │
│  3. git push values.yaml                    │
│  4. ArgoCD sync API 호출                    │
└─────────────────────────────────────────────┘
```

---

## CI/CD Variables

GitLab → Settings → CI/CD → Variables에 등록:

| 변수명 | 설명 | 마스킹 |
|--------|------|--------|
| `CI_REGISTRY_PASSWORD` | GitLab Personal Access Token | ✅ Masked |
| `ARGOCD_SERVER` | `192.168.10.232` | ❌ |
| `ARGOCD_AUTH_TOKEN` | ArgoCD API 토큰 | ✅ Masked |

ArgoCD 토큰 발급:
```bash
argocd account generate-token --account admin
```

---

## DooD 방식

Docker-outside-of-Docker: CI Runner가 호스트의 Docker 소켓을 마운트하여
컨테이너 내부에서 호스트 Docker 데몬을 직접 사용한다.
```yaml
.build-template: &build-template
  stage: build
  image: docker:27
  variables:
    DOCKER_HOST: "unix:///var/run/docker.sock"
  before_script:
    # insecure registry 허용 (HTTP GitLab Registry)
    - mkdir -p /etc/docker
    - echo '{"insecure-registries":["192.168.10.100:5050"]}' > /etc/docker/daemon.json
    - echo "$CI_REGISTRY_PASSWORD" | docker login $REGISTRY
        --username root --password-stdin
```

DooD vs DinD 선택 이유:
- DinD는 `--privileged` 필요 → 보안 위험
- DooD는 호스트 소켓 마운트 → 더 빠른 빌드, 레이어 캐시 재사용

---

## 변경 감지 빌드

각 서비스는 해당 디렉토리 변경 시에만 빌드된다:
```yaml
only:
  refs:
    - main
  changes:
    - auth-service/**/*
```

빌드 완료 시 artifact 파일 생성:
```yaml
artifacts:
  paths:
    - built_auth.txt   # 빌드 완료 신호
  expire_in: 1 hour
```

deploy 스테이지에서 artifact 파일 존재 여부로 imageTag 업데이트 여부 결정:
```bash
[ -f built_auth.txt ] && sed -i \
  "/^authService:/,/^[a-zA-Z]/ s/imageTag:.*/imageTag: \"$IMAGE_TAG\"/" \
  dropx-chart/values.yaml
```

---

## 이미지 태그 전략
```yaml
variables:
  IMAGE_TAG: $CI_COMMIT_SHORT_SHA  # 예: fb4c0f73
```

| 태그 | 용도 |
|------|------|
| `$CI_COMMIT_SHORT_SHA` | ArgoCD 추적용 고정 태그 |
| `latest` | 로컬 테스트 편의용 |

커밋 해시 태그 사용 이유:
- 어떤 커밋으로 빌드된 이미지인지 추적 가능
- ArgoCD에서 imageTag 변경 감지로 자동 배포 트리거
- `latest` 태그만 사용 시 변경 감지 불가

---

## Deploy 스테이지 상세
```bash
# 1. imageTag 업데이트
sed -i "/^authService:/,/^[a-zA-Z]/ s/imageTag:.*/imageTag: \"$IMAGE_TAG\"/" \
  dropx-chart/values.yaml

# 2. 변경 없으면 스킵
git add dropx-chart/values.yaml
git diff --cached --quiet && echo "변경 없음 — skip" && exit 0

# 3. values.yaml 커밋 & 푸시
git commit -m "ci: update imageTag to $IMAGE_TAG [skip ci]"
git push http://root:$CI_REGISTRY_PASSWORD@192.168.10.100/root/ci.git HEAD:main

# 4. ArgoCD sync 트리거
curl -sk -X POST \
  -H "Authorization: Bearer $ARGOCD_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  https://$ARGOCD_SERVER/api/v1/applications/dropx/sync \
  -d '{"revision":"main"}'
```

`[skip ci]` 태그: values.yaml 커밋이 다시 파이프라인을 트리거하지 않도록 방지

---

## 파이프라인 실행 흐름 예시
```
auth-service/app/api/auth.py 수정 후 git push

Stage 1 (병렬):
  build-auth    ← 실행 (auth-service/** 변경 감지)
  build-product ← 스킵 (변경 없음)
  build-order   ← 스킵 (변경 없음)
  build-frontend← 스킵 (변경 없음)

  build-auth 완료:
    docker build → 192.168.10.100:5050/root/ci/dropx-auth:fb4c0f73
    built_auth.txt 생성

Stage 2:
  built_auth.txt 감지
  → values.yaml authService.imageTag: "fb4c0f73" 업데이트
  → git push values.yaml
  → ArgoCD sync 트리거
  → ArgoCD: auth-service Deployment 롤링 업데이트
```