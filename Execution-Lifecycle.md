# 실행 라이프사이클 (Execution Lifecycle)

이 문서는 백테스트 실행의 **상태 머신**, **K8s Job 규격**, **생명주기 정책**을 정의한다.

- 설계 원칙 요약 → [[Design Principles]]
- 장애 대응 절차 → [[Runbook-Troubleshooting]]

---

## 1. Run State Machine

상태 전이는 단방향(forward-only)이다. 이전 상태로 되돌릴 수 없다.

```
PENDING ──→ RUNNING ──→ SUCCEEDED
   │                └──→ FAILED
   └────────────────────→ FAILED
```

| State | Set By | Trigger | Timestamp |
|---|---|---|---|
| `PENDING` | Web | `run_id` 발급, DB INSERT 완료 | `created_at` |
| `RUNNING` | Worker | Worker 프로세스 시작, 엔진 실행 개시 | `started_at` |
| `SUCCEEDED` | Worker | 엔진 완료, 결과 MySQL 저장 완료 | `completed_at` |
| `FAILED` | Worker 또는 Web | 아래 Failure 분류 참조 | `completed_at` |

**Invariants:**
- 모든 timestamp는 **UTC** (ISO 8601: `YYYY-MM-DDTHH:MM:SS+00:00`)
- `FAILED` 상태에서는 반드시 `error_message` 필드를 채운다
- Web은 K8s Job 생성 **전에** `PENDING` 행을 MySQL에 삽입한다

---

## 2. Failure Classification

| Category | 원인 | 전이 | 담당 | HTTP |
|---|---|---|---|---|
| `user_error` | 잘못된 입력 (unknown rule_type, invalid date range, missing ticker) | `PENDING → FAILED` | Web | 400 |
| `system_error` — Job 생성 실패 | K8s API 오류 (BatchV1Api 호출 실패) | `PENDING → FAILED` | Web | 500 |
| `system_error` — 런타임 실패 | 엔진 크래시, DB timeout, OOM 등 | `RUNNING → FAILED` | Worker | 500 |

- `user_error`는 **Job을 생성하지 않는다** (불필요한 리소스 낭비 방지).
- `system_error`는 Web 또는 Worker가 상황에 따라 `FAILED` 처리한다.
- Worker는 어떤 경우에도 **상태 업데이트 없이 종료하면 안 된다**.

> 오류 응답 스키마 → [[API-Endpoints & Schemas]]

---

## 3. Sequence Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant W as Web (Flask)
    participant DB as MySQL
    participant K as K8s API
    participant J as Worker (Job Pod)

    C->>W: POST /run_backtest
    W->>W: Input validation
    alt user_error
        W->>DB: INSERT (PENDING → FAILED)
        W-->>C: 400 {error_type: user_error}
    else valid input
        W->>DB: INSERT (status=PENDING)
        W->>K: Create Job (worker-<run_id_short>)
        alt Job creation fails
            W->>DB: UPDATE (PENDING → FAILED)
            W-->>C: 500 {error_type: system_error}
        else Job created
            W-->>C: 202 {run_id, status: PENDING}
        end
    end

    J->>DB: UPDATE (status=RUNNING, started_at)
    J->>J: Compute data_hash, execute engine
    alt success
        J->>DB: UPDATE (status=SUCCEEDED, metrics, equity_curve, trades, completed_at)
    else failure
        J->>DB: UPDATE (status=FAILED, error_message, completed_at)
    end

    C->>W: GET /status/<run_id>
    W->>DB: SELECT by run_id
    W-->>C: {status, metrics, charts, ...}
