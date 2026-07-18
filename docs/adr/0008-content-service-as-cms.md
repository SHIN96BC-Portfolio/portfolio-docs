가# ADR-0008: content-service를 CMS 도메인으로 분리

## Status
Accepted

## Context

기존 문서는 서비스를 13개로 고정하고 있었고([ADR-0003](./0003-13-services-from-start.md)), `vision.md`에는 `content-service`가 정적 소개 페이지만 담당하는 것으로 한 줄만 적혀 있었습니다.

실제 `msa-platform`에는 `content-service` 스켈레톤이 추가되었습니다.

- 포트 `8093`, PostgreSQL `postgres-content` / `contentdb`
- 도메인 테이블: `navigation_menu`, `banner`, `static_page`, `home_section`
- 관리 계약은 `admin-bff` GraphQL에 선정의, 도메인 소유는 content-service

소개 페이지 하나만으로는 별도 서비스가 과할 수 있지만, GNB·배너·홈 섹션 구성까지 포함하면 커머스/소셜/미디어와 다른 수명주기와 관리 주체를 가집니다.

## Decision

`content-service`를 14번째 마이크로서비스로 유지하고, CMS Bounded Context를 독립 소유한다.

- 쓰기/규칙: content-service
- 관리자 진입점: admin-bff GraphQL
- 사용자 홈 조합: user-bff
- 이미지 저장/처리: media-service
- 전용 DB: PostgreSQL × 10번째 인스턴스 (`postgres-content`)

ADR-0003의 "처음부터 N개 서비스 분리" 원칙은 유지하되, 서비스 수는 13개에서 14개로 갱신한다.

## Rationale

1. CMS 콘텐츠는 주문·피드·미디어와 변경 빈도와 권한이 다르다.
2. 홈 화면 구성은 여러 도메인 조회를 조합하므로, 소유권은 content-service에 두고 조합은 BFF에 두는 편이 경계가 명확하다.
3. Database per Service를 유지하면 배너/메뉴 스키마 변경이 커머스·소셜 배포에 영향을 주지 않는다.
4. 코드베이스에 이미 모듈·DB·스키마·admin GraphQL 계약이 존재한다.

## Trade-offs

포기한 것:

- "정확히 13개 서비스"라는 고정 숫자로 설명하던 단순함
- 정적 소개 페이지만 FE에 두고 백엔드 CMS를 생략하는 단순 구성

감수하는 것:

- PostgreSQL 인스턴스와 운영 표면 증가
- 초기에는 스켈레톤 상태로 서비스 수와 구현 완성도의 괴리가 생김

## Consequences

### 좋은 점
- CMS 책임이 문서와 코드에서 일치한다.
- admin-bff / user-bff / media-service와의 경계가 분명해진다.

### 나쁜 점 / 부담
- 서비스·DB·포트·문서 인덱스를 14개 기준으로 유지보수해야 한다.
- 이벤트 카탈로그와 실제 HTTP API는 아직 비어 있어 후속 구현이 필요하다.

## Alternatives Considered

### 대안 1: FE 정적 콘텐츠로만 처리
- 장점: 백엔드 부담 없음
- 단점: GNB·배너·홈 섹션의 운영 변경이 배포에 묶임
- 채택 안 한 이유: 코드에 CMS 스키마와 admin 계약이 이미 존재

### 대안 2: admin-bff 또는 user-service에 CMS 테이블 흡수
- 장점: 서비스 수 유지
- 단점: BFF가 상태를 갖거나 사용자 도메인과 CMS가 섞임
- 채택 안 한 이유: Database per Service와 BFF stateless 원칙과 충돌
