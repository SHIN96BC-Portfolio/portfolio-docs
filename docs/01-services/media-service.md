# media-service

> S3 호환 스토리지 연동, 이미지 메타데이터 관리, 썸네일 처리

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

| 테이블 | 설명 |
|--------|------|
| `media_asset` | 업로드 자산. S3 key, public_url, 썸네일, status (`UPLOADING`→`READY`) |
| `media_usage` | attach/detach 원장. `usage_type` + `resource_id` 논리 참조. `released_at` NULL이면 활성 |
| `outbox_events` | Transactional outbox |
| `processed_events` | 소비 멱등 원장 |

`usage_type`: `OOTD`, `POST`, `AVATAR`, `PRODUCT`, `BRAND_LOGO`, **`BANNER`** (content-service 배너 attach)

content-service `banner.media_asset_id`는 이 서비스 `media_asset.id`에 대한 논리 FK이며, attach 시 `media_usage(BANNER, banner.id)` 등록이 필요하다.

### ERD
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
MediaUploaded, MediaProcessed, MediaDeleted

자세한 페이로드: [event-catalog/media-service-events.md](../02-event-catalog/media-service-events.md)

### 구독 이벤트
없음 (선택)

## 의존성

### 동기 호출
<!-- TODO: 이 서비스가 호출하는 다른 서비스 -->
- ...

### 비동기 (이벤트)
<!-- TODO: 발행/구독 토픽 -->
- 발행: ...
- 구독: ...

### 인프라
- DB: postgres-media (PostgreSQL 16)
- Cache: <!-- Redis 등 사용 시 명시 -->
- Storage: <!-- S3 등 사용 시 명시 -->
- External: <!-- 외부 API -->

### 포트
- HTTP: 8092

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
Pre-signed URL 발급, 메타데이터 저장, 업로드 추적

### Tier 2 (~Week 20)
썸네일 생성 (비동기), 이미지 사용처 추적, 권한 관리

### Tier 3 (~Week 24+)
이미지 최적화 (WebP), CDN 연동, 자동 삭제 정책

## 트러블슈팅 / 학습 노트

<!-- TODO: 진행하며 발견한 문제와 해결 기록 -->

## 참고 자료

<!-- TODO: 외부 자료 링크 -->
