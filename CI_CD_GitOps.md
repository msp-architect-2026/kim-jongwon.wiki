# CI/CD & GitOps

## 목표

- 이미지 불변성(Immutable Image) 보장
- 선언형 배포 (Declarative Deployment)
- Drift 자동 복구
- Git 기반 롤백 전략

---

## 전체 배포 흐름

Developer (feature/* branch)
        ↓
Pull Request → dev
        ↓
Merge → main
        ↓
GitHub Actions
        ↓
Docker Build (tag = git SHA)
        ↓
Push to GHCR
        ↓
Update k8s manifest (image tag)
        ↓
Commit to main
        ↓
Argo CD Sync
        ↓
Kubernetes Rollout

---

## CI Pipeline (GitHub Actions)

### 1. Lint & Test
- Python lint
- Unit tests

### 2. Docker Build
- Docker image build
- Tag = git SHA (immutable)

### 3. Push to GHCR

예시 이미지 태그:

```bash
ghcr.io/org/stock-backtest-platform:3f8a1c2
````

### 4. Manifest Update

* k8s/web-deployment.yaml image tag 업데이트
* Commit to main branch

---

## Image Tag Strategy

이미지 태그는 git SHA 기반 immutable tag를 사용한다.

### 이유

* 동일한 코드 = 동일한 이미지
* 재현성 보장
* Git revert 기반 롤백 가능

---

## GitOps Strategy

* Kubernetes 리소스는 `k8s/` 디렉토리를 단일 진실 공급원(Source of Truth)으로 사용
* Argo CD는 main 브랜치를 지속적으로 감시
* 선언된 상태와 실제 클러스터 상태가 다를 경우 자동 복구 (Drift Detection)

---

## Rollback Strategy

* kubectl rollout undo 사용하지 않음
* Git revert → main 반영 → Argo CD 자동 동기화
* 이전 git SHA 이미지로 즉시 복구 가능

---

## Deployment Safety

* imagePullPolicy: IfNotPresent
* readinessProbe / livenessProbe 구성
* RollingUpdate 전략 사용