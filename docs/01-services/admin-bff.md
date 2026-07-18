# admin-bff

> 관리자용 GraphQL API. DataLoader로 N+1 방지

## 책임 (Responsibility)

### ✅ 이 서비스가 책임지는 것
- 관리자용 GraphQL 진입점과 화면 친화적인 응답 조합
- content-service의 GNB, 배너, 정적 페이지, 홈 섹션 관리 계약 제공
- 연관 조회가 추가될 때 DataLoader로 N+1 방지

### ❌ 이 서비스가 책임지지 않는 것
- CMS 데이터와 비즈니스 규칙 소유: content-service
- 이미지 객체 저장·처리: media-service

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

| 방식 | 작업 | 설명 |
|------|------|------|
| Query | `navigationMenus` | GNB 메뉴 트리 조회 |
| Query | `banners(slot)` | 슬롯별 또는 전체 배너 조회 |
| Query | `staticPages` | 정적 페이지 목록 조회 |
| Query | `homeSections` | 홈 섹션 구성 조회 |
| Mutation | `createBanner(input)` | 배너 등록 |
| Mutation | `setBannerActive(id, isActive)` | 배너 활성 상태 변경 |

현재 CMS resolver는 GraphQL 스키마 검증용 스텁입니다. Query는 빈 목록을 반환하고 Mutation은 `UnsupportedOperationException`을 발생시킵니다.

### Internal Endpoints (서비스 간 호출용)

content-service HTTP API와 클라이언트는 아직 구현되지 않았습니다.

## 이벤트

### 발행 이벤트
없음

자세한 페이로드: [event-catalog/admin-bff-events.md](../02-event-catalog/admin-bff-events.md)

### 구독 이벤트
없음

## 의존성

### 동기 호출
- content-service: CMS 관리 및 조회(설계됨, 실제 연동 미구현)
- media-service: 배너 이미지 선택·메타데이터 조회(서비스 경계상 연계 대상)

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
- HTTP: 8082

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
GraphQL 스키마 설계, 기본 쿼리/뮤테이션

### Tier 2 (~Week 20)
통계 대시보드용 쿼리, 권한 체크

### Tier 3 (~Week 24+)
Subscription (실시간), GraphQL Federation

## 트러블슈팅 / 학습 노트

<!-- TODO: 진행하며 발견한 문제와 해결 기록 -->

## 참고 자료

<!-- TODO: 외부 자료 링크 -->
