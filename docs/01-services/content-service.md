# content-service

> GNB, 배너, 정적 페이지, 홈 화면 섹션을 소유하는 CMS 도메인 서비스

## 책임과 경계

### 담당
- 계층형 GNB(내비게이션 메뉴)와 노출 기간·순서 관리
- 슬롯별 배너와 노출 기간·순서 관리
- 소개·약관·FAQ 등 정적 페이지 발행 관리
- 홈 화면 섹션의 타입·순서·노출 조건 관리

### 담당하지 않음
- 관리자 GraphQL 진입점과 화면용 조합: `admin-bff`
- 사용자 홈 화면용 응답 조합: `user-bff`
- 이미지 객체 저장과 썸네일 처리: `media-service`

## 데이터 모델

| 테이블 | 설명 |
|--------|------|
| `navigation_menu` | `parent_id` 자기 참조를 사용하는 계층형 메뉴. 링크, 노출 순서·기간·활성 상태 보관 |
| `banner` | `HOME_MAIN`, `HOME_SUB` 같은 슬롯별 배너. 이미지 URL, 링크, 노출 순서·기간 보관 |
| `static_page` | 고유 `slug`로 식별하는 정적 페이지. Markdown/HTML 본문과 발행 상태 보관 |
| `home_section` | `BANNER`, `RECOMMENDED_PRODUCTS`, `FEED`, `OOTD` 등 홈 섹션과 JSON 설정 보관 |
| `outbox_events` | 트랜잭션과 함께 기록하는 이벤트 발행 대기열 |
| `processed_events` | 소비 이벤트 ID와 consumer group을 기록해 중복 처리를 방지 |

## API와 연동

현재 `content-service`에 구현된 애플리케이션 엔드포인트는 스모크 테스트용 `GET /hello`뿐입니다. Actuator의 health, info, Prometheus, metrics 엔드포인트도 노출합니다.

관리자용 계약은 `admin-bff` GraphQL 스키마에 먼저 정의되어 있습니다.

### Query
- `navigationMenus`: GNB 트리 조회
- `banners(slot)`: 슬롯별 또는 전체 배너 조회
- `staticPages`: 정적 페이지 목록 조회
- `homeSections`: 홈 섹션 구성 조회

### Mutation
- `createBanner(input)`: 배너 등록
- `setBannerActive(id, isActive)`: 배너 활성·비활성 전환

위 GraphQL resolver는 현재 빈 목록 또는 `UnsupportedOperationException`을 반환하는 스텁입니다. `admin-bff` 및 `user-bff`에서 `content-service`를 호출하는 실제 HTTP API와 클라이언트는 아직 구현되지 않았습니다.

## 이벤트

- Outbox 인프라와 Kafka producer/consumer 기본 설정은 포함되어 있습니다.
- 토픽 접두사는 `content`, consumer group은 `content-service`입니다.
- 카탈로그에는 `content.events`를 예약해 두었지만, 구체적인 발행·구독 이벤트와 페이로드는 아직 정의되지 않았습니다.
- 관련: [event-catalog README](../02-event-catalog/README.md), [ADR-0008](../adr/0008-content-service-as-cms.md)

## 인프라와 실행

| 항목 | 값 |
|------|----|
| HTTP 포트 | `8093` |
| DB | PostgreSQL 16 `postgres-content` / `contentdb` |
| 로컬 DB 포트 | `5441` |
| DB 계정 기본값 | `content` / `contentpw` |
| 마이그레이션 | Flyway |
| ORM | Spring Data JPA (`ddl-auto: validate`) |
| 메시징 | Kafka |
| 인증 연동 | `common-auth-client`, auth-service token verification |
| 관찰 가능성 | Actuator, Prometheus |
| Gradle 모듈 | `:services:content-service` |

```bash
cd msa-platform
./gradlew :services:content-service:bootRun
```

## 현재 구현 상태

**스켈레톤 단계**입니다.

- 구현됨: 서비스 모듈, PostgreSQL/Flyway/Kafka/Outbox/인증 클라이언트 설정, 초기 스키마, `/hello`, Actuator health check, Dockerfile
- 계약만 존재: `admin-bff`의 CMS GraphQL Query/Mutation
- 미구현: CMS 도메인 모델·리포지토리·서비스·HTTP API, BFF 실제 연동, 이벤트 발행·구독 처리
