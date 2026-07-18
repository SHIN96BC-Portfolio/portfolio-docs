# 프로젝트 비전

## 한 줄 소개

> 쿠팡 + 무신사 + 인스타그램이 통합된 라이프스타일 플랫폼 (MSA)

## 왜 이 프로젝트인가

<!-- TODO: 본인 동기 작성 -->

이 프로젝트는 단순한 MSA 데모가 아닙니다. **실제 운영되는 서비스 수준의 마케팅 자동화와 추천 알고리즘**이 도메인 협력의 결과로 동작하는 구조를 보여줍니다.

## 차별화 포인트

### 1. 실서비스 수준 알고리즘
- 쿠팡의 "재구매 알림" 같은 마케팅 자동화
- 함께 본/산 상품 기반 추천
- 인플루언서 발굴 알고리즘
- 통합 활동 피드 (CQRS)

### 2. 진짜 MSA 패턴 적용
- Saga (분산 트랜잭션)
- Outbox (이벤트 발행 안정성)
- CQRS (조회 최적화)
- Database per Service

### 3. OAuth Provider 컨셉
auth-service가 단순 JWT 발급기가 아닌, **외부 서비스가 우리 auth로 로그인할 수 있는 Identity Provider** 역할.

## 도메인 구성

본 프로젝트는 4개의 큰 도메인이 협력합니다:

### Commerce (커머스)
쿠팡 같은 일반 이커머스
- 상품, 주문, 결제, 재고
- 마케팅 자동화 (재구매 알림 등)

### Fashion (패션)
무신사 같은 패션 컨텐츠
- OOTD (코디) 게시
- 브랜드, 상품 태깅
- 커머스와 연결

### Social (소셜)
인스타그램 같은 피드
- 게시물, 좋아요, 댓글
- 팔로우, 해시태그
- 트렌딩

### Portfolio Content (포트폴리오 콘텐츠)
content-service가 소유하는 CMS 콘텐츠
- GNB(내비게이션 메뉴)
- 슬롯별 배너
- 소개·약관 등 정적 페이지
- 홈 화면 섹션 구성

관리자 화면은 `admin-bff` GraphQL로, 사용자 홈 조회 조합은 `user-bff`로 제공한다. 이미지 저장은 `media-service` 경계다.

## 페르소나

<!-- TODO: 본인 프로젝트 페르소나 작성 -->

### 페르소나 1: 일반 유저
- 20대 후반 직장인
- 패션에 관심, 월 5~10만원 쇼핑
- 인스타로 OOTD 구경

### 페르소나 2: 인플루언서
- 팔로워 1만+
- OOTD 게시 활발
- 상품 추천으로 수익

### 페르소나 3: 브랜드 관리자
- 중소 패션 브랜드 운영
- 어드민 페이지로 매출 관리
- OOTD 멘션 추적

### 페르소나 4: 시스템 운영자
- 어드민 페이지로 전체 운영
- 마케팅 캠페인 설정
- 통계 분석

## 협력 시나리오 (전체 목록)

본 프로젝트의 핵심은 도메인 간 협력입니다. 8가지 핵심 시나리오:

1. **포인트로 주문하기** (Saga) - commerce ↔ point
2. **재구매 알림** - commerce → notification
3. **상품 추천** - 모든 서비스 → recommendation
4. **OOTD → 커머스 연동** - fashion ↔ commerce
5. **장바구니 이탈 복구** - commerce → notification
6. **가격 인하 알림** - commerce → notification
7. **인플루언서 프로모션** - social ↔ recommendation ↔ point
8. **통합 활동 피드** (CQRS) - 모든 서비스 → activity-feed

자세한 흐름: [03-scenarios/](../03-scenarios/)

## 기술 어필 포인트

면접에서 어필할 수 있는 기술 영역:

- ✅ 이벤트 드리븐 아키텍처
- ✅ 분산 트랜잭션 (Saga Pattern)
- ✅ 데이터 일관성 (Outbox, CQRS, Event Sourcing 스타일)
- ✅ Polyglot Persistence
- ✅ OAuth 2.0 / OIDC
- ✅ 실서비스 알고리즘 구현 경험
- ✅ 분산 추적, 관찰 가능성
- ✅ IaC, CI/CD
