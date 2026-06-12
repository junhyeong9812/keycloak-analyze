---
source: https://www.keycloak.org/securing-apps/oauth-identity-authorization-chaining-across-domains
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# 도메인 간 OAuth 아이덴티티 및 권한 부여 체이닝
> 원문 제목(EN): OAuth Identity and Authorization Chaining Across Domains
> 원문: https://www.keycloak.org/securing-apps/oauth-identity-authorization-chaining-across-domains

애플리케이션은 각각의 신뢰 도메인(trust domain)이 고유한 OAuth 2.0 인가 서버(authorization server)를 보유하는 여러 신뢰 도메인에 걸쳐 분산된 리소스에 접근해야 할 수 있습니다. 요청은 완료되기 전에 여러 신뢰 도메인에 걸친 여러 리소스 서버를 통과할 수 있습니다. [OAuth Identity and Authorization Chaining Across Domains](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-chaining/) 초안 명세는 이 시나리오를 **체이닝(chaining)**이라고 부릅니다. 이 명세는 아이덴티티(identity)와 권한 부여(authorization) 정보를 유지하면서 여러 신뢰 도메인에 걸쳐 리소스에 접근하기 위해 [OAuth 2.0 Token Exchange (RFC8693)](https://datatracker.ietf.org/doc/html/rfc8693)과 [JWT Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC7523)](https://datatracker.ietf.org/doc/html/rfc7523)을 결합하는 공통 패턴을 정의합니다.

아래 다이어그램은 신뢰 도메인 A의 클라이언트가 신뢰 도메인 B의 보호된 리소스에 접근하기 위해 수행해야 하는 단계를 나타냅니다.

![Identity and Authorization Chaining Flow](https://www.keycloak.org/resources/images/guides/identity-authorization-chaining.dio.svg)

**그림 1. 아이덴티티 및 권한 부여 체이닝 흐름**

1. 신뢰 도메인 A의 클라이언트가 신뢰 도메인 B의 인가 서버 위치를 탐색합니다.
2. 신뢰 도메인 A의 클라이언트가 자신이 보유한 토큰을 신뢰 도메인 A의 인가 서버에서 신뢰 도메인 B의 인가 서버에서 사용할 수 있는 JWT 권한 부여 그랜트(JWT authorization grant)로 교환합니다.
3. 신뢰 도메인 A의 인가 서버가 요청을 처리하고, 클라이언트가 신뢰 도메인 B의 인가 서버와 함께 사용할 수 있는 JWT 권한 부여 그랜트를 반환합니다.
4. 신뢰 도메인 A의 클라이언트가 권한 부여 그랜트를 신뢰 도메인 B의 인가 서버에 제출합니다.
5. 신뢰 도메인 B의 인가 서버가 JWT 권한 부여 그랜트를 검증하고 액세스 토큰을 반환합니다.
6. 신뢰 도메인 A의 클라이언트가 신뢰 도메인 B의 인가 서버로부터 받은 액세스 토큰을 사용하여 신뢰 도메인 B의 보호된 리소스에 접근합니다.

Keycloak은 현재 표준 토큰 교환(Standard Token Exchange, [토큰 교환 구성 및 사용](https://www.keycloak.org/securing-apps/token-exchange#_standard-token-exchange) 참조)과 JWT 권한 부여 그랜트(JWT Authorization Grant, [JWT Authorization Grant](https://www.keycloak.org/securing-apps/jwt-authorization-grant) 참조)를 지원 기능으로 제공합니다. 이를 통해 Keycloak은 두 개의 서로 다른 렐름(realm) 또는 서버 간에 도메인 간 OAuth 아이덴티티 및 권한 부여 체이닝을 구현할 수 있습니다. 도메인 A 입장에서 도메인 B는 토큰 교환을 통해 제한할 수 있는 대상자(audience)입니다. 도메인 B 입장에서 도메인 A는 어설션(assertion)을 검증하는 데 사용되는 아이덴티티 제공자(Identity Provider)입니다.

> **경고(WARNING):** OAuth Identity and Authorization Chaining Across Domains는 아직 초안 단계이며, 아직 확정된 표준이 아닙니다.

## 체이닝을 위한 `domaina`에서의 토큰 교환 구성

이 샘플 구성에서는 체이닝 다이어그램에 관련된 도메인을 나타내기 위해 `domaina`와 `domainb`라는 두 개의 렐름이 사용됩니다. 이 첫 번째 장에서는 `domaina`에서 수행하는 단계를 설명합니다. 이 단계들을 통해 클라이언트는 `domainb`에 대한 토큰 교환을 요청할 수 있으며, 결과로 나오는 액세스 토큰은 JWT 권한 부여 그랜트에 사용되는 유효한 어설션이 됩니다.

표준 토큰 교환에 대한 자세한 내용은 [토큰 교환 구성 및 사용](https://www.keycloak.org/securing-apps/token-exchange#_standard-token-exchange)을 참조하십시오.

### `domainb`를 나타내는 클라이언트 생성

이 클라이언트는 `domainb`의 아이덴티티 제공자 접근을 위해 `domainb`에 구성되는 클라이언트이기도 합니다. **Clients**로 이동하여 **Create Client**를 클릭합니다.

- **Client ID**: http://localhost:8080/realms/domainb (`domainb`의 발급자(issuer))
- **Name**: domainb
- **Client authentication** 활성화. 이 자격 증명은 `domainb`의 아이덴티티 제공자 구성에 사용됩니다.
- **Valid redirect URIs**: http://localhost:8080/realms/domainb/broker/domaina/endpoint/* (`domainb`의 IdP 엔드포인트)
- **Valid post logout redirect URIs**: `+`

![Client that represents domainb in domaina](https://www.keycloak.org/resources/images/guides/jwt-authorization-grant-oidc-client-domaina.png)

**그림 2. domaina에서 domainb를 나타내는 클라이언트**

### `domainb`에 대한 접근을 허용하는 클라이언트 스코프 생성

이 스코프가 요청될 때 토큰에 올바른 대상자가 포함되도록 클라이언트 스코프 `access-domainb`를 생성합니다. `domainb`에 대한 대상자 매퍼(audience mapper)가 추가됩니다. **Client scopes**에서 **Create client scope**를 클릭합니다.

- **Name**: access-domainb
- **Type**: None
- **Include in token scope**만 활성화합니다(**Display on consent screen** 및 **Include in OpenID Provider Metadata**는 비활성화).

![Client scope to include domainb as audience](https://www.keycloak.org/resources/images/guides/jwt-authorization-grant-oidc-client-scope-domaina.png)

**그림 3. domainb를 대상자로 포함하는 클라이언트 스코프**

**Mappers** 탭에서 **Configure a new mapper**를 클릭하고 **Audience**를 선택합니다:

- **Mapper type**: Audience
- **Name**: domainb-audience
- **Included Client Audience**: http://localhost:8080/realms/domainb
- **Add to access token**: On

![Client scope mapper for domainb audience](https://www.keycloak.org/resources/images/guides/jwt-authorization-grant-oidc-client-scope-mapper.png)

**그림 4. domainb 대상자를 위한 클라이언트 스코프 매퍼**

> **참고(NOTE):** 이 예시에서는 모든 사용자가 해당 클라이언트 스코프를 요청할 수 있습니다. 역할(role)을 사용하여 클라이언트 스코프의 범위를 제한할 수 있습니다. 이렇게 하면 특정 역할을 가진 사용자만 `domainb` 대상자를 추가할 수 있게 됩니다.

### 토큰 교환을 수행할 클라이언트 생성

**Standard flow**, **Direct access grants** 및 **Standard token exchange** 기능이 활성화된 기밀(confidential) OpenID Connect 클라이언트 `clienta`를 생성합니다.

- **Client ID**: clienta
- **Name**: clienta
- **Client authentication** 활성화.
- **Standard flow**, **Direct access grants** 및 **Standard token exchange** 기능 활성화.

![Client for token exchange](https://www.keycloak.org/resources/images/guides/jwt-authorization-grant-oidc-clienta.png)

**그림 5. 토큰 교환을 위한 클라이언트**

**Client scopes** 탭에서 이전에 만든 `access-domainb` 스코프를 `clienta`에 선택적(optional)으로 할당합니다. **Add client scope**를 클릭하고, `access-domainb`를 선택한 후 **Optional**로 **Add**합니다.

![Add client scope as optional](https://www.keycloak.org/resources/images/guides/jwt-authorization-grant-oidc-add-scope.png)

**그림 6. 클라이언트 스코프를 선택적으로 추가**

### 샘플 사용자 생성

마지막으로 `domaina`에 사용자 이름이 `testuser`인 샘플 사용자를 생성합니다. 계정에 비밀번호를 설정합니다.

### 토큰 교환 요청 예시

일반적으로 `clienta`는 정상적인 인가 흐름을 통해 획득하거나, 클라이언트가 토큰을 베어러(bearer)로 수신하는 서비스 엔드포인트이기 때문에 `domaina`에서 발급된 초기 토큰을 보유하게 됩니다. 이 예시에서는 `token1`을 얻기 위해 `testuser`에 대한 직접 접근 그랜트(direct access grant)를 요청합니다.

```bash
curl -s -X POST \
  --location http://localhost:8080/realms/domaina/protocol/openid-connect/token \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "client_id=clienta" \
  --data-urlencode "client_secret=XXXXXX" \
  --data-urlencode "grant_type=password" \
  --data-urlencode "username=testuser" \
  --data-urlencode "password=YYYYYY"
```

이제 `clienta`는 `access-domainb` 스코프를 포함하고 대상자를 `http://localhost:8080/realms/domainb`(`domainb`의 발급자)로 제한하여 토큰을 교환할 수 있습니다.

```bash
curl -s -X POST \
  --location http://localhost:8080/realms/domaina/protocol/openid-connect/token \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "client_id=clienta" \
  --data-urlencode "client_secret=XXXXXX" \
  --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
  --data-urlencode "subject_token_type=urn:ietf:params:oauth:token-type:access_token" \
  --data-urlencode "scope=access-domainb"  \
  --data-urlencode "audience=http://localhost:8080/realms/domainb" \
  --data-urlencode "subject_token=$token1"
```

결과로 나오는 액세스 토큰 `token2`는 `domainb`에서의 JWT 권한 부여 그랜트에 사용할 수 있는 유효한 어설션이 됩니다.

## 체이닝을 위한 `domainb`에서의 JWT 권한 부여 그랜트 구성

다음 단계에서는 `domainb`가 `domaina`의 토큰 교환을 통해 얻은 어설션(이전 장 참조)을 사용하여 JWT 권한 부여 그랜트를 수락하도록 구성합니다. 결과로 나오는 액세스 토큰은 `domainb`에 유효합니다.

JWT 권한 부여 그랜트에 대한 자세한 내용은 [JWT Authorization Grant](https://www.keycloak.org/securing-apps/jwt-authorization-grant)를 참조하십시오.

### `domaina`에 대한 OpenID Connect 아이덴티티 제공자 생성

`domaina`와의 신뢰 관계를 확립하기 위한 아이덴티티 제공자(Identity Provider)를 생성합니다. **Identity providers**에서 **OpenID Connect v1.0** 유형을 클릭합니다.

- **Alias**: domaina
- **Discovery endpoint**: http://localhost:8080/realms/domaina/.well-known/openid-configuration (`domaina`의 디스커버리 엔드포인트에서 OpenID 메타데이터를 로드)
- **Client ID**: http://localhost:8080/realms/domainb (`domainb`를 나타내는 `domaina`에서 생성된 클라이언트)
- **Client Secret**: &lt;클라이언트의 시크릿을 복사하여 입력&gt;

![Identity Provider for domaina](https://www.keycloak.org/resources/images/guides/jwt-authorization-grant-oidc-idp.png)

**그림 7. domaina를 위한 아이덴티티 제공자**

생성 후 **JWT Authorization Grant** 옵션을 활성화합니다.

### JWT 권한 부여 그랜트를 수행할 클라이언트 생성

**JWT Authorization Grant** 기능이 활성화된 기밀(confidential) OpenID Connect 클라이언트 `clientb`를 생성합니다. **Allowed Identity Providers for JWT Authorization Grant** 옵션에서 `domaina` 아이덴티티 제공자를 추가합니다.

- **Client ID**: clientb
- **Name**: clientb
- **Client authentication** 활성화.
- **JWT Authorization Grant** 기능 활성화.
- **Allowed Identity Providers for JWT Authorization Grant**: domaina

![Client for JWT authorization grant](https://www.keycloak.org/resources/images/guides/jwt-authorization-grant-oidc-clientb.png)

**그림 8. JWT 권한 부여 그랜트를 위한 클라이언트**

### `domainb`에서 샘플 사용자 연결

JWT 권한 부여 그랜트를 테스트하려면 `domaina`에서 생성한 샘플 사용자를 `domainb`에 연결해야 합니다. `domainb`의 계정 페이지에 접근하면 됩니다:

- 브라우저에서 `domainb`의 계정 페이지로 이동합니다: http://localhost:8080/realms/domainb/account
- `domaina` 버튼을 클릭하여 아이덴티티 제공자를 사용하여 로그인합니다.
- 브라우저가 `domaina`의 로그인 페이지로 리다이렉트됩니다.
- 이전에 할당된 테스트 사용자와 비밀번호로 로그인합니다.
- **Account security** → **Linked accounts**에서 사용자가 `domaina`에 올바르게 연결되었는지 확인합니다.

### JWT 권한 부여 그랜트 요청 예시

[토큰 교환 요청 예시](#토큰-교환-요청-예시)에서 얻은 `token2`는 `domainb`에 대한 유효한 어설션이 됩니다. 따라서 `domainb`에 정의된 `clientb`는 해당 토큰으로 JWT 권한 부여 그랜트를 전송할 수 있습니다.

```bash
curl -s -X POST \
  --location http://localhost:8080/realms/domainb/protocol/openid-connect/token \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "client_id=clientb" \
  --data-urlencode "client_secret=ZZZZZZ" \
  --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer" \
  --data-urlencode "scope=profile" \
  --data-urlencode "assertion=$token2"
```

응답에는 `domainb`에서 발급된 새 액세스 토큰이 포함됩니다.
