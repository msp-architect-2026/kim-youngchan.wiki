# MySQL 초기화 가이드

## 초기 데이터 투입

### 1. 상품 등록
```sql
INSERT INTO sneakers (brand, name, price, drop_at) VALUES
('Nike', 'Air Jordan 1 Retro High OG', 229000, '2026-03-15 10:00:00');
```

### 2. 재고 등록
```sql
INSERT INTO sneaker_sizes (sneaker_id, size, stock) VALUES
(1, 255, 10),
(1, 260, 20),
(1, 265, 20),
(1, 270, 30),
(1, 275, 15),
(1, 280, 5);
```

### 3. 어드민 계정 등록
```bash
# bcrypt 해시 생성
python3 -c "
import bcrypt
pw = 'admin1234!'.encode()
print(bcrypt.hashpw(pw, bcrypt.gensalt(rounds=12)).decode())
"
```
```sql
INSERT INTO users (email, password_hash, name, role) VALUES
('admin@gmail.com', '{bcrypt_hash}', 'Admin', 'ADMIN');
```

---

## 테스트 유저 대량 생성

k6 부하테스트용 5,000명 유저 생성:
```bash
# bcrypt 해시 생성 (Test1234!)
python3 -c "
import bcrypt
pw = 'Test1234!'.encode()
print(bcrypt.hashpw(pw, bcrypt.gensalt(rounds=12)).decode())
"

# MySQL에 일괄 삽입
kubectl exec -i mysql-0 -n dropx -- mysql -u root -pdropx1234 dropx -e "
INSERT INTO users (email, password_hash, name, role)
SELECT
  CONCAT('user', seq, '@dropx.com'),
  '{bcrypt_hash}',
  CONCAT('User', seq),
  'USER'
FROM (
  SELECT a.N + b.N * 10 + c.N * 100 + d.N * 1000 AS seq
  FROM
    (SELECT 0 AS N UNION SELECT 1 UNION SELECT 2 UNION SELECT 3
     UNION SELECT 4 UNION SELECT 5 UNION SELECT 6 UNION SELECT 7
     UNION SELECT 8 UNION SELECT 9) a,
    (SELECT 0 AS N UNION SELECT 1 UNION SELECT 2 UNION SELECT 3
     UNION SELECT 4 UNION SELECT 5 UNION SELECT 6 UNION SELECT 7
     UNION SELECT 8 UNION SELECT 9) b,
    (SELECT 0 AS N UNION SELECT 1 UNION SELECT 2 UNION SELECT 3
     UNION SELECT 4 UNION SELECT 5 UNION SELECT 6 UNION SELECT 7
     UNION SELECT 8 UNION SELECT 9) c,
    (SELECT 0 AS N UNION SELECT 1 UNION SELECT 2 UNION SELECT 3
     UNION SELECT 4 UNION SELECT 5 UNION SELECT 6 UNION SELECT 7
     UNION SELECT 8 UNION SELECT 9) d
) nums
WHERE seq < 5000;
"
```

---

## 재고 리셋 (테스트용)
```bash
# stock 키만 삭제 (캐시 보존)
kubectl exec -i redis-0 -n dropx -- redis-cli DEL \
  stock:1:255 stock:1:260 stock:1:265 \
  stock:1:270 stock:1:275 stock:1:280

# 재고 재설정
kubectl exec -i redis-0 -n dropx -- redis-cli MSET \
  stock:1:255 10 stock:1:260 20 stock:1:265 20 \
  stock:1:270 30 stock:1:275 15 stock:1:280 5

# 주문 초기화
kubectl exec -i mysql-0 -n dropx -- mysql -u root -pdropx1234 dropx -e \
  "DELETE FROM orders;"
```

---

## 정합성 확인 쿼리
```sql
-- 재고 음수 확인
SELECT COUNT(*) as negative_stock
FROM sneaker_sizes
WHERE stock < 0;

-- 주문 현황
SELECT status, COUNT(*) as cnt
FROM orders
GROUP BY status;

-- 사이즈별 주문 수
SELECT size, COUNT(*) as orders
FROM orders
WHERE status = 'CONFIRMED'
GROUP BY size
ORDER BY size;

-- 유저별 중복 주문 확인
SELECT user_id, sneaker_id, size, COUNT(*) as cnt
FROM orders
GROUP BY user_id, sneaker_id, size
HAVING cnt > 1;
```