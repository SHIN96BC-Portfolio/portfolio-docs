# content-service

> GNB, 배너, 정적 페이지, 페이지별 섹션을 소유하는 CMS 도메인 서비스

## 책임과 경계

### 담당
- 계층형 GNB(내비게이션 메뉴)와 노출 기간·순서·locale 관리
- 슬롯별 배너와 media-service 연동·노출 기간·순서·locale 관리
- 소개·약관·FAQ 등 정적 페이지의 draft/publish 관리
- 홈·경력기술서 등 **페이지별** 섹션 슬롯(`page_key` + `section_key`)과 draft/publish 관리

### 담당하지 않음
- 관리자 GraphQL 진입점과 화면용 조합: `admin-bff`
- 사용자 화면용 응답 조합: `user-bff`
- 이미지 객체 저장과 썸네일 처리: `media-service`

## 데이터 모델

소스 of truth: `msa-platform/services/content-service/.../V1__init.sql`  
ERD: [all-services.dbml](../04-erd/all-services.dbml)

| 테이블 | 설명 |
|--------|------|
| `navigation_menu` | `parent_id` 자기 참조 계층 메뉴. **`site_key`**, `locale`, `link_url`, 노출 순서·기간 |
| `banner` | 슬롯별 배너. **`site_key`**, `media_asset_id`(논리 FK) + `image_url` 스냅샷, `locale` |
| `static_page` | `site_key`+`slug`+`locale` UNIQUE. optional `page_key`. **draft_*/published_*** 분리 |
| `home_section` | `site_key`+`page_key`+`section_key`+`locale` UNIQUE. **draft_*/published_*** + schema version |
| `outbox_events` | Transactional outbox (`id` = DomainEvent.eventId) |
| `processed_events` | `(event_id, consumer_group)` 복합 PK 멱등 원장 |

### CMS-04 — site_key (FE 앱/사이트)

`site_key` ∈ `PORTFOLIO` | `COMMERCE` | `FASHION` | `SOCIAL`

| FE 앱 | site_key |
|--------|----------|
| `apps/user/portfolio` | `PORTFOLIO` |
| `apps/user/commerce` (+ commerce-admin) | `COMMERCE` |
| `apps/user/fashion` (+ fashion-admin) | `FASHION` |
| `apps/user/social` (+ social-admin) | `SOCIAL` |

UNIQUE·조회 인덱스는 `site_key`를 포함합니다. 향후 사이트별 DB 이관 시 `WHERE site_key = …`로 덤프 가능.

### CMS-01 — Draft / Publish

`static_page`, `home_section`은 초안과 게시본을 분리한다.

| API | 읽기 대상 |
|-----|-----------|
| Admin preview | `draft_title`, `draft_body` / `draft_title`, `draft_config` |
| Public (`user-bff` → FE) | `published_*` (`static_page`는 `is_published = true` 추가) |

**Publish 트랜잭션**
1. `published_*` ← 현재 `draft_*` 복사
2. `version = version + 1`, `published_at = NOW()`
3. `home_section`은 `published_config_schema_version ← draft_config_schema_version`
4. `static_page`만 `is_published = true`

### CMS-02 — 페이지·섹션 슬롯

| 컬럼 | 역할 |
|------|------|
| `page_key` | `HOME`, `ABOUT`, `CAREER`, `PROJECTS` (FE `PAGE_KEY`와 동일) |
| `section_key` | 페이지 내 고정 슬롯 (`hero`, `project-grid`, `skills` 등) |
| `section_type` | FE 렌더 타입 (`HERO`, `MARKDOWN`, `PROJECT_GRID`, …) |
| `draft_config_schema_version` | `draft_config` JSON 계약 버전 |

- UNIQUE `(site_key, page_key, section_key, locale)`
- UNIQUE `(site_key, page_key, display_order, locale)`

`static_page.page_key` (optional): `ABOUT`, `CAREER`, `TERMS`, `PRIVACY`, `FAQ`

### CMS-03 — Locale

`locale` ∈ `ko` | `en` | `ja` — FE `[lang]` 라우트·API `?lang=` 과 동일.

## FE 계약 정합 (포트폴리오 앱)

FE는 API 연동 전 MSW/mock으로 동일 계약을 사용한다.

### Public 섹션 응답 → `HomeSectionGetRes`

