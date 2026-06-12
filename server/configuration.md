---
source: https://www.keycloak.org/server/configuration
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# Keycloak 구성하기
> 원문 제목(EN): Configuring Keycloak
> 원문: https://www.keycloak.org/server/configuration

이 가이드는 Keycloak의 구성 방법과 선호하는 구성을 시작하고 적용하는 방법을 설명합니다. 또한 더 빠른 시작과 낮은 메모리 사용량을 위해 Keycloak을 최적화하는 구성 지침도 포함합니다.

## Keycloak의 구성 소스(Configuring sources)

Keycloak은 네 가지 소스에서 구성을 로드하며, 아래에 적용 순서대로 나열되어 있습니다.

1. 커맨드라인 파라미터(Command-line parameters)
2. 환경 변수(Environment variables)
3. `conf/keycloak.conf` 파일 또는 사용자가 생성한 구성 파일에 정의된 옵션
4. 사용자가 생성한 Java KeyStore 파일에 정의된 민감한 옵션

한 옵션이 여러 소스에 설정된 경우, 목록에서 먼저 나오는 소스의 값이 해당 옵션의 값을 결정합니다. 예를 들어, 커맨드라인 파라미터로 설정된 옵션의 값은 동일한 옵션에 대한 환경 변수보다 높은 우선순위를 가집니다.

### 예시: db-url-host 파라미터 구성

다음 예시는 `db-url` 값이 네 가지 구성 소스에서 어떻게 설정되는지 보여줍니다:

| 소스 | 형식 |
|------|------|
| 커맨드라인 파라미터 | `--db-url=cliValue` |
| 환경 변수 | `KC_DB_URL=envVarValue` |
| 구성 파일 | `db-url=confFileValue` |
| Java KeyStore 파일 | `kc.db-url=keystoreValue` |

적용 우선순위에 따라, 시작 시 사용되는 값은 커맨드라인이 가장 높은 우선순위를 가지므로 `cliValue`입니다.

`--db-url=cliValue`가 사용되지 않았다면, 적용되는 값은 `KC_DB_URL=envVarValue`가 됩니다. 커맨드라인이나 환경 변수 중 어느 것도 값을 적용하지 않았다면 `db-url=confFileValue`가 사용됩니다. 이전 값들 중 어느 것도 적용되지 않았다면, 사용 가능한 구성 소스 중 가장 낮은 우선순위이므로 `kc.db-url=keystoreValue` 값이 사용됩니다.

Keycloak 구성 옵션은 종종 하위 수준의 Quarkus 또는 spi 옵션에 매핑됩니다. 이를 각각 1급(first-class) 구성과 2급(second-class) 구성이라고 합니다. 2급 옵션을 사용하는 경우를 알려주는 시작 경고(startup warnings)가 있습니다. 예를 들어 `quarkus.http.port`를 직접 사용하려 하면 `kc.http-port`를 사용하라는 경고가 표시됩니다.

## 구성 형식(Formats for configuration)

구성은 *소스별 통합(unified-per-source)* 형식을 사용하며, 이를 통해 하나의 구성 소스에서 다른 소스로 키/값 쌍을 쉽게 변환할 수 있습니다. 이 형식은 spi 옵션에도 적용됩니다.

**커맨드라인 파라미터 형식**
커맨드라인 값은 `--<key-with-dashes>=<value>` 형식을 사용합니다. 일부 값에는 `-<abbreviation>=<value>` 단축 형식도 존재합니다.

