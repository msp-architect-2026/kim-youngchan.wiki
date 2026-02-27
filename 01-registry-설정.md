<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 01. Registry 설정</h1>
<blockquote>
<p>GitLab Registry (HTTP)를 k3s에 연동하여 private 이미지를 pull할 수 있도록 설정합니다.</p>
</blockquote>
<hr>
<h2>📋 사전 요구 사항</h2>
<ul>
<li>✅ k3s 클러스터 실행 중 (<code>kubectl get nodes</code>)</li>
<li>✅ GitLab 서버 실행 중 (192.168.10.100)</li>
<li>✅ GitLab Personal Access Token 생성 (또는 username/password)</li>
</ul>
<hr>
<h2>🎯 목표</h2>
<ol>
<li>k3s가 HTTP Registry를 신뢰하도록 설정</li>
<li>imagePullSecret 생성하여 private 이미지 pull 가능</li>
<li>테스트 이미지로 동작 확인</li>
</ol>
<hr>
<h2>Step 1: k3s registries.yaml 설정</h2>
<h3>1-1. registries.yaml 파일 생성</h3>
<pre><code class="language-bash">sudo vi /etc/rancher/k3s/registries.yaml
</code></pre>
<h3>1-2. 내용 입력</h3>
<pre><code class="language-yaml">mirrors:
  "192.168.10.100":
    endpoint:
      - "http://192.168.10.100"

configs:
  "192.168.10.100":
    tls:
      insecure_skip_verify: true
</code></pre>
<p><strong>설명:</strong></p>
<ul>
<li><code>mirrors</code>: Registry URL 매핑</li>
<li><code>insecure_skip_verify: true</code>: HTTPS 인증서 검증 스킵 (HTTP 허용)</li>
</ul>
<h3>1-3. k3s 재시작</h3>
<pre><code class="language-bash">sudo systemctl restart k3s
</code></pre>
<h3>1-4. 확인</h3>
<pre><code class="language-bash"># k3s 로그에서 registries.yaml 로딩 확인
sudo journalctl -u k3s -f | grep registry

# 출력 예시:
# INFO containerd: registry config loaded path=/etc/rancher/k3s/registries.yaml
</code></pre>
<hr>
<h2>Step 2: GitLab Personal Access Token 생성</h2>
<h3>2-1. GitLab 웹 UI 접속</h3>
<pre><code>http://192.168.10.100
</code></pre>
<h3>2-2. Settings → Access Tokens</h3>
<ol>
<li>왼쪽 상단 프로필 클릭 → <strong>Settings</strong></li>
<li>왼쪽 메뉴 → <strong>Access Tokens</strong></li>
<li><strong>Add new token</strong> 클릭</li>
</ol>
<h3>2-3. 토큰 설정</h3>

항목 | 값
-- | --
Token name | k3s-registry-pull
Expiration date | 2026-12-31 (1년 후)
Scopes | ✅ read_registry


<h3>3-2. 확인</h3>
<pre><code class="language-bash">kubectl get secret -n dropx

# 출력 예시:
# NAME              TYPE                             DATA   AGE
# gitlab-registry   kubernetes.io/dockerconfigjson   1      10s
</code></pre>
<h3>3-3. Secret 상세 확인 (optional)</h3>
<pre><code class="language-bash">kubectl get secret gitlab-registry -n dropx -o yaml
</code></pre>
<p><strong>출력:</strong></p>
<pre><code class="language-yaml">apiVersion: v1
kind: Secret
metadata:
  name: gitlab-registry
  namespace: dropx
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: eyJhdXRocyI6eyIxOTIuMTY4LjEwLjEwMCI6eyJ1c2VybmFtZSI6ImFkbWluIiwicGFzc3dvcmQiOiJnbHBhdC14eHgiLCJlbWFpbCI6ImFkbWluQGV4YW1wbGUuY29tIiwiYXV0aCI6ImJtRnRRV0J0YVc0NlkzQmhkQzE0ZUhnPSJ9fX0=
</code></pre>
<hr>
<h2>Step 4: Deployment에 imagePullSecrets 적용</h2>
<h3>4-1. YAML 예시</h3>
<pre><code class="language-yaml">apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: dropx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      imagePullSecrets:              # ← 추가
        - name: gitlab-registry      # ← Secret 이름
      containers:
        - name: order-service
          image: 192.168.10.100/dropx/order-service:v1.0.0
          ports:
            - containerPort: 8000
