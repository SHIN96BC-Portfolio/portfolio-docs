# Architecture Overview

## 시스템 전체 구성

```
┌─ Edge Layer ──────────────────────────────────────┐
│  edge-gateway                                      │
│  - JWT 검증, Rate Limiting, 라우팅                  │
└────────────────────────────────────────────────────┘
                       ↓
┌─ BFF Layer ───────────────────────────────────────┐
│  user-bff (REST)    admin-bff (GraphQL)            │
└────────────────────────────────────────────────────┘
                       ↓
┌─ Auth (OAuth Provider 컨셉) ⭐ ────────────────────┐
│  auth-service                                       │
│   - 자체 인증 (email/password)                       │
│   - OAuth Client (카카오 로그인 받기)                 │
│   - OAuth Provider (다른 서비스에 인증 제공)          │
└────────────────────────────────────────────────────┘
                       ↓
┌─ Domain Services ─────────────────────────────────┐
│  user-service       commerce-service               │
│  fashion-service    social-service                 │
│  point-service      recommendation-service ⭐      │
│  activity-feed (MongoDB)                           │
│  notification-service   media-service              │
│  content-service (CMS)                              │
└────────────────────────────────────────────────────┘
```

## 핵심 설계 원칙

### 1. Database per Service
각 서비스가 자기 DB 인스턴스 소유. 서비스 경계를 넘는 FK 금지.

- PostgreSQL × 10 (auth, user, commerce, point, fashion, social, recommendation, notification, media, content)
- MongoDB × 1 (activity-feed)
- Redis × 1 (분산 락, 캐시, 토큰 블랙리스트)

### 2. Event-Driven Architecture
서비스 간 통신은 비동기 이벤트 (Kafka).

### 3. Outbox Pattern
이벤트 발행 안정성 보장. 모든 서비스에 적용.

### 4. Saga Pattern
분산 트랜잭션은 Orchestration Saga로 처리. (포인트로 주문하기)

### 5. CQRS
쓰기 측(RDB) + 읽기 측(MongoDB) 분리. activity-feed가 read model.

### 6. Polyglot Persistence
도메인 특성에 맞는 DB 선택.

## 기술 스택

| Layer | Technology |
|-------|------------|
| Backend | Java 21, Spring Boot 3.x |
| Frontend | Next.js, TypeScript, Tailwind |
| Database | PostgreSQL 16, MongoDB 7, Redis 7 |
| Messaging | Apache Kafka (KRaft) |
| Container | Docker, k3s (deployment) |
| IaC | Terraform |
| CI/CD | GitHub Actions |
| Observability | Tempo, Loki, Prometheus, Grafana |
| Cloud | AWS Lightsail + Vercel (FE) |

자세한 내용: [tech-stack.md](./docs/00-overview/tech-stack.md)

## 도메인 협력 시나리오

본 프로젝트의 핵심은 **도메인이 협력해서 실서비스 알고리즘을 구현**하는 것입니다.

### 시나리오 예시

1. **재구매 알림**: commerce가 구매 패턴 분석 → notification이 알림 발송
2. **상품 추천**: 모든 서비스 행동 이벤트 → recommendation이 통합 프로파일링
3. **OOTD → 커머스**: fashion의 상품 태깅 → 클릭/구매 추적 → 인플루언서 보상
4. **CQRS 활동 피드**: 모든 도메인 이벤트 → activity-feed가 통합 read model 구축

자세한 시나리오: [docs/03-scenarios/](./docs/03-scenarios/)

## ERD

[전체 ERD - dbdiagram.io](https://dbdiagram.io/...) <!-- TODO -->

서비스별 ERD: [docs/04-erd/](./docs/04-erd/)

## 진화 계획 (Tier)

본 프로젝트는 점진적 구현 전략을 따릅니다:

- **Tier 1 (14주)**: 핵심 MSA 패턴 + 기본 알고리즘
- **Tier 2 (~20주)**: 마케팅 자동화 확장
- **Tier 3 (~24주)**: 고도화 + A/B 테스트

자세한 계획: [evolution.md](./docs/00-overview/evolution.md)
