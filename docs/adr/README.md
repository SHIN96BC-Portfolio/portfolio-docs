# Architecture Decision Records (ADR)

설계 결정의 이유와 트레이드오프를 기록합니다.

## ADR 목록

- [0001 기술 스택](./0001-tech-stack.md)
- [0002 Database per Service](./0002-database-per-service.md)
- [0003 처음부터 서비스 분리 (초기 13개)](./0003-13-services-from-start.md) — Superseded by 0008
- [0004 auth-service를 OAuth Provider로](./0004-auth-as-oauth-provider.md)
- [0005 MongoDB for CQRS Read Model](./0005-mongodb-for-cqrs.md)
- [0006 recommendation-service 분리](./0006-recommendation-as-service.md)
- [0007 구현 우선순위 (Tier)](./0007-implementation-tiers.md)
- [0008 content-service를 CMS로 분리 (14개 서비스)](./0008-content-service-as-cms.md)

## ADR 작성 형식

```markdown
# ADR-XXXX: 제목

## Status
Accepted | Proposed | Deprecated | Superseded

## Context
어떤 상황/문제

## Decision
어떤 결정

## Rationale
이유

## Trade-offs
포기한 것

## Consequences
이 결정의 결과 (좋은 점, 나쁜 점)

## Alternatives Considered
다른 옵션과 비교
```
