# Infra Architecture

![Architecture Overview](images/10_architecture_overview.png)

---

## 목표

- 실행 격리
- 확장성
- GitOps 기반 배포

---

## 구성 요소

- Namespace: stock-backtest
- Web: Deployment + Service + Ingress
- MySQL: StatefulSet + PVC
- Worker: Kubernetes Job
- Config: ConfigMap / Secret
- RBAC: namespace scoped

---

## 실행 흐름

1) Web → run_id 발급
2) DB에 PENDING 기록
3) Web → Job 생성
4) Worker → RUNNING 기록
5) 엔진 실행
6) SUCCEEDED/FAILED 기록
7) TTL 기반 Job 정리

---

## Failure Handling

- backoffLimit 설정
- ttlSecondsAfterFinished 사용
- 실패 Job 24h 보존