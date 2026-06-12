---
source: https://www.keycloak.org/server/management-interface
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 관리 인터페이스(Management Interface) 구성
> 원문 제목(EN): Configuring the Management Interface
> 원문: https://www.keycloak.org/server/management-interface

메트릭(metrics) 및 헬스 체크(health check)와 같은 엔드포인트를 위한 Keycloak의 관리 인터페이스를 구성합니다.

관리 인터페이스(management interface)는 기본 HTTP 서버와는 다른 HTTP 서버를 통해 관리 엔드포인트에 접근할 수 있도록 합니다.
이를 통해 `/metrics` 또는 `/health`와 같은 엔드포인트를 외부로부터 숨길 수 있으며, 결과적으로 보안이 강화됩니다.
특정 관리 포트를 외부에 노출하지 않을 수 있는 Kubernetes 환경에서 가장 큰 이점을 얻을 수 있습니다.

## 관리 인터페이스 구성

관리 인터페이스는 해당 인터페이스에 노출되는 항목이 있을 때 활성화됩니다.
메트릭과 헬스가 활성화된 경우, `/metrics` 및 `/health`와 같은 관리 엔드포인트는 기본 관리 포트인 `9000`에 노출됩니다.
관리 인터페이스는 다양한 옵션을 제공하며 완전히 구성할 수 있습니다.

> **참고(NOTE):** 관리 인터페이스 속성이 명시적으로 설정되지 않은 경우, 해당 값은 기본 HTTP 서버로부터 자동으로 상속됩니다.

### 포트(Port)

관리 인터페이스의 포트를 변경하려면 Keycloak 옵션 `http-management-port`를 사용할 수 있습니다.

### 상대 경로(Relative path)

관리 엔드포인트의 접두사 경로가 다를 수 있으므로, 관리 인터페이스의 상대 경로를 변경할 수 있습니다.
Keycloak 옵션 `http-management-relative-path`를 통해 설정할 수 있습니다.

예를 들어, CLI 옵션 `--http-management-relative-path=/management`를 설정하면 메트릭 및 헬스 엔드포인트는 `/management/metrics` 및 `/management/health` 경로에서 접근할 수 있습니다.

상대 경로가 지정된 경우, 사용자는 Keycloak이 호스팅되는 경로로 자동으로 **리다이렉트(redirected)**됩니다.
즉, 상대 경로가 `/management`로 설정되어 있고 사용자가 `localhost:9000/`에 접근하면, 해당 페이지는 `localhost:9000/management`로 리다이렉트됩니다.

> **참고(NOTE):** 값을 명시적으로 설정하지 않으면 `http-relative-path` 속성의 값이 사용됩니다. 예를 들어, CLI 옵션 `--http-relative-path=/auth`를 설정하면 이러한 엔드포인트는 `/auth/metrics` 및 `/auth/health` 경로에서 접근할 수 있습니다.

### TLS 지원

기본 Keycloak 서버에 TLS가 설정된 경우, 기본적으로 관리 인터페이스도 HTTPS를 통해 접근할 수 있습니다.
관리 인터페이스는 메인 서버처럼 HTTP와 HTTPS를 동시에 실행할 수 없으며, 하나만 실행할 수 있습니다.

> **참고(NOTE):** 관리 인터페이스에서 HTTPS를 사용하지 않으려면 `http-management-scheme` 옵션을 `http`로 설정할 수 있습니다.

