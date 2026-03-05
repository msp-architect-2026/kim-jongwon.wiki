# 용어집 (Glossary)

Wiki 전반에서 사용되는 핵심 용어 정의.

---

## Identifiers & Keys

| 용어 | 의미 | 사용 위치 | 비고 |
|---|---|---|---|
| `run_id` | 백테스트 실행 추적 ID (UUID4). 모든 로그, DB 행, Job label에 포함. | 전 구간 (Web, Worker, DB, Logs) | PK of `backtest_results` |
| `rule_type` | 전략 로직 식별자 (예: `RSI`, `MACD`, `RSI_MACD`). **실행 로직을 결정**한다. | API request, DB, Worker 환경변수 | `params`와 조합하여 실행 |
| `rule_id` | 추적/로깅용 헬퍼 slug (예: `RSI_14_30_70`). **실행 로직에 영향 없음**. | API request, DB (nullable) | 생략 시 `rule_type` + `params`에서 유도 가능 |
| `params_json` | 전략 파라미터 스냅샷. 수신한 그대로 저장 (후처리 정규화 금지). | DB column | JSON type |

## Reproducibility

| 용어 | 의미 | 사용 위치 | 비고 |
|---|---|---|---|
| `data_hash` | 입력 OHLCV CSV 내용의 SHA-256 해시. Worker가 **엔진 실행 전에** 계산. | DB column (`backtest_results`) | 동일 데이터 = 동일 해시 |
| `image_tag` | Docker 이미지 태그 (`:<git-sha-short>`). 런타임 환경 식별자. | DB column, K8s manifest | [[Rule 10|Rulebook]] — immutable |
| `engine_version` | 엔진 코드 버전. engine.py가 불변([[Rule 1|Rulebook]])이므로 `image_tag`와 동일. | 개념적 — 별도 DB 컬럼 아님 | `image_tag` 컬럼으로 통합 |
| Canonical data | 다른 데이터로부터 유도할 수 없는 원본 데이터. DB에 **반드시** 저장. | `equity_curve_json`, `trades_json`, `metrics_json` | MUST persist |
| Derived data | canonical data로부터 Adapter에서 재계산 가능한 데이터. DB에 **저장 금지**. | `drawdown_curve`, `portfolio_orders_base64` 등 | MUST NOT persist |

## State Machine

| 용어 | 의미 | Set By | 비고 |
|---|---|---|---|
| `PENDING` | run_id 발급됨, Job 생성 대기 중. | Web | `created_at` timestamp |
| `RUNNING` | Worker가 엔진 실행을 시작함. | Worker | `started_at` timestamp |
| `SUCCEEDED` | 엔진 완료, 결과 DB 저장 완료. | Worker | `completed_at` timestamp |
| `FAILED` | 복구 불가 오류 발생. `error_message` 필수. | Web 또는 Worker | `completed_at` timestamp |

상태 전이는 **forward-only** (역방향 전이 금지). 상세 → [[Execution Lifecycle]]

## Error Classification

| 용어 | 의미 | HTTP | 비고 |
|---|---|---|---|
| `user_error` | 사용자가 수정 가능한 입력 오류 (잘못된 rule_type, 날짜 범위 등) | 400 | Job 생성 안 함 |
| `system_error` | 운영자가 조치해야 할 런타임 장애 (DB 다운, OOM, Job 생성 실패) | 500 | Worker 또는 Web에서 FAILED 처리 |

## Architecture Concepts

| 용어 | 의미 | 사용 위치 | 비고 |
|---|---|---|---|
| Adapter Layer | 엔진 출력 → 파생 데이터 생성 계층. 엔진 코드 수정 없이 UI 지표/차트 제공. | `adapters/adapter.py` | [[Rule 1|Rulebook]] 준수 |
| Strategy Preset | 사용자가 저장한 UI 파라미터 조합. 거래 로직을 정의하지 **않는다**. | `models.py` (ORM) | Rule과 혼동 주의 |
| Rule | 거래 로직 구현 (`rules/`). Immutable core의 일부. | `rules/technical_rules.py` 등 | Strategy Preset과 구분 |
| JobLauncher | Web이 백테스트를 실행하는 추상화. Local 모드(subprocess) / K8s 모드(BatchV1Api). | `app.py` | `JOB_LAUNCHER_MODE` 환경변수로 전환 |
| Source of Truth | 단일 진실 공급원. 인프라는 `k8s/` (Git), 데이터는 MySQL. | Git repo, MySQL | GitOps 원칙 |

---

## See Also

- [[Execution Lifecycle]] — 상태 머신 상세
- [[Reproducibility]] — 재현성 식별자 및 저장 경계
- [[App Architecture]] — Adapter Layer, JobLauncher
- [[API-Endpoints & Schemas]] — Request/Response 스키마
