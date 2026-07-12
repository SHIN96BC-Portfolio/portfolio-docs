# activity-feed-service ⭐

> CQRS Read Model. 모든 도메인 이벤트를 비정규화하여 통합 활동 피드 제공.

## 책임 (Responsibility)

### ✅ 이 서비스가 책임지는 것
<!-- TODO: 구체적 책임 작성 -->
- ...
- ...

### ❌ 이 서비스가 책임지지 않는 것
<!-- TODO: 다른 서비스 책임 명시 -->
- ...

## 비즈니스 컨텍스트

<!-- TODO: 왜 이 서비스가 존재하는지, 어떤 비즈니스 가치를 제공하는지 -->

## 데이터 모델

### 주요 테이블
<!-- TODO: 핵심 테이블 한 줄씩 설명 -->

| 테이블 | 설명 |
|--------|------|
| ... | ... |

### ERD
- [전체 ERD - dbdiagram.io](https://dbdiagram.io/...) <!-- TODO -->
- [DBML 코드](../04-erd/all-services.dbml)

## API

### Public Endpoints (Edge Gateway 경유)
<!-- TODO: 클라이언트가 호출하는 API -->

| Method | Path | Description |
|--------|------|-------------|
| ... | ... | ... |

### Internal Endpoints (서비스 간 호출용)
<!-- TODO: 다른 서비스가 호출하는 API -->

| Method | Path | Description |
|--------|------|-------------|
| ... | ... | ... |

## 이벤트

### 발행 이벤트
없음 (read-only)

자세한 페이로드: [event-catalog/activity-feed-service-events.md](../02-event-catalog/activity-feed-service-events.md)

### 구독 이벤트
OrderCreated, OrderPaid, OOTDCreated, OOTDLiked, PostCreated, PostLiked, PointEarned, UserFollowed, ProductWishlisted, InfluencerTierChanged

## 의존성

### 동기 호출
<!-- TODO: 이 서비스가 호출하는 다른 서비스 -->
- ...

### 비동기 (이벤트)
<!-- TODO: 발행/구독 토픽 -->
- 발행: ...
- 구독: ...

### 인프라
- DB: mongodb (Activity Feed DB)
- Cache: <!-- Redis 등 사용 시 명시 -->
- Storage: <!-- S3 등 사용 시 명시 -->
- External: <!-- 외부 API -->

### 포트
- HTTP: 8090

## 핵심 시나리오

이 서비스가 참여하는 주요 시나리오:

<!-- TODO: 관련 시나리오 링크 -->
- [시나리오 1](../03-scenarios/...)
- [시나리오 2](../03-scenarios/...)

## 설계 결정

### Why 1: <!-- 결정 제목 -->
<!-- TODO: 이 결정의 이유와 트레이드오프 -->

관련 ADR: <!-- 링크 -->

## 구현 우선순위

### Tier 1 (Week 0~14)
주요 이벤트 구독, 활동 문서 생성, 시간순 조회, 멱등성 보장

### Tier 2 (~Week 20)
타입별 필터, 가시성 제어 (PUBLIC/PRIVATE/FOLLOWERS), 이벤트 누락 복구

### Tier 3 (~Week 24+)
개인화 피드 (read-time)

## 트러블슈팅 / 학습 노트

<!-- TODO: 진행하며 발견한 문제와 해결 기록 -->

## 참고 자료

<!-- TODO: 외부 자료 링크 -->
