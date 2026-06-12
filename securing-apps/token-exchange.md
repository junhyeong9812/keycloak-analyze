---
source: https://www.keycloak.org/securing-apps/token-exchange
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# 토큰 교환(Token Exchange) 설정 및 사용
> 원문 제목(EN): Configuring and using token exchange
> 원문: https://www.keycloak.org/securing-apps/token-exchange

토큰 교환(token exchange)은 클라이언트 애플리케이션이 하나의 토큰을 다른 토큰으로 교환하는 프로세스입니다. Keycloak에서는 토큰 교환을 구현하는 두 가지 기능이 있습니다.

- [표준 토큰 교환: 버전 2 (V2)](#_standard-token-exchange) - 이 기능은 Keycloak 서버가 시작되면 기본적으로 활성화되는 완전히 지원되는 토큰 교환 구현입니다.
- [레거시 토큰 교환: 버전 1 (V1)](#_legacy-token-exchange) - 이 프리뷰 기능은 더 이상 사용되지 않으며(deprecated), Keycloak 서버가 시작될 때 기본적으로 활성화되지 않습니다. 향후 버전에서 레거시 토큰 교환은 버전 2, JWT 인증 그랜트 및 기타 기능으로 대체될 예정입니다.

Keycloak의 토큰 교환 기능은 다음과 같습니다.

1. 클라이언트는 특정 클라이언트용으로 생성된 기존 Keycloak 토큰을 동일한 렐름(realm) 내의 다른 클라이언트를 대상으로 하는 새 토큰으로 교환할 수 있습니다.
2. 클라이언트는 기존 Keycloak 토큰을 외부 토큰(예: 연결된 Facebook 계정)으로 교환할 수 있습니다.
3. 클라이언트는 외부 토큰을 Keycloak 토큰으로 교환할 수 있습니다.
4. 클라이언트는 사용자를 가장(impersonate)할 수 있습니다.

표준 토큰 교환은 사용 사례 (1)만 지원합니다. 레거시 토큰 교환은 네 가지 사용 사례를 모두 지원하지만 프리뷰이며 더 이상 사용되지 않는 기능입니다. 따라서 지원되며 향후에도 유지될 표준 토큰 교환 V2가 권장됩니다. 레거시 토큰 교환은 마지막 세 가지 사용 사례에 유용하지만, 향후 Keycloak 버전과의 하위 호환성이 보장되지 않으며 최종적으로 제거될 예정입니다. 두 토큰 교환 기능을 모두 활성화하고 함께 사용할 수도 있습니다. 예를 들어, V2에서 제공하는 내부-내부 교환과 V1에서 지원하는 다른 사용 사례를 함께 사용할 수 있습니다. 자세한 내용은 이 [토큰 교환 비교](#_standard-token-exchange-comparison)를 참조하십시오.

> **참고(NOTE):** 레거시 토큰 교환 기능이 여전히 필요한 경우, [세분화된 관리자 권한 버전 1](https://www.keycloak.org/docs/latest/server_admin/#fine-grained-admin-permissions-v1)(FGAP:v1)도 활성화해야 합니다. [세분화된 관리자 권한 버전 2](https://www.keycloak.org/docs/latest/server_admin/#_fine_grained_permissions)(FGAP:v2)는 토큰 교환 권한을 지원하지 않기 때문입니다. 이는 의도적인 것으로, 토큰 교환은 개념적으로 "관리자" 권한이 아니며, 따라서 FGAP:v2에 토큰 교환 권한을 추가할 계획이 없습니다.

## 표준 토큰 교환 {#_standard-token-exchange}

Keycloak의 표준 토큰 교환은 [토큰 교환 사양(Token exchange specification)](https://datatracker.ietf.org/doc/html/rfc8693)을 구현합니다. 특정 클라이언트용으로 생성된 기존 Keycloak 토큰을 토큰 교환 요청을 트리거한 클라이언트에 발급된 새 토큰으로 교환할 수 있습니다. 두 클라이언트는 모두 동일한 렐름에 있어야 합니다.

### 토큰 교환 흐름 {#_standard-token-exchange-flow}

다음은 일반적인 토큰 교환 흐름입니다.

1. 사용자가 Keycloak SSO를 사용하여 클라이언트 애플리케이션 `initial-client`에 인증합니다. 토큰이 `initial-client`에 발급됩니다.
2. `initial-client`는 인증이 필요한 REST 서비스 `requester-client`를 사용해야 할 수 있습니다. 따라서 `initial-client`는 토큰을 사용하여 1단계의 액세스 토큰을 `requester-client`에 보냅니다.
3. 요청을 처리하기 위해 `requester-client`는 다른 서비스 `target-client`를 호출해야 할 수 있습니다. 그러나 `initial-client`에서 전송된 토큰을 사용하지 못할 수도 있습니다. 예를 들어:
   - 토큰의 권한 또는 범위(scope)가 부족한 경우.
   - `target-client`가 토큰 오디언스(audience)로 지정되지 않은 경우; 해당 토큰은 `requester-client`를 호출하기 위해 의도된 것입니다.
   - 토큰에 너무 많은 권한이 있어, `requester-client`가 `target-client`와 공유하지 않으려는 경우.

   이러한 상황 중 어느 하나라도 토큰 교환을 호출하는 이유가 될 수 있습니다. `requester-client`는 Keycloak 서버에 토큰 교환 요청을 전송하고, 1단계의 원래 토큰을 *주체 토큰(subject token)*으로 사용하여 다른 토큰 *요청 토큰(requested token)*으로 교환해야 할 수 있습니다.

4. *요청 토큰*이 `requester-client`에 반환됩니다. 이 토큰은 이제 `target-client`에 전송될 수 있습니다.
5. `target-client`는 요청을 처리하고 `requester-client`에 응답을 반환합니다. `requester-client`는 2단계의 요청에 대한 응답을 따르고 반환할 수 있습니다.

![그림 1. 토큰 교환 예시 흐름](https://www.keycloak.org/resources/images/guides/token-exchange-example-flow.dio.svg)

토큰 교환에는 다른 많은 사용 사례가 있지만, 위의 예시가 가장 일반적입니다.

#### 토큰 교환 요청 예시

다음은 렐름 `test`에서 클라이언트 `requester-client`의 토큰 교환 요청 예시입니다. `subject_token`은 `initial-client`에 발급된 액세스 토큰임에 유의하십시오.

```
POST /realms/test/protocol/openid-connect/token
Authorization: Basic cmVxdWVzdGVyLWNsaWVudDpwYXNzd29yZA==
Content-Type: application/x-www-form-urlencoded
Accept: application/json

grant_type=urn:ietf:params:oauth:grant-type:token-exchange&
subject_token=$SUBJECT_TOKEN&
subject_token_type=urn:ietf:params:oauth:token-type:access_token&
requested_token_type=urn:ietf:params:oauth:token-type:access_token
```

토큰 교환 응답 예시는 다음과 같습니다.

```
{
  "access_token": "eyJhbGciOiJSUzI1NiIsIn...",
  "expires_in": 300,
  "token_type": "Bearer",
  "issued_token_type": "urn:ietf:params:oauth:token-type:access_token",
  "session_state": "287f3c57-32b8-4c0f-8b00-8c7db231d701",
  "scope": "default-scope1",
  "refresh_expires_in": 0,
  "not-before-policy": 0
}
```

### 토큰 교환 활성화 방법

표준 토큰 교환의 경우, `token-exchange-standard:v2`는 기본적으로 활성화되어 있습니다. 그러나 [이전 예시](#_standard-token-exchange-flow)의 `requester-client`와 같이 토큰 교환 요청을 전송해야 하는 클라이언트에 대해 **Standard token exchange(표준 토큰 교환)** 스위치도 활성화해야 합니다. `requester-client`는 기밀(confidential) 클라이언트여야 합니다. 또한 다른 그랜트 요청과 마찬가지로, 토큰 교환 요청은 클라이언트에 대해 구성된 적절한 [클라이언트 인증 방법](https://www.keycloak.org/docs/latest/server_admin/#_client-credentials)으로 인증되어야 합니다.

![그림 2. 토큰 교환 활성화](https://www.keycloak.org/resources/images/guides/token-exchange-switch.png)

### 요청 및 응답 파라미터

파라미터는 [토큰 교환 사양](https://datatracker.ietf.org/doc/html/rfc8693#name-token-exchange-request-and-)에 따라 정렬되어 있으며, 다음과 같이 설명됩니다.

**grant_type**
*REQUIRED(필수).* 파라미터 값은 `urn:ietf:params:oauth:grant-type:token-exchange`이어야 합니다.

**subject_token**
*REQUIRED(필수).* 요청이 수행되는 사용자의 신원을 나타내는 보안 토큰입니다.

**subject_token_type**
*REQUIRED(필수).* 이 파라미터는 `subject_token` 파라미터에 전달된 토큰의 유형입니다. Keycloak이 표준 토큰 교환에 대해 다른 유형을 지원하지 않으므로, 표준 토큰 교환을 사용할 때 이는 `urn:ietf:params:oauth:token-type:access_token`이어야 합니다.

**requested_token_type**
*OPTIONAL(선택).* 이 파라미터는 클라이언트가 교환하려는 토큰 유형을 나타냅니다. 이 버전에서는 OAuth 및 OpenID Connect 토큰 유형만 지원됩니다. 기본값은 `urn:ietf:params:oauth:token-type:access_token`입니다. `requester-client`에 발급된 ID 토큰을 요청하는 경우 다른 가능한 값은 `urn:ietf:params:oauth:token-type:id_token`입니다. 또한 `urn:ietf:params:oauth:token-type:refresh_token`도 가능한 값이며, 이 경우 응답에서 액세스 토큰과 리프레시 토큰을 모두 받게 됩니다. 그러나 리프레시 토큰은 [표준 토큰 교환](#_standard-token-exchange-details) 섹션에 명시된 대로 `Allow refresh token in Standard Token Exchange(표준 토큰 교환에서 리프레시 토큰 허용)` 클라이언트 구성 옵션이 활성화된 경우에만 허용됩니다.

**scope**
*OPTIONAL(선택).* 이 파라미터는 클라이언트가 요청하는 공백으로 구분된 OAuth 및 OpenID Connect 범위 집합을 나타냅니다. `requester-client`의 [선택적 클라이언트 범위(Optional client scopes)](https://www.keycloak.org/docs/latest/server_admin/#_client_scopes)를 사용할 수 있습니다. 자세한 내용은 [범위 및 오디언스](#_standard-token-exchange-scope)를 참조하십시오. 이 파라미터를 생략하면 [기본 클라이언트 범위(Default client scopes)](https://www.keycloak.org/docs/latest/server_admin/#_client_scopes)만 효과적으로 사용됩니다.

**audience**
*OPTIONAL(선택).* 오디언스는 토큰 오디언스로 사용될 클라이언트의 `client_id`를 지정합니다. [위의 예시](#_standard-token-exchange-flow)에서는 `target-client`가 될 수 있습니다. 이 파라미터의 여러 값이 허용되며, 이는 `requester-client`가 여러 다른 서비스에서 사용하기 위해 토큰에 여러 오디언스를 포함하려 한다는 의미입니다. 예를 들어 요청에서 `audience=target-client1&audience=target-client2`를 사용할 수 있습니다. 자세한 내용은 [범위 및 오디언스에 관한 섹션](#_standard-token-exchange-scope)을 참조하십시오.

성공적인 응답은 JSON 형식으로 반환됩니다. 다른 그랜트의 응답과 유사한 파라미터를 포함합니다. 다음은 주목할 만한 파라미터에 대한 토큰 교환 특이 사항입니다.

**access_token**
요청된 액세스 토큰입니다. 요청에서 `requested_token_type=urn:ietf:params:oauth:token-type:id_token`을 지정한 경우, 이 파라미터에 실제로 액세스 토큰 대신 ID 토큰이 포함될 수 있습니다. 이 동작은 [토큰 교환 사양](https://datatracker.ietf.org/doc/html/rfc8693#section-2.2.1)에 따른 것입니다.

**refresh_token**
리프레시 토큰입니다. `requested_token_type=urn:ietf:params:oauth:token-type:refresh_token`이 사용되고 클라이언트가 토큰 교환에서 리프레시 토큰 발급을 활성화한 경우에만 포함됩니다.

**issued_token_type**
발급된 요청 토큰 유형입니다. 요청에 사용된 `requested_token_type`과 동일한 값입니다.

**token_type**
발급된 토큰 유형이 액세스 토큰 또는 리프레시 토큰인 경우 일반적으로 `Bearer`입니다. ID 토큰이 요청된 경우 값은 `N_A`입니다.

### 범위(Scope) 및 오디언스(Audience) {#_standard-token-exchange-scope}

토큰 교환 요청의 `scope` 파라미터는 다른 그랜트와 동일한 의미를 갖습니다. 이 파라미터는 선택 사항입니다. 생략하면 요청에 사용되는 효과적인 클라이언트 범위는 `requester-client`의 [기본 클라이언트 범위(Default client scopes)](https://www.keycloak.org/docs/latest/server_admin/#_client_scopes)입니다. 이 파라미터가 사용되면 효과적인 클라이언트 범위는 기본 범위와 [선택적 클라이언트 범위(Optional client scopes)](https://www.keycloak.org/docs/latest/server_admin/#_client_scopes)를 함께 포함합니다.

기본적으로 사용된 클라이언트 범위는 [오디언스 문서(Audience documentation)](https://www.keycloak.org/docs/latest/server_admin/#audience-support)에 명시된 대로 사용된 클라이언트 범위 및 클라이언트 역할에 따라 토큰의 `aud` 클레임에 오디언스를 추가합니다.

`audience` 파라미터를 사용하면 오디언스를 필터링하여 `aud` 클레임에 `audience` 파라미터로 지정된 오디언스만 포함될 수 있습니다. 마찬가지로 토큰의 클라이언트 역할도 필터링되며, 토큰에는 `audience` 파라미터로 지정된 클라이언트의 클라이언트 역할만 포함됩니다.

또한 `audience` 파라미터를 사용하면 클라이언트 범위도 필터링할 수 있습니다. 이는 [사용자를 위한 클라이언트 범위 권한(Client scope permission for users)](https://www.keycloak.org/docs/latest/server_admin/#client-scopes-permissions)과 유사하게 작동합니다. 클라이언트 범위에 클라이언트 역할이 없는 경우(예: 역할이 없거나 렐름 역할만 포함), 클라이언트 범위에 대한 추가 필터링이 발생하지 않습니다. 그러나 클라이언트 범위에 클라이언트 역할 매핑이 있는 경우, `audience` 파라미터에서 요청한 클라이언트의 일부 클라이언트 역할이 포함되어야 합니다. 복합(composite) 역할도 고려 대상에 포함됩니다. 클라이언트 범위에 `audience`에서 요청한 클라이언트의 클라이언트 역할이 없으면 해당 클라이언트 범위는 필터링됩니다.

> **참고(NOTE):** 오디언스 파라미터를 사용하면 사용된 클라이언트 범위에서 나오는 오디언스를 필터링할 수 있습니다. 그러나 이 파라미터는 더 많은 오디언스를 추가하지 않습니다. 오디언스 파라미터를 생략하면 필터링이 발생하지 않습니다. 결과적으로 오디언스 파라미터는 요청된 오디언스만 포함하도록 토큰을 "다운스코프(downscoping)"하는 데 효과적으로 사용됩니다. 반면 범위 파라미터는 선택적 클라이언트 범위를 추가하는 데 사용되므로 "업스코프(upscoping)" 및 범위 추가에 사용될 수 있습니다.

> **참고(NOTE):** 기본적으로 토큰 교환은 초기 subject_token에 없는 추가 범위 및 오디언스를 요청하는 데 사용할 수 있습니다. 보안상의 이유로 범위를 subject_token에 이미 부여된 범위로 제한하려면 클라이언트에 downscope-assertion-grant-enforcer 정책 실행자(policy executor)를 적용할 수 있습니다. 이 실행자는 토큰 교환에 대해 다운스코프만 허용되도록 강제합니다. 자세한 내용은 서버 관리 가이드의 다운스코프(Downscoping) 및 클라이언트 정책(Client Policies) 챕터를 참조하십시오.

#### 예시

범위 및 오디언스 동작을 더 잘 설명하기 위한 몇 가지 예시입니다.

다음 설정을 가진 렐름이 있다고 가정합니다.

- 클라이언트 역할 `target-client1-role`이 있는 클라이언트 `target-client1`
- 클라이언트 역할 `target-client2-role`이 있는 클라이언트 `target-client2`
- 클라이언트 역할 `target-client3-role`이 있는 클라이언트 `target-client3`
- 클라이언트 범위 `default-scope1`. 이 클라이언트 범위에는 클라이언트 역할 `target-client1/target-client1-role`에 대한 역할 범위 매핑이 있음
- 클라이언트 범위 `optional-scope2`. 이 클라이언트 범위에는 클라이언트 역할 `target-client2/target-client2-role`에 대한 역할 범위 매핑이 있음
- 클라이언트 `requester-client`, 클라이언트 범위 `default-scope1`이 기본 클라이언트 범위로 추가되고, `optional-scope2`가 선택적 클라이언트 범위로 추가됨
- 인증된 사용자로, `target-client1-role`과 `target-client2-role` 모두의 구성원

위의 설정은 `default-scope1` 범위를 사용하면 `target-client1`이 토큰 오디언스로 추가되고, `optional-scope2`를 사용하면 `target-client2`가 추가된다는 의미입니다. 이는 [오디언스 문서(Audience documentation)](https://www.keycloak.org/docs/latest/server_admin/#_audience_resolve)에 설명된 오디언스 해결 때문입니다.

##### 예시 1

`scope=optional-scope2`로 전송되고 오디언스 파라미터 없이 전송된 토큰 교환 요청:

오디언스 필터링이 발생하지 않습니다. [클라이언트 범위(Client scopes)](https://www.keycloak.org/docs/latest/server_admin/#_client_scopes) 및 [오디언스 문서(Audience documentation)](https://www.keycloak.org/docs/latest/server_admin/#_audience_resolve) 섹션에 설명된 대로 다른 그랜트의 경우와 동일하게 범위 및 오디언스가 해결됩니다. 응답 토큰은 다음과 유사합니다(이 예시와 관련 없는 클레임은 간결성을 위해 생략됨):

```
{
  "azp": "requester-client",
  "scope": "default-scope1 optional-scope2",
  "aud": [ "target-client1", "target-client2" ],
  "resource_access": {
	"target-client1": {
  	  "roles": [ "target-client1-role" ]
	},
	"target-client2": {
  	  "roles": [ "target-client2-role" ]
	}
  },
  ...
}
```

##### 예시 2

`scope=optional-scope2` 및 `audience=target-client2`로 전송된 토큰 교환 요청

이전 예시와 동일하지만, `target-client2` 클라이언트만 포함된 오디언스 파라미터가 포함되었으므로 `target-client1` 오디언스 및 클라이언트 역할이 필터링됩니다. `default-scope1` 클라이언트 범위도 클라이언트 역할은 포함하지만 요청된 오디언스 클라이언트 `target-client2`의 클라이언트 역할은 없으므로 필터링됩니다. 따라서 토큰은 다음과 같습니다.

```
{
  "azp": "requester-client",
  "scope": "optional-scope2",
  "aud": [ "target-client2" ],
  "resource_access": {
    "target-client2": {
      "roles": [ "target-client2-role" ]
    }
  },
  ...
}
```

##### 예시 3

`scope=optional-scope2` 및 `audience=target-client2&audience=target-client3`으로 전송된 토큰 교환 요청

사용자에게 역할이 없으므로 `target-client3`이 토큰 오디언스의 일부가 아닙니다. 따라서 이 경우 요청된 오디언스 중 일부를 사용할 수 없으므로 요청이 거부됩니다.

> **참고(NOTE):** 토큰 교환 사양에 언급된 것처럼, 토큰을 최대한 다운스코프하고 필요한 오디언스만 사용하는 것이 좋습니다. 이상적으로는 단일 오디언스를 사용합니다. 이 전략은 요청이 허용될 가능성을 높입니다.

> **참고(NOTE):** 다양한 범위와 오디언스를 가진 복잡한 배포가 있는 경우, 이를 적절하게 모델링하기 어려울 수 있습니다. 클라이언트 범위(Client scopes)의 평가(Evaluate) 탭을 사용하여 주어진 사용자와 주어진 범위 및 오디언스 집합에 대해 토큰이 예상대로 보이는지 테스트하는 것을 고려하십시오.

### 토큰 교환 - 추가 세부 사항 {#_standard-token-exchange-details}

다음 추가 사항은 토큰 교환의 동작을 명확히 합니다.

- 공개 클라이언트(public clients)가 토큰 교환 요청을 전송하는 것은 지원되지 않습니다. 토큰 교환 V1에는 공개 클라이언트가 더 적은 범위로 자체 토큰을 교환할 수 있는 매우 제한된 지원이 포함되어 있습니다. 이 사용 사례는 리프레시 토큰 그랜트로 대체할 수 있습니다.

- 토큰 교환 엔드포인트로 전송되는 `subject_token`은 `aud` 클레임에 requester client가 오디언스로 설정되어 있어야 합니다. 그렇지 않으면 요청이 거부됩니다. 유일한 예외는 클라이언트가 자체에 발급된 자체 토큰을 교환하는 경우입니다. 자체 교환은 토큰을 다운스코프/업스코프하거나 불필요한 토큰 오디언스를 필터링하는 데 유용할 수 있습니다.

- 발신자 제한 토큰(sender-constrained tokens, RFC 7800에 정의됨)은 `subject_token`으로 사용할 수 없습니다. 여기에는 DPoP 바운드 토큰 및 X.509 인증서 바운드 토큰이 포함됩니다. 표준 토큰 교환은 Bearer 액세스 토큰만 주체 토큰으로 허용합니다. 발신자 제한 토큰을 제공하면 요청이 `invalid_request` 오류로 거부됩니다. 그러나 요청에 유효한 DPoP 증명을 포함하여 토큰 교환의 **출력**으로 DPoP 바운드 토큰을 얻을 수 있습니다. 자세한 내용은 [DPoP(Demonstrating Proof-of-Possession)로 애플리케이션 보안](https://www.keycloak.org/securing-apps/dpop)을 참조하십시오.

- 동의(Consents) - requester client에 **Consent required(동의 필요)**가 활성화된 경우, 사용자가 이미 요청된 모든 범위에 대한 동의를 부여한 경우에만 토큰 교환이 허용됩니다.

- [세분화된 관리자 권한(Fine-grained admin permissions, FGAP)](https://www.keycloak.org/docs/latest/server_admin/#_fine_grain_permissions)은 표준 토큰 교환에 필요하지 않습니다. 향후 FGAP와 통합할 계획이지만, 이 통합은 모든 그랜트에 적용될 수 있습니다. 토큰 교환 V1에서처럼 토큰 교환에만 특정하지는 않을 것입니다.

- [클라이언트 정책(Client policies)](https://www.keycloak.org/docs/latest/server_admin/#_client_policies)과 토큰 교환을 통합하는 것이 가능합니다. 이 통합은 특정 사용 사례를 해결하는 데 유용할 수 있습니다. 예를 들어, `requester-client` 클라이언트가 `scope=some-confidential-scope`로 요청을 전송하는 경우 토큰 교환 요청을 거부하는 사용 사례를 고려하십시오. 이 예시에서는 `client-scope`, `grant-type` 및 `client-roles`에 대한 결합 조건과 함께 클라이언트 정책 조건을 만드는 것이 유용할 수 있습니다.

- 리프레시 토큰 요청은 클라이언트에 **Allow refresh token in Standard Token Exchange(표준 토큰 교환에서 리프레시 토큰 허용)** 스위치가 `No`(기본값) 이외의 값으로 설정된 경우에만 허용됩니다. 이 스위치는 관리자 콘솔의 OIDC 클라이언트 **Advanced(고급)** 탭의 **OpenID Connect Compatibility Modes(OpenID Connect 호환성 모드)** 섹션에서 사용할 수 있습니다. 스위치의 다른 가능한 값은 **Same session(동일 세션)**으로, 리프레시 토큰이 subject token과 동일한 사용자 세션을 사용할 수 있는 경우에만 허용됩니다. subject token이 [일시적 세션(Transient session)](https://www.keycloak.org/docs/latest/server_admin/#_transient-session) 또는 [오프라인 세션(Offline session)](https://www.keycloak.org/docs/latest/server_admin/#_offline-access)에서 오는 경우, 리프레시 토큰 요청은 허용되지 않습니다. 마찬가지로 오프라인 토큰(using `scope=offline_access`)을 요청하는 것도 허용되지 않습니다.

![그림 3. 토큰 교환에서 리프레시 토큰 활성화](https://www.keycloak.org/resources/images/guides/token-exchange-switch-refresh.png)

- 토큰 교환은 새 [사용자 세션(user session)](https://www.keycloak.org/docs/latest/server_admin/#managing-user-sessions)을 생성하지 않습니다. `requested_token_type`이 리프레시 토큰인 경우, requester client의 사용자 세션에 새 클라이언트 세션이 생성될 수 있습니다(클라이언트 세션이 아직 생성되지 않은 경우).

- Keycloak 토큰 교환은 아직 `resource` 파라미터를 지원하지 않습니다.

- 토큰 교환 사양은 [가장(impersonation)과 위임(delegation)](https://datatracker.ietf.org/doc/html/rfc8693#name-delegation-vs-impersonation)의 개념을 언급합니다. Keycloak은 가장 사용 사례를 지원하지만, 위임 사용 사례는 아직 지원하지 않습니다.

#### 취소(Revocation)

`initial-client`에 발급된 주체 토큰 `access-token1`이 있다고 가정하면, 토큰 취소와 관련된 몇 가지 고려 사항이 있습니다.

- `access-token1`이 `requester-client` 클라이언트의 `access-token2`로 교환된 경우, `access-token1`의 취소는 `access-token2`를 취소하지 않습니다. 액세스 토큰에 대한 "취소 체인"을 지원하면 상당한 오버헤드가 발생합니다. 따라서 관리자는 액세스 토큰이 단기간이고 일정 시간 후에 자동으로 취소되도록 해야 합니다.

- `access-token1`이 `requester-client` 클라이언트의 `refresh-token2`로 교환된 경우, 취소 체인을 지원하려고 합니다. 이는 다음을 의미합니다.
  - `access-token1`의 취소는 `refresh-token2`도 취소합니다. 또한 사용자 세션에서 `requester-client` 클라이언트의 클라이언트 세션이 제거되므로 이 사용자 세션에서 `requester-client`의 모든 리프레시 토큰이 효과적으로 취소됩니다.
  - `refresh-token2`와 관련 액세스 토큰이 다른 클라이언트로의 추가 토큰 교환에 사용된 경우, `access-token1`의 취소는 그 후속 토큰 교환도 취소합니다. 즉, 교환된 토큰의 전체 "체인"이 취소됩니다.
  - 액세스 토큰은 취소 엔드포인트가 호출될 때 유효해야 합니다. 원래 `access-token1`이 만료되었을 때 유효한 액세스 토큰이 없는 경우, 잠재적으로 동일한 사용자 세션에서 동일한 클라이언트에 발급된 다른 액세스 토큰을 사용할 수 있습니다. `refresh-token2` 및 "체인"의 다른 교환된 토큰은 취소되어야 합니다.

### 표준 토큰 교환과 레거시 토큰 교환 비교 {#_standard-token-exchange-comparison}

앞의 섹션에서 표준 및 레거시 토큰 교환을 완전히 설명했지만, 다음은 두 토큰 교환 방법을 비교하는 전체적인 요약입니다.

| 기능 | 표준 토큰 교환 V2 | 레거시 토큰 교환 V1 |
|---|---|---|
| 내부-내부 토큰 교환 | 지원됨. RFC 8693에 따라 구현됨 | 프리뷰 지원. RFC 8693의 느슨한 구현. V2 사용 권장 |
| 허용되는 subject_token_type | 액세스 토큰 유형만 | 내부-내부의 경우 액세스 토큰 유형만, 외부-내부 시나리오의 경우 JWT |
| 허용되는 requested_token_type | 액세스 토큰(기본값), 리프레시 토큰, ID 토큰 | 액세스 토큰, 리프레시 토큰(기본값), SAML 2.0 어설션 |
| scope 파라미터 동작 | 다른 그랜트와 일치. 범위 파라미터는 토큰 교환 요청을 전송한 클라이언트의 선택적 범위 요청을 의미함 | 오디언스 파라미터로 지정된 "대상" 클라이언트의 범위를 기반으로 하는 범위 파라미터. 다운스코프만 지원 |
| audience 파라미터 동작 | 사양에 따라 여러 값 지원. 사용 가능한 오디언스를 좁히고 요청된 오디언스만 유지하는 데 사용할 수 있음. 요청된 대상 오디언스에 따라 토큰을 효과적으로 다운스코프 | 단일 오디언스 값 지원. 토큰은 오디언스 파라미터에서 요청한 클라이언트에 발급되고 해당 클라이언트의 범위 사용 |
| 공개 클라이언트 | 사용 불가. V1에서 구현된 다운스코프는 리프레시 토큰 그랜트로 대체 가능 | 클라이언트 자체의 토큰 교환만 가능. 다운스코프만 지원 |
| 동의 | Consent required 클라이언트에 대해 사용자가 이미 동의를 부여한 경우 허용 | Consent required 클라이언트에 대해 허용되지 않음 |
| 인증 | requester client가 subject_token의 오디언스에 있어야 한다는 검증. 클라이언트 정책과의 통합. 세분화된 관리자 권한 없음 | 세분화된 관리자 권한 버전 1 기반 |
| 취소 체인 | 액세스 토큰에는 사용 불가. 리프레시 토큰에는 사용 가능 | 액세스 토큰 및 리프레시 토큰 모두 사용 불가 |
| RFC 8693에 따른 위임 | 아직 지원되지 않음 | 지원되지 않음 |
| RFC 8693에 따른 resource 파라미터 | 아직 지원되지 않음 | 지원되지 않음 |
| 내부에서 외부로의 토큰 교환 | 대신 ID 브로커링(Identity Brokering) API를 사용할 수 있음. 자세한 내용은 ID 브로커링 API 참조. | 프리뷰로 구현됨 |
| 외부에서 내부로의 토큰 교환 | 표준 토큰 교환 V2 및 JWT 인증 그랜트로 구현된 사용 사례. 자세한 내용은 도메인 간 OAuth ID 및 인증 체이닝 참조. | 프리뷰로 구현됨 |
| 주체 가장(직접 naked 가장 포함) | 아직 구현되지 않음 | 프리뷰로 구현됨 |

## 레거시 토큰 교환 {#_legacy-token-exchange}

> **경고(WARNING):** 토큰 교환 서비스는 **프리뷰(Preview)** 상태이며 **더 이상 사용되지 않습니다(Deprecated)**. 이 기능은 완전히 지원되지 않으며, 기본적으로 비활성화되어 있고, 향후 버전에서 제거될 예정입니다.
>
> 시작하려면 서버를 `--features=preview` 또는 `--features=token-exchange`로 시작하십시오.

> **참고(NOTE):** 레거시 토큰 교환 기능이 여전히 필요한 경우, [세분화된 관리자 권한 버전 1](https://www.keycloak.org/docs/latest/server_admin/#fine-grained-admin-permissions-v1)(FGAP:v1)도 활성화해야 합니다. [세분화된 관리자 권한 버전 2](https://www.keycloak.org/docs/latest/server_admin/#_fine_grained_permissions)(FGAP:v2)는 토큰 교환 권한을 지원하지 않기 때문입니다. 이는 의도적인 것으로, 토큰 교환은 개념적으로 "관리자" 권한이 아니며, 따라서 FGAP:v2에 토큰 교환 권한을 추가할 계획이 없습니다.
>
> 자세한 내용은 [기능 활성화 및 비활성화](https://www.keycloak.org/server/features) 가이드를 참조하십시오.

### 토큰 교환 작동 방식

Keycloak에서 토큰 교환은 자격 증명 또는 토큰 집합을 사용하여 완전히 다른 토큰을 얻는 프로세스입니다. 클라이언트는 덜 신뢰할 수 있는 애플리케이션에서 호출해야 하므로 현재 보유한 토큰을 다운그레이드하려 할 수 있습니다. 클라이언트는 Keycloak 토큰을 연결된 소셜 제공자 계정에 저장된 토큰으로 교환하려 할 수 있습니다. 다른 Keycloak 렐름 또는 외부 IDP에서 발급된 외부 토큰을 신뢰할 수 있습니다. 클라이언트는 사용자를 가장해야 할 수도 있습니다. 다음은 Keycloak의 토큰 교환에 대한 현재 기능의 간단한 요약입니다.

- 클라이언트는 특정 클라이언트용으로 생성된 기존 Keycloak 토큰을 다른 클라이언트를 대상으로 하는 새 토큰으로 교환할 수 있습니다.
- 클라이언트는 기존 Keycloak 토큰을 외부 토큰(즉, 연결된 Facebook 계정)으로 교환할 수 있습니다.
- 클라이언트는 외부 토큰을 Keycloak 토큰으로 교환할 수 있습니다.
- 클라이언트는 사용자를 가장할 수 있습니다.

Keycloak의 토큰 교환은 IETF의 [OAuth 토큰 교환(OAuth Token Exchange)](https://datatracker.ietf.org/doc/html/rfc8693) 사양을 매우 느슨하게 구현한 것입니다. 일부 사양을 확장하거나, 일부는 무시하고, 다른 부분은 느슨하게 해석했습니다. 렐름의 OpenID Connect 토큰 엔드포인트에 대한 단순한 그랜트 유형 호출입니다.

```
/realms/{realm-name}/protocol/openid-connect/token
```

입력으로 폼 파라미터(`application/x-www-form-urlencoded`)를 허용하며, 출력은 요청한 토큰 유형에 따라 다릅니다. 토큰 교환은 클라이언트 엔드포인트이므로 요청은 호출 클라이언트에 대한 인증 정보를 제공해야 합니다. 공개 클라이언트는 폼 파라미터로 클라이언트 식별자를 지정합니다. 기밀 클라이언트는 폼 파라미터를 사용하여 클라이언트 ID와 시크릿, Basic Auth 또는 관리자가 렐름에서 클라이언트 인증 흐름을 구성한 방식으로 전달할 수 있습니다.

#### 폼 파라미터

**client_id**
*REQUIRED MAYBE(경우에 따라 필수).* 폼 파라미터를 인증에 사용하는 클라이언트의 경우 이 파라미터가 필요합니다. Basic Auth, 클라이언트 JWT 토큰 또는 클라이언트 인증서 인증을 사용하는 경우 이 파라미터를 지정하지 마십시오.

**client_secret**
*REQUIRED MAYBE(경우에 따라 필수).* 폼 파라미터를 인증에 사용하고 클라이언트 시크릿을 자격 증명으로 사용하는 클라이언트의 경우 이 파라미터가 필요합니다. 렐름의 클라이언트 호출이 다른 방법으로 인증되는 경우 이 파라미터를 지정하지 마십시오.

**grant_type**
*REQUIRED(필수).* 파라미터 값은 `urn:ietf:params:oauth:grant-type:token-exchange`이어야 합니다.

**subject_token**
*OPTIONAL(선택).* 요청이 수행되는 사용자의 신원을 나타내는 보안 토큰입니다. 기존 토큰을 새 토큰으로 교환하는 경우 필요합니다.

**subject_issuer**
*OPTIONAL(선택).* `subject_token`의 발급자를 식별합니다. 토큰이 현재 렐름에서 오거나 발급자를 `subject_token_type`에서 확인할 수 있는 경우 비워둘 수 있습니다. 그렇지 않으면 지정해야 합니다. 유효한 값은 렐름에 구성된 `Identity Provider`의 별칭이거나, 특정 `Identity Provider`에서 구성된 발급자 클레임 식별자입니다.

**subject_token_type**
*OPTIONAL(선택).* 이 파라미터는 `subject_token` 파라미터와 함께 전달된 토큰의 유형입니다. `subject_token`이 렐름에서 오고 액세스 토큰인 경우 기본값은 `urn:ietf:params:oauth:token-type:access_token`입니다. 외부 토큰인 경우 이 파라미터는 `subject_issuer`의 요구 사항에 따라 지정해야 할 수도 있고 하지 않을 수도 있습니다.

**requested_token_type**
*OPTIONAL(선택).* 이 파라미터는 클라이언트가 교환하려는 토큰 유형을 나타냅니다. 현재 OAuth 및 OpenID Connect 토큰 유형만 지원됩니다. 기본값은 `urn:ietf:params:oauth:token-type:refresh_token`이며, 이 경우 응답에서 액세스 토큰과 리프레시 토큰을 모두 반환합니다. 다른 적절한 값은 `urn:ietf:params:oauth:token-type:access_token` 및 `urn:ietf:params:oauth:token-type:id_token`입니다.

**audience**
*OPTIONAL(선택).* 이 파라미터는 새 토큰을 발급할 대상 클라이언트를 지정합니다.

**requested_issuer**
*OPTIONAL(선택).* 이 파라미터는 클라이언트가 외부 제공자에서 발급된 토큰을 원한다는 것을 지정합니다. 렐름 내에 구성된 `Identity Provider`의 별칭이어야 합니다.

**requested_subject**
*OPTIONAL(선택).* 클라이언트가 다른 사용자를 가장하려는 경우 사용자 이름 또는 사용자 ID를 지정합니다.

**scope**
*OPTIONAL(선택).* 이 파라미터는 클라이언트가 요청하는 OAuth 및 OpenID Connect 범위의 대상 집합을 나타냅니다. 반환된 범위는 범위 파라미터와 액세스 토큰 범위의 카르테시안 곱(Cartesian product)입니다.

> **참고(NOTE):** 현재 OpenID Connect 및 OAuth 교환만 지원합니다. SAML 기반 클라이언트 및 ID 제공자에 대한 지원은 사용자 수요에 따라 향후에 추가될 수 있습니다.

#### 토큰 교환 요청의 응답

교환 호출의 성공적인 응답은 HTTP 200 응답 코드와 클라이언트가 요청한 `requested-token-type` 및 `requested_issuer`에 따라 달라지는 내용 유형을 반환합니다. OAuth 요청 토큰 유형은 [OAuth 토큰 교환(OAuth Token Exchange)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-token-exchange-16) 사양에 설명된 대로 JSON 문서를 반환합니다.

```
{
   "access_token" : ".....",
   "refresh_token" : ".....",
   "expires_in" : "...."
 }
```

리프레시 토큰을 요청하는 클라이언트는 응답에서 액세스 토큰과 리프레시 토큰을 모두 받게 됩니다. 액세스 토큰 유형만 요청하는 클라이언트는 응답에서 액세스 토큰만 받게 됩니다. `requested_issuer` 파라미터를 통해 외부 발급자를 요청하는 클라이언트의 경우 만료 정보가 포함될 수도 있고 포함되지 않을 수도 있습니다.

오류 응답은 일반적으로 400 HTTP 응답 코드 범주에 해당하지만, 오류의 심각도에 따라 다른 오류 상태 코드가 반환될 수 있습니다. 오류 응답은 `requested_issuer`에 따라 내용을 포함할 수 있습니다. OAuth 기반 교환은 다음과 같은 JSON 문서를 반환할 수 있습니다.

```
{
   "error" : "...."
   "error_description" : "...."
}
```

교환 유형에 따라 추가 오류 클레임이 반환될 수 있습니다. 예를 들어, OAuth ID 제공자는 사용자에게 ID 제공자 링크가 없는 경우 추가 `account-link-url` 클레임을 포함할 수 있습니다. 이 링크는 클라이언트 시작 링크 요청에 사용할 수 있습니다.

> **참고(NOTE):** 토큰 교환 설정은 세분화된 관리자 권한에 대한 지식이 필요합니다(자세한 내용은 서버 관리 가이드 참조). 교환할 수 있는 권한을 클라이언트에 부여해야 합니다. 이에 대해서는 이 챕터 뒷부분에서 더 자세히 다룹니다.

이 챕터의 나머지 부분은 다양한 교환 시나리오에 대한 설정 요구 사항과 예시를 다룹니다. 간단히 말하면, 현재 렐름에서 발급된 토큰을 *내부(internal)* 토큰, 외부 렐름 또는 ID 제공자에서 발급된 토큰을 *외부(external)* 토큰이라 부르겠습니다.

### 내부 토큰에서 내부 토큰으로의 교환

> **참고(NOTE):** 내부 토큰에서 내부 토큰으로의 교환의 경우, 아래에 설명된 레거시 토큰 교환 흐름 대신 표준 토큰 교환을 사용하는 것을 권장합니다. 표준 토큰 교환은 공식적으로 지원됩니다.

내부 토큰 교환을 사용하면 특정 클라이언트에 발급된 기존 토큰이 있고, 이를 다른 대상 클라이언트용으로 발급된 새 토큰으로 교환하려 합니다. 왜 이런 작업이 필요할까요? 일반적으로 클라이언트가 자체용으로 발급된 토큰을 가지고 있고, 액세스 토큰 내에 다른 클레임 및 권한이 필요한 다른 애플리케이션에 추가 요청을 해야 하는 경우에 발생합니다. 이 유형의 교환이 필요한 또 다른 이유는 덜 신뢰할 수 있는 앱에서 호출해야 하고 현재 액세스 토큰을 전파하지 않으려는 경우 "권한 다운그레이드"를 수행해야 하는 경우입니다.

#### 교환 권한 부여

다른 클라이언트용 토큰을 교환하려는 클라이언트는 관리자 콘솔에서 권한을 받아야 합니다. 교환할 권한을 원하는 대상 클라이언트에서 `token-exchange` 세분화된 권한을 정의해야 합니다.

![그림 4. 대상 클라이언트 권한](https://www.keycloak.org/resources/images/guides/exchange-target-client-permission-unset.png)

절차:

1. **Permissions Enabled(권한 활성화)**를 **On**으로 전환합니다.

   그림 5. 대상 클라이언트 권한

   해당 페이지에 **token-exchange** 링크가 표시됩니다.

2. 해당 링크를 클릭하여 권한 정의를 시작합니다.

   이 설정 페이지가 표시됩니다.

   그림 6. 대상 클라이언트 교환 권한 설정

3. 화면 상단의 이동 경로에서 **Client details(클라이언트 세부 정보)**를 클릭합니다.

4. 이 권한에 대한 정책을 정의합니다.

5. 화면 상단의 이동 경로에서 **Authorization(인증)**을 클릭합니다.

6. 이 권한에 대한 정책을 정의합니다.

7. **Policies(정책)** 탭을 클릭합니다.

8. **Create policy(정책 만들기)** 버튼을 클릭하여 **Client(클라이언트)** 정책을 만듭니다.

   그림 7. 클라이언트 정책 만들기

9. 토큰 교환을 요청하는 인증된 클라이언트인 시작 클라이언트를 입력합니다.

10. 이 정책을 만든 후, 대상 클라이언트의 **token-exchange** 권한으로 돌아가 방금 정의한 클라이언트 정책을 추가합니다.

    그림 8. 클라이언트 정책 적용

이제 클라이언트에 호출 권한이 있습니다. 올바르게 설정하지 않으면 교환을 시도할 때 403 Forbidden 응답을 받게 됩니다.

#### 요청 보내기

클라이언트가 기존 토큰을 다른 클라이언트를 대상으로 하는 토큰으로 교환하는 경우 `audience` 파라미터를 사용합니다. 이 파라미터는 관리자 콘솔에서 구성한 대상 클라이언트의 클라이언트 식별자여야 합니다.

```
curl -X POST \
    -d "client_id=starting-client" \
    -d "client_secret=the client secret" \
    --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
    -d "subject_token=...." \
    --data-urlencode "requested_token_type=urn:ietf:params:oauth:token-type:refresh_token" \
    -d "audience=target-client" \
    http://localhost:8080/realms/myrealm/protocol/openid-connect/token
```

`subject_token` 파라미터는 대상 렐름의 액세스 토큰이어야 합니다. `requested_token_type` 파라미터가 리프레시 토큰 유형인 경우, 응답에는 액세스 토큰, 리프레시 토큰 및 만료 정보가 모두 포함됩니다. 다음은 이 호출에서 반환되는 JSON 응답 예시입니다.

`audience` 파라미터가 설정되지 않은 경우, 파라미터 값은 기본적으로 토큰 교환 요청을 하는 클라이언트로 설정됩니다.

기밀 클라이언트와 달리, 공개 클라이언트는 다른 클라이언트의 토큰을 사용하여 토큰 교환을 수행할 수 없습니다. `subject_token`을 전달하는 경우, 토큰이 발급된 (기밀) 클라이언트가 요청하는 클라이언트와 일치하거나, 다른 클라이언트에 발급된 경우 요청하는 클라이언트가 토큰에 설정된 오디언스 중 하나여야 합니다.

요청 클라이언트와 다른 클라이언트를 대상 `audience`로 명시적으로 설정하는 경우, 요청하는 클라이언트가 교환을 성공적으로 완료할 수 있도록 `audience` 파라미터로 설정된 클라이언트에 대해 `token-exchange` 범위 권한이 구성되어 있는지도 확인해야 합니다.

```
{
   "access_token" : "....",
   "refresh_token" : "....",
   "expires_in" : 3600
}
```

### 내부 토큰에서 외부 토큰으로의 교환

> **참고(NOTE):** 내부 토큰에서 외부 토큰으로의 교환의 경우, 대신 ID 브로커링(Identity Brokering) API를 사용하는 것을 권장합니다. 레거시 토큰 교환 V1은 더 이상 사용되지 않으며 향후 버전에서 제거될 예정입니다.

렐름 토큰을 외부 ID 제공자에서 발급된 외부 토큰으로 교환할 수 있습니다. 이 외부 ID 제공자는 관리자 콘솔의 `Identity Provider` 섹션에서 구성되어 있어야 합니다. 현재 OAuth/OpenID Connect 기반 외부 ID 제공자만 지원되며, 모든 소셜 제공자가 포함됩니다. Keycloak은 외부 제공자에 대한 백채널 교환을 수행하지 않습니다. 따라서 계정이 연결되어 있지 않으면 외부 토큰을 가져올 수 없습니다. 외부 토큰을 얻으려면 다음 조건 중 하나를 충족해야 합니다.

- 사용자가 외부 ID 제공자로 적어도 한 번 로그인한 경우
- 사용자가 사용자 계정 서비스를 통해 외부 ID 제공자와 연결한 경우
- [클라이언트 시작 계정 연결(Client Initiated Account Linking)](https://www.keycloak.org/docs/latest/server_development/) API를 사용하여 외부 ID 제공자를 통해 사용자 계정이 연결된 경우

마지막으로, 외부 ID 제공자가 토큰을 저장하도록 구성되어 있거나 교환하는 내부 토큰과 동일한 사용자 세션에서 위의 작업 중 하나가 수행되어야 합니다.

계정이 연결되어 있지 않으면 교환 응답에 연결을 설정하는 데 사용할 수 있는 링크가 포함됩니다. 이에 대해서는 [요청 보내기](#_internal_external_making_request) 섹션에서 더 자세히 다룹니다.

#### 교환 권한 부여

내부에서 외부로의 토큰 교환 요청은 호출 클라이언트에 외부 ID 제공자와의 토큰 교환 권한을 부여할 때까지 403 Forbidden 응답으로 거부됩니다. 클라이언트에 권한을 부여하려면 ID 제공자 구성 페이지의 **Permissions(권한)** 탭으로 이동합니다.

![그림 9. ID 제공자 권한](https://www.keycloak.org/resources/images/guides/exchange-idp-permission-unset.png)

절차:

1. **Permissions Enabled(권한 활성화)**를 **On**으로 전환합니다.

   그림 10. ID 제공자 권한

   페이지에 **token-exchange** 링크가 표시됩니다.

2. 링크를 클릭하여 권한 정의를 시작합니다.

   이 설정 페이지가 나타납니다.

   그림 11. ID 제공자 교환 권한 설정

3. 화면 상단의 이동 경로에서 **Client details(클라이언트 세부 정보)**를 클릭합니다.

4. **Policies(정책)** 탭을 클릭하여 클라이언트 정책을 만듭니다.

   그림 12. 클라이언트 정책 만들기

5. 토큰 교환을 요청하는 인증된 클라이언트인 시작 클라이언트를 입력합니다.

6. ID 제공자의 **token-exchange** 권한으로 돌아가 방금 정의한 클라이언트 정책을 추가합니다.

   그림 13. 클라이언트 정책 적용

이제 클라이언트에 호출 권한이 있습니다. 올바르게 설정하지 않으면 교환을 시도할 때 403 Forbidden 응답을 받게 됩니다.

#### 요청 보내기 {#_internal_external_making_request}

클라이언트가 기존 내부 토큰을 외부 토큰으로 교환하는 경우 `requested_issuer` 파라미터를 제공합니다. 파라미터는 구성된 ID 제공자의 별칭이어야 합니다.

```
curl -X POST \
    -d "client_id=starting-client" \
    -d "client_secret=the client secret" \
    --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
    -d "subject_token=...." \
    --data-urlencode "requested_token_type=urn:ietf:params:oauth:token-type:access_token" \
    -d "requested_issuer=google" \
    http://localhost:8080/realms/myrealm/protocol/openid-connect/token
```

`subject_token` 파라미터는 대상 렐름의 액세스 토큰이어야 합니다. `requested_token_type` 파라미터는 `urn:ietf:params:oauth:token-type:access_token`이거나 비워두어야 합니다. 현재 다른 요청 토큰 유형은 지원되지 않습니다. 다음은 이 호출에서 반환되는 성공적인 JSON 응답 예시입니다.

```
{
   "access_token" : "....",
   "expires_in" : 3600
   "account-link-url" : "https://...."
}
```

어떤 이유로든 외부 ID 제공자가 연결되어 있지 않은 경우, 다음 JSON 문서와 함께 HTTP 400 응답 코드를 받게 됩니다.

```
{
   "error" : "....",
   "error_description" : "..."
   "account-link-url" : "https://...."
}
```

`error` 클레임은 `token_expired` 또는 `not_linked`입니다. `account-link-url` 클레임은 클라이언트가 [클라이언트 시작 계정 연결(Client Initiated Account Linking)](https://www.keycloak.org/docs/latest/server_development/)을 수행할 수 있도록 제공됩니다. 대부분의 제공자는 브라우저 OAuth 프로토콜을 통한 연결을 요구합니다. `account-link-url`에 `redirect_uri` 쿼리 파라미터를 추가하면 브라우저를 연결 수행을 위해 전달할 수 있습니다.

### 외부 토큰에서 내부 토큰으로의 교환

외부 ID 제공자에서 발급된 외부 토큰을 신뢰하고 내부 토큰으로 교환할 수 있습니다. 이를 사용하면 렐름 간에 브리지하거나, 소셜 제공자의 토큰을 신뢰할 수 있습니다. ID 제공자 브라우저 로그인과 유사하게 작동하며, 존재하지 않는 경우 새 사용자가 렐름으로 가져옵니다.

> **참고(NOTE):** 외부 토큰 교환의 현재 제한 사항은 외부 토큰이 기존 사용자에게 매핑되는 경우, 기존 사용자에게 이미 외부 ID 제공자에 대한 계정 링크가 없으면 교환이 허용되지 않는다는 것입니다.

교환이 완료되면 렐름 내에 사용자 세션이 생성되고, `requested_token_type` 파라미터 값에 따라 액세스 토큰 및/또는 리프레시 토큰을 받게 됩니다. 이 새로운 사용자 세션은 시간이 초과되거나 이 새 액세스 토큰을 전달하여 렐름의 로그아웃 엔드포인트를 호출할 때까지 활성 상태로 유지됩니다.

이러한 유형의 변경에는 관리자 콘솔에 구성된 ID 제공자가 필요합니다.

> **참고(NOTE):** 현재 SAML ID 제공자는 지원되지 않습니다. Twitter 토큰도 교환할 수 없습니다.

> **참고(NOTE):** 레거시 외부에서 내부로의 토큰 교환 대신 표준 토큰 교환 V2와 JWT 인증 그랜트의 조합을 권장합니다. 이 두 가지 지원되는 기능을 사용하여 레거시 토큰 교환을 대체하는 방법에 대한 자세한 내용은 도메인 간 OAuth ID 및 인증 체이닝을 참조하십시오.

#### 교환 권한 부여

외부 토큰 교환을 수행하기 전에, 호출 클라이언트에 교환을 수행할 권한을 부여합니다. 이 권한은 [내부에서 외부로의 권한 부여](#_grant_permission_external_exchange)와 동일한 방법으로 부여됩니다.

요청 클라이언트와 다른 클라이언트를 가리키는 `audience` 파라미터도 제공하는 경우, `audience` 파라미터에 지정된 대상 클라이언트로의 교환 권한도 호출 클라이언트에 부여해야 합니다. 이 방법은 이 섹션의 [앞부분](#_client_to_client_permission)에서 설명했습니다.

#### 요청 보내기

`subject_token_type`은 `urn:ietf:params:oauth:token-type:access_token` 또는 `urn:ietf:params:oauth:token-type:jwt`이어야 합니다. 유형이 `urn:ietf:params:oauth:token-type:access_token`인 경우 `subject_issuer` 파라미터를 지정하고 구성된 ID 제공자의 별칭이어야 합니다. 유형이 `urn:ietf:params:oauth:token-type:jwt`인 경우, 제공자는 JWT 내의 `iss`(발급자) 클레임을 통해 매핑되며, 이는 제공자의 별칭 또는 제공자 구성 내에 등록된 발급자여야 합니다.

검증을 위해, 토큰이 액세스 토큰인 경우 제공자의 사용자 정보 서비스가 호출되어 토큰을 검증합니다. 성공적인 호출은 액세스 토큰이 유효함을 의미합니다. subject token이 JWT이고 제공자에 서명 검증이 활성화된 경우 시도되며, 그렇지 않으면 사용자 정보 서비스를 호출하여 토큰을 검증합니다.

기본적으로 발급된 내부 토큰은 호출 클라이언트를 사용하여 해당 클라이언트에 정의된 프로토콜 매퍼를 사용하여 토큰 내용을 결정합니다. 또는 `audience` 파라미터를 사용하여 다른 대상 클라이언트를 지정할 수 있습니다.

```
curl -X POST \
    -d "client_id=starting-client" \
    -d "client_secret=the client secret" \
    --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
    -d "subject_token=...." \
    -d "subject_issuer=myOidcProvider" \
    --data-urlencode "subject_token_type=urn:ietf:params:oauth:token-type:access_token" \
    -d "audience=target-client" \
    http://localhost:8080/realms/myrealm/protocol/openid-connect/token
```

`requested_token_type` 파라미터가 리프레시 토큰 유형인 경우, 응답에는 액세스 토큰, 리프레시 토큰 및 만료 정보가 모두 포함됩니다. 다음은 이 호출에서 반환되는 JSON 응답 예시입니다.

```
{
   "access_token" : "....",
   "refresh_token" : "....",
   "expires_in" : 3600
}
```

### 가장(Impersonation)

내부 및 외부 토큰 교환의 경우, 클라이언트는 사용자 대신 다른 사용자를 가장하도록 요청할 수 있습니다. 예를 들어, 지원 엔지니어가 문제를 디버그할 수 있도록 사용자를 가장해야 하는 관리자 애플리케이션이 있을 수 있습니다.

> **참고(NOTE):** 여기서 언급된 가장 시나리오는 토큰 교환 사양의 가장 개념과 다릅니다. 사양은 토큰 주체를 다른 주체로 가장하는 것을 지원하지 않습니다. 사양의 의미는 "사용자를 가장하는 것" 대신 "클라이언트를 가장하는 것"을 의미합니다.

#### 교환 권한 부여

subject token이 나타내는 사용자는 다른 사용자를 가장할 수 있는 권한이 있어야 합니다. 이 권한을 활성화하는 방법은 [서버 관리 가이드(Server Administration Guide)](https://www.keycloak.org/docs/latest/server_admin/)를 참조하십시오. 역할 또는 세분화된 관리자 권한을 통해 수행할 수 있습니다.

#### 요청 보내기

다른 챕터에서 설명한 대로 요청을 보내고 추가로 `requested_subject` 파라미터를 지정합니다. 이 파라미터의 값은 사용자 이름 또는 사용자 ID여야 합니다.

```
curl -X POST \
    -d "client_id=starting-client" \
    -d "client_secret=the client secret" \
    --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
    -d "subject_token=...." \
    --data-urlencode "requested_token_type=urn:ietf:params:oauth:token-type:access_token" \
    -d "audience=target-client" \
    -d "requested_subject=wburke" \
    http://localhost:8080/realms/myrealm/protocol/openid-connect/token
```

### 직접 Naked 가장(Direct Naked Impersonation)

`subject_token`을 제공하지 않고 내부 토큰 교환 요청을 할 수 있습니다. 이를 직접 naked 가장이라고 하는데, 해당 클라이언트가 렐름의 모든 사용자를 가장할 수 있으므로 클라이언트에 많은 신뢰를 두기 때문입니다. 교환할 subject token을 얻는 것이 불가능한 애플리케이션을 브리지하기 위해 이것이 필요할 수 있습니다. 예를 들어, LDAP로 직접 로그인을 수행하는 레거시 애플리케이션을 통합하는 경우, 해당 레거시 앱은 사용자 자체를 인증할 수 있지만 토큰을 얻을 수 없습니다.

> **경고(WARNING):** 클라이언트에 대해 직접 naked 가장을 활성화하는 것은 매우 위험합니다. 클라이언트의 자격 증명이 도용되면 해당 클라이언트는 시스템의 모든 사용자를 가장할 수 있습니다.

#### 교환 권한 부여

`audience` 파라미터가 제공된 경우, 호출 클라이언트는 해당 클라이언트와 교환할 권한이 있어야 합니다. 이를 설정하는 방법은 이 챕터의 앞부분에서 설명했습니다.

또한 호출 클라이언트에 사용자를 가장할 수 있는 권한을 부여해야 합니다.

절차:

1. 메뉴에서 **Users(사용자)**를 클릭합니다.

2. **Permissions(권한)** 탭을 클릭합니다.

   그림 14. 사용자 권한

3. **Permissions Enabled(권한 활성화)**를 **On**으로 전환합니다.

   그림 15. ID 제공자 권한

   페이지에 **impersonate(가장)** 링크가 표시됩니다.

4. 해당 링크를 클릭하여 권한 정의를 시작합니다.

   이 설정 페이지가 표시됩니다.

   그림 16. 사용자 가장 권한 설정

5. 화면 상단의 이동 경로에서 **Client details(클라이언트 세부 정보)**를 클릭합니다.

6. 이 권한에 대한 정책을 정의합니다.

7. **Policies(정책)** 탭으로 이동하여 클라이언트 정책을 만듭니다.

   그림 17. 클라이언트 정책 만들기

8. 토큰 교환을 요청하는 인증된 클라이언트인 시작 클라이언트를 입력합니다.

9. 사용자의 **impersonation(가장)** 권한으로 돌아가 방금 정의한 클라이언트 정책을 추가합니다.

   그림 18. 클라이언트 정책 적용

이제 클라이언트에 사용자를 가장할 수 있는 권한이 있습니다. 올바르게 설정하지 않으면 이 유형의 교환을 시도할 때 403 Forbidden 응답을 받게 됩니다.

> **참고(NOTE):** 공개 클라이언트는 직접 naked 가장을 할 수 없습니다.

#### 요청 보내기

요청을 보내려면 `requested_subject` 파라미터를 지정하면 됩니다. 이는 유효한 사용자의 사용자 이름 또는 사용자 ID여야 합니다. 원하는 경우 `audience` 파라미터도 지정할 수 있습니다.

```
curl -X POST \
    -d "client_id=starting-client" \
    -d "client_secret=the client secret" \
    --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
    -d "requested_subject=wburke" \
    http://localhost:8080/realms/myrealm/protocol/openid-connect/token
```

### 서비스 계정으로 권한 모델 확장

클라이언트에 교환 권한을 부여할 때, 각 클라이언트에 대해 수동으로 권한을 활성화할 필요가 없습니다. 클라이언트에 연결된 서비스 계정이 있는 경우, 역할을 사용하여 권한을 그룹화하고 클라이언트의 서비스 계정에 역할을 할당하여 교환 권한을 부여할 수 있습니다. 예를 들어, `naked-exchange` 역할을 정의하고 해당 역할이 있는 서비스 계정은 naked 교환을 수행할 수 있습니다.

### 교환 취약점

토큰 교환을 허용하기 시작하면 알아야 할 것과 주의해야 할 것이 여러 가지 있습니다.

첫 번째는 공개 클라이언트입니다. 공개 클라이언트는 교환을 수행하기 위해 클라이언트 자격 증명이 없거나 필요하지 않습니다. 유효한 토큰을 가진 누구든지 공개 클라이언트를 *가장*하고 해당 공개 클라이언트가 수행할 수 있는 교환을 수행할 수 있습니다. 렐름에서 관리되는 신뢰할 수 없는 클라이언트가 있는 경우, 공개 클라이언트는 권한 모델에서 취약점을 열 수 있습니다. 이것이 직접 naked 교환이 공개 클라이언트를 허용하지 않고 호출 클라이언트가 공개인 경우 오류와 함께 중단되는 이유입니다.

Facebook, Google 등에서 제공하는 소셜 토큰을 렐름 토큰으로 교환할 수 있습니다. 이러한 소셜 웹사이트에서 가짜 계정을 만드는 것이 어렵지 않으므로 교환 토큰이 허용하는 작업에 주의를 기울이십시오. 기본 역할, 그룹 및 ID 제공자 매퍼를 사용하여 외부 소셜 사용자에게 할당되는 속성 및 역할을 제어합니다.

직접 naked 교환은 매우 위험합니다. 호출 클라이언트가 클라이언트 자격 증명을 절대 유출하지 않을 것이라는 많은 신뢰를 두고 있습니다. 해당 자격 증명이 유출되면 도둑은 시스템의 모든 사용자를 가장할 수 있습니다. 이는 기존 토큰이 있는 기밀 클라이언트와 직접 대비됩니다. 액세스 토큰과 클라이언트 자격 증명이라는 두 가지 인증 요소가 있으며 한 명의 사용자만 다루게 됩니다. 따라서 직접 naked 교환은 드물게 사용하십시오.
