# 트러블슈팅 런북 (Runbook-Troubleshooting)

## 목적

운영 중 발생 가능한 장애 상황에 대해 확인 절차 및 해결 단계를 정리한다.

- 환경 구축/초기화 절차는 [Deployment & Setup Guide](Deployment-and-Setup-Guide) 참고
- 실행 상태 머신 및 오류 분류 → [[Execution Lifecycle]]
- 설계 원칙 (Observability) → [[Design Principles]]
- Prometheus 메트릭 & Grafana 대시보드 → [[Observability]]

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

## Quick Index (Demo/Ops)

| # | 이슈 | 카테고리 |
|---|---|---|
| 1 | [Web 500 반환](#issue-web-500) | 네트워크/연결 |
| 2 | [Port-Forward Address In Use](#issue-port-forward-address-in-use) | 네트워크/연결 |
| 3 | [Ingress 404 Host Header](#issue-ingress-404-host-header) | 네트워크/연결 |
| 4 | [Job RUNNING Stuck](#issue-job-running-stuck) | 파이프라인/Job |
| 5 | [Job TTL 확인](#issue-job-ttl) | 파이프라인/Job |
| 6 | [Orphaned PENDING](#issue-orphaned-pending) | 파이프라인/Job |
| 7 | [DB 관련 오류](#issue-db-general) | 데이터베이스 |
| 8 | [MySQL Root Access Denied](#issue-mysql-root-access-denied) | 데이터베이스 |
| 9 | [Argo CD Sync 실패](#issue-argocd-sync) | 기타 시스템 |

---

## A) 네트워크 및 연결 이슈

<a id="issue-web-500"></a>

### Web 500 반환

**Symptom:** Web 엔드포인트가 HTTP 500을 반환한다.

**Diagnose:**

```bash
kubectl logs deployment/web -n stock-backtest | grep 'ERROR\|run_id'
curl http://<web-service>/health
kubectl describe pod -l app=web -n stock-backtest
```

**Fix / 확인 포인트:**

- DB 연결 문자열 (`DATABASE_URL` 또는 `DB_HOST`/`DB_PORT` 환경변수)
- Secret 값 누락 여부
- Pod restart count 및 OOMKilled 여부
- Web 로그에서 `[run_id=...]` 포함된 오류 메시지 확인

---

<a id="issue-port-forward-address-in-use"></a>

### Port-Forward 실패: Address Already in Use

**Symptom:**

```
Unable to listen on port 8080: Listeners failed to create with the following errors:
  [unable to create listener: Error listen tcp4 127.0.0.1:8080: bind: address already in use]
```

**Diagnose:** 이전 `kubectl port-forward` 프로세스가 종료되지 않고 백그라운드에서 포트를 점유 중이다.

**Fix:**

빠른 해결 (데모용):

```bash
pkill -f "kubectl port-forward"
```

정확한 해결 (특정 프로세스 확인):

```bash
sudo lsof -i :8080
# PID 확인 후
kill -9 <PID>
```

**Verify:**

```bash
kubectl port-forward -n stock-backtest svc/web 8080:80 &
curl -sS http://localhost:8080/health
```

---

<a id="issue-ingress-404-host-header"></a>

### Ingress Port-Forward 시 404 Not Found (nginx)

**Symptom:** `ingress-nginx-controller`를 port-forward한 후 `127.0.0.1:<port>`로 접근하면 nginx가 `404 Not Found`를 반환한다.

**Diagnose:** Ingress 규칙이 `host: stock-backtest.local`로 설정되어 있어, Host 헤더가 일치하지 않는 요청은 라우팅되지 않는다.

**Fix:**

Option 1 — curl에 Host 헤더 지정:

```bash
curl -sS -H "Host: stock-backtest.local" http://localhost:8080/health
```

Option 2 — Windows hosts 파일 매핑 (관리자 권한):

```
# C:\Windows\System32\drivers\etc\hosts 에 추가
127.0.0.1 stock-backtest.local
```

Option 3 (데모 권장) — Ingress 우회, Service 직접 포워드:

```bash
kubectl port-forward -n stock-backtest svc/web 8080:80 &
curl -sS http://localhost:8080/health
```

**Verify:**

```bash
# Option 1/2 사용 시
curl -sS http://stock-backtest.local:8080/health

# Option 3 사용 시
curl -sS http://localhost:8080/health
```

---

## B) 파이프라인 및 Job 이슈

<a id="issue-job-running-stuck"></a>

### Job RUNNING Stuck

**Symptom:** Job이 `RUNNING` 상태에서 장시간 머무르며 완료되지 않는다.

**Diagnose:**

```bash
kubectl get jobs -n stock-backtest
kubectl get pods -n stock-backtest
kubectl describe job worker-<run_id_short> -n stock-backtest
kubectl logs -l run_id=<run_id> -n stock-backtest
```

**Fix / 확인 포인트:**

- `backoffLimit` 초과 여부
- 컨테이너 CrashLoop 여부
- DB 연결 실패 여부 (Worker → MySQL)
- OOMKilled 여부 (`kubectl describe pod`에서 확인)

---

<a id="issue-job-ttl"></a>

### Job TTL 확인

**Symptom:** 오래된 Job 리소스가 클러스터에 남아 있거나, 예상보다 일찍 삭제된다.

**Diagnose:**

```bash
kubectl get job worker-<run_id_short> -n stock-backtest -o yaml | grep ttl
```

**확인 포인트:**

- `ttlSecondsAfterFinished: 86400` 설정 여부
- 성공 Job이 Web에 의해 즉시 삭제되었는지 확인
- 실패 Job이 24시간 이내 보존되고 있는지 확인

---

<a id="issue-orphaned-pending"></a>

### Orphaned PENDING

**Symptom:** Web이 `PENDING` 행을 MySQL에 INSERT한 후, K8s Job 생성 **전에** 크래시하거나 재시작된 경우:
- DB에 `status=PENDING` 행이 존재
- 대응하는 K8s Job/Pod이 **존재하지 않음**
- 영원히 PENDING 상태로 방치됨

**Diagnose:**

DB 쿼리 — N분 이상 PENDING 상태인 행 조회:

```sql
SELECT run_id, ticker, rule_type, created_at
FROM backtest_results
WHERE status = 'PENDING'
  AND created_at < NOW() - INTERVAL 10 MINUTE;
```

K8s 확인 — 해당 run_id의 Job/Pod 존재 여부:

```bash
# run_id label로 Job 검색
kubectl get jobs -l run_id=<run_id> -n stock-backtest

# 결과가 없으면 → orphaned PENDING 확정
```

**Fix:**

1. 상태를 FAILED로 전이:

```sql
UPDATE backtest_results
SET status = 'FAILED',
    error_message = 'orchestrator_crash_before_job_created',
    completed_at = UTC_TIMESTAMP()
WHERE run_id = '<run_id>'
  AND status = 'PENDING';
```

2. (선택) 재제출:
   - 사용자에게 동일 파라미터로 재실행 안내
   - 또는 운영자가 동일 입력으로 새 백테스트 요청 제출

**Optional: 자동화 (CronJob 기반 Sweeper)**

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

- 상태 머신 규칙 → [[Execution Lifecycle]]
- PENDING → FAILED 전이는 forward-only 원칙에 부합 (FAILED는 모든 비터미널 상태에서 도달 가능)

---

## C) 데이터베이스 이슈

<a id="issue-db-general"></a>

### DB 관련 오류

**Symptom:** MySQL 연결 실패, 쿼리 오류, 또는 스키마 불일치 발생.

**Diagnose:**

```bash
kubectl logs statefulset/mysql -n stock-backtest
kubectl get pvc -n stock-backtest
kubectl describe pod -l app=mysql -n stock-backtest
```

**Fix / 확인 포인트:**

- PVC Bound 상태 여부
- MySQL Pod Ready 여부
- JSON 컬럼 호환성 (MySQL 8.0 JSON type)
- 스키마 mismatch (additive-only이므로 누락 컬럼 확인)

---

<a id="issue-mysql-root-access-denied"></a>

### MySQL Root Access Denied (PVC 초기화 이슈)

**Symptom:**

```
ERROR 1045 (28000): Access denied for user 'root'@'localhost'
```

`MYSQL_ROOT_PASSWORD` 환경변수가 Secret에 정확히 설정되어 있음에도 root 로그인이 거부된다.

**Diagnose:** MySQL 공식 이미지는 **datadir이 비어 있을 때(최초 init)에만** `MYSQL_ROOT_PASSWORD`로 root 비밀번호를 설정한다. 이후 Secret/환경변수를 변경해도 PVC에 이미 저장된 비밀번호는 **갱신되지 않는다**.

**Fix:**

데모 검증 시 (권장): root 대신 App 자격증명(`web-secret`의 `DB_USER`/`DB_PASSWORD`)을 사용한다.
`web-secret`에서 자격증명을 안전하게 꺼내어 positional arg로 전달한다.

```bash
MYSQL_POD=$(kubectl get pods -n stock-backtest -l app=mysql -o jsonpath='{.items[0].metadata.name}')
DB_USER=$(kubectl get secret -n stock-backtest web-secret -o jsonpath='{.data.DB_USER}' | base64 -d)
DB_PASS=$(kubectl get secret -n stock-backtest web-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d)

kubectl exec -n stock-backtest "$MYSQL_POD" -- \
  sh -c 'MYSQL_PWD="$1" mysql -u"$2" stock_backtest \
    -e "SELECT run_id, status, created_at, started_at, completed_at FROM backtest_results ORDER BY created_at DESC LIMIT 5;"' \
  _ "$DB_PASS" "$DB_USER"
```

> 자격증명은 positional arg(`$1`, `$2`)로 전달되어 프로세스 목록에 노출되지 않는다.
> `echo`나 `export`로 시크릿을 출력하지 않는다.

완전 초기화 (데이터 손실 허용 시):

```bash
kubectl delete pvc -n stock-backtest -l app=mysql
kubectl delete pod -n stock-backtest -l app=mysql
# StatefulSet이 새 PVC로 Pod를 재생성 → 현재 Secret 값으로 초기화
```

**Verify:**

```bash
kubectl exec -n stock-backtest "$MYSQL_POD" -- \
  sh -c 'MYSQL_PWD="$1" mysql -u"$2" stock_backtest -e "SELECT 1;"' \
  _ "$DB_PASS" "$DB_USER"
```

---

## D) 기타 시스템 이슈

<a id="issue-argocd-sync"></a>

### Argo CD Sync 실패

**Symptom:** Argo CD에서 Application Sync가 실패하거나 OutOfSync 상태가 지속된다.

**Diagnose:**

- Argo CD UI에서 Sync Status 확인
- Manifest diff 확인 (의도한 변경인지 drift인지)
- image tag mismatch 확인

```bash
kubectl get applications -n argocd
argocd app get stock-backtest
argocd app diff stock-backtest
```

---

## 운영 원칙

- 수동 재시작보다 **원인 분석 우선**
- 모든 로그 추적은 **stdout/stderr 기반** (파일 로그 없음, [[Rule 8|Rulebook]])
- 인프라 변경은 **Git 기반** (수동 kubectl apply 지양, GitOps 경로 사용)
- 롤백 절차 → [[Rollback Runbook]] (상세 Step-by-Step), [[CI_CD_GitOps]] (전략 요약)

---

## SLO (Service Level Objectives)

| 지표 | 목표 |
|---|---|
| **Availability** | `/health`가 시간당 99% 이상 200 OK |
| **Backtest Completion** | 제출된 Job 중 95% 이상이 5분 내 `SUCCEEDED` 도달 |

---

## Incident Triage Checklist (전체 점검)

| Step | 명령 / 행동 | 확인 사항 |
|---|---|---|
| 1. Ingress/Service | `kubectl get ingress,svc -n stock-backtest` | Endpoints populated? External IP? |
| 2. Web Pods | `kubectl get pods -l app=web -n stock-backtest` | Running? Restart count? OOMKilled? |
| 3. Job Status | `kubectl get jobs -n stock-backtest` | Failed jobs? backoffLimit 초과? |
| 4. DB Connectivity | Web Pod에서 MySQL 연결 테스트 | Connection timeout? Auth failure? |
| 5. Logs by run_id | Web + Worker 로그에서 grep | 전체 요청 경로 추적 |

---

## Common Commands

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
kubectl port-forward -n stock-backtest svc/web 8080:80
curl -sS http://localhost:8080/health
```

---

## See Also

- [[Execution Lifecycle]] — 상태 머신, Failure 분류
- [[Design Principles]] — Observability 원칙 (Principle 4)
- [[Observability]] — Prometheus 메트릭, Grafana 대시보드, Gunicorn 트러블슈팅
- [[Rollback Runbook]] — 상세 롤백 절차, 검증 체크리스트, 실제 장애 사례
- [[Security Model]] — RBAC 및 namespace 격리
- [[CI_CD_GitOps]] — 배포 전략 및 롤백 요약
- [Deployment & Setup Guide](Deployment-and-Setup-Guide) — 환경 구축 및 초기 배포 절차

---

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[Deployment-and-Setup-Guide]] | [[Home]] | [[E2E-demo-verification]] |
