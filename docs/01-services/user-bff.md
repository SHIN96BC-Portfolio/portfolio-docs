# user-bff

> 유저용 REST API. 여러 서비스를 조합해 클라이언트 친화적 응답 제공

## 책임 (Responsibility)

### ✅ 이 서비스가 책임지는 것
- 유저용 REST API 조합과 클라이언트 친화 응답 제공
- content-service의 GNB·배너·홈 섹션·정적 페이지를 홈/콘텐츠 화면에 맞게 조합 (설계됨, 실제 연동 미구현)

### ❌ 이 서비스가 책임지지 않는 것
- CMS 데이터와 노출 규칙 소유: content-service
- 관리자 GraphQL 진입점: admin-bff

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
없음

자세한 페이로드: [event-catalog/user-bff-events.md](../02-event-catalog/user-bff-events.md)

### 구독 이벤트
없음

## 의존성

### 동기 호출
- content-service: 홈 화면 CMS 구성 조회(설계됨, 실제 연동 미구현)
- 기타 도메인 서비스: 상품/피드/OOTD 등 화면 조합(기존 설계)

### 비동기 (이벤트)
<!-- TODO: 발행/구독 토픽 -->
- 발행: ...
- 구독: ...

### 인프라
- DB: 없음 (stateless)
- Cache: <!-- Redis 등 사용 시 명시 -->
- Storage: <!-- S3 등 사용 시 명시 -->
- External: <!-- 외부 API -->

### 포트
- HTTP: 8081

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
기본 REST API, 핵심 화면 조합 (홈, 상품, OOTD, 피드)

### Tier 2 (~Week 20)
복잡한 조합 (마이페이지, 활동 피드), 캐싱

### Tier 3 (~Week 24+)
GraphQL Federation 검토

## 트러블슈팅 / 학습 노트

<!-- TODO: 진행하며 발견한 문제와 해결 기록 -->

## 참고 자료

<!-- TODO: 외부 자료 링크 -->