</code></pre>
<h3>4-2. 적용</h3>
<pre><code class="language-bash">kubectl apply -f order-service/order-service.yaml
</code></pre>
<h3>4-3. Pod 상태 확인</h3>
<pre><code class="language-bash">kubectl get pods -n dropx

# 출력 예시:
# NAME                             READY   STATUS    RESTARTS   AGE
# order-service-7d9f8c5b6d-abcde   1/1     Running   0          30s
# order-service-7d9f8c5b6d-fghij   1/1     Running   0          30s
</code></pre>
<p><strong>상태가 <code>ImagePullBackOff</code>인 경우:</strong></p>
<pre><code class="language-bash">kubectl describe pod order-service-xxx -n dropx

# Error: Failed to pull image "192.168.10.100/dropx/order-service:v1.0.0":
#   - Registry 설정 확인 (Step 1)
#   - imagePullSecret 확인 (Step 3)
#   - 이미지 존재 여부 확인
</code></pre>
<hr>
<h2>Step 5: 테스트 이미지로 검증</h2>
<h3>5-1. GitLab에 테스트 이미지 push</h3>
<pre><code class="language-bash"># 로그인
docker login 192.168.10.100
Username: your-gitlab-username
Password: glpat-xxxxxxxxxxxxxxxxxxx

# 테스트 이미지 빌드
docker pull nginx:alpine
docker tag nginx:alpine 192.168.10.100/dropx/test-nginx:v1.0.0

# Push
docker push 192.168.10.100/dropx/test-nginx:v1.0.0
</code></pre>
<h3>5-2. 테스트 Pod 배포</h3>
<pre><code class="language-yaml"># test-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-nginx
  namespace: dropx
spec:
  imagePullSecrets:
    - name: gitlab-registry
  containers:
    - name: nginx
      image: 192.168.10.100/dropx/test-nginx:v1.0.0
      ports:
        - containerPort: 80
</code></pre>
<pre><code class="language-bash">kubectl apply -f test-pod.yaml
kubectl get pod test-nginx -n dropx

# 출력:
# NAME         READY   STATUS    RESTARTS   AGE
# test-nginx   1/1     Running   0          10s
</code></pre>
<h3>5-3. 테스트 Pod 삭제</h3>
<pre><code class="language-bash">kubectl delete pod test-nginx -n dropx
</code></pre>
<hr>
<h2>🔍 트러블슈팅</h2>
<h3>문제 1: ImagePullBackOff</h3>
<p><strong>증상:</strong></p>
<pre><code class="language-bash">kubectl get pods -n dropx
# NAME                    READY   STATUS             RESTARTS   AGE
# order-service-xxx       0/1     ImagePullBackOff   0          2m
</code></pre>
<p><strong>원인 확인:</strong></p>
<pre><code class="language-bash">kubectl describe pod order-service-xxx -n dropx

# Events:
#   Failed to pull image "192.168.10.100/dropx/order-service:v1.0.0": 
#   rpc error: code = Unknown desc = failed to pull and unpack image 
#   "192.168.10.100/dropx/order-service:v1.0.0": 
#   failed to resolve reference "192.168.10.100/dropx/order-service:v1.0.0": 
#   pull access denied, repository does not exist or may require authentication
</code></pre>
<p><strong>해결:</strong></p>
<ol>
<li>imagePullSecret 확인:
<pre><code class="language-bash">kubectl get secret gitlab-registry -n dropx
</code></pre></li>
<li>Secret 재생성 (토큰 만료 시)</li>
<li>GitLab에 이미지 존재 확인</li>
</ol>
<hr>
<h3>문제 2: x509: certificate signed by unknown authority</h3>
<p><strong>증상:</strong></p>
<pre><code>Error: x509: certificate signed by unknown authority
</code></pre>
<p><strong>원인:</strong></p>
<ul>
<li>registries.yaml에 <code>insecure_skip_verify: true</code> 누락</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-bash">sudo vi /etc/rancher/k3s/registries.yaml

