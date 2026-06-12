---
source: https://www.keycloak.org/securing-apps/oidc-layers
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# OpenID Connect으로 애플리케이션 및 서비스 보호하기
> 원문 제목(EN): Securing applications and services with OpenID Connect
> 원문: https://www.keycloak.org/securing-apps/oidc-layers

## 사용 가능한 엔드포인트(Available Endpoints)

완전히 표준을 준수하는 OpenID Connect 공급자(Provider) 구현체로서, Keycloak은 애플리케이션과 서비스가 사용자를 인증(authenticate)하고 인가(authorize)하는 데 사용할 수 있는 일련의 엔드포인트(endpoint)를 노출합니다.

이 섹션에서는 Keycloak과 상호작용할 때 애플리케이션과 서비스가 사용해야 하는 주요 엔드포인트 일부를 설명합니다.

### 엔드포인트(Endpoints)

가장 중요하게 이해해야 할 엔드포인트는 `well-known` 구성(configuration) 엔드포인트입니다. 이 엔드포인트는 Keycloak의 OpenID Connect 구현에 관련된 엔드포인트와 기타 구성 옵션을 나열합니다. 해당 엔드포인트는 다음과 같습니다:

```
/realms/{realm-name}/.well-known/openid-configuration
```

전체 URL을 얻으려면 Keycloak의 기본 URL을 앞에 추가하고 `{realm-name}`을 실제 렐름(realm) 이름으로 교체하십시오. 예:

```
http://localhost:8080/realms/{realm-name}/.well-known/openid-configuration
```

일부 RP(Relying Party) 라이브러리는 이 엔드포인트에서 필요한 모든 엔드포인트를 가져오지만, 나머지의 경우 각 엔드포인트를 개별적으로 나열해야 할 수도 있습니다.

#### 인가(Authorization) 엔드포인트

```
/realms/{realm-name}/protocol/openid-connect/auth
```

인가 엔드포인트는 최종 사용자(end-user)의 인증을 수행합니다. 인증은 사용자 에이전트(user agent)를 이 엔드포인트로 리디렉션함으로써 이루어집니다.

