# 📱 Screen Composition

DropX의 사용자 인터페이스는 트래픽 폭증 상황에서도 사용자에게 명확한 상태를 전달하는 데 집중합니다.

### 1. 인증 및 진입 (Auth)
- **로그인 화면**: 이메일/비밀번호 기반 인증.
- **세션 관리**: 발급된 JWT 토큰은 브라우저의 LocalStorage에 저장되어 이후 모든 주문 요청의 헤더(`Authorization`)에 포함됩니다.

### 2. 탐색 (Product)
- **상품 목록**: 현재 판매 중인 한정판 상품 리스트. Redis 캐시를 사용하여 DB 부하 없이 즉시 응답합니다.
- **상품 상세**: 잔여 재고를 실시간으로 표시합니다. (재고 0일 경우 '구매하기' 버튼 자동 비활성화)

### 3. 선착순 주문 프로세스 (Order)
- **주문 대기열**: 구매 버튼 클릭 시 Redis 기반 대기열 로직이 작동하며 사용자에게 "처리 중" 상태를 보여줍니다.
- **결과 확인**: 주문 성공 시 영수증 페이지로 이동하고, 실패 시 "품절로 인해 주문에 실패하였습니다"라는 안내를 출력합니다.

# 📱 Screen Composition

## User Flow


Login → Product List → Product Detail → Checkout → Result


---

## 1. Login

- JWT 기반 인증
- Access Token 발급

---

## 2. Product List

- Redis Cache 적용
- 상품 목록 조회 최적화

---

## 3. Product Detail

- 실시간 재고 표시
- 캐시 + DB fallback

---

## 4. Checkout (핵심)

동시성 제어 핵심 구간.

Flow:

1. Redis Lua Script 재고 차감
2. 성공 시 주문 생성
3. 실패 시 SOLD OUT 반환

---

## 5. Order Result

- SUCCESS
- FAILED (품절)