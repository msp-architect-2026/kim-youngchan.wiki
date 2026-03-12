# DropX 트러블슈팅 위키 (Troubleshooting Wiki)

## 📌 A. 인프라 및 클러스터 (Infra & K3s)

### 1. Helm 배포 시 기존 리소스 소유권(Ownership) 충돌
* **🚨 증상:** `metrics-server` Helm 설치 시 `invalid ownership metadata` 에러 발생 및 설치 중단.
* **원인:** K3s 설치 시 기본 포함된 `metrics-server` 리소스들이 Helm 소유권 메타데이터(`managed-by: Helm`, `release-name` 등) 없이 클러스터에 존재하여 Helm이 제어권을 가져오지 못함.
* **해결 방법:** `kube-system` 네임스페이스 내 기존 `metrics-server` 관련 리소스(Deployment, SA, ClusterRole 등)를 수동으로 일괄 삭제 후 Helm으로 재설치.
* **교훈:** Helm으로 설치하기 전에는 항상 기존에 수동으로 설치된 리소스가 있는지 미리 조회(`kubectl get all`)하여 충돌을 예방해야 한다.

### 2. MetalLB IP 할당 충돌 및 Pending 현상
* **🚨 증상:** ArgoCD 서비스 IP를 232로 변경하려 했으나 서비스가 `Pending` 상태에 빠짐.
* **원인:** 1. MetalLB v0.13+ 부터 `spec.loadBalancerIP`와 `annotation`의 동시 사용이 금지됨.
  2. 할당하려던 232 IP가 이미 Grafana에 의해 선점된 상태.
* **해결 방법:** Grafana IP를 231로 이동시키고, ArgoCD의 `spec.loadBalancerIP` 필드를 삭제한 뒤 `metallb.universe.tf/loadBalancerIPs: "192.168.10.232"` 어노테이션만 사용하여 재생성.
* **교훈:** MetalLB 최신 버전에서는 어노테이션으로만 IP를 지정해야 하며, 배포 전 `kubectl get svc`로 타 서비스의 IP 선점 여부를 반드시 확인해야 한다.

### 3. Metrics API Not Available 및 HPA 동작 불가
* **🚨 증상:** `kubectl top nodes` 실행 시 `Metrics API not available` 에러가 발생하며 HPA가 동작하지 않음.
* **원인:** K3s의 엄격한 보안 설정으로 인해 `metrics-server`에 `--kubelet-insecure-tls` 옵션이 누락되었으며, 오래된 EndpointSlice 잔존 및 Service Selector 불일치.
* **해결 방법:** `metrics-server` Deployment에 `--kubelet-insecure-tls` 옵션을 패치하고, 잔존 EndpointSlice 삭제 후 Service Selector를 `k8s-app: metrics-server`로 정확히 일치시킴.
* **교훈:** 경량화된 K3s 로컬 환경에서는 명시적인 TLS 우회 설정이 필수적이며, Service와 Deployment 연결 시 Selector 레이블 관리에 주의해야 한다.

---

## 📌 B. CI/CD 파이프라인 및 ArgoCD

### 4. Helm 차트 필수 어노테이션 누락으로 인한 동기화 실패
* **🚨 증상:** GitLab에 push된 Helm 차트가 ArgoCD에서 정상 동기화되지 않음.
* **원인:** 로컬 작업본과 원격 레포지토리 간 설정 불일치로 필수 어노테이션 누락.
* **해결 방법:** 차트 내 Secret 어노테이션 추가 후 Git Push 재진행, ArgoCD 강제 Refresh 및 Sync 수행.
* **교훈:** 클러스터를 바꾸고 싶다면, 먼저 Git을 바꿔야 한다.

### 5. ArgoCD `ApplicationSet` CRD 누락 및 접속 장애
* **🚨 증상:** `argocd-applicationset-controller`가 `CrashLoopBackOff`에 빠지고, `no matches for kind "ApplicationSet"` 에러 발생. 외부 IP 접속도 불가능.
* **원인:** 클러스터 내에 `ApplicationSet`을 정의하는 CRD(Custom Resource Definition)가 누락됨. IP 변경으로 인한 외부 라우팅 차단.
* **해결 방법:** ArgoCD 표준 설치 매니페스트를 재적용하여 CRD를 강제 생성하고, `kubectl port-forward`를 통해 외부 접속 허용.
* **교훈:** 파드 다운 현상보다 상세 로그(`no matches for kind`) 확인이 원인 파악의 핵심이며, 커스텀 컨트롤러는 CRD가 선행되어야 동작함을 명심해야 한다.

