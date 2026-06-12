---
source: https://www.keycloak.org/server/hostname
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 호스트명(Hostname) 설정 (v2)
> 원문 제목(EN): Configuring the hostname (v2)
> 원문: https://www.keycloak.org/server/hostname

Keycloak이 노출하는 프론트엔드 및 백채널(backchannel) 엔드포인트를 구성합니다.

## hostname 옵션 설정의 중요성

기본적으로 Keycloak은 `hostname` 옵션 구성을 필수로 요구하며, URL을 동적으로 해석하지 않습니다. 이는 보안 조치입니다.

Keycloak은 OIDC Discovery 엔드포인트나 이메일의 비밀번호 재설정 링크 등을 통해 자신의 URL을 자유롭게 공개합니다. 만약 hostname이 hostname 헤더에서 동적으로 해석된다면, 잠재적인 공격자가 이메일의 URL을 조작하여 사용자를 공격자의 가짜 도메인으로 리디렉션하고, 액션 토큰(action token), 비밀번호 등 민감한 데이터를 탈취할 기회를 제공할 수 있습니다.

`hostname` 옵션을 명시적으로 설정함으로써, 사기성 발급자(fraudulent issuer)에 의해 토큰이 발급되는 상황을 방지합니다. 다음 명령어를 사용하여 명시적인 hostname으로 서버를 시작할 수 있습니다:

```bash
bin/kc.[sh|bat] start --hostname my.keycloak.org
```