# configs 섹션 추가
configs:
  "192.168.10.100":
    tls:
      insecure_skip_verify: true

sudo systemctl restart k3s
</code></pre>
<hr>
<h3>문제 3: docker login 실패</h3>
<p><strong>증상:</strong></p>
<pre><code class="language-bash">docker login 192.168.10.100
Error response from daemon: Get "https://192.168.10.100/v2/": 
http: server gave HTTP response to HTTPS client
</code></pre>
<p><strong>원인:</strong></p>
<ul>
<li>Docker daemon도 HTTP Registry 신뢰 설정 필요</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-bash">sudo vi /etc/docker/daemon.json

{
  "insecure-registries": ["192.168.10.100"]
}

sudo systemctl restart docker
</code></pre>
<hr>
<h2>✅ 검증 체크리스트</h2>
<ul>
<li>[ ] registries.yaml 설정 완료</li>
<li>[ ] k3s 재시작 완료</li>
<li>[ ] GitLab Personal Access Token 생성</li>
<li>[ ] imagePullSecret 생성 (<code>gitlab-registry</code>)</li>
<li>[ ] 테스트 Pod 실행 성공 (<code>test-nginx</code>)</li>
<li>[ ] Deployment에 imagePullSecrets 적용</li>
<li>[ ] Pod 상태 <code>Running</code> 확인</li>
</ul>
<hr>
<h2>📚 다음 단계</h2>
<p>✅ Registry 설정 완료!</p>
<p>이제 다음을 진행하세요:</p>
<ol>
<li><a href="https://claude.ai/chat/02-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98">02. 모니터링 설치</a> - Prometheus + Grafana</li>
<li><a href="https://claude.ai/chat/FastAPI-%EC%95%B1-%EA%B0%9C%EB%B0%9C">FastAPI 앱 개발</a> - auth, product, order 서비스</li>
<li><a href="https://claude.ai/chat/GitLab-CI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8">GitLab CI 파이프라인</a> - 자동 빌드 &amp; push</li>
</ol>
<hr>
<h2>📖 참고 자료</h2>
<ul>
<li><a href="https://docs.k3s.io/installation/private-registry">k3s Private Registry 문서</a></li>
<li><a href="https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/">Kubernetes imagePullSecrets</a></li>
<li><a href="https://docs.gitlab.com/ee/user/packages/container_registry/">GitLab Container Registry</a></li>
</ul>
<hr>
<p><a href="https://claude.ai/chat/%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C">← 설치 가이드</a> | <a href="https://claude.ai/chat/02-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98">02. 모니터링 설치 →</a></p></body></html><!--EndFragment-->
</body>
</html># 🔐 01. Registry 설정

> GitLab Registry (HTTP)를 k3s에 연동하여 private 이미지를 pull할 수 있도록 설정합니다.

---

## 📋 사전 요구 사항

- ✅ k3s 클러스터 실행 중 (`kubectl get nodes`)
- ✅ GitLab 서버 실행 중 (192.168.10.100)
- ✅ GitLab Personal Access Token 생성 (또는 username/password)

---

## 🎯 목표

1. k3s가 HTTP Registry를 신뢰하도록 설정
2. imagePullSecret 생성하여 private 이미지 pull 가능
3. 테스트 이미지로 동작 확인

---

## Step 1: k3s registries.yaml 설정

### 1-1. registries.yaml 파일 생성

```bash
sudo vi /etc/rancher/k3s/registries.yaml
```

### 1-2. 내용 입력

```yaml
mirrors:
  "192.168.10.100":
    endpoint:
      - "http://192.168.10.100"

configs:
  "192.168.10.100":
    tls:
      insecure_skip_verify: true
```

**설명:**
- `mirrors`: Registry URL 매핑
- `insecure_skip_verify: true`: HTTPS 인증서 검증 스킵 (HTTP 허용)

### 1-3. k3s 재시작

```bash
sudo systemctl restart k3s
```

### 1-4. 확인

```bash
# k3s 로그에서 registries.yaml 로딩 확인
sudo journalctl -u k3s -f | grep registry

# 출력 예시:
# INFO containerd: registry config loaded path=/etc/rancher/k3s/registries.yaml
```

