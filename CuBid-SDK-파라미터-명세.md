<br>

> CuBid SDK는 효율적인 광고 수익 극대화를 위해 설계된 광고 미디에이팅 솔루션입니다. 한 번의 연동으로 글로벌 광고 네트워크(AdMob, Pangle)와 자사 고성능 RTB 모듈인 CubeX를 동시에 운영할 수 있습니다.<br>
> 원활한 광고 동작과 미디에이팅 최적화를 위해 사용되는 주요 파라미터의 구성과 용도는 다음과 같습니다. 각 항목의 발급처와 설정 목적을 확인하여 연동해 주시기 바랍니다.<br>
<br>

### **[관리자 발급 항목]**
대시보드 설정을 SDK와 동기화하고, 각 광고 네트워크(AdMob 등)의 앱/지면 ID와 매칭하는 역할을 합니다.<br>
광고 테스트를 위한 [테스트 값](https://github.com/rnd-adforus/CubidSDKSample/wiki/Test-Ad-Setup-Guide)을 사용하시다가 배포 전 애드포러스 측에서 전달 받은 실 코드값으로 교체해주시길 바랍니다.<br>
파라미터 | 용도 | 설명
-- | -- | --
setId | 통합 앱 식별 | 미디에이팅(Admob, Pangle 등) 설정을 통합 관리하는 키입니다.
placementId | 광고 단위 식별 | 배너, 전면, 보상형 등 광고 지면별로 발급되는 호출 코드입니다.

### **[매체 측 생성 항목]**
앱 내에서 유저를 구분하여 RTB 광고 품질을 높이고, 성과 추적(Postback)을 가능하게 합니다.<br>
userId는 매체사에서 사용자를 구분할 수 있는 임의의 값을 입력해 주시면 됩니다. <br>

파라미터 | 용도 | 권장 생성 방식
-- | -- | --
userId | 유저 식별자. 고품질 광고 매칭 및 서버 콜백용 | 개인정보(ID, 이메일 등)가 배제된 UUID 형태의 고유값 생성

<b>- 자유로운 구성:</b> 이미 서비스 내에서 사용자를 구분하기 위해 관리 중인 고유 값(식별자)이 있다면 해당 값을 그대로 사용하셔도 무방합니다. SDK는 특정 생성 규칙을 강제하지 않습니다.<br>
<b>- 권장 사항:</b> 별도로 관리되는 식별값이 없거나 어떤 값을 넣어야 할지 모호한 경우, 아래와 같이 [UUID를 생성하여 앱 내 로컬 저장소에 보관하고 사용하는 방식](#ref-1)을 권장합니다.<br>
<b>- 주의사항:</b> 보안 및 정책 준수를 위해 이메일, 전화번호, 이름 등 민감한 개인정보(PII)는 포함하지 마시기 바랍니다. <br>
<br><br>


### 💡Tip!
#### 1. UUID를 생성하여 앱 내 로컬 저장소에 보관하고 사용하는 방식 <a id="ref-1">
매체사 내부 식별자가 없을 경우, 아래와 같이 앱 데이터 삭제 전까지 유지되는 UUID를 생성하여 활용할 수 있습니다. <br>

<details>
<summary><b>[생성예시 코드] </b></summary>

<br>

#### [Android]
Java 
```java
// SharedPreferences를 사용하여 생성 및 유지
public String getUserId(Context context) {
    SharedPreferences prefs = context.getSharedPreferences("cubid_prefs", Context.MODE_PRIVATE);
    String userId = prefs.getString("user_id", null);
    if (userId == null) {
        userId = UUID.randomUUID().toString();
        prefs.edit().putString("user_id", userId).apply();
    }
    return userId;
}
```

<br>

Kotlin 
```kotlin
// SharedPreferences를 사용하여 생성 및 유지
fun getUserId(context: Context): String {
    val prefs = context.getSharedPreferences("cubid_prefs", Context.MODE_PRIVATE)
    return prefs.getString("user_id", null) ?: UUID.randomUUID().toString().also { 
        newId -> prefs.edit().putString("user_id", newId).apply() 
    }
}
```

- [CuBid SDK For Android 연동 가이드 돌아가기](https://github.com/rnd-adforus/CubidSDKSample/blob/master/README.md)

<br>

#### [iOS]
Swift 
```swift
// UserDefaults를 사용하여 생성 및 유지
func getUserId() -> String {
    if let savedId = UserDefaults.standard.string(forKey: "cubid_user_id") {
        return savedId
    } else {
        let newId = UUID().uuidString
        UserDefaults.standard.set(newId, forKey: "cubid_user_id")
        return newId
    }
}
```
- [CuBid SDK For iOS 연동 가이드 돌아가기](https://github.com/rnd-adforus/CubidSDKSample_iOS/blob/main/README.md)
</details>