**환경 변수 형식**
환경 변수 값은 대문자로 된 `KC_<key_with_underscores>=<value>` 형식을 사용합니다. 또는 `$` 문자가 포함된 값을 보존하기 위해 `KC_` 대신 `KCRAW_` 접두사를 사용할 수 있습니다. [KCRAW_ 접두사로 리터럴 값 보존하기](#kcraw_-접두사로-리터럴-값-보존하기)를 참조하세요.

**구성 파일 형식**
구성 파일에 들어가는 값은 `<key-with-dashes>=<value>` 형식을 사용합니다.

**KeyStore 구성 파일 형식**
KeyStore 구성 파일에 들어가는 값은 `kc.<key-with-dashes>` 형식을 사용합니다. `<value>`는 KeyStore에 저장된 패스워드입니다.

각 구성 가이드 끝부분에서 *관련 옵션(Relevant options)* 항목을 찾을 수 있으며, 여기서 적용 가능한 구성 형식이 정의됩니다. 모든 구성 옵션은 [모든 구성(All configuration)](https://www.keycloak.org/server/all-config)을 참조하세요. 사용 사례에 맞는 구성 소스와 형식을 선택하세요.

### 예시 - 구성 소스에 따른 대체 형식

다음 예시는 세 가지 구성 소스에 대한 `db-url-host`의 구성 형식을 보여줍니다:

커맨드라인 파라미터:
```bash
bin/kc.[sh|bat] start --db-url-host=mykeycloakdb
```

환경 변수:
```
export KC_DB_URL_HOST=mykeycloakdb
```

conf/keycloak.conf:
```
db-url-host=mykeycloakdb
```

### 커맨드라인 파라미터의 형식

Keycloak에는 구성을 위한 많은 커맨드라인 파라미터가 내장되어 있습니다. 사용 가능한 구성 형식을 보려면 다음 명령을 입력하세요:

```bash
bin/kc.[sh|bat] start --help
```

또는 모든 서버 옵션은 [모든 구성(All configuration)](https://www.keycloak.org/server/all-config)을 참조하세요.

### 환경 변수 참조 형식

`${ENV_VAR}` 구문을 사용하여 `keycloak.conf` 파일 내에서 환경 변수의 특정 값을 참조하는 플레이스홀더(placeholder)를 사용할 수 있습니다:

```
db-url-host=${MY_DB_HOST}
```

환경 변수를 확인할 수 없는 경우 폴백(fallback) 값을 지정할 수 있습니다. 아래와 같이 `mydb` 앞에 `:`(콜론)을 사용하세요:

```bash
db-url-host=${MY_DB_HOST:mydb}
```

### 특정 구성 파일 포함 형식

기본적으로 서버는 항상 `conf/keycloak.conf` 파일에서 구성 옵션을 가져옵니다. 새로 설치하는 경우, 이 파일에는 프로덕션 환경에서 실행할 때 설정하려는 항목에 대한 아이디어로 주석 처리된 설정만 포함되어 있습니다.

`[-cf|--config-file]` 옵션을 사용하여 다음 명령으로 명시적인 구성 파일 위치를 지정할 수도 있습니다:

```bash
bin/kc.[sh|bat] --config-file=/path/to/myconfig.conf start
```

이 옵션을 설정하면 Keycloak은 `conf/keycloak.conf` 대신 지정된 파일에서 구성을 읽습니다.

### Java KeyStore 파일을 사용하여 민감한 옵션 설정

KeyStore 구성 소스(Keystore Configuration Source) 덕분에 `[--config-keystore]`와 `[--config-keystore-password]` 옵션을 사용하여 Java KeyStore에서 직접 속성을 로드할 수 있습니다. 선택적으로 `[--config-keystore-type]` 옵션을 사용하여 KeyStore 유형을 지정할 수 있습니다. 기본적으로 KeyStore 유형은 `PKCS12`입니다.

KeyStore의 시크릿(secrets)은 KeyStore 패스워드에서 키가 파생되는 `PBE`(패스워드 기반 암호화, password-based encryption) 키 알고리즘을 사용하여 저장해야 합니다. 다음 `keytool` 명령을 사용하여 그러한 KeyStore를 생성할 수 있습니다:

```bash
keytool -importpass -alias kc.db-password -keystore keystore.p12 -storepass keystorepass -storetype PKCS12 -v
```

명령 실행 후 **저장할 패스워드를 입력(Enter the password to be stored)** 하라는 프롬프트가 표시됩니다. 이는 위의 `kc.db-password` 속성의 값을 나타냅니다.

KeyStore가 생성되면 다음 파라미터를 사용하여 서버를 시작할 수 있습니다:

```bash
bin/kc.[sh|bat] start --config-keystore=/path/to/keystore.p12 --config-keystore-password=keystorepass --config-keystore-type=PKCS12
```

### 원시 Quarkus 속성 형식

대부분의 경우, 사용 가능한 구성 옵션으로 서버를 구성하기에 충분합니다. 그러나 Keycloak 구성에 없는 특정 동작이나 기능이 필요한 경우, 기반이 되는 Quarkus 프레임워크의 속성을 사용할 수 있습니다.

가능하다면 Quarkus 속성을 직접 사용하는 것은 피하세요. Keycloak에서 지원되지 않기 때문입니다. 꼭 필요한 경우, 먼저 [기능 향상 요청(enhancement request)](https://github.com/keycloak/keycloak/issues/new?assignees=&labels=kind%2Fenhancement%2Cstatus%2Ftriage&template=enhancement.yml)을 여는 것을 고려하세요. 이 방법은 사용자의 필요에 맞게 Keycloak 구성을 개선하는 데 도움이 됩니다.

기능 향상 요청이 불가능한 경우, 원시 Quarkus 속성을 사용하여 서버를 구성할 수 있습니다:

1. `conf` 디렉토리에 `quarkus.properties` 파일을 생성합니다.
2. 해당 파일에 필요한 속성을 정의합니다.

   [Quarkus 문서](https://quarkus.io/guides/all-config)에 정의된 Quarkus 확장(extensions) 중 [일부](https://github.com/keycloak/keycloak/blob/main/quarkus/runtime/pom.xml#L17)만 사용할 수 있습니다. 또한 Quarkus 속성에 대한 다음 차이점에 유의하세요:

   - [Quarkus 문서](https://quarkus.io/guides/all-config)에서 Quarkus 속성의 자물쇠 아이콘은 빌드 시간 속성을 나타냅니다. 이 속성을 적용하려면 `build` 명령을 실행합니다. build 명령에 대한 자세한 내용은 Keycloak 최적화에 관한 이후 섹션을 참조하세요.
   - Quarkus 가이드에서 속성에 자물쇠 아이콘이 없는 경우 Quarkus 및 Keycloak의 런타임 속성임을 나타냅니다.

Java KeyStore에 Quarkus 속성을 저장할 수도 있습니다.

### 값에서 특수 문자 사용

Keycloak은 구성 값 처리를 위해 Quarkus와 MicroProfile에 의존합니다. 값 표현식(value expressions)이 지원됨을 유의하세요. 예를 들어 `${some_key}`는 `some_key`의 값으로 평가됩니다.

표현식 평가를 비활성화하려면 `\` 문자가 이스케이프 문자로 작동합니다. 특히, `$` 문자가 표현식을 정의하는 것처럼 나타나거나 반복될 때 이스케이프에 사용해야 합니다. 예를 들어 구성 값을 `my$$password`로 하려면 `my\$\$password`를 사용하세요. `\` 문자는 대부분의 유닉스 셸을 사용하거나 속성 파일에 나타날 때 추가적인 이스케이프 또는 인용이 필요합니다. 예를 들어 bash 단일 따옴표는 단일 백슬래시를 보존합니다 `--db-password='my\$\$password'`. 또한 bash 이중 따옴표에서는 추가 백슬래시가 필요합니다 `--db-password="my\\$\\$password"`. 마찬가지로 속성 파일에서도 백슬래시 문자를 이스케이프해야 합니다: `kc.db-password=my\\$\\$password`

**Windows 관련 고려사항**
구성 값에서 Windows 파일 경로를 지정할 때도 백슬래시를 이스케이프해야 합니다. 예를 들어 경로 `C:\path\to\file`을 지정하려면 `C:\\path\\to\\file`로 작성해야 합니다. 또는 이스케이프가 필요 없는 슬래시를 사용할 수 있습니다: `C:/path/to/file`.

PowerShell에서 값에 쉼표 같은 특수 문자가 포함된 경우, 이중 따옴표 주위에 단일 따옴표를 사용하세요:

```bash
.\kc.bat start --log-level='"INFO,org.hibernate:debug"'
```

PowerShell은 따옴표를 다르게 처리합니다. 인용된 문자열을 `kc.bat` 스크립트에 전달하기 전에 해석하여 외부 따옴표 문자를 제거합니다. 따라서 값 구조를 보존하기 위해 추가적인 따옴표 레이어가 필요합니다. 그렇지 않으면 쉼표가 구분자로 해석됩니다. Windows CMD에서는 이중 따옴표를 직접 사용할 수 있습니다.

수동 이스케이프가 불가능한 경우(예: 시크릿 매니저가 패스워드를 주입하고 값을 제어할 수 없는 경우), 다음 섹션에 설명된 `KCRAW_` 접두사를 사용하세요.

### KCRAW_ 접두사로 리터럴 값 보존하기

구성 값을 설정할 때 Keycloak(SmallRye Config를 통해)은 `${some_key}`와 같은 표현식을 평가하고 `$$`를 `$`로 축소합니다. 이는 `$` 문자가 포함된 패스워드나 시크릿이 조용히 수정될 수 있음을 의미합니다. 위에서 설명한 `\` 이스케이프는 직접 제어하는 값에는 효과적이지만, 항상 실용적이지는 않습니다. 예를 들어 시크릿 매니저나 오케스트레이션 도구가 값을 주입하고 이스케이프 문자를 추가할 수 없는 경우입니다.

이런 경우, 값이 작성된 그대로 정확하게 보존되어야 하는 환경 변수에 대해 `KC_` 대신 `KCRAW_` 접두사를 사용하세요. Keycloak은 표현식 평가가 원래 값을 보존하도록 `KCRAW_` 값의 `$` 문자를 자동으로 이스케이프합니다.

```bash
# 표준 접두사 — 값이 표현식 평가에 의해 수정됩니다:
export KC_DB_PASSWORD='my$$pa$\{vault}word'
# 결과: "$$"는 "$"로 축소되고 "$\{vault}"는
# 표현식으로 평가되어 "my$paword" 또는 오류가 발생합니다

# Raw 접두사 — 값이 작성된 그대로 정확하게 보존됩니다:
export KCRAW_DB_PASSWORD='my$$pa$\{vault}word'
# 결과: 패스워드가 그대로 사용됩니다: my$$pa$\{vault}word
```

> **참고(NOTE):**
> - `KCRAW_` 접두사는 셸 인용 규칙이 `$`의 이스케이프를 불안정하게 만드는 환경 변수에만 적용됩니다. 다른 구성 소스는 자체 형식 이스케이프 메커니즘의 적용을 받으며, 해당 값은 여전히 표현식으로 처리됩니다.
> - 동일한 구성 키에 대해 `KC_<KEY>`와 `KCRAW_<KEY>` 모두를 설정할 수 없습니다. 둘 다 있으면 Keycloak이 시작에 실패하고 구성 오류를 보고합니다.
> - `$` 문자 이스케이프 외에, `KCRAW_` 변수는 `KC_` 변수와 동일하게 동작합니다: 동일한 키 매핑과 우선순위 규칙이 적용됩니다.

### 특수 문자가 있는 환경 변수 키 형식

구성 키의 영숫자가 아닌 문자는 해당 환경 변수 키에서 `_`로 변환해야 합니다.

환경 변수는 이름을 소문자로 변환하고 `_`를 `-`로 대체하여 일반 옵션 키로 다시 변환됩니다. 로깅 와일드카드는 예외로, 카테고리의 `_`는 `-` 대신 `.`으로 대체됩니다. 로깅 카테고리는 일반적으로 클래스/패키지 이름이며, `-`보다 `.`을 사용할 가능성이 더 높습니다.

> **경고(WARNING):** 환경 변수 키에서 옵션 키로의 자동 매핑은 의도한 키를 보존하지 못할 수 있습니다.

예를 들어 `kc.log-level-package.class_name`은 환경 변수 키 `KC_LOG_LEVEL_PACKAGE_CLASS_NAME`이 됩니다. 로깅 카테고리의 `_`가 `.`으로 대체되기 때문에 이는 자동으로 `kc.log-level-package.class.name`으로 매핑됩니다. 안타깝게도 이는 `kc.log-level-package.class_name`의 의도와 일치하지 않습니다.

이 경우 몇 가지 옵션이 있습니다:

- `keycloak.conf` 파일에 선택한 환경 변수를 참조하는 항목을 만드세요. 예: `kc.log-level-package.class_name=${CLASS_NAME_LEVEL}`. 환경 변수 참조에 대한 자세한 내용은 [환경 변수 참조 형식](#환경-변수-참조-형식)을 참조하세요.
- 또는 `keycloak.conf` 수정이 어려운 상황에서는 환경 변수 쌍 `KC_UNIQUEIFIER=value`와 `KCKEY_UNIQUEIFIER=key`를 사용할 수 있습니다. 예: `KC_MYKEY=debug`와 `KCKEY_MYKEY=log-level-package.class_name`, 또는 `KC_LOG_LEVEL_PACKAGE_CLASS_NAME=debug`와 `KCKEY_LOG_LEVEL_PACKAGE_CLASS_NAME=log-level-package.class_name`

## Keycloak 시작하기(Starting Keycloak)

Keycloak은 `개발 모드(development mode)` 또는 `프로덕션 모드(production mode)`로 시작할 수 있습니다. 각 모드는 의도된 환경에 맞는 서로 다른 기본값을 제공합니다.

### 개발 모드로 Keycloak 시작하기

개발 모드는 Keycloak을 처음 사용해 보고 빠르게 실행하기 위한 것입니다. 이 모드는 새 Keycloak 테마 개발과 같이 개발자에게 편리한 기본값을 제공합니다.

> **참고(NOTE):** 기본적으로 Windows Subsystem For Linux에서 개발 모드로 Keycloak을 시작하면 서버가 모든 네트워크 주소(`0.0.0.0`)에 바인딩됩니다. 즉, 네트워크의 다른 컴퓨터에서 인스턴스에 접근할 수 있습니다.

개발 모드로 시작하려면 다음 명령을 입력하세요:

```bash
bin/kc.[sh|bat] start-dev
```

**기본값(Defaults)**

개발 모드는 다음과 같은 기본 구성을 설정합니다:

- HTTP가 활성화됩니다
- 엄격한 호스트명(hostname) 확인이 비활성화됩니다
- 캐시가 로컬로 설정됩니다(고가용성을 위한 분산 캐시 메커니즘 미사용)
- 테마 캐싱(Theme-caching)과 템플릿 캐싱(template-caching)이 비활성화됩니다

### 프로덕션 모드로 Keycloak 시작하기

프로덕션 환경에 Keycloak을 배포할 때는 프로덕션 모드를 사용합니다. 이 모드는 *기본적으로 보안(secure by default)* 원칙을 따릅니다.

프로덕션 모드로 시작하려면 다음 명령을 입력하세요:

```bash
bin/kc.[sh|bat] start
```

추가 구성 없이 이 명령을 실행하면 Keycloak이 시작되지 않고 대신 오류를 표시합니다. 이는 Keycloak이 *기본적으로 보안(secure by default)* 원칙을 따르기 때문에 의도적인 것입니다. 프로덕션 모드는 시작 시 호스트명이 설정되고 HTTPS/TLS 설정이 가능해야 합니다.

**기본값(Defaults)**

프로덕션 모드는 다음과 같은 기본값을 설정합니다:

- 전송 계층 보안(HTTPS)이 필수이므로 HTTP가 비활성화됩니다
- 호스트명 구성이 필요합니다
- HTTPS/TLS 구성이 필요합니다

프로덕션 환경에 Keycloak을 배포하기 전에 [프로덕션을 위한 Keycloak 구성(Configuring Keycloak for production)](https://www.keycloak.org/server/configuration-production)에 설명된 단계를 따르세요.

기본적으로 프로덕션 모드의 구성 예시 옵션은 기본 `conf/keycloak.conf` 파일에 주석 처리되어 있습니다. 이 옵션들은 프로덕션 환경에서 Keycloak을 실행할 때 고려해야 할 주요 구성에 대한 아이디어를 제공합니다.

## 초기 관리자 사용자 만들기(Creating the initial admin user)

웹 프런트엔드를 통해 로컬 연결(localhost)로 접근하여 초기 관리자 사용자를 만들 수 있습니다. 또는 환경 변수를 사용하여 이 사용자를 만들 수 있습니다. 초기 관리자 사용자 이름은 `KC_BOOTSTRAP_ADMIN_USERNAME=<username>`으로, 초기 관리자 패스워드는 `KC_BOOTSTRAP_ADMIN_PASSWORD=<password>`로 설정하세요.

Keycloak은 첫 번째 시작 시 이 값들을 파싱하여 관리 권한을 가진 초기 사용자를 만듭니다. 관리 권한을 가진 첫 번째 사용자가 생성되면 Admin Console 또는 커맨드라인 도구 `kcadm.[sh|bat]`를 사용하여 추가 사용자를 만들 수 있습니다.

초기 관리자가 이미 존재하고 시작 시 환경 변수가 여전히 존재하는 경우, 초기 관리자 생성 실패를 알리는 오류 메시지가 로그에 표시됩니다. Keycloak은 해당 값을 무시하고 정상적으로 시작됩니다.

## Keycloak 시작 최적화(Optimize the Keycloak startup)

프로덕션 환경에 Keycloak을 배포하기 전에 더 빠른 시작과 더 나은 메모리 소비를 위해 Keycloak을 최적화하는 것을 권장합니다. 이 섹션에서는 최상의 성능과 런타임 동작을 위해 Keycloak 최적화를 적용하는 방법을 설명합니다.

### 최적화된 Keycloak 빌드 만들기

기본적으로 `start` 또는 `start-dev` 명령을 사용하면 Keycloak은 편의상 내부적으로 `build` 명령을 실행합니다.

이 `build` 명령은 시작 및 런타임 동작에 대한 일련의 최적화를 수행합니다. 빌드 프로세스는 몇 초가 걸릴 수 있습니다. 특히 Kubernetes나 OpenShift와 같은 컨테이너화된 환경에서 Keycloak을 실행할 때 시작 시간이 중요합니다. 이 시간 낭비를 피하려면 CI/CD 파이프라인의 별도 단계와 같이 시작 전에 명시적으로 `build`를 실행하세요.

#### 1단계: 명시적으로 빌드 실행하기

`build`를 실행하려면 다음 명령을 입력하세요:

```bash
bin/kc.[sh|bat] build <build-options>
```

이 명령은 입력하는 `build options`를 보여줍니다. Keycloak은 `build` 명령을 실행할 때 사용할 수 있는 **빌드 옵션(build options)**과 서버를 시작할 때 사용할 수 있는 **구성 옵션(configuration options)**을 구분합니다.

최적화되지 않은 Keycloak 시작의 경우, 이 구분은 효과가 없습니다. 그러나 시작 전에 빌드를 실행하면 빌드 명령에서 사용할 수 있는 옵션은 일부에 불과합니다. 이 제한은 빌드 옵션이 최적화된 Keycloak 이미지에 저장되기 때문입니다. 예를 들어 `db-password`(구성 옵션)와 같은 자격 증명에 대한 구성은 보안상의 이유로 저장되어서는 안 됩니다.

> **경고(WARNING):** 모든 빌드 옵션은 일반 텍스트로 저장됩니다. 빌드 옵션으로 민감한 데이터를 저장하지 마세요. 이는 KeyStore Config Source를 포함한 모든 사용 가능한 구성 소스에 적용됩니다. 따라서 Java keystore에 빌드 옵션을 저장하는 것도 권장하지 않습니다. 또한 구성 옵션의 경우, 민감한 데이터 저장에는 주로 KeyStore Config Source를 사용하는 것을 권장합니다. 민감하지 않은 데이터에는 나머지 구성 소스를 사용할 수 있습니다.

빌드 옵션은 [모든 구성(All configuration)](https://www.keycloak.org/server/all-config)에서 도구 아이콘으로 표시됩니다. 사용 가능한 빌드 옵션을 찾으려면 [빌드 옵션이 선택된 모든 구성 페이지](https://www.keycloak.org/server/all-config?f=build)를 참조하거나 다음 명령을 입력하세요:

```bash
bin/kc.[sh|bat] build --help
```

예시: 시작 전에 데이터베이스를 PostgreSQL로 설정하는 `build` 실행:
```bash
bin/kc.[sh|bat] build --db=postgres
```

#### 2단계: `--optimized`를 사용하여 Keycloak 시작하기

성공적인 빌드 후, 다음 명령을 입력하여 Keycloak을 시작하고 기본 시작 동작을 끌 수 있습니다:

```bash
bin/kc.[sh|bat] start --optimized <configuration-options>
```

`--optimized` 파라미터는 Keycloak에게 사전에 빌드된 이미 최적화된 Keycloak 이미지가 사용되고 있음을 알립니다. 결과적으로 Keycloak은 시작 시 직접 빌드를 확인하고 실행하는 것을 피하여 시간을 절약합니다.

시작 시 모든 구성 옵션을 입력할 수 있습니다. 이 옵션들은 [모든 구성(All configuration)](https://www.keycloak.org/server/all-config)에서 도구 아이콘으로 **표시되지 않은** 옵션입니다.

- `build`를 입력할 때 사용된 값과 동일한 값으로 시작 시 빌드 옵션이 발견되면, `--optimized` 파라미터를 사용할 때 해당 옵션은 조용히 무시됩니다.
- 해당 옵션이 빌드를 입력할 때 사용된 값과 다른 값을 가지면 오류가 발생합니다. 이 값이 적용되려면 시작 전에 새로운 `build`를 실행하세요.

**최적화된 빌드 만들기**

다음 예시는 최적화된 빌드 생성과 Keycloak 시작 시 `--optimized` 파라미터 사용을 보여줍니다.

1. build 명령을 사용하여 PostgreSQL 데이터베이스 벤더에 대한 빌드 옵션 설정

   ```bash
   bin/kc.[sh|bat] build --db=postgres
   ```

2. `conf/keycloak.conf` 파일에서 postgres에 대한 런타임 구성 옵션 설정

   ```
   db-url-host=keycloak-postgres
   db-username=keycloak
   db-password=change_me
   hostname=mykeycloak.acme.com
   https-certificate-file
   ```

3. optimized 파라미터로 서버 시작

   ```bash
   bin/kc.[sh|bat] start --optimized
   ```

## 영역 구성에서 시스템 변수 사용(Using system variables in the realm configuration)

일부 영역(realm) 기능은 관리자가 영역과 그 구성 요소를 구성할 때 환경 변수 및 시스템 속성과 같은 시스템 변수를 참조할 수 있게 합니다.

기본적으로 Keycloak은 시스템 변수 사용을 허용하지 않지만, `spi-admin--allowed-system-variables` 구성 옵션을 통해 명시적으로 지정된 변수만 허용합니다. 이 옵션을 통해 동일한 키의 시스템 변수 값으로 결국 확인될 키의 쉼표로 구분된 목록을 지정할 수 있습니다.

1. 서버를 시작하고 서버 런타임에 일련의 시스템 변수 노출

   ```bash
   bin/kc.[sh|bat] start --spi-admin--allowed-system-variables=FOO,BAR
   ```

향후 릴리스에서는 영역 구성에서 시스템 변수의 사용을 방지하는 방향으로 이 기능이 제거될 예정입니다.

## 기반 개념(Underlying concepts)

이 섹션에서는 Keycloak이 사용하는 기반 개념, 특히 시작 최적화에 관한 개요를 제공합니다.

Keycloak은 내부적으로 Quarkus 프레임워크와 재증강/변경 가능한 jar(re-augmentation/mutable-jar) 접근 방식을 사용합니다. 이 프로세스는 `build` 명령이 실행될 때 시작됩니다.

다음은 `build` 명령이 수행하는 일부 최적화입니다:

- 설치된 프로바이더(providers)에 대한 새로운 폐쇄 세계 가정(closed-world assumption)이 생성됩니다. 즉, 모든 Keycloak 시작 시마다 레지스트리를 재생성하고 팩토리를 초기화할 필요가 없습니다.
- 서버를 시작할 때 I/O를 줄이기 위해 구성 파일이 사전 파싱됩니다.
- 특정 데이터베이스 벤더에 대해 실행되도록 데이터베이스 관련 리소스가 구성 및 준비됩니다.
- 빌드 옵션을 서버 이미지에 저장함으로써 서버가 구성 옵션을 해석하고 자체를 (재)구성하기 위한 추가 단계를 수행하지 않습니다.

특정 [Quarkus 가이드](https://quarkus.io/guides/reaugmentation)에서 더 많은 내용을 읽을 수 있습니다.
