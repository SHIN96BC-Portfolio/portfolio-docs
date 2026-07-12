# commerce-events Events

## 발행 토픽
`commerce.events`

## 이벤트 목록

### OrderCreated

**트리거:** 주문 생성 (PENDING 상태)

**페이로드:**
```json
{
  "eventType": "OrderCreated",
  "data": {
    "orderId": "12345",
    "userId": "uuid",
    "totalAmount": 35000,
    "items": [...]
  }
}
```

**구독자:**
- activity-feed-service

---

### OrderPaid

**트리거:** 결제 완료

**페이로드:**
```json
{
  "eventType": "OrderPaid",
  "data": {
    "orderId": "12345",
    "userId": "uuid",
    "paidAmount": 35000,
    "items": [...]
  }
}
```

**구독자:**
- point-service: 1% 적립
- notification-service: 주문 확인 이메일
- activity-feed-service: 활동 기록
- recommendation-service: 구매 패턴 입력

---

### ProductViewed ⭐

**트리거:** 상품 상세 조회 (추천 알고리즘 입력)

**페이로드:**
```json
{
  "eventType": "ProductViewed",
  "data": {
    "userId": "uuid",
    "productId": "...",
    "sessionId": "uuid",
    "referrer": "..."
  }
}
```

**구독자:**
- recommendation-service: user_behavior_event 기록

---

### RepurchaseTimingPredicted ⭐

**트리거:** 스케줄러: 재구매 시점이 다가온 사용자 발견

**페이로드:**
```json
{
  "eventType": "RepurchaseTimingPredicted",
  "data": {
    "userId": "uuid",
    "productId": "...",
    "predictedAt": "2026-03-31",
    "confidenceScore": 0.94
  }
}
```

**구독자:**
- notification-service: 재구매 알림 캠페인 생성

---

### CartAbandoned

**트리거:** 스케줄러: N시간 이상 결제 안 한 장바구니 발견

**페이로드:**
```json
{
  "eventType": "CartAbandoned",
  "data": {
    "userId": "uuid",
    "cartItems": [...]
  }
}
```

**구독자:**
- notification-service: 이탈 복구 캠페인

---

### ProductPriceChanged

**트리거:** 상품 가격 변경

**페이로드:**
```json
{
  "eventType": "ProductPriceChanged",
  "data": {
    "variantId": "...",
    "oldPrice": 50000,
    "newPrice": 35000
  }
}
```

**구독자:**
- notification-service: 위시리스트 사용자에게 가격 인하 알림

---

