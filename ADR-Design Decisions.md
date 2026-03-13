# 아키텍처 의사결정 기록 (ADR - Architecture Decision Records)

이 문서는 주요 설계 의사결정을 기록한다.

> 설계 원칙 요약 → [[Design Principles]]

---

## ADR-001: Why Kubernetes Job Instead of Celery?

### Context
비동기 백테스트 실행을 위한 작업 큐가 필요했다.

### Decision
Celery 대신 Kubernetes Job을 사용하기로 결정했다.

### Alternatives Considered

| 대안 | 장점 | 불채택 이유 |
|---|---|---|
| **Celery + Redis** | 성숙한 생태계, 세밀한 task routing, 재시도 정책 | 별도 브로커(Redis/RabbitMQ) 운영 필요, 인프라 복잡도 증가 |
| **Python subprocess (in-process)** | 구현 단순, 추가 인프라 불필요 | 실행 격리 없음, Web Pod OOM 위험, 수평 확장 불가 |

### Reasons
- 실행 단위 격리 (1 Job = 1 Backtest = 1 Pod)
- TTL 기반 자동 정리 가능 (K8s native)
- 인프라 레벨에서 재시도 정책 관리 (`backoffLimit`)
- 별도 브로커(Redis/RabbitMQ) 불필요

### Trade-offs
- 짧은 작업에 대해 Pod 생성 오버헤드 발생 (~5-10초)
- Queue 기반 세밀한 스케줄링 기능(priority, rate limit)은 제한적

---

## ADR-002: Why JSON Columns in MySQL?

### Context
백테스트 결과(equity_curve, trades, metrics)는 구조가 복잡하고, 실행 단위로 조회된다.

### Decision
정규화 대신 JSON 컬럼으로 저장.

### Alternatives Considered

| 대안 | 장점 | 불채택 이유 |
|---|---|---|
| **정규화 테이블 (trades, equity_points 별도)** | SQL 집계 쿼리 가능, 인덱싱 유연 | 이 프로젝트의 primary access pattern은 `run_id` 단건 조회이다. 정규화된 자식 테이블(equity_points, trades)을 도입하면 스키마 및 쿼리 복잡도가 증가하지만, 단건 조회 중심 워크로드에서는 그에 비례하는 이점을 얻기 어렵다. |
| **파일/오브젝트 스토리지 (S3/NFS)** | 대용량 데이터 저장 용이 | MySQL을 단일 진실 공급원으로 유지하는 설계에 별도 저장 경로가 추가되어, 데이터 일관성 관리와 운영 복잡도가 불필요하게 증가한다. 이 프로젝트 규모에서는 JSON 컬럼으로 충분하다. |

### Reasons
- `run_id` 단건 조회 패턴 (primary access pattern) — 복잡한 JOIN이 불필요
- 단일 테이블에 실행 단위로 저장하여 MySQL = Source of Truth 모델을 단순하게 유지
- Append-only batch workload에 적합
- 스키마 변경 시 additive-only 정책과 호환

### Trade-offs
- 복잡한 집계 쿼리(조건부 필터링, 크로스 실행 비교)에는 부적합
- JSON 내부 필드 인덱싱은 가능하지만, 추가 generated column 설계가 필요하다.

> 데이터 모델 상세 → [[ERD-Data Model]]

---

## ADR-003: Why Stateless Web?

### Context
웹 서버는 여러 인스턴스로 확장 가능해야 하며, K8s 환경에서 Pod이 언제든 재시작될 수 있다.

### Decision
파일 I/O 제거 및 완전 Stateless 구조 채택. 로그도 stdout/stderr 전용.

### Alternatives Considered

| 대안 | 장점 | 불채택 이유 |
|---|---|---|
| **SharedVolume (NFS/EFS) 기반 파일 공유** | 기존 파일 기반 로직 유지 가능 | NFS 운영 복잡도, 동시 쓰기 충돌, 볼륨 장애가 전체 서비스 장애로 전파 |
| **Redis/Memcached 세션 스토어** | 세션 기반 상태 관리 가능 | 백테스트 결과는 세션보다 영구 저장이 적합, 추가 인프라 운영 부담 |

### Reasons
- Horizontal scaling 가능 (HPA)
- 컨테이너 불변성 강화
- 재시작 시 상태 손실 없음
- K8s 네이티브 로그 수집 활용

### Trade-offs
- 차트 Base64 변환 비용 (매 요청 CPU/메모리)
- 대형 차트의 응답 크기 증가

---

## ADR-004: Why Additive-only API Contract?

### Context
Web과 Worker는 독립적으로 배포된다. 배포 시점 불일치 시에도 통신이 깨지면 안 된다.

### Decision
기존 필드 삭제/변경 금지 정책 채택. 새 필드 추가 시 반드시 기본값 제공.

