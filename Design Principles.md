# 설계 원칙 (Design Principles)

[[Rulebook]]의 10개 Strict Rules를 **"왜 이 규칙이 필요한가"** 관점에서 8가지 원칙으로 재구성한 것이다.
모든 설계 결정과 구현은 아래 원칙을 따르며, 위반 시 운영 장애 또는 재현성 파괴를 초래한다.

> **Scope:** 이 문서는 8개의 **아키텍처 수준 원칙**을 다룬다.
> 구현 수준 규칙(Matplotlib Agg 백엔드, 환경변수/Secret 관리, DB Session Safety, Immutable Image Tags)은
> [[Rule 5|Rulebook]], [[Rule 7|Rulebook]], [[Rule 9|Rulebook]], [[Rule 10|Rulebook]]을 참조할 것.

> 원칙의 근거와 대안 비교는 [[ADR-Design Decisions]]에서 확인할 수 있다.

---

## 1. Engine Immutability (엔진 불변성)

| 항목 | 내용 |
|---|---|
| **What** | `backtest/engine.py`와 핵심 백테스트 로직은 **절대 수정 금지**. 새로운 기능은 Wrapper/Adapter 패턴으로 해결한다. |
| **Why** | 검증 완료된 레거시 엔진의 신뢰성을 보존한다. 엔진 수정은 재현성을 파괴하고, 전체 테스트 스위트를 무효화한다. |
| **Trade-off** | 엔진 내부 루프 접근이 필요한 기능(예: 실행 중 peak equity 추적)은 구현 불가. 이런 제약은 README에 문서화한다. |

> Adapter Layer의 허용/금지 범위 → [[App Architecture]]

---

## 2. Additive-only API Contract (추가 전용 API 계약)

| 항목 | 내용 |
|---|---|
| **What** | Web↔Worker 간 JSON Schema는 한번 정의되면 **동결**. 기존 필드 삭제/이름 변경 금지. 새 필드 추가 시 기본값 필수. |
| **Why** | Web과 Worker는 독립 배포된다. 배포 시점 불일치에도 통신이 깨지지 않아야 한다. |
| **Trade-off** | 시간이 지나면 deprecated 필드가 누적되어 API 구조가 비대해질 수 있다. |

> 전체 Request/Response 스키마 → [[API-Endpoints & Schemas]]

---

## 3. Stateless Web (무상태 웹)

| 항목 | 내용 |
|---|---|
| **What** | Flask 서버는 로컬 파일시스템에 **쓰기 금지**. 차트는 메모리에서 Base64로 렌더링. 로그는 stdout/stderr로만 출력(파일 로깅 금지). |
| **Why** | 수평 확장(HPA) 시 Pod 간 상태 공유 문제를 원천 차단한다. 컨테이너 재시작 시 상태 손실이 없다. |
| **Trade-off** | 매 요청마다 차트를 메모리에서 렌더링하므로 CPU/메모리 사용량이 증가한다. |

> Stateless 설계의 ADR → [[ADR-Design Decisions]]

---

## 4. run_id End-to-End Tracing (전 구간 추적)

| 항목 | 내용 |
|---|---|
| **What** | 모든 백테스트 실행에 `run_id` (UUID4)를 부여하고, **모든 로그 라인**에 `[run_id=<RUN_ID>]`를 포함한다. Web, Worker, DB 전 구간에서 추적 가능해야 한다. |
| **Why** | K8s 환경에서 분산된 Pod 로그를 단일 요청 단위로 연결하려면 공통 식별자가 필수다. |
| **Trade-off** | 로그 볼륨이 증가하지만, 장애 원인 분석(triage) 시간을 극적으로 단축한다. |

- run_id 기반 장애 추적 절차 → [[Runbook-Troubleshooting]]
- Prometheus 메트릭 & Grafana 대시보드 → [[Observability]]

---

## 5. MySQL as Source of Truth (MySQL = 단일 진실 공급원)

| 항목 | 내용 |
|---|---|
| **What** | 모든 백테스트 결과는 MySQL에 저장된다. Web과 Worker는 MySQL을 통해서만 결과를 교환한다. SQLite는 **로컬 개발 전용**. |
| **Why** | K8s Job은 ephemeral하다. Job이 삭제되어도 결과가 영구 보존되어야 하므로 외부 DB가 필수다. |
| **Trade-off** | MySQL StatefulSet 운영 복잡도가 추가된다. PVC 관리, 백업 전략이 필요하다. |

> 데이터 모델 및 저장 경계 → [[ERD-Data Model]], [[Reproducibility]]

---

## 6. GitOps (선언형 배포)

| 항목 | 내용 |
|---|---|
| **What** | `k8s/` 디렉터리가 클러스터 상태의 단일 진실 공급원. Argo CD가 main 브랜치를 감시하며 drift 발생 시 자동 복구. 롤백은 git revert로 수행. |
| **Why** | 모든 인프라 변경이 Git 이력에 남으므로 감사(audit)와 롤백이 용이하다. 수동 `kubectl apply`를 제거하여 human error를 방지한다. |
| **Trade-off** | 초기 CI/CD 파이프라인 구축 비용과 Argo CD 운영 복잡도가 추가된다. |

> CI/CD 파이프라인 상세 → [[CI_CD_GitOps]]

---

## 7. Web↔Worker Responsibility Boundary (책임 경계)

| 항목 | 내용 |
|---|---|
| **What** | Web은 검증/발급/조회만, Worker는 실행/저장만 담당한다. 두 컴포넌트는 MySQL과 K8s API를 통해서만 상호작용한다. |
| **Why** | 관심사 분리(SoC)를 통해 각 컴포넌트를 독립적으로 스케일링하고 배포할 수 있다. |
| **Trade-off** | 동기식 대비 시스템 복잡도가 증가한다. 상태 폴링(`/status/<run_id>`)이 필요하다. |

> 상태 머신 및 실행 흐름 → [[Execution Lifecycle]]

---

## 8. Error Type Separation (오류 유형 분리)

| 항목 | 내용 |
|---|---|
| **What** | `user_error` (잘못된 입력) → HTTP 400, Job 생성 안 함. `system_error` (런타임 장애) → HTTP 500, Worker 또는 Web에서 FAILED 처리. |
| **Why** | 사용자가 수정 가능한 오류와 운영자가 조치해야 할 오류를 명확히 구분하여, 불필요한 Job 생성을 방지하고 triage를 빠르게 한다. |
| **Trade-off** | 경계가 모호한 오류(예: 데이터 파일 누락)의 분류 기준을 사전에 합의해야 한다. |

> 오류 처리 상세 → [[Execution Lifecycle]], [[API-Endpoints & Schemas]]

---

## See Also

- [[ADR-Design Decisions]] — 각 원칙에 대한 대안 비교 및 의사결정 기록
- [[Scope & Non-Goals]] — 의도적 제외 항목과 trade-off
- [[Security Model]] — 보안 관련 설계 결정 통합
- [[Glossary]] — 용어 정의

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[Home]] | [[Home]] | [[ADR-Design Decisions]] |
