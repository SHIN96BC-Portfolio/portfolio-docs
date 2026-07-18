# Event Catalog

## 토픽 구조

| 토픽 | 발행자 | 설명 |
|------|--------|------|
| auth.events | auth-service | 인증 관련 |
| user.events | user-service | 프로필/팔로우 |
| commerce.events | commerce-service | 상품/주문 |
| fashion.events | fashion-service | OOTD/브랜드 |
| social.events | social-service | 게시물/해시태그 |
| point.events | point-service | 마일리지 |
| recommendation.events | recommendation-service | 추천 결과 |
| notification.events | notification-service | 알림 |
| media.events | media-service | 미디어 |
| content.events | content-service | CMS (예약, 이벤트 명세 미정) |
| saga.commands | Saga Orchestrator | Saga 커맨드 |
| saga.replies | Saga Participant | Saga 응답 |

## 파티션 전략

- userId / accountId 기반 파티셔닝 (같은 유저 이벤트 순서 보장)
- 파티션 수: 3 (단일 브로커지만 미래 대비)
- 메시지 보존: 7일
- DLQ: 토픽명.dlq

## 이벤트 명세 (서비스별)

- [auth-events.md](./auth-events.md)
- [user-events.md](./user-events.md)
- [commerce-events.md](./commerce-events.md)
- [fashion-events.md](./fashion-events.md)
- [social-events.md](./social-events.md)
- [point-events.md](./point-events.md)
- [recommendation-events.md](./recommendation-events.md)
- [notification-events.md](./notification-events.md)
- [media-events.md](./media-events.md)
- [saga-commands.md](./saga-commands.md) ⭐
- [pub-sub-matrix.md](./pub-sub-matrix.md) - 전체 매트릭스

## 이벤트 버저닝 전략

- backward compatible 변경만 허용
- 필드 추가 OK (구독자가 모르는 필드 무시)
- 필드 제거 X
- 필드 의미 변경 X
- 변경 필요 시: 신규 이벤트 타입 (예: UserFollowedV2)

## 공통 이벤트 메타데이터

모든 이벤트는 다음 메타데이터 포함:

```json
{
  "eventId": "uuid",
  "eventType": "EventName",
  "eventVersion": 1,
  "occurredAt": "2026-04-28T10:00:00Z",
  "traceId": "trace-uuid",
  "data": { /* 도메인 데이터 */ }
}
```
