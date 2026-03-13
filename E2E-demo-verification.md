# E2E 데모 검증 (E2E Demo Verification)

## 1. Purpose

이 문서는 백테스팅 플랫폼의 전체 파이프라인을 end-to-end로 실행한 결과를 기록하고,
[[Rule 8|Rulebook]] (Observability) 준수 여부를 실제 `run_id`를 통해 검증합니다.

> Prometheus 메트릭 & Grafana 대시보드 상세 → [[Observability]]

검증 대상 흐름:

```
User Request → Web (PENDING insert) → K8s Job (Worker) → MySQL Persistence → run_id Tracing
```

---

## 2. Environment

- **Kubernetes namespace:** `stock-backtest`
- **Demo script:** `scripts/demo.sh`

> **Info:** `scripts/demo.sh`는 `web-secret`에서 DB 자격증명을 안전하게 읽어와 백테스트를 제출하고 `/status/<run_id>`를 폴링한 뒤 결과/로그 검증을 자동화하는 스크립트입니다.

### 수동 Web 데모 환경

이 프로젝트는 자동화된 `scripts/demo.sh` 검증 방식 외에도 Web UI를 통한 수동 데모 실행 경로를 제공합니다.
데모를 시작하기 전에 아래의 세 개의 터미널을 준비합니다.

**터미널 1 — ingress port-forward**
```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8081:80
```

**터미널 2 — Kubernetes resource monitoring**
```bash
kubectl get pods -n stock-backtest -w
```

**터미널 3 — Web application logs**
```bash
kubectl logs -n stock-backtest -l app=web -f
```

**선택 사항 — 클러스터 뷰어 (권장)**
```bash
k9s -n stock-backtest
```

다음 Ingress URL을 사용하여 Web UI에 접속합니다.

접속 URL: http://stock-backtest.local:8081/

> **주의**
> 위의 Host 기반 URL을 사용하여 애플리케이션에 접속합니다.
> 라이브 데모에서는 `127.0.0.1`을 사용하지 마십시오.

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

## 3. Manual Web Demo Procedure

이 절차는 Web UI에서 백테스트 요청을 실행하면 Kubernetes Job이 생성되고 Worker가 실행된 뒤 결과가 MySQL에 저장되는 전체 흐름을 시연하기 위한 데모입니다.

`scripts/demo.sh` 기반 자동 검증 절차는 변경되지 않았으며, 아래 섹션에서 그대로 문서화되어 있습니다.

전체 실행 흐름은 다음과 같습니다.

```
User submits request from Web UI
→ Web issues run_id
→ Kubernetes Job is created
→ Worker executes backtest engine
→ Results persist to MySQL
→ Observability verified via run_id
```

### Step 1 — 터미널 준비

**터미널 1**

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8081:80
```

![Ingress port-forward](images/demo2/01_port_forward_ingress.png)

**터미널 2**

```bash
kubectl get pods -n stock-backtest -w
```

![Worker lifecycle](images/demo2/02_k8s_worker_lifecycle.png)

**터미널 3**

```bash
kubectl logs -n stock-backtest -l app=web -f
```

**선택 사항 — 클러스터 뷰어**

```bash
k9s -n stock-backtest
```


### Step 2 — Web UI 접속

아래 URL을 브라우저에서 열어 Web UI에 접속합니다.

접속 URL: http://stock-backtest.local:8081/


### Step 3 — Web UI에서 백테스트 실행

**예시 설정**
* 종목: `AAPL.csv`
* 전략: `RSI`
* 파라미터: `period = 14`, `oversold = 30`, `overbought = 70`
* 날짜 범위 예시 `2020-01-01` → `2024-12-31`

"EXECUTE BACKTEST" 버튼을 클릭합니다.


### Step 4 — UI에서 run_id 확인

대시보드에는 run_id의 앞 8자리가 표시됩니다.
예시: `RUN b0ae43a1`
이 값은 전체 UUID의 앞 8자리를 의미합니다.

![Web UI backtest result](images/demo2/03_web_ui_backtest_result.png)

### Step 5 — 전체 run_id 조회

짧은 run_id를 이용해 Web 로그에서 전체 UUID를 찾습니다.

```bash
kubectl logs -n stock-backtest -l app=web --tail=200 | grep b0ae43a1
```
예시 출력:
```text
4eafa4ca-efe4-41a4-a06e-eecb5880527f
```

**환경 변수 설정:**
```bash
RUN_ID=<full-run-id>
RUN_ID_SHORT=${RUN_ID:0:8}
```

![Web logs run_id trace](images/demo2/04_web_logs_run_id_trace.png)

### Step 6 — Kubernetes Job 실행 확인

```bash
kubectl get jobs -n stock-backtest
```
예상되는 Job 이름 패턴: `worker-$RUN_ID_SHORT`

### Step 7 — Worker 로그 확인

```bash
kubectl logs -n stock-backtest job/worker-$RUN_ID_SHORT --tail=200
```

### Step 8 — Web UI 결과 확인

대시보드에는 저장된 결과로부터 계산된 메트릭이 표시됩니다.
표시되는 주요 메트릭:
* Total Return
* Sharpe Ratio
* Max Drawdown
* Number of Trades

### Step 9 — Database 기록 확인
`secret.yaml`에서 설정한 MySQL 사용자 계정을 사용하여
`backtest_results` 테이블에 결과가 저장되었는지 확인합니다.

```bash
# secret.yaml에서 설정한 DB 사용자 정보
export DB_USER="실제유저이름"
export DB_PASSWORD="실제비밀번호"

