# 도메인 모델

## Bounded Context

본 프로젝트는 다음 Bounded Context로 구성됩니다:

### 1. Identity Context
- account, user_profile, follow
- 책임 서비스: auth-service, user-service

### 2. Commerce Context
- product, order, payment, inventory
- 책임 서비스: commerce-service

### 3. Fashion Context
- brand, ootd, product_tag
- 책임 서비스: fashion-service

### 4. Social Context
- post, comment, like, hashtag
- 책임 서비스: social-service

### 5. Reward Context
- point_account (공용 지갑), point_type, point_transaction(유형별 lot), point_cashout_request
- 책임 서비스: point-service

### 6. Engagement Context
- recommendation, activity-feed, notification
- 책임 서비스: recommendation-service, activity-feed-service, notification-service

### 7. Asset Context
- media_asset
- 책임 서비스: media-service

### 8. Content Context
- navigation_menu, banner, static_page, home_section
- **site_key** (`PORTFOLIO`/`COMMERCE`/`FASHION`/`SOCIAL`), locale(`ko`/`en`/`ja`), draft/published 분리, page_key+section_key 슬롯
- 책임 서비스: content-service
- 관리자용 쓰기 조합은 admin-bff, 사용자용 읽기 조합은 user-bff가 담당
- FE(포트폴리오)는 `HomeSection` / `SectionConfig` 계약으로 public 섹션을 소비 (MSW mock → 추후 user-bff)

### 9. Notification Context (사이트별 인박스)
- notification, notification_template, marketing_campaign, notification_preference
- **site_key**로 앱별 인박스·수신설정·캠페인 분리 (계정은 auth 공유)
- 책임 서비스: notification-service

## Context Map (논리적 관계)

```
┌─────────────┐
│  Identity   │
│ (auth+user) │
└──────┬──────┘
       │ user_id (논리참조)
       │
       ↓
┌──────────────────────────────────────────┐
│  Commerce, Fashion, Social, Reward       │
│  (모두 user_id로 사용자 참조)            │
└──────────────────────────────────────────┘
       │
       │ 이벤트 발행
       ↓
┌──────────────────────────────────────────┐
│  Engagement                              │
│  - recommendation (모든 이벤트 구독)     │
│  - activity-feed (CQRS Read Model)       │
│  - notification (마케팅 자동화)          │
└──────────────────────────────────────────┘
```

## Aggregate Roots

### Identity
- **Account**: 인증 정보
- **UserProfile**: 프로필 (account_id로 연결)

### Commerce
- **Product**: 상품
- **Order**: 주문 (OrderItem 포함)
- **Payment**: 결제
- **Wishlist**: 위시리스트
- **Cart**: 장바구니

### Fashion
- **Brand**: 브랜드
- **OOTD**: 코디 (이미지, 태깅 포함)

### Social
- **Post**: 게시물 (댓글, 좋아요)
- **Hashtag**: 해시태그

### Reward
- **PointAccount**: 사용자 공용 지갑 (총잔액)
- **PointType**: 유형 마스터 (`is_cashable`, `is_refundable`, `spend_priority`)
- **PointTransaction**: EARNED lot(유형·만료·잔여) + 사용/만료 원장. 사용 시 앱이 만료→우선순위로 선택
- **PointCashoutRequest**: 캐시아웃 홀드
- **PointReservation**: 주문 Saga 예약

### Engagement
- **UserInterestProfile**: 사용자 관심사
- **Activity**: 통합 활동 (MongoDB Document)

### Content
- **NavigationMenu**: 계층형 GNB (`site_key`, `locale`, `link_url`, 노출 순서·기간)
- **Banner**: 슬롯별 배너 (`site_key`, `media_asset_id` 논리 참조 + URL 스냅샷)
- **StaticPage**: `site_key`+`slug`+`locale` 정적 페이지. draft/published 본문·`page_key`·version
- **HomeSection**: 사이트·페이지별 섹션 슬롯 (`site_key`+`page_key`+`section_key`+`locale`). draft/published config

### Notification
- **Notification** / **NotificationPreference**: `site_key`별 인박스·수신 설정
- **MarketingCampaign**: `site_key`별 마케팅 스케줄

## 도메인 이벤트 (주요)

자세한 이벤트 카탈로그는 [02-event-catalog/](../02-event-catalog/) 참고.

- AccountRegistered, UserFollowed
- OrderCreated, OrderPaid
- OOTDCreated, OOTDLiked
- PostCreated, PostLiked
- PointEarned, PointSpent
- ProductViewed, ProductWishlisted
- RepurchaseTimingPredicted
