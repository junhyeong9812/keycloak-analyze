---
source: https://www.keycloak.org/securing-apps/javascript-adapter
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# Keycloak JavaScript 어댑터
> 원문 제목(EN): Keycloak JavaScript adapter
> 원문: https://www.keycloak.org/securing-apps/javascript-adapter

Keycloak은 웹 애플리케이션을 보호하는 데 사용할 수 있는 `keycloak-js`라는 클라이언트 사이드 JavaScript 라이브러리를 제공합니다. 이 어댑터는 Cordova 애플리케이션에 대한 기본 지원도 내장하고 있습니다.
어댑터는 내부적으로 OpenID Connect 프로토콜을 사용합니다. OpenID Connect 엔드포인트 및 기능에 대한 더 일반적인 정보는 [OpenID Connect로 애플리케이션 및 서비스 보호](https://www.keycloak.org/securing-apps/oidc-layers#_oidc_available_endpoints) 가이드를 참고하세요.

## 설치(Installation)

NPM에서 [`keycloak-js`](https://www.npmjs.com/package/keycloak-js) 패키지를 설치하는 것을 권장합니다:

```bash
npm install keycloak-js
```

## Keycloak 서버 구성(Keycloak server configuration)

클라이언트 사이드 애플리케이션 사용 시 중요하게 고려해야 할 점은, 클라이언트 사이드 애플리케이션에서 클라이언트 자격 증명(client credentials)을 안전하게 저장할 방법이 없으므로 클라이언트는 반드시 공개 클라이언트(public client)여야 한다는 것입니다. 따라서 클라이언트에 구성된 리다이렉트 URI가 올바르고 가능한 한 구체적인지 확인하는 것이 매우 중요합니다.

어댑터를 사용하려면 Keycloak 관리 콘솔(Admin Console)에서 애플리케이션에 대한 클라이언트를 생성하세요. **Capability config** 페이지에서 **Client authentication**을 **Off**로 토글하여 클라이언트를 공개 클라이언트로 설정합니다.

또한 `Valid Redirect URIs`와 `Web Origins`를 구성해야 합니다. 가능한 한 구체적으로 설정하세요. 그렇지 않으면 보안 취약점이 발생할 수 있습니다.

## 어댑터 사용하기(Using the adapter)

다음 예제는 어댑터를 초기화하는 방법을 보여줍니다. 구성한 클라이언트의 옵션으로 `Keycloak` 생성자에 전달하는 옵션을 교체해야 합니다.

```javascript
import Keycloak from 'keycloak-js';

const keycloak = new Keycloak({
    url: "http://keycloak-server",
    realm: "my-realm",
    clientId: "my-app"
});

try {
    const authenticated = await keycloak.init();
    if (authenticated) {
        console.log('User is authenticated');
    } else {
        console.log('User is not authenticated');
    }
} catch (error) {
    console.error('Failed to initialize adapter:', error);
}
```

> **참고(NOTE):** 어댑터를 초기화하면 페이지 URL이 변경될 수 있으므로, 클라이언트 사이드 프레임워크의 라우터를 초기화하기 **전에** 어댑터를 **항상** 먼저 초기화해야 합니다.

인증하려면 `login` 함수를 호출합니다. 어댑터가 자동으로 인증하도록 하는 두 가지 옵션이 있습니다. `init()` 함수에 `login-required` 또는 `check-sso`를 전달할 수 있습니다.

- `login-required`: 사용자가 Keycloak에 로그인되어 있으면 클라이언트를 인증하고, 로그인되어 있지 않으면 로그인 페이지를 표시합니다.
- `check-sso`: 사용자가 이미 로그인되어 있는 경우에만 클라이언트를 인증합니다. 사용자가 로그인되어 있지 않으면 브라우저가 다시 애플리케이션으로 리다이렉트되며 인증되지 않은 상태로 유지됩니다.

*무음(silent)* `check-sso` 옵션을 구성할 수 있습니다. 이 기능이 활성화되면, 브라우저는 Keycloak 서버로의 전체 리다이렉트를 수행하지 않고 숨겨진 iframe에서 이 작업을 수행합니다. 따라서 애플리케이션 리소스는 브라우저에 의해 애플리케이션이 초기화될 때 한 번만 로드되고 파싱되며, Keycloak에서 애플리케이션으로 리다이렉트된 후에는 다시 로드되지 않습니다. 이 방식은 SPA(Single Page Application)의 경우 특히 유용합니다.

*무음* `check-sso`를 활성화하려면 init 메서드에 `silentCheckSsoRedirectUri` 속성을 제공합니다. 이 URI는 애플리케이션의 유효한 엔드포인트여야 하며, Keycloak 관리 콘솔에서 클라이언트의 유효한 리다이렉트로 구성되어 있어야 합니다:

```javascript
await keycloak.init({
    onLoad: 'check-sso',
    silentCheckSsoRedirectUri: `${location.origin}/silent-check-sso.html`
});
```

무음 체크-SSO 리다이렉트 URI의 페이지는 Keycloak 서버에서 인증 상태를 성공적으로 확인하고 토큰을 가져온 후 iframe에 로드됩니다.
이 페이지의 유일한 역할은 수신된 토큰을 메인 애플리케이션에 전송하는 것이며, 다음과 같이만 구성되어야 합니다:

```html
<!doctype html>
<html>
<body>
    <script>
        parent.postMessage(location.href, location.origin);
    </script>
</body>
</html>
```

이 페이지는 `silentCheckSsoRedirectUri`에 지정된 위치에서 애플리케이션이 서빙해야 하며, 어댑터의 *일부가 아님*을 기억하세요.

> **경고(WARNING):** *무음* `check-sso` 기능은 일부 최신 브라우저에서 제한됩니다. [추적 보호 기능이 있는 최신 브라우저 섹션](#modern-browsers)을 참조하세요.

`login-required`를 활성화하려면 `onLoad`를 `login-required`로 설정하고 init 메서드에 전달합니다:

```javascript
await keycloak.init({
    onLoad: 'login-required'
});
```

사용자가 인증된 후, 애플리케이션은 `Authorization` 헤더에 베어러 토큰(bearer token)을 포함하여 Keycloak으로 보호된 RESTful 서비스에 요청할 수 있습니다. 예를 들어:

```javascript
async function fetchUsers() {
    const response = await fetch('/api/users', {
        headers: {
            accept: 'application/json',
            authorization: `Bearer ${keycloak.token}`
        }
    });

    return response.json();
}
```

기억해야 할 한 가지는 액세스 토큰의 기본 만료 시간이 짧다는 것입니다. 따라서 요청을 보내기 전에 액세스 토큰을 갱신해야 할 수 있습니다. `updateToken()` 메서드를 호출하여 이 토큰을 갱신합니다. 이 메서드는 Promise를 반환하므로, 토큰이 성공적으로 갱신된 경우에만 서비스를 호출하고, 갱신되지 않은 경우 사용자에게 오류를 표시하는 것이 쉽습니다. 예를 들어:

```javascript
try {
    await keycloak.updateToken(30);
} catch (error) {
    console.error('Failed to refresh token:', error);
}

const users = await fetchUsers();
```

> **참고(NOTE):** 액세스 토큰과 리프레시 토큰 모두 메모리에 저장되며 어떤 종류의 스토리지에도 저장되지 않습니다. 따라서 하이재킹 공격을 방지하기 위해 이 토큰들은 절대 저장되어서는 안 됩니다.

## 세션 상태 iframe(Session Status iframe)

기본적으로 어댑터는 Single Sign-Out이 발생했는지 감지하는 데 사용되는 숨겨진 iframe을 생성합니다. 이 iframe은 네트워크 트래픽을 필요로 하지 않습니다. 대신 특별한 상태 쿠키를 조회하여 상태를 가져옵니다. 이 기능은 `init()` 메서드에 전달하는 옵션에서 `checkLoginIframe: false`를 설정하여 비활성화할 수 있습니다.

이 쿠키를 직접 조회하는 것에 의존해서는 안 됩니다. 형식이 변경될 수 있으며, 애플리케이션이 아닌 Keycloak 서버의 URL과 연결되어 있습니다.

> **경고(WARNING):** 세션 상태 iframe 기능은 일부 최신 브라우저에서 제한됩니다. [추적 보호 기능이 있는 최신 브라우저 섹션](#modern-browsers)을 참조하세요.

## 암묵적 플로우 및 하이브리드 플로우(Implicit and hybrid flow)

기본적으로 어댑터는 [인가 코드(Authorization Code)](https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowAuth) 플로우를 사용합니다.

이 플로우에서 Keycloak 서버는 애플리케이션에 인증 토큰이 아닌 인가 코드를 반환합니다. JavaScript 어댑터는 브라우저가 애플리케이션으로 다시 리다이렉트된 후 `code`를 액세스 토큰 및 리프레시 토큰으로 교환합니다.

Keycloak은 또한 Keycloak 인증 성공 후 즉시 액세스 토큰이 전송되는 [암묵적(Implicit)](https://openid.net/specs/openid-connect-core-1_0.html#ImplicitFlowAuth) 플로우를 지원합니다. 이 플로우는 코드를 토큰으로 교환하는 추가 요청이 없기 때문에 표준 플로우보다 성능이 좋을 수 있지만, 액세스 토큰이 만료될 때 영향이 있습니다.

그러나 URL 단편(fragment)에 액세스 토큰을 전송하는 것은 보안 취약점이 될 수 있습니다. 예를 들어 토큰이 웹 서버 로그나 브라우저 기록을 통해 유출될 수 있습니다.

암묵적 플로우를 활성화하려면 Keycloak 관리 콘솔의 클라이언트에서 **Implicit Flow Enabled** 플래그를 활성화합니다. 또한 `init` 메서드에 값이 `implicit`인 매개변수 `flow`를 전달합니다:

```javascript
await keycloak.init({
    flow: 'implicit'
})
```

리프레시 토큰이 없고 액세스 토큰만 제공된다는 점에 유의하세요. 이는 액세스 토큰이 만료되면 애플리케이션이 새 액세스 토큰을 얻기 위해 Keycloak으로 다시 리다이렉트해야 한다는 것을 의미합니다.

Keycloak은 또한 [하이브리드(Hybrid)](https://openid.net/specs/openid-connect-core-1_0.html#HybridFlowAuth) 플로우를 지원합니다.

이 플로우는 클라이언트가 관리 콘솔에서 **Standard Flow**와 **Implicit Flow** 모두 활성화되어 있어야 합니다. Keycloak 서버는 코드와 토큰 모두를 애플리케이션에 전송합니다. 액세스 토큰은 즉시 사용할 수 있으며, 코드는 액세스 토큰 및 리프레시 토큰으로 교환될 수 있습니다. 암묵적 플로우와 유사하게, 하이브리드 플로우는 액세스 토큰을 즉시 사용할 수 있으므로 성능에 좋습니다.
그러나 토큰은 여전히 URL에 전송되며, 앞서 언급한 보안 취약점이 여전히 적용될 수 있습니다.

하이브리드 플로우의 한 가지 장점은 리프레시 토큰을 애플리케이션에서 사용할 수 있다는 것입니다.

하이브리드 플로우의 경우 `init` 메서드에 값이 `hybrid`인 매개변수 `flow`를 전달해야 합니다:

```javascript
await keycloak.init({
    flow: 'hybrid'
});
```

## Cordova를 사용하는 하이브리드 앱(Hybrid Apps with Cordova)

Keycloak은 [Apache Cordova](https://cordova.apache.org/)로 개발된 하이브리드 모바일 앱을 지원합니다. 어댑터에는 `cordova`와 `cordova-native` 두 가지 모드가 있습니다:

기본값은 `cordova`이며, 어댑터 유형이 명시적으로 구성되지 않고 `window.cordova`가 존재하면 어댑터가 자동으로 선택합니다. 로그인 시 사용자가 Keycloak과 상호작용하고 그 후 `http://localhost`로 리다이렉트하여 앱으로 돌아갈 수 있게 하는 [InApp Browser](https://cordova.apache.org/docs/en/latest/reference/cordova-plugin-inappbrowser/)를 엽니다. 이 동작 때문에 관리 콘솔의 클라이언트 구성 섹션에서 이 URL을 유효한 리다이렉트 URI로 화이트리스트에 추가합니다.

이 모드는 설정하기 쉽지만 몇 가지 단점도 있습니다:

- InApp-Browser는 앱에 내장된 브라우저이며 휴대폰의 기본 브라우저가 아닙니다. 따라서 설정이 다르고 저장된 자격 증명을 사용할 수 없습니다.
- InApp-Browser는 더 복잡한 테마를 렌더링할 때 특히 더 느릴 수 있습니다.
- 이 모드를 사용하기 전에 보안 문제를 고려해야 합니다. 예를 들어 앱이 로그인 페이지를 렌더링하는 브라우저를 완전히 제어하기 때문에 사용자의 자격 증명에 접근할 수 있으므로, 신뢰하지 않는 앱에서의 사용을 허용하지 마세요.

대안 모드는 `cordova-native`이며 다른 접근 방식을 취합니다. 시스템의 브라우저를 사용하여 로그인 페이지를 엽니다. 사용자가 인증되면 브라우저는 특별한 URL을 사용하여 애플리케이션으로 다시 리다이렉트합니다. 그로부터 Keycloak 어댑터는 URL에서 코드 또는 토큰을 읽어 로그인을 완료할 수 있습니다.

`init()` 메서드에 어댑터 유형 `cordova-native`를 전달하여 네이티브 모드를 활성화할 수 있습니다:

```javascript
await keycloak.init({
    adapter: 'cordova-native'
});
```

이 어댑터에는 두 가지 추가 플러그인이 필요합니다:

- [cordova-plugin-browsertab](https://github.com/google/cordova-plugin-browsertab): 앱이 시스템의 브라우저에서 웹 페이지를 열 수 있도록 합니다
- [cordova-plugin-deeplinks](https://github.com/e-imaxina/cordova-plugin-deeplinks): 브라우저가 특별한 URL을 통해 앱으로 다시 리다이렉트할 수 있도록 합니다

앱에 링크하는 기술적 세부 사항은 플랫폼마다 다르며 특별한 설정이 필요합니다.
자세한 지침은 [딥링크 플러그인 문서](https://github.com/e-imaxina/cordova-plugin-deeplinks/blob/master/README.md)의 Android 및 iOS 섹션을 참조하세요.

앱을 여는 여러 종류의 링크가 있습니다:

- `myapp://login` 또는 `android-app://com.example.myapp/https/example.com/login`과 같은 커스텀 스킴(custom scheme).
- [Universal Links (iOS)](https://developer.apple.com/documentation/xcode/allowing-apps-and-websites-to-link-to-your-content/) / [Deep Links (Android)](https://developer.android.com/training/app-links/deep-linking).

전자는 설정하기 더 쉽고 더 안정적으로 작동하는 경향이 있지만, 후자는 고유하며 도메인 소유자만 등록할 수 있으므로 추가적인 보안을 제공합니다. 커스텀 URL은 iOS에서 더 이상 사용되지 않습니다(deprecated). 최상의 안정성을 위해 커스텀 URL 링크를 폴백으로 사용하는 사이트와 결합한 유니버설 링크 사용을 권장합니다.

또한, 어댑터와의 호환성을 향상시키기 위해 다음 단계를 권장합니다:

- iOS의 유니버설 링크는 `response-mode`를 `query`로 설정할 때 더 안정적으로 작동하는 것 같습니다
- 리다이렉트 시 Android가 앱의 새 인스턴스를 열지 않도록 하려면 `config.xml`에 다음 스니펫을 추가합니다:

```xml
<preference name="AndroidLaunchMode" value="singleTask" />
```

## 커스텀 어댑터(Custom Adapters)

어떤 상황에서는 Capacitor와 같이 기본적으로 지원되지 않는 환경에서 어댑터를 실행해야 할 수 있습니다. 이러한 환경에서 JavaScript 클라이언트를 사용하려면 커스텀 어댑터를 전달할 수 있습니다. 예를 들어, 써드파티 라이브러리가 어댑터를 안정적으로 실행할 수 있도록 하는 어댑터를 제공할 수 있습니다:

```javascript
import Keycloak from 'keycloak-js';
import KeycloakCapacitorAdapter from 'keycloak-capacitor-adapter';

const keycloak = new Keycloak({
    url: "http://keycloak-server",
    realm: "my-realm",
    clientId: "my-app"
});

await keycloak.init({
    adapter: KeycloakCapacitorAdapter,
});
```

이 특정 패키지는 존재하지 않지만, 그러한 어댑터가 클라이언트에 어떻게 전달될 수 있는지를 잘 보여주는 예입니다.

직접 어댑터를 만들 수도 있습니다. 이를 위해 `KeycloakAdapter` 인터페이스에 설명된 메서드를 구현해야 합니다. 예를 들어 다음 TypeScript 코드는 모든 메서드가 올바르게 구현되도록 보장합니다:

```typescript
import Keycloak, { KeycloakAdapter } from 'keycloak-js';

// Implement the 'KeycloakAdapter' interface so that all required methods are guaranteed to be present.
const MyCustomAdapter: KeycloakAdapter = {
    async login(options) {
        // Write your own implementation here.
    }

    // The other methods go here...
};

const keycloak = new Keycloak({
    url: "http://keycloak-server",
    realm: "my-realm",
    clientId: "my-app"
});

await keycloak.init({
    adapter: MyCustomAdapter,
});
```

TypeScript 없이도 타입 정보를 생략하여 이 작업을 수행할 수 있지만, 인터페이스를 올바르게 구현하는 것은 전적으로 사용자에게 달려 있습니다.

## 추적 보호 기능이 있는 최신 브라우저(Modern Browsers with Tracking Protection) {#modern-browsers}

일부 브라우저의 최신 버전에서는 Chrome의 SameSite 또는 완전히 차단된 써드파티 쿠키와 같이 써드파티에 의한 사용자 추적을 방지하기 위한 다양한 쿠키 정책이 적용됩니다. 이러한 정책은 시간이 지남에 따라 더 제한적이 되고 다른 브라우저에도 채택될 가능성이 있습니다. 결국 써드파티 컨텍스트의 쿠키는 브라우저에서 완전히 지원되지 않고 차단될 수 있습니다. 결과적으로 영향을 받는 어댑터 기능은 궁극적으로 더 이상 사용되지 않을 수 있습니다.

어댑터는 세션 상태 iframe, *무음* `check-sso`, 그리고 일반(비무음) `check-sso`에도 부분적으로 써드파티 쿠키를 의존합니다. 이러한 기능은 브라우저가 쿠키에 대해 얼마나 제한적인지에 따라 기능이 제한되거나 완전히 비활성화됩니다. 어댑터는 이 설정을 감지하고 그에 따라 반응하려고 합니다.

### "SameSite=Lax by Default" 정책이 있는 브라우저(Browsers with "SameSite=Lax by Default" Policy)

Keycloak 측과 애플리케이션 측 모두 SSL/TLS 연결이 구성된 경우 모든 기능이 지원됩니다. 예를 들어 Chrome은 버전 84부터 영향을 받습니다.

### 써드파티 쿠키가 차단된 브라우저(Browsers with Blocked Third-Party Cookies)

세션 상태 iframe은 지원되지 않으며, 어댑터가 이러한 브라우저 동작을 감지하면 자동으로 비활성화됩니다. 이는 어댑터가 Single Sign-Out 감지를 위해 세션 쿠키를 사용할 수 없으며 순전히 토큰에만 의존해야 한다는 것을 의미합니다. 결과적으로 사용자가 다른 창에서 로그아웃하면, 어댑터를 사용하는 애플리케이션은 애플리케이션이 액세스 토큰을 갱신하려고 할 때까지 로그아웃되지 않습니다. 따라서 가능한 한 빨리 로그아웃이 감지될 수 있도록 액세스 토큰 수명을 비교적 짧게 설정하는 것을 고려하세요. 자세한 내용은 [세션 및 토큰 타임아웃](https://www.keycloak.org/docs/latest/server_admin/#_timeouts)을 참조하세요.

*무음* `check-sso`는 지원되지 않으며 기본적으로 일반(비무음) `check-sso`로 폴백됩니다. 이 동작은 `init` 메서드에 전달하는 옵션에서 `silentCheckSsoFallback: false`를 설정하여 변경할 수 있습니다. 이 경우 제한적인 브라우저 동작이 감지되면 `check-sso`가 완전히 비활성화됩니다.

일반 `check-sso`도 영향을 받습니다. 세션 상태 iframe이 지원되지 않으므로, 어댑터가 초기화될 때 사용자의 로그인 상태를 확인하기 위해 Keycloak으로 추가 리다이렉트를 해야 합니다. 이 확인은 iframe이 사용자가 로그인되어 있는지 알려주는 데 사용되는 표준 동작과 다르며, 리다이렉트는 사용자가 로그아웃된 경우에만 수행됩니다.

영향을 받는 브라우저의 예는 Safari 버전 13.1부터입니다.

## API 레퍼런스(API Reference)

### 생성자(Constructor)

어댑터를 구성하는 권장 방법은 설정을 직접 전달하는 것입니다:

```javascript
new Keycloak({
    url: "http://keycloak-server",
    realm: "my-realm",
    clientId: "my-app"
});
```

또는 설정이 포함된 JSON 파일의 URL을 전달하는 것도 가능합니다:

```javascript
new Keycloak("http://your-app/adapter-config.json");
```

JSON 구성 파일에는 다음 필드가 포함되어야 합니다:

```json
{
    "auth-server-url": "https://auth.example.com",
    "realm": "my-realm",
    "resource": "my-app"
}
```

JSON 구성 파일을 사용하면 초기화 전에 추가 요청이 트리거되므로 성능상의 이유로 권장하지 않습니다.

### 프로퍼티(Properties)

**authenticated**
사용자가 인증된 경우 `true`, 그렇지 않으면 `false`입니다.

**token**
서비스에 대한 요청의 `Authorization` 헤더에 보낼 수 있는 base64 인코딩된 토큰입니다.

**tokenParsed**
JavaScript 객체로 파싱된 토큰입니다.

**subject**
사용자 ID입니다.

**idToken**
base64 인코딩된 ID 토큰입니다.

**idTokenParsed**
JavaScript 객체로 파싱된 ID 토큰입니다.

**realmAccess**
토큰과 연결된 렐름 역할(realm roles)입니다.

**resourceAccess**
토큰과 연결된 리소스 역할(resource roles)입니다.

**refreshToken**
새 토큰을 검색하는 데 사용할 수 있는 base64 인코딩된 리프레시 토큰입니다.

**refreshTokenParsed**
JavaScript 객체로 파싱된 리프레시 토큰입니다.

**timeSkew**
브라우저 시간과 Keycloak 서버 사이의 예상 시간 차이(초)입니다. 이 값은 추정치이지만 토큰이 만료되었는지 여부를 확인할 때 충분히 정확합니다.

**responseMode**
init에서 전달된 응답 모드(response mode)입니다 (기본값은 fragment).

**flow**
init에서 전달된 플로우입니다.

**adapter**
라이브러리가 리다이렉트 및 기타 브라우저 관련 기능을 처리하는 방식을 재정의할 수 있습니다.
사용 가능한 옵션:

- "default" - 라이브러리가 리다이렉트에 브라우저 API를 사용합니다 (기본값)
- "cordova" - 라이브러리가 InAppBrowser cordova 플러그인을 사용하여 Keycloak 로그인/등록 페이지를 로드하려고 시도합니다 (라이브러리가 Cordova 생태계에서 작동할 때 자동으로 사용됨)
- "cordova-native" - 라이브러리가 BrowserTabs cordova 플러그인을 사용하여 휴대폰의 시스템 브라우저로 로그인 및 등록 페이지를 열려고 시도합니다. 앱으로 다시 리다이렉트하기 위한 추가 설정이 필요합니다 ([Cordova를 사용하는 하이브리드 앱](#hybrid-apps-with-cordova) 참조).
- "custom" - 커스텀 어댑터를 구현할 수 있습니다 (고급 사용 사례에만 해당)

**responseType**
로그인 요청과 함께 Keycloak에 전송되는 응답 유형입니다. 초기화 중 사용된 플로우 값에 따라 결정되지만, 이 값을 설정하여 재정의할 수 있습니다.

### 메서드(Methods)

**init(options)**

어댑터를 초기화하기 위해 호출됩니다.

Options는 Object이며, 다음을 포함합니다:

- useNonce - 인증 응답이 요청과 일치하는지 확인하기 위해 암호화 논스(nonce)를 추가합니다 (기본값은 `true`).
- onLoad - 로드 시 수행할 작업을 지정합니다. 지원되는 값은 `login-required` 또는 `check-sso`입니다.
- redirectUri - 로그인 또는 로그아웃 후 리다이렉트할 기본 URI를 지정합니다. 현재 어댑터 'cordova-native'와 'default'에서 지원됩니다.
- silentCheckSsoRedirectUri - onLoad가 'check-sso'로 설정된 경우 무음 인증 확인을 위한 리다이렉트 URI를 설정합니다.
- silentCheckSsoFallback - *무음* `check-sso`가 브라우저에서 지원되지 않을 때 일반 `check-sso`로 폴백을 활성화합니다 (기본값은 `true`).
- token - 토큰의 초기값을 설정합니다.
- refreshToken - 리프레시 토큰의 초기값을 설정합니다.
- idToken - ID 토큰의 초기값을 설정합니다 (토큰 또는 refreshToken과 함께만 사용).
- scope - Keycloak 로그인 엔드포인트에 대한 기본 범위(scope) 매개변수를 설정합니다. 공백으로 구분된 범위 목록을 사용합니다. 이는 일반적으로 특정 클라이언트에 정의된 [클라이언트 범위](https://www.keycloak.org/docs/latest/server_admin/#_client_scopes)를 참조합니다. 어댑터는 항상 `openid` 범위를 목록에 추가합니다. 예를 들어 범위 옵션 `address phone`을 입력하면 Keycloak에 대한 요청에 범위 매개변수 `scope=openid address phone`이 포함됩니다. 여기서 지정된 기본 범위는 `login()` 옵션이 범위를 명시적으로 지정하는 경우 덮어쓰여집니다.
- timeSkew - 로컬 시간과 Keycloak 서버 사이의 시간 편차(초)에 대한 초기값을 설정합니다 (토큰 또는 refreshToken과 함께만 사용).
- checkLoginIframe - 로그인 상태 모니터링을 활성화/비활성화하도록 설정합니다 (기본값은 `true`).
- checkLoginIframeInterval - 로그인 상태 확인 간격을 설정합니다 (기본값은 5초).
- responseMode - 로그인 요청 시 Keycloak 서버에 전송하는 OpenID Connect 응답 모드를 설정합니다. 유효한 값은 `query` 또는 `fragment`입니다. 기본값은 `fragment`이며, 이는 성공적인 인증 후 Keycloak이 URL 단편에 추가된 OpenID Connect 매개변수로 JavaScript 애플리케이션으로 리다이렉트함을 의미합니다. 일반적으로 `query`보다 더 안전하고 권장됩니다.
- flow - OpenID Connect 플로우를 설정합니다. 유효한 값은 `standard`, `implicit` 또는 `hybrid`입니다.
- enableLogging - Keycloak에서 콘솔로의 로그 메시지를 활성화합니다 (기본값은 `false`).
- pkceMethod - 사용할 증명 키 코드 교환(PKCE, [Proof Key Code Exchange](https://datatracker.ietf.org/doc/html/rfc7636)) 메서드입니다. 이 값을 구성하면 PKCE 메커니즘이 활성화됩니다. 사용 가능한 옵션:
  - "S256" - SHA256 기반 PKCE 메서드 (기본값)
  - false - PKCE가 비활성화됩니다.
- messageReceiveTimeout - Keycloak 서버에서 메시지 응답을 기다리는 제한 시간(밀리초)을 설정합니다. 예를 들어 써드파티 쿠키 확인 중 메시지를 기다릴 때 사용됩니다. 기본값은 10000입니다.
- locale - onLoad가 'login-required'인 경우 [OIDC 1.0 사양의 섹션 3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#AuthRequest)에 따라 'ui_locales' 쿼리 매개변수를 설정합니다.

초기화가 완료될 때 resolve되는 promise를 반환합니다.

---

**login(options)**

로그인 폼으로 리다이렉트하며, Promise를 반환합니다.

Options는 선택적 Object이며, 다음을 포함합니다:

- redirectUri - 로그인 후 리다이렉트할 URI를 지정합니다.
- prompt - 이 매개변수를 사용하면 Keycloak 서버 측에서 로그인 플로우를 약간 커스터마이징할 수 있습니다. 예를 들어 값 `login`인 경우 로그인 화면 표시를 강제합니다. 또는 클라이언트에 `Consent Required`가 있는 경우 값 `consent`에 대한 동의 화면 표시를 강제합니다. 마지막으로 값 `none`을 사용하면 사용자에게 로그인 화면이 표시되지 않도록 할 수 있으며, 이는 사용자가 이미 인증된 경우 SSO만 확인하는 데 유용합니다 (이는 위에서 설명한 값 `check-sso`를 사용한 `onLoad` 확인과 관련됩니다).
- maxAge - 사용자가 이미 인증된 경우에만 사용됩니다. 사용자 인증이 발생한 이후의 최대 시간을 지정합니다. 사용자가 `maxAge`보다 더 오래 인증되어 있으면 SSO는 무시되고 다시 인증해야 합니다.
- loginHint - 로그인 폼의 사용자 이름/이메일 필드를 미리 채우는 데 사용됩니다.
- scope - 이 특정 로그인에 대해 `init`에 구성된 범위를 다른 값으로 재정의합니다.
- idpHint - 로그인 페이지 표시를 건너뛰고 지정된 아이덴티티 프로바이더(identity provider)로 자동 리다이렉트하도록 Keycloak에 지시하는 데 사용됩니다. 자세한 내용은 [아이덴티티 프로바이더 문서](https://www.keycloak.org/docs/latest/server_admin/#_client_suggested_idp)를 참조하세요.
- acr - Keycloak 서버에 `claims` 매개변수 내에 전송될 `acr` 클레임에 관한 정보를 포함합니다. 일반적인 사용은 단계별 인증(step-up authentication)을 위한 것입니다. 사용 예: `{ values: ["silver", "gold"], essential: true }`. 자세한 내용은 OpenID Connect 사양 및 [단계별 인증 문서](https://www.keycloak.org/docs/latest/server_admin/#_step-up-flow)를 참조하세요.
- acrValues - 인증 컨텍스트 클래스 참조(authentication context class reference)를 나타내는 `acr_values` 매개변수를 생성하며, 클라이언트가 인증 메커니즘과 같은 필요한 보증 수준 요구사항을 선언할 수 있습니다. [OpenID Connect MODRNA Authentication Profile 1.0의 섹션 4. acr_values 요청 값 및 보증 수준](https://openid.net/specs/openid-connect-modrna-authentication-1_0.html#acr_values)을 참조하세요.
- action - 값이 `register`인 경우 사용자가 등록 페이지로 리다이렉트됩니다. 자세한 내용은 [클라이언트가 요청한 등록 섹션](https://www.keycloak.org/docs/latest/server_admin/#_registration-rc-client-flows)을 참조하세요. 값이 `UPDATE_PASSWORD`이거나 지원되는 다른 필수 작업인 경우, 사용자는 비밀번호 재설정 페이지 또는 다른 필수 작업 페이지로 리다이렉트됩니다. 그러나 사용자가 인증되지 않은 경우, 사용자는 로그인 페이지로 전송되고 인증 후 리다이렉트됩니다. 자세한 내용은 [애플리케이션 시작 작업(Application Initiated Action) 섹션](https://www.keycloak.org/docs/latest/server_admin/#con-aia_server_administration_guide)을 참조하세요.
- locale - [OIDC 1.0 사양의 섹션 3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#AuthRequest)에 따라 'ui_locales' 쿼리 매개변수를 설정합니다.
- cordovaOptions - Cordova 인앱 브라우저(in-app-browser)에 전달되는 인수를 지정합니다 (해당하는 경우). `hidden` 및 `location` 옵션은 이 인수의 영향을 받지 않습니다. 모든 사용 가능한 옵션은 https://cordova.apache.org/docs/en/latest/reference/cordova-plugin-inappbrowser/ 에 정의되어 있습니다. 사용 예: `{ zoom: "no", hardwareback: "yes" }`.

---

**createLoginUrl(options)**

로그인 폼의 URL을 포함하는 Promise를 반환합니다.

Options는 선택적 Object이며, `login` 함수와 동일한 옵션을 지원합니다.

---

**logout(options)**

로그아웃으로 리다이렉트합니다.

Options는 Object이며, 다음을 포함합니다:

- redirectUri - 로그아웃 후 리다이렉트할 URI를 지정합니다.

---

**createLogoutUrl(options)**

사용자를 로그아웃하는 URL을 반환합니다.

Options는 Object이며, 다음을 포함합니다:

- redirectUri - 로그아웃 후 리다이렉트할 URI를 지정합니다.

---

**register(options)**

등록 폼으로 리다이렉트합니다. action = 'register' 옵션으로 login을 호출하는 단축키입니다.

Options는 login 메서드와 동일하지만 'action'이 'register'로 설정됩니다.

---

**createRegisterUrl(options)**

등록 페이지의 URL을 포함하는 Promise를 반환합니다. action = 'register' 옵션으로 createLoginUrl을 호출하는 단축키입니다.

Options는 createLoginUrl 메서드와 동일하지만 'action'이 'register'로 설정됩니다.

---

**accountManagement()**

계정 콘솔(Account Console)로 리다이렉트합니다.

---

**createAccountUrl(options)**

계정 콘솔의 URL을 반환합니다.

Options는 Object이며, 다음을 포함합니다:

- redirectUri - 애플리케이션으로 다시 리다이렉트할 때 리다이렉트할 URI를 지정합니다.

---

**hasRealmRole(role)**

토큰에 지정된 렐름 역할이 있으면 true를 반환합니다.

---

**hasResourceRole(role, resource)**

토큰에 리소스에 대한 지정된 역할이 있으면 true를 반환합니다 (resource는 선택 사항이며, 지정되지 않으면 clientId가 사용됩니다).

---

**loadUserProfile()**

사용자 프로필을 로드합니다.

프로필로 resolve되는 promise를 반환합니다.

예를 들어:

```javascript
try {
    const profile = await keycloak.loadUserProfile();
    console.log('Retrieved user profile:', profile);
} catch (error) {
    console.error('Failed to load user profile:', error);
}
```

---

**isTokenExpired(minValidity)**

토큰이 만료되기 전에 minValidity초 미만이 남아 있으면 true를 반환합니다 (minValidity는 선택 사항이며, 지정되지 않으면 0이 사용됩니다).

---

**updateToken(minValidity)**

토큰이 minValidity초 내에 만료되면 (minValidity는 선택 사항이며, 지정되지 않으면 5가 사용됩니다) 토큰이 갱신됩니다.
-1이 minValidity로 전달되면 토큰이 강제로 갱신됩니다.
세션 상태 iframe이 활성화된 경우 세션 상태도 확인됩니다.

토큰이 갱신되었는지 여부를 나타내는 boolean으로 resolve되는 promise를 반환합니다.

예를 들어:

```javascript
try {
    const refreshed = await keycloak.updateToken(5);
    console.log(refreshed ? 'Token was refreshed' : 'Token is still valid');
} catch (error) {
    console.error('Failed to refresh the token:', error);
}
```

---

**clearToken()**

토큰을 포함한 인증 상태를 초기화합니다.
예를 들어 토큰 업데이트에 실패하는 경우와 같이 애플리케이션이 세션이 만료된 것을 감지한 경우 유용할 수 있습니다.

이를 호출하면 onAuthLogout 콜백 리스너가 호출됩니다.

### 콜백 이벤트(Callback Events)

어댑터는 특정 이벤트에 대한 콜백 리스너 설정을 지원합니다. 이 리스너들은 `init()` 메서드 호출 전에 설정해야 한다는 점을 기억하세요.

예를 들어:

```javascript
keycloak.onAuthSuccess = () => console.log('Authenticated!');
```

사용 가능한 이벤트는 다음과 같습니다:

- **onReady(authenticated)** - 어댑터가 초기화될 때 호출됩니다.
- **onAuthSuccess** - 사용자가 성공적으로 인증될 때 호출됩니다.
- **onAuthError** - 인증 중 오류가 발생한 경우 호출됩니다.
- **onAuthRefreshSuccess** - 토큰이 갱신될 때 호출됩니다.
- **onAuthRefreshError** - 토큰을 갱신하는 동안 오류가 발생한 경우 호출됩니다.
- **onAuthLogout** - 사용자가 로그아웃된 경우 호출됩니다 (세션 상태 iframe이 활성화된 경우 또는 Cordova 모드에서만 호출됩니다).
- **onTokenExpired** - 액세스 토큰이 만료될 때 호출됩니다. 리프레시 토큰이 있는 경우 updateToken으로 토큰을 갱신할 수 있으며, 리프레시 토큰이 없는 경우(즉, 암묵적 플로우의 경우)에는 새 액세스 토큰을 얻기 위해 로그인 화면으로 리다이렉트할 수 있습니다.
