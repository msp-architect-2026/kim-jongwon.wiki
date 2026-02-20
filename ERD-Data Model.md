# ERD - Data Model

```mermaid
erDiagram
    BACKTEST_RESULTS {
        UUID run_id PK "Execution Trace ID"
        ENUM status "PENDING/RUNNING/SUCCEEDED/FAILED"
        JSON params_json "Execution parameters"
        JSON metrics_json "Result metrics"
        JSON equity_curve_json "Equity curve series"
        JSON trades_json "Trades list"
        DATETIME created_at "Created at (UTC)"
        DATETIME started_at "Started at (UTC)"
        DATETIME completed_at "Completed at (UTC)"
        TEXT error_message "Error message when FAILED"
    }
```
---

## Core Table: backtest_results

| Column | Type | Description |
|--------|------|------------|
| run_id | UUID (PK) | 실행 추적 ID |
| status | ENUM | 상태 |
| params_json | JSON | 실행 파라미터 |
| metrics_json | JSON | 결과 지표 |
| equity_curve_json | JSON | 자산 곡선 |
| trades_json | JSON | 거래 내역 |
| created_at | UTC | 생성 시간 |
| completed_at | UTC | 종료 시간 |

---

## Design Trade-off

왜 JSON 컬럼을 사용했는가?

- Backtest는 append-only batch workload
- 조회 패턴은 run_id 단건 조회 중심
- join 최소화 → write 성능 단순화
- 복잡한 정규화보다 실행 단위 저장이 적합

---

## Index Strategy

- PK(run_id)
- status index (운영 모니터링용)