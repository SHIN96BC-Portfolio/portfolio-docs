# 서비스 인덱스

## 14개 서비스 한눈에 보기

| # | 서비스 | 책임 | DB | 포트 | 핵심 |
|---|--------|------|-----|------|------|
| 1 | [edge-gateway](./edge-gateway.md) | 라우팅, 인증 검증, Rate Limit | - | 8080 | |
| 2 | [user-bff](./user-bff.md) | 유저용 REST | - | 8081 | |
| 3 | [admin-bff](./admin-bff.md) | 관리자용 GraphQL | - | 8082 | |
| 4 | [auth-service](./auth-service.md) | 인증 + OAuth Provider | postgres-auth | 8083 | ⭐ |
| 5 | [user-service](./user-service.md) | 프로필, 팔로우 | postgres-user | 8084 | |
| 6 | [commerce-service](./commerce-service.md) | 상품/주문/마케팅 | postgres-commerce | 8085 | ⭐ |
| 7 | [point-service](./point-service.md) | 마일리지 (Saga) | postgres-point | 8086 | ⭐ |
| 8 | [fashion-service](./fashion-service.md) | OOTD, 브랜드 | postgres-fashion | 8087 | |
| 9 | [social-service](./social-service.md) | 피드, 해시태그 | postgres-social | 8088 | |
| 10 | [recommendation-service](./recommendation-service.md) | 추천 알고리즘 | postgres-recommendation | 8089 | ⭐ |
| 11 | [activity-feed-service](./activity-feed-service.md) | CQRS Read Model | mongodb | 8090 | ⭐ |
| 12 | [notification-service](./notification-service.md) | 알림 + 마케팅 자동화 | postgres-notification | 8091 | ⭐ |
| 13 | [media-service](./media-service.md) | S3 + 이미지 | postgres-media | 8092 | |
| 14 | [content-service](./content-service.md) | GNB, 배너, 정적 페이지, 홈 섹션 CMS | postgres-content | 8093 | |

⭐ = 면접 핵심 어필 서비스

## 서비스 분류

### Edge & BFF (3개)
인입 트래픽 처리 및 클라이언트 친화 응답.

- edge-gateway
- user-bff (REST)
- admin-bff (GraphQL)

### Identity (2개)
인증 및 사용자 정보 관리.

- auth-service ⭐ OAuth Provider
- user-service

### Core Domain (3개)
비즈니스 핵심 도메인.

- commerce-service ⭐
- fashion-service
- social-service

### Cross-Domain / Engagement (3개)
도메인 간 협력 및 사용자 참여 강화.

- point-service ⭐ (Saga)
- recommendation-service ⭐
- activity-feed-service ⭐ (CQRS)

### Supporting (3개)
공통 인프라 역할.

- notification-service ⭐
- media-service
- content-service

## 의존 관계 (의존성 그래프)

```
edge-gateway
   ↓
[user-bff, admin-bff]
   ↓ (동기)
[auth, user, commerce, fashion, social, point, recommendation, content, ...]
   ↓ (이벤트)
[activity-feed, notification, recommendation]
```

- 동기 호출: BFF → 도메인 서비스
- 비동기: 도메인 서비스 → 이벤트 → 구독 서비스

자세한 협력: [03-scenarios/](../03-scenarios/)
