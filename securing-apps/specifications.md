---
source: https://www.keycloak.org/securing-apps/specifications
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# 구현된 명세(Specifications)
> 원문 제목(EN): Specifications implemented
> 원문: https://www.keycloak.org/securing-apps/specifications

Keycloak이 현재 구현하는 명세(specification) 및 표준(standard)의 목록을 소개합니다. 표준은 여러 섹션으로 구분되며, 각 섹션에는 다음 네 개의 열로 구성된 표가 제시됩니다:

- **명세(Specification)**: Keycloak이 구현하는 표준 또는 명세.
- **상태(Status)**: Keycloak 내 구현의 현재 상태(지원됨, 미리보기, 실험적 등). 자세한 내용은 [기능 활성화 및 비활성화](https://www.keycloak.org/server/features)를 참조하십시오.
- **적합성(Conformity)**: 구현의 적합성 보증.
  - **인증됨 (버전)(Certified (version))**: 해당 명세가 Keycloak이 주기적으로 실행하며 각 신규 버전마다 검증하는 적합성 테스트를 제공합니다. 괄호 안의 버전은 해당 기관이 인증한 Keycloak의 마지막 버전입니다.
  - **통과됨(Passed)**: 기관이 제공하는 적합성 테스트를 Keycloak이 통과하지만, 아직 버전 인증은 받지 않은 상태입니다.
  - **부분적(Partial)**: 적합성 테스트가 존재하나 Keycloak이 아직 완전히 통과하지 못한 상태입니다.
  - 이 열이 비어 있으면, 해당 명세에 대해 Keycloak이 외부 적합성 테스트를 통과하지 않음을 의미합니다. 공통 프로젝트 통합 테스트만 실행됩니다. 기관이 적합성 테스트 스위트를 제공하지 않거나, Keycloak이 해당 테스트 통과에 관심이 없을 수 있습니다.
- **비고(Comments)**: 구현 세부 사항이나 상태에 대한 설명을 포함할 수 있는 일반 열. 예를 들어, 아직 다루지 않은 부분이나 명세 외의 특정 동작 등이 기재됩니다.

## OpenID Connect

| 명세(Specification) | 상태(Status) | 적합성(Conformity) | 비고(Comments) |
|---|---|---|---|
| [OpenID Connect Core](http://openid.net/specs/openid-connect-core-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (18.0.0) | |
| [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (18.0.0) | |
| [OpenID Connect Dynamic Client Registration](http://openid.net/specs/openid-connect-registration-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (18.0.0) | |
| [OpenID Connect Session Management](http://openid.net/specs/openid-connect-session-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (18.0.0) | |
| [OpenID Connect RP-Initiated Logout](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (18.0.0) | |
| [OpenID Connect Back-Channel Logout](http://openid.net/specs/openid-connect-backchannel-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (18.0.0) | |
| [OpenID Connect Front-Channel Logout](http://openid.net/specs/openid-connect-frontchannel-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (18.0.0) | |
| [OpenID Connect Client-Initiated Backchannel Authentication Flow](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (18.0.0) | |
| [OAuth 2.0 Multiple Response Type Encoding Practices](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (18.0.0) | |
| [OAuth 2.0 Form Post Response Mode](https://openid.net/specs/oauth-v2-form-post-response-mode-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (18.0.0) | |
| [Initiating User Registration via OpenID Connect 1.0](https://openid.net/specs/openid-connect-prompt-create-1_0.html) | 지원됨(Supported) | | |
| [OpenID for Verifiable Credential Issuance](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0-16.html) (OID4VCI) | 실험적(Experimental) | | [Keycloak을 검증 가능한 자격증명 발급자로 구성하기](https://www.keycloak.org/docs/latest/server_admin/#_oid4vci) 참조 |
| [OAuth Client ID Metadata Document](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document-00) | 실험적(Experimental) | | [Model Context Protocol(MCP)과 통합하기](https://www.keycloak.org/securing-apps/mcp-authz-server) 참조 |

## OAuth

| 명세(Specification) | 상태(Status) | 적합성(Conformity) | 비고(Comments) |
|---|---|---|---|
| [The OAuth 2.0 Authorization Framework (RFC 6749)](https://datatracker.ietf.org/doc/html/rfc6749) | 지원됨(Supported) | | |
| [The OAuth 2.1 Authorization Framework](https://www.ietf.org/archive/id/draft-ietf-oauth-v2-1-13.html) (Draft) | 지원됨(Supported) | | |
| [The OAuth 2.0 Authorization Framework: Bearer Token Usage (RFC 6750)](https://tools.ietf.org/html/rfc6750) | 지원됨(Supported) | | |
| [OAuth 2.0 Token Introspection (RFC 7662)](https://tools.ietf.org/html/rfc7662) | 지원됨(Supported) | | |
| [OAuth 2.0 Token Revocation (RFC 7009)](https://tools.ietf.org/html/rfc7009) | 지원됨(Supported) | | |
| [Proof Key for Code Exchange by OAuth Public Clients (RFC 7636)](https://datatracker.ietf.org/doc/html/rfc7636) | 지원됨(Supported) | | |
| [OAuth 2.0 Dynamic Client Registration Protocol (RFC 7591)](https://datatracker.ietf.org/doc/html/rfc7591) | 지원됨(Supported) | | |
| [OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592)](https://datatracker.ietf.org/doc/html/rfc7592) | 지원됨(Supported) | | |
| [OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens (RFC 8705)](https://datatracker.ietf.org/doc/html/rfc8705) | 지원됨(Supported) | | |
| [OAuth 2.0 Pushed Authorization Requests (RFC 9126)](https://datatracker.ietf.org/doc/html/rfc9126) | 지원됨(Supported) | | |
| [Assertion Framework for OAuth 2.0 Client Authentication and Authorization Grants (RFC 7521)](https://datatracker.ietf.org/doc/html/rfc7521) | 지원됨(Supported) | | |
| [JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC 7523)](https://datatracker.ietf.org/doc/html/rfc7523) | 지원됨(Supported) | | |
| [OAuth 2.0 Authorization Server Metadata (RFC 8414)](https://datatracker.ietf.org/doc/html/rfc8414) | 지원됨(Supported) | | |
| [OAuth 2.0 Device Authorization Grant (RFC 8628)](https://datatracker.ietf.org/doc/html/rfc8628) | 지원됨(Supported) | | |
| [OAuth 2.0 Token Exchange (RFC 8693)](https://datatracker.ietf.org/doc/html/rfc8693) | 지원됨(Supported) (비고 참조) | | 토큰 교환(Token exchange) V2는 내부-내부(internal to internal) 사용 사례만 지원하므로, 현재는 명세가 부분적으로만 지원됩니다. 자세한 내용은 [토큰 교환 구성 및 사용](https://www.keycloak.org/securing-apps/token-exchange)을 참조하십시오. |
| [The OAuth 2.0 Authorization Framework: JWT-Secured Authorization Request (JAR) (RFC 9101)](https://datatracker.ietf.org/doc/html/rfc9101) | 지원됨(Supported) | | |
| [OAuth 2.0 Authorization Server Issuer Identification (RFC 9207)](https://datatracker.ietf.org/doc/html/rfc9207) | 지원됨(Supported) | | |
| [OAuth 2.0 Demonstrating Proof of Possession (DPoP) (RFC 9449)](https://datatracker.ietf.org/doc/html/rfc9449) | 지원됨(Supported) | | |

## Financial-grade API (FAPI)

| 명세(Specification) | 상태(Status) | 적합성(Conformity) | 비고(Comments) |
|---|---|---|---|
| [Financial-grade API Security Profile 1.0 - Part 1: Baseline](https://openid.net/specs/openid-financial-api-part-1-1_0-final.html) | 지원됨(Supported) | 인증됨(Certified) (15.0.2) | |
| [Financial-grade API Security Profile 1.0 - Part 2: Advanced](https://openid.net/specs/openid-financial-api-part-2-1_0.html) | 지원됨(Supported) | 인증됨(Certified) (15.0.2) | |
| [Financial-grade API: JWT Secured Authorization Response Mode for OAuth 2.0 (JARM)](https://openid.net/specs/oauth-v2-jarm.html) | 지원됨(Supported) | 인증됨(Certified) (15.0.2) | |
| [Financial-grade API: Client Initiated Backchannel Authentication Profile](https://openid.net/specs/openid-financial-api-ciba.html) (Draft) | 지원됨(Supported) | 인증됨(Certified) (15.0.2) | |
| [FAPI 2.0 Security Profile](https://openid.net/specs/fapi-security-profile-2_0-final.html) | 지원됨(Supported) | 통과됨(Passed) | |
| [FAPI 2.0 Message Signing](https://openid.net/specs/fapi-message-signing-2_0-final.html) | 지원됨(Supported) | 통과됨(Passed) | |

## Security Assertion Markup Language (SAML)

| 명세(Specification) | 상태(Status) | 적합성(Conformity) | 비고(Comments) |
|---|---|---|---|
| [Security Assertion Markup Language (SAML) v2.0](https://www.oasis-open.org/standard/saml/) | 지원됨(Supported) | | 이 표준은 다양한 바인딩(binding)과 컨텍스트(context)를 포함합니다. Keycloak은 이들을 광범위하게 구현하고 있으나, 누락된 부분이 있을 수 있습니다. |

## User Managed Access (UMA)

| 명세(Specification) | 상태(Status) | 적합성(Conformity) | 비고(Comments) |
|---|---|---|---|
| [User-Managed Access (UMA) 2.0 Grant for OAuth 2.0 Authorization](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-grant-2.0.html) | 지원됨(Supported) | | |
| [Federated Authorization for User-Managed Access (UMA) 2.0](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-federated-authz-2.0.html) | 지원됨(Supported) | | |

## JSON Web

| 명세(Specification) | 상태(Status) | 적합성(Conformity) | 비고(Comments) |
|---|---|---|---|
| [JSON Web Signature (JWS) (RFC 7515)](https://datatracker.ietf.org/doc/html/rfc7515) | 지원됨(Supported) | | |
| [JSON Web Encryption (JWE) (RFC 7516)](https://datatracker.ietf.org/doc/html/rfc7516) | 지원됨(Supported) | | |
| [JSON Web Key (JWK) (RFC 7517)](https://datatracker.ietf.org/doc/html/rfc7517) | 지원됨(Supported) | | |
| [JSON Web Algorithms (JWA) (RFC 7518)](https://datatracker.ietf.org/doc/html/rfc7518) | 지원됨(Supported) | | |
| [JSON Web Token (RFC 7519)](https://tools.ietf.org/html/rfc7519) | 지원됨(Supported) | | |
| [CFRG Elliptic Curve Diffie-Hellman (ECDH) and Signatures in JSON Object Signing and Encryption (JOSE) (RFC 8037)](https://www.rfc-editor.org/rfc/rfc8037.html) | 지원됨(Supported) | | |

## 기타(Misc)

| 명세(Specification) | 상태(Status) | 적합성(Conformity) | 비고(Comments) |
|---|---|---|---|
| [Security Requirements for Cryptographic Modules (FIPS 140-2)](https://csrc.nist.gov/pubs/fips/140-2/upd2/final) | 지원됨(Supported) | 인증됨(Certified) | Keycloak은 FIPS 140-2를 제공하기 위해 [Bouncy Castle (BC)](https://www.bouncycastle.org) FIPS 라이브러리를 사용합니다. BC는 FIPS 140-3 인증 구현체이나, 인증된 스택(운영 체제 및 Java VM)도 필요합니다. 자세한 내용은 [FIPS 140-2 지원](https://www.keycloak.org/server/fips)을 참조하십시오. |
| [Web Authentication: An API for accessing Public Key Credentials Level 2](https://www.w3.org/TR/webauthn-2/) | 지원됨(Supported) | | 이 명세는 적합성 테스트를 제공하지만 Keycloak은 이를 사용하지 않습니다. Keycloak은 이 명세에서 WebAuthn의 신뢰 당사자(Relying Party, RP)로 동작합니다. |