---

## Step 2: GitLab Personal Access Token 생성

### 2-1. GitLab 웹 UI 접속

```
http://192.168.10.100
```

### 2-2. Settings → Access Tokens

1. 왼쪽 상단 프로필 클릭 → **Settings**
2. 왼쪽 메뉴 → **Access Tokens**
3. **Add new token** 클릭

### 2-3. 토큰 설정

| 항목 | 값 |
|------|-----|
| **Token name** | `k3s-registry-pull` |
| **Expiration date** | 2026-12-31 (1년 후) |
| **Scopes** | ✅ `read_registry` |

### 2-4. Create token 클릭

⚠️ **중요**: 생성된 토큰을 복사하여 안전한 곳에 보관하세요. (다시 볼 수 없습니다)

```
예시: glpat-xxxxxxxxxxxxxxxxxxx
```

---

## Step 3: imagePullSecret 생성

### 3-1. Secret 생성 명령

```bash
kubectl create secret docker-registry gitlab-registry \
  --docker-server=192.168.10.100 \
  --docker-username=your-gitlab-username \
  --docker-password=glpat-xxxxxxxxxxxxxxxxxxx \
  --docker-email=your-email@example.com \
  -n dropx
```

**파라미터 설명:**

| 파라미터 | 값 | 예시 |
|----------|-----|------|
| `--docker-server` | GitLab Registry IP | `192.168.10.100` |
| `--docker-username` | GitLab 사용자명 | `admin` 또는 `root` |
| `--docker-password` | Personal Access Token | `glpat-xxx` |
| `--docker-email` | 이메일 (선택) | `admin@example.com` |
| `-n` | Namespace | `dropx` |

### 3-2. 확인

```bash
kubectl get secret -n dropx

# 출력 예시:
# NAME              TYPE                             DATA   AGE
# gitlab-registry   kubernetes.io/dockerconfigjson   1      10s
```

### 3-3. Secret 상세 확인 (optional)

```bash
kubectl get secret gitlab-registry -n dropx -o yaml
```

**출력:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: gitlab-registry
  namespace: dropx
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: eyJhdXRocyI6eyIxOTIuMTY4LjEwLjEwMCI6eyJ1c2VybmFtZSI6ImFkbWluIiwicGFzc3dvcmQiOiJnbHBhdC14eHgiLCJlbWFpbCI6ImFkbWluQGV4YW1wbGUuY29tIiwiYXV0aCI6ImJtRnRRV0J0YVc0NlkzQmhkQzE0ZUhnPSJ9fX0=
```

---

## Step 4: Deployment에 imagePullSecrets 적용

### 4-1. YAML 예시

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: dropx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      imagePullSecrets:              # ← 추가
        - name: gitlab-registry      # ← Secret 이름
      containers:
        - name: order-service
          image: 192.168.10.100/dropx/order-service:v1.0.0
          ports:
            - containerPort: 8000
```

### 4-2. 적용

```bash
kubectl apply -f order-service/order-service.yaml
```

### 4-3. Pod 상태 확인

```bash
kubectl get pods -n dropx

# 출력 예시:
# NAME                             READY   STATUS    RESTARTS   AGE
# order-service-7d9f8c5b6d-abcde   1/1     Running   0          30s
# order-service-7d9f8c5b6d-fghij   1/1     Running   0          30s
```

**상태가 `ImagePullBackOff`인 경우:**
```bash
kubectl describe pod order-service-xxx -n dropx

# Error: Failed to pull image "192.168.10.100/dropx/order-service:v1.0.0":
#   - Registry 설정 확인 (Step 1)
#   - imagePullSecret 확인 (Step 3)
#   - 이미지 존재 여부 확인
```

---

## Step 5: 테스트 이미지로 검증

### 5-1. GitLab에 테스트 이미지 push

```bash
# 로그인
docker login 192.168.10.100
Username: your-gitlab-username
Password: glpat-xxxxxxxxxxxxxxxxxxx

# 테스트 이미지 빌드
docker pull nginx:alpine
docker tag nginx:alpine 192.168.10.100/dropx/test-nginx:v1.0.0

# Push
docker push 192.168.10.100/dropx/test-nginx:v1.0.0
```