# MySQL Pod 이름 조회
MYSQL_POD=$(kubectl get pods -n stock-backtest -l app=mysql \
  --field-selector=status.phase=Running \
  -o jsonpath='{.items[0].metadata.name}')

# MySQL 쿼리 실행 (보안 경고 없이 실행)
kubectl exec -n stock-backtest $MYSQL_POD -- \
  env MYSQL_PWD="$DB_PASSWORD" mysql -u "$DB_USER" stock_backtest \
  -e "SELECT run_id, status FROM backtest_results ORDER BY created_at DESC LIMIT 1;"
```

![MySQL result row](images/demo2/05_mysql_result_row.png)

### Step 10 — Rule 8 Observability 확인

Steps 5–9에서 동일한 `run_id`가 Web 로그, Worker 로그, MySQL 레코드에서 확인되었습니다.
이 단계에서는 Prometheus/Grafana를 통해 **메트릭 기반 관측성**까지 검증합니다.

> 스크린샷 및 상세 증거는 [Section 6 — Observability Verification](#6-observability-verification-rule-8)에 기록합니다.

#### 10-1. Prometheus port-forward

```bash
kubectl port-forward svc/kube-prometheus-stack-prometheus 9090:9090 -n monitoring
```

Prometheus UI를 로컬에서 접근할 수 있도록 포트를 연결합니다.

#### 10-2. Prometheus Targets 확인

브라우저에서 http://localhost:9090 을 열고 **Status → Targets** 로 이동합니다.

다음 scrape target이 표시되는지 확인합니다.

| Target | 기대 상태 |
|---|---|
| `serviceMonitor/stock-backtest/web` | **UP** |

UP 상태는 ServiceMonitor 기반 scraping이 정상 동작함을 의미합니다.

#### 10-3. Prometheus 쿼리 검증

**Graph** 탭에서 아래 PromQL 쿼리를 실행합니다. 백테스트 실행 후 값이 증가해야 합니다.

```promql
rate(http_requests_total[5m])
```
```promql
rate(backtest_requests_total[5m])
```
```promql
rate(job_launch_success_total[5m])
```

Prometheus 메트릭은 시스템의 **집계된 실행 동작**을 반영합니다.
`run_id`는 카디널리티 제한으로 인해 메트릭 label로 사용되지 않으며,
개별 요청 추적은 로그와 DB에서 수행합니다.

#### 10-4. Grafana port-forward

```bash
kubectl port-forward svc/kube-prometheus-stack-grafana 3000:80 -n monitoring
```

#### 10-5. Grafana 대시보드 확인

브라우저에서 http://localhost:3000 을 열고 **Platform Observability Overview** 대시보드를 엽니다.

백테스트 실행 후 아래 패널 값이 갱신되는지 확인합니다.

| 패널 | 기대 동작 |
|---|---|
| HTTP Request Rate | 요청 빈도 그래프 증가 |
| Backtest Submissions | `accepted` outcome 증가 |
| Job Launch Outcomes | Success 라인 증가 |
| Successful Launches | 최근 5분 카운트 ≥ 1 |
| Failed Launches | 정상 시 0 |
| Job Launch Success Rate | ≥ 95% (SLO 목표) |

Worker Job 완료 후 약 15–30초 이내에 패널이 반영됩니다 (scrape interval: 15s).

#### 10-6. 최종 Observability 검증 기준

**Rule 8 Observability는 동일한 `run_id`가 다음 전 구간에서 추적 가능할 때 충족됩니다.**

| 채널 | 검증 방법 | 역할 |
|---|---|---|
| Web 로그 | `kubectl logs -l app=web \| grep $RUN_ID` | 요청 수신 → Job 생성 추적 |
| Worker 로그 | `kubectl logs job/worker-$RUN_ID_SHORT` | 엔진 실행 → 결과 저장 추적 |
| MySQL 레코드 | `backtest_results` 테이블 조회 | 상태 전이 + 결과 persist 확인 |
| Prometheus 메트릭 | PromQL 쿼리 실행 | 시스템 수준 실행 동작 검증 |
| Grafana 대시보드 | 패널 값 갱신 확인 | 메트릭 시각화 검증 |

Prometheus/Grafana는 **시스템 동작**을 검증하고,
로그와 DB는 **개별 `run_id` 추적**을 검증합니다.
두 계층이 모두 확인되면 Rule 8 end-to-end 관측성이 충족된 것입니다.

---

## 4. Example Successful Run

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

## 5. State Transition Verification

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

## 6. Observability Verification (Rule 8)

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

## 7. Result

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

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[Runbook-Troubleshooting]] | [[Home]] | [[Home]] |
