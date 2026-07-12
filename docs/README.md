# 📚 Documentation Index

## 폴더 구조

```
docs/
├── 00-overview/           ← 전체 그림 (먼저 읽으세요)
│   ├── vision.md
│   ├── tech-stack.md
│   ├── domain-model.md
│   └── evolution.md
│
├── 01-services/           ← 서비스별 상세 (13개)
│   └── ...
│
├── 02-event-catalog/      ← Kafka 이벤트 카탈로그
│   └── ...
│
├── 03-scenarios/          ← 핵심 협력 시나리오
│   └── ...
│
├── 04-erd/                ← ERD (dbdiagram.io 코드 + 이미지)
│   └── ...
│
├── 05-algorithms/         ← 추천/마케팅 알고리즘 상세
│   └── ...
│
└── adr/                   ← 아키텍처 의사결정 기록
    └── ...
```

## 읽는 순서 (처음 방문자)

1. **루트 README** (./..)
2. **ARCHITECTURE** (../ARCHITECTURE.md)
3. **00-overview/vision.md** - 왜 이 프로젝트?
4. **00-overview/tech-stack.md** - 기술 선택 이유
5. **04-erd/** - 데이터 구조
6. **03-scenarios/** - 도메인이 어떻게 협력하는지
7. **01-services/** - 각 서비스 디테일

## 면접관 전용 5분 코스

가장 임팩트 있는 부분만 빠르게 보고 싶다면:

1. 루트 README - 1분
2. **03-scenarios/01-order-with-points-saga.md** - 2분 (Saga)
3. **03-scenarios/02-repurchase-reminder.md** - 1분 (마케팅 알고리즘)
4. **adr/0004-auth-as-oauth-provider.md** - 1분 (차별화 포인트)
