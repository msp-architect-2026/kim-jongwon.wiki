# Deployment & Setup Guide

> 이 페이지는 **환경 구축 및 초기 배포 절차**를 다룬다.
> 장애 대응 및 트러블슈팅은 [[트러블슈팅 런북|Runbook-Troubleshooting]]을 참고한다.

---

## Prerequisites (환경별)

### 로컬 (Phase 0)
- Python 3.11+, pip

### Docker Compose (Phase 1)
- Docker / Docker Compose v2

### Kubernetes (Phase 2+)
- kubectl, 로컬 클러스터(kind/minikube)
- (Phase 4) Argo CD: `argocd` CLI 또는 UI

---

## Docker Compose 실행 (Phase 1)

```bash
# 빌드/기동
docker compose up --build

# 헬스체크
curl -sS http://localhost:5000/health

# 종료 (볼륨 유지)
docker compose down
```

> down 후 up 해도 MySQL 볼륨이 유지되어 데이터가 보존되는지 확인한다.

---

## Kubernetes 배포 절차 (Phase 2)

```bash
# 1. 네임스페이스
kubectl apply -f k8s/namespace.yaml
export NS=stock-backtest

# 2. ConfigMap
kubectl apply -n $NS -f k8s/configmap.yaml

# 3. Secret (실값 커밋 금지 — 템플릿 복사 후 로컬 적용 또는 kubectl create)
kubectl create secret generic web-secret -n $NS \
  --from-literal=MYSQL_ROOT_PASSWORD='<root-password>' \
  --from-literal=DB_USER=backtest \
  --from-literal=DB_PASSWORD='<app-password>'

# 4. MySQL StatefulSet
kubectl apply -n $NS -f k8s/mysql-statefulset.yaml
kubectl get pods -n $NS -w

# 5. RBAC (Web → Job 생성 권한)
kubectl apply -n $NS -f k8s/rbac.yaml

# 6. Web Deployment + Service
kubectl apply -n $NS -f k8s/web-deployment.yaml
kubectl get pods -n $NS -l app=web -w

# 7. Ingress
kubectl apply -n $NS -f k8s/ingress.yaml

# 8. 검증
curl -sS http://<ingress-host-or-ip>/health
```

---

## DB Schema Initialization (Phase 2, 운영자 1회 실행)

> Production(K8s)에서 `db.create_all()` 자동 실행은 금지한다. 스키마는 이 절차로만 생성한다.

### 사전 확인

`db.create_all()`이 `if __name__ == "__main__":` 블록 내부에만 존재하는지 확인:

```bash
rg -n "db\.create_all\(" app.py
```

### DDL 주입 절차

> ⚠️ 주의: 반드시 프로젝트 루트 디렉터리에서 실행해야 하며, `sql/backtest_results.sql` 파일이 존재해야 합니다.

```bash
# Step 1. MySQL Pod 이름 확인
MYSQL_POD=$(kubectl get pods -n stock-backtest -l app=mysql -o jsonpath='{.items[0].metadata.name}')

# Step 2. DB 이름 확인
DB_NAME=$(kubectl get configmap -n stock-backtest web-config -o jsonpath='{.data.DB_NAME}')
DB_NAME=${DB_NAME:-stock_backtest}

# Step 3. DDL 주입 (Pod 내부 $MYSQL_ROOT_PASSWORD 사용 — 로컬 노출 없음)
kubectl exec -n stock-backtest -i "$MYSQL_POD" -- \
  sh -c "mysql -uroot -p\"\$MYSQL_ROOT_PASSWORD\" \"$DB_NAME\"" \
  < sql/backtest_results.sql

# Step 4. 생성 검증
kubectl exec -n stock-backtest "$MYSQL_POD" -- \
  sh -c "mysql -uroot -p\"\$MYSQL_ROOT_PASSWORD\" -e \"USE $DB_NAME; SHOW COLUMNS FROM backtest_results;\""
```

> 보안 원칙: `MYSQL_ROOT_PASSWORD`는 Pod 내부 환경변수를 직접 참조한다.
> `kubectl get secret | base64 -d` 방식은 터미널 히스토리에 평문이 남으므로 사용 금지.

---

## See Also

- [[트러블슈팅 런북|Runbook-Troubleshooting]] — 장애 대응 런북
- [[CI/CD & GitOps|CI_CD_GitOps]] — 배포 파이프라인
- [[보안 모델|Security Model]] — Secret 관리 원칙

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[Observability]] | [[Home]] | [[Runbook-Troubleshooting]] |