### 5-2. 테스트 Pod 배포

```yaml
# test-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-nginx
  namespace: dropx
spec:
  imagePullSecrets:
    - name: gitlab-registry
  containers:
    - name: nginx
      image: 192.168.10.100/dropx/test-nginx:v1.0.0
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f test-pod.yaml
kubectl get pod test-nginx -n dropx

# 출력:
# NAME         READY   STATUS    RESTARTS   AGE
# test-nginx   1/1     Running   0          10s
```

### 5-3. 테스트 Pod 삭제

```bash
kubectl delete pod test-nginx -n dropx
```

---

## 🔍 트러블슈팅

### 문제 1: ImagePullBackOff

**증상:**
```bash
kubectl get pods -n dropx
# NAME                    READY   STATUS             RESTARTS   AGE
# order-service-xxx       0/1     ImagePullBackOff   0          2m
```

**원인 확인:**
```bash
kubectl describe pod order-service-xxx -n dropx

# Events:
#   Failed to pull image "192.168.10.100/dropx/order-service:v1.0.0": 
#   rpc error: code = Unknown desc = failed to pull and unpack image 
#   "192.168.10.100/dropx/order-service:v1.0.0": 
#   failed to resolve reference "192.168.10.100/dropx/order-service:v1.0.0": 
#   pull access denied, repository does not exist or may require authentication
```

**해결:**
1. imagePullSecret 확인:
   ```bash
   kubectl get secret gitlab-registry -n dropx
   ```
2. Secret 재생성 (토큰 만료 시)
3. GitLab에 이미지 존재 확인

---

### 문제 2: x509: certificate signed by unknown authority

**증상:**
```
Error: x509: certificate signed by unknown authority
```

**원인:**
- registries.yaml에 `insecure_skip_verify: true` 누락

**해결:**
```bash
sudo vi /etc/rancher/k3s/registries.yaml

# configs 섹션 추가
configs:
  "192.168.10.100":
    tls:
      insecure_skip_verify: true

sudo systemctl restart k3s
```

---

### 문제 3: docker login 실패

**증상:**
```bash
docker login 192.168.10.100
Error response from daemon: Get "https://192.168.10.100/v2/": 
http: server gave HTTP response to HTTPS client
```

**원인:**
- Docker daemon도 HTTP Registry 신뢰 설정 필요

**해결:**
```bash
sudo vi /etc/docker/daemon.json

{
  "insecure-registries": ["192.168.10.100"]
}

sudo systemctl restart docker
```

---

## ✅ 검증 체크리스트

- [ ] registries.yaml 설정 완료
- [ ] k3s 재시작 완료
- [ ] GitLab Personal Access Token 생성
- [ ] imagePullSecret 생성 (`gitlab-registry`)
- [ ] 테스트 Pod 실행 성공 (`test-nginx`)
- [ ] Deployment에 imagePullSecrets 적용
- [ ] Pod 상태 `Running` 확인

---

## 📚 다음 단계

✅ Registry 설정 완료!

이제 다음을 진행하세요:
1. [[02. 모니터링 설치](https://claude.ai/chat/02-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98)](02-모니터링-설치) - Prometheus + Grafana
2. [[FastAPI 앱 개발](https://claude.ai/chat/FastAPI-%EC%95%B1-%EA%B0%9C%EB%B0%9C)](FastAPI-앱-개발) - auth, product, order 서비스
3. [[GitLab CI 파이프라인](https://claude.ai/chat/GitLab-CI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](GitLab-CI-파이프라인) - 자동 빌드 & push

---

## 📖 참고 자료

- [[k3s Private Registry 문서](https://docs.k3s.io/installation/private-registry)](https://docs.k3s.io/installation/private-registry)
- [[Kubernetes imagePullSecrets](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)
- [[GitLab Container Registry](https://docs.gitlab.com/ee/user/packages/container_registry/)](https://docs.gitlab.com/ee/user/packages/container_registry/)

---

[[← 설치 가이드](https://claude.ai/chat/%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C)](설치-가이드) | [[02. 모니터링 설치 →](https://claude.ai/chat/02-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98)](02-모니터링-설치)