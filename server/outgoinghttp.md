---
source: https://www.keycloak.org/server/outgoinghttp
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 발신 HTTP 요청 구성
> 원문 제목(EN): Configuring outgoing HTTP requests
> 원문: https://www.keycloak.org/server/outgoinghttp

발신 HTTP 요청에 사용되는 클라이언트를 구성합니다.

Keycloak은 보안을 적용하는 애플리케이션 및 서비스에 요청을 보내야 하는 경우가 많습니다. Keycloak은 HTTP 클라이언트를 사용하여 이러한 발신 연결을 관리합니다. 이 가이드에서는 클라이언트, 커넥션 풀(connection pool), 프록시 환경 설정, 타임아웃 등을 구성하는 방법을 설명합니다.

## TLS 연결을 위한 신뢰할 수 있는 인증서 구성

Keycloak이 TLS를 사용하여 발신 요청을 수행할 수 있도록 Keycloak 트러스트스토어(Truststore)를 구성하는 방법은 [신뢰할 수 있는 인증서 구성](https://www.keycloak.org/server/keycloak-truststore)을 참조하세요.

## 클라이언트 구성 명령

Keycloak이 발신 통신에 사용하는 HTTP 클라이언트는 높은 수준의 설정이 가능합니다. Keycloak 발신 HTTP 클라이언트를 구성하려면 다음 명령을 입력하세요:

```bash
bin/kc.[sh|bat] start --spi-connections-http-client--default--<configurationoption>=<value>
```

다음은 명령 옵션입니다:

**establish-connection-timeout-millis**
: 연결 수립이 타임아웃될 때까지의 최대 시간(밀리초). 기본값: 설정 안 됨.

**connection-request-timeout-millis**
: 요청을 위한 연결을 획득하는 데 걸리는 최대 시간(밀리초). 기본값: 5000ms.

**socket-timeout-millis**
: 소켓 연결이 타임아웃될 때까지 두 데이터 패킷 사이의 최대 비활성 시간(밀리초). 기본값: 5000ms.

**connection-pool-size**
: 발신 연결을 위한 커넥션 풀의 크기. 기본값: 128.

**max-pooled-per-route**
: 호스트당 풀에 저장할 수 있는 연결의 최대 수. 기본값: 64.

**connection-ttl-millis**
: 최대 연결 수명(밀리초). 기본값: 설정 안 됨.

**max-connection-idle-time-millis**
: 유휴 연결이 커넥션 풀에 머무를 수 있는 최대 시간(밀리초). 유휴 연결은 백그라운드 정리 스레드에 의해 풀에서 제거됩니다. 이 옵션을 -1로 설정하면 이 검사를 비활성화합니다. 기본값: 900000.

**disable-cookies**
: 쿠키 캐싱을 활성화 또는 비활성화합니다. 기본값: true.

**allow-redirects**
: HTTP 리다이렉트 추종을 허용할지 여부. 기본값: false.
이 옵션은 더 이상 사용되지 않으며(deprecated), 하위 호환성을 위해서만 제공되고 향후 릴리스에서 제거될 예정입니다.
예를 들어 서버 측 요청 위조(SSRF, server-side request forgery)로 이어질 수 있는 리다이렉트를 방지하기 위해 `false`로 설정하는 것을 권장합니다.

**client-keystore**
: Java 키스토어(keystore) 파일의 파일 경로. 이 키스토어에는 mTLS용 클라이언트 인증서가 포함됩니다.

**client-keystore-password**
: 클라이언트 키스토어의 비밀번호. `client-keystore`가 설정된 경우 필수(REQUIRED)입니다.

**client-key-password**
: 클라이언트 개인 키의 비밀번호. client-keystore가 설정된 경우 필수(REQUIRED)입니다.

**proxy-mappings**
: 발신 HTTP 요청에 대한 프록시 구성을 지정합니다. 자세한 내용은 [발신 HTTP 요청에 대한 프록시 매핑](#발신-http-요청에-대한-프록시-매핑)을 참조하세요.

**disable-trust-manager**
: 발신 요청에 HTTPS가 필요하고 이 구성 옵션이 true로 설정된 경우, 트러스트스토어를 지정하지 않아도 됩니다. 이 설정은 개발 중에만 사용해야 하며 SSL 인증서 검증을 비활성화하므로 **프로덕션 환경에서는 절대 사용하지 마세요**. 기본값: false.

## 발신 HTTP 요청의 재시도 동작 구성

> **중요(IMPORTANT):** 발신 재시도 기간이 호출자의 타임아웃을 초과하지 않도록 하세요. 그렇지 않으면 호출자가 타임아웃되어 오류를 보는 동안 Keycloak은 백그라운드에서 계속 재시도할 수 있습니다.

Keycloak은 실패한 발신 HTTP 요청을 자동으로 재시도할 수 있습니다. 이는 일시적인 네트워크 오류나 일시적인 서비스 불가 상태를 처리하는 데 유용합니다. 재시도 동작은 기본적으로 비활성화되어 있으며 명시적으로 활성화해야 합니다.

다음은 재시도 구성 옵션입니다:

**max-retries**
: 실패한 HTTP 요청에 대한 최대 재시도 횟수. 재시도를 비활성화하려면 0으로 설정합니다. 기본값: 0.

> **참고(NOTE):** 이미 전송된 요청(GET 및 POST와 같은 일반적인 메서드)에 대한 재시도는 항상 활성화됩니다. 재시도 수행 여부를 제어하려면 `max-retries`를 사용하세요.

**initial-backoff-millis**
: 첫 번째 재시도 시도 전의 초기 백오프(backoff) 시간(밀리초). 기본값: 1000.

**backoff-multiplier**
: 재시도 사이의 지수 백오프(exponential backoff)에 대한 배수. 예를 들어, 초기 백오프가 1000ms이고 배수가 2.0인 경우 재시도 지연 시간은 1000ms, 2000ms, 4000ms 등이 됩니다. 기본값: 2.0.

**use-jitter**
: 여러 클라이언트가 동시에 재시도할 때 동기화된 재시도 폭풍(retry storm)을 방지하기 위해 백오프 시간에 지터(jitter)를 적용할지 여부. 기본값: true.

**jitter-factor**
: 백오프 시간에 적용할 지터 계수. 값이 0.5이면 실제 백오프 시간이 계산된 지수 백오프 시간의 50%에서 150% 사이가 됩니다. 기본값: 0.5.

재시도 동작 활성화 예:

```bash
bin/kc.[sh|bat] start --spi-connections-http-client-default-max-retries=3 \
  --spi-connections-http-client-default-initial-backoff-millis=1000 \
  --spi-connections-http-client-default-backoff-multiplier=2.0
```

이 예에서 Keycloak은 실패한 HTTP 요청을 최대 3회까지 재시도하며, 1000ms에서 시작하여 각 재시도마다 두 배로 증가하는 지수 백오프를 사용합니다.

> **참고(NOTE):** 재시도 동작은 OCSP 검증, ID 공급자(identity provider) 통신 및 기타 외부 서비스 호출을 포함하여 Keycloak이 수행하는 모든 발신 HTTP 요청에 적용됩니다.

## 발신 HTTP 요청에 대한 프록시 매핑

발신 요청이 프록시를 사용하도록 구성하려면 다음과 같은 표준 프록시 환경 변수를 사용하여 프록시 매핑을 구성할 수 있습니다: `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`.

- `HTTP_PROXY` 및 `HTTPS_PROXY` 변수는 발신 HTTP 요청에 사용되는 프록시 서버를 나타냅니다. Keycloak은 두 변수를 구별하지 않습니다. 두 변수를 모두 정의하면 프록시 서버가 실제로 사용하는 스킴(scheme)에 관계없이 `HTTPS_PROXY`가 우선합니다.
- `NO_PROXY` 변수는 프록시를 사용하지 않아야 하는 호스트명의 쉼표로 구분된 목록을 정의합니다. 지정한 각 호스트명에 대해 해당 하위 도메인도 프록시 사용에서 제외됩니다.

환경 변수는 소문자 또는 대문자로 지정할 수 있습니다. 소문자가 우선합니다. 예를 들어, `HTTP_PROXY`와 `http_proxy`를 모두 정의한 경우 `http_proxy`가 사용됩니다.

프록시 매핑 및 환경 변수 예:

```
HTTPS_PROXY=https://www-proxy.acme.com:8080
NO_PROXY=google.com,login.facebook.com
```

이 예에서 다음 결과가 발생합니다:

- 모든 발신 요청은 google.com 또는 auth.google.com과 같은 google.com의 하위 도메인에 대한 요청을 제외하고 프록시 `https://www-proxy.acme.com:8080`을 사용합니다.
- login.facebook.com과 모든 하위 도메인은 정의된 프록시를 사용하지 않지만, groups.facebook.com은 login.facebook.com의 하위 도메인이 아니기 때문에 프록시를 사용합니다.

## 정규식을 사용한 프록시 매핑

프록시 매핑에 환경 변수를 사용하는 대신, Keycloak이 보내는 발신 요청에 대한 프록시 매핑의 쉼표로 구분된 목록을 구성할 수 있습니다. 프록시 매핑은 정규식(regex) 기반 호스트명 패턴과 proxy-uri로 구성되며, `hostname-pattern;proxy-uri` 형식을 사용합니다.

예를 들어, 다음 정규식을 고려하세요:

```
.*\.(google|googleapis)\.com
```

다음 명령을 입력하여 정규식 기반 호스트명 패턴을 적용합니다:

```bash
bin/kc.[sh|bat] start --spi-connections-http-client--default--proxy-mappings='.*\\.(google|googleapis)\\.com;http://www-proxy.acme.com:8080'
```

매핑 배열을 파싱하는 데 마이크로프로파일(micro-profile) 구성이 사용되기 때문에 백슬래시 문자 `\`가 다시 이스케이프 처리됩니다.

발신 HTTP 요청에 대한 프록시를 결정하기 위해 다음이 수행됩니다:

- 대상 호스트명이 구성된 모든 호스트명 패턴과 대조됩니다.
- 첫 번째로 일치하는 패턴의 proxy-uri가 사용됩니다.
- 구성된 패턴 중 호스트명과 일치하는 것이 없으면 프록시가 사용되지 않습니다.

프록시 서버에 인증이 필요한 경우 `username:password@` 형식으로 프록시 사용자의 자격 증명을 포함하세요. 예:

```
.*\.(google|googleapis)\.com;http://proxyuser:password@www-proxy.acme.com:8080
```

프록시 매핑에 대한 정규식 예:

```
# Google API에 대한 모든 요청은 http://www-proxy.acme.com:8080을 프록시로 사용
.*\.(google|googleapis)\.com;http://www-proxy.acme.com:8080

# 내부 시스템에 대한 모든 요청은 프록시를 사용하지 않음
.*\.acme\.com;NO_PROXY

# 다른 모든 요청은 http://fallback:8080을 프록시로 사용
.*;http://fallback:8080
```

이 예에서 다음이 수행됩니다:

- proxy-uri에 특수 값 NO_PROXY가 사용되어 연관된 호스트명 패턴과 일치하는 호스트에 대해 프록시가 사용되지 않음을 의미합니다.
- 캐치올(catch-all) 패턴이 프록시 매핑의 마지막에 위치하여 모든 발신 요청에 대한 기본 프록시를 제공합니다.

## 관련 옵션

|  | _유형_ 또는 값 | 기본값 |
|---|---|---|
| **`truststore-kubernetes-enabled`**<br><br>활성화된 경우, 컨테이너 환경에서 실행 시 서버가 "/var/run/secrets/kubernetes.io/serviceaccount/ca.crt"의 기본 Kubernetes 서비스 계정 CA 인증서와 "/var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt"의 OpenShift 서비스 CA 인증서를 자동으로 포함합니다.<br><br>**CLI:** `--truststore-kubernetes-enabled`<br>**Env:** `KC_TRUSTSTORE_KUBERNETES_ENABLED` | `true`, `false` | `true` |
| **`truststore-paths`**<br><br>시스템 트러스트스토어로 사용될 pkcs12(p12, pfx 또는 pkcs12 파일 확장자), PEM 파일 또는 해당 파일이 포함된 디렉터리의 목록.<br><br>**CLI:** `--truststore-paths`<br>**Env:** `KC_TRUSTSTORE_PATHS` | _List_ |  |
