# 실제 CI/CD 파이프라인

## 파이프라인 실제 동작 확인

### 변경 감지 빌드 (실제 동작)

```
auth-service 코드 변경 → git push main
  ↓
build-auth 실행 (build-product/order/frontend 스킵)
  ↓
docker build → 192.168.10.100:5050/root/ci/dropx-auth:fb4c0f73
docker push
built_auth.txt 생성
  ↓
deploy 스테이지:
  built_auth.txt 감지
  sed -i authService.imageTag: "fb4c0f73"
  git commit "ci: update imageTag to fb4c0f73 [skip ci]"
  git push
  ArgoCD sync API 호출
```

---

# 실제 발생한 문제 및 해결

## 문제 1: insecure registry 로그인 실패

```
Error: denied: access forbidden
원인: CI runner가 HTTP registry를 거부
```

### 해결

```bash
before_script:
  - mkdir -p /etc/docker
  - echo '{"insecure-registries":["192.168.10.100:5050"]}' \
      > /etc/docker/daemon.json
```

---

## 문제 2: values.yaml sed 패턴 오류

```
원인: imageTag 업데이트 시 다음 서비스 섹션까지 변경
```

### 해결

```bash
sed -i "/^authService:/,/^[a-zA-Z]/ \
  s/imageTag:.*/imageTag: \"$IMAGE_TAG\"/" \
  dropx-chart/values.yaml
```

---

## 문제 3: ArgoCD sync 무한 루프

```
원인: values.yaml 커밋이 다시 파이프라인 트리거
```

### 해결

```bash
git commit -m "ci: update imageTag to $IMAGE_TAG [skip ci]"
```

---

# 실제 파이프라인 실행 시간

| 스테이지 | 소요 시간 |
|---|---|
| docker build (auth) | 약 90초 |
| docker build (product) | 약 120초 |
| docker build (order) | 약 90초 |
| docker push | 약 30초 |
| deploy (sed + git push + ArgoCD) | 약 20초 |
| ArgoCD Rolling Update | 약 30~60초 |

**전체 배포 소요:** 약 3~5분

---

# ArgoCD 실제 운영

```bash
# ArgoCD 앱 상태 확인
argocd app get dropx

# 수동 sync
argocd app sync dropx

# 롤백 (이전 Sync으로)
argocd app history dropx
argocd app rollback dropx {revision}
```

---

# DooD 실제 설정

```yaml
# GitLab Runner config.toml
[[runners]]
  executor = "docker"

  [runners.docker]
    volumes = ["/var/run/docker.sock:/var/run/docker.sock"]
    privileged = false
```

Runner가 **호스트 Docker 소켓을 마운트하여**

```
컨테이너 내부에서 호스트 Docker 데몬 직접 사용
```