### 6. 인프라 의존성(CRD) 및 스토리지(PVC) 누락으로 인한 파드 Pending
* **🚨 증상:** ArgoCD 배포 중 `ServiceMonitor` 관련 API 에러 발생. DB(MySQL, Redis) 파드가 `PVC not found` 로그와 함께 10분 이상 `Pending`됨.
* **원인:** Prometheus CRD 선행 설치 누락 및 StatefulSet이 요구하는 명칭의 PVC 자동/수동 생성 누락.
* **해결 방법:** `kube-prometheus-stack` 헬름 차트를 선행 설치하여 CRD를 확보하고, `local-path` 스토리지를 사용하는 PVC를 수동으로 생성하여 바인딩.
* **교훈:** 앱 배포 전 의존하는 인프라(모니터링 스택) 준비가 선행되어야 하며, StatefulSet의 스토리지 할당 전략(자동 vs 수동)을 명확히 설계해야 한다.

### 7. GitLab Runner DooD 권한 거부 (Permission Denied)
* **🚨 증상:** CI 파이프라인에서 도커 서비스 타임아웃 및 `mount: permission denied` 에러 발생.
* **원인:** `docker-compose.yml`은 DooD를 요구하나, 정작 호스트 Runner의 `config.toml`에서 도커 소켓 볼륨 마운트를 허용하지 않음.
* **해결 방법:** Runner의 `config.toml`에 `"/var/run/docker.sock:/var/run/docker.sock"` 볼륨을 추가하고, CI 변수에 `DOCKER_HOST: "unix:///var/run/docker.sock"` 명시.
* **교훈:** CI Runner는 보안상 외부 마운트를 기본 차단한다. 실행 컨테이너 환경보다 호스트(Runner)의 상위 권한 설정을 먼저 점검해야 한다.

### 8. Docker API 버전 불일치 에러
* **🚨 증상:** 이미지 빌드 시 `client version 1.43 is too old. Minimum supported API version is 1.44` 에러 발생.
* **원인:** `.gitlab-ci.yml`의 Docker 이미지는 `24.0`이나, 호스트 Docker Daemon 버전이 더 높아 API 규격이 맞지 않음.
* **해결 방법:** CI 이미지 버전을 `docker:27`로 업그레이드.
* **교훈:** CI 환경과 인프라 구동 환경의 버전을 세밀하게 동기화해야 한다.

### 9. 컨테이너 레지스트리 포트 누락 (404 Not Found)
* **🚨 증상:** GitLab Push 후 이미지 빌드 시 Registry 주소에서 `404 Not Found` 에러 발생.
* **원인:** GitLab Registry가 5050 포트를 사용 중이나, `.gitlab-ci.yml`의 `REGISTRY` 변수에 포트를 명시하지 않음.
* **해결 방법:** 변수값을 `192.168.10.100:5050`으로 수정.
* **교훈:** 인프라 통신에서 404는 "파일이 없다"가 아니라 "해당 IP:PORT에 서비스가 없다"는 의미로 해석해야 한다.

### 10. 존재하지 않는 이미지 태그 참조
* **🚨 증상:** `Failed to pull image ... not found` 에러.
* **원인:** 빌드 실패했던 커밋 SHA 태그가 `values.yaml`에 남아 있어, 존재하지 않는 이미지를 Pull 시도함.
* **해결 방법:** Registry에 실제 존재하는 정상 태그로 `values.yaml`을 수동 수정 후 커밋 & ArgoCD 동기화.
* **교훈:** GitOps 환경에서는 Manifest가 참조하는 이미지 태그의 실제 존재 여부를 꼼꼼히 관리해야 한다.

### 11. Private Registry 연동 시 containerd 인코딩 에러
* **🚨 증상:** 이미지 Pull 시 `grpc: error while marshaling: string field contains invalid UTF-8` 발생.
* **원인:** K3s `registries.yaml`에 PAT(토큰)를 평문으로 넣었을 때 특수문자를 처리하지 못함. 토큰만 Base64로 인코딩해도 실패함.
* **해결 방법:** Docker config 형식과 동일하게 `username:password` 전체를 Base64로 인코딩하여 `auth` 필드에 적용.
* **교훈:** 설정 파일에서 인코딩 에러가 나면 데이터의 '값'뿐만 아니라 요구하는 '데이터 포맷(형식)' 자체를 의심해야 한다.

### 12. Private Registry JWT 토큰 403 Forbidden 에러
* **🚨 증상:** `failed to fetch anonymous token... 403 Forbidden` 에러 발생.
* **원인:** `registries.yaml` 내 `auth` 설정 누락으로 인해 containerd가 익명 토큰을 요청하여 거부됨.
* **해결 방법:** `registries.yaml`에 Base64로 인코딩된 인증 정보를 명시.
* **교훈:** HTTP Registry와 JWT 인증 조합 시 K3s 레벨의 명시적 인증 설정이 필수적이다.

