# Stock Backtesting Platform Wiki

이 Wiki는 **레거시 동기식 백테스트 엔진을 수정하지 않고**,  
Kubernetes Job 기반 비동기 아키텍처 + GitOps로 모더니제이션한 설계를 정리한 문서입니다.

---

## 🧠 Core Modernization Strategy

Legacy Sync Engine  
↓ (Containerize)  
Kubernetes Job (Isolated Execution)  
↓  
Async Orchestration (run_id 기반 추적)  
↓  
GitOps Deployment (Argo CD)

---

## 🏗️ Architecture Overview

![Architecture Overview](images/10_architecture_overview.png)

---

## 🎯 Design Goals

- 엔진 수정 금지 (Immutable Core)
- 실행 격리 (1 Backtest = 1 K8s Job)
- Additive-only API Contract
- run_id 기반 감사/추적
- Stateless Web
- GitOps 기반 선언형 배포

---

## 📚 Wiki Navigation

- [[UI-화면구성]]
- [[API-Endpoints & Schemas]]
- [[ERD-Data Model]]
- [[Infra Architecture]]
- [[App Architecture]]
- [[CI/CD & GitOps]]
- [[Runbook-Troubleshooting]]
- [[ADR-Design Decisions]]

---

## 📌 Repository Docs

- README.md
- docs/architecture.md
- docs/ops-guide.md