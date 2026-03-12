# 실제 Registry 설정

## GitLab Container Registry

| 항목 | 값 |
|------|-----|
| Registry URL | 192.168.10.100:5050 |
| 프로토콜 | HTTP (insecure) |
| 인증 | GitLab Personal Access Token |
| 네임스페이스 | root/ci |

---

## insecure-registry 설정

k3s 노드에서 HTTP Registry 접근 허용:
````bash
# k3s 서버 registries.yaml
cat /etc/rancher/k3s/registries.yaml
````
````yaml
mirrors:
  "192.168.10.100:5050":
    endpoint:
      - "http://192.168.10.100:5050"
````
````bash
# k3s 재시작
sudo systemctl restart k3s
````

Docker daemon (CI Runner):
````json
// /etc/docker/daemon.json
{
  "insecure-registries": ["192.168.10.100:5050"]
}
````

---

## GitLab Registry Secret (K8s)
````bash
kubectl create secret docker-registry gitlab-registry-secret \
  --docker-server=192.168.10.100:5050 \
  --docker-username=root \
  --docker-password={PERSONAL_ACCESS_TOKEN} \
  --namespace=dropx
````

모든 Deployment에 적용:
````yaml
spec:
  template:
    spec:
      imagePullSecrets:
        - name: gitlab-registry-secret
````

---

## 이미지 목록

| 이미지 | 최신 태그 |
|--------|-----------|
| 192.168.10.100:5050/root/ci/dropx-auth | fb4c0f73 |
| 192.168.10.100:5050/root/ci/dropx-product | 7ea148d2 |
| 192.168.10.100:5050/root/ci/dropx-order | 281366f8 |
| 192.168.10.100:5050/root/ci/dropx-frontend | fb4c0f73 |

---

## CI에서 Registry 로그인
````yaml
# .gitlab-ci.yml
before_script:
  - mkdir -p /etc/docker
  - echo '{"insecure-registries":["192.168.10.100:5050"]}' \
      > /etc/docker/daemon.json
  - echo "$CI_REGISTRY_PASSWORD" | \
      docker login 192.168.10.100:5050 \
      --username root --password-stdin
````

---

## Registry 운영 확인
````bash
# 이미지 목록 확인 (GitLab API)
curl -s http://192.168.10.100/api/v4/projects/1/registry/repositories \
  -H "PRIVATE-TOKEN: {PAT}" | jq .

# k3s에서 이미지 pull 확인
kubectl run test --image=192.168.10.100:5050/root/ci/dropx-auth:latest \
  --restart=Never -n dropx
kubectl get pod test -n dropx
kubectl delete pod test -n dropx
````