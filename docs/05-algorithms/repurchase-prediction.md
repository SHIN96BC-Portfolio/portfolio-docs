# 재구매 예측 알고리즘

> 쿠팡의 "매달 사는 상품" 알림 같은 기능 구현

## 비즈니스 목표

사용자가 정기적으로 구매하는 상품을 분석하여, 다음 구매 시점에 자동 알림을 발송합니다.

**예시:**
- 샴푸를 평균 30일마다 구매하는 유저 → 27일째에 "곧 다 떨어질 시기예요" 알림
- 강아지 사료를 60일마다 → 55일째 알림

## 알고리즘 단계

### 1단계: 구매 패턴 데이터 수집

`commerce-service`가 `OrderPaid` 이벤트마다 다음을 실행:

```
사용자 A가 상품 X 구매 (3월 1일)
↓
product_purchase_pattern (user_id=A, product_id=X) UPSERT:
- purchase_count++
- last_purchased_at = 2026-03-01
- 만약 purchase_count >= 2:
    이전 구매와의 간격 계산
    intervals 리스트에 추가
```

### 2단계: 평균 구매 주기 계산

`purchase_count >= 3`일 때부터 패턴 분석 시작:

```python
# 의사코드
intervals = [구매 간격들]  # 예: [28, 30, 32, 29] (일)

avg_interval = mean(intervals)        # 29.75
std_interval = stddev(intervals)      # 1.71

# 신뢰도 계산 (표준편차가 작을수록 신뢰도 ↑)
confidence = max(0, 1 - (std_interval / avg_interval))
# 예: 1 - (1.71 / 29.75) = 0.94 (94% 신뢰도)
```

### 3단계: 다음 구매 시점 예측

```
predicted_next_purchase_at = last_purchased_at + avg_interval일

예시:
last_purchased_at = 2026-03-01
avg_interval = 30
→ predicted_next_purchase_at = 2026-03-31
```

### 4단계: 알림 발송 (배치)

`commerce-service`의 스케줄러 (매일 새벽 3시):

```sql
-- 3일 이내 구매 예정 + 신뢰도 50% 이상 + 마지막 알림 후 25일 이상
SELECT user_id, product_id, predicted_next_purchase_at
FROM product_purchase_pattern
WHERE predicted_next_purchase_at BETWEEN NOW() AND NOW() + INTERVAL '3 days'
  AND confidence_score >= 0.5
  AND (last_notified_at IS NULL 
       OR last_notified_at < NOW() - INTERVAL '25 days')
```

각 결과에 대해:

```
1. RepurchaseTimingPredicted 이벤트 발행 (Kafka)
2. product_purchase_pattern.last_notified_at 업데이트
```

### 5단계: notification-service가 마케팅 캠페인 생성

`notification-service`가 `RepurchaseTimingPredicted` 이벤트 구독:

```
1. notification_preference 확인 (사용자가 마케팅 알림 허용?)
2. marketing_campaign INSERT (status='SCHEDULED')
   - campaign_type='REPURCHASE_REMINDER'
   - target_user_id
   - target_resource_id=product_id
   - scheduled_at=NOW()
3. 즉시 또는 quiet_hours 회피하여 발송
4. notification INSERT (이메일/푸시 발송 기록)
5. NotificationSent 이벤트 발행
```

### 6단계: 활동 피드 기록

`activity-feed-service`가 모든 알림 이벤트 구독해서 사용자 활동 기록.

## 알고리즘 개선 방향 (Tier 2~3)

### 개선 1: 사용자별 알림 시점 학습
- 일부 사용자는 "다 떨어진 후 구매" 패턴
- 일부는 "여유 있게 미리 구매" 패턴
- 사용자별 평균 간격에 대한 알림 타이밍 학습

### 개선 2: 시즌성 보정
- 여름에만 구매하는 선크림 → 매년 5월에 알림
- 시간 시리즈 분석

### 개선 3: 가격 변동 통합
- 알림 시점에 마침 할인 중이면 강한 추천
- 평소 가격이면 단순 알림

### 개선 4: 카테고리 평균 활용
- "이 카테고리 사람들은 보통 3주마다 구매" 평균
- 신규 사용자(구매 횟수 적음)에게도 적용

## 면접 어필 포인트

### "이 알고리즘이 MSA에서 왜 의미 있어요?"

도메인 분리:
- commerce: 구매 데이터 + 패턴 분석 (자기 도메인)
- notification: 알림 발송 (자기 도메인)
- 둘이 이벤트로 협력

만약 모놀리식이면:
- commerce에서 직접 이메일 발송
- commerce가 SMTP 설정, 알림 선호도 등 다 알아야 함
- 책임 흐려짐

MSA로 분리하니:
- commerce는 "구매 패턴 분석" 만 책임
- 알림 방식 변경은 notification에서만
- 새 채널(SMS 등) 추가도 notification 안에서만

### "데이터 일관성은?"

- OrderPaid 이벤트 = Outbox 패턴으로 안정 발행
- product_purchase_pattern은 Eventually Consistent
- 알림 발송 실패해도 다음 배치에서 재시도
- 멱등성 보장 (last_notified_at 체크)

### "확장성은?"

- 사용자 100만 명 × 평균 50개 상품 = 5천만 row
- product_purchase_pattern 인덱스: (predicted_next_purchase_at)
- 부분 인덱스로 효율화
- 분석은 별도 배치 (실시간 부담 X)

## 관련 자료

- [재구매 알림 시나리오](../03-scenarios/02-repurchase-reminder.md)
- [commerce-service 문서](../01-services/commerce-service.md)
- [notification-service 문서](../01-services/notification-service.md)
