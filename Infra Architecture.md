# 인프라 아키텍처 (Infra Architecture)

## Architecture Diagrams

### Overview (High-level)
[![Architecture Overview](images/10_architecture_overview.png)](images/10_architecture_overview.png)

### Detailed (K8s Resource Topology)
[![Detailed Architecture](images/11_architecture_detail.png)](images/11_architecture_detail.png)

---

## 1. Architecture Overview

이 시스템은 **Kubernetes Job 기반 실행 격리 모델**을 중심으로 설계되었다.

### 핵심 설계 철학
- **1 Backtest = 1 Ephemeral Job**
- Web은 Stateless (파일 I/O 금지, stdout/stderr 로깅만 허용)
- MySQL은 Canonical Source of Truth (단일 진실 공급원)
- GitOps 기반 선언형 배포 (`k8s/` = Source of Truth, Argo CD reconcile)
- 실행 결과는 영구 저장 / 차트는 Adapter에서 on-demand 렌더링

> 설계 원칙 전체 → [[Design Principles]]

---

## 2. Layered Architecture

다이어그램은 크게 4개의 계층(Layer)으로 구성된다.

### 2.1 Edge & Config Layer
* **구성 요소:** Ingress (NGINX), ConfigMap (app-config), Secret (web-secret; DB credentials)
* **역할:** 외부 트래픽 라우팅, 환경 설정 주입 (Env Inject), DB 자격 증명 관리
* **설계 포인트:**
  - ConfigMap/Secret은 Pod 재시작 시 자동 반영.
  - Secret은 파일 마운트가 아닌 환경 변수 방식으로만 주입 (12-Factor 원칙 준수).
  - Secret template만 Git에 커밋. 실제 값은 CI/CD pipeline variables 또는 Sealed Secrets로 주입.

### 2.2 Workload / Compute Layer
* **Web Deployment (Flask, Stateless):**
  - Local File I/O 없음. 로그는 stdout/stderr로만 출력.
  - 사용자 요청 검증, `run_id` 생성 및 DB에 PENDING 기록.
  - RBAC 최소 권한 적용: `jobs.batch`에 대한 `create`, `get`, `list`, `delete` 권한만 보유.
* **Kubernetes Job (Worker):**
  - Ephemeral Pod (단발성 실행 후 종료).
  - `backoffLimit: 1`, `restartPolicy: Never`.
  - 환경변수로만 입력 수신 (파일 I/O 금지).
  - 실행 재현성 식별자(data_hash, params snapshot, image tag)를 결과와 함께 저장.

> Worker 환경변수 및 Job 규격 상세 → [[Execution Lifecycle]]

### 2.3 Persistence / Data Layer
* **구성 요소:** MySQL StatefulSet, PersistentVolumeClaim, ClusterIP Service
* **저장 원칙:** DB는 Canonical Data(metrics, equity_curve, trades, status, timestamps)만 영구 저장.
  파생 데이터(drawdown, portfolio charts)는 Adapter에서 on-demand 생성.

> 저장 경계 상세 → [[Reproducibility]]

### 2.4 Observability Layer
* **구성 요소:** Structured Logs (stdout/stderr)
* **설계 원칙:**
  - 모든 로그 라인에 `[run_id=<RUN_ID>]` 포함 ([[Rule 8|Rulebook]])
  - **파일 로깅 금지** — K8s 표준 로그 수집(kubectl logs) 활용
  - 아키텍처 단순성을 위해 무거운 Sidecar 패턴 대신 표준 출력 로그 스트리밍 활용
  - Prometheus/Grafana는 Phase 5 optional (마감 필수 요건 아님)

> Prometheus + Grafana 메트릭 스택 상세 → [[Observability]]

---

## 3. Execution Flow (Detailed)

1. **Client** → Ingress → Web Service
2. **Web:** `run_id` 생성 → DB에 `PENDING` 기록 → K8s API 호출 (Job 생성)
3. **K8s API Server:** Scheduler를 통해 Worker Pod 배치
4. **Worker:** `RUNNING` 기록 → 백테스트 엔진 실행 → 결과 계산 → DB에 `SUCCEEDED` / `FAILED` 기록 후 종료
5. **Web:** Client의 `/status/<run_id>` 폴링 요청에 응답
6. **Job Cleanup:**
   - 성공: Web이 결과 확인 후 **즉시 Job 삭제** (`delete_namespaced_job`)
   - 실패: **24시간 보존** 후 TTL Controller 자동 정리 (`ttlSecondsAfterFinished: 86400`)