| FE 필드 | BE 출처 (public) |
|---------|------------------|
| `id` | `home_section.id` (UUID string) |
| `pageKey` | `page_key` |
| `sectionKey` | `section_key` |
| `sectionType` | `section_type` |
| `title` | `published_title` |
| `config` | `published_config` |
| `configSchemaVersion` | `published_config_schema_version` |
| `displayOrder` | `display_order` |
| `isActive` | `is_active` |

### `section_type` (CHECK)

| 값 | FE 사용 | 비고 |
|----|---------|------|
| `HERO` | ✅ HOME | |
| `MARKDOWN` | ✅ HOME / CAREER | |
| `PROJECT_GRID` | ✅ HOME | |
| `TIMELINE` | ✅ HOME | |
| `CUSTOM` | ✅ HOME | `section_key`로 config shape 구분 |
| `RESUME_PROJECT` | ✅ CAREER | |
| `BANNER` | — | 커머스/운영 확장용 |
| `RECOMMENDED_PRODUCTS` | — | 커머스 확장용 |
| `FEED` / `OOTD` | — | 소셜/패션 확장용 |

### `CUSTOM` + `section_key` config 계약 (`config_schema_version = 1`)

| section_key | config shape (FE) |
|-------------|-------------------|
| `skills` | `SkillsConfig` `{ groups: [{ title, items }] }` |
| `licenses` | `LicensesConfig` `{ items: [{ name, date }] }` |
| `education` | `EducationConfig` `{ items: [{ school, period, location, details }] }` |
| `contact` | `ContactConfig` `{ email, links, message? }` |

기타 타입: `HeroConfig`, `MarkdownConfig` `{ body }`, `ProjectGridConfig`, `TimelineConfig`, `ResumeProjectConfig`  
소스: FE `entities/content/model/types/section-config.ts`

### GNB 응답 매핑

| FE (`GnbGetRes` / `SiteGnb`) | BE `navigation_menu` |
|------------------------------|----------------------|
| `id` | `id` (**UUID → FE는 현재 `number` mock**. API 연동 시 `string`으로 맞출 것) |
| `name` | `name` |
| `path` | `link_url` (BFF/mapper에서 이름 변환) |
| `children` | `parent_id` 트리 |
| `icon?` | **BE 컬럼 없음** (미사용 optional. 필요 시 스키마 추가 또는 FE 제거) |

### 레거시 FE 모델 (비권장)

`PortfolioGetRes` (`/site/portfolio`)는 content-service 스키마에 대응 테이블이 없다.  
프로젝트 목록은 `home_section`의 `PROJECT_GRID` / `RESUME_PROJECT` config로 소유한다. API 연동 시 해당 엔드포인트는 폐기하거나 BFF에서 섹션으로 대체한다.

## Seed 현황

| 데이터 | BE migration | FE mock |
|--------|--------------|---------|
| GNB (ko/en/ja) | ✅ | ✅ |
| CAREER 섹션 (ko) | ✅ | ✅ (ko/en/ja) |
| HOME 섹션 | ❌ 미시드 | ✅ (ko/en/ja) |
| CAREER en/ja | ❌ 미시드 | ✅ |

HOME 시드·CAREER 다국어 시드는 migration 또는 Admin publish 경로로 후속 보강이 필요하다.

## API와 연동

현재 `content-service`에 구현된 애플리케이션 엔드포인트는 스모크 테스트용 `GET /hello`뿐입니다. Actuator의 health, info, Prometheus, metrics 엔드포인트도 노출합니다.

관리자용 계약은 `admin-bff` GraphQL 스키마에 먼저 정의되어 있습니다.

### Query
- `navigationMenus`: GNB 트리 조회
- `banners(slot)`: 슬롯별 또는 전체 배너 조회
- `staticPages`: 정적 페이지 목록 조회
- `homeSections`: 섹션 구성 조회 (`pageKey`, `locale` 필터 예정)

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

- 구현됨: 서비스 모듈, PostgreSQL/Flyway/Kafka/Outbox/인증 클라이언트 설정, CMS-01/02/03 반영 초기 스키마, CAREER·GNB seed, `/hello`, Actuator health check, Dockerfile
- 계약만 존재: `admin-bff`의 CMS GraphQL Query/Mutation, FE MSW mock
- 미구현: CMS 도메인 모델·리포지토리·서비스·HTTP API, BFF 실제 연동, HOME/다국어 seed, 이벤트 발행·구독 처리
