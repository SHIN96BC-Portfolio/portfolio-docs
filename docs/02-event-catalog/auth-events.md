# auth-events Events

## 발행 토픽
`auth.events`

## 이벤트 목록

### AccountRegistered

**트리거:** 회원가입 완료

**페이로드:**
```json
{
  "eventType": "AccountRegistered",
  "data": {
    "accountId": "uuid",
    "email": "user@example.com",
    "registeredVia": "EMAIL"  // EMAIL, KAKAO, GOOGLE
  }
}
```

**구독자:**
- user-service: user_profile 자동 생성
- point-service: 가입 보너스 1000P
- notification-service: 환영 이메일
- activity-feed-service: 가입 활동 기록

---

### AccountEmailVerified

**트리거:** 이메일 인증 완료

**페이로드:**
```json
{
  "eventType": "AccountEmailVerified",
  "data": {
    "accountId": "uuid",
    "email": "user@example.com"
  }
}
```

**구독자:**
- (Tier 2) 이메일 인증 보너스 포인트

---

### OAuthClientGranted

**트리거:** 외부 클라이언트에 권한 부여 (OAuth Provider)

**페이로드:**
```json
{
  "eventType": "OAuthClientGranted",
  "data": {
    "clientId": "uuid",
    "accountId": "uuid",
    "scopes": ["read:profile", "read:email"]
  }
}
```

**구독자:**
- (선택) 보안 모니터링

---

