# 관측성 (Observability)

이 문서는 플랫폼의 관측성 스택 — 애플리케이션 메트릭, Prometheus 수집, Grafana 대시보드 — 의 구현을 기술한다.

- 관측성 규칙 정의 → [[Rule 8|Rulebook]]
- 아키텍처 원칙 (run_id 추적) → [[Design Principles]]
- 인프라 계층 구조 (Observability Layer) → [[Infra Architecture]]

---

## 1. Observability Overview

이 플랫폼의 관측성은 **두 계층**으로 구성된다.

| 계층 | 구현 | 목적 |
|---|---|---|
| **Structured Logging** | stdout/stderr + `[run_id=<UUID>]` | 요청 단위 전 구간 추적 (Rule 8 필수) |
| **Metrics** | Prometheus + Grafana | 시스템 건강 지표, SLO 모니터링 (Phase 5 optional) |

**Logging**은 마감 필수 요건이며 [[E2E-demo-verification]]에서 검증 완료되었다.
**Metrics**는 Phase 5 NICE-TO-HAVE로 구현되었으며, 이 문서에서 상세히 다룬다.

### Metrics Pipeline 흐름

```
Flask App (web_metrics.py)
  → /metrics endpoint (Prometheus client)
    → ServiceMonitor (k8s/web-servicemonitor.yaml)
      → Prometheus (kube-prometheus-stack)
        → Grafana Dashboard (k8s/grafana-dashboard.json)
```

---

## 2. Observability Architecture

```mermaid
flowchart LR
    WEB["Web Pod<br/>(Flask + Gunicorn)"]
    SM["ServiceMonitor<br/>interval: 15s"]
    PROM["Prometheus"]
    GRAF["Grafana"]
    KUBE["kube-state-metrics<br/>cAdvisor"]

    SM -.->|"configures target"| PROM
    PROM -->|"scrape /metrics"| WEB
    KUBE -->|"cluster metrics"| PROM
    PROM -->|"PromQL"| GRAF
```

| 구성 요소 | 역할 | 매니페스트/파일 |
|---|---|---|
| `web_metrics.py` | 애플리케이션 메트릭 정의 및 Flask 통합 | `web_metrics.py` |
| `/metrics` endpoint | Prometheus 형식 메트릭 노출 | `web_metrics.py:init_metrics()` |
| ServiceMonitor | Prometheus Operator에 scrape 대상 등록 | `k8s/web-servicemonitor.yaml` |
| kube-prometheus-stack | Prometheus + Grafana + kube-state-metrics | Helm chart (클러스터 레벨) |
| Grafana Dashboard | 시각화 대시보드 | `k8s/grafana-dashboard.json` |

**설계 원칙:**
- `/metrics` 엔드포인트는 **클러스터 내부에서만** 접근 가능. Ingress로 노출하지 않는다.
- 모든 메트릭은 **인메모리** — 파일시스템 쓰기 없음 (Rule 4 Stateless 준수).
- Label cardinality bounding: `rule_type`은 `_KNOWN_RULE_TYPES` 집합으로 제한하여 카디널리티 폭발을 방지한다.

---

## 3. Application Metrics

`web_metrics.py`에서 정의하는 5개의 메트릭:

| Metric | Type | Labels | 설명 |
|---|---|---|---|
| `http_requests_total` | Counter | `method`, `endpoint`, `status` | 전체 HTTP 요청 수 |
| `http_request_duration_seconds` | Histogram | `method`, `endpoint` | 요청 처리 시간 (12개 bucket) |
| `backtest_requests_total` | Counter | `rule_type`, `outcome` | 백테스트 제출 수 (`accepted`/`rejected`/`error`) |
| `job_launch_success_total` | Counter | `rule_type` | K8s Job 생성 성공 |
| `job_launch_failure_total` | Counter | `rule_type` | K8s Job 생성 실패 |

### Instrumentation 구조

```python
# web_metrics.py — Flask 통합
def init_metrics(app: Flask) -> None:
    # /metrics 엔드포인트 등록
    @app.route("/metrics")
    def metrics_endpoint():
        return Response(generate_latest(), mimetype=CONTENT_TYPE_LATEST)

    # before_request → 시작 시간 기록
    # after_request → Counter inc, Histogram observe
    # teardown_request → after_request 미실행 시 fallback (status=500 가정)
```

**app.py 통합:**

