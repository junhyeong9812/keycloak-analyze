---
source: https://www.keycloak.org/server/features
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 기능 활성화 및 비활성화
> 원문 제목(EN): Enabling and disabling features
> 원문: https://www.keycloak.org/server/features

Keycloak은 일부 기능을 피처(feature) 단위로 패키징하고 있으며, 기술 미리 보기(Technology Preview) 및 사용 중단(deprecated) 기능 등 기본적으로 비활성화된 기능들도 포함하고 있습니다. 그 외 기능들은 기본적으로 활성화되어 있지만, Keycloak 사용에 적합하지 않은 경우 비활성화할 수 있습니다.

## 기능 활성화

일부 지원 기능과 모든 미리 보기 기능은 기본적으로 비활성화되어 있습니다.
기능은 단일 옵션을 통해 활성화하거나 활성화할 기능 목록에 포함시킬 수 있습니다.

### 단일 옵션

특정 기능 `<name>`을 다음과 같이 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] build --feature-<name>=enabled|disabled|vX
```

가능한 값은 `enabled`, `disabled`, 또는 활성화할 기능의 특정 버전입니다.
예를 들어, `token-exchange`를 활성화하려면 다음 명령을 입력합니다:

```bash
bin/kc.[sh|bat] build --feature-token-exchange=enabled
```

단일 옵션 방식은 긴 기능 목록을 업데이트하기가 번거롭거나, 사전 빌드된 이미지에서 전체 목록을 덮어쓰지 않고 특정 기능만 수정하고자 할 때 유용합니다.

### 활성화할 기능 목록

```bash
bin/kc.[sh|bat] build --features="<name>[,<name>]"
```

예를 들어, `docker`와 `token-exchange`를 활성화하려면 다음 명령을 입력합니다:

```bash
bin/kc.[sh|bat] build --features="docker,token-exchange"
```

모든 미리 보기 기능을 활성화하려면 다음 명령을 입력합니다:

```bash
bin/kc.[sh|bat] build --features="preview"
```

### 버전 관리(Versioning)

활성화된 기능은 버전이 지정되거나 버전이 없을 수 있습니다. `feature:v1`처럼 버전이 지정된 기능 이름을 사용하면, 해당 기능 버전이 런타임에 여전히 존재하는 한 정확히 그 버전이 활성화됩니다. `feature`처럼 버전 없는 이름을 사용하면, 릴리스마다 다음 우선순위에 따라 지원되는 특정 기능 버전이 선택될 수 있습니다:

1. 가장 높은 기본 지원 버전
2. 가장 높은 비기본 지원 버전
3. 가장 높은 사용 중단 버전
4. 가장 높은 미리 보기 버전
5. 가장 높은 실험적 버전

## 기능 비활성화

기본적으로 활성화된 기능을 비활성화하려면 단일 옵션 또는 비활성화할 기능 목록을 사용할 수 있습니다.
기능이 비활성화되면 해당 기능의 모든 버전이 비활성화됩니다.

### 단일 옵션

특정 기능 `<name>`을 다음과 같이 비활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] build --feature-<name>=disabled
```

예를 들어, `dpop`와 `recovery-codes`를 비활성화하려면 다음 명령을 입력합니다:

```bash
bin/kc.[sh|bat] build --feature-dpop=disabled --feature-recovery-codes=disabled
```

단일 옵션 방식은 긴 기능 목록을 업데이트하기가 번거롭거나, 사전 빌드된 이미지에서 전체 목록을 덮어쓰지 않고 특정 기능만 수정하고자 할 때 유용합니다.

### 비활성화할 기능 목록

```bash
bin/kc.[sh|bat] build --features-disabled="<name>[,<name>]"
```

예를 들어, `impersonation`을 비활성화하려면 다음 명령을 입력합니다:

```bash
bin/kc.[sh|bat] build --features-disabled="impersonation"
```

`features-disabled` 목록과 `features` 목록에 동시에 같은 기능을 포함하는 것은 허용되지 않습니다.

## 지원 기능

다음 목록은 기본적으로 활성화되어 있으며 필요하지 않은 경우 비활성화할 수 있는 지원 기능들을 포함합니다.

