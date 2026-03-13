# CI/CD & GitOps (CI_CD_GitOps)

## 목표

- 이미지 불변성(Immutable Image Tags) 보장 ([[Rule 10|Rulebook]])
- 선언형 배포 (Declarative Deployment)
- Drift 자동 복구 (Auto-sync + Self-heal)
- Git 기반 롤백 전략 (git revert → Argo CD sync)

> 설계 원칙 → [[Design Principles]]

---

## 1. 전체 배포 흐름

```
Developer → git push → GitHub Actions (CI)
  1. pytest                                    ← test
  2. docker build + push :${GIT_SHA_SHORT}     ← build
  3. Update image tag in k8s/web-deployment.yaml → commit & push  ← promote
                        ↓
Argo CD (CD) watches k8s/ directory on main branch
  4. Detects manifest change → auto-sync
  5. Rolling update → new Pods with :${GIT_SHA_SHORT} image
```

### CI vs CD 책임 분리

| 단계 | 담당 | 내용 |
|---|---|---|
| Test | GitHub Actions (CI) | pytest 실행 |
| Build | GitHub Actions (CI) | Docker image 빌드 |
| Push | GitHub Actions (CI) | GHCR에 `:<git-sha-short>` 태그로 push |
| Promote | GitHub Actions (CI) | `k8s/web-deployment.yaml` image tag 업데이트 → main에 commit |
| Deploy | Argo CD (CD) | `k8s/` 디렉터리 변경 감지 → 클러스터 자동 sync |

---

## 2. CI Pipeline (GitHub Actions)

### Step 1: Lint & Test
```yaml
- run: pytest tests/ -v
```

### Step 2: Docker Build
```yaml
- run: docker build -t ghcr.io/${{ github.repository }}:${{ env.SHA_SHORT }} .
```

### Step 3: Push to GHCR
이미지 태그 예시:
```
ghcr.io/<owner>/stock-backtest:3f8a1c2
```

### Step 4: Manifest Update
- `k8s/web-deployment.yaml`의 image tag를 새 SHA로 업데이트
- main 브랜치에 commit (또는 PR 생성 후 merge)

**Note**: Web과 Worker가 동일한 Docker 이미지를 사용하는 경우,
`k8s/worker-job-template.yaml`의 image tag도 동일한 CI step에서 함께 업데이트한다.
Web은 Job 생성 시 template의 image 필드를 참조하므로, 두 매니페스트의 태그 동기화가 필수다.

---

## 3. Image Tag Strategy

| 정책 | 내용 |
|---|---|
| **Tag 형식** | `:<git-sha-short>` (7자리) |
| **`latest` 사용** | Production 배포에서 **금지** |
| **덮어쓰기** | 동일 태그로 이미지 덮어쓰기 **금지** |
| **근거** | 동일 코드 = 동일 이미지. 배포 이력 추적과 롤백 보장. |

> ADR-005 → [[ADR-Design Decisions]]

---

## 4. GitOps Strategy

| 항목 | 내용 |
|---|---|
| **Source of Truth** | `k8s/` 디렉터리 (main 브랜치) |
| **CD Tool** | Argo CD |
| **Sync Policy** | Auto-sync with self-heal enabled |
| **Drift Detection** | 선언된 상태와 실제 클러스터 상태가 다르면 자동 복구 |
| **수동 kubectl apply** | 일상 운영에서 사용하지 않음 — GitOps 경로만 사용 |

`k8s/` 디렉터리의 모든 변경은 Git commit으로 이루어지므로,
인프라 변경 이력이 완전히 추적 가능하다.

---

## 5. Rollback Strategy

`kubectl rollout undo`는 사용하지 않는다. 롤백도 GitOps 경로를 따른다.

### 절차 요약 (3 Steps)

1. **Image tag 복원:**
   `k8s/web-deployment.yaml`의 image tag를 이전 known-good SHA로 변경 → commit → main에 push
   (또는 `argocd app sync stock-backtest --revision <prev-commit>`)
2. **Health 확인:**
   `curl http://<ingress>/health` → 200 OK
3. **기능 검증:**
   테스트 백테스트 제출 → `/status/<run_id>` → `SUCCEEDED` 확인

> **상세 절차** (Step-by-Step 명령, 검증 체크리스트, Promote PR 처리, 리허설 템플릿) → [[Rollback Runbook]]

---

## 6. Deployment Safety

| 항목 | 설정 |
|---|---|
| `imagePullPolicy` | `IfNotPresent` |
| `readinessProbe` | `/health` endpoint |
| `livenessProbe` | `/health` endpoint |
| Rolling Update | 기본 전략 (maxSurge/maxUnavailable) |

---

## 7. Alternative: Argo CD Image Updater

Argo CD Image Updater가 컨테이너 레지스트리를 감시하여 자동으로 image tag를 교체할 수 있다.
CI commit 단계를 제거하지만 Argo CD 확장 의존성이 추가되므로,
**규모가 커져 CI commit이 merge 충돌을 유발할 때만 도입한다.**

현재 MVP 규모에서는 CI-driven commit 방식이 더 단순하고 투명하다.

> 재현성 보장과 이미지 태그의 관계 → [[Reproducibility]]

---

## See Also

- [[Design Principles]] — GitOps 원칙 (Principle 6)
- [[Infra Architecture]] — GitOps Integration 상세
- [[Rollback Runbook]] — 상세 롤백 절차, 검증 체크리스트, 실제 장애 사례
- [[Security Model]] — 이미지 공급망 및 Secret 관리
- [[Testing Strategy]] — CI에서의 테스트 실행
- [[ADR-Design Decisions]] — ADR-005 (Immutable Image Tags)
- [[Observability]] — 배포 후 메트릭 검증, Grafana 대시보드

---

### Navigation

| ← Previous | Archive | Next → |
|------------|---------|--------|
| [[Reproducibility]] | [[Home]] | [[Observability]] |