```

---

## 4. K8s Job Specification

Job 규격은 `k8s/worker-job-template.yaml`에 정의된다.

| 항목 | 값 | 근거 |
|---|---|---|
| **Job name** | `worker-<run_id_short>` | run_id 앞 8자로 식별 |
| **Labels** | `app=worker`, `run_id=<uuid>` | 필터링 및 로그 추적 |
| **backoffLimit** | `1` | 백테스트는 멱등하지 않으므로 과도한 재시도 방지 |
| **ttlSecondsAfterFinished** | `86400` | 실패 Job 24시간 보존 (디버깅용) |
| **restartPolicy** | `Never` | 실패 시 재시작 대신 새 Pod 생성 |

### Worker 환경변수 (입력)

Worker는 **환경변수로만** 입력을 받는다 (파일 I/O 금지).

| 변수 | 필수 | 설명 |
|---|---|---|
| `RUN_ID` | Yes | UUID4, 실행 추적 ID |
| `TICKER` | Yes | CSV 파일명 (예: `AAPL.csv`) |
| `RULE_TYPE` | Yes | 전략 로직 식별자 (RSI, MACD, RSI_MACD) |
| `PARAMS_JSON` | Yes | 전략 파라미터 (JSON string) |
| `START_DATE` | Yes | 시작일 (YYYY-MM-DD) |
| `END_DATE` | Yes | 종료일 (YYYY-MM-DD) |
| `INITIAL_CAPITAL` | No | 초기 자본 (default: 100000) |
| `FEE_RATE` | No | 수수료율 (default: 0.001) |
| `SLIPPAGE_BPS` | No | 슬리피지 (default: 0) |
| `POSITION_SIZE` | No | 포지션 크기 (default: 10000) |
| `SIZE_TYPE` | No | value 또는 percent |
| `DIRECTION` | No | longonly 또는 longshort |
| `TIMEFRAME` | No | 1d (default) |
| `IMAGE_TAG` | No | 실행 중인 Docker 이미지 태그 (없으면 dev로 폴백) |

### Worker 출력 (DB에 저장)

Worker는 실행 결과와 함께 아래 **재현성(Reproducibility) 필드**를 `backtest_results` 행에 기록한다.

> 원칙: 재현성 식별자는 “어떤 입력 + 어떤 엔진/이미지”로 실행됐는지 **감사(Audit)** 가능해야 하므로, 결과 row에 함께 저장한다.

| 필드 | 설명 | 저장/산출 규칙 |
|---|---|---|
| `data_hash` | 입력 OHLCV CSV의 SHA-256 해시 | **엔진 실행 전에** `data/<TICKER>.csv`(또는 `data/<TICKER>` 파일) 내용을 읽어 SHA-256 계산 후 저장 |
| `image_tag` | 현재 실행 중인 Docker 이미지 태그 | 기본은 환경변수 `IMAGE_TAG` 값을 저장 (없으면 로컬/dev 폴백 허용) |
| `engine_version` | 엔진 코드 버전(감사용) | **별도 컬럼 아님** — `image_tag` 값과 동일. ERD에서는 `image_tag` 컬럼 하나로 통합 저장. engine.py가 불변([[Rule 1|Rulebook]])이므로 image_tag = engine_version. |

✅ 권장 환경변수 표준:
- `IMAGE_TAG`: `ghcr.io/<org>/<repo>:<git-sha-short>` 또는 `<git-sha-short>`
- (선택) `ENGINE_VERSION`: 별도로 주입하지 않으면 `IMAGE_TAG`로 동일 처리

---

## 5. Job Lifecycle Policy

### Success Path
1. Worker가 `SUCCEEDED` 상태를 DB에 기록
2. Web이 `/status/<run_id>` 응답 시 MySQL에서 결과 확인
3. Web이 `BatchV1Api.delete_namespaced_job`으로 **Job 즉시 삭제**
4. MySQL 행은 영구 보존 (감사/재현용)

### Failure Path
1. Worker가 `FAILED` 상태와 `error_message`를 DB에 기록
2. Job은 **24시간 보존** (`ttlSecondsAfterFinished: 86400`)
3. 운영자는 `kubectl logs`로 장애 원인 분석
4. TTL Controller가 24시간 후 자동 정리
5. MySQL 행은 영구 보존

```
Timeline:
  ┌─ Web INSERT PENDING ─→ Job Created ─→ Worker RUNNING ─→ SUCCEEDED ─→ Web deletes Job (즉시)
  │                                                       └─→ FAILED ─→ 24h 보존 → TTL 정리
  └─ MySQL row: 영구 보존 (Job 삭제와 무관)
```

**핵심:** K8s Job 객체의 수명과 MySQL 감사 이력은 **완전히 독립적**이다.
Job이 삭제되어도 run_id로 전체 실행 이력을 조회할 수 있다.

---

## 6. Logging Contract

- 모든 로그는 **stdout/stderr**로 출력 (파일 로깅 금지)
- 모든 로그 라인에 `[run_id=<RUN_ID>]` 포함
- Web과 Worker 모두 동일한 형식을 따른다

```python
logger.info(f"[run_id={run_id}] Backtest started: ticker={ticker}, rule={rule_type}")
logger.info(f"[run_id={run_id}] Backtest completed: return={total_return_pct:.2f}%")
```

> run_id 기반 장애 추적 절차 → [[Runbook-Troubleshooting]]

---

## See Also

- [[Design Principles]] — run_id 추적 (Principle 4), 오류 분리 (Principle 8)
- [[API-Endpoints & Schemas]] — 응답 스키마 및 오류 형식
- [[Runbook-Troubleshooting]] — 시나리오별 장애 대응 (orphaned PENDING 포함)
- [[App Architecture]] — Web↔Worker 책임 경계, JobLauncher
- [[Glossary]] — PENDING/RUNNING/SUCCEEDED/FAILED, user_error/system_error

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[App Architecture]] | [[Home]] | [[ERD-Data Model]] |
