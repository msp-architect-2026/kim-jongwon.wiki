# 재현성 (Reproducibility)

이 문서는 백테스트 결과의 **재현성 보장 체계**를 정의한다.
동일한 입력이 주어지면 반드시 동일한 출력이 생성되어야 한다.

- 설계 원칙 → [[Design Principles]]
- 이미지 태그 불변 전략 → [[CI_CD_GitOps]]

---

## 1. Reproducibility Identifiers (재현성 식별자)

동일한 4개 식별자가 주어지면 엔진은 **동일한 결과**(equity_curve, trades, metrics)를 생성해야 한다.

| Identifier | Source | 저장 위치 | 역할 |
|---|---|---|---|
| `data_hash` | 입력 OHLCV CSV 내용의 SHA-256 | `backtest_results.data_hash` | 동일한 시장 데이터 보장 |
| `rule_type` + `params` | API 요청 payload에서 그대로 보존 | `backtest_results.rule_type`, `params_json` | 동일한 전략 로직/파라미터 보장 |
| `engine_version` | Git commit SHA | `backtest_results` (image_tag으로 대체 가능) | 동일한 엔진 코드 보장 |
| `image_tag` | Docker 이미지 태그 (`:<git-sha-short>`) | 배포 이력 | 동일한 런타임 환경 보장 |

**Invariants:**
- `rule_type` + `params`는 **수신한 그대로 저장** (후처리 정규화 금지)
- `data_hash`는 Worker가 **엔진 실행 전에** 계산하여 결과와 함께 저장
- `engine.py`는 불변([[Rule 1|Rulebook]])이므로 `engine_version` = `image_tag`로 충분

---

## 2. Data Supply Strategy (데이터 공급 전략)

| 항목 | 결정 |
|---|---|
| **방식** | `data/` 디렉터리를 Docker 이미지에 **COPY** (빌드 시 포함) |
| **사용 모드** | 런타임에 **read-only**로 사용 |
| **`.dockerignore`** | `data/`를 제외하지 않음 (이미지에 포함되어야 함) |

**Why:**
- 이미지 태그가 불변([[Rule 10|Rulebook]])이므로, 동일 태그 = 동일 데이터 = 재현성 보장
- 외부 데이터 소스(S3, NFS 등)에 대한 네트워크 의존성 제거
- MVP 수준의 데이터셋 크기에서는 이미지 크기 증가가 무시 가능

**Trade-off:**
- 데이터셋이 커지면 이미지 크기가 증가하여 pull 시간이 늘어남
- 데이터 업데이트 시 이미지 재빌드가 필요

---

## 3. Persistence Boundaries (저장 경계)

MySQL은 모든 백테스트 결과의 **단일 진실 공급원**이다.
저장 범위를 명확히 구분하여 DB를 lean하게 유지한다.

### MUST Persist (반드시 저장)

Canonical data — 다른 데이터로부터 유도할 수 없는 원본 데이터.

| Column | Type | 설명 |
|---|---|---|
| `run_id` | CHAR(36) | PK, UUID4 |
| `ticker` | VARCHAR(10) | 종목 코드 |
| `rule_type` | VARCHAR(50) | 전략 식별자 |
| `rule_id` | VARCHAR(100) | 헬퍼 slug (nullable) |
| `params_json` | JSON | 전략 파라미터 스냅샷 |
| `status` | ENUM | PENDING / RUNNING / SUCCEEDED / FAILED |
| `error_message` | TEXT | 실패 시 오류 메시지 |
| `metrics_json` | JSON | KPI 요약 |
| `equity_curve_json` | JSON | 자산 곡선 시계열 (canonical) |
| `trades_json` | JSON | 거래 내역 (canonical) |
| `data_hash` | VARCHAR(64) | 입력 CSV의 SHA-256 해시 (재현성 식별자) |
| `image_tag` | VARCHAR(20) | Docker 이미지 태그 = engine_version (재현성 식별자) |
| `start_date` | DATE | 백테스트 시작일 |
| `end_date` | DATE | 백테스트 종료일 |
| `created_at` | DATETIME | UTC, Web이 설정 |
| `started_at` | DATETIME | UTC, Worker가 설정 (nullable) |
| `completed_at` | DATETIME | UTC, Worker가 설정 (nullable) |

### SHOULD Persist (성능 최적화용)

| Column | 이유 |
|---|---|
| `chart_base64` | 레거시 호환성. Primary equity curve 차트 캐시. |

### MUST NOT Persist (유도 가능 — 저장 금지)

이 데이터는 canonical data로부터 **Adapter Layer에서 항상 재계산** 가능하다.

| 데이터 | 유도 원본 |
|---|---|
| `drawdown_curve` | `equity_curve_json` → Adapter |
| `portfolio_orders_base64` | `equity_curve_json` + `trades_json` + price data → Adapter |
| `trade_pnl_base64` | `trades_json` → Adapter |
| `cumulative_return_base64` | `equity_curve_json` → Adapter |
| `portfolio_curve` | `equity_curve_json` + `trades_json` → Adapter |

**Rationale:**
Canonical data(equity_curve, trades)와 summary metrics만 저장하면,
모든 파생 시각화와 곡선을 결정론적으로 재생성할 수 있다.
이는 Adapter 패턴([[Rule 1|Rulebook]])과 일관된다.

- 전체 ERD → [[ERD-Data Model]]
- Adapter Layer 설명 → [[App Architecture]]

