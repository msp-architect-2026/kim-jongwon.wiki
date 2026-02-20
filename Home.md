# Stock Backtesting Platform Wiki

이 Wiki는 프로젝트의 **설계/구현/운영 문서**를 정리한 공간입니다.  
프로젝트의 핵심 목표는 **레거시(동기식) 백테스트 엔진을 수정하지 않고**, 실행을 **Kubernetes Job 기반 비동기 아키텍처**로 외부화하여
확장성/격리/재현성/GitOps 운영성을 확보하는 것입니다.

## Quick Links
- UI 스크린샷/화면 구성: [[UI - 화면구성]]
- API 명세: [[API - Endpoints & Schemas]]
- 데이터 모델(ERD): [[ERD - Data Model]]
- 인프라 아키텍처: [[Infra Architecture]]
- 애플리케이션 아키텍처: [[App Architecture]]

## Docs in repository
- README: (레포 루트의 README 참고)
- Architecture doc: docs/architecture.md
- Ops guide: docs/ops-guide.md
- Screenshots: docs/screenshots.md