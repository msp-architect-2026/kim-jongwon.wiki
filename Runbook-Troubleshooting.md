# 트러블슈팅 런북 (Runbook-Troubleshooting)

## 목적

운영 중 발생 가능한 장애 상황에 대해 확인 절차 및 해결 단계를 정리한다.

> 실행 상태 머신 및 오류 분류 → [[Execution Lifecycle]]
> 설계 원칙 (Observability) → [[Design Principles]]

---

## run_id Triage Quickstart

모든 장애 추적은 `run_id`에서 시작한다.

```
1. DB에서 run_id 조회 → status/timestamps/error_message 확인
2. status 기반 분기:
   ├─ PENDING (stuck) → Web 로그에서 Job 생성 실패 확인
   ├─ RUNNING (stuck) → Worker Pod 로그에서 크래시/hang 확인
   ├─ FAILED          → error_message로 user_error vs system_error 판별
   └─ SUCCEEDED       → 정상 (결과 데이터 확인)
3. 다음 행동:
   ├─ user_error   → 사용자에게 입력 수정 안내
   └─ system_error → 아래 시나리오별 절차 참조
```

### Step 1: DB 조회

```sql
SELECT run_id, status, error_message, created_at, started_at, completed_at
FROM backtest_results
WHERE run_id = '<run_id>';
```

### Step 2: Web 로그 추적

```bash
kubectl logs deployment/web -n stock-backtest | grep '<run_id>'
```

### Step 3: Worker Pod 로그 추적

```bash
# Job이 살아있는 경우 (label로 조회)
kubectl logs -l run_id=<run_id> -n stock-backtest

# Job name을 아는 경우
kubectl logs job/worker-<run_id_short> -n stock-backtest
```

---

## 1. Job이 RUNNING에서 멈춘 경우

### 확인 절차

```bash
kubectl get jobs -n stock-backtest
kubectl get pods -n stock-backtest
kubectl describe job worker-<run_id_short> -n stock-backtest
kubectl logs -l run_id=<run_id> -n stock-backtest
```

### 확인 포인트

- `backoffLimit` 초과 여부
- 컨테이너 CrashLoop 여부
- DB 연결 실패 여부 (Worker → MySQL)
- OOMKilled 여부 (`kubectl describe pod`에서 확인)

---

## 2. Web이 500을 반환하는 경우

### 확인 절차

```bash
kubectl logs deployment/web -n stock-backtest | grep 'ERROR\|run_id'
curl http://<web-service>/health
kubectl describe pod -l app=web -n stock-backtest
```

### 확인 포인트

- DB 연결 문자열 (`DATABASE_URL` 또는 `DB_HOST`/`DB_PORT` 환경변수)
- Secret 값 누락 여부
- Pod restart count 및 OOMKilled 여부
- Web 로그에서 `[run_id=...]` 포함된 오류 메시지 확인

---

## 3. Argo CD Sync 실패

### 확인 절차

- Argo CD UI에서 Sync Status 확인
- Manifest diff 확인 (의도한 변경인지 drift인지)
- image tag mismatch 확인

```bash
kubectl get applications -n argocd
argocd app get stock-backtest
argocd app diff stock-backtest
```

---

## 4. DB 관련 오류

### 확인 절차

```bash
kubectl logs statefulset/mysql -n stock-backtest
kubectl get pvc -n stock-backtest
kubectl describe pod -l app=mysql -n stock-backtest
```

### 확인 포인트

- PVC Bound 상태 여부
- MySQL Pod Ready 여부
- JSON 컬럼 호환성 (MySQL 8.0 JSON type)
- 스키마 mismatch (additive-only이므로 누락 컬럼 확인)

---

## 5. Job TTL 관련 확인

```bash
kubectl get job worker-<run_id_short> -n stock-backtest -o yaml | grep ttl
```

확인 항목:

- `ttlSecondsAfterFinished: 86400` 설정 여부
- 성공 Job이 Web에 의해 즉시 삭제되었는지 확인
- 실패 Job이 24시간 이내 보존되고 있는지 확인

---

## 6. Incident Triage Checklist (전체 점검)

| Step | 명령 / 행동 | 확인 사항 |
|---|---|---|
| 1. Ingress/Service | `kubectl get ingress,svc -n stock-backtest` | Endpoints populated? External IP? |
| 2. Web Pods | `kubectl get pods -l app=web -n stock-backtest` | Running? Restart count? OOMKilled? |
| 3. Job Status | `kubectl get jobs -n stock-backtest` | Failed jobs? backoffLimit 초과? |
| 4. DB Connectivity | Web Pod에서 MySQL 연결 테스트 | Connection timeout? Auth failure? |
| 5. Logs by run_id | Web + Worker 로그에서 grep | 전체 요청 경로 추적 |

