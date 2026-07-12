# 시나리오 07: 인플루언서 프로모션

> 활발한 사용자 자동 발굴 → 등급 부여 → 자동 보상

## 비즈니스 목표

<!-- TODO: 이 시나리오가 해결하는 비즈니스 문제 -->

## 참여 서비스

| 서비스 | 역할 |
|--------|------|
| user-service (팔로우 카운터)
| recommendation-service (인플루언서 분석)
| point-service (보너스 지급) |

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
