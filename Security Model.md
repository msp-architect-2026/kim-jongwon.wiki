# 보안 모델 (Security Model)

이 문서는 플랫폼의 보안 관련 설계 결정을 한곳에 통합한다.
각 결정은 프로젝트 비타협 규칙([[Rulebook]])에 근거한다.

> 설계 원칙 → [[Design Principles]]
> 인프라 구조 → [[Infra Architecture]]

---

## 1. Threat Model (간소화)

이 프로젝트는 **단일 사용자 포트폴리오 프로젝트**이다.
따라서 아래 위협만 현실적 범위에서 고려한다.

| 위협 | 대응 | 비고 |
|---|---|---|
| Secret 유출 (DB 비밀번호 등) | Git에 실제 secret 커밋 금지 ([[Rulebook]] Rule 7) | `.gitignore`에 `k8s/secret.yaml` 포함 |
| 컨테이너 권한 과다 | RBAC 최소 권한 원칙 | namespace-scoped Role만 사용 |
| Worker의 외부 네트워크 접근 | Worker Pod 격리 (egress 제한) | 내부 DB 접근만 필요 |
| 이미지 변조/덮어쓰기 | Immutable image tags ([[Rulebook]] Rule 10) | 동일 태그 재push 금지 |
| 입력 기반 공격 (path traversal 등) | Web에서 입력 검증 + sanitization | `user_error` 분류 (HTTP 400) |

**명시적 Non-Goal:**
- 멀티 테넌트 AuthN/AuthZ, OAuth, JWT 등은 범위 밖 → [[Scope & Non-Goals]]

---

## 2. Namespace Isolation

- 모든 리소스는 `stock-backtest` namespace에 배포
- namespace 간 접근은 기본적으로 차단 (K8s 네트워크 정책 기본 동작)
- 운영자는 `stock-backtest` namespace 내에서만 작업

---

## 3. RBAC (최소 권한 원칙)

Web Pod의 ServiceAccount(`web-sa`)에 부여되는 권한:

| 리소스 | API Group | 허용 동작 | 근거 |
|---|---|---|---|
| `jobs` | `batch/v1` | `create`, `get`, `list`, `delete` | Job 생성/조회/삭제에 필요한 최소 권한 |

**설계 결정:**
- **namespace-scoped Role** 사용 — ClusterRole은 사용하지 않음
- `delete` 권한은 성공 Job 즉시 삭제에 필요 (Job Lifecycle Policy)
- Worker Pod에는 별도 ServiceAccount 불필요 (DB 접근은 환경변수 기반)

**매니페스트 위치:** `k8s/rbac.yaml` (ServiceAccount + Role + RoleBinding)

---

## 4. Secret Management

| 정책 | 내용 |
|---|---|
| **Git에 커밋하는 것** | `k8s/secret-template.yaml` (placeholder 값만 포함) |
| **Git에 커밋하지 않는 것** | `k8s/secret.yaml` (실제 값) — `.gitignore`에 포함 |
| **주입 방식** | 환경변수 (12-Factor 원칙). 파일 마운트 방식 사용하지 않음. |
| **Production** | CI/CD pipeline variables 또는 Sealed Secrets로 주입 |

**환경변수 우선순위:**
1. `DATABASE_URL` 우선 적용
2. 없을 경우 `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`로 fallback

> [[Rulebook]]의 Rule 7 (Configuration & Secrets) 참조

---

## 5. Image Supply Chain

| 정책 | 내용 | 근거 |
|---|---|---|
| 이미지 태그 | `:<git-sha-short>` (7자리) | [[Rulebook]] Rule 10 — 배포 추적 + 롤백 보장 |
| `latest` 태그 | Production 배포에서 **금지** | 어떤 코드가 실행 중인지 추적 불가 |
| 태그 덮어쓰기 | **금지** | 동일 태그 = 동일 이미지 불변성 보장 |
| 레지스트리 | GHCR (`ghcr.io/<owner>/stock-backtest`) | Private repo인 경우 `imagePullSecrets` 필요 |

> ADR-005 (Immutable Image Tags) → [[ADR-Design Decisions]]

---

## 6. Network Egress

| 컴포넌트 | 허용 대상 | 차단 |
|---|---|---|
| Web Pod | MySQL Service (ClusterIP), K8s API Server | 외부 네트워크 |
| Worker Pod | MySQL Service (ClusterIP) | 외부 네트워크 (데이터는 이미지 내장) |
| MySQL Pod | 내부 클러스터 연결만 | 외부 네트워크 |

Worker가 외부 네트워크를 필요로 하지 않는 이유:
- 입력 데이터는 Docker 이미지에 내장 (Data Supply Strategy)
- 결과는 MySQL에 직접 저장

---

## 7. Input Validation (Web 계층)

Web은 모든 사용자 입력에 대해 검증을 수행한다.

| 검증 항목 | 처리 |
|---|---|
| 알 수 없는 `rule_type` | `user_error` → HTTP 400, Job 미생성 |
| 잘못된 날짜 범위 | `user_error` → HTTP 400 |
| 누락된 필수 필드 | `user_error` → HTTP 400 |
| Path traversal 시도 (ticker 필드) | 입력 sanitization |

> 오류 분류 기준 → [[Execution Lifecycle]]

---

## See Also

- [[Infra Architecture]] — 계층별 보안 설계
- [[CI_CD_GitOps]] — 이미지 태그 전략, 배포 안전성
- [[Design Principles]] — 아키텍처 원칙
- [[Rulebook]] — 프로젝트 비타협 규칙 요약
- [[Scope & Non-Goals]] — 보안 관련 Non-Goals
- [[ADR-Design Decisions]] — 관련 ADR
