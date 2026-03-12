<html>
<body>
<!--StartFragment--><div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-markdown" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span>````markdown
</span><span><span></span><span class="token token title" style="color: rgb(43, 48, 59); font-weight: bold;">#</span><span class="token token title" style="color: rgb(184, 10, 24); font-weight: bold;"> 실제 CI/CD 파이프라인</span><span>
</span></span><span>
</span><span><span></span><span class="token token title" style="color: rgb(43, 48, 59); font-weight: bold;">##</span><span class="token token title" style="color: rgb(184, 10, 24); font-weight: bold;"> 파이프라인 실제 동작 확인</span><span>
</span></span><span>
</span><span><span></span><span class="token token title" style="color: rgb(43, 48, 59); font-weight: bold;">###</span><span class="token token title" style="color: rgb(184, 10, 24); font-weight: bold;"> 변경 감지 빌드 (실제 동작)</span><span>
</span></span><span>````
</span><span>auth-service 코드 변경 → git push main
</span><span>  ↓
</span><span>build-auth 실행 (build-product/order/frontend 스킵)
</span><span>  ↓
</span><span>docker build → 192.168.10.100:5050/root/ci/dropx-auth:fb4c0f73
</span><span>docker push
</span><span>built_auth.txt 생성
</span><span>  ↓
</span><span>deploy 스테이지:
</span><span>  built_auth.txt 감지
</span><span>  sed -i authService.imageTag: "fb4c0f73"
</span><span>  git commit "ci: update imageTag to fb4c0f73 [skip ci]"
</span><span>  git push
</span><span>  ArgoCD sync API 호출
</span><span>````
</span><span>
</span><span><span></span><span class="token token hr" style="color: rgb(43, 48, 59);">---</span><span>
</span></span><span>
</span><span><span></span><span class="token token title" style="color: rgb(43, 48, 59); font-weight: bold;">##</span><span class="token token title" style="color: rgb(184, 10, 24); font-weight: bold;"> 실제 발생한 문제 및 해결</span><span>
</span></span><span>
</span><span><span></span><span class="token token title" style="color: rgb(43, 48, 59); font-weight: bold;">###</span><span class="token token title" style="color: rgb(184, 10, 24); font-weight: bold;"> 문제 1: insecure registry 로그인 실패</span><span>
</span></span><span>````
</span><span>Error: denied: access forbidden
</span><span>원인: CI runner가 HTTP registry를 거부
</span><span>해결: daemon.json에 insecure-registries 추가
</span><span>
</span><span>before_script:
</span><span><span>  </span><span class="token token list" style="color: rgb(43, 48, 59);">-</span><span> mkdir -p /etc/docker
</span></span><span><span>  </span><span class="token token list" style="color: rgb(43, 48, 59);">-</span><span> echo '{"insecure-registries":["192.168.10.100:5050"]}' \
</span></span><span>      &gt; /etc/docker/daemon.json
</span><span>````
</span><span>
</span><span><span></span><span class="token token title" style="color: rgb(43, 48, 59); font-weight: bold;">###</span><span class="token token title" style="color: rgb(184, 10, 24); font-weight: bold;"> 문제 2: values.yaml sed 패턴 오류</span><span>
</span></span><span>````
</span><span>원인: imageTag 업데이트 시 다음 서비스 섹션까지 변경
</span><span>해결: /^[a-zA-Z]/ 패턴으로 섹션 경계 한정
</span><span>
</span><span>sed -i "/^authService:/,/^[a-zA-Z]/ \
</span><span>  s/imageTag:.*/imageTag: \"$IMAGE_TAG\"/" \
</span><span>  dropx-chart/values.yaml
</span><span>````
</span><span>
</span><span><span></span><span class="token token title" style="color: rgb(43, 48, 59); font-weight: bold;">###</span><span class="token token title" style="color: rgb(184, 10, 24); font-weight: bold;"> 문제 3: ArgoCD sync 무한 루프</span><span>
</span></span><span>````
</span><span>원인: values.yaml 커밋이 다시 파이프라인 트리거
</span><span>해결: [skip ci] 태그 추가
</span><span>
</span><span>git commit -m "ci: update imageTag to $IMAGE_TAG [skip ci]"</span></code></pre></div></div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">실제 파이프라인 실행 시간</h2>
<div class="overflow-x-auto w-full px-2 mb-6">
스테이지 | 소요 시간
-- | --
docker build (auth) | 약 90초
docker build (product) | 약 120초
docker build (order) | 약 90초
docker push | 약 30초
deploy (sed + git push + ArgoCD) | 약 20초
ArgoCD Rolling Update | 약 30~60초
전체 배포 소요 | 약 3~5분

