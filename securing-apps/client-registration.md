---
source: https://www.keycloak.org/securing-apps/client-registration
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# 클라이언트 등록 서비스 사용하기
> 원문 제목(EN): Using the client registration service
> 원문: https://www.keycloak.org/securing-apps/client-registration

애플리케이션 또는 서비스가 Keycloak을 사용하려면 Keycloak에 클라이언트(client)를 등록해야 합니다.
관리자는 관리 콘솔(또는 관리 REST 엔드포인트)을 통해 이 작업을 수행할 수 있지만, 클라이언트가 Keycloak 클라이언트 등록 서비스(Client Registration Service)를 통해 직접 자신을 등록할 수도 있습니다.

클라이언트 등록 서비스는 Keycloak 클라이언트 표현(Client Representation), OpenID Connect 클라이언트 메타데이터(Client Meta Data), SAML 엔티티 디스크립터(Entity Descriptor)를 기본적으로 지원합니다.
클라이언트 등록 서비스 엔드포인트는 `/realms/<realm>/clients-registrations/<provider>` 입니다.

기본적으로 지원되는 `providers`는 다음과 같습니다:

- default - Keycloak Client Representation (JSON)
- install - Keycloak Adapter Configuration (JSON)
- openid-connect - OpenID Connect Client Metadata Description (JSON)
- saml2-entity-descriptor - SAML Entity Descriptor (XML)

이하 섹션에서 각 프로바이더의 사용 방법을 설명합니다.

## 인증(Authentication)

클라이언트 등록 서비스를 호출하려면 일반적으로 토큰이 필요합니다. 토큰은 베어러 토큰(bearer token), 초기 액세스 토큰(initial access token), 또는 등록 액세스 토큰(registration access token)이 될 수 있습니다.
토큰 없이 새 클라이언트를 등록하는 방법도 있지만, 이 경우 클라이언트 등록 정책(Client Registration Policies)을 구성해야 합니다(아래 참조).

### 베어러 토큰(Bearer token)

베어러 토큰은 사용자 또는 서비스 계정(Service Account)을 대신하여 발급될 수 있습니다. 엔드포인트를 호출하려면 다음 권한이 필요합니다(자세한 내용은 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/) 참조):

- create-client 또는 manage-client - 클라이언트 생성
- view-client 또는 manage-client - 클라이언트 조회
- manage-client - 클라이언트 업데이트 또는 삭제

베어러 토큰을 사용하여 클라이언트를 생성하는 경우, `create-client` 역할만 보유한 서비스 계정의 토큰을 사용하는 것을 권장합니다(자세한 내용은 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/) 참조).

### 초기 액세스 토큰(Initial Access Token)

새 클라이언트를 등록하는 데 권장되는 방식은 초기 액세스 토큰을 사용하는 것입니다.
초기 액세스 토큰은 클라이언트 생성에만 사용할 수 있으며, 만료 기간과 생성 가능한 클라이언트 수를 설정할 수 있습니다.

초기 액세스 토큰은 관리 콘솔에서 생성할 수 있습니다.
새 초기 액세스 토큰을 생성하려면 먼저 관리 콘솔에서 원하는 렐름(realm)을 선택한 후, 왼쪽 메뉴에서 `Client`를 클릭하고, 페이지에 표시된 탭에서 `Initial access token`을 클릭합니다.

이제 기존 초기 액세스 토큰 목록을 확인할 수 있습니다. 접근 권한이 있는 경우 더 이상 필요하지 않은 토큰을 삭제할 수 있습니다. 토큰의 값은 생성 시에만 확인할 수 있습니다. 새 토큰을 생성하려면 `Create`를 클릭합니다. 이 토큰의 유효 기간과 이 토큰으로 생성 가능한 클라이언트 수를 선택적으로 설정할 수 있습니다. `Save`를 클릭하면 토큰 값이 표시됩니다.

지금 이 토큰을 복사/붙여넣기 해두는 것이 중요합니다. 나중에 다시 확인할 수 없기 때문입니다. 만약 복사를 잊었다면 토큰을 삭제하고 새로 생성하십시오.

토큰 값은 클라이언트 등록 서비스를 호출할 때 요청의 Authorization 헤더에 추가하는 표준 베어러 토큰으로 사용됩니다.
예시:

```
Authorization: bearer eyJhbGciOiJSUz...
```

### 등록 액세스 토큰(Registration Access Token)

클라이언트 등록 서비스를 통해 클라이언트를 생성하면 응답에 등록 액세스 토큰이 포함됩니다.
등록 액세스 토큰은 나중에 클라이언트 구성을 조회하거나, 클라이언트를 업데이트하거나 삭제하는 데 사용할 수 있습니다.
등록 액세스 토큰은 베어러 토큰 또는 초기 액세스 토큰과 동일한 방식으로 요청에 포함됩니다.