### 13. ArgoCD Secret 덮어쓰기 및 Health Probe 불일치 (CrashLoopBackOff)
* **🚨 증상:** `auth-service` Pod 무한 재시작, Probe 404 실패, DB `Access denied` 에러 동시 발생.
* **원인:** 1. ArgoCD Sync 시 `dropx-secret`이 `REPLACE_ME`로 초기화됨.
  2. Helm chart의 Probe 경로(`/health`)와 실제 FastAPI 코드 경로(`/health/live`)가 다름.
  3. CI 파이프라인이 자동 실행되며 무한 태그 덮어쓰기 발생.
* **해결 방법:** ArgoCD에 `RespectIgnoreDifferences=true` 옵션 적용, Secret JSON 패치 수동 복구, Helm Probe 경로 일치, CI deploy 단계를 `manual`로 변경.
* **교훈:** Secret 관리는 External Secrets 도입을 검토하고, 코드(FastAPI)와 인프라 명세(Helm) 간의 엔드포인트 동기화를 철저히 확인해야 한다.

---

## 📌 C. 애플리케이션 및 데이터베이스 (Backend & DB)

### 14. CronJob Helm Chart 변수 참조 오류 (ImagePullBackOff)
* **🚨 증상:** `consistency-checker` CronJob 파드가 `ImagePullBackOff`로 실행 불가.
* **원인:** `cronjob.yaml`에서 존재하지 않는 `{{ .Values.global.imageTag }}` 변수를 참조하여 태그 값이 비어버림.
* **해결 방법:** `{{ .Values.orderService.imageTag }}`로 참조 경로를 정확하게 수정.
* **교훈:** Helm Template 작성 시 `values.yaml` 구조와의 완벽한 맵핑 매칭 확인이 필요하다.

### 15. Ingress 라우팅 경로와 애플리케이션 Prefix 불일치
* **🚨 증상:** 로그인/회원가입 API 호출 시 Pod는 정상이나 Ingress 단에서 404 에러 반환.
* **원인:** Ingress는 `/api/signup` 등 개별 경로로 설정되었으나, FastAPI 로직은 `/api/auth` prefix 라우터를 사용함.
* **해결 방법:** Ingress 설정의 Path를 `/api/auth` Prefix 기반으로 라우팅되도록 수정.
* **교훈:** 백엔드 코드의 라우터 구조가 변경되면 앞단의 인프라 라우팅(Ingress) 명세도 반드시 함께 업데이트 되어야 한다.

### 16. order-service 라우터 참조 구조 오류 (ImportError)
* **🚨 증상:** `order-service` 파드 배포 직후 `cannot import name 'router'` 에러로 기동 실패.
* **원인:** `order.py`에 `router` 객체 정의가 누락되었고 잘못된 종속성이 꼬여 있어 Main 로드가 실패함. DB 테이블 스키마 누락 문제도 동반됨.
* **해결 방법:** `order.py` 전체 재구현(APIRouter, Redis Lua, MySQL 트랜잭션 로직 통합). 누락된 DB `updated_at` 컬럼 추가.
* **교훈:** 백엔드의 완성은 단순한 로직 구현이 아닌, API 라우터 정의부터 DB 스키마에 이르는 전체 데이터 흐름의 정합성이 맞아야 한다.

### 17. 존재하지 않는 모듈 Import로 인한 Pod 기동 실패
* **🚨 증상:** `ImportError: cannot import name 'redis_operation_duration'` 발생으로 Pod 기동 불가.
* **원인:** 코드 병합 중 존재하지 않는 Metrics 심볼을 Import 시도했으며, Prometheus 라벨명 불일치 존재.
* **해결 방법:** 불필요한 Import 제거 및 라벨명을 스펙에 맞게 수정(`result` → `status`).
* **교훈:** 파이썬 환경에서는 존재하지 않는 참조를 시도하는 즉시 서비스 전체가 마비되므로 Import 검증에 주의해야 한다.

### 18. DB 스키마와 Pydantic 모델 불일치 (500 Internal Server Error)
* **🚨 증상:** 주문 목록 조회 API 호출 시 500 에러 반환.
* **원인:** `orders` 테이블에는 `updated_at` 컬럼이 없었으나, FastAPI 응답 스키마(Pydantic)에서는 해당 필드를 필수로 강제하고 있었음.
* **해결 방법:** MySQL 테이블에 `updated_at` 컬럼을 추가하고, Pydantic 모델에서 해당 필드를 `Optional`로 완화 처리함.
* **교훈:** DB 테이블 구조가 애플리케이션 코드(Schema)의 요구사항을 충족시키지 못하면 즉각적인 500 에러로 직결된다.