```python
from web_metrics import (
    BACKTEST_REQUESTS_TOTAL,
    JOB_LAUNCH_FAILURE_TOTAL,
    JOB_LAUNCH_SUCCESS_TOTAL,
    init_metrics,
)

app = Flask(__name__)
init_metrics(app)

# /run_backtest 내부:
BACKTEST_REQUESTS_TOTAL.labels(rule_type=rule_type, outcome="accepted").inc()
JOB_LAUNCH_SUCCESS_TOTAL.labels(rule_type=rule_type).inc()
```

### Label Cardinality Bounding

사용자 입력을 직접 label로 사용하면 카디널리티가 무한히 증가한다.
`sanitize_rule_type()`이 알려진 값(`RSI`, `MACD`, `RSI_MACD`)만 허용하고
나머지는 `"unknown"`으로 정규화한다.

### Endpoint Label 정규화

`request.url_rule.rule` (Flask route template)을 사용하여
`/status/<run_id>` 같은 동적 경로의 고유 UUID가 label에 노출되는 것을 방지한다.

---

## 4. Prometheus Scrape Configuration

### ServiceMonitor (`k8s/web-servicemonitor.yaml`)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: web
  namespace: stock-backtest
  labels:
    app: web
    release: kube-prometheus-stack    # Prometheus Operator selector
spec:
  selector:
    matchLabels:
      app: web                        # web Service 선택
  endpoints:
    - port: http                      # Service port name (80 → 5000)
      path: /metrics
      interval: 15s
```

**연결 경로:**

```
ServiceMonitor (selector: app=web)
  → Service (k8s/web-service.yaml, port name: http, 80 → 5000)
    → Web Pod (:5000/metrics)
```

**`release` label:** kube-prometheus-stack의 기본 Helm release name과 일치해야 한다.
Helm release name이 다르면 이 label을 수정해야 Prometheus Operator가 ServiceMonitor를 발견한다.

### Scrape 확인

```bash
# Prometheus Targets에서 web ServiceMonitor 확인
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090 &
# 브라우저: http://localhost:9090/targets
# 기대: serviceMonitor/stock-backtest/web → status: UP
```

---

## 5. Grafana Dashboard

대시보드 JSON: `k8s/grafana-dashboard.json`

**Dashboard UID:** `platform-observability-overview`

### Dashboard 구조 (4 Rows, 17 Panels)

| Row | 패널 | Type | 설명 |
|---|---|---|---|
| **Web API Health** | HTTP Request Rate | timeseries | method/endpoint별 요청 빈도 (req/s) |
| | 5xx Error Rate | stat | SLO 지표 — 목표 <1% |
| | Request Latency Percentiles | timeseries | p50/p95/p99 응답 시간 |
| | Requests by Status Code | timeseries | 상태 코드별 요청 분포 (stacked) |
| **Backtest Execution Pipeline** | Backtest Submissions | timeseries | outcome별 제출 빈도 (accepted/rejected) |
| | Backtest Acceptance Rate | gauge | 검증 통과율 (목표 ≥90%) |
| | Job Launch Outcomes | timeseries | 성공/실패 launch rate |
| | Job Launch Failure Ratio | stat | 실패 비율 (정상 시 0%) |
| | Submissions by Strategy | barchart | rule_type별 제출 분포 |
| **Job Orchestration Health** | Successful Launches | stat | 최근 5분 성공 횟수 |
| | Failed Launches | stat | 최근 5분 실패 횟수 |
| | Job Launch Success Rate | gauge | SLO 목표 ≥95% |
| | Pod Restart Count | barchart | namespace 내 Pod 재시작 횟수 |
| | Failed / Retained Job Duration | timeseries | 실패 Job의 실행 시간 |
| **Platform Infrastructure Health** | Web Pod CPU Usage | timeseries | Web Pod CPU 사용량 |
| | Web Pod Memory Usage | timeseries | Web Pod 메모리 사용량 |
| | Worker CPU Usage | timeseries | Worker Pod CPU 사용량 |
| | Worker Memory Usage | timeseries | Worker Pod 메모리 사용량 |

### Template Variables

| 변수 | 쿼리 | 용도 |
|---|---|---|
| `$endpoint` | `label_values(http_requests_total, endpoint)` | 엔드포인트별 필터 |
| `$rule_type` | `label_values(backtest_requests_total, rule_type)` | 전략별 필터 |

### Import 절차

```bash
# Grafana port-forward
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80 &

