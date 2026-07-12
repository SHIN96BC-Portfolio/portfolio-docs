# user-events Events

## 발행 토픽
`user.events`

## 이벤트 목록

### UserFollowed

**트리거:** 유저 A가 B를 팔로우

**페이로드:**
```json
{
  "eventType": "UserFollowed",
  "data": {
    "followerId": "uuid",
    "followeeId": "uuid"
  }
}
```

**구독자:**
- notification-service: 새 팔로워 알림
- recommendation-service: user_behavior_event 기록
- activity-feed-service: 활동 기록

---

