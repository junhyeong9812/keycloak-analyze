---
source: https://www.keycloak.org/server/enabletls
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# TLS 구성하기
> 원문 제목(EN): Configuring TLS
> 원문: https://www.keycloak.org/server/enabletls

수신 및 발신 요청에 사용할 Keycloak의 HTTPS 인증서를 구성합니다.

전송 계층 보안(Transport Layer Security, 약칭: TLS)은 보안 채널을 통해 데이터를 교환하는 데 있어 매우 중요합니다. 프로덕션 환경에서는 Keycloak 엔드포인트를 HTTP로 노출해서는 안 됩니다. Keycloak이 다른 애플리케이션과 주고받는 데이터의 핵심은 민감한 정보이기 때문입니다. 이 가이드에서는 Keycloak이 HTTPS/TLS를 사용하도록 구성하는 방법을 설명합니다.

Keycloak은 PEM 형식의 파일 또는 Java Keystore를 사용하여 필요한 인증서 인프라를 로드하도록 구성할 수 있습니다. 두 가지 방법이 모두 구성된 경우, PEM 파일이 Java Keystore보다 우선합니다.

## PEM 형식으로 인증서 제공하기

PEM 형식의 인증서 파일과 개인 키 파일 쌍을 사용하는 경우, 다음 명령을 실행하여 Keycloak이 해당 파일들을 사용하도록 구성합니다:

```bash
bin/kc.[sh|bat] start --https-certificate-file=/path/to/certfile.pem --https-certificate-key-file=/path/to/keyfile.pem
```

Keycloak은 이 파일들로부터 메모리 내 키 저장소(keystore)를 생성하고, 이후 해당 키 저장소를 사용합니다.

## Keystore 제공하기

키 저장소 파일이 명시적으로 구성되지 않고 `http-enabled`가 false로 설정된 경우, Keycloak은 `conf/server.keystore` 파일을 찾습니다.

또는 다음 명령을 실행하여 기존 키 저장소를 사용할 수 있습니다:

```bash
bin/kc.[sh|bat] start --https-key-store-file=/path/to/existing-keystore-file
```

키 저장소에서 인식되는 파일 확장자:

- `.p12`, `.pkcs12`, `.pfx` — pkcs12 파일
- `.jks`, `.keystore` — jks 파일
- `.key`, `.crt`, `.pem` — pem 파일

키 저장소의 파일 확장자가 파일 유형과 일치하지 않는 경우, `https-key-store-type` 옵션도 설정해야 합니다.

### Keystore 비밀번호 설정하기

`https-key-store-password` 옵션을 사용하여 키 저장소에 보안 비밀번호를 설정할 수 있습니다:

```bash
bin/kc.[sh|bat] start --https-key-store-password=<value>
```

비밀번호를 설정하지 않으면 기본 비밀번호인 `password`가 사용됩니다.

#### 자격 증명 보안

