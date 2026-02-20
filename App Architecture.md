# App Architecture

## Evolution

### Phase 0 (Sync)

Web → engine.py 직접 호출

---

### Phase 3 (Async)

Web → JobLauncher → Kubernetes Job → Worker → DB

---

## JobLauncher Abstraction

- LocalSubprocessLauncher
- KubernetesJobLauncher

환경에 따라 실행 전략 교체 가능

→ 테스트 용이성 확보  
→ 로컬/클러스터 환경 분리

---

## Module Structure

- app.py → Web Entry
- worker.py → Job Entry
- adapters/ → 파생 데이터 생성
- models.py → ORM
- rules/ → 전략 모듈

---

## Web vs Worker 책임 분리

Web:
- Validate
- run_id 발급
- Job 생성
- Status 조회

Worker:
- 엔진 실행
- 지표 계산
- 결과 저장
- 종료