> **참고(NOTE):** 위 예시들은 Keycloak 인스턴스를 프로덕션 모드로 시작합니다. 이 모드에서는 통신 보안을 위해 공개 인증서(public certificate)와 개인 키(private key)가 필요합니다. 자세한 내용은 [프로덕션을 위한 Keycloak 설정](https://www.keycloak.org/server/configuration-production)을 참조하십시오.

## hostname 옵션의 특정 부분 정의

앞의 예시에서 볼 수 있듯이, 스킴(scheme)과 포트(port)는 명시적으로 필요하지 않습니다. 이 경우 Keycloak이 이러한 부분을 자동으로 처리합니다. 예를 들어, 위 예시에서 서버는 `https://my.keycloak.org:8443`에서 접근 가능합니다. 그러나 역방향 프록시(reverse proxy)는 일반적으로 기본 포트(예: `443`)에서 Keycloak을 노출합니다. 이 경우 URL의 일부를 동적으로 유지하는 대신 `hostname` 옵션에 전체 URL을 지정하는 것이 바람직합니다. 서버는 다음과 같이 시작할 수 있습니다:

```bash
bin/kc.[sh|bat] start --hostname https://my.keycloak.org
```

마찬가지로, 역방향 프록시가 다른 컨텍스트 경로(context path)에서 Keycloak을 노출할 수도 있습니다. `hostname` 및 `hostname-admin` 옵션을 통해 이를 반영하도록 Keycloak을 구성할 수 있습니다. 다음 예시를 참조하십시오:

```bash
bin/kc.[sh|bat] start --hostname https://my.keycloak.org:123/auth
```

## 클라이언트 간 통신을 위한 내부 URL 활용

Keycloak은 백채널(backchannel) 요청을 위한 별도의 URL을 제공할 수 있어, 프론트채널(frontchannel) 요청에는 공개 URL을 유지하면서 내부 통신을 가능하게 합니다. 또한 백채널은 수신되는 헤더를 기반으로 동적으로 해석됩니다. 다음 예시를 참조하십시오:

```bash
bin/kc.[sh|bat] start --hostname https://my.keycloak.org --hostname-backchannel-dynamic true
```

이 방식으로, 클라이언트라고 불리는 애플리케이션들은 로컬 네트워크를 통해 Keycloak에 연결할 수 있으며, 서버는 `https://my.keycloak.org`에서 공개적으로 접근 가능한 상태를 유지합니다.

## 엣지 TLS 종료(Edge TLS Termination) 사용

보시다시피 HTTPS 프로토콜이 기본 선택이며, 이는 Keycloak의 보안 모범 사례에 대한 헌신을 반영합니다. 그러나 Keycloak은 필요한 경우 사용자가 HTTP를 선택할 수 있는 유연성도 제공합니다. 이는 HTTP 리스너를 지정하기만 하면 되며, 자세한 내용은 [TLS 설정](https://www.keycloak.org/server/enabletls)을 참조하십시오. 엣지 TLS 종료 프록시를 사용하면 다음과 같이 서버를 시작할 수 있습니다:

```bash
bin/kc.[sh|bat] start --hostname https://my.keycloak.org --http-enabled true
```

이 구성의 결과로, HTTPS를 통해 `https://my.keycloak.org`에서 Keycloak에 계속 접근할 수 있으며, 프록시는 HTTP와 포트 `8080`을 사용하여 인스턴스와 상호 작용합니다.

## 역방향 프록시(Reverse Proxy) 사용

프록시가 HTTP 또는 재암호화된 TLS 요청을 전달할 때, `proxy-headers` 옵션을 설정해야 합니다. hostname 설정에 따라 URL의 일부 또는 전부가 동적으로 결정될 수 있습니다.

> **경고(WARNING):** `forwarded` 또는 `xforwarded` 중 하나를 선택한 경우, 역방향 프록시가 각각 `Forwarded` 또는 `X-Forwarded-*` 헤더를 올바르게 설정하고 덮어쓰는지 확인하십시오. 이러한 헤더를 설정하는 방법은 역방향 프록시 설명서를 참조하십시오. 잘못된 구성은 Keycloak을 보안 취약점에 노출시킬 수 있습니다.

### 완전 동적 URL (Fully Dynamic URLs)

예를 들어, 역방향 프록시가 Forwarded 헤더를 올바르게 설정하고 hostname을 하드코딩하지 않으려는 경우, Keycloak이 이를 수용할 수 있습니다. 다음과 같이 서버를 시작하기만 하면 됩니다:

```bash
bin/kc.[sh|bat] start --hostname-strict false --proxy-headers forwarded
```

이 구성으로 서버는 Forwarded 헤더에 설정된 값을 따릅니다. 이는 모든 엔드포인트가 동적으로 해석됨을 의미합니다.

### 부분 동적 URL (Partially Dynamic URLs)

`proxy-headers` 옵션은 `hostname` 옵션이 전체 URL로 지정되지 않은 경우 URL을 부분적으로 동적으로 해석하는 데도 사용할 수 있습니다. 예를 들어:

```bash
bin/kc.[sh|bat] start --hostname my.keycloak.org --proxy-headers xforwarded
```

이 경우, 스킴, 포트 및 컨텍스트 경로는 X-Forwarded-* 헤더에서 동적으로 해석되며, hostname은 `my.keycloak.org`로 정적으로 정의됩니다.

### 고정 URL (Fixed URLs)

`proxy-headers`는 `hostname`이 전체 URL로 설정된 경우에도 관련성이 있습니다. 헤더가 요청의 원본(origin)을 결정하는 데 사용되기 때문입니다. 예를 들어:

```bash
bin/kc.[sh|bat] start --hostname https://my.keycloak.org --proxy-headers xforwarded
```

이 경우, X-Forwarded-* 헤더에서 동적으로 해석되는 항목은 없지만, X-Forwarded-* 헤더는 요청의 올바른 원본을 결정하는 데 사용됩니다.

## 별도의 호스트명에서 관리 콘솔 노출

Admin Console을 다른 호스트에서 노출하려면 다음 명령어를 사용할 수 있습니다:

```bash
bin/kc.[sh|bat] start --hostname https://my.keycloak.org --hostname-admin https://admin.my.keycloak.org:8443
```

이를 통해 `https://my.keycloak.org`에서 Keycloak에 접근하고, `https://admin.my.keycloak.org:8443`에서 Admin Console에 접근할 수 있으며, 백엔드는 계속 `https://my.keycloak.org`를 사용합니다.

> **참고(NOTE):** hostname 및 proxy 옵션은 서버가 수신 대기하는 포트를 변경하지 않습니다. 대신 JavaScript 및 CSS 링크, OIDC well-known 엔드포인트, 리디렉션 URI 등 프록시 앞에서 사용될 정적 리소스의 포트만 변경합니다. 서버가 실제로 수신 대기하는 포트를 변경하려면 HTTP 구성 옵션을 사용해야 합니다. 자세한 내용은 [전체 구성](https://www.keycloak.org/server/all-config)을 참조하십시오.

> **경고(WARNING):** `hostname-admin` 옵션을 사용해도 `hostname` 옵션에 지정된 프론트엔드 URL을 통해 Administration REST API 엔드포인트에 접근하는 것을 방지하지 않습니다. Administration REST API에 대한 접근을 제한하려면 역방향 프록시 수준에서 이를 처리해야 합니다. Administration Console은 `hostname-admin` 옵션에 지정된 URL을 사용하여 암묵적으로 API에 접근합니다.

## 배경 - 서버 엔드포인트

Keycloak은 각각 다른 목적을 가진 여러 엔드포인트를 노출합니다. 이는 일반적으로 애플리케이션 간 통신 또는 서버 관리에 사용됩니다. 우리는 3개의 주요 엔드포인트 그룹을 인식합니다:

- 프론트엔드(Frontend)
- 백엔드(Backend)
- 관리(Administration)

이러한 엔드포인트 중 하나를 사용하려면 기본 URL을 설정해야 합니다. 기본 URL은 여러 부분으로 구성됩니다:

- 스킴(scheme) (예: https 프로토콜)
- 호스트명(hostname) (예: example.keycloak.org)
- 포트(port) (예: 8443)
- 경로(path) (예: /auth)

각 그룹의 기본 URL은 토큰 발급 및 유효성 검사 방식, 사용자를 Keycloak으로 리디렉션해야 하는 작업(예: 이메일 링크를 통한 비밀번호 재설정)에 대한 링크 생성 방식, 그리고 가장 중요하게는 애플리케이션이 `realms/{realm-name}/.well-known/openid-configuration`에서 OpenID Connect Discovery 문서를 가져올 때 이러한 엔드포인트를 어떻게 탐색할지에 중요한 영향을 미칩니다.

### 프론트엔드 (Frontend)

사용자와 애플리케이션은 프론트 채널(front channel)을 통해 Keycloak에 접근하기 위해 프론트엔드 URL을 사용합니다. 프론트 채널은 공개적으로 접근 가능한 통신 채널입니다. 예를 들어, 브라우저 기반 흐름(로그인 페이지 접근, 비밀번호 재설정 링크 클릭 또는 토큰 바인딩)은 프론트채널 요청으로 간주될 수 있습니다.

프론트엔드 URL을 통해 Keycloak에 접근 가능하게 하려면 `hostname` 옵션을 설정해야 합니다:

```bash
bin/kc.[sh|bat] start --hostname my.keycloak.org
```

### 백엔드 (Backend)

백엔드 엔드포인트는 공개 도메인 또는 프라이빗 네트워크를 통해 접근 가능한 엔드포인트입니다. 이는 Keycloak과 클라이언트(Keycloak에 의해 보호되는 애플리케이션) 간의 직접적인 백엔드 통신과 관련이 있습니다. 이러한 통신은 역방향 프록시를 우회하는 로컬 네트워크를 통해 이루어질 수 있습니다. 이 그룹에 속하는 엔드포인트의 예로는 권한 부여 엔드포인트, 토큰 및 토큰 인트로스펙션(introspection) 엔드포인트, 사용자 정보(userinfo) 엔드포인트, JWKS URI 엔드포인트 등이 있습니다.

`hostname-backchannel-dynamic` 옵션의 기본값은 `false`이며, 이는 백채널 URL이 프론트채널 URL과 동일함을 의미합니다. 수신 요청 헤더에서 백채널 URL의 동적 해석은 다음 옵션을 설정하여 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] start --hostname https://my.keycloak.org --hostname-backchannel-dynamic true
```

`hostname` 옵션은 URL로 설정해야 합니다. 자세한 내용은 아래 [유효성 검사](#유효성-검사) 섹션을 참조하십시오.

> **참고(NOTE):** 서버가 TLS 패스스루(TLS passthrough)로 구성된 경우, 동적 백채널 HTTPS 요청의 사용은 hostname 유효성 검사를 통과하지 못합니다. 서버가 제시하는 인증서가 공개 hostname에 대한 것이기 때문입니다.

### 관리 (Administration)

프론트엔드 기본 URL과 마찬가지로, 관리 콘솔의 리소스 및 엔드포인트에 대한 기본 URL도 설정할 수 있습니다. 서버는 특정 URL을 사용하여 관리 콘솔과 정적 리소스를 노출합니다. 이 URL은 리디렉션 URL, 리소스 로딩(CSS, JS), Administration REST API 등에 사용됩니다. `hostname-admin` 옵션을 설정하여 구성할 수 있습니다:

```bash
bin/kc.[sh|bat] start --hostname https://my.keycloak.org --hostname-admin https://admin.my.keycloak.org:8443
```

마찬가지로 `hostname` 옵션은 URL로 설정해야 합니다. 자세한 내용은 아래 [유효성 검사](#유효성-검사) 섹션을 참조하십시오.

## URL 해석 소스

이전 섹션에서 설명한 바와 같이, URL은 여러 방식으로 해석될 수 있습니다: 동적으로 생성되거나, 하드코딩되거나, 또는 두 가지의 조합으로 구성될 수 있습니다:

- 수신 요청에서 동적으로:
  - Host 헤더, 스킴, 서버 포트, 컨텍스트 경로
  - 프록시 설정 헤더: `Forwarded` 및 `X-Forwarded-*`

- 하드코딩:
  - 서버 전체 설정 (예: `hostname`, `hostname-admin` 등)
  - 프론트엔드 URL을 위한 Realm 구성

## 유효성 검사

- `hostname` URL 및 `hostname-admin` URL은 스킴과 hostname을 포함한 전체 URL이 사용되는지 확인됩니다. 포트는 존재하는 경우에만 유효성이 검사되며, 그렇지 않으면 해당 프로토콜의 기본 포트(80 또는 443)가 가정됩니다.
- 프로덕션 프로파일(`kc.sh|bat start`)에서는 `--hostname` 또는 `--hostname-strict false` 중 하나가 명시적으로 구성되어야 합니다.
  - 이는 `--hostname-strict false`가 기본값인 dev 프로파일(`kc.sh|bat start-dev`)에는 적용되지 않습니다.
- `--hostname`이 구성되지 않은 경우:
  - `hostname-backchannel-dynamic`을 false로 설정해야 합니다.
  - `hostname-strict`을 false로 설정해야 합니다.
- `hostname-admin`이 구성된 경우, `hostname`은 URL로 설정해야 합니다(단순한 hostname이 아닌). 그렇지 않으면 Keycloak은 Admin Console에 접근할 때 올바른 프론트엔드 URL(포트 포함)이 무엇인지 알 수 없습니다.
- `hostname-backchannel-dynamic`이 true로 설정된 경우, `hostname`은 URL로 설정해야 합니다(단순한 hostname이 아닌). 그렇지 않으면 Keycloak은 동적으로 해석된 백채널을 통해 접근할 때 올바른 프론트엔드 URL(포트 포함)이 무엇인지 알 수 없습니다.

또한 hostname이 구성된 경우, hostname-strict는 무시됩니다.

## 문제 해결

hostname 구성 문제를 해결하려면 다음과 같이 활성화할 수 있는 전용 디버그 도구를 사용할 수 있습니다:

Keycloak 구성:
```bash
bin/kc.[sh|bat] start --hostname=mykeycloak --hostname-debug=true
```

Keycloak이 정상적으로 시작된 후, 브라우저를 열고 다음 주소로 이동하십시오: `http://mykeycloak:8080/realms/<your-realm>/hostname-debug`

## 관련 옵션

표 1. 기본적으로 이 엔드포인트는 비활성화되어 있습니다 (`--hostname-debug=false`)

|  | *타입* 또는 값 | 기본값 |
|--|--|--|
| **`hostname`**<br>서버가 노출되는 주소입니다.<br>전체 URL이거나 hostname만 지정할 수 있습니다. hostname만 제공하는 경우, 스킴, 포트 및 컨텍스트 경로는 요청에서 해석됩니다.<br>**CLI:** `--hostname`<br>**Env:** `KC_HOSTNAME`<br>*hostname:v2 기능이 활성화된 경우에만 사용 가능* | *String* | |
| **`hostname-admin`**<br>관리 콘솔에 접근하기 위한 주소입니다.<br>`hostname` 옵션에 지정된 주소와 다른 주소의 역방향 프록시를 사용하여 관리 콘솔을 노출하는 경우 이 옵션을 사용하십시오.<br>**CLI:** `--hostname-admin`<br>**Env:** `KC_HOSTNAME_ADMIN`<br>*hostname:v2 기능이 활성화된 경우에만 사용 가능* | *String* | |
| **`hostname-backchannel-dynamic`**<br>hostname, 스킴, 포트 및 컨텍스트 경로를 포함한 백채널 URL의 동적 해석을 활성화합니다.<br>애플리케이션이 프라이빗 네트워크를 통해 Keycloak에 접근하는 경우 true로 설정하십시오. true로 설정하면 `hostname` 옵션을 전체 URL로 지정해야 합니다.<br>**CLI:** `--hostname-backchannel-dynamic`<br>**Env:** `KC_HOSTNAME_BACKCHANNEL_DYNAMIC`<br>*hostname:v2 기능이 활성화된 경우에만 사용 가능* | `true`, `false` | `false` |
| **`hostname-debug`**<br>/realms/master/hostname-debug에서 접근 가능한 hostname 디버그 페이지를 전환합니다.<br>**CLI:** `--hostname-debug`<br>**Env:** `KC_HOSTNAME_DEBUG`<br>*hostname:v2 기능이 활성화된 경우에만 사용 가능* | `true`, `false` | `false` |
| **`hostname-strict`**<br>요청 헤더에서 hostname의 동적 해석을 비활성화합니다.<br>역방향 프록시가 Host 헤더를 덮어쓰지 않는 한 프로덕션에서는 항상 true로 설정해야 합니다. 활성화된 경우 `hostname` 옵션을 지정해야 합니다.<br>**CLI:** `--hostname-strict`<br>**Env:** `KC_HOSTNAME_STRICT`<br>*hostname:v2 기능이 활성화된 경우에만 사용 가능* | `true`, `false` | `true` |
