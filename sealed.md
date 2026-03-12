<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 Secret 관리 — Sealed Secret 도입</h1>
<h2>배경 및 도입 이유</h2>
<p>기존에는 <code>secret.yaml</code>을 Helm chart <code>templates/</code>에 직접 포함시켜 관리했다.<br>
이 방식은 <strong>평문 base64 값이 Git 레포에 그대로 커밋</strong>되는 구조로, 아래 문제가 있었다.</p>

문제 | 설명
-- | --
보안 취약 | base64는 암호화가 아님. 레포 접근자 누구나 디코딩 가능
GitOps 부적합 | 시크릿을 Git에 올릴 수 없어 ArgoCD 완전 자동화 불가
감사 추적 불가 | 언제 어떤 값이 바뀌었는지 히스토리 관리 어려움


<h3>ConfigMap — <code>templates/configmap.yaml</code></h3>
<p>시크릿이 아닌 일반 설정값은 ConfigMap으로 분리 관리한다.</p>
<pre><code class="language-yaml">apiVersion: v1
kind: ConfigMap
metadata:
  name: dropx-config
  namespace: {{ .Values.global.namespace }}
data:
  MYSQL_HOST: {{ .Values.config.mysqlHost | quote }}
  MYSQL_PORT: {{ .Values.config.mysqlPort | quote }}
  MYSQL_DB: {{ .Values.config.mysqlDb | quote }}
  REDIS_HOST: {{ .Values.config.redisHost | quote }}
  REDIS_PORT: {{ .Values.config.redisPort | quote }}
  APP_ENV: {{ .Values.config.appEnv | quote }}
  LOG_LEVEL: {{ .Values.config.logLevel | quote }}
  RESERVE_TOKEN_TTL: {{ .Values.config.reserveTokenTtlSec | quote }}
  ORDER_LOCK_TTL: {{ .Values.config.orderLockTtlSec | quote }}
  METRICS_PORT: {{ .Values.config.metricsPort | quote }}
  DB_POOL_SIZE: "20"
  DB_MAX_OVERFLOW: "40"
  REDIS_MAX_CONNECTIONS: "100"
  CACHE_TTL: "300"
  REDIS_DB: "0"
</code></pre>
<hr>
<h2>SealedSecret 신규 생성 / 값 변경 방법</h2>
<p>시크릿 값을 변경해야 할 때마다 아래 절차를 따른다.</p>
<h3>1. dry-run으로 Secret 생성 후 kubeseal로 암호화</h3>
<pre><code class="language-bash">kubectl create secret generic dropx-secret \
  --from-literal=MYSQL_USER=&lt;값&gt; \
  --from-literal=MYSQL_PASSWORD=&lt;값&gt; \
  --from-literal=MYSQL_ROOT_PASSWORD=&lt;값&gt; \
  --from-literal=JWT_SECRET_KEY=&lt;값&gt; \
  --namespace dropx \
  --dry-run=client -o yaml | \
kubeseal --format yaml &gt; ~/sealed-secret.yaml
</code></pre>
<h3>2. 암호화 결과 확인</h3>
<pre><code class="language-bash">cat ~/sealed-secret.yaml
</code></pre>
<h3>3. Helm chart에 반영 후 Git 커밋</h3>
<pre><code class="language-bash">cp ~/sealed-secret.yaml ~/ci/dropx-chart/templates/sealed-secret.yaml

cd ~/ci
git add dropx-chart/templates/sealed-secret.yaml
git commit -m "feat: SealedSecret 값 갱신"
git push origin main
</code></pre>
<p>ArgoCD가 변경을 감지하여 자동 sync → 클러스터에 새 Secret 반영.</p>
<hr>
<h2>주의사항</h2>
<ul>
<li><code>sealed-secret.yaml</code>은 <strong>해당 클러스터 전용</strong>이다. 다른 클러스터에 그대로 적용 불가.</li>
<li>컨트롤러를 재설치하면 기존 암호화 키가 사라져 <strong>복호화 불가</strong>. 키 백업 필수.
<pre><code class="language-bash"># 컨트롤러 키 백업kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml &gt; sealed-secrets-key-backup.yaml
</code></pre></li>
<li>평문 <code>secret.yaml</code>은 절대 Git에 커밋하지 않는다. <code>.gitignore</code>에 추가 권장.
<pre><code>secret.yaml*-secret-plain.yaml
</code></pre></li>
</ul></body></html><!--EndFragment-->
</body>
</html>