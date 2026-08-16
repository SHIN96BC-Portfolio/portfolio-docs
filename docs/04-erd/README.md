# ERD (Entity-Relationship Diagram)

## 전체 ERD

[dbdiagram.io에서 보기](https://dbdiagram.io/...) <!-- TODO: 본인 URL 추가 -->

![All Services ERD](./all-services.png) <!-- TODO: dbdiagram.io에서 export -->

## DBML 소스

[all-services.dbml](./all-services.dbml) - dbdiagram.io에 import 가능

## 서비스별 ERD

| 서비스 | ERD 이미지 |
|--------|-----------|
| auth | [auth.png](./per-service/auth.png) |
| user | [user.png](./per-service/user.png) |
| commerce | [commerce.png](./per-service/commerce.png) |
| point | [point.png](./per-service/point.png) |
| fashion | [fashion.png](./per-service/fashion.png) |
| social | [social.png](./per-service/social.png) |
| recommendation | [recommendation.png](./per-service/recommendation.png) |
| notification | [notification.png](./per-service/notification.png) |
| media | [media.png](./per-service/media.png) — `media_usage.usage_type`에 `BANNER`, `released_at` 포함 |
| content | `all-services.dbml`에 CMS-01/02/03 반영 (draft/published, locale, page_key·section_key). 이미지 미생성 |

FE 포트폴리오 CMS 계약·seed 갭은 [content-service.md](../01-services/content-service.md) 참고.

## 설계 원칙

1. **Database per Service**: 각 서비스 별도 DB 인스턴스
2. **No Cross-Service FK**: 서비스 경계 넘는 FK 금지 (논리참조만)
3. **Same-Service FK OK**: 같은 서비스 내 FK는 자유롭게
4. **Denormalization**: 성능을 위한 비정규화 (snapshot, counter)
5. **Outbox Pattern**: 모든 서비스에 outbox_events 테이블

## ERD 작성 도구

- **메인**: [dbdiagram.io](https://dbdiagram.io) (DBML 코드 기반)
- **보조**: [Excalidraw](https://excalidraw.com) (Context Map)
- **구현 후**: DBeaver (실제 DB에서 자동 추출)

## 다국어

ERD 자체는 영어 표준이며, 한국어 설명은 각 서비스 문서에 포함되어 있습니다.

자세한 설명: [01-services/](../01-services/)
