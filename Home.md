# 🚀 실무형 마이크로서비스 운영 플랫폼 구축

## 1. 클러스터 구성 현황
- **환경**: VM 3대 (Master 1 / Worker 2)
- **도구**: GitLab + Runner, Helm, ArgoCD (구축 완료)

## 2. 주요 아키텍처 방향
### 인프라 및 배포 (GitOps)
- [cite_start]**L/B**: MetalLB + Nginx Ingress 기반 온프레미스 환경 [cite: 3]
- **GitOps**: GitLab CI → Helm Chart → ArgoCD 자동 배포 체계

### 관측성 (Observability)
- [cite_start]**Monitoring**: Prometheus + Grafana 
- **Logging**: Loki 기반 로그 수집
- [cite_start]**Alert**: Alertmanager + Slack 연동 장애 알림 [cite: 23]

### 안정성 및 운영
- **Self-Healing**: ArgoCD 자동 복구 및 롤백 시나리오 테스트
- **Service Mesh**: (추후) Istio 또는 Linkerd 검토

## 3. Vibe Coding 활용 계획 (AI 협업)
- [cite_start]**Claude AI**: 복잡한 YAML 작성 및 에러 트러블슈팅에 적극 활용 [cite: 56, 105]
- [cite_start]**검증 원칙**: AI가 생성한 코드는 반드시 원리 이해 후 클러스터에 배포 [cite: 155]
- [cite_start]**기록**: 해결된 에러는 '트러블슈팅 Wiki'에 즉시 기록 [cite: 157]

## 4. 추가 구현 (선택 사항)
- [cite_start]바이브 코딩을 활용한 '코인 시세 분석 및 차트 매매 시스템' 구축 [cite: 131]ㄴ