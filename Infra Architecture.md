# Infra Architecture

![Detailed Architecture](images/11_architecture_detail.png)

---

## 1. Architecture Overview

이 시스템은 **Kubernetes Job 기반 실행 격리 모델**을 중심으로 설계되었다.

### 핵심 설계 철학
- **1 Backtest = 1 Ephemeral Job**
- Web은 Stateless
- MySQL은 Canonical Source of Truth (단일 진실 공급원)
- GitOps 기반 선언형 배포
- 실행 결과는 영구 저장 / 차트는 Ephemeral(Base64)로 처리하여 I/O 최소화

---

## 2. Layered Architecture

다이어그램은 크게 3개의 계층(Layer)으로 구성된다.

### 2.1 Edge & Config Layer
* **구성 요소:** Ingress (NGINX), ConfigMap (app-config), Secret (db-credentials)
* **역할:** 외부 트래픽 라우팅, 환경 설정 주입 (Env Inject), DB 자격 증명 관리
* **설계 포인트:** - ConfigMap/Secret은 Pod 재시작 시 자동 반영.
  - Secret은 파일 마운트가 아닌 환경 변수 방식으로만 주입 (12-Factor 원칙 준수).

### 2.2 Workload / Compute Layer
* **Web Deployment (Flask, Stateless):**
  - Local File I/O 없음.
  - 사용자 요청 검증, `run_id` 생성 및 DB에 PENDING 기록.
  - RBAC 최소 권한 적용: Job 생성/조회 권한만 보유.
* **Kubernetes Job (Worker):**
  - Ephemeral Pod (단발성 실행).
  - `backoffLimit`, `ttlSecondsAfterFinished` 적용.
  - Execution Context (Input Hash, Strategy Snapshot, Image Tag)를 포함하여 **실행 재현성(Reproducibility) 보장**.
* **TTL Controller:**
  - 성공 Job: 즉시 삭제 (리소스 누적 방지).
  - 실패 Job: 24시간 보존 (장애 디버깅 시간 확보).

### 2.3 Persistence / Data Layer
* **구성 요소:** MySQL StatefulSet, PersistentVolumeClaim, ClusterIP Service
* **저장 원칙:** DB는 Canonical Data(metrics, equity_curve, trades, status, timestamps)만 영구 저장. 

### 2.4 Observability Layer
* **구성 요소:** Structured Logs (stdout/stderr), Base64 Result Output
* **설계 원칙:** `run_id` 기반 로그 추적. 아키텍처 단순성을 위해 무거운 Sidecar 패턴 대신 표준 출력 로그 스트리밍 활용.

---

## 3. Execution Flow (Detailed)

1. **Client** → Ingress → Web Service
2. **Web:** `run_id` 생성 → DB에 `PENDING` 기록 → K8s API 호출 (Job 생성)
3. **K8s API Server:** Scheduler를 통해 Worker Pod 배치
4. **Worker:** `RUNNING` 기록 → 백테스트 엔진 실행 → 결과 계산 → DB에 `SUCCEEDED` / `FAILED` 기록 후 종료
5. **Web:** Client의 `/status/<run_id>` 폴링 요청에 응답
6. **TTL Controller:** 규칙에 따라 Job 정리

---

## 4. GitOps Integration

- `k8s/` 디렉토리가 클러스터 상태의 단일 진실 공급원.
- **Argo CD**가 main 브랜치를 감시하며 Drift 발생 시 자동 복구.
- 운영자의 수동 개입(`kubectl apply`)을 엄격히 금지.
- 이미지 태그는 Git SHA 기반의 **Immutable(불변) 전략** 사용.

---

## 5. Security & Scaling Strategy

### Security Model
- Namespace 격리 (`stock-backtest`).
- RBAC 최소 권한 부여 (`jobs.batch`에 대한 제어권만 허용).
- Worker Pod은 외부 네트워크 호출을 차단하여 격리성 강화.

### Scaling Strategy
- **Web:** 완전한 Stateless이므로 트래픽 증가 시 HPA를 통한 수평 확장(Scale-out)이 매우 용이함.
- **Worker:** Job 단위로 무한 확장 가능하며, 클러스터의 Node 자원 한도 내에서 병렬 백테스팅 수행.

---

## 6. Design Trade-offs

| Decision | Advantage (장점) | Trade-off (단점/감수할 부분) |
| :--- | :--- | :--- |
| **K8s Job 활용** | 완벽한 실행 격리 및 재현성 | 짧은 작업의 경우 Pod 생성 오버헤드 발생 |
| **JSON 컬럼 저장** | 테이블 스키마 단순화 및 빠른 Write | 복잡한 쿼리(조건부 집계 등)에 부적합 |
| **Stateless Web** | 무한한 수평 확장성 획득 | 차트를 매번 메모리에서 Base64로 렌더링하는 비용 |
| **GitOps 배포** | 인프라 선언형 안정성 및 자동 롤백 | 초기 파이프라인(CI/CD) 구축 비용 및 복잡도 |

---

## 7. Conclusion: Why This Architecture?

이 아키텍처의 최종 목적은 **"레거시 코어 엔진을 단 한 줄도 수정하지 않고, 실행 환경만 클라우드 네이티브로 현대화"**하는 것입니다. 비동기 실행 격리, 재현성 보장, 선언형 배포를 통해 스타트업 레벨의 인프라 운영 단순성과 엔터프라이즈 레벨의 안정성을 동시에 달성했습니다.