| 기능 | 설명 |
|------|------|
| `account-api:v1` | 계정 관리 REST API |
| `account:v3` | 계정 콘솔(Account Console) 버전 3 |
| `admin-api:v1` | 관리자 API |
| `admin-fine-grained-authz:v2` | 세분화된 관리자 권한(Fine-Grained Admin Permissions) 버전 2 |
| `admin:v2` | 새 관리자 콘솔(Admin Console) |
| `authorization:v1` | 권한 부여 서비스(Authorization Service) |
| `ciba:v1` | OpenID Connect 클라이언트 개시 백채널 인증(Client Initiated Backchannel Authentication, CIBA) |
| `client-auth-federated:v1` | ID 공급자(identity provider)가 발행한 어설션(assertion)을 기반으로 클라이언트를 인증 |
| `client-policies:v1` | 클라이언트 구성 정책(Client configuration policies) |
| `device-flow:v1` | OAuth 2.0 장치 권한 부여 그랜트(Device Authorization Grant) |
| `dpop:v1` | OAuth 2.0 애플리케이션 계층에서의 소유 증명(Demonstrating Proof-of-Possession, DPoP) |
| `hostname:v2` | 호스트명 옵션(Hostname Options) V2 |
| `identity-brokering-api:v1` | ID 브로커링 API(Identity Brokering API) V1 |
| `impersonation:v1` | 관리자가 사용자를 가장(impersonate)할 수 있는 기능 |
| `jwt-authorization-grant:v1` | OAuth 2.0 권한 부여 그랜트를 위한 JWT 프로파일(JWT Profile for OAuth 2.0 Authorization Grant) |
| `kerberos:v1` | Kerberos |
| `kubernetes-service-accounts:v1` | Kubernetes 서비스 계정(service accounts) 신뢰 관계 제공자 |
| `log-mdc:v1` | 로그에 MDC(Mapped Diagnostic Context) 정보 포함 |
| `login:v2` | 새 로그인 테마(Login Theme) |
| `opentelemetry:v1` | OpenTelemetry 지원 |
| `organization:v1` | 렐름(realm) 내 조직(Organization) 지원 |
| `par:v1` | OAuth 2.0 사전 권한 부여 요청(Pushed Authorization Requests, PAR) |
| `passkeys:v1` | 패스키(Passkeys) |
| `persistent-user-sessions:v1` | 재시작 및 업그레이드 시에도 유지되는 온라인 사용자 세션 |
| `recovery-codes:v1` | 복구 코드(Recovery codes) |
| `rolling-updates:v2` | 패치 릴리스를 위한 롤링 업데이트(Rolling Updates) |
| `step-up-authentication:v1` | 단계별 인증(Step-up Authentication) |
| `token-exchange-standard:v2` | 표준 토큰 교환(Standard Token Exchange) 버전 2 |
| `update-email:v1` | 이메일 업데이트 액션(Update Email Action) |
| `user-event-metrics:v1` | 사용자 이벤트 기반 메트릭(metrics) 수집 |
| `web-authn:v1` | W3C 웹 인증(Web Authentication, WebAuthn) |
| `workflows:v1` | 워크플로우(Workflows) |

### 기본적으로 비활성화된 기능

다음 목록은 기본적으로 비활성화되어 있으며 필요한 경우 활성화할 수 있는 지원 기능들을 포함합니다.

| 기능 | 설명 |
|------|------|
| `docker:v1` | Docker 레지스트리 프로토콜(Docker Registry protocol) |
| `fips:v1` | FIPS 140-2 모드 |
| `multi-site:v1` | 멀티 사이트(Multi-site) 지원 |

## 미리 보기 기능(Preview features)

미리 보기 기능은 기본적으로 비활성화되어 있으며 프로덕션 환경에서의 사용은 권장하지 않습니다.
이러한 기능은 향후 릴리스에서 변경되거나 제거될 수 있습니다.

| 기능 | 설명 |
|------|------|
| `client-secret-rotation:v1` | 클라이언트 시크릿 순환(Client Secret Rotation) |
| `http-optimized-serializers:v1` | HTTP 계층 성능 향상을 위한 최적화된 JSON 직렬화기(serializers) |
| `identity-brokering-api:v2` | ID 브로커링 API(Identity Brokering API) V2 |
| `opentelemetry-logs:v1` | OpenTelemetry 로그 지원 |
| `scripts:v1` | JavaScript를 사용한 사용자 정의 인증기(authenticator) 작성 |
| `spiffe:v1` | SPIFFE 신뢰 관계 제공자 |
| `step-up-authentication-saml:v1` | SAML용 단계별 인증(Step-up Authentication Saml) |
| `token-exchange:v1` | 토큰 교환 서비스(Token Exchange Service) |

## 사용 중단 기능(Deprecated features)

다음 목록은 향후 릴리스에서 제거될 사용 중단 기능들을 포함합니다. 이러한 기능들은 기본적으로 비활성화되어 있습니다.

| 기능 | 설명 |
|------|------|
| `admin-fine-grained-authz:v1` | 세분화된 관리자 권한(Fine-Grained Admin Permissions) |
| `instagram-broker:v1` | Instagram ID 브로커(Instagram Identity Broker) |
| `login:v1` | 레거시 로그인 테마(Legacy Login Theme) |
| `logout-all-sessions:v1` | 모든 세션 로그아웃 시 일반 세션만 로그아웃 |
| `passkeys-conditional-ui-authenticator:v1` | 패스키 조건부 UI 인증기(Passkeys conditional UI authenticator) |
| `rolling-updates:v1` | 롤링 업데이트(Rolling Updates) |