</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">ArgoCD 실제 운영</h2>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">bash</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># ArgoCD 앱 상태 확인</span><span>
</span></span><span>argocd app get dropx
</span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 수동 sync</span><span>
</span></span><span><span>argocd app </span><span class="token token" style="color: rgb(0, 81, 194);">sync</span><span> dropx
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 롤백 (이전 Sync으로)</span><span>
</span></span><span><span>argocd app </span><span class="token token" style="color: rgb(0, 81, 194);">history</span><span> dropx
</span></span><span><span>argocd app rollback dropx </span><span class="token token" style="color: rgb(43, 48, 59);">{</span><span>revision</span><span class="token token" style="color: rgb(43, 48, 59);">}</span></span></code></pre></div></div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">DooD 실제 설정</h2>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">yaml</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-yaml" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(110, 118, 135);"># GitLab Runner config.toml</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(43, 48, 59);">[</span><span class="token token" style="color: rgb(43, 48, 59);">[</span><span>runners</span><span class="token token" style="color: rgb(43, 48, 59);">]</span><span class="token token" style="color: rgb(43, 48, 59);">]</span><span>
</span></span><span>  executor = "docker"
</span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">[</span><span>runners.docker</span><span class="token token" style="color: rgb(43, 48, 59);">]</span><span>
</span></span><span><span>    volumes = </span><span class="token token" style="color: rgb(43, 48, 59);">[</span><span class="token token" style="color: rgb(0, 128, 0);">"/var/run/docker.sock:/var/run/docker.sock"</span><span class="token token" style="color: rgb(43, 48, 59);">]</span><span>
</span></span><span>    privileged = false
</span><span>````
</span><span>
</span><span>Runner가 호스트 Docker 소켓을 마운트하여
</span><span>컨테이너 내부에서 호스트 Docker 데몬 직접 사용.
</span><span>````
</span><span>
</span><span><span></span><span class="token token" style="color: rgb(43, 48, 59);">---</span><span>
</span></span><span>````markdown
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 실제 배포 절차</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);">## 최초 클러스터 구성 절차</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);">### 1. k3s 설치</span><span>
</span></span><span>```bash
</span><span><span>curl </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>sfL https</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>//get.k3s.io </span><span class="token token" style="color: rgb(43, 48, 59);">|</span><span> sh </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># kubeconfig 설정</span><span>
</span></span><span><span>mkdir </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>p ~/.kube
</span></span><span>sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
</span><span>sudo chown $USER ~/.kube/config
</span><span>```
</span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);">### 2. MetalLB 설치</span><span>
</span></span><span>```bash
</span><span><span>kubectl apply </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>f https</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>//raw.githubusercontent.com/metallb/metallb/v0.13.12/config/manifests/metallb</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>native.yaml
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># IP Pool 설정</span><span>
</span></span><span><span>kubectl apply </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>f </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span> &lt;&lt;EOF
</span></span><span><span></span><span class="token token key" style="color: rgb(129, 0, 194);">apiVersion</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> metallb.io/v1beta1
</span></span><span><span></span><span class="token token key" style="color: rgb(129, 0, 194);">kind</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> IPAddressPool
</span></span><span><span></span><span class="token token key" style="color: rgb(129, 0, 194);">metadata</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>  </span><span class="token token key" style="color: rgb(129, 0, 194);">name</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> dropx</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>ip</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>pool
</span></span><span><span>  </span><span class="token token key" style="color: rgb(129, 0, 194);">namespace</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> metallb</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>system
</span></span><span><span></span><span class="token token key" style="color: rgb(129, 0, 194);">spec</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>  </span><span class="token token key" style="color: rgb(129, 0, 194);">addresses</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span> 192.168.10.230</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>192.168.10.235
</span></span><span><span></span><span class="token token" style="color: rgb(43, 48, 59);">---</span><span>
</span></span><span><span></span><span class="token token key" style="color: rgb(129, 0, 194);">apiVersion</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> metallb.io/v1beta1
</span></span><span><span></span><span class="token token key" style="color: rgb(129, 0, 194);">kind</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> L2Advertisement
</span></span><span><span></span><span class="token token key" style="color: rgb(129, 0, 194);">metadata</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>  </span><span class="token token key" style="color: rgb(129, 0, 194);">name</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> dropx</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>l2
</span></span><span><span>  </span><span class="token token key" style="color: rgb(129, 0, 194);">namespace</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> metallb</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>system
</span></span><span>EOF
</span><span>```
</span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);">### 3. Ingress nginx 설치</span><span>
</span></span><span>```bash
</span><span><span>kubectl apply </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>f https</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>//raw.githubusercontent.com/kubernetes/ingress</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>nginx/controller</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>v1.9.4/deploy/static/provider/cloud/deploy.yaml
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># MetalLB IP 할당 확인</span><span>
</span></span><span><span>kubectl get svc </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n ingress</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>nginx
</span></span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># EXTERNAL-IP: 192.168.10.231</span><span>
</span></span><span>```
</span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);">### 4. metrics-server 설치</span><span>
</span></span><span>```bash
</span><span><span>kubectl apply </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>f https</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>//github.com/kubernetes</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>sigs/metrics</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>server/releases/latest/download/components.yaml
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># kubelet 인증서 검증 비활성화 (단일 노드)</span><span>
</span></span><span><span>kubectl patch deployment metrics</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>server </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n kube</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>system \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>type='json' \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>p='</span><span class="token token" style="color: rgb(43, 48, 59);">[</span><span class="token token" style="color: rgb(43, 48, 59);">{</span><span>"op"</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span class="token token" style="color: rgb(0, 128, 0);">"add"</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span>"path"</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span class="token token" style="color: rgb(0, 128, 0);">"/spec/template/spec/containers/0/args/-"</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span>"value"</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span class="token token" style="color: rgb(0, 128, 0);">"--kubelet-insecure-tls"</span><span class="token token" style="color: rgb(43, 48, 59);">}</span><span class="token token" style="color: rgb(43, 48, 59);">]</span><span>'
</span></span><span>```
</span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);">### 5. ArgoCD 설치</span><span>
</span></span><span>```bash
</span><span>kubectl create namespace argocd
</span><span><span>kubectl apply </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n argocd \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>f https</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>//raw.githubusercontent.com/argoproj/argo</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>cd/stable/manifests/install.yaml
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 외부 접근 (MetalLB)</span><span>
</span></span><span><span>kubectl patch svc argocd</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>server </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n argocd \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>p '</span><span class="token token" style="color: rgb(43, 48, 59);">{</span><span>"spec"</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span class="token token" style="color: rgb(43, 48, 59);">{</span><span>"type"</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span class="token token" style="color: rgb(0, 128, 0);">"LoadBalancer"</span><span class="token token" style="color: rgb(43, 48, 59);">}</span><span class="token token" style="color: rgb(43, 48, 59);">}</span><span>'
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 초기 admin 비밀번호</span><span>
</span></span><span><span>kubectl get secret argocd</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>initial</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>admin</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>secret </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n argocd \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>o jsonpath="</span><span class="token token" style="color: rgb(43, 48, 59);">{</span><span>.data.password</span><span class="token token" style="color: rgb(43, 48, 59);">}</span><span>" </span><span class="token token" style="color: rgb(43, 48, 59);">|</span><span> base64 </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>d
</span></span><span>```
</span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);">### 6. Sealed Secrets 설치</span><span>
</span></span><span>```bash
</span><span><span>helm repo add sealed</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>secrets \
</span></span><span><span>  https</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>//bitnami</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>labs.github.io/sealed</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>secrets
</span></span><span><span>helm install sealed</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>secrets sealed</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>secrets/sealed</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>secrets \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n kube</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>system
</span></span><span>```
</span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);">### 7. DropX 앱 배포</span><span>
</span></span><span>```bash
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># GitLab Registry Secret</span><span>
</span></span><span>kubectl create namespace dropx
</span><span><span>kubectl create secret docker</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>registry gitlab</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>registry</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>secret \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>docker</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>server=192.168.10.100</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>5050 \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>docker</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>username=root \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>docker</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>password=</span><span class="token token" style="color: rgb(43, 48, 59);">{</span><span>PAT</span><span class="token token" style="color: rgb(43, 48, 59);">}</span><span> \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n dropx
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># ArgoCD 앱 등록</span><span>
</span></span><span>argocd app create dropx \
</span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>repo http</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>//192.168.10.100/root/ci.git \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>path dropx</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>chart \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>dest</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>server https</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>//kubernetes.default.svc \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>dest</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>namespace dropx \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>sync</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>policy automated \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>auto</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>prune \
</span></span><span><span>  </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>self</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>heal
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 첫 배포</span><span>
</span></span><span>argocd app sync dropx
</span><span>```
</span><span>
</span><span><span></span><span class="token token" style="color: rgb(43, 48, 59);">---</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);">## 배포 후 검증</span><span>
</span></span><span>```bash
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 전체 Pod 확인</span><span>
</span></span><span><span>kubectl get pods </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n dropx
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 서비스 확인</span><span>
</span></span><span><span>kubectl get svc </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n dropx
</span></span><span><span>kubectl get ingress </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n dropx
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># API 동작 확인</span><span>
</span></span><span><span>curl http</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>//192.168.10.231/api/sneakers
</span></span><span><span>curl http</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>//192.168.10.231/api/sneakers/1
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># 재고 확인</span><span>
</span></span><span><span>kubectl exec </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>i redis</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>0 </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n dropx </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span> redis</span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>cli \
</span></span><span><span>  MGET stock</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>1</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>255 stock</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>1</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>260 stock</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>1</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>265 \
</span></span><span><span>       stock</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>1</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>270 stock</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>1</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>275 stock</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>1</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span class="token token" style="color: rgb(0, 128, 128);">280</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(110, 118, 135);"># HPA 확인</span><span>
</span></span><span><span>kubectl get hpa </span><span class="token token" style="color: rgb(43, 48, 59);">-</span><span>n dropx
</span></span><span>```
</span><span>````
</span><span>
</span><span><span></span><span class="token token" style="color: rgb(43, 48, 59);">---</span></span></code></pre></div></div><!--EndFragment-->
</body>
</html>