# notification-service ⭐

> 알림 발송 + 마케팅 캠페인 자동화

## 책임 (Responsibility)

### ✅ 이 서비스가 책임지는 것
<!-- TODO: 구체적 책임 작성 -->
- ...
- ...

### ❌ 이 서비스가 책임지지 않는 것
<!-- TODO: 다른 서비스 책임 명시 -->
- ...

## 비즈니스 컨텍스트

<!-- TODO: 왜 이 서비스가 존재하는지, 어떤 비즈니스 가치를 제공하는지 -->

## 데이터 모델

### 주요 테이블

| 테이블 | 설명 |
|--------|------|
| `notification_template` | **`site_key`** + `template_id` UNIQUE. 채널·카테고리 템플릿 |
| `notification` | 발송 이력·인박스. **`site_key`**, `idempotency_key` |
| `marketing_campaign` | 마케팅 스케줄. **`site_key`**, 캠페인 멱등 키 |
| `notification_preference` | PK `(user_id, site_key, channel, category)` — 앱별 수신 설정 |
| `campaign_conversion` | 캠페인 전환 원장 (site는 campaign 경유) |
| `outbox_events` / `processed_events` | Outbox·소비 멱등 |

`site_key` ∈ `PORTFOLIO` | `COMMERCE` | `FASHION` | `SOCIAL` (NOTIF-03).  
동일 계정이라도 commerce 인박스와 fashion 인박스는 분리된다.

### ERD
- [DBML 코드](../04-erd/all-services.dbml)

## API

### Public Endpoints (Edge Gateway 경유)
<!-- TODO: 클라이언트가 호출하는 API -->

| Method | Path | Description |
|--------|------|-------------|
| ... | ... | ... |

### Internal Endpoints (서비스 간 호출용)
<!-- TODO: 다른 서비스가 호출하는 API -->

| Method | Path | Description |
|--------|------|-------------|
| ... | ... | ... |

## 이벤트

### 발행 이벤트
NotificationSent, NotificationFailed, NotificationClicked, CampaignScheduled, CampaignExecuted

자세한 페이로드: [event-catalog/notification-service-events.md](../02-event-catalog/notification-service-events.md)

### 구독 이벤트
AccountRegistered, OrderPaid, UserFollowed, PostLiked, RepurchaseTimingPredicted ⭐, ProductPriceChanged ⭐, ProductRestocked ⭐, CartAbandoned ⭐, InfluencerTierChanged

## 의존성

### 동기 호출
<!-- TODO: 이 서비스가 호출하는 다른 서비스 -->
- ...

### 비동기 (이벤트)
<!-- TODO: 발행/구독 토픽 -->
- 발행: ...
- 구독: ...

### 인프라
- DB: postgres-notification (PostgreSQL 16)
- Cache: <!-- Redis 등 사용 시 명시 -->
- Storage: <!-- S3 등 사용 시 명시 -->
- External: <!-- 외부 API -->

### 포트
- HTTP: 8091

## 핵심 시나리오

이 서비스가 참여하는 주요 시나리오:

<!-- TODO: 관련 시나리오 링크 -->
- [시나리오 1](../03-scenarios/...)
- [시나리오 2](../03-scenarios/...)

## 설계 결정

### Why 1: <!-- 결정 제목 -->
<!-- TODO: 이 결정의 이유와 트레이드오프 -->

관련 ADR: <!-- 링크 -->

## 구현 우선순위

### Tier 1 (Week 0~14)
이메일 발송 (SES 모킹), 웹훅, 알림 이력, 멱등성

### Tier 2 (~Week 20)
마케팅 캠페인 (재구매/이탈/가격), 알림 선호도, 사일런트 시간

### Tier 3 (~Week 24+)
캠페인 효과 측정 (오픈/클릭/구매), 푸시 알림, A/B 테스트

## 트러블슈팅 / 학습 노트

<!-- TODO: 진행하며 발견한 문제와 해결 기록 -->

## 참고 자료

<!-- TODO: 외부 자료 링크 -->
