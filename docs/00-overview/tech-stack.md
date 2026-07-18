# 기술 스택

## Backend
- **언어**: Java 21 (LTS)
- **프레임워크**: Spring Boot 3.x
- **빌드**: Gradle (멀티모듈)

### 선택 이유
<!-- TODO -->
- Java 21: 가상 스레드 활용 가능
- Spring Boot: 한국 백엔드 채용 시장 표준
- Gradle: Kotlin DSL로 빌드 스크립트 관리

## Database
- **PostgreSQL 16**: 트랜잭션 도메인 (10개 인스턴스, content 포함)
- **MongoDB 7**: CQRS Read Model (activity-feed)
- **Redis 7**: 분산 락, 캐시, 토큰 블랙리스트

### PostgreSQL 선택 이유
<!-- TODO -->
- Outbox 패턴 (SKIP LOCKED 표준 지원)
- JSONB 강력 (이벤트 페이로드)
- UUID 네이티브 지원

## Messaging
- **Apache Kafka** (KRaft 모드, 단일 브로커)

## Frontend
- **Next.js** + **TypeScript** + **Tailwind CSS**
- **Apollo Client** (admin-bff GraphQL)
- 배포: **Vercel** (무료)

## Infrastructure
- **로컬 개발**: docker-compose
- **클라우드**: AWS Lightsail
- **컨테이너 오케스트레이션**: k3s (단일 노드)
- **IaC**: Terraform
- **CI/CD**: GitHub Actions
- **컨테이너 레지스트리**: GitHub Container Registry (GHCR)

## Observability
- **분산 추적**: Tempo (Grafana stack)
- **로그 집계**: Loki
- **메트릭**: Prometheus + Grafana
- **APM**: Micrometer

## 보안
- **인증**: JWT (Access + Refresh)
- **OAuth 2.0 Provider**: 자체 구현
- **OAuth Client**: 카카오 로그인
- **비밀번호**: BCrypt

## 결정 이유 상세
관련 ADR:
- [0001-tech-stack.md](../adr/0001-tech-stack.md)
- [0002-database-per-service.md](../adr/0002-database-per-service.md)
