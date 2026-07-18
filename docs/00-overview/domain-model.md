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
- point_account, point_transaction
- 책임 서비스: point-service

### 6. Engagement Context
- recommendation, activity-feed, notification
- 책임 서비스: recommendation-service, activity-feed-service, notification-service

### 7. Asset Context
- media_asset
- 책임 서비스: media-service

### 8. Content Context
- navigation_menu, banner, static_page, home_section
- 책임 서비스: content-service
- 관리자용 쓰기 조합은 admin-bff, 사용자용 읽기 조합은 user-bff가 담당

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
- **PointAccount**: 포인트 잔액

### Engagement
- **UserInterestProfile**: 사용자 관심사
- **Activity**: 통합 활동 (MongoDB Document)

### Content
- **NavigationMenu**: 계층형 GNB 메뉴와 노출 순서·기간
- **Banner**: 슬롯별 배너와 노출 순서·기간
- **StaticPage**: slug 기반 정적 페이지와 발행 상태
- **HomeSection**: 홈 화면 섹션 타입·순서·노출 설정

## 도메인 이벤트 (주요)

자세한 이벤트 카탈로그는 [02-event-catalog/](../02-event-catalog/) 참고.

- AccountRegistered, UserFollowed
- OrderCreated, OrderPaid
- OOTDCreated, OOTDLiked
- PostCreated, PostLiked
- PointEarned, PointSpent
- ProductViewed, ProductWishlisted
- RepurchaseTimingPredicted
