# ERD & 데이터 모델 (ERD Data Model)

```mermaid
erDiagram
    BACKTEST_RESULTS {
        CHAR_36 run_id PK "UUID4 — Execution Trace ID"
        VARCHAR_10 ticker "Stock symbol"
        VARCHAR_50 rule_type "Strategy identifier"
        VARCHAR_100 rule_id "Helper slug (nullable)"
        JSON params_json "Strategy parameters (frozen snapshot)"
        ENUM status "PENDING / RUNNING / SUCCEEDED / FAILED"
        TEXT error_message "Error message when FAILED"
        JSON metrics_json "Result KPIs"
        JSON equity_curve_json "Equity time-series (canonical)"
        JSON trades_json "Trade list (canonical)"
        VARCHAR_64 data_hash "SHA-256 of input CSV (reproducibility)"
        VARCHAR_20 image_tag "Docker image tag = engine_version"
        DATE start_date "Backtest start date"
        DATE end_date "Backtest end date"
        TEXT chart_base64 "Legacy equity chart cache (SHOULD)"
        DATETIME created_at "UTC — set by Web"
        DATETIME started_at "UTC — set by Worker (nullable)"
        DATETIME completed_at "UTC — set by Worker (nullable)"
    }
```

---

## Core Table: `backtest_results`

| Column | Type | 설명 |
|---|---|---|
| `run_id` | CHAR(36) PK | 실행 추적 ID (UUID4) |
| `ticker` | VARCHAR(10) | 종목 코드 |
| `rule_type` | VARCHAR(50) | 전략 식별자 (RSI, MACD, RSI_MACD) |
| `rule_id` | VARCHAR(100) | 헬퍼 slug (nullable, 실행 로직에 영향 없음) |
| `params_json` | JSON | 전략 파라미터 스냅샷 (수신 그대로 저장) |
| `status` | ENUM | PENDING / RUNNING / SUCCEEDED / FAILED |
| `error_message` | TEXT | 실패 시 오류 메시지 (성공 시 NULL) |
| `metrics_json` | JSON | 결과 KPI (total_return, sharpe, max_drawdown 등) |
| `equity_curve_json` | JSON | 자산 곡선 시계열 (canonical) |
| `trades_json` | JSON | 거래 내역 (canonical) |
| `data_hash` | VARCHAR(64) | 입력 CSV의 SHA-256 해시 (재현성 식별자) |
| `image_tag` | VARCHAR(20) | Docker 이미지 태그 = engine_version (재현성 식별자) |
| `start_date` | DATE | 백테스트 시작일 |
| `end_date` | DATE | 백테스트 종료일 |
| `chart_base64` | TEXT | 레거시 equity chart 캐시 (SHOULD persist) |
| `created_at` | DATETIME | UTC, Web이 설정 |
| `started_at` | DATETIME | UTC, Worker가 설정 (nullable) |
| `completed_at` | DATETIME | UTC, Worker가 설정 (nullable) |

---

## Persistence Boundaries

이 테이블의 저장 범위는 **MUST / SHOULD / MUST NOT** 3단계로 구분된다.
상세 정의 및 근거는 [[Reproducibility]]에서 확인할 수 있다.

- **MUST persist:** run_id, ticker, rule_type, params_json, status, error_message, metrics_json, equity_curve_json, trades_json, data_hash, image_tag, start_date, end_date, timestamps
- **SHOULD persist:** chart_base64 (레거시 호환/성능 최적화)
- **MUST NOT persist:** drawdown_curve, portfolio charts 등 파생 데이터 (Adapter에서 on-demand 생성)

> 전체 저장 경계 및 재현성 식별자 → [[Reproducibility]]

---

## Design Trade-off: Why JSON Columns?

- Backtest는 **append-only batch workload** — 대부분 INSERT 후 run_id 단건 SELECT
- Join 최소화 → write 성능 단순화
- 복잡한 정규화보다 실행 단위 저장이 패턴에 적합
- Trade-off: 복잡한 집계 쿼리(조건부 필터링 등)에는 부적합

> ADR-002에서 대안 비교 → [[ADR-Design Decisions]]

---

## Index Strategy

| Index | 대상 | 용도 |
|---|---|---|
| PK | `run_id` | 단건 조회 (primary access pattern) |
| Secondary | `status` | 운영 모니터링 (PENDING/RUNNING 조회) |

---

## See Also

- [[Reproducibility]] — 저장 경계 (MUST/SHOULD/MUST NOT) 및 재현성 식별자
- [[API-Endpoints & Schemas]] — Status Response에서 반환되는 필드
- [[ADR-Design Decisions]] — ADR-002 (Why JSON Columns)
- [[Glossary]] — canonical data, derived data 등 용어 정의

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[Execution-Lifecycle]] | [[Home]] | [[Reproducibility]] |