CLI를 사용하거나 `conf/keycloak.conf` 파일에 추가하는 방식으로 비밀번호를 평문으로 설정하는 것은 피하십시오. 대신 볼트(vault) / 마운트된 시크릿(mounted secret) 사용과 같은 좋은 관행을 따르십시오. 자세한 내용은 [볼트 사용하기](https://www.keycloak.org/server/vault) 및 [프로덕션용 Keycloak 구성](https://www.keycloak.org/server/configuration-production)을 참조하십시오.

## TLS 프로토콜 구성하기

기본적으로 Keycloak은 더 이상 사용되지 않는(deprecated) TLS 프로토콜을 활성화하지 않습니다. 클라이언트가 더 이상 사용되지 않는 프로토콜만 지원하는 경우, 클라이언트를 업그레이드하는 것을 고려하십시오. 그러나 임시 해결 방법으로, 다음 명령을 실행하여 더 이상 사용되지 않는 프로토콜을 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] start --https-protocols=<protocol>[,<protocol>]
```

예를 들어 TLSv1.3만 활성화하려면 다음과 같은 명령을 사용합니다: `kc.sh start --https-protocols=TLSv1.3`.

## HTTPS 포트 변경하기

Keycloak은 포트 `8443`에서 HTTPS 트래픽을 수신합니다. 이 포트를 변경하려면 다음 명령을 사용합니다:

```bash
bin/kc.[sh|bat] start --https-port=<port>
```

## 인증서 및 키 재로드(Certificate and Key Reloading)

기본적으로 Keycloak은 `https-*` 옵션에 지정된 인증서, 키, 키 저장소를 매 시간마다 재로드합니다. 서버 키를 자주 교체해야 하는 환경에서 서버를 재시작하지 않고도 키 교체가 가능합니다. `https-certificates-reload-period` 옵션을 통해 기본값을 재정의할 수 있습니다. 이 옵션은 `https-*` 옵션에서 참조하는 키 저장소, 트러스트 저장소(trust store), 인증서 파일을 재로드하는 간격을 설정합니다. 값은 java.time.Duration 값, 초 단위의 정수, 또는 정수 뒤에 시간 단위 [`ms`, `h`, `m`, `s`, `d`] 중 하나를 붙인 형식으로 지정할 수 있습니다. 반드시 30초보다 커야 합니다. `-1`을 사용하면 비활성화됩니다.

## 관련 옵션

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`http-enabled`**<br>HTTP 리스너를 활성화합니다.<br>개발 모드에서는 기본적으로 활성화됩니다. 서버 앞에 TLS 종료 프록시(TLS termination proxy)가 있지 않는 한 프로덕션에서는 일반적으로 활성화하지 않습니다.<br>**CLI:** `--http-enabled`<br>**Env:** `KC_HTTP_ENABLED` | `true`, `false` | `false` |
| **`https-certificate-file`**<br>PEM 형식의 서버 인증서 또는 인증서 체인(certificate chain)의 파일 경로입니다.<br>**CLI:** `--https-certificate-file`<br>**Env:** `KC_HTTPS_CERTIFICATE_FILE` | *File* | |
| **`https-certificate-key-file`**<br>PEM 형식의 개인 키 파일 경로입니다.<br>**CLI:** `--https-certificate-key-file`<br>**Env:** `KC_HTTPS_CERTIFICATE_KEY_FILE` | *File* | |
| **`https-certificates-reload-period`**<br>`https-*` 옵션에서 참조하는 키 저장소, 트러스트 저장소, 인증서 파일을 재로드하는 간격입니다.<br>ISO 8601 duration 값, 초 단위의 정수, 또는 정수 뒤에 [ms, h, m, s, d] 중 하나를 붙인 형식으로 지정할 수 있습니다. 반드시 30초보다 커야 합니다. 비활성화하려면 -1을 사용합니다.<br>**CLI:** `--https-certificates-reload-period`<br>**Env:** `KC_HTTPS_CERTIFICATES_RELOAD_PERIOD` | *String* | `1h` |
| **`https-cipher-suites`**<br>사용할 암호화 스위트(cipher suites)입니다.<br>지정하지 않으면 합리적인 기본값이 선택됩니다.<br>**CLI:** `--https-cipher-suites`<br>**Env:** `KC_HTTPS_CIPHER_SUITES` | *String* | |
| **`https-key-store-file`**<br>별도의 파일을 지정하는 대신 인증서 정보를 보관하는 키 저장소입니다.<br>**CLI:** `--https-key-store-file`<br>**Env:** `KC_HTTPS_KEY_STORE_FILE` | *File* | |
| **`https-key-store-password`**<br>키 저장소 파일의 비밀번호입니다.<br>**CLI:** `--https-key-store-password`<br>**Env:** `KC_HTTPS_KEY_STORE_PASSWORD` | *String* | `password` |
| **`https-key-store-type`**<br>키 저장소 파일의 유형입니다.<br>지정하지 않으면 파일 확장자에 따라 유형이 자동으로 감지됩니다. `fips-mode`가 `strict`로 설정되어 있고 값이 지정되지 않은 경우, 기본값은 `BCFKS`입니다.<br>**CLI:** `--https-key-store-type`<br>**Env:** `KC_HTTPS_KEY_STORE_TYPE` | *String* | |
| **`https-port`**<br>사용할 HTTPS 포트입니다.<br>**CLI:** `--https-port`<br>**Env:** `KC_HTTPS_PORT` | *Integer* | `8443` |
| **`https-protocols`**<br>명시적으로 활성화할 프로토콜 목록입니다.<br>JRE / 보안 구성에서 지원되지 않는 값은 자동으로 무시됩니다.<br>**CLI:** `--https-protocols`<br>**Env:** `KC_HTTPS_PROTOCOLS` | `TLSv1.3`, `TLSv1.2`, 또는 any | `TLSv1.3,TLSv1.2` |

### 관리 서버(Management server)

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`https-management-certificate-file`**<br>관리 서버용 PEM 형식의 서버 인증서 또는 인증서 체인의 파일 경로입니다.<br>지정하지 않으면 HTTP 옵션에서 값이 상속됩니다. 관리 인터페이스에 무언가가 노출된 경우에만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br>**CLI:** `--https-management-certificate-file`<br>**Env:** `KC_HTTPS_MANAGEMENT_CERTIFICATE_FILE`<br>*`http-management-scheme`이 inherited일 때만 사용 가능* | *File* | |
| **`https-management-certificate-key-file`**<br>관리 서버용 PEM 형식의 개인 키 파일 경로입니다.<br>지정하지 않으면 HTTP 옵션에서 값이 상속됩니다. 관리 인터페이스에 무언가가 노출된 경우에만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br>**CLI:** `--https-management-certificate-key-file`<br>**Env:** `KC_HTTPS_MANAGEMENT_CERTIFICATE_KEY_FILE`<br>*`http-management-scheme`이 inherited일 때만 사용 가능* | *File* | |
| **`https-management-certificates-reload-period`**<br>관리 서버의 `https-management-*` 옵션에서 참조하는 키 저장소, 트러스트 저장소, 인증서 파일을 재로드하는 간격입니다.<br>ISO 8601 duration 값, 초 단위의 정수, 또는 정수 뒤에 [ms, h, m, s, d] 중 하나를 붙인 형식으로 지정할 수 있습니다. 반드시 30초보다 커야 합니다. 비활성화하려면 -1을 사용합니다. 지정하지 않으면 HTTP 옵션에서 값이 상속됩니다. 관리 인터페이스에 무언가가 노출된 경우에만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br>**CLI:** `--https-management-certificates-reload-period`<br>**Env:** `KC_HTTPS_MANAGEMENT_CERTIFICATES_RELOAD_PERIOD`<br>*`http-management-scheme`이 inherited일 때만 사용 가능* | *String* | `1h` |
| **`https-management-key-store-file`**<br>관리 서버용으로 별도의 파일을 지정하는 대신 인증서 정보를 보관하는 키 저장소입니다.<br>지정하지 않으면 HTTP 옵션에서 값이 상속됩니다. 관리 인터페이스에 무언가가 노출된 경우에만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br>**CLI:** `--https-management-key-store-file`<br>**Env:** `KC_HTTPS_MANAGEMENT_KEY_STORE_FILE`<br>*`http-management-scheme`이 inherited일 때만 사용 가능* | *File* | |
| **`https-management-key-store-password`**<br>관리 서버용 키 저장소 파일의 비밀번호입니다.<br>지정하지 않으면 HTTP 옵션에서 값이 상속됩니다. 관리 인터페이스에 무언가가 노출된 경우에만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br>**CLI:** `--https-management-key-store-password`<br>**Env:** `KC_HTTPS_MANAGEMENT_KEY_STORE_PASSWORD`<br>*`http-management-scheme`이 inherited일 때만 사용 가능* | *String* | `password` |