> 전체 상태 머신 및 sequence diagram → [[Execution Lifecycle]]

---

## Phase 0 (현재: 로컬 동기) vs Target (Phase 3+: K8s Job 비동기)

**Phase 0** — Web 프로세스에서 엔진을 직접 호출(동기). 결과는 API 응답으로 즉시 반환.

```mermaid
flowchart LR
    U[User] --> W["Flask Web (app.py)"]
    W --> E["Immutable Engine"]
    E --> A["Adapter (derived metrics/charts)"]
    A --> W
    W --> U
```

**Target (Phase 3+)** — Web은 요청/조회만 담당(Stateless). 실행은 Worker(Job Pod)로 분리(Ephemeral). 결과/상태는 MySQL에 persist.

```mermaid
flowchart LR
    U[User] --> W["Web: Flask Deployment (Stateless)"]
    W -->|"INSERT PENDING + create Job"| J["K8s Job"]
    J --> P["Worker Pod (Ephemeral)"]
    P --> E["Immutable Engine"]
    E --> A["Adapter Layer"]
    A --> DB[("MySQL: Source of Truth")]
    W -->|"GET /status/<run_id>"| DB
    W --> U
```

---

## 4. GitOps Integration

- `k8s/` 디렉터리가 클러스터 상태의 단일 진실 공급원.
- **Argo CD**가 main 브랜치를 감시하며 drift 발생 시 자동 복구 (auto-sync + self-heal).
- 운영자의 수동 `kubectl apply`는 일상 운영에서 사용하지 않는다 (GitOps 경로만 사용).
- 이미지 태그는 Git SHA 기반의 **Immutable(불변) 전략** 사용 ([[Rule 10|Rulebook]]).
- 롤백은 git revert → main 반영 → Argo CD 자동 sync로 수행.

> CI/CD 파이프라인 상세 → [[CI_CD_GitOps]]

---

## 5. Security & Scaling Strategy

### Security Model
- Namespace 격리 (`stock-backtest`).
- RBAC 최소 권한 부여: namespace-scoped Role, `jobs.batch`에 대한 `create`/`get`/`list`/`delete`만 허용. ClusterRole 미사용.
- Secret template만 Git에 커밋 (실제 secret.yaml은 `.gitignore`에 포함).
- Worker Pod은 외부 네트워크 호출을 차단하여 격리성 강화.

### Scaling Strategy
- **Web:** 완전한 Stateless이므로 HPA를 통한 수평 확장이 용이.
- **Worker:** Job 단위로 확장 가능하며, 클러스터 Node 자원 한도 내에서 병렬 백테스팅 수행.

---

## 6. Design Trade-offs

| Decision | Advantage (장점) | Trade-off (단점/감수할 부분) |
| :--- | :--- | :--- |
| **K8s Job 활용** | 완벽한 실행 격리 및 재현성 | 짧은 작업의 경우 Pod 생성 오버헤드 발생 |
| **JSON 컬럼 저장** | 테이블 스키마 단순화 및 빠른 Write | 복잡한 쿼리(조건부 집계 등)에 부적합 |
| **Stateless Web** | 무한한 수평 확장성 획득 | 차트를 매번 메모리에서 Base64로 렌더링하는 비용 |
| **GitOps 배포** | 인프라 선언형 안정성 및 자동 롤백 | 초기 파이프라인(CI/CD) 구축 비용 및 복잡도 |
| **stdout/stderr 전용 로깅** | K8s 네이티브 로그 수집, Sidecar 불필요 | 외부 로그 집계 시스템 없이는 장기 보존 어려움 |

> ADR 전체 → [[ADR-Design Decisions]]

---

## See Also

- [[App Architecture]] — 애플리케이션 계층 구조, 모듈 의존 방향
- [[Security Model]] — RBAC, Secret 관리, Network Egress 통합
- [[Observability]] — Prometheus 메트릭, Grafana 대시보드
- [[CI_CD_GitOps]] — 배포 파이프라인 상세
- [[Execution Lifecycle]] — 실행 흐름 및 상태 머신

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[Final Architecture]] | [[Home]] | [[App Architecture]] |