---

## 4. Audit Trail Independence (감사 이력 독립성)

감사 이력은 K8s Job 객체의 수명과 **완전히 독립적**이다.

- 성공한 Job → Web이 즉시 삭제
- 실패한 Job → 24시간 보존 후 TTL 정리
- **두 경우 모두** MySQL 행은 영구 보존

따라서 Job이 삭제된 후에도 `run_id`로 전체 실행 이력(파라미터, 결과, 오류 메시지, timestamps)을 조회할 수 있다.

> Job lifecycle policy 상세 → [[Execution Lifecycle]]

---

## 5. Verification Playbook (재현성 검증 절차)

동일 입력에 대해 동일 출력이 생성되는지 **실제로 확인**하는 절차.

### 전제 조건 (Preconditions)

아래 4가지가 두 실행 간 동일해야 재현성 비교가 유효하다.

| 조건 | 확인 방법 |
|---|---|
| 동일 Docker 이미지 태그 | 두 실행의 `image_tag` 값 비교 |
| 동일 데이터 파일 | `sha256sum data/<TICKER>.csv` 값 비교 |
| 동일 파라미터 | `rule_type` + `params_json` + `start_date` + `end_date` 일치 확인 |
| 동일 거래 설정 | `initial_capital`, `fee_rate`, `position_size`, `size_type`, `direction` 일치 확인 |

### Step 1: 입력 데이터 해시 확인

```bash
# Worker 컨테이너 내부 또는 로컬에서 실행
sha256sum data/AAPL.csv
# 출력 예: e3b0c44298fc1c149afb...  data/AAPL.csv
```

이 값이 DB의 `data_hash` 컬럼과 일치해야 한다.

### Step 2: 동일 입력으로 2회 백테스트 실행

**방법 A — UI 사용:**
1. Dashboard에서 동일한 파라미터로 2회 실행
2. 각각의 `run_id`를 기록

**방법 B — curl 사용:**
```bash
# 1회차
curl -X POST http://<web-service>/run_backtest \
  -H 'Content-Type: application/json' \
  -d '{"ticker":"AAPL.csv","rule_type":"RSI","params":{"period":14,"oversold":30,"overbought":70},"start_date":"2020-01-01","end_date":"2024-01-01"}'
# → run_id_1 기록

# 2회차 (동일 payload)
curl -X POST http://<web-service>/run_backtest \
  -H 'Content-Type: application/json' \
  -d '{"ticker":"AAPL.csv","rule_type":"RSI","params":{"period":14,"oversold":30,"overbought":70},"start_date":"2020-01-01","end_date":"2024-01-01"}'
# → run_id_2 기록
```

### Step 3: 결과 비교

두 실행이 모두 `SUCCEEDED`가 된 후 비교한다.

```bash
# 각 run의 결과 조회
curl http://<web-service>/status/<run_id_1> > result_1.json
curl http://<web-service>/status/<run_id_2> > result_2.json
```

**비교 항목:**

| 필드 | 비교 기준 | 비고 |
|---|---|---|
| `data_hash` | **완전 일치** (문자열) | 다르면 입력 데이터가 다른 것 |
| `metrics_json` | **완전 일치** (JSON equality) | 동일 엔진 + 동일 입력이면 동일 결과 |
| `equity_curve_json` | **완전 일치** (JSON equality) | canonical time-series |
| `trades_json` | **완전 일치** (JSON equality) | 거래 내역 |

```sql
-- DB에서 직접 비교 (MySQL)
SELECT a.metrics_json = b.metrics_json AS metrics_match,
       a.equity_curve_json = b.equity_curve_json AS equity_match,
       a.trades_json = b.trades_json AS trades_match,
       a.data_hash = b.data_hash AS hash_match
FROM backtest_results a, backtest_results b
WHERE a.run_id = '<run_id_1>' AND b.run_id = '<run_id_2>';
```

### Pass/Fail 기준

| 결과 | 판정 |
|---|---|
| 4개 필드 모두 일치 | **PASS** — 재현성 보장 확인 |
| `data_hash` 불일치 | **FAIL** — 입력 데이터 변경됨 (아래 edge case 참조) |
| `data_hash` 일치, 나머지 불일치 | **FAIL** — 엔진 비결정성 또는 이미지 태그 불일치 |

### Known Limitations / Edge Cases

| 케이스 | 원인 | 대응 |
|---|---|---|
| CRLF vs LF | Windows/Linux 간 line ending 차이로 `data_hash`가 달라짐 | Git `core.autocrlf` 설정 통일, 또는 해시 계산 전 줄바꿈 정규화 |
| Floating-point 차이 | 이론상 동일 바이너리 + 동일 입력이면 발생하지 않음 | 만약 발생 시 이미지 태그(런타임 환경) 불일치 의심 |
| Timezone 차이 | 모든 timestamp는 UTC (ISO 8601) | `created_at`/`started_at`/`completed_at`는 실행 시점이므로 비교 대상이 아님 |

---

## See Also

- [[Execution Lifecycle]] — 상태 머신 및 실행 흐름
- [[Runbook-Troubleshooting]] — 장애 추적 절차
- [[Glossary]] — data_hash, image_tag 등 용어 정의
- [[ERD-Data Model]] — 저장 컬럼 스키마

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[ERD-Data Model]] | [[Home]] | [[CI_CD_GitOps]] |
