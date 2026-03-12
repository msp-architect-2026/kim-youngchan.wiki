# Docker 이미지 빌드

## 빌드 전략

| 서비스 | 베이스 이미지 | 빌드 방식 | 특이사항 |
|--------|--------------|-----------|----------|
| auth-service | python:3.12-slim | 멀티 스테이지 | deps → runtime 분리 |
| product-service | python:3.11-slim | 단일 스테이지 | start.sh CMD |
| order-service | python:3.11-slim | 단일 스테이지 | 듀얼 포트 CMD |
| frontend-service | nginx | 단일 스테이지 | 정적 파일 서빙 |

---

## Auth Service Dockerfile
```dockerfile
# ── 1단계: 패키지 설치 ───────────────────────────────────────
FROM python:3.12-slim AS deps

WORKDIR /app
COPY requirements.txt .
RUN pip install --upgrade pip && \
    pip install --no-cache-dir --prefix=/install -r requirements.txt

# ── 2단계: 최소 런타임 이미지 ────────────────────────────────
FROM python:3.12-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

# deps 단계 패키지만 복사 (빌드 잔재 제외)
COPY --from=deps /install /usr/local
COPY app/ ./app/

EXPOSE 8000 8001

# K8s HPA 수평 확장 전제 → workers=1 유지
# uvloop + httptools 조합으로 단일 워커 성능 최대화
CMD ["uvicorn", "app.main:app", \
     "--host", "0.0.0.0", \
     "--port", "8000", \
     "--workers", "1", \
     "--loop", "uvloop", \
     "--http", "httptools", \
     "--no-access-log"]
```

**멀티 스테이지 빌드 효과**:
- deps 스테이지: gcc 등 빌드 도구 포함
- runtime 스테이지: 실행에 필요한 패키지만 복사
- 이미지 크기 최소화, 공격 표면 감소

---

## Product Service Dockerfile
```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y \
    gcc \
    default-libmysqlclient-dev \
    pkg-config \
    curl \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

COPY app/ app/
COPY app/start.sh /app/start.sh

RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app && \
    chmod +x /app/start.sh

USER appuser

EXPOSE 8000 8001

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

CMD ["/app/start.sh"]
```

**start.sh**: hypercorn으로 메트릭(8001) 백그라운드 실행 후
uvicorn으로 API(8000) 포그라운드 실행

---

## Order Service Dockerfile
```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/

# 비루트 사용자 (UID 1000)
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# API: 8000 / Metrics: 8001
EXPOSE 8000 8001

# K8s Probe가 헬스체크 담당 → Docker HEALTHCHECK 제거
CMD uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4 & \
    uvicorn app.metrics:metrics_app --host 0.0.0.0 --port 8001 --workers 1 && \
    wait
```

---

## 보안 설계

| 항목 | 내용 |
|------|------|
| 실행 사용자 | appuser (UID 1000, 비루트) |
| 이미지 태그 | `$CI_COMMIT_SHORT_SHA` (고정 태그, latest 병행) |
| HEALTHCHECK | K8s readinessProbe가 담당 (Docker HEALTHCHECK 제거) |
| 빌드 캐시 | `--no-cache-dir` pip 옵션으로 불필요한 캐시 제거 |
| 최소 패키지 | 필수 시스템 패키지만 설치, 빌드 후 apt 캐시 삭제 |

---

## 로컬 빌드 테스트
```bash
# auth-service 로컬 빌드
cd ~/git/team/kim-youngchan
docker build -t dropx-auth:test ./auth-service

# product-service 로컬 빌드
docker build -t dropx-product:test ./product-service

# order-service 로컬 빌드
docker build -t dropx-order:test ./order-service

# 이미지 크기 확인
docker images | grep dropx
```

---

## GitLab Registry Push
```bash
# 레지스트리 로그인
docker login 192.168.10.100:5050 --username root

# 태그 및 Push
docker tag dropx-auth:test 192.168.10.100:5050/root/ci/dropx-auth:latest
docker push 192.168.10.100:5050/root/ci/dropx-auth:latest
```