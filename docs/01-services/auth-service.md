# auth-service ⭐

> 인증 + OAuth 2.0 Provider. 자체 Identity Provider 역할.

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
AccountRegistered, AccountEmailVerified, AccountSuspended, OAuthClientGranted

자세한 페이로드: [event-catalog/auth-service-events.md](../02-event-catalog/auth-service-events.md)

### 구독 이벤트
없음 (진입점)

## 의존성

### 동기 호출
<!-- TODO: 이 서비스가 호출하는 다른 서비스 -->
- ...

### 비동기 (이벤트)
<!-- TODO: 발행/구독 토픽 -->
- 발행: ...
- 구독: ...

### 인프라
- DB: postgres-auth (PostgreSQL 16)
- Cache: <!-- Redis 등 사용 시 명시 -->
- Storage: <!-- S3 등 사용 시 명시 -->
- External: <!-- 외부 API -->

### 포트
- HTTP: 8083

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
이메일/비밀번호 인증, JWT 발급, 카카오 OAuth 클라이언트, 리프레시 토큰

### Tier 2 (~Week 20)
OAuth 2.0 Provider (Authorization Code Flow), 외부 클라이언트 등록

### Tier 3 (~Week 24+)
OIDC 확장 (ID Token), 2FA, 로그인 이상 감지

## 트러블슈팅 / 학습 노트

<!-- TODO: 진행하며 발견한 문제와 해결 기록 -->

## 참고 자료

<!-- TODO: 외부 자료 링크 -->