### Alternatives Considered

| 대안 | 장점 | 불채택 이유 |
|---|---|---|
| **API Versioning (v1/v2 경로 분리)** | Breaking change를 명시적으로 관리 가능 | MVP 규모에서 과도한 복잡도, 버전별 유지보수 부담 |
| **Schema Registry (Protobuf/Avro)** | 타입 안전성, 자동 호환성 검증 | 인프라 추가(registry 서버), Python 생태계에서 JSON 대비 개발 속도 저하 |

### Reasons
- Backward compatibility 자동 유지
- 배포 시점 불일치 방지
- 안정적 API evolution
- 구현 단순성 (JSON + 기본값)

### Trade-offs
- 시간이 지나면 deprecated 필드 누적
- API 구조 비대화 가능

> API 스키마 전체 → [[API-Endpoints & Schemas]]

---

## ADR-005: Why Git SHA Immutable Image Tags?

### Context
CI 파이프라인이 빌드한 Docker 이미지를 GHCR에 push할 때, 태그 전략이 배포 추적과 롤백에 직접 영향을 미친다.

### Decision
Git commit SHA (short, 7자리)를 이미지 태그로 사용. `latest` 태그는 production에서 금지. 동일 태그로 이미지 덮어쓰기 금지.

### Alternatives Considered

| 대안 | 장점 | 불채택 이유 |
|---|---|---|
| **`latest` 태그** | 설정 단순, 항상 최신 이미지 자동 사용 | 어떤 코드가 실행 중인지 추적 불가, 롤백 불가, 캐시 문제 |
| **Semantic Versioning (v1.2.3)** | 의미 있는 버전 번호, 릴리스 관리 용이 | MVP에서 수동 버전 관리 오버헤드, 자동화 파이프라인에 부적합 |
| **Timestamp 기반 (20260207-1530)** | 빌드 시점 파악 용이 | 코드와 직접 매핑 불가, git 이력에서 역추적 어려움 |

### Reasons
- 동일 코드 = 동일 이미지 = 동일 태그 (결정론적)
- `git log --oneline`으로 즉시 코드 역추적 가능
- 롤백 시 이전 SHA 태그로 정확한 복원
- GitOps(Argo CD)와 자연스럽게 통합

### Trade-offs
- 태그가 사람이 읽기 어려움 (`3f8a1c2` vs `v2.1.0`)
- 이미지 레지스트리에 태그 수가 빠르게 증가 (정리 정책 필요)

- CI/CD 파이프라인 → [[CI_CD_GitOps]]
- 재현성에서의 image_tag 역할 → [[Reproducibility]]

---

## ADR-006: Why Flask Sync over FastAPI/Async?

### Context
Web 서버 프레임워크를 선택해야 했다. Web은 요청 검증, Job 생성, 상태 폴링만 담당하며, 실제 연산은 K8s Job(Worker)이 수행한다.

### Decision
Flask (sync) + Gunicorn 워커 조합을 채택.

### Alternatives Considered

| 대안 | 장점 | 불채택 이유 |
|---|---|---|
| **FastAPI (async)** | 높은 동시성, 자동 OpenAPI 문서, 타입 검증 | Web은 I/O-bound가 아닌 "제출/폴링" 역할만 수행. async의 복잡도(event loop, await chain)가 이점 대비 과도. K8s Job이 이미 비동기 실행을 제공. |
| **Django** | 강력한 ORM, admin UI, 성숙한 생태계 | MVP 규모에서 과도한 boilerplate, 불필요한 기능(auth, admin, migration) 포함 |

### Reasons
- Web은 orchestrator 역할만 수행 — 요청 검증 → Job 생성 → 상태 폴링
- 실제 비동기 실행은 K8s Job이 담당하므로 Web에서 async가 불필요
- Flask의 단순성이 빠른 개발과 유지보수에 유리
- Gunicorn 워커로 동시성 확보 가능
- Jinja2 템플릿 렌더링과 자연스럽게 통합 (SPA 프레임워크 불필요)

### Trade-offs
- 고동시성 시나리오에서 Gunicorn 워커 수를 늘려야 함 (메모리 증가)
- 자동 API 문서 생성 없음 (Swagger/OpenAPI는 별도 설정 필요)

---

## ADR-007: Why MySQL over PostgreSQL/SQLite (Production)?

### Context
Production 환경의 DB를 선택해야 했다. 로컬 개발에서는 SQLite를 사용하되, K8s 환경에서는 안정적인 RDBMS가 필요하다.

### Decision
Production은 MySQL 8.0 (K8s StatefulSet). 로컬 개발은 SQLite (Strategy preset 전용, `.gitignore` 포함).

### Alternatives Considered

