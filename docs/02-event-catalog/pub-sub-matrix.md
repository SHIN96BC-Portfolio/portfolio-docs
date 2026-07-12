# Pub-Sub Matrix

전체 이벤트의 발행자/구독자 관계.

## 발행자 → 구독자 매트릭스

| 이벤트 | 발행자 | activity-feed | notification | recommendation | point | user | commerce |
|--------|--------|:-:|:-:|:-:|:-:|:-:|:-:|
| AccountRegistered | auth | ✅ | ✅ | | ✅ | ✅ | |
| UserProfileCreated | user | ✅ | | | | | |
| UserFollowed | user | ✅ | ✅ | ✅ | | | |
| OrderCreated | commerce | ✅ | | | | | |
| OrderPaid | commerce | ✅ | ✅ | ✅ | ✅ | | |
| ProductViewed | commerce | | | ✅ | | | |
| ProductPriceChanged | commerce | | ✅ | ✅ | | | |
| ProductRestocked | commerce | | ✅ | | | | |
| CartAbandoned | commerce | | ✅ | | | | |
| RepurchaseTimingPredicted | commerce | | ✅ | | | | |
| OOTDCreated | fashion | ✅ | | ✅ | | | |
| OOTDLiked | fashion | ✅ | | ✅ | ✅ (보너스) | | |
| PostCreated | social | ✅ | | ✅ | | | |
| PostLiked | social | ✅ | ✅ | ✅ | | | |
| PointEarned | point | ✅ | | | | | |
| PointSpent | point | ✅ | | | | | |
| InfluencerTierChanged | recommendation | ✅ | ✅ | | ✅ (보너스) | ✅ | |

✅ = 구독함