# 브라우저: http://localhost:3000
# 1. Dashboards → Import
# 2. k8s/grafana-dashboard.json 업로드
# 3. Prometheus datasource 선택 → Import
```

---

## 6. Key PromQL Queries

### Dashboard Panel Queries

아래는 Grafana 대시보드 17개 패널의 대표 쿼리이다 (Row별 정리).

**Row 1 — Web API Health:**

| 패널 | 쿼리 |
|---|---|
| HTTP Request Rate | `sum(rate(http_requests_total[5m])) by (method, endpoint)` |
| 5xx Error Rate | `sum(rate(http_requests_total{status=~"5.."}[5m])) / clamp_min(sum(rate(http_requests_total[5m])), 1e-9) * 100` |
| Request Latency Percentiles | `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))` (p50/p95/p99) |
| Requests by Status Code | `sum(rate(http_requests_total[5m])) by (status)` |

**Row 2 — Backtest Execution Pipeline:**

| 패널 | 쿼리 |
|---|---|
| Backtest Submissions | `sum(rate(backtest_requests_total[5m])) by (outcome)` |
| Backtest Acceptance Rate | `sum(rate(backtest_requests_total{outcome="accepted"}[5m])) / clamp_min(sum(rate(backtest_requests_total[5m])), 1e-9) * 100` |
| Job Launch Outcomes | `sum(rate(job_launch_success_total[5m]))` + `sum(rate(job_launch_failure_total[5m]))` |
| Job Launch Failure Ratio | `sum(rate(job_launch_failure_total[5m])) / clamp_min(sum(rate(job_launch_success_total[5m])) + sum(rate(job_launch_failure_total[5m])), 1e-9) * 100` |
| Submissions by Strategy | `sum(rate(backtest_requests_total{outcome="accepted"}[5m])) by (rule_type)` |

**Row 3 — Job Orchestration Health:**

| 패널 | 쿼리 |
|---|---|
| Successful Launches | `round(sum(increase(job_launch_success_total[5m])))` |
| Failed Launches | `round(sum(increase(job_launch_failure_total[5m])))` |
| Job Launch Success Rate | `sum(increase(job_launch_success_total[5m])) / clamp_min(sum(increase(job_launch_success_total[5m])) + sum(increase(job_launch_failure_total[5m])), 1e-9)` |
| Pod Restart Count | `sort_desc(sum(kube_pod_container_status_restarts_total{namespace="stock-backtest"}) by (pod))` |
| Failed / Retained Job Duration | `kube_job_status_completion_time{namespace="stock-backtest"} - kube_job_status_start_time{namespace="stock-backtest"}` |

**Row 4 — Platform Infrastructure Health:**

| 패널 | 쿼리 |
|---|---|
| Web Pod CPU Usage | `sum(rate(container_cpu_usage_seconds_total{namespace="stock-backtest", pod=~"web-.*"}[5m])) by (pod)` |
| Web Pod Memory Usage | `sum(container_memory_working_set_bytes{namespace="stock-backtest", pod=~"web-.*"}) by (pod)` |
| Worker CPU Usage | `sum(rate(container_cpu_usage_seconds_total{namespace="stock-backtest", pod=~"worker-.*"}[5m])) by (pod)` |
| Worker Memory Usage | `sum(container_memory_working_set_bytes{namespace="stock-backtest", pod=~"worker-.*"}) by (pod)` |

### Manual / Ad-hoc Queries

아래 쿼리는 대시보드 패널에 포함되어 있지 않지만, Prometheus UI에서 직접 실행하여 디버깅 및 분석에 활용할 수 있다.

| 쿼리 | 측정 대상 | 용도 |
|---|---|---|
| `sum(rate(http_requests_total[5m])) by (status)` | 전체 상태 코드별 요청 빈도 | 비정상 상태 코드 급증 감지 |
| `http_requests_total{endpoint="/health"}` | /health 엔드포인트 누적 요청 수 | liveness 프로브 동작 확인 |

### `clamp_min` 패턴

분모가 0에 가까울 때 나눗셈 오류를 방지하기 위해 `clamp_min(..., 1e-9)`를 사용한다.
트래픽이 없는 상태에서 `No Traffic` 또는 `No Data`로 표시된다.

---

## 7. Verification Workflow

### Step 1: /metrics 엔드포인트 확인

```bash
# Web Pod에서 직접 확인
kubectl exec -n stock-backtest deploy/web -- \
  curl -s http://localhost:5000/metrics | head -30
