# 상품 추천 알고리즘

> 함께 본/산 상품 기반 협업 필터링 + 사용자 관심사 기반 콘텐츠 필터링

## Tier 1: 단순 협업 필터링

### "함께 본 상품" 추천

**입력 데이터:** `user_behavior_event` (ProductViewed 이벤트)

**처리:**
```
매시간 배치:
1. 지난 N일간 사용자별 본 상품 리스트 추출
2. 같은 세션에서 본 상품 쌍 카운트
3. product_co_occurrence 테이블 UPSERT
   - (productA, productB, VIEWED_TOGETHER, count)
```

**조회 시:**
```sql
SELECT co_product_id
FROM product_co_occurrence
WHERE product_id = ? AND co_type = 'VIEWED_TOGETHER'
ORDER BY co_count DESC
LIMIT 10;
```

### "함께 산 상품" 추천

OrderPaid 이벤트로 동일하게 처리하되 `BOUGHT_TOGETHER` 타입.

## Tier 2: 사용자 관심사 기반

### user_interest_profile 집계

**입력:** 모든 도메인의 행동 이벤트

**처리:**
```
- ProductViewed → 카테고리/브랜드 점수 +1
- ProductLiked → +3
- ProductWishlisted → +5
- ProductPurchased → +10
- OOTDViewed → 스타일 태그 +1
- OOTDLiked → 브랜드 +3
- PostLiked → 해시태그 +1
```

집계 결과:
```json
{
  "favorite_brands": [
    {"brand_id": 1, "score": 85.5},
    {"brand_id": 7, "score": 42.3}
  ],
  "favorite_categories": [...],
  "price_range_preferred": 35000
}
```

### 개인화 추천

```
사용자 A의 추천 = (
  user_interest_profile.favorite_brands의 상품 +
  user_interest_profile.favorite_categories의 상품 +
  최근 본 상품의 co_occurrence 상품
) × 가격대 필터 - 이미 본 상품
```

## Tier 3: 고도화

### A/B 테스트 인프라
- recommendation_experiment 테이블
- 사용자별 variant 할당
- 결과 비교 (CTR, 전환율)

### 페르소나 분류
- ML로 사용자 행동 패턴 분류
- "FASHION_LOVER", "BARGAIN_HUNTER" 등

## 면접 어필

### "왜 별도 서비스로 분리?"
- 추천 데이터가 너무 큼 (모든 행동 이벤트)
- 다른 서비스 부담 X
- 알고리즘 독립적 발전
- A/B 테스트 격리

### "성능은?"
- 추천 결과는 Redis 캐싱 (TTL 1시간)
- 배치는 별도 컨슈머
- 실시간 부담 X