---

## 7. Orphaned PENDING (Web 크래시로 Job 미생성)

### 상황

Web이 `PENDING` 행을 MySQL에 INSERT한 후, K8s Job 생성 **전에** 크래시하거나 재시작된 경우:
- DB에 `status=PENDING` 행이 존재
- 대응하는 K8s Job/Pod이 **존재하지 않음**
- 영원히 PENDING 상태로 방치됨

### 감지 방법

**DB 쿼리 — N분 이상 PENDING 상태인 행 조회:**

```sql
SELECT run_id, ticker, rule_type, created_at
FROM backtest_results
WHERE status = 'PENDING'
  AND created_at < NOW() - INTERVAL 10 MINUTE;
```

**K8s 확인 — 해당 run_id의 Job/Pod 존재 여부:**

```bash
# run_id label로 Job 검색
kubectl get jobs -l run_id=<run_id> -n stock-backtest

# 결과가 없으면 → orphaned PENDING 확정
```

### 수동 복구 절차

1. **상태를 FAILED로 전이:**

```sql
UPDATE backtest_results
SET status = 'FAILED',
    error_message = 'orchestrator_crash_before_job_created',
    completed_at = UTC_TIMESTAMP()
WHERE run_id = '<run_id>'
  AND status = 'PENDING';
```

2. **(선택) 재제출:**
   - 사용자에게 동일 파라미터로 재실행 안내
   - 또는 운영자가 동일 입력으로 새 백테스트 요청 제출

### Optional: 자동화 (CronJob 기반 Sweeper)

stale PENDING 행을 자동으로 FAILED 처리하는 K8s CronJob 아이디어:

```yaml
# 개념적 예시 — 실제 구현은 Phase 5+ 검토
apiVersion: batch/v1
kind: CronJob
metadata:
  name: pending-sweeper
  namespace: stock-backtest
spec:
  schedule: "*/15 * * * *"  # 15분마다
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: sweeper
            image: mysql:8.0
            command: ["mysql", "-h", "mysql", "-e",
              "UPDATE backtest_results SET status='FAILED', error_message='stale_pending_swept', completed_at=UTC_TIMESTAMP() WHERE status='PENDING' AND created_at < NOW() - INTERVAL 30 MINUTE;"]
          restartPolicy: Never
```

**안전 임계값:**
- `INTERVAL 30 MINUTE` — 정상 Job 생성 시간(~수십 초)을 충분히 초과하는 값으로 설정
- 오탐(false positive) 방지를 위해 보수적 임계값 사용

> 상태 머신 규칙 → [[Execution Lifecycle]]
> PENDING → FAILED 전이는 forward-only 원칙에 부합 (FAILED는 모든 비터미널 상태에서 도달 가능)

---

## 운영 원칙

- 수동 재시작보다 **원인 분석 우선**
- 모든 로그 추적은 **stdout/stderr 기반** (파일 로그 없음, [[Rulebook]] Rule 8)
- 인프라 변경은 **Git 기반** (수동 kubectl apply 지양, GitOps 경로 사용)
- 롤백 절차 → [[Rollback Runbook]] (상세 Step-by-Step), [[CI_CD_GitOps]] (전략 요약)

---

## SLO (Service Level Objectives)

| 지표 | 목표 |
|---|---|
| **Availability** | `/health`가 시간당 99% 이상 200 OK |
| **Backtest Completion** | 제출된 Job 중 95% 이상이 5분 내 `SUCCEEDED` 도달 |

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
kubectl create secret generic stock-backtest-secret -n $NS \
  --from-literal=DB_USER=backtest \
  --from-literal=DB_PASSWORD='<your-password>'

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

## 자주 쓰는 커맨드

```bash
# 리소스 전체 보기
kubectl get all -n stock-backtest

# 특정 라벨만 보기
kubectl get pods -n stock-backtest -l app=web
kubectl get pods -n stock-backtest -l app=mysql

# 롤링 업데이트 상태
kubectl rollout status deployment/web -n stock-backtest
kubectl rollout history deployment/web -n stock-backtest

# Ingress 없이 임시 포트포워드
kubectl port-forward -n stock-backtest svc/web 5000:5000
curl -sS http://localhost:5000/health
```

---

## See Also

- [[Execution Lifecycle]] — 상태 머신, Failure 분류
- [[Design Principles]] — Observability 원칙 (Principle 4)
- [[Rollback Runbook]] — 상세 롤백 절차, 검증 체크리스트, 실제 장애 사례
- [[Security Model]] — RBAC 및 namespace 격리
- [[CI_CD_GitOps]] — 배포 전략 및 롤백 요약
