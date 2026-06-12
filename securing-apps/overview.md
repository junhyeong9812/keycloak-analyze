---
source: https://www.keycloak.org/securing-apps/overview
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# 애플리케이션 및 서비스 보안 계획
> 원문 제목(EN): Planning for securing applications and services
> 원문: https://www.keycloak.org/securing-apps/overview

Keycloak은 OAuth2, OpenID Connect, SAML을 준수하는 서버로서, 이들 프로토콜 중 하나를 지원하는 기술 스택을 사용하는 한 모든 애플리케이션과 서비스를 보호할 수 있습니다. Keycloak이 지원하는 보안 프로토콜에 대한 자세한 내용은 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/#sso-protocols)를 참조하십시오.

이러한 프로토콜들에 대한 지원은 대부분 사용 중인 프로그래밍 언어, 프레임워크, 또는 역방향 프록시(reverse proxy)에서 이미 제공되고 있습니다. 애플리케이션 생태계에서 이미 사용 가능한 지원을 활용하는 것은 애플리케이션이 보안 표준 및 모범 사례를 완전히 준수하도록 하는 핵심 방법이며, 특정 벤더에 종속(vendor lock-in)되는 것을 방지합니다.

일부 프로그래밍 언어의 경우, Keycloak은 특정 보안 프로토콜의 지원 부족을 보완하거나 서버와의 더욱 풍부하고 긴밀한 통합을 제공하기 위해 라이브러리를 제공합니다. 이러한 라이브러리는 **Keycloak 클라이언트 어댑터(Keycloak Client Adapters)**라고 불리며, 애플리케이션 생태계에서 사용 가능한 것을 사용할 수 없는 경우에 최후의 수단으로 사용해야 합니다.

## 애플리케이션 및 서비스 보안을 위한 기본 단계

다음은 Keycloak에서 애플리케이션 또는 서비스를 보호하기 위한 기본 단계입니다.

1. 다음 옵션 중 하나를 사용하여 렐름(realm)에 클라이언트를 등록합니다:
   - Keycloak 관리 콘솔(Admin Console)
   - 클라이언트 등록 서비스(client registration service)
   - CLI

2. 다음 옵션 중 하나를 사용하여 애플리케이션에서 OpenID Connect 또는 SAML 프로토콜을 활성화합니다:
   - 애플리케이션 생태계에서 기존 OpenID Connect 및 SAML 지원 활용
   - Keycloak 어댑터 사용

이 가이드에서는 이러한 단계에 대한 자세한 지침을 제공합니다. 관리 콘솔을 통해 Keycloak에 클라이언트를 등록하는 방법에 대한 자세한 내용은 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/)에서 확인할 수 있습니다.

## 시작하기

[Keycloak 빠른 시작 저장소(Keycloak Quickstarts Repository)](https://github.com/keycloak/keycloak-quickstarts)는 다양한 프로그래밍 언어와 프레임워크를 사용하여 애플리케이션과 서비스를 보호하는 방법에 대한 예제를 제공합니다. 해당 문서와 코드베이스를 살펴보면 Keycloak으로 애플리케이션과 서비스를 보호하는 데 필요한 최소한의 변경 사항을 이해할 수 있습니다.

또한, OpenID Connect 및 SAML 프로토콜 모두에 대해 신뢰할 수 있고 잘 알려진 클라이언트 사이드 구현에 대한 권장 사항은 다음 섹션을 참조하십시오.

### OpenID Connect

#### Java

- [Wildfly Elytron OIDC](https://github.com/keycloak/keycloak-quickstarts/tree/main/jakarta/servlet-authz-client)
- [Spring Boot](https://github.com/keycloak/keycloak-quickstarts/tree/main/spring/rest-authz-resource-server)

#### JavaScript (클라이언트 사이드)

- [Keycloak JS adapter](https://www.keycloak.org/securing-apps/javascript-adapter)

#### Node.js (서버 사이드)

- [Keycloak Node.js adapter](https://www.keycloak.org/securing-apps/nodejs-adapter)

#### C#

- [OWIN](https://github.com/dylanplecki/KeycloakOwinAuthentication)

#### Python

- [oidc](https://pypi.org/project/oic/)

#### Android

- [AppAuth](https://github.com/openid/AppAuth-Android)

#### iOS

- [AppAuth](https://github.com/openid/AppAuth-iOS)

#### Apache HTTP Server

- [mod_auth_openidc](https://github.com/OpenIDC/mod_auth_openidc)

### SAML

#### Java

- [Keycloak SAML Galleon feature pack for WildFly and EAP](https://www.keycloak.org/securing-apps/saml-galleon-layers)

#### Apache HTTP Server

- [mod_auth_mellon Apache 모듈 설정](https://www.keycloak.org/securing-apps/mod-auth-mellon)

## 용어

이 가이드에서 사용되는 용어는 다음과 같습니다:

- `클라이언트(Clients)`는 사용자를 인증하고 토큰을 얻기 위해 Keycloak과 상호작용하는 엔티티입니다. 대부분의 경우 클라이언트는 사용자를 대신하여 동작하는 애플리케이션 및 서비스로, 사용자에게 싱글 사인온(single sign-on) 경험을 제공하고 서버가 발급한 토큰을 사용하여 다른 서비스에 접근합니다. 클라이언트는 토큰을 획득하고 다른 서비스에 접근하기 위해 자체 명의로만 동작하는 엔티티일 수도 있습니다.

- `애플리케이션(Applications)`은 각 프로토콜별 특정 플랫폼에서 작동하는 광범위한 애플리케이션들을 포함합니다.

- `클라이언트 어댑터(Client adapters)`는 Keycloak을 사용하여 애플리케이션과 서비스를 쉽게 보호할 수 있게 해주는 라이브러리입니다. 이들은 기반 플랫폼 및 프레임워크와의 긴밀한 통합을 제공합니다.

- `클라이언트 생성(Creating a client)`과 `클라이언트 등록(registering a client)`은 동일한 동작입니다. `클라이언트 생성(Creating a Client)`은 관리 콘솔을 사용하여 클라이언트를 생성하는 경우에 사용되는 용어입니다. `클라이언트 등록(Registering a client)`은 Keycloak 클라이언트 등록 서비스(Keycloak Client Registration Service)를 사용하여 클라이언트를 등록하는 경우에 사용되는 용어입니다.

- `서비스 계정(A service account)`은 자체 명의로 토큰을 획득할 수 있는 클라이언트의 유형입니다.
