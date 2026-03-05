# E2E 데모 검증 (E2E Demo Verification)

## 1. Purpose

이 문서는 백테스팅 플랫폼의 전체 파이프라인을 end-to-end로 실행한 결과를 기록하고,
[[Rule 8|Rulebook]] (Observability) 준수 여부를 실제 `run_id`를 통해 검증합니다.

검증 대상 흐름:

```
User Request → Web (PENDING insert) → K8s Job (Worker) → MySQL Persistence → run_id Tracing
```

---

## 2. Environment

- **Kubernetes namespace:** `stock-backtest`
- **Demo script:** `scripts/demo.sh`

> **Info:** `scripts/demo.sh`는 `web-secret`에서 DB 자격증명을 안전하게 읽어와 백테스트를 제출하고 `/status/<run_id>`를 폴링한 뒤 결과/로그 검증을 자동화하는 스크립트입니다.

### Quick Start (권장)

```bash
# 터미널 1: port-forward
kubectl port-forward -n stock-backtest svc/web 8080:80 &

# 터미널 2: 데모 실행
bash scripts/demo.sh
```

> **port-forward가 실패하면?** → [트러블슈팅 가이드](Runbook-Troubleshooting#issue-port-forward-address-in-use) 참고 (`address already in use` 해결)

### Cluster Snapshot

[![k9s pods snapshot](images/demo/04_k9s_pods_jobs.png)](images/demo/04_k9s_pods_jobs.png)

> k9s로 확인한 Pod 상태. (Worker Job은 실행 완료 후 자동 삭제(Clean-up)된 상태입니다.)

### Ingress 경로 (선택)

```bash
# ingress-nginx-controller를 통한 접근 (Quick Start와 포트 충돌 방지를 위해 8081 사용)
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8081:80 &

# HOST_HEADER로 가상 호스트 지정
HOST_HEADER=stock-backtest.local BASE_URL=http://localhost:8081 bash scripts/demo.sh
```

> **port-forward가 `address already in use`로 실패하면?** → 기존 port-forward 프로세스를 종료하거나 다른 포트를 사용하세요. 상세 절차: [Port-Forward 트러블슈팅](Runbook-Troubleshooting#issue-port-forward-address-in-use)
>
> **Ingress 경로로 404가 반환되면?** → [트러블슈팅 가이드](Runbook-Troubleshooting#issue-ingress-404-host-header) 참고 (Host 헤더 불일치 해결)

---

## 3. Example Successful Run

### run_id 변수 설정 (복붙용)

아래 커맨드에서 사용할 변수를 먼저 설정합니다. `<paste-run-id>`에 실제 run_id를 붙여넣으세요.

```bash
RUN_ID=4eafa4ca-efe4-41a4-a06e-eecb5880527f
RUN_ID_SHORT=${RUN_ID:0:8}
```

> 아래 예시는 `RUN_ID=4eafa4ca-efe4-41a4-a06e-eecb5880527f` 기준입니다.

| 항목 | 값 |
|---|---|
| **run_id** | `4eafa4ca-efe4-41a4-a06e-eecb5880527f` |
| **run_id_short** | `4eafa4ca` |
| **status** | `SUCCEEDED` |
| **ticker** | `AAPL.csv` |
| **rule_type** | `RSI` |
| **params** | `{"period": 14, "oversold": 30, "overbought": 70}` |

### Metrics

| Metric | Value |
|---|---|
| num_trades | 4 |
| total_return_pct | -0.5574 |
| sharpe_ratio | 0.1096 |
| max_drawdown_pct | 25.8800 |

[![demo.sh success output](images/demo/01_demo_sh_succeeded.png)](images/demo/01_demo_sh_succeeded.png)

> demo.sh 성공 출력 (run_id, 상태 전이, metrics 확인).

DB 자격증명은 K8s Secret(`web-secret`)에서 자동으로 읽어와 사용되었으며, 스크립트 출력에 노출되지 않았습니다.

---

## 4. State Transition Verification

Run이 올바른 [[상태 머신|Execution Lifecycle]]을 따랐는지 검증합니다.
상태 전이는 단방향(forward-only)입니다.

```
PENDING → RUNNING → SUCCEEDED
```

### Timestamp Evidence

| Timestamp | Value (UTC) | Meaning |
|---|---|---|
| `created_at` | `2026-03-05 01:13:35` | Web이 `PENDING` 상태로 DB에 insert |
| `started_at` | `2026-03-05 01:13:38` | Worker가 `RUNNING`으로 전이 |
| `completed_at` | `2026-03-05 01:13:38` | Worker가 실행 완료 후 `SUCCEEDED`로 전이, 결과 persist |

- `created_at` → Web이 `run_id`를 발급하고 `PENDING` row를 insert한 시점
- `started_at` → Worker Pod가 시작되어 `RUNNING`으로 상태를 전이한 시점
- `completed_at` + `status=SUCCEEDED` → Worker가 엔진 실행을 완료하고 결과를 MySQL에 persist한 시점

[![mysql row evidence](images/demo/03_mysql_row_evidence.png)](images/demo/03_mysql_row_evidence.png)

> DB row 증거: run_id, status, timestamps 확인. 자격증명은 표시되지 않습니다.

> **MySQL root 로그인이 거부되면?** → [트러블슈팅 가이드](Runbook-Troubleshooting#issue-mysql-root-access-denied) 참고. PVC 초기화 이슈일 수 있으며, `web-secret`의 App 자격증명(`DB_USER`/`DB_PASSWORD`)으로 검증 가능합니다.

각 컬럼의 상세 정의는 [[ERD-Data Model]]을 참고하세요.

---

## 5. Observability Verification (Rule 8)

[[Rule 8|Rulebook]]은 모든 로그에 `[run_id=...]`를 포함하고, stdout/stderr로만 출력할 것을 요구합니다.
아래 명령으로 동일한 `run_id`가 Web, Worker, DB 전 구간에서 추적 가능한지 확인합니다.

### Web 로그 확인

```bash
kubectl logs -n stock-backtest -l app=web --tail=200 | grep "$RUN_ID"
```

[![web logs trace by run_id](images/demo/02_web_logs_run_id.png)](images/demo/02_web_logs_run_id.png)

> Web 로그에서 run_id로 추적한 결과.

### Worker Job 로그 확인

```bash
kubectl logs -n stock-backtest -l run_id=$RUN_ID --tail=200
```

### Worker Pod 직접 조회 (Job 이름 기반)

```bash
kubectl logs -n stock-backtest job/worker-$RUN_ID_SHORT --tail=200
```

> **운영 참고:** 이 시스템은 **SUCCEEDED 시 Web이 Job을 즉시 삭제**할 수 있으므로,
> 실행이 매우 빠르면 `kubectl logs job/worker-$RUN_ID_SHORT`가 `NotFound`가 될 수 있습니다.
> 이 경우 정상이며, 결과/감사는 MySQL(row)과 `/status/<run_id>`가 Source of Truth입니다.
> Worker 로그로 Rule 8을 직접 확인하려면, 데모 실행 직후 Job이 존재하는 동안 빠르게 logs를 조회하세요.
> Job 존재 여부는 `kubectl get jobs -n stock-backtest -l run_id=$RUN_ID`로 확인할 수 있습니다.
> 장애 시 대응 절차는 [[Runbook-Troubleshooting]]을 참고하세요.

### Database 레코드 확인

**(권장) `demo.sh`가 수행하는 DB 확인을 그대로 사용:**

`scripts/demo.sh`는 실행 시 자동으로 MySQL에서 메트릭을 조회합니다.
자격증명은 `web-secret`에서 안전하게 읽어오며, 별도의 수동 DB 접근이 필요 없습니다.

```bash
# demo.sh 재실행 시 동일한 DB 확인이 자동 수행됩니다
bash scripts/demo.sh
```

<details>
<summary><strong>Optional(고급): 수동 DB 쿼리</strong></summary>

자격증명을 환경변수로 설정한 뒤, `demo.sh`와 동일한 안전 패턴(`MYSQL_PWD` 환경변수 전달)으로 쿼리합니다.
비밀번호가 커맨드라인이나 프로세스 목록에 노출되지 않습니다.

```bash
NAMESPACE=stock-backtest
DB_NAME=stock_backtest

MYSQL_POD=$(kubectl get pods -n $NAMESPACE -l app=mysql \
  --field-selector=status.phase=Running \
  -o jsonpath='{.items[0].metadata.name}')

kubectl exec -n $NAMESPACE $MYSQL_POD -- \
  sh -c 'MYSQL_PWD="$1" mysql -u"$2" "$3" -e "SELECT run_id, status, started_at, completed_at FROM backtest_results WHERE run_id='"'"'$4'"'"'"' \
  _ "$DB_PASSWORD" "$DB_USER" "$DB_NAME" "$RUN_ID"
```

> `DB_USER`와 `DB_PASSWORD`는 사전에 환경변수로 설정하세요.
> `demo.sh`는 `web-secret`에서 자동으로 읽지만, 수동 실행 시에는 직접 설정이 필요합니다.

응답 필드의 상세 스키마는 [[API-Endpoints & Schemas]]를 참고하세요.

</details>

동일한 `run_id`가 Web 로그, Worker 로그, MySQL 레코드에서
모두 확인되면 **Rule 8 end-to-end 관측성이 검증**된 것입니다.

---

## 6. Result

| 검증 항목 | 결과 |
|---|---|
| K8s Job으로 백테스트 실행 | SUCCEEDED |
| MySQL에 결과 persist | metrics_json, equity_curve_json, trades_json 확인 |
| 상태 머신 준수 | PENDING → RUNNING → SUCCEEDED (timestamp 순서 정합) |
| run_id 전 구간 추적 | Web log, Worker log, DB record에서 동일 run_id 확인 |

**[[Rule 8|Rulebook]] Observability 요구사항이 end-to-end로 충족됨을 확인합니다.**

---

## See Also

- [[Execution Lifecycle]] — 상태 머신, Job 규격, Failure 분류
- [[Runbook-Troubleshooting]] — run_id 기반 장애 추적, 시나리오별 대응
- [[Rule 8|Rulebook]] (Observability), [[Rule 1|Rulebook]] (엔진 불변)
- [[Reproducibility]] — 재현성 식별자, 데이터 공급 전략
- [[ERD-Data Model]] — `backtest_results` 테이블 스키마
- [[API-Endpoints & Schemas]] — Endpoint 목록, Request/Response 스키마