| 대안 | 장점 | 불채택 이유 |
|---|---|---|
| **PostgreSQL** | 고급 JSON 연산(jsonb), 풍부한 인덱싱, 풍부한 확장 생태계 | PostgreSQL은 기술적으로 우수한 선택이지만, 이 프로젝트의 access pattern(`run_id` 단건 조회, append-only)에서는 MySQL 8.0의 JSON type으로 충분하다. 로컬 K8s 환경 + 강의 과제 맥락에서 익숙한 MySQL을 선택하여 의사결정 오버헤드를 줄였다. |
| **SQLite (production)** | 운영 복잡도 제로, 서버리스 | 다중 Pod 동시 쓰기 불가 (file lock), WAL 모드에서도 K8s 환경 부적합, PVC 공유 문제 |
| **Cloud Managed DB (RDS/Cloud SQL)** | 운영 부담 제로, 자동 백업/스케일링 | 로컬 K8s 환경(minikube/kind) 기반 프로젝트에서 외부 의존성 추가, 비용 발생 |

### Reasons
- MySQL 8.0은 JSON 컬럼을 네이티브 지원하며, 이 프로젝트의 워크로드에 충분
- StatefulSet + PVC로 데이터 영속성 보장
- 애플리케이션이 `DATABASE_URL` 환경변수 기반으로 설계되어 SQLite → MySQL 전환이 대규모 코드 변경 없이 가능 (단, DDL 문법, JSON 함수, 트랜잭션 동작 등 엔진별 차이에는 주의 필요)
- 강의 과제 + 포트폴리오 목적에 부합하는 self-hosted 선택

### Trade-offs
- MySQL StatefulSet 운영 복잡도 (PVC 관리, 백업 전략 필요)
- SQLite 대비 초기 설정 비용 증가
- 로컬 개발과 production DB 엔진이 다르므로 ORM 호환성에 주의 필요

- 데이터 모델 → [[ERD-Data Model]]
- MySQL = Source of Truth 원칙 → [[Design Principles]]

---

## ADR-008: Why Raw YAML Instead of Helm/Kustomize?

### Context
K8s 매니페스트를 관리할 때, Helm chart나 Kustomize overlay를 사용하여 환경별 분기와 재사용성을 확보하는 것이 일반적이다.

### Decision
Raw YAML 파일을 `k8s/` 디렉터리에 직접 배치하고, Argo CD가 이를 감시하는 구조를 채택.

### Alternatives Considered

| 대안 | 장점 | 불채택 이유 |
|---|---|---|
| **Helm** | 템플릿 변수, 릴리스 관리, 커뮤니티 차트 재사용 | 이 프로젝트의 MVP / 포트폴리오 규모에서는 `values.yaml` + Go template의 추상화 비용이 이점을 초과했다. Helm의 릴리스 상태 관리는 Argo CD의 선언형 sync와 역할이 겹치는 부분이 있어, 이 규모에서는 raw YAML이 더 단순했다. |
| **Kustomize** | 패치 기반 환경 분기, kubectl 내장 | 현재 단일 환경(stock-backtest namespace)만 운영하고 있어, overlay 기반 환경 분기의 필요성이 아직 발생하지 않았다. 멀티 환경이 필요해지면 재검토할 수 있다. |

### Reasons
- **투명성:** YAML 파일을 열면 클러스터에 적용되는 내용이 그대로 보인다. 템플릿 렌더링 없이 리뷰 가능.
- **학습 용이성:** 포트폴리오 프로젝트로서 K8s 기본 개념(Deployment, StatefulSet, RBAC)을 명시적으로 보여준다.
- **GitOps 단순성:** Argo CD가 `k8s/` 디렉터리를 직접 감시. Helm plugin이나 Kustomize 빌드 단계가 불필요.
- **규모 적합성:** 현재 `k8s/` 디렉터리의 매니페스트 수가 소규모이므로, 도구 도입의 ROI가 낮다.

### Trade-offs
- 환경별 분기(dev/staging/prod)가 필요해지면 YAML 중복이 발생한다.
- Secret 값 주입에 Helm의 `--set` 같은 편의 기능을 사용할 수 없다 (CI/CD pipeline variables로 대체).
- 커뮤니티 차트(예: MySQL Helm chart)의 best practice를 자동으로 상속받지 못한다.

- 인프라 구조 → [[Infra Architecture]]
- GitOps 전략 → [[CI_CD_GitOps]]

---

## See Also

- [[Design Principles]] — 각 ADR의 근거가 되는 원칙
- [[Infra Architecture]] — 인프라 trade-off 요약
- [[Scope & Non-Goals]] — 의도적 제외 항목과 근거

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[Design Principles]] | [[Home]] | [[Final Architecture]] |
