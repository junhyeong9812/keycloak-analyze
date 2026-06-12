---
source: https://www.keycloak.org/server/reverseproxy
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 역방향 프록시 구성
> 원문 제목(EN): Configuring a reverse proxy
> 원문: https://www.keycloak.org/server/reverseproxy

역방향 프록시(reverse proxy), API 게이트웨이, 또는 로드 밸런서와 함께 Keycloak을 구성합니다.

분산 환경에서는 역방향 프록시를 사용하는 경우가 많습니다. Keycloak은 이러한 환경과 안전하게 통합하기 위한 여러 옵션을 제공합니다.

## 프록시 대상 포트

Keycloak은 기본적으로 다음 포트에서 실행됩니다:

- `8443` (`--http-enabled=true`로 HTTP를 명시적으로 활성화한 경우 `8080`)
- `9000`

포트 `8443`(또는 HTTP가 활성화된 경우 `8080`)은 [호스트명 구성(v2)](https://www.keycloak.org/server/hostname) 가이드에 설명된 대로 Admin UI, Account Console, SAML 및 OIDC 엔드포인트, Admin REST API에 사용됩니다.

포트 `9000`은 [관리 인터페이스 구성](https://www.keycloak.org/server/management-interface) 가이드에 설명된 대로 헬스 체크 및 메트릭 엔드포인트를 포함하는 관리용으로 사용됩니다.

[운영 환경을 위한 Keycloak 구성](https://www.keycloak.org/server/configuration-production)에서 설명하는 것처럼 프론트엔드/백엔드 및 관리용으로 서로 다른 호스트명을 사용하는 경우에도 포트 `8443`(또는 `8080`)만 프록시 처리하면 됩니다. 헬스 체크와 메트릭은 해당 포트를 직접 사용하므로 외부 호출자에게 이 정보를 노출하지 않기 위해 포트 `9000`은 프록시 처리하지 않아야 합니다.

## 역방향 프록시 헤더 구성

Keycloak은 `proxy-headers` 옵션을 기반으로 역방향 프록시 헤더를 파싱합니다. 이 옵션은 다음 값들을 허용합니다:

- 기본값으로 옵션이 지정되지 않으면 역방향 프록시 헤더가 파싱되지 않습니다. 프록시를 사용하지 않거나 https 패스스루(passthrough)와 함께 사용할 때 적합합니다.
- `forwarded`는 [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239.html)에 따라 `Forwarded` 헤더 파싱을 활성화합니다.
- `xforwarded`는 `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`, `X-Forwarded-Port`, `X-Forwarded-Prefix`와 같은 비표준 `X-Forwarded-*` 헤더 파싱을 활성화합니다.

> **참고(NOTE):** https 패스스루 이외의 목적으로 역방향 프록시를 사용하면서 `proxy-headers` 옵션을 설정하지 않으면, 기본적으로 오리진(origin) 검사를 수행하는 프록시를 통한 요청에 403 Forbidden 응답이 반환됩니다.

예를 들면:

```bash
bin/kc.[sh|bat] start --proxy-headers forwarded
```

> **경고(WARNING):** `forwarded` 또는 `xforwarded`를 선택한 경우, 역방향 프록시가 각각 `Forwarded` 또는 `X-Forwarded-*` 헤더를 올바르게 설정하고 덮어쓰는지 확인하십시오. 이 헤더를 설정하는 방법은 역방향 프록시 문서를 참조하십시오. https 패스스루와 함께 `forwarded` 또는 `xforwarded`를 사용하지 마십시오. 잘못 구성하면 Keycloak이 보안 취약점에 노출됩니다.

클라이언트 주소가 역방향 프록시에 의해 `Forwarded` 또는 `X-Forwarded-For` 헤더를 통해 올바르게 설정되었는지 각별히 주의하십시오. 이 헤더가 잘못 구성되면 불량 클라이언트가 이 헤더를 설정하여 Keycloak이 실제 주소와 다른 IP 주소에서 클라이언트가 연결된 것처럼 속일 수 있습니다. IP 주소의 허용/차단 목록을 사용하는 경우 이 주의가 더욱 중요합니다.

> **참고(NOTE):** `xforwarded` 설정을 사용할 때, `X-Forwarded-Port`는 `X-Forwarded-Host`에 포함된 포트보다 우선합니다.

> **참고(NOTE):** TLS 연결이 역방향 프록시에서 종료되는 경우(엣지 종료), `http-enabled` 설정을 통해 HTTP를 활성화해야 합니다.

## 역방향 프록시의 다른 컨텍스트 경로

기본적으로 Keycloak은 루트 컨텍스트 경로(`/`)를 통해 노출됩니다. 프록시가 Keycloak과 다른 컨텍스트 경로를 사용하는 경우, 다음 중 하나를 수행해야 합니다:
- `hostname` 옵션에는 단순한 호스트명을, `proxy-headers` 옵션에는 `xforwarded`를 사용하고, 프록시가 `X-Forwarded-Prefix` 헤더를 설정하도록 합니다.
- `hostname` 옵션에 프록시 컨텍스트 경로를 포함한 전체 URL을 사용합니다. 예를 들어 Keycloak이 역방향 프록시에서 `/auth`로 노출되는 경우 `--hostname=https://my.keycloak.org/auth`를 사용합니다.
- `http-relative-path` 옵션을 사용하여 역방향 프록시의 컨텍스트 경로와 일치하도록 Keycloak 자체의 컨텍스트 경로를 변경합니다.

Administration REST API와 Console을 포함하여 다른 호스트명이나 컨텍스트 경로에서 Keycloak을 노출하는 방법에 대한 자세한 내용은 [호스트명 구성(v2)](https://www.keycloak.org/server/hostname)를 참조하십시오.

## 스티키 세션 활성화

일반적인 클러스터 배포는 로드 밸런서(역방향 프록시)와 사설 네트워크의 2개 이상의 Keycloak 서버로 구성됩니다. 성능을 위해 로드 밸런서가 특정 브라우저 세션과 관련된 모든 요청을 동일한 Keycloak 백엔드 노드로 전달하는 것이 유용할 수 있습니다.

그 이유는 Keycloak이 현재 인증 세션 및 사용자 세션과 관련된 데이터를 저장하기 위해 내부적으로 Infinispan 분산 캐시를 사용하기 때문입니다. Infinispan 분산 캐시는 제한된 수의 소유자(owner)로 구성됩니다. 즉, 세션 관련 데이터는 일부 클러스터 노드에만 저장되며 다른 노드는 데이터에 액세스하려면 원격으로 데이터를 조회해야 합니다.

예를 들어 ID 123인 인증 세션이 node1의 Infinispan 캐시에 저장된 경우, node2가 이 세션을 조회해야 한다면 특정 세션 엔티티를 반환하기 위해 네트워크를 통해 node1에 요청을 보내야 합니다.

특정 세션 엔티티가 항상 로컬에서 사용 가능하면 유리하며, 이는 스티키 세션(sticky session)의 도움으로 달성할 수 있습니다. 공개 프론트엔드 로드 밸런서와 두 개의 백엔드 Keycloak 노드가 있는 클러스터 환경에서의 워크플로는 다음과 같을 수 있습니다:

- 사용자가 Keycloak 로그인 화면을 보기 위해 초기 요청을 보냅니다
- 이 요청은 프론트엔드 로드 밸런서가 처리하여 임의의 노드(예: node1)로 전달합니다. 엄밀히 말하면, 노드가 반드시 임의일 필요는 없으며 다른 기준(클라이언트 IP 주소 등)에 따라 선택될 수 있습니다. 이는 모두 기반이 되는 로드 밸런서(역방향 프록시)의 구현 및 구성에 따라 다릅니다.
- Keycloak은 임의의 ID(예: 123)로 인증 세션을 생성하고 Infinispan 캐시에 저장합니다.
- Infinispan 분산 캐시는 세션 ID의 해시를 기반으로 세션의 기본 소유자를 할당합니다. 이에 관한 자세한 내용은 Infinispan 문서를 참조하십시오. Infinispan이 이 세션의 소유자로 node2를 할당했다고 가정합니다.
- Keycloak은 `<session-id>.<owner-node-id>` 형식으로 AUTH_SESSION_ID 쿠키를 생성합니다. 이 예에서는 123.node2가 됩니다.
- 응답이 Keycloak 로그인 화면과 브라우저의 AUTH_SESSION_ID 쿠키와 함께 사용자에게 반환됩니다

이 시점부터 로드 밸런서가 이후의 모든 요청을 node2로 전달하면 유리합니다. node2가 ID 123인 인증 세션의 소유자이므로 Infinispan이 이 세션을 로컬에서 조회할 수 있기 때문입니다. 인증이 완료되면 인증 세션은 사용자 세션으로 변환되며, 동일한 ID 123을 가지고 있으므로 이 세션도 node2에 저장됩니다.

스티키 세션은 클러스터 설정에 필수적이지는 않지만 위에서 언급한 이유로 성능에 유리합니다. AUTH_SESSION_ID 쿠키를 기반으로 스티키 처리하도록 로드 밸런서를 구성해야 합니다. 이 변경을 수행하는 적절한 절차는 로드 밸런서에 따라 다릅니다.

프록시가 백엔드 노드의 쿠키를 처리하지 않고도 세션 어피니티(session affinity)를 지원하는 경우, 쿠키에 노드를 첨부하지 않고 역방향 프록시의 기능에만 의존하도록 `spi-sticky-session-encoder--infinispan--should-attach-route` 옵션을 `false`로 설정해야 합니다.

```bash
bin/kc.[sh|bat] start --spi-sticky-session-encoder--infinispan--should-attach-route=false
```

기본적으로 `spi-sticky-session-encoder--infinispan--should-attach-route` 옵션 값은 `true`이므로 이후 요청을 보낼 노드를 역방향 프록시에게 알리기 위해 노드 이름이 쿠키에 첨부됩니다.

## 노출 경로 권장 사항

역방향 프록시를 사용할 때 Keycloak은 특정 경로만 노출하면 됩니다. 다음 표는 노출을 권장하는 경로를 보여줍니다.

| Keycloak 경로 | 역방향 프록시 경로 | 노출 여부 | 이유 |
|---|---|---|---|
| `/` | - | 아니오 | 모든 경로를 노출하면 관리자 경로가 불필요하게 노출됩니다. |
| `/admin/` | - | 아니오 | 관리자 경로가 노출되면 불필요한 공격 벡터가 생깁니다. |
| `/realms/` | `/realms/` | 예 | 예를 들어 OIDC 엔드포인트가 올바르게 작동하려면 이 경로가 필요합니다. |
| `/resources/` | `/resources/` | 예 | 에셋을 올바르게 제공하려면 이 경로가 필요합니다. Keycloak 경로 대신 CDN에서 제공할 수 있습니다. |
| `/.well-known/` | `/.well-known/` | 예 | RFC 8414를 통해 인증 서버 메타데이터 및 기타 정보를 확인하려면 이 경로가 필요합니다. |
| `/metrics` | - | 아니오 | 메트릭이 노출되면 불필요한 공격 벡터가 생깁니다. |
| `/health` | - | 아니오 | 헬스 체크가 노출되면 불필요한 공격 벡터가 생깁니다. |

역방향 프록시/게이트웨이의 공개 API에서 Keycloak이 루트 경로 `/`로 실행된다고 가정합니다. 그렇지 않은 경우 원하는 경로를 접두사로 추가하십시오.

> **참고(NOTE):** 서버에 `http-relative-path`를 구성한 경우 RFC 8414를 통한 검색을 사용하려면 다음과 같이 하십시오: 역방향 프록시가 접두사 없는 `/.well-known/` 경로를 서버의 접두사가 포함된 경로로 매핑하도록 구성합니다.

## 신뢰할 수 있는 프록시

신뢰하는 프록시에서만 프록시 헤더가 사용되도록 하려면, `proxy-trusted-addresses` 옵션을 IP 주소(IPv4 또는 IPv6) 또는 CIDR(Classless Inter-Domain Routing) 표기법의 쉼표로 구분된 목록으로 설정합니다.

예를 들면:

```bash
bin/kc.[sh|bat] start --proxy-headers forwarded --proxy-trusted-addresses=192.168.0.32,127.0.0.0/8
```

## PROXY 프로토콜

`proxy-protocol-enabled` 옵션은 서버가 프록시 뒤에서 요청을 처리할 때 HA PROXY 프로토콜을 사용해야 하는지를 제어합니다. `true`로 설정하면 반환되는 원격 주소는 실제 연결 클라이언트의 주소가 됩니다. `proxy-headers` 옵션을 사용할 때는 이 값을 `true`로 설정할 수 없습니다.

이는 요청 헤더를 조작할 수 없는 https 패스스루 호환 프록시 뒤에서 실행할 때 유용합니다.

예를 들면:

```bash
bin/kc.[sh|bat] start --proxy-protocol-enabled true
```

## 클라이언트 인증서 조회 활성화

프록시가 TLS 종료 프록시(TLS termination proxy)로 구성된 경우 클라이언트 인증서 정보를 특정 HTTP 요청 헤더를 통해 서버로 전달하고 클라이언트 인증에 사용할 수 있습니다. 사용하는 프록시에 따라 서버가 클라이언트 인증서 정보를 검색하는 방법을 구성할 수 있습니다.

> **경고(WARNING):**
>
> X.509 인증을 위한 프록시 헤더를 통한 클라이언트 인증서 조회는 보안에 민감한 사항으로 간주됩니다. 잘못 구성하면 위조된 클라이언트 인증서 헤더가 인증에 사용될 수 있습니다. **프록시 헤더를 통해 전달되는 클라이언트 인증서 정보를 신뢰할 수 있는지 각별한 주의가 필요합니다.**
>
> - X.509 인증이 필요한 경우 사용 사례에 프록시 헤더를 통한 클라이언트 인증서 조회를 의미하는 재암호화(reencrypt) 또는 엣지 TLS 종료가 필요한지 다시 확인하십시오. TLS 패스스루는 인증서를 프록시 헤더로 전달할 필요가 없으므로 X.509 인증을 원할 때 더 안전한 옵션으로 권장됩니다. 프록시 헤더를 통한 클라이언트 인증서 조회는 재암호화 및 엣지 TLS 종료에만 적용됩니다.
> - 패스스루가 옵션이 아닌 경우 다음 보안 조치를 구현하십시오:
>   - Keycloak이 격리되어 프록시에서만 연결을 수락하도록 네트워크를 구성합니다.
>   - 프록시가 `spi-x509cert-lookup--<provider>--ssl-client-cert` 옵션에 구성된 헤더를 덮어쓰는지 확인합니다.
>   - `spi-x509cert-lookup--<provider>--trust-proxy-verification` 설정에 각별히 주의하십시오. 프록시가 클라이언트 인증서를 검증할 수 있다고 신뢰할 수 있는 경우에만 활성화하십시오. 프록시가 클라이언트 인증서 체인을 검증하지 않고 `spi-x509cert-lookup--<provider>--trust-proxy-verification=true`를 설정하면 위조된 클라이언트 인증서가 인증에 사용될 수 있는 보안 취약점에 Keycloak이 노출됩니다.

서버는 다음과 같은 가장 일반적인 TLS 종료 프록시 일부를 지원합니다:

| 프로바이더 | 프록시 |
|---|---|
| apache | Apache HTTP Server |
| haproxy | HAProxy |
| nginx | NGINX |
| traefik | Traefik (`pem: true`인 PassTLSClientCert 미들웨어) |
| rfc9440 | [RFC 9440](https://datatracker.ietf.org/doc/rfc9440/)을 준수하는 프록시 |
| envoy | Envoy |

요청에서 클라이언트 인증서를 검색하는 방법을 구성하려면 다음을 수행해야 합니다:

해당 프록시 프로바이더 활성화:

```bash
bin/kc.[sh|bat] build --spi-x509cert-lookup--provider=<provider>
```

HTTP 헤더 구성:

```bash
bin/kc.[sh|bat] start --spi-x509cert-lookup--<provider>--ssl-client-cert=SSL_CLIENT_CERT --spi-x509cert-lookup--<provider>--ssl-cert-chain-prefix=CERT_CHAIN --spi-x509cert-lookup--<provider>-certificate-chain-length=10
```

HTTP 헤더를 구성할 때 사용하는 값이 프록시가 클라이언트 인증서 정보와 함께 전달하는 헤더의 이름과 일치하는지 확인해야 합니다.

프로바이더 구성을 위한 일반적인 옵션은 다음과 같습니다:

| 옵션 | 설명 | 지원 프로바이더 |
|---|---|---|
| ssl-client-cert | 클라이언트 인증서를 포함하는 헤더의 이름 | `traefik` 및 `envoy`를 제외한 전부, `rfc9440`의 경우 선택 사항 |
| ssl-cert-chain-prefix | 체인의 추가 인증서를 포함하는 헤더의 접두사로, 체인 길이에 따라 개별 인증서를 검색하는 데 사용됩니다. 예를 들어 `CERT_CHAIN` 값은 `certificate-chain-length`가 `10`으로 설정된 경우 서버가 `CERT_CHAIN_0`부터 `CERT_CHAIN_9`까지의 헤더에서 추가 인증서를 로드하도록 합니다. | `apache`, `haproxy`, `nginx` |
| certificate-chain-length | 클라이언트 인증서를 넘어서는 인증서 체인의 최대 길이 | `envoy`를 제외한 전부 (기본값: 1) |

### NGINX 프로바이더 구성

NGINX SSL/TLS 모듈은 클라이언트 인증서 체인을 노출하지 않습니다. Keycloak의 NGINX 인증서 조회 프로바이더는 Keycloak 트러스트스토어(truststore)를 사용하여 이를 재구성합니다.

이 프로바이더를 사용하는 경우 Keycloak 트러스트스토어를 구성하는 방법은 [신뢰할 수 있는 인증서 구성](https://www.keycloak.org/server/keycloak-truststore)을 참조하십시오. `nginx`에 특화된 옵션 및 기본값은 다음과 같습니다:

| 옵션 | 설명 | 기본값 |
|---|---|---|
| trust-proxy-verification | Keycloak에 인증서를 전달하고 Keycloak에서 검증하는 대신 NGINX 프록시 인증서 검증을 신뢰하도록 활성화합니다. | false |
| cert-is-url-encoded | 전달된 인증서의 URL 인코딩 여부. NGINX에서 이는 `$ssl_client_cert` 및 `$ssl_client_escaped_cert` 변수에 해당합니다. | true |

### rfc9440 프로바이더 구성

RFC 9440에 언급된 헤더 이름을 그대로 사용하는 경우 `rfc9440` 프로바이더를 선택한 후 추가 옵션을 구성할 필요가 없습니다. `rfc9440`에 특화된 옵션 및 기본값은 다음과 같습니다:

| 옵션 | 설명 | 기본값 |
|---|---|---|
| ssl-client-cert | 클라이언트 인증서를 포함하는 헤더의 이름 | Client-Cert |
| ssl-cert-chain | 체인의 추가 인증서를 포함하는 헤더의 이름. RFC 9440은 체인 인증서가 하나의 헤더에 포함되도록 규정하므로 접두사가 아닌 헤더의 전체 이름입니다. | Client-Cert-Chain |

인증서 체인이 주어진 기본값보다 길면 적절한 숫자로 옵션을 정의해야 합니다. 그렇지 않으면 프로바이더가 요청을 거부합니다.

### Traefik 프로바이더 구성

Traefik 프로바이더는 `pem: true`인 Traefik의 [PassTLSClientCert 미들웨어](https://doc.traefik.io/traefik/middlewares/http/passtlsclientcert/)가 전달하는 인증서를 처리합니다. Traefik은 클라이언트 인증서와 중간 CA 인증서를 쉼표로 구분하여 단일 `X-Forwarded-Tls-Client-Cert` 헤더에 PEM 블록으로 전송합니다. `traefik` 프로바이더는 이 헤더에서 모든 인증서를 파싱합니다.

`certificate-chain-length`를 변경하는 것 외에 `traefik` 프로바이더에 대한 추가 옵션을 구성할 필요가 없습니다.

### Envoy 프로바이더 구성

Envoy 프로바이더는 `x-forwarded-client-cert` 헤더에서 클라이언트 인증서와 선택적 인증서 체인을 자동으로 검색합니다. `envoy` 프로바이더에 대한 추가 옵션을 구성할 필요가 없습니다.

## 우아한 HTTP 종료(Graceful HTTP Shutdown)

역방향 프록시나 로드 밸런서 뒤에서 Keycloak을 실행할 때 우아한 종료(graceful shutdown)는 서버 종료 중에 진행 중인 요청이 성공적으로 완료되어 클라이언트의 연결 오류를 방지합니다.

Keycloak은 기본적으로 구성 가능한 타임아웃으로 우아한 HTTP 종료를 활성화합니다.

### 종료 단계 이해

종료 프로세스는 두 단계로 구성됩니다:

**사전 종료 지연(Pre-shutdown delay)**

이 단계에서 Keycloak은 로드 밸런서와 프록시에 종료를 준비 중임을 알립니다. 서버의 준비 엔드포인트(readiness endpoint)가 "준비되지 않음" 상태를 반환하여 로드 밸런서가 이 인스턴스로의 새 요청 라우팅을 중지할 수 있게 합니다. 기존 TLS 및 HTTP 킵얼라이브(keepalive) 연결은 자연스럽게 드레인(drain)되도록 허용됩니다. 서버는 계속 기존 요청을 처리합니다.

**종료 타임아웃(Shutdown timeout)**

사전 종료 지연 후 Keycloak은 새 요청 수락을 중단하고 진행 중인 HTTP 요청이 완료될 때까지 대기합니다. 타임아웃이 만료된 후에도 요청이 실행 중인 경우 서버는 무관하게 종료됩니다.

### 기본 동작

기본적으로 Keycloak은 1초 사전 종료 지연과 1초 종료 타임아웃으로 구성됩니다. 이 기본값은 다음과 같은 대부분의 표준 배포에서 잘 작동합니다:

- 로드 밸런서가 빠르게 재구성되는 경우(1초 이내)
- 대부분의 요청이 1초 이내에 완료되는 경우
- 역방향 프록시가 엣지 종료 또는 재암호화를 사용하는 경우(TLS 패스스루가 아닌)

### 종료 타임아웃 구성

고급 사용자는 배포 특성에 따라 CLI 옵션을 사용하여 종료 타임아웃을 조정할 수 있습니다.

```bash
bin/kc.sh start --shutdown-delay=<duration> --shutdown-timeout=<duration>
```

사용 가능한 옵션:

`--shutdown-delay`
: 서버가 종료를 준비하는 사전 종료 단계의 길이. 이 기간은 로드 밸런서 재구성과 TLS/HTTP 킵얼라이브 연결 드레인을 허용합니다. 기본값: `1s`

`--shutdown-timeout`
: 현재 실행 중인 HTTP 요청이 완료될 때까지 대기하는 종료 기간. 기본값: `1s`

두 값 모두 `1s`(초), `500ms`(밀리초), `2m`(분) 등의 기간 형식을 허용합니다.

### 종료 타임아웃 조정 시기

다음 예시 시나리오와 함께 배포 구성에 따라 이 값들의 조정을 고려하십시오:

| 시나리오 | 지연 | 타임아웃 | 이유 |
|---|---|---|---|
| 로드 밸런서가 준비 프로브를 폴링(poll)하는 경우 | 16s | | 가정: 5초 폴링 간격과 연속 두 번의 실패 프로브 후 재구성하는 로드 밸런서. 프록시 재구성에 1초. TLS 재암호화 또는 엣지 종료를 사용하는 프록시. 계산: 로드 밸런서가 종료를 감지하고 재구성을 수행하는 추가 시간을 위해 세 번의 폴링 사이클을 허용합니다: `shutdown delay = 3 * 5s + 1s` |
| TLS 패스스루 구성 | 10~30s | | 더 긴 지연으로 킵얼라이브 연결이 자연스럽게 드레인되고 연결 종료 신호를 받을 수 있습니다. |
| 오래 실행되는 admin API 요청 | | 10~30s | 관리자 작업은 일반 사용자 요청보다 더 오래 걸릴 수 있습니다. |
| 테스트 환경 / 빠른 재시작 | 0s | 500ms | 우아한 드레인이 필요 없을 때 종료 시간을 최소화합니다. |
| 배포 오케스트레이션이 Pod 종료 전에 프록시를 재구성하고 연결을 드레인하는 경우 | 0s | | 프록시가 이미 재구성된 경우 사전 종료 지연이 필요 없습니다. |
| 결합: TLS 패스스루와 폴링 준비 | 26~56s | | 지연이 더해집니다: 로드 밸런서 감지 시간 + 연결 드레인 |

#### 예시 구성

TLS 패스스루를 사용하는 운영 환경의 경우:

```bash
bin/kc.[sh|bat] start --shutdown-delay=30s --shutdown-timeout=1s
```

준비 상태를 폴링하는 로드 밸런서의 경우:

```bash
bin/kc.[sh|bat] start --shutdown-delay=16s --shutdown-timeout=1s
```

테스트 환경의 경우:

```bash
bin/kc.[sh|bat] start --shutdown-delay=0s --shutdown-timeout=500ms
```

> **참고(NOTE):**
>
> 종료 지연은 완전한 서버 재시작에 필요한 최소 시간에 영향을 미칩니다. Kubernetes 환경에서는 강제 종료를 방지하기 위해 `terminationGracePeriodSeconds`가 `shutdown-delay`와 `shutdown-timeout`의 합계보다 길어야 합니다.

## 관련 옵션

| | _타입_ 또는 값 | 기본값 |
|---|---|---|
| **`hostname`**<br>서버가 노출되는 주소. 전체 URL 또는 호스트명만 사용할 수 있습니다. 호스트명만 제공되면 스킴, 포트, 컨텍스트 경로는 요청에서 확인됩니다.<br>**CLI:** `--hostname`<br>**Env:** `KC_HOSTNAME`<br>hostname:v2 기능이 활성화된 경우에만 사용 가능 | _String_ | |
| **`hostname-admin`**<br>관리 콘솔에 액세스하기 위한 주소. `hostname` 옵션에 지정된 주소와 다른 주소의 역방향 프록시를 통해 관리 콘솔을 노출하는 경우 이 옵션을 사용합니다.<br>**CLI:** `--hostname-admin`<br>**Env:** `KC_HOSTNAME_ADMIN`<br>hostname:v2 기능이 활성화된 경우에만 사용 가능 | _String_ | |
| **`http-relative-path`** _(빌드 옵션)_<br>리소스 제공을 위한 `/` 기준 상대 경로 설정. 경로는 `/`로 시작해야 합니다.<br>**CLI:** `--http-relative-path`<br>**Env:** `KC_HTTP_RELATIVE_PATH` | _String_ | `/` |
| **`shutdown-delay`**<br>서버가 종료를 준비하는 사전 종료 단계의 길이. ISO 8601 기간 값, 정수형 초, 또는 [ms, h, m, s, d] 중 하나가 뒤따르는 정수일 수 있습니다. 이 기간은 로드 밸런서 재구성과 TLS/HTTP 킵얼라이브 연결 드레인을 허용합니다.<br>**CLI:** `--shutdown-delay`<br>**Env:** `KC_SHUTDOWN_DELAY` | _String_ | `1s` |
| **`shutdown-timeout`**<br>현재 실행 중인 HTTP 요청이 완료될 때까지 대기하는 종료 기간. ISO 8601 기간 값, 정수형 초, 또는 [ms, h, m, s, d] 중 하나가 뒤따르는 정수일 수 있습니다.<br>**CLI:** `--shutdown-timeout`<br>**Env:** `KC_SHUTDOWN_TIMEOUT` | _String_ | `1s` |
| **`proxy-headers`**<br>서버가 수락해야 하는 프록시 헤더. 잘못 구성하면 서버가 보안 취약점에 노출될 수 있습니다. 더 이상 사용되지 않는(deprecated) proxy 옵션보다 우선합니다.<br>**CLI:** `--proxy-headers`<br>**Env:** `KC_PROXY_HEADERS` | `forwarded`, `xforwarded` | |
| **`proxy-protocol-enabled`**<br>서버가 프록시 뒤에서 요청을 처리할 때 HA PROXY 프로토콜을 사용해야 하는지 여부. `true`로 설정하면 반환되는 원격 주소는 실제 연결 클라이언트의 주소가 됩니다. `proxy-headers`를 사용할 때는 활성화할 수 없습니다.<br>**CLI:** `--proxy-protocol-enabled`<br>**Env:** `KC_PROXY_PROTOCOL_ENABLED` | `true`, `false` | `false` |
| **`proxy-trusted-addresses`**<br>신뢰할 수 있는 프록시 주소의 쉼표로 구분된 목록. 설정하면 다른 주소의 프록시 헤더는 무시됩니다. 기본적으로 모든 주소가 신뢰됩니다. 신뢰할 수 있는 프록시 주소는 IP 주소(IPv4 또는 IPv6) 또는 CIDR 표기법으로 지정됩니다. proxy-headers가 설정된 경우에만 사용 가능합니다.<br>**CLI:** `--proxy-trusted-addresses`<br>**Env:** `KC_PROXY_TRUSTED_ADDRESSES` | _List_ | |
