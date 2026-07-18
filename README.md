# MSA Portfolio Project

> 실서비스 수준 마케팅/추천 알고리즘이 도메인 협력으로 동작하는 MSA

## 🎯 핵심 어필

- ✅ 14개 마이크로서비스 (Database per Service)
- ✅ 이벤트 드리븐 아키텍처 (Apache Kafka)
- ✅ **분산 트랜잭션 (Saga Pattern)** - 포인트로 주문하기
- ✅ **CQRS** - 통합 활동 피드 (MongoDB)
- ✅ **Outbox Pattern** - 이벤트 발행 안정성
- ✅ **OAuth 2.0 Provider** - 자체 Identity Provider
- ✅ **실서비스 알고리즘**:
  - 재구매 알림 (구매 패턴 분석)
  - 상품 추천 (협업 필터링)
  - 장바구니 이탈 복구
  - 가격 인하 알림
  - 인플루언서 분석

## 🏗️ 아키텍처

[전체 ERD - dbdiagram.io](https://dbdiagram.io/...) <!-- TODO: 링크 추가 -->

![Architecture Diagram](./docs/architecture-overview.png) <!-- TODO: 이미지 추가 -->

## 📚 문서

### 핵심 문서
- 📋 [전체 아키텍처](./ARCHITECTURE.md)
- 🎯 [프로젝트 비전](./docs/00-overview/vision.md)
- 🛠️ [기술 스택](./docs/00-overview/tech-stack.md)
- 🗺️ [도메인 모델](./docs/00-overview/domain-model.md)
- 📈 [구현 로드맵 (Tier별)](./docs/00-overview/evolution.md)

### 서비스별 문서 (14개)

| # | 서비스 | 핵심 책임 | 문서 |
|---|--------|-----------|------|
| 1 | edge-gateway | 라우팅, JWT 검증, Rate Limiting | [📄](./docs/01-services/edge-gateway.md) |
| 2 | user-bff | 유저용 REST API 조합 | [📄](./docs/01-services/user-bff.md) |
| 3 | admin-bff | 관리자용 GraphQL | [📄](./docs/01-services/admin-bff.md) |
| 4 | auth-service ⭐ | 인증 + OAuth Provider | [📄](./docs/01-services/auth-service.md) |
| 5 | user-service | 프로필, 팔로우 관계 | [📄](./docs/01-services/user-service.md) |
| 6 | commerce-service ⭐ | 상품/주문/구매 패턴 | [📄](./docs/01-services/commerce-service.md) |
| 7 | point-service ⭐ | 마일리지 (Saga 참여) | [📄](./docs/01-services/point-service.md) |
| 8 | fashion-service | OOTD, 브랜드, 상품 태깅 | [📄](./docs/01-services/fashion-service.md) |
| 9 | social-service | 피드, 좋아요, 해시태그 | [📄](./docs/01-services/social-service.md) |
| 10 | recommendation-service ⭐ | 추천 알고리즘 | [📄](./docs/01-services/recommendation-service.md) |
| 11 | activity-feed-service ⭐ | CQRS Read Model | [📄](./docs/01-services/activity-feed-service.md) |
| 12 | notification-service ⭐ | 마케팅 자동화 | [📄](./docs/01-services/notification-service.md) |
| 13 | media-service | S3 + 이미지 메타 | [📄](./docs/01-services/media-service.md) |
| 14 | content-service | GNB, 배너, 정적 페이지, 홈 섹션 CMS | [📄](./docs/01-services/content-service.md) |

### 핵심 시나리오
- 🔄 [Saga: 포인트로 주문하기](./docs/03-scenarios/01-order-with-points-saga.md)
- 🔁 [재구매 알림 (쿠팡 스타일)](./docs/03-scenarios/02-repurchase-reminder.md) ⭐
- 🎯 [상품 추천 알고리즘](./docs/03-scenarios/03-product-recommendation.md)
- 👗 [OOTD → 커머스 연동](./docs/03-scenarios/04-ootd-to-commerce.md)
- 🛒 [장바구니 이탈 복구](./docs/03-scenarios/05-cart-abandonment.md)
- 💰 [가격 인하 알림](./docs/03-scenarios/06-price-drop-alert.md)
- 🌟 [인플루언서 프로모션](./docs/03-scenarios/07-influencer-promotion.md)
- 📰 [통합 활동 피드 (CQRS)](./docs/03-scenarios/08-activity-feed-cqrs.md)

### 알고리즘 상세
- 📊 [추천 알고리즘](./docs/05-algorithms/recommendation-algorithm.md)
- ⏰ [재구매 예측](./docs/05-algorithms/repurchase-prediction.md)
- 🌟 [인플루언서 스코어링](./docs/05-algorithms/influencer-scoring.md)
- 📈 [피드 랭킹](./docs/05-algorithms/feed-ranking.md)
- #️⃣ [해시태그 트렌딩](./docs/05-algorithms/hashtag-trending.md)

### 의사결정 기록 (ADR)
- [0001 기술 스택](./docs/adr/0001-tech-stack.md)
- [0002 Database per Service](./docs/adr/0002-database-per-service.md)
- [0003 처음부터 서비스 분리 (초기 13개)](./docs/adr/0003-13-services-from-start.md) — Superseded by 0008
- [0004 auth-service를 OAuth Provider로](./docs/adr/0004-auth-as-oauth-provider.md)
- [0005 MongoDB for CQRS Read Model](./docs/adr/0005-mongodb-for-cqrs.md)
- [0006 recommendation-service 분리](./docs/adr/0006-recommendation-as-service.md)
- [0007 구현 우선순위 (Tier)](./docs/adr/0007-implementation-tiers.md)
- [0008 content-service를 CMS로 분리](./docs/adr/0008-content-service-as-cms.md)

## 🚀 시작하기

```bash
# 전체 인프라 띄우기
docker-compose up -d

# 각 서비스 빌드
./gradlew build

# 동작 확인
curl http://localhost:8080/health
```

<!-- TODO: 상세 셋업 가이드 작성 -->

## 📺 시연

<!-- TODO: 시연 영상 링크 추가 -->
- 📹 시연 영상 (5분)
- 🌐 라이브 데모

## 📅 진행 상황

| Tier | 범위 | 상태 |
|------|------|------|
| Tier 1 | 핵심 MSA 패턴 + 기본 알고리즘 | 진행 중 |
| Tier 2 | 마케팅 자동화 확장 | 예정 |
| Tier 3 | 고도화 알고리즘 + A/B 테스트 | 예정 |

자세한 로드맵: [Evolution](./docs/00-overview/evolution.md)
