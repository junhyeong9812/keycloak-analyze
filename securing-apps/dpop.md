---
source: https://www.keycloak.org/securing-apps/dpop
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# DPoP(Demonstrating Proof-of-Possession)으로 애플리케이션 보안 적용
> 원문 제목(EN): Securing applications with Demonstrating Proof-of-Possession (DPoP)
> 원문: https://www.keycloak.org/securing-apps/dpop

표준 OAuth 2.0 액세스 토큰은 일반적으로 **Bearer** 토큰입니다. 토큰을 소지한 어떤 주체든 정당한 클라이언트 여부에 관계없이 보호된 리소스에 접근할 수 있습니다. Bearer 토큰이 유출되면(예: 서버 로그, 네트워크 도청, 브라우저 저장소 등을 통해) 재전송 공격(replay attack)으로 알려진 무단 재사용에 취약해집니다.

[RFC 9449](https://datatracker.ietf.org/doc/html/rfc9449)에 정의된 **OAuth 2.0 DPoP(Demonstrating Proof-of-Possession)**는 토큰을 **발신자 구속(Sender-Constrained)** 방식으로 만들어 이 위험을 완화합니다.

DPoP는 액세스 토큰과 리프레시 토큰을 클라이언트가 생성한 공개/개인 키 쌍에 바인딩합니다. 리소스에 접근할 때, 클라이언트는 토큰에 대응하는 개인 키를 보유하고 있음을 증명해야 합니다. 따라서 공격자가 DPoP 바인딩된 액세스 토큰을 탈취하더라도 클라이언트의 개인 키 없이는 사용할 수 없습니다.

이 가이드는 DPoP의 동작 원리와 Keycloak에서 DPoP를 사용하는 방법을 설명합니다.

## DPoP를 사용해야 할 때

DPoP는 우수한 보안을 제공하지만, 클라이언트 구현에 복잡성을 추가합니다. 토큰 유출 위험이 높거나 보안 규정 준수가 엄격한 환경에서 사용하는 것이 가장 적합합니다.

일반적인 사용 사례는 다음과 같습니다:

- **공개 클라이언트(Public clients)**: 클라이언트 시크릿을 안전하게 보관할 수 없는 단일 페이지 애플리케이션(SPA) 또는 네이티브 모바일 앱.
- **브라우저 기반 애플리케이션(Browser-based applications)**: XSS, 브라우저 저장소, 또는 악성 확장 프로그램을 통해 토큰이 노출될 수 있는 환경.
- **고보안 환경(High-security environments)**: 토큰 재전송 방지가 엄격한 규정 준수 요건인 환경(예: Financial Grade API).
- **서비스 체이닝 방지(Avoid chaining of services)**: Keycloak으로 인증한 애플리케이션이 액세스 토큰으로 REST 서비스 service1을 호출하는 경우. service1은 액세스 토큰을 소비할 수 있어야 하지만, 원래 애플리케이션을 대신하여 다른 서비스를 추가로 호출하는 데 그 토큰을 사용할 수는 없어야 합니다.

## DPoP 개념

DPoP의 핵심은 비대칭 암호화(asymmetric cryptography)를 사용하여 보안 모델을 "Bearer"(토큰을 가진 자는 접근 가능)에서 "발신자 구속(Sender-Constrained)"(토큰의 정당한 소유자만 접근 가능)으로 변경하는 것입니다.

이 메커니즘은 두 가지 기본 단계에 의존합니다:

- **키 바인딩(Key Binding):** 클라이언트가 액세스 토큰을 받기 위해 인증할 때, 공개/개인 키 쌍을 생성하고 공개 키를 Keycloak에 전달합니다. Keycloak은 이 공개 키의 암호화 지문(thumbprint)을 계산하여 발급된 액세스 토큰에 직접 삽입합니다. 이제 토큰은 수학적으로 해당 특정 키 쌍에 바인딩됩니다.
- **소유 증명(Proof of Possession):** 클라이언트가 보호된 리소스에 접근하기 위해 토큰을 사용할 때마다, 개인 키를 사용하여 요청에 암호화 서명을 해야 합니다. 리소스 서버(Resource Server)는 이 서명을 액세스 토큰에 내장된 지문과 비교합니다. 서명이 유효하면, 요청자가 개인 키를 보유하고 있으며 따라서 토큰의 정당한 소유자임이 증명됩니다.

## DPoP 증명(DPoP Proof)

위에서 설명한 **소유 증명** 메커니즘을 기술적으로 구현하기 위해 DPoP는 **DPoP 증명(DPoP proof)**을 도입합니다. 이는 클라이언트가 생성하고 서명한 JWT로, `DPoP` HTTP 헤더에 전송됩니다. 모든 HTTP 요청마다 클라이언트는 새로운 고유한 JWT DPoP 증명을 생성해야 합니다.

이 증명은 두 가지 목적을 수행합니다: 공개 키의 소유권을 증명하고, 재전송 공격을 방지하기 위해 요청을 특정 URL 및 HTTP 메서드에 바인딩합니다.

### DPoP 증명 헤더

DPoP 증명 JWT의 **헤더(Header)**에는 공개 키 자체가 포함되어야 합니다.

- `typ`: `dpop+jwt`이어야 합니다.
- `alg`: 비대칭 디지털 서명 알고리즘(예: `ES256`, `RS256`).
- `jwk`: JSON Web Key (JWK) 형식으로 된 클라이언트가 선택한 공개 키.

```json
{
  "typ": "dpop+jwt",
  "alg": "ES256",
  "jwk": {
    "kty": "EC",
    "crv": "P-256",
    "x": "f83OJ3D2xF4...",
    "y": "x_FEzRu9Yq8..."
  }
}
```
*DPoP 증명 헤더 예시*

### DPoP 증명 바디

**바디(Body)**는 재전송 공격을 방지하기 위해 증명을 특정 HTTP 요청에 바인딩합니다.

- `jti`: 증명의 고유 식별자.
- `htm`: HTTP 메서드(예: `POST`, `GET`).
- `htu`: 쿼리 및 프래그먼트 부분을 제외한 HTTP 대상 URI.
- `iat`: 생성 타임스탬프.
- `ath`: **액세스 토큰 해시(Access Token Hash)**. 리소스에 접근할 때 필수입니다. 액세스 토큰의 base64url 인코딩된 SHA-256 해시입니다.
- `nonce`: 서버가 `DPoP-Nonce` 헤더를 통해 명시적으로 요청한 경우에만 포함됩니다.

```json
{
  "jti": "BwC3ESc6acc2lTc",
  "htm": "POST",
  "htu": "https://keycloak.org/realms/test/protocol/openid-connect/token",
  "iat": 1562262616
}
```
*DPoP 증명 바디 예시*

## DPoP 흐름

DPoP를 구현하면 클라이언트 애플리케이션과 Keycloak 간의 상호작용이 변경됩니다. 다음 섹션과 다이어그램은 DPoP 바인딩 세션의 전체 생명주기를 설명합니다.

![DPoP 흐름](https://www.keycloak.org/resources/images/guides/dpop-flow.dio.svg)
*그림 1. DPoP 흐름*

### 1. 토큰 바인딩(Token Binding)

클라이언트가 Keycloak에 토큰 요청을 보낼 때, 먼저 키 쌍을 생성해야 합니다. 개인 키는 안전하게 보관하고, DPoP 증명을 생성하여 토큰 요청 시 DPoP 증명 JWT 헤더에 공개 키를 담아 전송합니다.

Keycloak은 증명을 검증하고 액세스 토큰을 발급합니다. Keycloak은 증명에서 공개 키를 추출하고, "지문(thumbprint)"(JWK의 base64url 인코딩된 SHA-256 해시)을 계산하여 `cnf`(confirmation) 클레임으로 액세스 토큰에 직접 삽입합니다.

```http
POST /realms/myrealm/protocol/openid-connect/token HTTP/1.1
DPoP: <DPoP-Proof-JWT>
...
```

결과로 발급된 JWT 액세스 토큰에는 클라이언트 키의 SHA-256 지문이 포함됩니다:

```json
{
  "iss": "https://keycloak.org/realms/test",
  "token_type": "DPoP",
  "cnf": {
    "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I"
  }
}
```

### 2. 리소스 접근(Resource Access)

클라이언트가 보호된 API를 호출할 때, 두 가지를 전송해야 합니다: 액세스 토큰(`Authorization` 헤더)과 **새로운** DPoP 증명(`DPoP` 헤더).

리소스 서버는 표준 Bearer 검증에서는 수행하지 않는 확인을 수행합니다: DPoP 증명 내의 키와 액세스 토큰 내의 지문을 비교합니다. 일치하지 않거나 증명이 없으면 접근이 거부됩니다.

```http
GET /protected-resource HTTP/1.1
Authorization: DPoP <The-Access-Token>
DPoP: <New-DPoP-Proof>
```

> **참고(NOTE):** DPoP 바인딩 토큰을 사용할 때 Authorization 스킴은 Bearer가 아닌 DPoP임에 주의하세요.

### 논스 메커니즘(The Nonce Mechanism)

재전송 공격에 대한 더 엄격한 보호를 제공하기 위해 DPoP는 **논스(nonce)**를 사용하는 챌린지-응답(challenge-response) 메커니즘을 지원합니다.

리소스 서버가 논스를 요구하거나(또는 제공된 논스가 너무 오래된 경우) 요청을 `401 Unauthorized` 상태로 거부하고 새 값이 포함된 `DPoP-Nonce` HTTP 헤더를 포함시킵니다. 클라이언트는 이 값을 `nonce` 클레임에 포함한 새 DPoP 증명을 생성하고 요청을 재시도해야 합니다. 이렇게 하면 공격자가 캡처한 증명을 효과적으로 재전송할 수 없습니다. 서버가 사용 후 또는 짧은 타임아웃 후 기반 논스를 무효화하기 때문입니다.

## Keycloak 구성

클라이언트가 DPoP를 사용하도록 강제하려면 관리 콘솔(Admin Console)에서 클라이언트를 구성해야 합니다.

클라이언트의 **설정(Settings)** 섹션에서 **기능 구성(Capability config)**으로 이동하여 **DPoP 바인딩 토큰 필수(Require DPoP bound tokens)** 스위치를 찾으세요.

- **활성화된 경우**: 클라이언트는 유효한 DPoP 증명을 **반드시** 전송해야 합니다. 모든 토큰 요청에는 유효한 DPoP 증명이 포함되어야 합니다. 클라이언트가 유효한 DPoP 증명 없이 토큰 요청을 보내면 요청이 실패합니다.
- **비활성화된 경우**: 클라이언트는 DPoP 증명을 보낼 **수도 있습니다**. 클라이언트가 증명을 보내면 Keycloak이 토큰을 바인딩합니다. 그렇지 않으면 표준 Bearer 토큰을 발급합니다.

이 Keycloak 스위치는 DPoP 사양에서 정의한 `dpop_bound_access_tokens` 클라이언트 등록 메타데이터에 매핑됩니다.

### 리프레시 토큰 처리(Handling Refresh Tokens)

리프레시 토큰의 동작은 클라이언트 유형에 따라 약간 다릅니다:

- **공개 클라이언트(Public Clients)**: 이러한 클라이언트는 시크릿을 안전하게 보관할 수 없으므로 DPoP가 중요합니다. 액세스 토큰과 리프레시 토큰 모두 키에 바인딩됩니다. 클라이언트는 리프레시 요청에도 동일한 개인 키로 서명된 DPoP 증명을 전송해야 합니다.
- **기밀 클라이언트(Confidential Clients)**: 이러한 클라이언트는 클라이언트 ID와 시크릿 등으로 이미 인증됩니다. 따라서 Keycloak은 클라이언트 자격 증명을 통해 리프레시 토큰을 보호하는 것에 의존하며, 액세스 토큰만 DPoP 키에 바인딩합니다.

### 기타 Keycloak 엔드포인트(Other Keycloak Endpoints)

Keycloak이 리소스 서버 역할을 할 때, DPoP 바인딩 토큰이 사용되는 경우 다음 엔드포인트에서 DPoP 검사를 엄격히 적용합니다:

- **UserInfo 엔드포인트(UserInfo Endpoint):** 액세스 토큰과 일치하는 유효한 DPoP 증명이 필요합니다.
- **로그아웃 엔드포인트(Logout Endpoint):** 공개 클라이언트의 경우 로그아웃 요청(리프레시 토큰 사용)에 DPoP 증명이 필요합니다.
- **Admin 및 Account API(Admin & Account APIs):** DPoP 토큰을 사용하여 Keycloak의 내부 REST API에 대한 모든 요청에는 유효한 증명이 포함되어야 합니다.

### 클라이언트 정책(Client Policies)

세밀한 제어를 위해 클라이언트 정책(Client Policies) 내에서 **dpop-bind-enforcer** 실행자(executor)를 사용할 수 있습니다. 이는 고급 시나리오에 유용합니다:

- **자동 구성(Auto-Configuration):** 새로 등록된 모든 클라이언트에 대해 DPoP 요건을 자동으로 활성화합니다.
- **리프레시 토큰만 적용(Refresh Token Only):** 액세스 토큰은 표준 Bearer 토큰으로 유지하면서 리프레시 토큰에 대해서만 DPoP 바인딩을 적용합니다. 이는 DPoP를 지원하지 않는 레거시 리소스 서버와의 호환성을 유지하면서 공개 클라이언트의 보안을 강화합니다.
- **엄격한 OIDC 적용(Strict OIDC Enforcement):** 초기 인가 코드(Authorization Code) 흐름 중에 클라이언트가 `dpop_jkt` 파라미터를 전송하도록 요구하여 전체 흐름을 바인딩합니다.

## 표준 토큰 교환과 DPoP(DPoP with Standard Token Exchange)

- 표준 토큰 교환(Standard Token Exchange)은 `subject_token` 파라미터로 DPoP 바인딩 토큰(RFC 7800에 정의된)을 지원하지 않습니다. Bearer 액세스 토큰만 교환할 수 있습니다. DPoP 바인딩 토큰을 subject 토큰으로 사용하려고 하면 `invalid_request` 오류와 함께 요청이 거부됩니다.
- DPoP 바인딩 토큰은 `subject_token`으로 토큰 교환에 사용할 수 없지만, **출력(output)**으로 DPoP 바인딩 토큰을 받을 수는 있습니다.

### DPoP와 함께 토큰 교환을 사용해야 할 때(When to Use Token Exchange with DPoP)

다음과 같은 경우 DPoP와 함께 토큰 교환이 유용합니다:

- 보안 강화를 위해 Bearer 토큰을 DPoP 바인딩 토큰으로 업그레이드해야 하는 경우
- DPoP 바인딩을 추가하면서 동시에 범위를 축소하거나 대상(audience)을 변경하려는 경우
- 백엔드 서비스에서 DPoP를 요구하지만 원래 토큰이 Bearer로 발급된 경우