기본적으로 등록 액세스 토큰 순환(rotation)이 활성화되어 있습니다. 이는 등록 액세스 토큰이 한 번만 유효하다는 것을 의미합니다. 토큰이 사용되면 응답에 새 토큰이 포함됩니다. 등록 액세스 토큰 순환은 [클라이언트 정책(Client Policies)](https://www.keycloak.org/docs/latest/server_admin/#_client_policies)을 사용하여 비활성화할 수 있습니다.

클라이언트가 클라이언트 등록 서비스 외부에서 생성된 경우에는 등록 액세스 토큰이 연결되지 않습니다.
관리 콘솔에서 토큰을 생성할 수 있습니다. 특정 클라이언트의 토큰을 분실한 경우에도 이 방법이 유용합니다.
새 토큰을 생성하려면 관리 콘솔에서 해당 클라이언트를 찾아 `Credentials`를 클릭한 후, `Generate registration access token`을 클릭합니다.

### 교차 출처 리소스 공유(CORS, Cross-Origin Resource Sharing)

사용자 에이전트(user-agent)를 통해 클라이언트를 등록하는 경우, 클라이언트 등록에 허용되는 웹 출처(web origin)를 구성해야 합니다.

베어러 토큰의 경우 허용되는 웹 출처는 해당 토큰이 발급된 클라이언트에서 구성할 수 있습니다. 초기 액세스 토큰을 생성할 때는 허용되는 웹 출처를 직접 지정할 수 있습니다.

익명 액세스 또는 렐름 전체 구성으로는, clients → client registration으로 이동하여 `Allowed Registration Web Origins` 정책에 허용할 웹 출처 목록을 업데이트하여 구성할 수 있습니다.

## Keycloak 표현(Keycloak Representations)

`default` 클라이언트 등록 프로바이더는 클라이언트를 생성, 조회, 업데이트, 삭제하는 데 사용할 수 있습니다.
Keycloak 클라이언트 표현(Client Representation) 형식을 사용하며, 프로토콜 매퍼(protocol mapper) 구성 등 관리 콘솔에서 설정 가능한 모든 항목을 지원합니다.

클라이언트를 생성하려면 Client Representation(JSON)을 생성한 후 `/realms/<realm>/clients-registrations/default`에 HTTP POST 요청을 수행합니다.

응답으로 등록 액세스 토큰이 포함된 Client Representation이 반환됩니다.
이후 구성 조회, 업데이트 또는 삭제 시 필요하므로 등록 액세스 토큰을 어딘가에 저장해 두어야 합니다.

Client Representation을 조회하려면 `/realms/<realm>/clients-registrations/default/<client id>`에 HTTP GET 요청을 수행합니다.

GET 요청은 등록 액세스 토큰을 업데이트하지 않으므로 토큰은 동일하게 유지됩니다.

Client Representation을 업데이트하려면 업데이트된 Client Representation을 담아 다음 주소에 HTTP PUT 요청을 수행합니다:
`/realms/<realm>/clients-registrations/default/<client id>`

이 요청도 새 등록 액세스 토큰을 반환합니다.

Client Representation을 삭제하려면 다음 주소에 HTTP DELETE 요청을 수행합니다:
`/realms/<realm>/clients-registrations/default/<client id>`

## Keycloak 어댑터 구성(Keycloak adapter configuration)

`installation` 클라이언트 등록 프로바이더는 클라이언트의 어댑터 구성을 조회하는 데 사용할 수 있습니다.
토큰 인증 외에도 HTTP 기본 인증(basic authentication)을 사용하여 클라이언트 자격증명으로 인증할 수 있습니다.
이를 위해 요청에 다음 헤더를 포함합니다:

```
Authorization: basic BASE64(client-id + ':' + client-secret)
```

어댑터 구성을 조회하려면 `/realms/<realm>/clients-registrations/install/<client id>`에 HTTP GET 요청을 수행합니다.

공개 클라이언트(public client)의 경우 인증이 필요하지 않습니다.
즉, JavaScript 어댑터의 경우 위의 URL을 사용하여 Keycloak에서 직접 클라이언트 구성을 로드할 수 있습니다.

## OpenID Connect 동적 클라이언트 등록(OpenID Connect Dynamic Client Registration)

Keycloak은 [OpenID Connect Dynamic Client Registration](https://openid.net/specs/openid-connect-registration-1_0.html)을 구현하며, 이는 [OAuth 2.0 Dynamic Client Registration Protocol](https://datatracker.ietf.org/doc/html/rfc7591) 및 [OAuth 2.0 Dynamic Client Registration Management Protocol](https://datatracker.ietf.org/doc/html/rfc7592)을 확장합니다.

이 사양을 사용하여 Keycloak에 클라이언트를 등록하는 엔드포인트는 `/realms/<realm>/clients-registrations/openid-connect[/<client id>]` 입니다.

이 엔드포인트는 렐름의 OpenID Connect 디스커버리(Discovery) 엔드포인트인 `/realms/<realm>/.well-known/openid-configuration`에서도 확인할 수 있습니다.

## SAML 엔티티 디스크립터(SAML Entity Descriptors)

SAML 엔티티 디스크립터 엔드포인트는 SAML v2 엔티티 디스크립터를 사용한 클라이언트 생성만 지원합니다.
클라이언트 조회, 업데이트, 삭제는 지원하지 않습니다.
해당 작업들은 Keycloak 표현 엔드포인트를 사용해야 합니다.
클라이언트 생성 시 생성된 클라이언트에 대한 상세 정보와 등록 액세스 토큰이 포함된 Keycloak Client Representation이 반환됩니다.

클라이언트를 생성하려면 SAML 엔티티 디스크립터를 담아 `/realms/<realm>/clients-registrations/saml2-entity-descriptor`에 HTTP POST 요청을 수행합니다.

## CURL을 사용한 예시

다음 예시는 CURL을 사용하여 clientId `myclient`인 클라이언트를 생성하는 방법입니다. `eyJhbGciOiJSUz...`를 올바른 초기 액세스 토큰 또는 베어러 토큰으로 교체해야 합니다.

```bash
curl -X POST \
    -d '{ "clientId": "myclient" }' \
    -H "Content-Type:application/json" \
    -H "Authorization: bearer eyJhbGciOiJSUz..." \
    http://localhost:8080/realms/master/clients-registrations/default
```

## Java 클라이언트 등록 API를 사용한 예시

Client Registration Java API를 사용하면 Java에서 클라이언트 등록 서비스를 쉽게 사용할 수 있습니다.
사용하려면 Maven에서 `org.keycloak:keycloak-client-registration-api:>VERSION<` 의존성을 추가합니다.

클라이언트 등록 사용에 대한 전체 안내는 JavaDocs를 참조하십시오.
아래는 클라이언트 생성 예시입니다. `eyJhbGciOiJSUz...`를 올바른 초기 액세스 토큰 또는 베어러 토큰으로 교체해야 합니다.

```java
String token = "eyJhbGciOiJSUz...";

ClientRepresentation client = new ClientRepresentation();
client.setClientId(CLIENT_ID);

ClientRegistration reg = ClientRegistration.create()
    .url("http://localhost:8080", "myrealm")
    .build();

reg.auth(Auth.token(token));

client = reg.create(client);

String registrationAccessToken = client.getRegistrationAccessToken();
```

## 클라이언트 등록 정책(Client Registration Policies)

> **참고(NOTE):** 현재 계획에 따르면 클라이언트 등록 정책(Client Registration Policies)은 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/#_client_policies)에서 설명하는 클라이언트 정책(Client Policies)으로 대체될 예정입니다.
> 클라이언트 정책은 더욱 유연하며 더 많은 사용 사례를 지원합니다.
> 예를 들어 [SSRF 공격 방지](https://www.keycloak.org/docs/latest/server_admin/#ssrf)를 위해 JWKS와 같은 클라이언트 URI를 신뢰할 수 있는 패턴이나 도메인만 허용하도록 강제하는 경우에도 활용할 수 있습니다.

Keycloak은 현재 클라이언트 등록 서비스를 통해 새 클라이언트를 등록하는 두 가지 방법을 지원합니다.

- 인증된 요청(Authenticated requests) - 새 클라이언트 등록 요청에는 위에서 언급한 `Initial Access Token` 또는 `Bearer Token`이 포함되어야 합니다.
- 익명 요청(Anonymous requests) - 새 클라이언트 등록 요청에 토큰이 필요하지 않습니다.

익명 클라이언트 등록 요청은 매우 흥미롭고 강력한 기능이지만, 일반적으로 제한 없이 누구나 새 클라이언트를 등록할 수 있도록 허용하고 싶지는 않습니다. 따라서 누가 어떤 조건에서 새 클라이언트를 등록할 수 있는지 제한하는 방법인 `Client Registration Policy SPI`가 제공됩니다.

Keycloak 관리 콘솔에서 `Client Registration` 탭을 클릭한 후 `Client Registration Policies` 서브탭을 클릭하면, 익명 요청에 대해 기본으로 구성된 정책과 인증된 요청에 대해 구성된 정책을 확인할 수 있습니다.

> **참고(NOTE):** 익명 요청(토큰 없는 요청)은 새 클라이언트 생성(등록)에만 허용됩니다. 따라서 익명 요청으로 새 클라이언트를 등록하면, 응답에 등록 액세스 토큰이 포함되며 이 토큰은 해당 클라이언트의 조회, 업데이트, 삭제 요청에 사용해야 합니다.
> 그러나 익명 등록에서 발급된 이 등록 액세스 토큰을 사용하는 경우에도 익명 정책이 적용됩니다! 예를 들어 `Trusted Hosts` 정책이 있는 경우, 클라이언트 업데이트 요청도 신뢰할 수 있는 호스트에서 전송되어야 합니다. 또한 예를 들어 `Consent Required` 정책이 존재할 경우 클라이언트 업데이트 시 `Consent Required`를 비활성화하는 것도 허용되지 않습니다.

현재 제공되는 정책 구현은 다음과 같습니다:

- **신뢰할 수 있는 호스트 정책(Trusted Hosts Policy)** - 신뢰할 수 있는 호스트와 도메인 목록을 구성할 수 있습니다. 클라이언트 등록 서비스에 대한 요청은 해당 호스트나 도메인에서만 전송될 수 있습니다. 신뢰할 수 없는 IP에서 전송된 요청은 거부됩니다. 새로 등록된 클라이언트의 URL도 해당 신뢰할 수 있는 호스트나 도메인만 사용해야 합니다. 예를 들어 신뢰할 수 없는 호스트를 가리키는 클라이언트의 `Redirect URI` 설정은 허용되지 않습니다. 기본적으로 화이트리스트에 등록된 호스트가 없으므로, 익명 클라이언트 등록은 사실상 비활성화되어 있습니다.

> **참고(NOTE):** Keycloak은 플랫폼별 역방향 DNS(reverse-DNS) 차이를 방지하기 위해 루프백(loopback) 주소를 `localhost`로 정규화합니다(예: Windows에서 루프백 역방향 조회는 `localhost` 대신 숫자 IP를 반환할 수 있음). 다른 모든 신뢰할 수 있는 도메인은 플랫폼이 반환하는 기본 역방향 DNS 조회 결과를 기반으로 해야 합니다.

- **동의 필요 정책(Consent Required Policy)** - 새로 등록된 클라이언트는 `Consent Allowed` 스위치가 활성화됩니다. 따라서 인증에 성공한 후, 사용자는 권한(클라이언트 스코프)을 승인할 때 항상 동의 화면을 보게 됩니다. 즉, 사용자가 승인하지 않는 한 클라이언트는 사용자의 개인 정보나 권한에 접근할 수 없습니다.

- **프로토콜 매퍼 정책(Protocol Mappers Policy)** - 화이트리스트에 등록된 프로토콜 매퍼 구현 목록을 구성할 수 있습니다. 화이트리스트에 없는 프로토콜 매퍼가 포함되어 있으면 새 클라이언트를 등록하거나 업데이트할 수 없습니다. 이 정책은 인증된 요청에도 적용되므로, 인증된 요청에서도 사용할 수 있는 프로토콜 매퍼에 제한이 있습니다.

- **클라이언트 스코프 정책(Client Scope Policy)** - 새로 등록되거나 업데이트된 클라이언트에 사용할 수 있는 `Client Scopes`를 화이트리스트로 허용할 수 있습니다. 기본적으로 화이트리스트에 등록된 스코프는 없으며, `Realm Default Client Scopes`로 정의된 클라이언트 스코프만 기본적으로 화이트리스트에 포함됩니다.

- **전체 스코프 정책(Full Scope Policy)** - 새로 등록된 클라이언트는 `Full Scope Allowed` 스위치가 비활성화됩니다. 이는 다른 클라이언트의 렐름 역할이나 클라이언트 역할이 스코프로 포함되지 않음을 의미합니다.

- **최대 클라이언트 정책(Max Clients Policy)** - 렐름의 현재 클라이언트 수가 지정된 한도와 같거나 많으면 등록을 거부합니다. 익명 등록의 경우 기본값은 200입니다.

- **클라이언트 비활성화 정책(Client Disabled Policy)** - 새로 등록된 클라이언트는 비활성화됩니다. 즉, 관리자가 새로 등록된 모든 클라이언트를 수동으로 승인하고 활성화해야 합니다. 이 정책은 익명 등록에서도 기본적으로 사용되지 않습니다.
