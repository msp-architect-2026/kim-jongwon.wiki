# ADR - Architecture Decision Records

이 문서는 주요 설계 의사결정을 기록한다.

---

# ADR-001: Why Kubernetes Job Instead of Celery?

## Context

비동기 백테스트 실행을 위한 작업 큐가 필요했다.

## Decision

Celery 대신 Kubernetes Job을 사용하기로 결정했다.

## 이유

- 실행 단위 격리 (1 Job = 1 Backtest)
- TTL 기반 자동 정리 가능
- 인프라 레벨에서 재시도 정책 관리
- 별도 브로커(Redis/RabbitMQ) 불필요

## Trade-offs

- 짧은 작업에 대해 Pod 생성 비용 발생
- Queue 기반 세밀한 스케줄링 기능은 제한적

---

# ADR-002: Why JSON Columns in MySQL?

## Context

백테스트 결과는 실행 단위로 조회된다.

## Decision

정규화 대신 JSON 컬럼으로 저장.

## 이유

- run_id 단건 조회 패턴
- join 비용 제거
- append-only batch workload에 적합

## Trade-offs

- 복잡한 집계 쿼리에는 부적합
- JSON indexing 제한

---

# ADR-003: Why Stateless Web?

## Context

웹 서버는 여러 인스턴스로 확장 가능해야 한다.

## Decision

파일 I/O 제거 및 완전 Stateless 구조 채택.

## 이유

- Horizontal scaling 가능
- 컨테이너 불변성 강화
- 재시작 시 상태 손실 없음

## Trade-offs

- 차트 Base64 변환 비용 증가
- 메모리 사용량 증가 가능

---

# ADR-004: Why Additive-only API Contract?

## Context

Web과 Worker는 독립적으로 배포된다.

## Decision

기존 필드 삭제/변경 금지 정책 채택.

## 이유

- Backward compatibility 유지
- 배포 시점 불일치 방지
- 안정적 API evolution 가능

## Trade-offs

- API 구조 복잡도 증가 가능