# 시나리오 08: 통합 활동 피드 (CQRS)

> 모든 도메인 이벤트를 비정규화하여 사용자별 통합 활동 피드 제공

## 비즈니스 목표

<!-- TODO: 이 시나리오가 해결하는 비즈니스 문제 -->

## 참여 서비스

| 서비스 | 역할 |
|--------|------|
| 모든 도메인 (이벤트 발행)
| activity-feed-service (Read Model 구축, MongoDB) |

## 흐름

<!-- TODO: 단계별 흐름 작성 -->

### Step 1: ...

### Step 2: ...

### Step 3: ...

## 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant User
    participant BFF
    participant ServiceA
    participant ServiceB
    
    User->>BFF: 요청
    BFF->>ServiceA: ...
    ServiceA->>ServiceB: ...
```

## 데이터 흐름

<!-- TODO: 어떤 데이터가 어떻게 흐르는지 -->

## 장애 시나리오 / 보상

<!-- TODO: 실패 시 처리 -->

## 면접 어필 포인트

### Q: ...?
A: ...

### Q: ...?
A: ...

## 관련 자료

- [관련 서비스 1](../01-services/...)
- [관련 이벤트](../02-event-catalog/...)
- [관련 알고리즘](../05-algorithms/...)
