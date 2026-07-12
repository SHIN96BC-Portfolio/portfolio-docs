# point-events Events

## 발행 토픽
`point.events`

## 이벤트 목록

### PointEarned

**트리거:** 포인트 적립

**페이로드:**
```json
{
  "eventType": "PointEarned",
  "data": {
    "userId": "uuid",
    "amount": 350,
    "balanceAfter": 1350,
    "sourceType": "ORDER",
    "sourceId": "order-12345"
  }
}
```

**구독자:**
- activity-feed-service

---

### PointReserved (Saga 응답)

**트리거:** 포인트 차감 예약 성공

**페이로드:**
```json
{
  "sagaId": "uuid",
  "step": "RESERVE_POINTS",
  "result": "SUCCESS",
  "data": { "reservationId": "uuid" }
}
```

**구독자:**
- commerce-service (Saga Orchestrator)

---