## 관련 옵션

| | 타입 또는 값 | 기본값 |
|---|---|---|
| **`feature-<name>`** *(빌드 옵션)* <br><br> 특정 기능 `<feature>`을 활성화/비활성화합니다. <br><br> `features` 및 `features-disabled` 옵션보다 우선합니다. 가능한 값은 `enabled`, `disabled`, 또는 활성화할 특정 버전(소문자, 예: `v2`)입니다. <br><br> **CLI:** `--feature-<name>` <br> **Env:** `KC_FEATURE_<NAME>` | *String* | |
| **`features`** *(빌드 옵션)* <br><br> 하나 이상의 기능 집합을 활성화합니다. <br><br> **CLI:** `--features` <br> **Env:** `KC_FEATURES` | `account-api[:v1]`, `account[:v3]`, `admin-api[:v1]`, `admin-fine-grained-authz[:v1,v2]`, `admin[:v2]`, `authorization[:v1]`, `ciba[:v1]`, `cimd[:v1]`, `client-admin-api[:v2]`, `client-auth-federated[:v1]`, `client-policies[:v1]`, `client-secret-rotation[:v1]`, `client-types[:v1]`, `clusterless[:v1]`, `db-tidb[:v1]`, `declarative-ui[:v1]`, `device-flow[:v1]`, `docker[:v1]`, `dpop[:v1]`, `dynamic-scopes[:v1]`, `fips[:v1]`, `hostname[:v2]`, `http-optimized-serializers[:v1]`, `identity-brokering-api[:v1,v2]`, `impersonation[:v1]`, `instagram-broker[:v1]`, `ipa-tuura-federation[:v1]`, `jwt-authorization-grant[:v1]`, `kerberos[:v1]`, `kubernetes-service-accounts[:v1]`, `log-mdc[:v1]`, `login[:v2,v1]`, `logout-all-sessions[:v1]`, `multi-site[:v1]`, `oid4vc-vci-preauth-code[:v1]`, `oid4vc-vci[:v1]`, `openapi[:v1]`, `opentelemetry-logs[:v1]`, `opentelemetry-metrics[:v1]`, `opentelemetry[:v1]`, `organization[:v1]`, `par[:v1]`, `passkeys-conditional-ui-authenticator[:v1]`, `passkeys[:v1]`, `persistent-user-sessions[:v1]`, `preview`, `quick-theme[:v1]`, `recovery-codes[:v1]`, `resource-indicators[:v1]`, `rolling-updates[:v1,v2]`, `scim-api[:v1]`, `scripts[:v1]`, `spiffe[:v1]`, `step-up-authentication-saml[:v1]`, `step-up-authentication[:v1]`, `token-exchange-external-internal[:v2]`, `token-exchange-standard[:v2]`, `token-exchange[:v1]`, `transient-users[:v1]`, `update-email[:v1]`, `user-event-metrics[:v1]`, `web-authn[:v1]`, `workflows[:v1]` | |
| **`features-disabled`** *(빌드 옵션)* <br><br> 하나 이상의 기능 집합을 비활성화합니다. <br><br> **CLI:** `--features-disabled` <br> **Env:** `KC_FEATURES_DISABLED` | `account`, `account-api`, `admin`, `admin-api`, `admin-fine-grained-authz`, `authorization`, `ciba`, `cimd`, `client-admin-api`, `client-auth-federated`, `client-policies`, `client-secret-rotation`, `client-types`, `clusterless`, `db-tidb`, `declarative-ui`, `device-flow`, `docker`, `dpop`, `dynamic-scopes`, `fips`, `http-optimized-serializers`, `identity-brokering-api`, `impersonation`, `instagram-broker`, `ipa-tuura-federation`, `jwt-authorization-grant`, `kerberos`, `kubernetes-service-accounts`, `log-mdc`, `login`, `logout-all-sessions`, `multi-site`, `oid4vc-vci`, `oid4vc-vci-preauth-code`, `openapi`, `opentelemetry`, `opentelemetry-logs`, `opentelemetry-metrics`, `organization`, `par`, `passkeys`, `passkeys-conditional-ui-authenticator`, `persistent-user-sessions`, `preview`, `quick-theme`, `recovery-codes`, `resource-indicators`, `scim-api`, `scripts`, `spiffe`, `step-up-authentication`, `step-up-authentication-saml`, `token-exchange`, `token-exchange-external-internal`, `token-exchange-standard`, `transient-users`, `update-email`, `user-event-metrics`, `web-authn`, `workflows` | |
