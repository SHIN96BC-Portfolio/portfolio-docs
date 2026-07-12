# saga-commands Events

## 발행 토픽
`saga-commands.events`

## 이벤트 목록

### 포인트로 주문하기 Saga

**트리거:** 주문 + 포인트 사용 요청

**페이로드:**
```json
Step 1: PointReservationRequested (commerce → point)
{
  "sagaId": "uuid",
  "sagaType": "ORDER_WITH_POINTS",
  "step": "RESERVE_POINTS",
  "data": {
    "userId": "uuid",
    "amount": 5000,
    "orderId": "12345"
  }
}

Step 2: PointReserved or PointReservationFailed (point → commerce)
{
  "sagaId": "uuid",
  "step": "RESERVE_POINTS",
  "result": "SUCCESS" or "FAILED",
  "data": { ... }
}

Step 3: PaymentRequested (commerce → 외부 PG)
Step 4: PaymentCompleted (외부 PG → commerce)
Step 5: PointConfirmed (commerce → point)
또는 보상: PointReleased (commerce → point)
```

**구독자:**
자세한 흐름: [03-scenarios/01-order-with-points-saga.md](../03-scenarios/01-order-with-points-saga.md)

---

