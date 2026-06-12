---
source: https://www.keycloak.org/securing-apps/nodejs-adapter
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# Keycloak Node.js 어댑터
> 원문 제목(EN): Keycloak Node.js adapter
> 원문: https://www.keycloak.org/securing-apps/nodejs-adapter

Keycloak은 서버 사이드 JavaScript 앱을 보호하기 위해 [Connect](https://github.com/senchalabs/connect) 위에 구축된 Node.js 어댑터를 제공합니다. 이 어댑터의 목표는 [Express.js](https://expressjs.com/)와 같은 프레임워크와 통합할 수 있을 만큼 충분히 유연하게 설계되는 것이었습니다. 어댑터는 내부적으로 OpenID Connect 프로토콜을 사용합니다. OpenID Connect 엔드포인트와 기능에 대한 보다 일반적인 정보는 [OpenID Connect로 애플리케이션 및 서비스 보안](https://www.keycloak.org/securing-apps/oidc-layers#_oidc_available_endpoints) 가이드를 참조하십시오.

이 라이브러리는 [Keycloak 조직의 npm](https://www.npmjs.com/package/keycloak-connect)에서 직접 다운로드할 수 있으며, 소스 코드는 [GitHub](https://github.com/keycloak/keycloak-nodejs-connect)에서 확인할 수 있습니다.

Node.js 어댑터를 사용하려면, 먼저 Keycloak Admin Console에서 애플리케이션을 위한 클라이언트(client)를 생성해야 합니다. 어댑터는 public, confidential, bearer-only 접근 타입을 지원합니다. 어느 것을 선택할지는 사용 사례 시나리오에 따라 다릅니다.

클라이언트가 생성되면, 오른쪽 상단의 **Action**을 클릭하고 **Download adapter config**를 선택합니다. **Format**에서 **Keycloak OIDC JSON**을 선택하고 **Download**를 클릭합니다. 다운로드된 `keycloak.json` 파일을 프로젝트의 루트 폴더에 배치합니다.

## 설치(Installation)

[Node.js](https://nodejs.org)가 이미 설치되어 있다고 가정하고, 애플리케이션을 위한 폴더를 생성합니다:

```
mkdir myapp && cd myapp
```

`npm init` 명령어를 사용하여 애플리케이션을 위한 `package.json`을 생성합니다. 이제 의존성 목록에 Keycloak connect 어댑터를 추가합니다:

```json
    "dependencies": {
        "keycloak-connect": "26.1.1"
    }
```

## 사용법(Usage)

**Keycloak 클래스 인스턴스화(Instantiate a Keycloak class)**

`Keycloak` 클래스는 구성(configuration) 및 애플리케이션과의 통합을 위한 중심 지점을 제공합니다. 가장 단순한 생성 방법은 인자 없이 사용하는 것입니다.

프로젝트 루트 디렉토리에 `server.js`라는 파일을 생성하고 다음 코드를 추가합니다:

```javascript
    const session = require('express-session');
    const Keycloak = require('keycloak-connect');

    const memoryStore = new session.MemoryStore();
    const keycloak = new Keycloak({ store: memoryStore });
```

`express-session` 의존성을 설치합니다:

```
    npm install express-session
```

`server.js` 스크립트를 시작하려면 `package.json`의 'scripts' 섹션에 다음 명령어를 추가합니다:

```
    "scripts": {
        "test": "echo \"Error: no test specified\" && exit 1",
        "start": "node server.js"
    },
```

이제 다음 명령어로 서버를 실행할 수 있습니다:

```
    npm run start
```

기본적으로 이 설정은 애플리케이션의 메인 실행 파일 옆에(우리의 경우 루트 폴더에) 위치한 `keycloak.json` 파일을 찾아서 공개 키(public key), 렐름(realm) 이름, 각종 URL 등 Keycloak 관련 설정을 초기화합니다.

이 경우 Keycloak Admin Console에 접근하기 위해 Keycloak 배포가 필요합니다.

[Podman](https://www.keycloak.org/getting-started/getting-started-podman) 또는 [Docker](https://www.keycloak.org/getting-started/getting-started-docker)로 Keycloak Admin Console을 배포하는 방법에 대한 링크를 참조하십시오.

이제 Keycloak Admin Console → 클라이언트(clients, 왼쪽 사이드바) → 클라이언트 선택 → Installation → Format Option → Keycloak OIDC JSON → Download 순으로 방문하여 `keycloak.json` 파일을 얻을 준비가 되었습니다.

다운로드한 파일을 프로젝트 루트 폴더에 붙여 넣습니다.

이 방법으로 인스턴스화하면 합리적인 모든 기본값이 사용됩니다. 대안으로, `keycloak.json` 파일 대신 구성 객체(configuration object)를 직접 제공하는 것도 가능합니다:

```javascript
    const kcConfig = {
        clientId: 'myclient',
        bearerOnly: true,
        serverUrl: 'http://localhost:8080{kc_base_path}',
        realm: 'myrealm',
        realmPublicKey: 'MIIBIjANB...'
    };

    const keycloak = new Keycloak({ store: memoryStore }, kcConfig);
```

애플리케이션은 다음을 사용하여 사용자를 선호하는 아이덴티티 프로바이더(identity provider)로 리다이렉트할 수도 있습니다:

```javascript
    const keycloak = new Keycloak({ store: memoryStore, idpHint: myIdP }, kcConfig);
```

**웹 세션 저장소 구성(Configuring a web session store)**

인증의 서버 사이드 상태를 관리하기 위해 웹 세션을 사용하려면, 최소한 `store` 매개변수를 사용하여 `Keycloak(…)` 을 초기화해야 합니다. 이 때 `express-session`이 실제로 사용하는 세션 저장소(session store)를 전달해야 합니다.

```javascript
    const session = require('express-session');
    const memoryStore = new session.MemoryStore();

    // Configure session
    app.use(
      session({
        secret: 'mySecret',
        resave: false,
        saveUninitialized: true,
        store: memoryStore,
      })
    );

    const keycloak = new Keycloak({ store: memoryStore });
```

**사용자 정의 scope 값 전달(Passing a custom scope value)**

기본적으로 `openid` scope 값이 Keycloak의 로그인 URL에 쿼리 파라미터로 전달되지만, 추가적인 사용자 정의 값을 더할 수 있습니다:

```javascript
    const keycloak = new Keycloak({ scope: 'offline_access' });
```

## 미들웨어 설치(Installing middleware)

인스턴스화가 완료되면, Connect 호환 앱에 미들웨어(middleware)를 설치합니다.

이를 위해 먼저 Express를 설치해야 합니다:

```
    npm install express
```

그런 다음 아래와 같이 프로젝트에 Express를 require합니다:

```javascript
    const express = require('express');
    const app = express();
```

그리고 아래 코드를 추가하여 Express에 Keycloak 미들웨어를 구성합니다:

```javascript
    app.use( keycloak.middleware() );
```

마지막으로, `main.js`에 다음 코드를 추가하여 서버가 포트 3000에서 HTTP 요청을 수신하도록 설정합니다:

```javascript
    app.listen(3000, function () {
        console.log('App listening on port 3000');
    });
```

## 프록시 구성(Configuration for proxies)

애플리케이션이 SSL 연결을 종료하는 프록시(proxy) 뒤에서 실행 중이라면, [express behind proxies](https://expressjs.com/en/guide/behind-proxies.html) 가이드에 따라 Express를 구성해야 합니다. 잘못된 프록시 구성은 유효하지 않은 리다이렉트 URI(redirect URI)가 생성되는 원인이 될 수 있습니다.

구성 예시:

```javascript
    const app = express();

    app.set( 'trust proxy', true );

    app.use( keycloak.middleware() );
```

## 리소스 보호(Protecting resources)

**단순 인증(Simple authentication)**

리소스에 접근하기 전에 사용자가 인증(authenticated)되어야 함을 강제하려면, 인자 없이 `keycloak.protect()`를 사용합니다:

```javascript
    app.get( '/complain', keycloak.protect(), complaintHandler );
```

**역할 기반 권한 부여(Role-based authorization)**

현재 앱의 애플리케이션 역할(role)로 리소스를 보호하려면:

```javascript
    app.get( '/special', keycloak.protect('special'), specialHandler );
```

**다른** 앱의 애플리케이션 역할로 리소스를 보호하려면:

```javascript
    app.get( '/extra-special', keycloak.protect('other-app:special'), extraSpecialHandler );
```

렐름 역할(realm role)로 리소스를 보호하려면:

```javascript
    app.get( '/admin', keycloak.protect( 'realm:admin' ), adminHandler );
```

**리소스 기반 권한 부여(Resource-Based Authorization)**

리소스 기반 권한 부여(Resource-Based Authorization)를 사용하면 Keycloak에 정의된 정책(policy) 집합을 기반으로 리소스와 해당 특정 메서드/액션을 보호할 수 있습니다. 즉, 권한 부여 로직을 애플리케이션 외부로 분리(externalizing)할 수 있습니다. 이는 리소스를 보호하는 데 사용할 수 있는 `keycloak.enforcer` 메서드를 노출함으로써 구현됩니다.

```javascript
    app.get('/apis/me', keycloak.enforcer('user:profile'), userProfileHandler);
```

`keycloak-enforcer` 메서드는 `response_mode` 구성 옵션의 값에 따라 두 가지 모드로 동작합니다.

```javascript
    app.get('/apis/me', keycloak.enforcer('user:profile', {response_mode: 'token'}), userProfileHandler);
```

`response_mode`가 `token`으로 설정된 경우, 애플리케이션으로 전송된 bearer 토큰이 나타내는 주체(subject)를 대신하여 서버로부터 권한(permissions)을 획득합니다. 이 경우 Keycloak은 서버가 부여한 권한과 함께 새로운 액세스 토큰(access token)을 발급합니다. 서버가 예상된 권한을 가진 토큰으로 응답하지 않으면 요청이 거부됩니다. 이 모드를 사용할 때 다음과 같이 요청에서 토큰을 얻을 수 있습니다:

```javascript
    app.get('/apis/me', keycloak.enforcer('user:profile', {response_mode: 'token'}), function (req, res) {
        const token = req.kauth.grant.access_token.content;
        const permissions = token.authorization ? token.authorization.permissions : undefined;

        // show user profile
    });
```

애플리케이션이 세션을 사용하고 서버의 이전 결정을 캐시하고 싶거나, 리프레시 토큰(refresh token)을 자동으로 처리하고 싶을 때 이 모드를 사용하는 것이 좋습니다. 이 모드는 클라이언트와 리소스 서버 역할을 동시에 하는 애플리케이션에 특히 유용합니다.

`response_mode`가 `permissions`(기본 모드)로 설정된 경우, 서버는 새로운 액세스 토큰을 발급하지 않고 부여된 권한 목록만 반환합니다. 새 토큰을 발급하지 않는 것 외에도, 이 메서드는 서버가 부여한 권한을 다음과 같이 `request`를 통해 노출합니다:

```javascript
    app.get('/apis/me', keycloak.enforcer('user:profile', {response_mode: 'permissions'}), function (req, res) {
        const permissions = req.permissions;

        // show user profile
    });
```

사용 중인 `response_mode`에 관계없이, `keycloak.enforcer` 메서드는 먼저 애플리케이션으로 전송된 bearer 토큰 내의 권한을 확인합니다. bearer 토큰이 이미 예상된 권한을 포함하고 있다면, 결정을 얻기 위해 서버와 통신할 필요가 없습니다. 이는 클라이언트가 보호된 리소스에 접근하기 전에 서버로부터 예상된 권한이 포함된 액세스 토큰을 획득할 수 있는 경우에 특히 유용합니다. 이를 통해 점진적 권한 부여(incremental authorization)와 같은 Keycloak Authorization Services의 기능을 활용하고, `keycloak.enforcer`가 리소스에 대한 접근을 적용할 때 서버에 대한 추가 요청을 피할 수 있습니다.

기본적으로 정책 강제자(policy enforcer)는 애플리케이션에 정의된 `client_id`(예: `keycloak.json`을 통해)를 사용하여 Keycloak Authorization Services를 지원하는 Keycloak의 클라이언트를 참조합니다. 이 경우 해당 클라이언트는 실제로 리소스 서버이므로 public일 수 없습니다.

애플리케이션이 public 클라이언트(프론트엔드)와 리소스 서버(백엔드) 역할을 동시에 수행하는 경우, 다음 구성을 사용하여 적용하려는 정책을 가진 Keycloak의 다른 클라이언트를 참조할 수 있습니다:

```javascript
      keycloak.enforcer('user:profile', {resource_server_id: 'my-apiserver'})
```

프론트엔드와 백엔드를 나타내기 위해 Keycloak에서 별도의 클라이언트를 사용하는 것을 권장합니다.

보호하려는 애플리케이션에 Keycloak authorization services가 활성화되어 있고 `keycloak.json`에 클라이언트 자격 증명(client credentials)이 정의된 경우, 정책의 결정에 활용할 수 있도록 서버에 추가적인 클레임(claims)을 푸시할 수 있습니다. 이를 위해 `claims` 구성 옵션을 정의할 수 있는데, 이 옵션은 푸시하려는 클레임이 담긴 JSON을 반환하는 `function`을 기대합니다:

```javascript
      app.get('/protected/resource', keycloak.enforcer(['resource:view', 'resource:write'], {
          claims: function(request) {
            return {
              "http.uri": ["/protected/resource"],
              "user.agent": // get user agent  from request
            }
          }
        }), function (req, res) {
          // access granted
```

애플리케이션 리소스를 보호하기 위해 Keycloak을 구성하는 방법에 대한 자세한 내용은 [Authorization Services 가이드](https://www.keycloak.org/docs/latest/authorization_services/)를 참조하십시오.

**고급 권한 부여(Advanced authorization)**

URL 자체의 일부를 기반으로 리소스를 보호하려면(각 섹션에 역할이 존재한다고 가정):

```javascript
    function protectBySection(token, request) {
      return token.hasRole( request.params.section );
    }

    app.get( '/:section/:page', keycloak.protect( protectBySection ), sectionHandler );
```

고급 로그인 구성(Advanced Login Configuration):

기본적으로 클라이언트가 bearer-only가 아닌 경우, 인증되지 않은 모든 요청은 Keycloak 로그인 페이지로 리다이렉트됩니다. 그러나 confidential 또는 public 클라이언트는 브라우저를 통해 접근하는 엔드포인트와 API 엔드포인트를 모두 호스팅할 수 있습니다. 인증되지 않은 API 요청에 대해 리다이렉트를 방지하고 대신 HTTP 401을 반환하려면 `redirectToLogin` 함수를 재정의할 수 있습니다.

예를 들어, 다음 재정의는 URL에 `/api/`가 포함되어 있는지 확인하고 해당 경우 로그인 리다이렉트를 비활성화합니다:

```javascript
    Keycloak.prototype.redirectToLogin = function(req) {
    const apiReqMatcher = /\/api\//i;
    return !apiReqMatcher.test(req.originalUrl || req.url);
    };
```

## 추가 URL(Additional URLs)

**명시적 사용자 트리거 로그아웃(Explicit user-triggered logout)**

기본적으로 미들웨어는 `/logout` 호출을 가로채서 사용자를 Keycloak 중심 로그아웃 워크플로우를 통해 처리합니다. 이는 `middleware()` 호출에 `logout` 구성 파라미터를 지정하여 변경할 수 있습니다:

```javascript
    app.use( keycloak.middleware( { logout: '/logoff' } ));
```

사용자 트리거 로그아웃이 호출될 때 쿼리 파라미터 `redirect_url`을 전달할 수 있습니다:

```
https://example.com/logoff?redirect_url=https%3A%2F%2Fexample.com%3A3000%2Flogged%2Fout
```

이 파라미터는 OIDC 로그아웃 엔드포인트의 리다이렉트 URL로 사용되며, 사용자는 `https://example.com/logged/out`으로 리다이렉트됩니다.

**Keycloak Admin 콜백(Keycloak Admin Callbacks)**

또한, 미들웨어는 단일 세션 또는 모든 세션을 로그아웃하기 위한 Keycloak 콘솔의 콜백(callback)을 지원합니다. 기본적으로 이러한 유형의 관리자 콜백은 루트 URL `/`에 상대적으로 발생하지만, `middleware()` 호출에 `admin` 파라미터를 제공하여 변경할 수 있습니다:

```javascript
    app.use( keycloak.middleware( { admin: '/callbacks' } );
```

## 완전한 예제(Complete example)

Node.js 어댑터 사용에 대한 완전한 예제는 [Keycloak quickstarts for Node.js](https://github.com/keycloak/keycloak-quickstarts/tree/main/nodejs/resource-server)에서 찾을 수 있습니다.

## `Node.js` 어댑터 업그레이드(Upgrading the `Node.js` adapter)

웹 애플리케이션에 복사된 `Node.js` 어댑터를 업그레이드하려면 다음 절차를 수행합니다.

**절차(Procedure)**

1. 새 어댑터 아카이브를 다운로드합니다.
2. 기존 `Node.js` 어댑터 디렉토리를 제거합니다.
3. 업데이트된 파일을 해당 위치에 압축 해제합니다.
4. 애플리케이션의 `package.json`에서 keycloak-connect에 대한 의존성을 변경합니다.