```

기대 출력:

```
# HELP http_requests_total Total HTTP requests by method, endpoint, and status code
# TYPE http_requests_total counter
http_requests_total{endpoint="/health",method="GET",status="200"} 42.0
...
# HELP backtest_requests_total Backtest submissions by rule type and outcome
# TYPE backtest_requests_total counter
backtest_requests_total{outcome="accepted",rule_type="RSI"} 3.0
```

[![/metrics endpoint output](images/observability/01_metrics_endpoint.png)](images/observability/01_metrics_endpoint.png)

### Step 2: Prometheus Targets 확인

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090 &
# 브라우저: http://localhost:9090/targets
```

기대: `serviceMonitor/stock-backtest/web` → **UP**

[![Prometheus Targets page](images/observability/02_prometheus_targets.png)](images/observability/02_prometheus_targets.png)

### Step 3: Prometheus Query 실행

```bash
# 브라우저: http://localhost:9090/graph
# 쿼리: rate(http_requests_total[5m])
```

[![Prometheus query execution](images/observability/03_prometheus_query.png)](images/observability/03_prometheus_query.png)

### Step 4: Grafana Dashboard 확인

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80 &
# 브라우저: http://localhost:3000
# Dashboard: Platform Observability Overview
```

[![Grafana dashboard overview](images/observability/04_grafana_dashboard.png)](images/observability/04_grafana_dashboard.png)

[![Grafana job metrics panels](images/observability/05_grafana_job_panels.png)](images/observability/05_grafana_job_panels.png)

---

## 8. Troubleshooting Notes

### Gunicorn Multi-Worker Phantom Reset 문제

**증상:** Grafana에서 `increase()` 기반 패널이 **소수점 값**(예: 1.2, 0.8)이나 **비정상적으로 높은 값**을 표시한다.

**근본 원인:**

Gunicorn이 여러 워커(`-w N`)로 실행될 때 각 워커가 **독립된 Prometheus 레지스트리**를 갖는다.
Prometheus가 `/metrics`를 스크랩하면 로드밸런서가 매번 다른 워커로 요청을 보낸다.

```
Scrape 1 → Worker A: counter=5
Scrape 2 → Worker B: counter=2    ← Prometheus는 5→2를 "reset"으로 해석
Scrape 3 → Worker A: counter=6    ← 2→6을 "increase of 4"로 계산
```

Prometheus는 counter 감소를 "reset"으로 간주하고 보정 로직을 적용하므로,
`increase()` 결과가 **소수점**이 되거나 **실제보다 부풀려진다**.

**해결:**

```dockerfile
# Dockerfile — 단일 워커로 실행
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "1", "app:app"]
```

단일 워커(`-w 1`)로 실행하면 모든 스크랩이 동일한 레지스트리를 읽으므로 phantom reset이 발생하지 않는다.

**대안 (멀티 워커가 필요한 경우):**

`PROMETHEUS_MULTIPROC_DIR` 환경변수를 설정하고 `prometheus_client.MultiProcessCollector`를 사용하면
여러 워커의 메트릭을 파일시스템 기반으로 통합할 수 있다.
그러나 이 방식은 Rule 4 (Stateless, 파일 I/O 금지)와 충돌하므로 현재 MVP에서는 채택하지 않는다.

### 기타 Troubleshooting

| 증상 | 원인 | 해결 |
|---|---|---|
| Prometheus Targets에 web이 없음 | ServiceMonitor의 `release` label 불일치 | `release: kube-prometheus-stack`을 Helm release name에 맞춤 |
| Targets에 web이 있으나 DOWN | Web Pod 미기동 또는 `/metrics` 미등록 | `init_metrics(app)` 호출 확인, Pod Ready 상태 확인 |
| Grafana에서 `No data` | Prometheus에 메트릭 미수집 | Prometheus UI에서 직접 쿼리 실행하여 데이터 존재 확인 |
| Latency panel `No data` | Histogram bucket 미등록 | `http_request_duration_seconds`가 Histogram 타입인지 확인 |

---

## See Also

- [[Design Principles]] — Principle 4: run_id End-to-End Tracing
- [[Infra Architecture]] — Section 2.4: Observability Layer
- [[Execution Lifecycle]] — 상태 머신, Job 생명주기 (메트릭이 추적하는 대상)
- [[Rulebook]] — Rule 8 (Observability), Rule 4 (Stateless)
- [[Runbook-Troubleshooting]] — 증상 기반 장애 대응, SLO 정의
- [[E2E-demo-verification]] — Rule 8 준수 검증 기록
- [[Deployment-and-Setup-Guide]] — 환경 구축 절차

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[CI_CD_GitOps]] | [[Home]] | [[Deployment-and-Setup-Guide]] |
