# Runbook - Troubleshooting

## 목적

운영 중 발생 가능한 장애 상황에 대해
확인 절차 및 해결 단계를 정리한다.

---

# 1️⃣ Job이 RUNNING에서 멈춘 경우

## 확인 절차

```bash
kubectl get jobs -n stock-backtest
kubectl get pods -n stock-backtest
kubectl describe job <job-name> -n stock-backtest
kubectl logs -l job-name=<job-name> -n stock-backtest
````

## 확인 포인트

* backoffLimit 초과 여부
* 컨테이너 CrashLoop 여부
* DB 연결 실패 여부

---

# 2️⃣ Web이 500을 반환하는 경우

## 확인 절차

```bash
kubectl logs deployment/web -n stock-backtest
curl http://<web-service>/health
kubectl describe pod <web-pod> -n stock-backtest
```

## 확인 포인트

* DB 연결 문자열
* Secret 값 누락 여부
* 환경 변수 설정

---

# 3️⃣ Argo CD Sync 실패

## 확인 절차

* Argo CD UI에서 Sync Status 확인
* Manifest diff 확인
* image tag mismatch 확인

필요 시 클러스터 상태 확인:

```bash
kubectl get applications -n argocd
kubectl describe application <app-name> -n argocd
```

---

# 4️⃣ DB 관련 오류

## 확인 절차

```bash
kubectl logs statefulset/mysql -n stock-backtest
kubectl get pvc -n stock-backtest
kubectl describe pod <mysql-pod> -n stock-backtest
```

## 확인 포인트

* PVC Bound 상태 여부
* JSON 컬럼 호환성
* 스키마 mismatch

---

# 5️⃣ run_id 기반 로그 추적

run_id는 모든 실행 단위의 고유 식별자다.

애플리케이션 로그 파일 기반 추적:

```bash
grep <run_id> application.log
```

Worker Pod 로그에서 추적:

```bash
kubectl logs <worker-pod> -n stock-backtest | grep <run_id>
```

---

# 6️⃣ Job TTL 관련 확인

```bash
kubectl get job <job-name> -n stock-backtest -o yaml
```

확인 항목:

* ttlSecondsAfterFinished 값
* 실패 Job 보존 정책

---

## 운영 원칙

* 수동 재시작보다 원인 분석 우선
* 로그 기반 추적
* Git 기반 설정 수정