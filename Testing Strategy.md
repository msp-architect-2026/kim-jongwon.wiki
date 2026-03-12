# 테스트 전략 (Testing Strategy)

이 문서는 프로젝트의 테스트 전략, 범위, 실행 방법을 정의한다.

- 설계 원칙 → [[Design Principles]]
- CI 파이프라인 → [[CI_CD_GitOps]]

---

## 1. 테스트 목표

| 목표 | 설명 |
|---|---|
| **API Contract 안전성** | Additive-only 정책([[Rule 2|Rulebook]]) 준수 확인 — 기존 필드 미삭제, 응답 스키마 유지 |
| **Adapter 정확성** | 엔진 출력 → 파생 데이터(drawdown, metrics, charts) 변환 로직 검증 |
| **재현성 invariant** | 동일 입력 → 동일 출력 보장 (엔진 불변성 [[Rule 1|Rulebook]] 전제) |
| **메모리 안전성** | Matplotlib figure leak 방지 (`plt.close(fig)` 호출 확인, [[Rule 5|Rulebook]]) |

---

## 2. Test Pyramid

```
        ┌──────────┐
        │   E2E    │  scripts/demo.sh (Phase 5)
        ├──────────┤
        │ Integr.  │  Flask endpoint 테스트 (app context)
        ├──────────┤
        │   Unit   │  Adapter 함수, schema 검증, metric 계산
        └──────────┘
```

| 계층 | 위치 | 커버리지 | 비고 |
|---|---|---|---|
| **Unit** | `tests/test_day39.py` | Adapter 함수, 스키마 구조, 메트릭 계산, figure leak | 현재 테스트의 대부분 |
| **Integration** | `tests/test_day39.py` | Flask test client 기반 endpoint 테스트 | app context 내에서 실행 |
| **E2E** | `scripts/demo.sh` + [[E2E Demo Verification|E2E-demo-verification]] | 전체 파이프라인: 백테스트 제출 → 상태 폴링 → 결과 확인 | Phase 5 deliverable |
| **Structure** | `test_structure.py` | 프로젝트 디렉터리/파일 구조 검증 | 필수 파일 존재 여부 확인 |

**현재 상태 (as of Phase 3 완료 시점):**
- `tests/test_day39.py`: 83개 테스트 케이스
- `test_structure.py`: 구조 검증 테스트

---

## 3. 실행 방법

### 로컬 실행

```bash
# 프로젝트 루트에서 실행 ([[Rule 3|Rulebook]] — 하위 폴더에서 실행 금지)
pytest tests/ -v

# 구조 테스트 포함
pytest test_structure.py tests/ -v
```

### CI 파이프라인

GitHub Actions에서 `pytest tests/ -v`가 자동 실행된다.
테스트 실패 시 이미지 빌드/push 단계로 진행되지 않는다.

> CI 파이프라인 상세 → [[CI_CD_GitOps]]

---

## 4. 테스트 범위 상세

### Adapter 테스트

| 대상 | 검증 내용 |
|---|---|
| `build_equity_curve` | 엔진 출력 → equity_curve JSON 변환 |
| `derive_drawdown_curve` | equity_curve → drawdown_curve 유도 정확성 |
| `normalize_trades` | 거래 데이터 정규화, ISO8601 timestamp |
| `render_*_chart` | Base64 PNG 생성 + `plt.close(fig)` 호출 확인 |

### Schema 테스트

| 대상 | 검증 내용 |
|---|---|
| Backtest Response | 필수 필드 존재 (`metrics`, `equity_curve`, `trades`) |
| Error Response | `error_type`, `message` 필드 구조 |
| Metrics | 필수 KPI 키 존재 (`total_return_pct`, `sharpe_ratio`, `max_drawdown_pct`, `num_trades`) |

### Flask Endpoint 테스트

| Endpoint | 검증 내용 |
|---|---|
| `POST /run_backtest` | 정상 입력 → 200/202, 잘못된 입력 → 400 |
| `GET /health` | 200 OK |
| `GET/POST/DELETE /api/strategies` | CRUD 동작 |

---

## 5. 명시적 테스트 범위 밖 (Out of Scope)

| 항목 | 이유 |
|---|---|
| `backtest/engine.py` 단위 테스트 | 엔진은 불변([[Rule 1|Rulebook]]). 이미 검증 완료된 레거시 코드. |
| K8s Job 생성/실행 통합 테스트 | 클러스터 의존성. `JOB_LAUNCHER_MODE=local`로 mock 테스트. |
| 부하/성능 테스트 | MVP 범위 초과. |
| 브라우저 UI 테스트 (Selenium 등) | 서버 렌더링 기반이므로 API 테스트로 충분. |
| DB 마이그레이션 테스트 | Alembic 미사용, additive-only 정책. |

---

## See Also

- [[CI_CD_GitOps]] — CI 파이프라인에서의 테스트 실행
- [[App Architecture]] — Adapter Layer 구조
- [[Reproducibility]] — 재현성 검증 playbook
- [[Rule 1|Rulebook]] (엔진 불변), [[Rule 5|Rulebook]] (Matplotlib Agg)
- [[Design Principles]] — 아키텍처 원칙
