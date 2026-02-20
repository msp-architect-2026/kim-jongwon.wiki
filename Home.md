# Stock Backtesting Platform Wiki

이 Wiki는 **레거시 동기식 백테스트 엔진을 수정하지 않고**,  
Kubernetes Job 기반 비동기 아키텍처 + GitOps로 모더니제이션한 설계를 정리한 문서입니다.

---

## 🧠 Core Modernization Strategy

```mermaid
flowchart TB
    %% Nodes
    A["Legacy Sync Engine<br/><span style='font-size:12px'>unchanged & validated</span>"]
    B["Containerized Engine<br/><span style='font-size:12px'>Docker image (immutable)</span>"]
    C["Kubernetes Job<br/><span style='font-size:12px'>1 backtest = 1 isolated execution</span>"]
    D["Async Orchestration<br/><span style='font-size:12px'>run_id + DB tracking</span>"]
    E["Stateless Web + MySQL<br/><span style='font-size:12px'>Source of Truth</span>"]

    %% Flow
    A -- "Wrap (No Code Change)" --> B
    B -- "Submit per run_id" --> C
    C -- "Persist status/results" --> D
    D -- "Serve UI & /status" --> E

    %% Styling
    classDef core fill:#ffffff,stroke:#111827,stroke-width:1px,color:#111827
    classDef emphasis fill:#ffffff,stroke:#111827,stroke-width:2px,color:#111827
    class A,B,D,E core
    class C emphasis

    %% Link styling
    linkStyle 0 stroke:#111827,stroke-width:2px
    linkStyle 1 stroke:#111827,stroke-width:2px
    linkStyle 2 stroke:#111827,stroke-width:2px
    linkStyle 3 stroke:#111827,stroke-width:2px
```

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
- [[CI_CD_GitOps]]
- [[Runbook-Troubleshooting]]
- [[ADR-Design Decisions]]

---

## 📌 Repository Docs

- README.md
- docs/architecture.md
- docs/ops-guide.md