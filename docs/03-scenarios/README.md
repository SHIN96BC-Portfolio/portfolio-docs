# 협력 시나리오

본 프로젝트의 핵심은 **도메인 간 협력**으로 실서비스 알고리즘을 구현하는 것.

## 시나리오 목록

| # | 시나리오 | 협력 도메인 | 패턴 |
|---|---------|------------|------|
| 01 | [포인트로 주문하기 (Saga)](./01-order-with-points-saga.md) ⭐⭐⭐ | commerce ↔ point | Saga, Outbox |
| 02 | [재구매 알림](./02-repurchase-reminder.md) ⭐⭐ | commerce → notification | 이벤트 + 스케줄러 |
| 03 | [상품 추천 알고리즘](./03-product-recommendation.md) ⭐⭐ | 모든 → recommendation | CQRS |
| 04 | [OOTD → 커머스 연동](./04-ootd-to-commerce.md) | fashion ↔ commerce ↔ point | 이벤트 협력 |
| 05 | [장바구니 이탈 복구](./05-cart-abandonment.md) | commerce → notification | 스케줄러 |
| 06 | [가격 인하 알림](./06-price-drop-alert.md) | commerce → notification | 위시리스트 활용 |
| 07 | [인플루언서 프로모션](./07-influencer-promotion.md) | recommendation ↔ point ↔ user | 통계 + 보상 |
| 08 | [통합 활동 피드 (CQRS)](./08-activity-feed-cqrs.md) ⭐⭐ | 모든 → activity-feed | CQRS Read Model |

## 면접 핵심 시나리오 TOP 3

1. **#01 포인트로 주문하기 (Saga)** - 분산 트랜잭션 어필
2. **#02 재구매 알림** - 실서비스 마케팅 알고리즘
3. **#08 통합 활동 피드 (CQRS)** - 데이터 일관성 + 비정규화

이 3개만 깊이 있게 설명할 수 있어도 면접 통과.
