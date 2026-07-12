# 시나리오 01: 포인트로 주문하기 (Saga)

> 분산 트랜잭션의 정석 - Orchestration Saga로 주문 + 포인트 차감 처리

## 비즈니스 목표

<!-- TODO: 이 시나리오가 해결하는 비즈니스 문제 -->

## 참여 서비스

| 서비스 | 역할 |
|--------|------|
| commerce-service (Orchestrator)
| point-service (Participant)
| notification-service |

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
