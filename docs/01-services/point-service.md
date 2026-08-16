# point-service

> 공용 마일리지 지갑 + 유형별 lot + Saga Participant + 캐시아웃 홀드

## 책임과 경계

### 담당
- 사용자당 **공용 포인트 계정** 1개 (`point_account`)
- **포인트 유형** 정책 (`point_type`: 유상/이벤트/리뷰/가입 등)
- 적립 lot·사용·만료·조정 원장 (`point_transaction`)
- 주문 Saga 포인트 예약 (`point_reservation`)
- 캐시아웃 요청·홀드 (`point_cashout_request`)
- 적립 규칙 (`point_earning_rule` → 지급 유형)

### 담당하지 않음
- 주문·결제 본거래: `commerce-service` (Saga Orchestrator)
- 사이트별 분리 지갑: 공용 전제. 귀속은 `source_type` / `source_id`
- 쿠폰: 별도 도메인

## 데이터 모델

소스: `msa-platform/services/point-service/.../V1__init.sql`  
ERD: [all-services.dbml](../04-erd/all-services.dbml)

| 테이블 | 설명 |
|--------|------|
| `point_type` | 유형 마스터. `is_cashable`, `is_refundable`, `spend_priority`, `default_expire_days` |
| `point_account` | 사용자 1지갑. 총 `balance` |
| `point_transaction` | 원장. **EARNED = 유형별 lot** (`point_type_code`, `remaining_amount`, `expires_at`) |
| `point_reservation` | 주문 사가 예약 |
| `point_cashout_request` | 출금 홀드 (`HOLDING` 시 가용에서 제외) |
| `point_earning_rule` | 적립 규칙 + 지급 `point_type_code` |
| `outbox_events` / `processed_events` | Outbox·소비 멱등 |

### 시드 유형

| code | cashable | refundable | spend_priority | 기본 만료 |
|------|----------|------------|----------------|-----------|
| `SIGNUP` | ❌ | ❌ | 10 | 365일 |
| `EVENT` | ❌ | ❌ | 20 | 90일 |
| `REVIEW` | ❌ | ❌ | 20 | 180일 |
| `INFLUENCER` | ❌ | ❌ | 25 | 365일 |
| `PAID` | ✅ | ✅ | 100 | 1825일 |

### POINT-04 — 사용 우선순위 (앱이 사용·예약·출금 시 정렬)

DB는 정책값만 두고, **쓸 때** lot을 고른다.

```text
ORDER BY expires_at ASC NULLS LAST,  -- 1) 만료 임박
         spend_priority ASC,         -- 2) 무상(낮음) → 유상(높음)
         lot.id ASC
```

출금은 위 정렬에 `is_cashable = TRUE` 필터를 추가한다.

### POINT-05 — 가용 잔액

```text
available = balance
          - Σ(point_reservation WHERE status = RESERVED)
          - Σ(point_cashout_request WHERE status = HOLDING)
```

### 주문 취소 환급

`is_refundable = TRUE` 유형의 적립분만 복구(재적립/remaining 복원) 대상.  
무상(`EVENT` 등)은 정책상 미환급이 기본.

## 이벤트 (카탈로그)

발행: PointEarned, PointSpent, PointExpired, PointReserved, PointReleased, PointCashoutRequested, …  
구독: AccountRegistered, OrderPaid, OOTDLiked, …

## 인프라

| 항목 | 값 |
|------|----|
| DB | PostgreSQL `postgres-point` |
| 마이그레이션 | Flyway V1 |

## 현재 구현 상태

**스키마·시드 반영, 애플리케이션 로직은 스켈레톤.**