접두사 `https-management-*`가 붙은 Keycloak 관리 인터페이스 전용 옵션들은 관리 HTTP 서버에 대한 다양한 TLS 매개변수를 설정하기 위해 제공됩니다. 이 옵션들은 메인 HTTP 서버의 해당 옵션과 유사하게 동작하며, 자세한 내용은 [TLS 구성](https://www.keycloak.org/server/enabletls)을 참조하십시오.
이러한 옵션이 명시적으로 설정되지 않은 경우, TLS 매개변수는 기본 HTTP 서버로부터 상속됩니다.

### 관리 인터페이스 비활성화

관리 인터페이스에 노출되는 항목이 없으면 자동으로 비활성화됩니다.
현재 헬스 체크와 메트릭만이 관리 인터페이스에 노출됩니다.
관리 인터페이스에서 이들을 노출하지 않으려면 Keycloak 속성 `legacy-observability-interface`를 `true`로 설정하십시오.

> **경고(WARNING):** 헬스 및 메트릭 엔드포인트를 기본 서버에 노출하는 것은 보안상 권장되지 않으며, 항상 관리 인터페이스를 사용해야 합니다. `legacy-observability-interface` 옵션은 더 이상 사용되지 않으며(deprecated) 향후 릴리스에서 제거될 예정입니다. 이 옵션은 마이그레이션을 위한 추가 시간을 확보하기 위해서만 존재합니다.

## 관련 옵션

|  | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`http-management-health-enabled`** (빌드 시점 옵션)<br><br>헬스 엔드포인트를 관리 인터페이스에 노출할지 여부입니다.<br><br>false이면, 헬스 엔드포인트는 메인 인터페이스에 노출됩니다.<br><br>**CLI:** `--http-management-health-enabled`<br>**Env:** `KC_HTTP_MANAGEMENT_HEALTH_ENABLED`<br><br>헬스가 활성화된 경우에만 사용 가능 | `true`, `false` | `true` |
| **`http-management-port`**<br><br>관리 인터페이스의 포트입니다.<br><br>관리 인터페이스에 노출되는 항목이 있을 때만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br><br>**CLI:** `--http-management-port`<br>**Env:** `KC_HTTP_MANAGEMENT_PORT` | *Integer* | `9000` |
| **`http-management-relative-path`** (빌드 시점 옵션)<br><br>관리 인터페이스에서 리소스를 제공하기 위한 `/` 기준 상대 경로를 설정합니다.<br><br>경로는 `/`로 시작해야 합니다. 지정하지 않으면 HTTP 옵션에서 값을 상속합니다. 관리 인터페이스에 노출되는 항목이 있을 때만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br><br>**CLI:** `--http-management-relative-path`<br>**Env:** `KC_HTTP_MANAGEMENT_RELATIVE_PATH` | *String* | `/` |
| **`http-management-scheme`**<br><br>관리 인터페이스 스킴(scheme)을 구성합니다.<br><br>`inherited`인 경우, 관리 인터페이스는 메인 인터페이스의 HTTPS 설정을 상속합니다. `http`인 경우, 관리 인터페이스는 HTTP를 통해 접근할 수 있으며 HTTPS 설정을 상속하지 않고 HTTPS로 구성할 수 없습니다.<br><br>**CLI:** `--http-management-scheme`<br>**Env:** `KC_HTTP_MANAGEMENT_SCHEME` | `http`, `inherited` | `inherited` |
| **`https-management-certificate-file`**<br><br>관리 서버의 PEM 형식 서버 인증서 또는 인증서 체인 파일 경로입니다.<br><br>지정하지 않으면 HTTP 옵션에서 값을 상속합니다. 관리 인터페이스에 노출되는 항목이 있을 때만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br><br>**CLI:** `--https-management-certificate-file`<br>**Env:** `KC_HTTPS_MANAGEMENT_CERTIFICATE_FILE`<br><br>http-management-scheme이 inherited인 경우에만 사용 가능 | *File* |  |
| **`https-management-certificate-key-file`**<br><br>관리 서버의 PEM 형식 개인 키 파일 경로입니다.<br><br>지정하지 않으면 HTTP 옵션에서 값을 상속합니다. 관리 인터페이스에 노출되는 항목이 있을 때만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br><br>**CLI:** `--https-management-certificate-key-file`<br>**Env:** `KC_HTTPS_MANAGEMENT_CERTIFICATE_KEY_FILE`<br><br>http-management-scheme이 inherited인 경우에만 사용 가능 | *File* |  |
| **`https-management-certificates-reload-period`**<br><br>관리 서버의 `https-management-*` 옵션에서 참조하는 키 스토어(key store), 트러스트 스토어(trust store) 및 인증서 파일을 다시 로드하는 간격입니다.<br><br>ISO 8601 기간 값, 초 단위 정수, 또는 [ms, h, m, s, d] 중 하나가 뒤에 붙은 정수를 사용할 수 있습니다. 30초보다 커야 합니다. 비활성화하려면 -1을 사용하십시오. 지정하지 않으면 HTTP 옵션에서 값을 상속합니다. 관리 인터페이스에 노출되는 항목이 있을 때만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br><br>**CLI:** `--https-management-certificates-reload-period`<br>**Env:** `KC_HTTPS_MANAGEMENT_CERTIFICATES_RELOAD_PERIOD`<br><br>http-management-scheme이 inherited인 경우에만 사용 가능 | *String* | `1h` |
| **`https-management-client-auth`** (빌드 시점 옵션)<br><br>클라이언트 인증을 요구하거나 요청하도록 관리 인터페이스를 구성합니다.<br><br>지정하지 않으면 HTTP 옵션에서 값을 상속합니다. 관리 인터페이스에 노출되는 항목이 있을 때만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br><br>**CLI:** `--https-management-client-auth`<br>**Env:** `KC_HTTPS_MANAGEMENT_CLIENT_AUTH` | `none`, `request`, `required` | `none` |
| **`https-management-key-store-file`**<br><br>관리 서버의 인증서 정보를 별도 파일 대신 보관하는 키 스토어입니다.<br><br>지정하지 않으면 HTTP 옵션에서 값을 상속합니다. 관리 인터페이스에 노출되는 항목이 있을 때만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br><br>**CLI:** `--https-management-key-store-file`<br>**Env:** `KC_HTTPS_MANAGEMENT_KEY_STORE_FILE`<br><br>http-management-scheme이 inherited인 경우에만 사용 가능 | *File* |  |
| **`https-management-key-store-password`**<br><br>관리 서버의 키 스토어 파일 암호입니다.<br><br>지정하지 않으면 HTTP 옵션에서 값을 상속합니다. 관리 인터페이스에 노출되는 항목이 있을 때만 관련됩니다 - 자세한 내용은 가이드를 참조하십시오.<br><br>**CLI:** `--https-management-key-store-password`<br>**Env:** `KC_HTTPS_MANAGEMENT_KEY_STORE_PASSWORD`<br><br>http-management-scheme이 inherited인 경우에만 사용 가능 | *String* | `password` |
| **`legacy-observability-interface`** (빌드 시점 옵션)<br><br>메트릭/헬스 엔드포인트를 메인 HTTP 서버에 노출할지 여부입니다 (권장하지 않음).<br><br>true로 설정하면 관리 인터페이스가 비활성화됩니다.<br><br>**CLI:** `--legacy-observability-interface`<br>**Env:** `KC_LEGACY_OBSERVABILITY_INTERFACE`<br><br>**더 이상 사용되지 않음(DEPRECATED).** | `true`, `false` | `false` |
