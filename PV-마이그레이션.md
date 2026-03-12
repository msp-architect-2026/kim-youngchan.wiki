# PV 마이그레이션

## 마이그레이션 전략

기존 local-path PV의 데이터를 Longhorn PV로 이전.
StatefulSet을 사용하므로 PVC를 직접 교체할 수 없다.
데이터 덤프 → 새 PVC 생성 → 데이터 복구 순서로 진행.

---

## MySQL 마이그레이션

### Step 1: 데이터 백업
```bash
kubectl exec -it mysql-0 -n dropx -- \
  mysqldump -u root -pdropx1234 dropx > /tmp/dropx-backup.sql

# 로컬로 복사
kubectl cp dropx/mysql-0:/tmp/dropx-backup.sql ./dropx-backup.sql
```

### Step 2: StatefulSet 중지
```bash
kubectl scale statefulset mysql -n dropx --replicas=0
```

### Step 3: 기존 PVC 삭제
```bash
kubectl delete pvc mysql-data-mysql-0 -n dropx
```

### Step 4: Longhorn PVC 생성 (자동)

values.yaml StorageClass 변경 후 ArgoCD sync:
```yaml
mysql:
  storageClass: longhorn
```
```bash
argocd app sync dropx
# StatefulSet이 새 PVC를 Longhorn으로 생성
```

### Step 5: 데이터 복구
```bash
kubectl scale statefulset mysql -n dropx --replicas=1
kubectl wait pod mysql-0 -n dropx --for=condition=ready

kubectl exec -i mysql-0 -n dropx -- \
  mysql -u root -pdropx1234 dropx < ./dropx-backup.sql
```

### Step 6: 검증
```bash
kubectl exec -it mysql-0 -n dropx -- \
  mysql -u root -pdropx1234 dropx \
  -e "SELECT COUNT(*) FROM users; SELECT COUNT(*) FROM sneakers;"
```

---

## Redis 마이그레이션

Redis는 캐시 용도이므로 데이터 손실 허용 가능.
재고(stock) 키만 백업 후 복구:
```bash
# 재고 백업
kubectl exec -i redis-0 -n dropx -- redis-cli \
  MGET stock:1:255 stock:1:260 stock:1:265 \
       stock:1:270 stock:1:275 stock:1:280 \
  > /tmp/stock-backup.txt

# PVC 교체 후 재고 복구
kubectl exec -i redis-0 -n dropx -- redis-cli \
  MSET stock:1:255 10 stock:1:260 20 stock:1:265 20 \
       stock:1:270 30 stock:1:275 15 stock:1:280 5
```

---

## 마이그레이션 소요 시간 예상

| 단계 | 소요 시간 |
|------|-----------|
| MySQL 덤프 | ~30초 |
| StatefulSet 재생성 | ~60초 |
| 데이터 복구 | ~30초 |
| 검증 | ~30초 |
| **전체 다운타임** | **~3분** |