자세한 내용은 OpenID Connect 명세의 [Authorization Endpoint](https://openid.net/specs/openid-connect-core-1_0.html#AuthorizationEndpoint) 섹션을 참조하십시오.

#### 토큰(Token) 엔드포인트

```
/realms/{realm-name}/protocol/openid-connect/token
```

토큰 엔드포인트는 토큰을 발급받는 데 사용됩니다. 토큰은 사용하는 플로우(flow)에 따라 인가 코드(authorization code)를 교환하거나 자격증명(credentials)을 직접 제공하는 방식으로 발급받을 수 있습니다.
토큰 엔드포인트는 액세스 토큰(access token)이 만료된 경우 새 액세스 토큰을 발급받는 데도 사용됩니다.

자세한 내용은 OpenID Connect 명세의 [Token Endpoint](https://openid.net/specs/openid-connect-core-1_0.html#TokenEndpoint) 섹션을 참조하십시오.

#### 사용자 정보(Userinfo) 엔드포인트

```
/realms/{realm-name}/protocol/openid-connect/userinfo
```

사용자 정보 엔드포인트는 인증된 사용자에 대한 표준 클레임(claim)을 반환합니다. 이 엔드포인트는 베어러 토큰(bearer token)으로 보호됩니다.

자세한 내용은 OpenID Connect 명세의 [Userinfo Endpoint](https://openid.net/specs/openid-connect-core-1_0.html#UserInfo) 섹션을 참조하십시오.

#### 로그아웃(Logout) 엔드포인트

```
/realms/{realm-name}/protocol/openid-connect/logout
```

로그아웃 엔드포인트는 인증된 사용자를 로그아웃시킵니다.

사용자 에이전트를 이 엔드포인트로 리디렉션하면 활성 사용자 세션이 로그아웃됩니다. 이후 사용자 에이전트는 애플리케이션으로 다시 리디렉션됩니다.
자세한 내용은 [서버 관리 가이드의 RP-Initiated logout 섹션](https://www.keycloak.org/docs/latest/server_admin/#rp-initiated-logout)을 참조하십시오.

> **경고(WARNING):** 이 엔드포인트는 애플리케이션에서 직접 호출할 수도 있습니다. 직접 호출하려면 리프레시 토큰(refresh token)과 함께 클라이언트 인증에 필요한 자격증명도 포함해야 합니다.
> 그러나 이것은 레거시(legacy) Keycloak OIDC Java 어댑터 또는 [Elytron Wildfly OIDC 어댑터](https://docs.wildfly.org/37/WildFly_Elytron_Security.html#Keycloak_Integration)만을 위해 지원되는 비표준 레거시 형식의 로그아웃 메시지이므로, 애플리케이션에서 직접 사용하는 것은 권장하지 않습니다.
> 사용자를 로그아웃하려면 OIDC/SAML 프로토콜 표준 로그아웃, [Keycloak 관리자 콘솔](https://www.keycloak.org/docs/latest/server_admin/#viewing-user-sessions)(또는 다른 관리자 REST API 방법), 또는 [Keycloak 계정 콘솔](https://www.keycloak.org/docs/latest/server_admin/#_account-service)(또는 다른 계정 REST API 방법)을 사용하는 것이 권장됩니다.

#### 인증서(Certificate) 엔드포인트

```
/realms/{realm-name}/protocol/openid-connect/certs
```

인증서 엔드포인트는 렐름에서 활성화된 공개 키를 JSON 웹 키(JSON Web Key, JWK) 형태로 인코딩하여 반환합니다. 렐름 설정에 따라 토큰 검증에 하나 이상의 키가 활성화될 수 있습니다. 자세한 내용은 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/)와 [JSON Web Key 명세](https://datatracker.ietf.org/doc/html/rfc7517)를 참조하십시오.

자세한 내용은 [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) 명세를 참조하십시오.

#### 인트로스펙션(Introspection) 엔드포인트

```
/realms/{realm-name}/protocol/openid-connect/token/introspect
```

인트로스펙션 엔드포인트는 토큰의 활성 상태를 확인하는 데 사용됩니다. 즉, 액세스 토큰 또는 리프레시 토큰의 유효성을 검사하는 데 사용할 수 있습니다.
이 엔드포인트는 기밀(confidential) 클라이언트만 호출할 수 있습니다.

이 엔드포인트 호출 방법에 대한 자세한 내용은 [OAuth 2.0 Token Introspection 명세](https://datatracker.ietf.org/doc/html/rfc7662)를 참조하십시오.

##### application/jwt 헤더로 호출하는 인트로스펙션 엔드포인트

`Accept: application/json` 대신 HTTP 헤더 `Accept: application/jwt`를 사용하여 인트로스펙션 엔드포인트를 호출할 수 있습니다. `application/jwt`의 경우, 응답에 전체 JWT 액세스 토큰을 포함하는 추가 클레임 `jwt`가 포함될 수 있습니다. 이는 인트로스펙션 대상 토큰이 [경량 액세스 토큰(lightweight access token)](https://www.keycloak.org/docs/latest/server_admin/#_using_lightweight_access_token)인 경우 특히 유용합니다. 이를 사용하려면 토큰 인트로스펙션을 트리거하는 클라이언트의 고급 설정에서 `Support JWT claim in Introspection Response`를 활성화해야 합니다.

#### 동적 클라이언트 등록(Dynamic Client Registration) 엔드포인트

```
/realms/{realm-name}/clients-registrations/openid-connect
```

동적 클라이언트 등록 엔드포인트는 클라이언트를 동적으로 등록하는 데 사용됩니다.

자세한 내용은 [클라이언트 등록 서비스 사용](https://www.keycloak.org/securing-apps/client-registration) 가이드와 [OpenID Connect Dynamic Client Registration 명세](https://openid.net/specs/openid-connect-registration-1_0.html)를 참조하십시오.

#### 토큰 취소(Token Revocation) 엔드포인트

```
/realms/{realm-name}/protocol/openid-connect/revoke
```

토큰 취소 엔드포인트는 토큰을 취소하는 데 사용됩니다. 리프레시 토큰과 액세스 토큰 모두 이 엔드포인트에서 지원됩니다. 리프레시 토큰을 취소하면 해당 클라이언트에 대한 사용자 동의(consent)도 취소됩니다.

이 엔드포인트 호출 방법에 대한 자세한 내용은 [OAuth 2.0 Token Revocation 명세](https://datatracker.ietf.org/doc/html/rfc7009)를 참조하십시오.

#### 디바이스 인가(Device Authorization) 엔드포인트

```
/realms/{realm-name}/protocol/openid-connect/auth/device
```

디바이스 인가 엔드포인트는 디바이스 코드(device code)와 사용자 코드(user code)를 발급받는 데 사용됩니다. 기밀 또는 공개(public) 클라이언트 모두 호출할 수 있습니다.

이 엔드포인트 호출 방법에 대한 자세한 내용은 [OAuth 2.0 Device Authorization Grant 명세](https://datatracker.ietf.org/doc/html/rfc8628)를 참조하십시오.

#### 백채널 인증(Backchannel Authentication) 엔드포인트

```
/realms/{realm-name}/protocol/openid-connect/ext/ciba/auth
```

백채널 인증 엔드포인트는 클라이언트가 수행한 인증 요청을 식별하는 auth_req_id를 발급받는 데 사용됩니다. 기밀 클라이언트만 호출할 수 있습니다.

이 엔드포인트 호출 방법에 대한 자세한 내용은 [OpenID Connect Client Initiated Backchannel Authentication Flow 명세](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html)를 참조하십시오.

또한 [이 가이드의 Client Initiated Backchannel Authentication Grant 섹션](#client-initiated-backchannel-authentication-grant)과 서버 관리 가이드의 [Client Initiated Backchannel Authentication Grant 섹션](https://www.keycloak.org/docs/latest/server_admin/#_client_initiated_backchannel_authentication_grant)도 참조하십시오.

---

## 지원되는 그랜트 유형(Supported Grant Types)

이 섹션에서는 릴레잉 파티(relaying party)에서 사용할 수 있는 다양한 그랜트(grant) 유형을 설명합니다.

### 인가 코드(Authorization code)

인가 코드 플로우(Authorization Code flow)는 사용자 에이전트를 Keycloak으로 리디렉션합니다. 사용자가 Keycloak으로 성공적으로 인증되면 인가 코드가 생성되고 사용자 에이전트는 다시 애플리케이션으로 리디렉션됩니다. 그런 다음 애플리케이션은 인가 코드와 자격증명을 함께 사용하여 Keycloak에서 액세스 토큰, 리프레시 토큰, ID 토큰을 발급받습니다.

이 플로우는 웹 애플리케이션을 주요 대상으로 하지만, 사용자 에이전트를 내장할 수 있는 모바일 애플리케이션을 포함한 네이티브 애플리케이션에도 권장됩니다.

자세한 내용은 OpenID Connect 명세의 [Authorization Code Flow](https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowAuth)를 참조하십시오.

### 임플리시트(Implicit)

임플리시트 플로우(Implicit flow)는 인가 코드 플로우와 유사하게 동작하지만, 인가 코드를 반환하는 대신 액세스 토큰과 ID 토큰이 직접 반환됩니다. 이 방식은 인가 코드를 액세스 토큰으로 교환하기 위한 추가 호출이 필요 없다는 장점이 있습니다. 그러나 리프레시 토큰이 포함되지 않아, 유효 기간이 긴 액세스 토큰을 허용해야 합니다. 이는 토큰 무효화가 매우 어렵기 때문에 실용적이지 않습니다. 대안으로는 초기 액세스 토큰이 만료된 후 새 액세스 토큰을 발급받기 위한 새 리디렉션을 요구할 수 있습니다. 임플리시트 플로우는 애플리케이션이 사용자를 인증하기만 하고 로그아웃을 자체적으로 처리할 때 유용합니다.

대신 액세스 토큰과 인가 코드가 모두 반환되는 하이브리드(Hybrid) 플로우를 사용할 수도 있습니다.

임플리시트 플로우와 하이브리드 플로우 모두 웹 서버 로그 및 브라우저 기록을 통해 액세스 토큰이 유출될 수 있는 잠재적인 보안 위험이 있다는 점에 유의하십시오. 액세스 토큰의 짧은 만료 기간을 사용하면 이 문제를 어느 정도 완화할 수 있습니다.

자세한 내용은 OpenID Connect 명세의 [Implicit Flow](https://openid.net/specs/openid-connect-core-1_0.html#ImplicitFlowAuth)를 참조하십시오.

현재 [OAuth 2.0 보안 모범 사례(Best Current Practice, RFC 9700)](https://datatracker.ietf.org/doc/html/rfc9700#name-implicit-grant)에 따라, 이 플로우는 사용하지 않는 것이 좋습니다(SHOULD NOT).
이 플로우는 향후 [OAuth 2.1 명세](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-13)에서 제거될 예정입니다.

### 리소스 소유자 패스워드 자격증명(Resource Owner Password Credentials)

리소스 소유자 패스워드 자격증명(Resource Owner Password Credentials)은 Keycloak에서 Direct Grant라고 하며, 사용자 자격증명을 토큰으로 교환할 수 있도록 합니다.
현재 [OAuth 2.0 보안 모범 사례(Best Current Practice, RFC 9700)](https://datatracker.ietf.org/doc/html/rfc9700#name-resource-owner-password-cre)에 따라, 이 플로우는 사용해서는 안 됩니다(MUST NOT). 대신 [디바이스 인가 그랜트(Device Authorization Grant)](#device-authorization-grant) 또는 [인가 코드(Authorization code)](#authorization-code)와 같은 대안적인 방법을 사용하십시오.

이 플로우 사용의 제한사항은 다음과 같습니다:

- 사용자 자격증명이 애플리케이션에 노출됩니다
- 애플리케이션에 로그인 페이지가 필요합니다
- 애플리케이션이 인증 체계(authentication scheme)를 알아야 합니다
- 인증 플로우 변경 시 애플리케이션도 변경이 필요합니다
- 아이덴티티 브로커링(identity brokering) 또는 소셜 로그인(social login)을 지원하지 않습니다
- 플로우(사용자 자가 등록, 필수 작업(required actions) 등)가 지원되지 않습니다

이 플로우의 보안 우려 사항은 다음과 같습니다:

- Keycloak 외에 자격증명 처리에 더 많은 주체가 관여합니다
- 자격증명 유출이 발생할 수 있는 취약 영역이 넓어집니다
- 사용자가 Keycloak이 아닌 다른 애플리케이션에 자격증명을 입력하는 것을 신뢰하는 생태계를 만들게 됩니다

클라이언트가 리소스 소유자 패스워드 자격증명 그랜트를 사용하려면 클라이언트에서 `Direct Access Grants Enabled` 옵션이 활성화되어 있어야 합니다.

이 플로우는 OpenID Connect에는 포함되지 않지만 OAuth 2.0 명세의 일부입니다.
향후 [OAuth 2.1 명세](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-13)에서 제거될 예정입니다.

자세한 내용은 OAuth 2.0 명세의 [Resource Owner Password Credentials Grant](https://datatracker.ietf.org/doc/html/rfc6749#section-4.3) 챕터를 참조하십시오.

#### CURL을 사용한 예제

다음 예제는 `master` 렐름에서 사용자 이름 `user`, 패스워드 `password`인 사용자의 액세스 토큰을 얻는 방법을 보여줍니다. 이 예제는 기밀 클라이언트 `myclient`를 사용합니다:

```bash
curl \
  -d "client_id=myclient" \
  -d "client_secret=40cc097b-2a57-4c17-b36a-8fdf3fc2d578" \
  -d "username=user" \
  -d "password=password" \
  -d "grant_type=password" \
  "http://localhost:8080/realms/master/protocol/openid-connect/token"
```

### 클라이언트 자격증명(Client credentials)

클라이언트 자격증명(Client Credentials)은 클라이언트(애플리케이션 및 서비스)가 사용자를 대신하는 것이 아닌 자기 자신을 위한 액세스를 얻고자 할 때 사용됩니다. 예를 들어, 특정 사용자가 아닌 시스템 전반에 변경을 적용하는 백그라운드 서비스에 유용합니다.

Keycloak은 클라이언트가 시크릿(secret) 또는 공개/개인 키 쌍(public/private keys)을 사용하여 인증하는 것을 지원합니다.

이 플로우는 OpenID Connect에는 포함되지 않지만 OAuth 2.0 명세의 일부입니다.

자세한 내용은 OAuth 2.0 명세의 [Client Credentials Grant](https://datatracker.ietf.org/doc/html/rfc6749#section-4.4) 챕터를 참조하십시오.

### 디바이스 인가 그랜트(Device Authorization Grant)

디바이스 인가 그랜트(Device Authorization Grant)는 입력 기능이 제한되거나 적합한 브라우저가 없는 인터넷 연결 디바이스에서 실행되는 클라이언트가 사용합니다.

1. 애플리케이션이 Keycloak에 디바이스 코드와 사용자 코드를 요청합니다.
2. Keycloak이 디바이스 코드와 사용자 코드를 생성합니다.
3. Keycloak이 디바이스 코드와 사용자 코드를 포함한 응답을 애플리케이션에 반환합니다.
4. 애플리케이션이 사용자에게 사용자 코드와 인증 URI(verification URI)를 제공합니다. 사용자는 다른 브라우저를 사용하여 인증 URI에 접근하여 인증합니다.
5. 애플리케이션은 Keycloak이 사용자 인가를 완료할 때까지 반복적으로 폴링(polling)합니다.
6. 사용자 인증이 완료되면 애플리케이션이 디바이스 코드를 획득합니다.
7. 애플리케이션은 디바이스 코드와 자격증명을 사용하여 Keycloak에서 액세스 토큰, 리프레시 토큰, ID 토큰을 발급받습니다.

자세한 내용은 [OAuth 2.0 Device Authorization Grant 명세](https://datatracker.ietf.org/doc/html/rfc8628)를 참조하십시오.

### 클라이언트 개시 백채널 인증 그랜트(Client Initiated Backchannel Authentication Grant)

클라이언트 개시 백채널 인증 그랜트(Client Initiated Backchannel Authentication Grant)는 OAuth 2.0의 인가 코드 그랜트처럼 사용자의 브라우저를 통해 리디렉션하지 않고, OpenID Provider와 직접 통신하여 인증 플로우를 개시하려는 클라이언트가 사용합니다.

클라이언트는 Keycloak에 클라이언트가 수행한 인증 요청을 식별하는 auth_req_id를 요청합니다. Keycloak은 auth_req_id를 생성합니다.

이 auth_req_id를 받은 후, 클라이언트는 사용자가 인증될 때까지 auth_req_id를 교환하여 Keycloak에서 액세스 토큰, 리프레시 토큰, ID 토큰을 받기 위해 토큰 엔드포인트를 반복적으로 폴링해야 합니다.

클라이언트가 `ping` 모드를 사용하는 경우, 토큰 엔드포인트를 반복적으로 폴링하지 않아도 되며 대신 지정된 클라이언트 알림 엔드포인트(Client Notification Endpoint)로 Keycloak이 전송하는 알림을 기다릴 수 있습니다.
클라이언트 알림 엔드포인트는 Keycloak 관리자 콘솔에서 구성할 수 있습니다. 클라이언트 알림 엔드포인트에 대한 계약 세부사항은 CIBA 명세에 설명되어 있습니다.

자세한 내용은 [OpenID Connect Client Initiated Backchannel Authentication Flow 명세](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html)를 참조하십시오.

또한 [이 가이드의 Backchannel Authentication Endpoint 섹션](#backchannel-authentication-endpoint)과 서버 관리 가이드의 [Client Initiated Backchannel Authentication Grant 섹션](https://www.keycloak.org/docs/latest/server_admin/#_client_initiated_backchannel_authentication_grant)도 참조하십시오.
FAPI CIBA 준수에 대한 자세한 내용은 [이 가이드의 FAPI 섹션](#financial-grade-api-fapi-support)을 참조하십시오.

---

## Keycloak 특정 오류(Keycloak specific errors)

Keycloak 서버는 `error=temporarily_unavailable` 및 `error_description=authentication_expired` 파라미터를 사용하여 OIDC 인증 응답에서 클라이언트 애플리케이션으로 오류를 전송할 수 있습니다.
Keycloak은 사용자가 인증되어 SSO 세션이 있지만, 현재 브라우저 탭에서 인증 세션이 만료되어 Keycloak 서버가 사용자를 자동으로 SSO 재인증하고 성공 응답으로 클라이언트에 리디렉션할 수 없을 때 이 오류를 전송합니다. 클라이언트 애플리케이션이 이런 유형의 오류를 받으면 즉시 인증을 재시도하고 Keycloak 서버에 새 OIDC 인증 요청을 전송하는 것이 이상적입니다. SSO 세션으로 인해 대부분의 경우 사용자가 인증되어 다시 리디렉션됩니다. 자세한 내용은 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/#_authentication-sessions)를 참조하십시오.

---

## 금융 등급 API(Financial-grade API, FAPI) 지원

Keycloak은 관리자가 클라이언트를 다음 명세에 준수하도록 쉽게 만들 수 있도록 지원합니다:

- [Financial-grade API Security Profile 1.0 - Part 1: Baseline](https://openid.net/specs/openid-financial-api-part-1-1_0.html)
- [Financial-grade API Security Profile 1.0 - Part 2: Advanced](https://openid.net/specs/openid-financial-api-part-2-1_0.html)
- [Financial-grade API: Client Initiated Backchannel Authentication Profile](https://openid.net/specs/openid-financial-api-ciba-ID1.html) (FAPI CIBA)
- [FAPI 2.0 Security Profile (Final)](https://openid.net/specs/fapi-security-profile-2_0-final.html)
- [FAPI 2.0 Message Signing (Final)](https://openid.net/specs/fapi-message-signing-2_0-final.html)

이 준수(compliance)는 Keycloak 서버가 명세에서 언급된 인가 서버(authorization server)에 대한 요구사항을 검증함을 의미합니다. Keycloak 어댑터는 FAPI에 대한 특정 지원이 없으므로, 클라이언트(애플리케이션) 측에서 요구되는 검증은 여전히 수동으로 또는 다른 서드파티 솔루션을 통해 수행해야 할 수 있습니다.

### FAPI 클라이언트 프로파일(FAPI client profiles)

클라이언트가 FAPI를 준수하도록 하려면 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/#_client_policies)에 설명된 대로 렐름에서 클라이언트 정책(Client Policies)을 구성하고, 각 렐름에서 자동으로 사용 가능한 FAPI 지원을 위한 글로벌 클라이언트 프로파일에 연결하면 됩니다. 클라이언트가 준수해야 하는 FAPI 프로파일에 따라 `fapi-1-baseline` 또는 `fapi-1-advanced` 프로파일을 사용할 수 있습니다. FAPI 2.0 명세 준수를 위해서는 `fapi-2-security-profile`, `fapi-2-dpop-security-profile`, `fapi-2-message-signing`, `fapi-2-dpop-message-signing` 프로파일도 사용할 수 있습니다.

[Pushed Authorization Request (PAR)](https://www.keycloak.org/docs/latest/server_admin/#_oidc_clients)를 사용하려면, PAR 요청에 `fapi-1-baseline` 프로파일과 `fapi-1-advanced` 프로파일을 모두 사용하는 것이 권장됩니다. 특히 `fapi-1-baseline` 프로파일에는 클라이언트가 보안된 S256 알고리즘으로 PKCE를 사용하도록 보장하는 `pkce-enforcer` 익스큐터(executor)가 포함되어 있습니다. 이것은 PAR 요청을 사용하지 않는 한 FAPI Advanced 클라이언트에게는 필수 사항이 아닙니다.

FAPI를 준수하는 방식으로 [CIBA](#backchannel-authentication-endpoint)를 사용하려면, 클라이언트가 `fapi-1-advanced`와 `fapi-ciba` 클라이언트 프로파일을 모두 사용해야 합니다.
`fapi-ciba` 프로파일에는 CIBA 전용 익스큐터만 포함되어 있으므로, `fapi-1-advanced` 프로파일 또는 요청된 익스큐터를 포함하는 다른 클라이언트 프로파일을 함께 사용해야 합니다.
FAPI CIBA 명세의 요구사항을 적용할 때는 기밀 클라이언트 강제 또는 인증서 바인딩 액세스 토큰(certificate-bound access tokens) 적용과 같은 추가 요구사항이 필요합니다.

### Open Finance Brasil 금융 등급 API 보안 프로파일(Open Finance Brasil Financial-grade API Security Profile)

Keycloak은 [Open Finance Brasil Financial-grade API Security Profile 1.0 Implementers Draft 3](https://openfinancebrasil.atlassian.net/wiki/spaces/OF/pages/245760001/EN+Open+Finance+Brasil+Financial-grade+API+Security+Profile+1.0+Implementers+Draft+3)을 준수합니다.
이 명세는 일부 요구사항에서 [FAPI 1 Advanced](#financial-grade-api-fapi-support) 명세보다 더 엄격하므로, 일부 요구사항을 적용하기 위해 [클라이언트 정책](https://www.keycloak.org/docs/latest/server_admin/#_client_policies)을 더 엄격하게 구성해야 할 수 있습니다. 특히:

- 클라이언트가 PAR을 사용하지 않는 경우, 암호화된 OIDC 요청 객체(request objects)를 사용해야 합니다. 이는 `Encryption Required`가 활성화된 `secure-request-object` 익스큐터가 포함된 클라이언트 프로파일을 사용하여 달성할 수 있습니다.
- JWS의 경우 클라이언트가 `PS256` 알고리즘을 사용해야 합니다. JWE의 경우 클라이언트는 `A256GCM`과 함께 `RSA-OAEP`를 사용해야 합니다. 이는 해당 알고리즘이 적용 가능한 모든 [클라이언트 설정](https://www.keycloak.org/docs/latest/server_admin/#_oidc_clients)에서 설정해야 할 수 있습니다.

### 호주 소비자 데이터 권리(Australia Consumer Data Right, CDR) 보안 프로파일

Keycloak은 [Australia Consumer Data Right 보안 프로파일](https://consumerdatastandardsaustralia.github.io/standards/#security-profile)을 준수합니다.

호주 CDR 보안 프로파일을 적용하려면 호주 CDR 보안 프로파일이 FAPI 1.0 Advanced 보안 프로파일을 기반으로 하기 때문에 `fapi-1-advanced` 프로파일을 사용해야 합니다. 클라이언트가 PAR도 적용하는 경우, 호주 CDR 보안 프로파일에서 PAR 적용 시 PKCE를 적용하도록 요구하기 때문에 클라이언트가 RFC 7637 Proof Key for Code Exchange (PKCE)를 적용해야 합니다. 이는 `pkce-enforcer` 익스큐터가 포함된 클라이언트 프로파일을 사용하여 달성할 수 있습니다.

### TLS 고려사항(TLS considerations)

기밀 정보가 교환되므로 모든 상호작용은 TLS (HTTPS)로 암호화되어야 합니다. 또한 FAPI 명세에는 사용되는 암호 스위트(cipher suites)와 TLS 프로토콜 버전에 대한 일부 요구사항이 있습니다. 이러한 요구사항을 충족하려면 허용된 암호(ciphers)를 구성하는 것을 고려할 수 있습니다. 이 구성은 `https-protocols` 및 `https-cipher-suites` 옵션을 설정하여 수행할 수 있습니다. Keycloak은 기본적으로 `TLSv1.3`을 사용하므로 기본 설정을 변경할 필요가 없을 수 있습니다. 그러나 어떤 이유로 인해 더 낮은 TLS 버전으로 폴백(fall back)해야 하는 경우 암호를 조정해야 할 수 있습니다. 자세한 내용은 [TLS 구성](https://www.keycloak.org/server/enabletls) 가이드를 참조하십시오.

---

## OAuth 2.1 지원(OAuth 2.1 Support)

Keycloak은 관리자가 클라이언트를 다음 명세에 준수하도록 쉽게 만들 수 있도록 지원합니다:

- [The OAuth 2.1 Authorization Framework - draft specification](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-13)

이 준수는 Keycloak 서버가 명세에서 언급된 인가 서버에 대한 요구사항을 검증함을 의미합니다. Keycloak 어댑터는 OAuth 2.1에 대한 특정 지원이 없으므로, 클라이언트(애플리케이션) 측에서 요구되는 검증은 여전히 수동으로 또는 다른 서드파티 솔루션을 통해 수행해야 할 수 있습니다.

### OAuth 2.1 클라이언트 프로파일(OAuth 2.1 client profiles)

클라이언트가 OAuth 2.1을 준수하도록 하려면 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/#_client_policies)에 설명된 대로 렐름에서 클라이언트 정책을 구성하고, 각 렐름에서 자동으로 사용 가능한 OAuth 2.1 지원을 위한 글로벌 클라이언트 프로파일에 연결하면 됩니다. 기밀 클라이언트에는 `oauth-2-1-for-confidential-client` 프로파일을, 공개 클라이언트에는 `oauth-2-1-for-public-client` 프로파일을 사용할 수 있습니다.

> **참고(NOTE):** OAuth 2.1 명세는 아직 초안(draft)이며 향후 변경될 수 있습니다. 따라서 Keycloak의 내장 OAuth 2.1 클라이언트 프로파일도 변경될 수 있습니다.

> **참고(NOTE):** 공개 클라이언트용 OAuth 2.1 프로파일을 사용할 때는 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/#_dpop-bound-tokens)에 설명된 DPoP 미리 보기(preview) 기능을 사용하는 것이 권장됩니다. DPoP는 액세스 토큰과 리프레시 토큰을 클라이언트의 키 쌍(key pair)의 공개 부분과 바인딩합니다. 이 바인딩은 공격자가 도난당한 토큰을 사용하는 것을 방지합니다.

---

## 권장 사항(Recommendations)

이 섹션에서는 Keycloak으로 애플리케이션을 보호할 때의 몇 가지 권장 사항을 설명합니다.

### 액세스 토큰 검증(Validating access tokens)

Keycloak에서 발급된 액세스 토큰을 수동으로 검증해야 하는 경우 [인트로스펙션 엔드포인트](#introspection-endpoint)를 호출할 수 있습니다.
이 방식의 단점은 Keycloak 서버에 네트워크 호출을 해야 한다는 것입니다. 동시에 너무 많은 검증 요청이 있으면 속도가 느려지고 서버에 과부하가 걸릴 수 있습니다. Keycloak에서 발급된 액세스 토큰은 [JSON Web Tokens (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)로, [JSON Web Signature (JWS)](https://datatracker.ietf.org/doc/html/rfc7515)를 사용하여 디지털 서명되고 인코딩됩니다.
이렇게 인코딩되어 있기 때문에 발급 렐름의 공개 키를 사용하여 액세스 토큰을 로컬에서 검증할 수 있습니다. 검증 코드에 렐름의 공개 키를 하드코딩하거나, JWS에 내장된 Key ID (KID)를 사용하여 [인증서 엔드포인트](#certificate-endpoint)를 통해 공개 키를 조회하고 캐시할 수 있습니다. 사용하는 프로그래밍 언어에 따라 JWS 검증에 도움을 주는 다양한 서드파티 라이브러리가 있습니다.

### 리디렉션 URI(Redirect URIs)

리디렉션 기반 플로우를 사용할 때는 클라이언트에 유효한 리디렉션 URI를 사용하십시오. 리디렉션 URI는 가능한 한 구체적으로 지정해야 합니다. 이는 클라이언트 측(공개 클라이언트) 애플리케이션에 특히 적용됩니다. 그렇지 않으면 다음과 같은 결과가 발생할 수 있습니다:

- 오픈 리디렉션(Open redirects) - 공격자가 사용자의 도메인에서 온 것처럼 보이는 스푸핑(spoof) 링크를 만들 수 있습니다
- 무단 접근(Unauthorized entry) - 사용자가 이미 Keycloak으로 인증된 상태에서, 공격자가 리디렉션 URI가 올바르게 구성되지 않은 공개 클라이언트를 사용하여 사용자 모르게 사용자를 리디렉션하여 접근 권한을 얻을 수 있습니다

프로덕션 웹 애플리케이션에서는 항상 모든 리디렉션 URI에 `https`를 사용하십시오. http로의 리디렉션은 허용하지 마십시오.

특별한 리디렉션 URI도 몇 가지 있습니다:

`http://127.0.0.1`
: 이 리디렉션 URI는 네이티브 애플리케이션에 유용하며, 네이티브 애플리케이션이 인가 코드를 받는 데 사용할 수 있는 임의 포트에서 웹 서버를 생성할 수 있도록 합니다. 이 리디렉션 URI는 모든 포트를 허용합니다. [OAuth 2.0 for Native Apps](https://datatracker.ietf.org/doc/html/rfc8252#section-8.3)에 따라 `localhost` 사용은 권장하지 않으며 IP 리터럴(IP literal) `127.0.0.1`을 사용해야 합니다.

`urn:ietf:wg:oauth:2.0:oob`
: 클라이언트에서 웹 서버를 시작할 수 없는 경우(또는 브라우저를 사용할 수 없는 경우), 특별한 리디렉션 URI `urn:ietf:wg:oauth:2.0:oob`를 사용할 수 있습니다.
  이 리디렉션 URI를 사용하면, Keycloak은 페이지 제목과 페이지의 박스에 코드를 표시합니다.
  애플리케이션은 브라우저 제목이 변경되었는지 감지하거나, 사용자가 코드를 수동으로 복사하여 애플리케이션에 붙여넣을 수 있습니다.
  이 리디렉션 URI를 사용하면 사용자가 다른 디바이스를 사용하여 코드를 받아 애플리케이션에 붙여넣을 수 있습니다.
