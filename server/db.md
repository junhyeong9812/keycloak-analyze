---
source: https://www.keycloak.org/server/db
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 데이터베이스 구성
> 원문 제목(EN): Configuring the database
> 원문: https://www.keycloak.org/server/db

이 가이드는 Keycloak 서버가 관계형 데이터베이스(relational database)에 데이터를 저장하도록 구성하는 방법을 설명합니다.

## 지원 데이터베이스

서버는 다양한 데이터베이스를 기본 지원합니다. `db` 구성 옵션의 허용 값을 조회하여 사용 가능한 데이터베이스 목록을 확인할 수 있습니다. 다음 표는 지원되는 데이터베이스와 테스트된 버전을 나열합니다.

| 데이터베이스 | 옵션 값 | 테스트 버전 | 지원 버전 |
|---|---|---|---|
| MariaDB Server | `mariadb` | 11.8 | 11.8 (LTS), 11.4 (LTS), 10.11 (LTS), 10.6 (LTS) |
| Microsoft SQL Server | `mssql` | 2022 | 2022, 2019 |
| MySQL | `mysql` | 8.4 | 8.4 (LTS), 8.0 (LTS) |
| Oracle Database | `oracle` | 23.5 | 23.x (즉 23.5+), 19c (19.3+) (**참고:** Oracle RAC는 동일한 데이터베이스 엔진 버전(예: 23.5+, 19.3+)을 사용하는 경우에도 지원됨) |
| PostgreSQL | `postgres` | 18 | 18.x, 17.x, 16.x, 15.x, 14.x |
| EnterpriseDB Advanced | `postgres` | 18 | 18.x, 17.x |
| Amazon Aurora PostgreSQL | `postgres` | 17.5 | 17.x, 16.x, 15.x |
| Azure SQL Database | `mssql` | latest | latest |
| Azure SQL Managed Instance | `mssql` | latest | latest |

> **참고(NOTE):** 기반 데이터베이스 전용 Hibernate 방언(dialect)이 위에 표시된 것과 다른 버전의 사용을 허용하는 경우, 이는 지원되는 구성이 아닙니다.

기본적으로 서버는 `dev-file` 데이터베이스를 사용합니다. 이것은 서버가 데이터를 영속(persist)하는 데 사용하는 기본 데이터베이스이며, 개발 목적으로만 존재합니다. `dev-file` 데이터베이스는 프로덕션 환경에는 적합하지 않으며, 프로덕션 배포 전에 반드시 교체해야 합니다.

## 데이터베이스 드라이버 설치

Oracle Database 드라이버를 제외한 데이터베이스 드라이버는 Keycloak에 기본 포함되어 있습니다.

이 데이터베이스에 연결하려면 누락된 드라이버를 수동으로 설치하십시오. 이미 드라이버가 포함된 다른 데이터베이스에 연결하려는 경우 이 섹션을 건너뛸 수 있습니다.

> **참고(NOTE):** 내장 데이터베이스 드라이버를 재정의하거나 자체 드라이버를 제공하는 것은 지원되지 않습니다. 유일하게 지원되는 예외는 이 가이드에서 명시적으로 문서화된 경우(예: Oracle Database 드라이버)입니다.

### Oracle Database 드라이버 설치

Keycloak용 Oracle Database 드라이버를 설치하려면:

1. 다음 소스 중 하나에서 `ojdbc17` 및 `orai18n` JAR 파일을 다운로드합니다:
   a. [Oracle 드라이버 다운로드 페이지](https://www.oracle.com/database/technologies/appdev/jdbc-downloads.html)에서 **Zipped JDBC driver and Companion Jars** 버전 23.26.0.0.0을 다운로드합니다.
   b. Maven Central에서 [`ojdbc17`](https://repo1.maven.org/maven2/com/oracle/database/jdbc/ojdbc17/23.26.0.0.0/ojdbc17-23.26.0.0.0.jar) 및 [`orai18n`](https://repo1.maven.org/maven2/com/oracle/database/nls/orai18n/23.26.0.0.0/orai18n-23.26.0.0.0.jar)을 다운로드합니다.
   c. 사용 중인 특정 데이터베이스에 대해 데이터베이스 벤더가 권장하는 설치 미디어를 사용합니다.

2. 압축 해제된 배포판으로 실행하는 경우: `ojdbc17` 및 `orai18n` JAR 파일을 Keycloak의 `providers` 폴더에 배치합니다.

3. 컨테이너로 실행하는 경우: 커스텀 Keycloak 이미지를 빌드하고 `providers` 폴더에 JAR을 추가합니다. Operator용 커스텀 이미지를 빌드할 때는, 해당 이미지가 Keycloak의 모든 빌드 시 옵션이 설정된 최적화(optimized) 이미지여야 합니다.

   Maven Central에서 다운로드한 Oracle Database JDBC 드라이버를 포함하여 Keycloak Operator와 함께 사용할 수 있는 이미지를 빌드하기 위한 최소 Containerfile은 다음과 같습니다:

   ```dockerfile
   FROM quay.io/keycloak/keycloak:latest
   ADD --chown=keycloak:keycloak --chmod=644 https://repo1.maven.org/maven2/com/oracle/database/jdbc/ojdbc17/23.26.0.0.0/ojdbc17-23.26.0.0.0.jar /opt/keycloak/providers/ojdbc17.jar
   ADD --chown=keycloak:keycloak --chmod=644 https://repo1.maven.org/maven2/com/oracle/database/nls/orai18n/23.26.0.0.0/orai18n-23.26.0.0.0.jar /opt/keycloak/providers/orai18n.jar
   # Setting the build parameter for the database:
   ENV KC_DB=oracle
   # Add all other build parameters needed, for example enable health and metrics:
   ENV KC_HEALTH_ENABLED=true
   ENV KC_METRICS_ENABLED=true
   # To be able to use the image with the Keycloak Operator, it needs to be optimized, which requires Keycloak's build step:
   RUN /opt/keycloak/bin/kc.sh build
   ```

   최적화된 이미지를 빌드하는 방법에 대한 자세한 내용은 [컨테이너에서 Keycloak 실행](https://www.keycloak.org/server/containers) 가이드를 참조하십시오.

그런 다음 다음 섹션에 설명된 대로 데이터베이스 구성을 계속 진행하십시오.

## 데이터베이스 구성

각 지원 데이터베이스에 대해 서버는 데이터베이스 구성을 단순화하기 위해 몇 가지 권장 기본값을 제공합니다. 데이터베이스 호스트 및 자격증명과 같은 몇 가지 핵심 설정을 제공하여 구성을 완료합니다.

구성은 `build` 명령 또는 `start` 명령 중에 설정할 수 있습니다:

1. `build` 명령 후 최적화된 `start` 명령 사용 (권장)

   먼저, 데이터베이스 연결에 필요한 최소 설정을 `conf/keycloak.conf`에 지정할 수 있습니다:

   ```
   # The database vendor.
   db=postgres

   # The username of the database user.
   db-username=keycloak

   # The password of the database user.
   db-password=change_me

   # Sets the hostname of the default JDBC URL of the chosen vendor
   db-url-host=keycloak-postgres
   ```

   그런 다음, 다음 명령은 구성 옵션을 기반으로 새로운 최적화된 서버 이미지를 만들고 서버를 시작합니다.

   ```
   bin/kc.[sh|bat] build
   bin/kc.[sh|bat] start --optimized
   ```

2. **`start` 명령만** 사용 (`--optimized` 없이)

   ```bash
   bin/kc.[sh|bat] start --db postgres --db-url-host keycloak-postgres --db-username keycloak --db-password change_me
   ```

> **경고(WARNING):** 위의 예는 데이터베이스에 연결하는 데 필요한 최소 설정을 포함하지만 데이터베이스 비밀번호가 노출되므로 권장되지 않습니다. 비밀번호에 대해서는 최소한 위와 같이 `conf/keycloak.conf`, 환경 변수 또는 키스토어를 사용하십시오.

> **참고(NOTE):** 데이터베이스 비밀번호에 `$` 또는 `${...}` 문자가 포함되어 있는 경우, `KC_DB_PASSWORD` 대신 `KCRAW_DB_PASSWORD` 환경 변수를 사용하십시오. `KCRAW_` 접두사는 `$` 문자가 그대로 보존되도록 합니다. 자세한 내용은 [Keycloak 구성](https://www.keycloak.org/server/configuration)의 _KCRAW 접두사로 리터럴 값 보존_ 섹션을 참조하십시오.

기본적으로 스키마(schema)는 명시적으로 설정되지 않으며 Keycloak은 선택된 데이터베이스의 기본 스키마를 사용합니다. `db-schema` 구성 옵션을 사용하여 이를 재정의할 수 있습니다.

[영역 가져오기 및 내보내기](https://www.keycloak.org/server/importExport) 또는 [관리자 계정 부트스트랩 및 복구](https://www.keycloak.org/server/bootstrap-admin-recovery) 시에도 데이터베이스를 구성할 수 있습니다:

```
bin/kc.[sh|bat] import --help
bin/kc.[sh|bat] export --help
bin/kc.[sh|bat] bootstrap-admin --help
```

자세한 내용은 [Keycloak 구성](https://www.keycloak.org/server/configuration)을 참조하십시오.

## 기본 연결 설정 재정의

서버는 JDBC를 기반 기술로 사용하여 데이터베이스와 통신합니다. 기본 연결 설정이 충분하지 않은 경우 `db-url` 구성 옵션을 사용하여 JDBC URL을 지정할 수 있습니다.

다음은 PostgreSQL 데이터베이스에 대한 예시 명령입니다.

```bash
bin/kc.[sh|bat] start --db postgres --db-url jdbc:postgresql://mypostgres/mydatabase
```

CLI를 사용하여 `;`와 같은 특수 쉘 문자가 포함된 명령을 실행할 때는 문자를 이스케이프(escape)해야 한다는 점에 주의하십시오. 따라서 구성 파일에 설정하는 것이 좋을 수 있습니다.

## 데이터베이스 유니코드 지원 구성

모든 필드에 대한 유니코드(Unicode) 지원은 데이터베이스가 VARCHAR 및 CHAR 필드에 유니코드 문자 집합을 사용할 수 있는지 여부에 따라 달라집니다.

- 이러한 필드를 설정할 수 있는 경우 유니코드가 작동할 가능성이 높지만, 일반적으로 필드 길이가 줄어듭니다.
- 데이터베이스가 NVARCHAR 및 NCHAR 필드에서만 유니코드를 지원하는 경우, 서버 스키마는 VARCHAR 및 CHAR 필드를 광범위하게 사용하므로 모든 텍스트 필드에 대한 유니코드 지원이 작동하지 않을 가능성이 높습니다.

데이터베이스 스키마는 다음 특수 필드에 대해서만 유니코드 문자열을 지원합니다:

- **영역(Realms)**: 표시 이름, HTML 표시 이름, 로컬라이제이션 텍스트(키 및 값)
- **페더레이션(Federation)** 공급자: 표시 이름
- **사용자(Users)**: 사용자 이름, 이름, 성, 속성 이름 및 값
- **그룹(Groups)**: 이름, 속성 이름 및 값
- **역할(Roles)**: 이름
- 객체 설명

그 외의 경우, 문자는 데이터베이스 인코딩에 포함된 문자로 제한되며, 이는 종종 8비트입니다. 그러나 일부 데이터베이스 시스템의 경우 유니코드 문자의 UTF-8 인코딩을 활성화하여 모든 텍스트 필드에서 전체 유니코드 문자 집합을 사용할 수 있습니다. 특정 데이터베이스의 경우, 이 선택으로 인해 8비트 인코딩에서 지원하는 최대 문자열 길이보다 최대 문자열 길이가 짧아질 수 있습니다.

권장 문자 집합은 아래 표에 요약되어 있으며, 이미 이러한 데이터베이스의 대부분의 최신 버전에서 기본값으로 사용됩니다.

| 벤더 | 권장 문자 집합 | 데이터베이스 생성 예시 |
|---|---|---|
| Oracle | `AL32UTF8` | ```sql CREATE DATABASE keycloak   CHARACTER SET AL32UTF8   NATIONAL CHARACTER SET AL16UTF16; ``` |
| Microsoft SQL Server | UTF-8 콜레이션 (`_UTF8`으로 끝나는 것) | ```sql CREATE DATABASE keycloak   COLLATE Latin1_General_100_CI_AS_SC_UTF8; ``` |
| MySQL/MariaDB | `utf8mb4` | ```sql CREATE DATABASE keycloak   CHARACTER SET utf8mb4   COLLATE utf8mb4_unicode_ci; ``` |
| PostgreSQL | `UTF8` | ```sql CREATE DATABASE keycloak   ENCODING 'UTF8'   LC_COLLATE 'en_US.utf8'   LC_CTYPE 'en_US.utf8'; ``` |

### MySQL 및 MariaDB의 데이터베이스 기본 문자 집합 및 콜레이션 고려사항

MySQL과 MariaDB의 버전에 따라 문자 집합 및 콜레이션(collation)의 기본 설정이 다를 수 있습니다. Keycloak은 새 테이블과 컬럼을 생성할 때 데이터베이스 기본 문자 집합 및 콜레이션을 사용합니다. 이 설계를 통해 요구사항에 가장 적합한 문자 집합 및 콜레이션을 정의하여 자체 데이터 생명주기를 관리할 수 있습니다.

> **중요(IMPORTANT):** Keycloak을 새 버전으로 마이그레이션하기 전에 데이터베이스의 문자 집합 및 콜레이션 구성이 일관성이 있는지 확인하십시오. 기존 테이블 간의 일관되지 않은 설정은 마이그레이션 중에 외래 키 제약 조건 오류를 유발할 수 있습니다.
>
> 잠재적인 불일치를 방지하려면:
> 1. Keycloak을 설치하거나 업그레이드하기 **전에** 원하는 문자 집합 및 콜레이션을 데이터베이스 기본값으로 설정하십시오.
> 2. 기존의 모든 Keycloak 테이블이 동일한 문자 집합 및 콜레이션을 사용하는지 확인하십시오.
> 3. 업그레이드 시 Keycloak은 새 테이블과 컬럼을 데이터베이스 기본 설정에 맞춥니다.
>
> 데이터베이스 기본값을 따름으로써 Keycloak은 사용자의 의도를 존중하고 데이터베이스 구성의 생명주기 전반에 걸쳐 제어권을 유지할 수 있게 합니다.

### Microsoft SQL Server 데이터베이스에 대한 유니코드 지원 구성

Microsoft SQL Server 데이터베이스의 경우 유니코드 문자는 특수 필드에 대해서만 지원됩니다. 데이터베이스에는 특별한 설정이 필요하지 않습니다.

기본적으로 Keycloak은 Microsoft SQL Server를 사용할 때 JDBC 드라이버 속성인 `sendStringParametersAsUnicode`를 `false`로 설정합니다. Microsoft SQL Server는 문자열 파라미터를 유니코드로 전송하면 인덱스를 사용할 수 없는 경우가 있으므로, 이를 통해 성능과 쿼리 계획 효율성을 향상시킬 수 있습니다.

이 설정을 재정의해야 하는 경우 JDBC URL(`db-url` 사용) 또는 `db-url-properties`를 통해 `sendStringParametersAsUnicode`를 명시적으로 설정합니다. 예를 들어:

```bash
bin/kc.[sh|bat] start --db mssql --db-url-properties=';sendStringParametersAsUnicode=true'
```

## 데이터베이스 연결 및 로그인 타임아웃

Keycloak이 데이터베이스에 연결할 때 특히 장애 조치(failover) 또는 전환(switchover) 중에 네트워크 문제가 발생할 수 있습니다. 네트워크 문제 중 장애 조치 동작 및 시작 복원력을 향상시키기 위해 Keycloak은 표준 JDBC 드라이버를 사용할 때 지원되는 모든 데이터베이스 벤더에 대해 기본 연결 타임아웃을 10초로 설정합니다.

`db-connect-timeout`
: JDBC 드라이버 연결 타임아웃 및 로그인 타임아웃을 설정합니다. 기본값: `10s`.

## PostgreSQL 준비

### 쓰기 및 읽기 인스턴스

PostgreSQL 읽기 및 쓰기 인스턴스를 실행할 때 Keycloak은 항상 쓰기 인스턴스에 연결하여 작업을 수행해야 합니다. 기본 PostgreSQL 드라이버를 사용할 때 Keycloak은 PostgreSQL JDBC 드라이버의 `targetServerType` 속성을 `primary`로 설정하여, 장애 조치 또는 전환 시나리오에서 항상 쓰기 가능한 기본 인스턴스에 연결하고 보조 읽기 인스턴스에는 절대 연결하지 않도록 합니다.

DB URL 또는 추가 속성에서 `targetServerType`에 대한 자체 값을 설정하여 이 동작을 재정의할 수 있습니다.

> **참고(NOTE):** `targetServerType`은 추가 데이터소스의 요구사항이 다를 수 있으므로 기본 데이터소스에만 자동으로 적용됩니다.

### 데이터베이스 사용자 권한

효율적인 업그레이드를 위해 데이터베이스 사용자가 다음 테이블에 대한 `SELECT` 권한을 갖고 있는지 확인하십시오: `pg_class`, `pg_namespace`.

이는 Keycloak 업그레이드 중에 테이블의 예상 행 수를 결정하는 데 사용됩니다. Keycloak이 이 테이블에 대한 접근 권한이 없으면 경고를 기록하고, 업그레이드 중에 스키마 변경의 영향을 받는 테이블의 행 수를 결정하기 위해 효율성이 낮은 `SELECT COUNT(*) ...` 작업을 사용합니다.

### 연결 보안

데이터베이스 연결을 보안하려면 PostgreSQL 서버가 TLS를 사용하도록 구성하고 클라이언트 측에서 전체 서버 인증서 검증을 수행하십시오.

**서버 측 구성 (사전 요구사항):**
아래 속성을 사용하기 전에 PostgreSQL 서버가 TLS용으로 구성되어 있는지 확인하십시오.

**클라이언트 측 구성:**
다음 옵션을 추가하여 연결을 보안합니다:

```
--db-tls-mode=verify-server --db-tls-trust-store-file=/path/to/certificate
```

- `db-tls-mode=verify-server`: TLS를 강제하고 신뢰할 수 있는 인증서에 대해 서버 ID를 검증합니다.
- `db-tls-trust-store-file=/path/to/certificate`: 클라이언트 시스템에서 서버의 공개 인증서 파일 경로입니다.

## Amazon Aurora PostgreSQL 준비

Amazon Aurora PostgreSQL을 사용할 때 [Amazon Web Services JDBC Driver](https://github.com/awslabs/aws-advanced-jdbc-wrapper)는 Multi-AZ 설정에서 쓰기 인스턴스가 변경될 때 데이터베이스 연결 이전(transfer)과 같은 추가 기능을 제공합니다. 이 드라이버는 배포에 포함되어 있지 않으며, 사용하기 전에 설치해야 합니다.

이 드라이버를 설치하려면 다음 단계를 적용하십시오:

1. 압축 해제된 배포판으로 실행하는 경우: [Amazon Web Services JDBC Driver 릴리스 페이지](https://github.com/awslabs/aws-advanced-jdbc-wrapper/releases/)에서 JAR 파일을 다운로드하고 Keycloak의 `providers` 폴더에 배치합니다.

2. 컨테이너로 실행하는 경우: 커스텀 Keycloak 이미지를 빌드하고 `providers` 폴더에 JAR을 추가합니다.

   Keycloak Operator와 함께 사용할 수 있는 이미지를 빌드하기 위한 최소 Containerfile은 다음과 같습니다:

   ```dockerfile
   FROM quay.io/keycloak/keycloak:latest
   ADD --chmod=0666 https://github.com/awslabs/aws-advanced-jdbc-wrapper/releases/download/2.5.6/aws-advanced-jdbc-wrapper-2.5.6.jar /opt/keycloak/providers/aws-advanced-jdbc-wrapper.jar
   ```

   최적화된 이미지를 빌드하는 방법은 [컨테이너에서 Keycloak 실행](https://www.keycloak.org/server/containers) 가이드를 참조하고, Keycloak Operator로 최적화된 이미지와 최적화되지 않은 이미지를 실행하는 방법은 [커스텀 Keycloak 이미지 사용](https://www.keycloak.org/operator/customizing-keycloak) 가이드를 참조하십시오.

3. 다음 파라미터로 Keycloak을 실행하도록 구성합니다:

   `db-url`
   : 일반 PostgreSQL JDBC URL에 `aws-wrapper`를 삽입하여 `jdbc:aws-wrapper:postgresql://...`와 같은 URL을 만듭니다.

   `db-driver`
   : AWS JDBC 래퍼를 사용하려면 `software.amazon.jdbc.Driver`로 설정합니다.

> **참고(NOTE):** AWS JDBC Driver의 `wrapperPlugins` 옵션을 재정의할 때는 장애 조치 또는 전환 시나리오에서도 Keycloak이 항상 쓰기 인스턴스에 연결하도록 `failover` 또는 `failover2` 플러그인을 항상 포함하십시오.

> **팁(TIP): Aurora PostgreSQL 연결 보안**
>
> Amazon Aurora PostgreSQL 17.0 이상은 기본적으로 TLS 연결을 요구합니다.
>
> 이를 통해 연결이 암호화되지만, 여전히 전체 서버 인증서 검증을 수행해야 합니다. 이를 위해 AWS 리전에 맞는 [인증서 번들](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.SSL.html)을 다운로드하십시오.
>
> 다음 옵션을 추가하여 연결을 보안합니다:
>
> ```
> --db-tls-mode=verify-server --db-tls-trust-store-file=/path/to/certificate
> ```
>
> - `db-tls-mode=verify-server`: TLS를 강제하고 신뢰할 수 있는 인증서에 대해 서버 ID를 검증합니다.
> - `db-tls-trust-store-file=/path/to/certificate`: 클라이언트 시스템에서 서버의 공개 인증서 파일 경로입니다.

## MySQL 서버 준비

MySQL 8.0.30부터 MySQL은 명시적인 기본 키 없이 생성된 모든 InnoDB 테이블에 대해 생성된 보이지 않는 기본 키(generated invisible primary keys)를 지원합니다([자세한 내용](https://dev.mysql.com/doc/refman/8.0/en/create-table-gipks.html)). 이 기능이 활성화되면 데이터베이스 스키마 초기화 및 마이그레이션이 `Multiple primary key defined (1068)` 오류 메시지와 함께 실패합니다. Keycloak을 설치하거나 업그레이드하기 전에 MySQL 서버 구성에서 `sql_generate_invisible_primary_key` 파라미터를 `OFF`로 설정하여 이를 비활성화해야 합니다.

## MS SQL Server 준비

MS SQL Server에서 기본 트랜잭션 격리 수준은 `READ_COMMITTED`로, 높은 부하 시 교착상태(deadlock)가 발생할 수 있습니다. 따라서 Keycloak에 권장되는 격리 수준은 `READ_COMMITTED_SNAPSHOT`입니다. 이 격리 수준은 Azure SQL에서 기본적으로 사용됩니다.

그러나 MS SQL Server에서는 데이터베이스 격리 수준을 데이터베이스에서 다음 명령을 실행하여 수정해야 합니다:

```sql
ALTER DATABASE <your-database-name> SET READ_COMMITTED_SNAPSHOT ON;
```

## XA 트랜잭션 지원이 있는 데이터베이스 벤더 사용

Keycloak은 기본적으로 비-XA 트랜잭션과 적절한 데이터베이스 드라이버를 사용합니다.

드라이버가 제공하는 XA 트랜잭션 지원을 사용하려면 다음 명령을 입력하십시오:

```bash
bin/kc.[sh|bat] build --db=<vendor> --transaction-xa-enabled=true
```

Keycloak은 자동으로 벤더에 적합한 JDBC 드라이버를 선택합니다.

> **참고(NOTE):** Azure SQL 및 MariaDB Galera와 같은 일부 벤더는 XA 트랜잭션 메커니즘을 지원하지 않거나 이에 의존하지 않습니다.

XA 복구(recovery)는 기본적으로 활성화되어 있으며 트랜잭션 로그를 저장하기 위해 파일 시스템 위치 `KEYCLOAK_HOME/data/transaction-logs`를 사용합니다.

> **참고(NOTE):** 컨테이너화된 환경에서 XA 트랜잭션을 활성화하면 해당 경로에서 안정적인 스토리지를 사용할 수 없는 한 XA 복구가 완전히 지원되지 않습니다.

## 트랜잭션 타임아웃 구성

Keycloak은 트랜잭션 타임아웃 동작을 제어하기 위한 두 가지 CLI 옵션을 제공합니다:

`transaction-default-timeout`
: 일반 트랜잭션에 대한 트랜잭션 타임아웃을 제어합니다. 기본값은 5분입니다.

  예를 들어 10분의 다른 타임아웃을 구성하려면:

  ```bash
  bin/kc.[sh|bat] start --transaction-default-timeout=10m
  ```

`transaction-setup-timeout`
: 데이터베이스 스키마 마이그레이션, 가져오기 및 내보내기 명령에 사용되는 트랜잭션의 타임아웃을 제어합니다. 대용량 데이터셋의 경우 이러한 작업에 시간이 걸릴 수 있으므로 기본값은 30분입니다.

  예를 들어 1시간의 다른 타임아웃을 구성하려면:

  ```bash
  bin/kc.[sh|bat] start --transaction-setup-timeout=1h
  ```

두 옵션 모두 ISO 8601 기간 값, 초 단위 정수, 또는 `ms`(밀리초), `s`(초), `m`(분), `h`(시간), `d`(일) 중 하나가 뒤따르는 정수를 허용합니다. 이 옵션들은 CLI, 환경 변수 또는 `conf/keycloak.conf` 구성 파일을 통해 구성할 수 있습니다.

> **참고(NOTE):** `transaction-default-timeout` 옵션은 지원되지 않는 `quarkus.transaction-manager.default-transaction-timeout` Quarkus 속성보다 우선합니다. Quarkus 속성을 사용하고 있다면 지원되는 `transaction-default-timeout` 옵션으로 마이그레이션하고 구성에서 Quarkus 속성을 제거하십시오.

## 데이터베이스 연결 보안

Keycloak과 데이터베이스 간의 트래픽을 암호화하는 것은 제3자가 네트워크 트래픽을 검사하는 것을 방지하므로 보안 강화를 위해 권장됩니다.

DNS 포이즈닝 및 주소 하이재킹과 같은 더 복잡한 공격을 방지하기 위해 인증서 검증을 활성화하는 것이 권장됩니다. 이를 통해 Keycloak이 의도한 것과 다른 서버로 연결되는 것을 방지할 수 있습니다. 인증서 유효성 검사를 수행하려면 데이터베이스 인증서 또는 인증 기관(CA) 인증서를 Keycloak 트러스트스토어(truststore)에 추가해야 합니다.

이 섹션에서는 Keycloak에서 이러한 설정을 활성화하고 JDBC 드라이버를 올바르게 구성하는 방법에 대한 지침을 제공합니다. 개인 키 및 인증서로 데이터베이스 서버를 구성하는 것은 이 섹션의 범위를 벗어납니다. 수행 방법은 벤더 문서를 참조하십시오.

Keycloak은 다양한 데이터베이스 벤더에서 데이터베이스 TLS 설정을 구성하기 위한 통합 CLI 옵션을 제공합니다. 이 옵션들은 벤더별 JDBC 속성을 추상화하고 일관된 인터페이스를 제공하여 구성을 단순화합니다.

다음 옵션들을 사용할 수 있습니다:

`db-tls-mode`
: 데이터베이스 연결에 대한 TLS 모드를 설정합니다. 유효한 값은 `disabled` 및 `verify-server`입니다. `verify-server`로 설정하면 암호화 및 서버 ID 검증이 활성화됩니다. 기본값: `disabled`

`db-tls-trust-store-file`
: 데이터베이스 서버 ID를 검증하는 데 사용되는 데이터베이스 서버 인증서 또는 인증 기관(CA) 인증서가 포함된 트러스트스토어 파일 경로입니다.

`db-tls-trust-store-password`
: 트러스트스토어 파일에 액세스하기 위한 비밀번호입니다(필요하고 JDBC 드라이버가 지원하는 경우).

`db-tls-trust-store-type`
: 트러스트스토어 파일의 유형입니다. 일반적인 값으로는 `JKS`(Java KeyStore)와 `PKCS12`가 있습니다. 지정하지 않으면 드라이버의 기본 트러스트스토어 유형이 사용됩니다.

> **참고(NOTE):** 이러한 통합 CLI 옵션은 데이터베이스 TLS를 구성하기 위한 권장 방법입니다. Keycloak은 이러한 옵션을 자동으로 적절한 벤더별 JDBC 속성으로 변환합니다.

다음 예시는 PostgreSQL 데이터베이스에 대해 이 옵션들을 사용하여 데이터베이스 TLS를 구성하는 방법을 보여줍니다.

```bash
bin/kc.[sh|bat] start --db=postgres --db-tls-mode=verify-server --db-tls-trust-store-file=/path/to/certificate.pem
```

또는 `db-tls-trust-store-*` 옵션 대신 `--truststore-paths`를 사용하여 Java 트러스트스토어에 인증서를 추가할 수 있습니다.

```bash
bin/kc.[sh|bat] start --db=postgres --db-tls-mode=verify-server --truststore-paths=/path/to/certificate.pem
```

## 저장 데이터 암호화(Encrypting data at rest)

Keycloak은 데이터베이스에 민감한 정보를 저장합니다. 여기에는 해시된 사용자 비밀번호, 클라이언트 자격증명 및 토큰 서명에 사용되는 영역 키가 포함됩니다.

물리적 미디어 도난 또는 부적절한 스토리지 폐기 시 무단 액세스로부터 이 데이터를 보호하기 위해 데이터베이스의 저장 데이터 암호화를 활성화하는 것이 권장됩니다.

### 투명한 데이터 암호화(Transparent Data Encryption)

여러 데이터베이스 벤더가 투명한 데이터 암호화(TDE, Transparent Data Encryption)를 지원합니다. TDE를 사용하면 데이터베이스 엔진이 디스크에 쓰기 전에 데이터를 투명하게 암호화하고 읽을 때 복호화합니다. TDE 활성화에 대한 지침은 벤더 문서를 참조하십시오:

- **Oracle**: [Transparent Data Encryption (TDE)](https://docs.oracle.com/en/database/oracle/oracle-database/23/dbtde/index.html)
- **Microsoft SQL Server**: [Transparent Data Encryption (TDE)](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption)
- **MySQL**: [InnoDB Data-at-Rest Encryption](https://dev.mysql.com/doc/refman/8.4/en/innodb-data-encryption.html)
- **MariaDB**: [Data-at-Rest Encryption](https://mariadb.com/kb/en/data-at-rest-encryption-overview/)
- **EDB**: [Transparent Data Encryption](https://www.enterprisedb.com/docs/tde/latest/)
- **PostgreSQL**: 기본 PostgreSQL은 기본적으로 TDE를 포함하지 않지만, 일부 배포판은 이를 포함합니다.

내장 투명한 데이터 암호화를 제공하지 않는 데이터베이스의 경우 파일 시스템 수준의 암호화를 대신 사용하십시오.

> **참고(NOTE):** AWS RDS, Azure SQL, GCP Cloud SQL과 같은 대부분의 클라우드 관리형 데이터베이스 서비스는 기본적으로 저장 데이터 암호화를 활성화합니다. 이가 활성화되어 있는지 확인하고 사용 가능한 키 관리 옵션을 이해하려면 클라우드 제공업체 문서를 참조하십시오.

### 파일 시스템 암호화(Filesystem encryption)

TDE의 대안 또는 보완으로 데이터베이스가 데이터 파일을 저장하는 파일 시스템이나 블록 장치를 암호화할 수 있습니다. 이 방법은 모든 데이터베이스 벤더에서 작동하며 기본 TDE 지원이 없는 데이터베이스에 대한 주요 권장사항입니다. 옵션으로는 Linux의 LUKS/dm-crypt, Windows의 BitLocker, 또는 AWS EBS 암호화 및 Azure 디스크 암호화와 같은 클라우드 제공업체 볼륨 암호화가 있습니다.

### 쓰기 선행 로그(Write-ahead logs) 및 백업

암호화는 쓰기 선행 로그(WAL), 리두 로그(redo logs) 및 데이터베이스 백업도 포함해야 합니다. 이러한 항목들은 주 데이터 파일과 동일한 민감한 데이터를 포함하기 때문입니다.

> **경고(WARNING):** 주 데이터베이스 데이터 파일만 암호화하는 것으로는 충분하지 않습니다. 쓰기 선행 로그 및 백업이 암호화되지 않은 경우 민감한 데이터가 노출될 수 있습니다.

다음을 확인하십시오:

- 쓰기 선행 로그(WAL) 또는 리두 로그가 암호화되어 있거나 암호화된 스토리지에 저장되어 있는지 확인합니다.
- 모든 데이터베이스 백업이 파일 시스템 수준이든 백업 도구의 내장 암호화 기능을 사용하든 암호화되어 있는지 확인합니다.

## migrationStrategy에 대한 JPA 공급자 구성 옵션 설정

JPA migrationStrategy(manual/update/validate)를 설정하려면 다음과 같이 JPA 공급자(provider)를 설정해야 합니다:

`connections-jpa` SPI의 `quarkus` 공급자에 대한 `migration-strategy` 설정

```bash
bin/kc.[sh|bat] start --spi-connections-jpa--quarkus--migration-strategy=manual
```

DB 초기화를 위한 SQL 파일도 얻으려면 이 추가 SPI initializeEmpty(true/false)를 추가해야 합니다:

`connections-jpa` SPI의 `quarkus` 공급자에 대한 `initialize-empty` 설정

```bash
bin/kc.[sh|bat] start --spi-connections-jpa--quarkus--initialize-empty=false
```

마찬가지로 migrationExport를 특정 파일 및 위치로 지정합니다:

`connections-jpa` SPI의 `quarkus` 공급자에 대한 `migration-export` 설정

```bash
bin/kc.[sh|bat] start --spi-connections-jpa--quarkus--migration-export=<path>/<file.sql>
```

자세한 내용은 [데이터베이스 마이그레이션](https://www.keycloak.org/docs/latest/upgrading/#_migrate_db) 문서를 확인하십시오.

## 연결 풀 구성

### MySQL 및 MariaDB

'No operations allowed after connection closed' 예외가 발생하는 것을 방지하기 위해 Keycloak의 연결 풀(connection pool)의 연결 최대 수명이 서버에 구성된 `wait_timeout`보다 작아야 합니다. MySQL 및 MariaDB 데이터베이스를 사용할 때 Keycloak은 기본 최대 수명을 7시간 50분으로 구성합니다. 이는 기본 서버 값인 8시간보다 작기 때문입니다.

데이터베이스에서 `wait_timeout`을 명시적으로 구성하는 경우 `wait_timeout`보다 작은 `db-pool-max-lifetime` 값을 구성해야 합니다. 권장되는 모범 사례는 이 값을 `wait_timeout`에서 몇 분을 뺀 값으로 정의하는 것입니다. `db-pool-max-lifetime`을 올바르게 구성하지 않으면 Keycloak이 시작 시 경고를 기록합니다.

## 다중 데이터소스 구성

Keycloak을 사용하면 확장(extension)에서 다른 데이터베이스에 접근해야 하는 경우 추가 데이터소스(datasource)를 지정할 수 있습니다. 이는 사용자와 같은 사용자 정의 데이터를 저장하는 데 기본 Keycloak 데이터소스를 사용하는 것이 불가능한 경우에 유용합니다.

자체 사용자 데이터베이스에 연결하는 방법에 대한 자세한 내용은 [User Storage SPI](https://www.keycloak.org/docs/latest/server_development/#_user-storage-spi) 문서를 참조하십시오.

여러 데이터소스를 정의하는 것은 단일 데이터소스를 정의하는 것과 동일하게 작동하지만, 한 가지 중요한 변경사항이 있습니다. 구성 옵션 이름의 일부로 각 데이터소스에 대한 이름을 지정해야 합니다.

### 필수 구성

추가 데이터소스를 활성화하려면 두 가지를 설정해야 합니다. JPA `persistence.xml` 파일과 Keycloak 구성입니다. `persistence.xml` 파일은 Jakarta Persistence API 표준의 일부로 퍼시스턴스 단위(persistence unit)를 지정하는 역할을 하며, Hibernate ORM 프레임워크로의 올바른 구성 전파에 필요합니다. `persistence.xml` 파일 부분을 완료하면 그에 따라 Keycloak 구성을 설정해야 합니다.

추가 데이터소스 속성은 CLI, `keycloak.conf` 또는 환경 변수와 같은 표준 구성 소스를 통해 지정할 수 있습니다.

추가 데이터소스는 기본 데이터소스와 유사한 방식으로 구성할 수 있습니다. 이는 구성 옵션에 대해 유사한 이름을 사용하여 달성되며, 추가 데이터소스의 이름도 포함됩니다. 예를 들어 기본 데이터소스가 `db-username`을 사용하면 추가 데이터소스는 `db-username-<datasource>`를 사용합니다. 전체 목록은 관련 옵션 챕터를 참조하십시오.

#### 1. JPA `persistence.xml` 파일

`persistence.xml`은 관리해야 하는 엔티티(entity), 데이터소스 이름, JDBC 설정, JPA/Hibernate 사용자 정의 설정 등과 같은 Jakarta Persistence API(JPA) 구성을 제공합니다. 파일은 커스텀 Keycloak 확장의 `META-INF/persistence.xml` 폴더에 배치해야 합니다.

> **참고(NOTE):** Quarkus는 `persistence.xml` 파일 대신 Hibernate ORM 속성을 통해 JPA 퍼시스턴스 단위를 설정하는 기능을 제공합니다. 그러나 Keycloak에서 지원되는 방법은 `persistence.xml` 파일을 사용하는 것이며, 파일이 있으면 Quarkus 속성은 무시됩니다.

Keycloak에서 대부분의 구성은 자동으로 이루어지며, 데이터소스 이름 및 트랜잭션 유형과 같은 기본 구성 세부 정보만 제공하면 됩니다.

Keycloak은 추가 데이터소스의 트랜잭션 유형을 `JTA`로 설정해야 합니다. 이 최소 `persistence.xml` 파일에 대해 트랜잭션 유형과 데이터소스 이름을 다음과 같이 설정할 수 있습니다:

```xml
<persistence xmlns="https://jakarta.ee/xml/ns/persistence"
                     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                     xsi:schemaLocation="https://jakarta.ee/xml/ns/persistence https://jakarta.ee/xml/ns/persistence/persistence_3_0.xsd"
                     version="3.0">
    <persistence-unit name="user-store-pu" transaction-type="JTA">
        <class>org.your.extension.UserEntity</class>
        <properties>
            <property name="jakarta.persistence.jtaDataSource" value="user-store" />
        </properties>
    </persistence-unit>
</persistence>
```

> **참고(NOTE):** 데이터소스 이름을 올바르게 설정하려면 `jakarta.persistence.jtaDataSource` 속성을 설정해야 합니다. 설정하지 않으면 퍼시스턴스 단위 이름이 데이터소스 이름으로 사용됩니다(이 경우 `user-store-pu`). 위의 예에서 결과 데이터소스 이름은 `user-store`입니다. 데이터소스 이름은 퍼시스턴스 단위 이름과 동일할 수 있습니다.

자체 JPA 엔티티를 사용하려면 특정 데이터소스로 연결된 이 퍼시스턴스 단위에 의해 관리될 JPA 엔티티를 표시하는 `<class>` 속성을 제공해야 합니다. 위의 예에서 `org.your.extension.UserEntity` JPA 엔티티는 `user-store` 데이터소스로 연결된 퍼시스턴스 단위 `user-store-pu`에 의해 관리됩니다.

#### 2. 필수 속성

`persistence.xml`을 설정한 후, Keycloak 측의 최소 구성은 지정된 데이터소스에 대한 DB 종류/벤더 설정입니다. 빌드 시 옵션인 `db-kind-<name>`을 지정해야 하며, 여기서 `<name>`은 데이터소스의 이름이며 `persistence.xml` 파일에 지정된 것과 **동일**해야 합니다.

따라서 다음과 같이 추가 데이터소스 `user-store`를 활성화할 수 있습니다(`postgres`를 예시로 사용):

```bash
bin/kc.[sh|bat] start --db-kind-user-store=postgres
```

데이터소스에 대한 db-kind를 지정한 후 기본 데이터소스와 마찬가지로 데이터베이스 종류별 기본값(예: 드라이버 및 방언)이 자동으로 적용됩니다.

### 환경 변수를 통한 구성

CLI 또는 `keycloak.conf` 속성을 통해 데이터소스를 구성하지 않으려는 경우 환경 변수를 사용할 수 있습니다.

(`user-store` 데이터소스에 대한) 환경 변수를 통해 DB 종류를 다음과 같이 설정할 수 있습니다:

```bash
export KC_DB_KIND_USER_STORE=postgres
export KC_DB_USERNAME_USER_STORE=my-username
```

환경 변수에 대한 `_`(언더스코어)에서 `-`(대시)로의 기본 매핑으로 인해 이것은 `db-kind-user-store` 및 `db-username-user-store` Keycloak 속성에 매핑됩니다. 그러나 때로는 데이터소스 이름에 `_`, `$` 또는 `.`와 같은 특수 문자가 포함될 수 있습니다.

Keycloak 환경 변수를 통해 올바르게 구성하려면 데이터소스의 키가 어떻게 보여야 하는지 명시적으로 지정해야 합니다. `KCKEY_`의 특수 케이스를 사용하는 고유한 Keycloak 환경 변수 쌍을 사용할 수 있습니다.

예를 들어 이름이 _user_store$marketing_인 데이터소스의 경우 다음과 같이 환경 변수를 설정할 수 있습니다:

```bash
export KC_USER_STORE_DB_KIND=mariadb
export KCKEY_USER_STORE_DB_KIND=db-kind-user_store$marketing
```

자세한 내용은 [Keycloak 구성](https://www.keycloak.org/server/configuration) 가이드의 _특수 문자가 있는 환경 변수 키 형식_ 하위 섹션을 참조하십시오.

### `quarkus.properties`에 대한 이전 버전 호환성

과거에는 일부 곳에서 추가 데이터소스를 구성하기 위해 원시 Quarkus 속성을 사용하도록 사용자에게 안내했습니다. 그러나 `conf/quarkus.properties` 파일에서 Quarkus 속성을 사용하는 것은 **지원되지 않음**으로 간주되므로 위에서 설명한 전용 추가 데이터소스 옵션을 사용하는 것이 강력히 권장됩니다.

전용 옵션으로 마이그레이션하기 전에는 다음과 같이 Quarkus 속성을 통해 데이터소스 설정을 지정할 수 있습니다:

```properties
quarkus.datasource.user-store.db-kind=h2
quarkus.datasource.user-store.username=sa
quarkus.datasource.user-store.jdbc.url=jdbc:h2:mem:user-store;DB_CLOSE_DELAY=-1
quarkus.datasource.user-store.jdbc.transactions=xa
```

> **경고(WARNING):** 데이터소스 이름에 **인용 부호 없이** Quarkus 속성을 사용하십시오. 인용된 데이터소스 이름이 있는 속성은 새 데이터소스 옵션 매핑과 충돌합니다. 따라서 문제를 방지하기 위해 `quarkus.datasource."user-store".db-kind=h2` 대신 `quarkus.datasource.user-store.db-kind=h2`를 사용하십시오.

## 관련 옵션

| | *유형* 또는 값 | 기본값 |
|---|---|---|
| **`db`** (빌드 시) — 데이터베이스 벤더. 프로덕션 모드에서 기본값인 `dev-file`은 더 이상 사용되지 않으므로(deprecated) db를 명시적으로 지정해야 합니다. **명명된 키:** `db-kind-<datasource>` (빌드 시). **CLI:** `--db` / **Env:** `KC_DB` | `dev-file`, `dev-mem`, `mariadb`, `mssql`, `mysql`, `oracle`, `postgres`, `tidb` | `dev-file` |
| **`db-connect-timeout`** — JDBC 드라이버 연결 타임아웃 및 로그인 타임아웃을 설정합니다. ISO 8601 기간 값, 초 단위 정수, 또는 [ms, h, m, s, d] 중 하나가 뒤따르는 정수일 수 있습니다. **CLI:** `--db-connect-timeout` / **Env:** `KC_DB_CONNECT_TIMEOUT` | *String* | `10s` |
| **`db-debug-jpql`** — JPA SQL 문 생성을 디버깅하기 위해 SQL 문에 JPQL 정보를 주석으로 추가합니다. **명명된 키:** `db-debug-jpql-<datasource>`. **CLI:** `--db-debug-jpql` / **Env:** `KC_DB_DEBUG_JPQL` | `true`, `false` | `false` |
| **`db-driver`** (빌드 시) — JDBC 드라이버의 전체 클래스 이름입니다. 설정하지 않으면 선택한 데이터베이스에 따라 기본 드라이버가 설정됩니다. **명명된 키:** `db-driver-<datasource>` (빌드 시). **CLI:** `--db-driver` / **Env:** `KC_DB_DRIVER` | *String* | |
| **`db-log-slow-queries-threshold`** — 설정된 임계값보다 느린 SQL 문을 org.hibernate.SQL_SLOW 로거와 info 로그 레벨로 기록합니다. **명명된 키:** `db-log-slow-queries-threshold-<datasource>`. **CLI:** `--db-log-slow-queries-threshold` / **Env:** `KC_DB_LOG_SLOW_QUERIES_THRESHOLD` | *Integer* | `10000` |
| **`db-password`** — 데이터베이스 사용자의 비밀번호입니다. **명명된 키:** `db-password-<datasource>`. **CLI:** `--db-password` / **Env:** `KC_DB_PASSWORD` | *String* | |
| **`db-pool-initial-size`** — 연결 풀의 초기 크기입니다. **명명된 키:** `db-pool-initial-size-<datasource>`. **CLI:** `--db-pool-initial-size` / **Env:** `KC_DB_POOL_INITIAL_SIZE` | *Integer* | |
| **`db-pool-max-lifetime`** — 연결이 풀에 남아 있을 수 있는 최대 시간이며, 이후에는 반환 시 닫히고 필요에 따라 교체됩니다. ISO 8601 기간 값, 초 단위 정수, 또는 [ms, h, m, s, d] 중 하나가 뒤따르는 정수일 수 있습니다. **CLI:** `--db-pool-max-lifetime` / **Env:** `KC_DB_POOL_MAX_LIFETIME` | *String* | |
| **`db-pool-max-size`** — 연결 풀의 최대 크기입니다. **명명된 키:** `db-pool-max-size-<datasource>`. **CLI:** `--db-pool-max-size` / **Env:** `KC_DB_POOL_MAX_SIZE` | *Integer* | `100` |
| **`db-pool-min-size`** — 연결 풀의 최소 크기입니다. **명명된 키:** `db-pool-min-size-<datasource>`. **CLI:** `--db-pool-min-size` / **Env:** `KC_DB_POOL_MIN_SIZE` | *Integer* | |
| **`db-schema`** — 사용할 데이터베이스 스키마입니다. **명명된 키:** `db-schema-<datasource>`. **CLI:** `--db-schema` / **Env:** `KC_DB_SCHEMA` | *String* | |
| **`db-tls-mode`** — 데이터베이스 연결에 대한 TLS 모드를 설정합니다. disabled로 설정하면 드라이버의 기본값을 사용합니다. verify-server로 설정하면 암호화 및 서버 ID 검증이 활성화됩니다. 데이터베이스 서버 인증서 또는 인증 기관(CA) 인증서가 필요합니다. **명명된 키:** `db-tls-mode-<datasource>`. **CLI:** `--db-tls-mode` / **Env:** `KC_DB_TLS_MODE` | `disabled`, `verify-server` | `disabled` |
| **`db-tls-trust-store-file`** — 데이터베이스 서버 ID를 검증하는 데 사용되는 데이터베이스 서버 인증서 또는 인증 기관(CA) 인증서가 포함된 트러스트스토어 파일 경로입니다. **명명된 키:** `db-tls-trust-store-file-<datasource>`. **CLI:** `--db-tls-trust-store-file` / **Env:** `KC_DB_TLS_TRUST_STORE_FILE` | *File* | |
| **`db-tls-trust-store-password`** — db-tls-trust-store-file에 지정된 트러스트스토어 파일에 액세스하기 위한 비밀번호입니다(필요하고 JDBC 드라이버가 지원하는 경우). **명명된 키:** `db-tls-trust-store-password-<datasource>`. **CLI:** `--db-tls-trust-store-password` / **Env:** `KC_DB_TLS_TRUST_STORE_PASSWORD` | *String* | |
| **`db-tls-trust-store-type`** — 트러스트스토어 파일의 유형입니다. 일반적인 값으로는 `JKS`(Java KeyStore)와 `PKCS12`가 있습니다. 지정하지 않으면 드라이버의 기본값을 사용합니다. **명명된 키:** `db-tls-trust-store-type-<datasource>`. **CLI:** `--db-tls-trust-store-type` / **Env:** `KC_DB_TLS_TRUST_STORE_TYPE` | *String* | |
| **`db-url`** — 전체 데이터베이스 JDBC URL입니다. 제공되지 않으면 선택한 데이터베이스 벤더를 기반으로 기본 URL이 설정됩니다. 예를 들어 `postgres`를 사용하는 경우 기본 JDBC URL은 `jdbc:postgresql://localhost/keycloak`이 됩니다. **명명된 키:** `db-url-full-<datasource>`. **CLI:** `--db-url` / **Env:** `KC_DB_URL` | *String* | |
| **`db-url-database`** — 선택된 벤더의 기본 JDBC URL의 데이터베이스 이름을 설정합니다. `db-url` 옵션이 설정된 경우 이 옵션은 무시됩니다. **명명된 키:** `db-url-database-<datasource>`. **CLI:** `--db-url-database` / **Env:** `KC_DB_URL_DATABASE` | *String* | |
| **`db-url-host`** — 선택된 벤더의 기본 JDBC URL의 호스트 이름을 설정합니다. `db-url` 옵션이 설정된 경우 이 옵션은 무시됩니다. **명명된 키:** `db-url-host-<datasource>`. **CLI:** `--db-url-host` / **Env:** `KC_DB_URL_HOST` | *String* | |
| **`db-url-port`** — 선택된 벤더의 기본 JDBC URL의 포트를 설정합니다. `db-url` 옵션이 설정된 경우 이 옵션은 무시됩니다. **명명된 키:** `db-url-port-<datasource>`. **CLI:** `--db-url-port` / **Env:** `KC_DB_URL_PORT` | *Integer* | |
| **`db-url-properties`** — 선택된 벤더의 기본 JDBC URL의 속성을 설정합니다. 데이터베이스 벤더가 예상하는 형식에 맞게 속성을 설정하고, 이 속성 값의 시작 부분에 올바른 문자를 추가해야 합니다. `db-url` 옵션이 설정된 경우 이 옵션은 무시됩니다. **명명된 키:** `db-url-properties-<datasource>`. **CLI:** `--db-url-properties` / **Env:** `KC_DB_URL_PROPERTIES` | *String* | |
| **`db-username`** — 데이터베이스 사용자의 사용자 이름입니다. **명명된 키:** `db-username-<datasource>`. **CLI:** `--db-username` / **Env:** `KC_DB_USERNAME` | *String* | |
| **`transaction-default-timeout`** — 기본 트랜잭션 타임아웃입니다. ISO 8601 기간 값, 초 단위 정수, 또는 [ms, h, m, s, d] 중 하나가 뒤따르는 정수일 수 있습니다. **CLI:** `--transaction-default-timeout` / **Env:** `KC_TRANSACTION_DEFAULT_TIMEOUT` | *String* | `5m` |
| **`transaction-setup-timeout`** — 데이터베이스 마이그레이션/가져오기/내보내기 트랜잭션의 트랜잭션 타임아웃입니다. ISO 8601 기간 값, 초 단위 정수, 또는 [ms, h, m, s, d] 중 하나가 뒤따르는 정수일 수 있습니다. **CLI:** `--transaction-setup-timeout` / **Env:** `KC_TRANSACTION_SETUP_TIMEOUT` | *String* | `30m` |
| **`transaction-xa-enabled`** (빌드 시) — true로 설정하면 XA 데이터소스가 사용됩니다. **명명된 키:** `transaction-xa-enabled-<datasource>` (빌드 시). **CLI:** `--transaction-xa-enabled` / **Env:** `KC_TRANSACTION_XA_ENABLED` | `true`, `false` | `false` |

### 추가 데이터소스 옵션

| | *유형* 또는 값 | 기본값 |
|---|---|---|
| **`db-debug-jpql-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. JPA SQL 문 생성을 디버깅하기 위해 SQL 문에 JPQL 정보를 주석으로 추가합니다. **CLI:** `--db-debug-jpql-<datasource>` / **Env:** `KC_DB_DEBUG_JPQL_<DATASOURCE>` | `true`, `false` | `false` |
| **`db-driver-<datasource>`** (빌드 시) — 명명된 `<datasource>`에 사용됩니다. JDBC 드라이버의 전체 클래스 이름입니다. 설정하지 않으면 선택한 데이터베이스에 따라 기본 드라이버가 설정됩니다. **CLI:** `--db-driver-<datasource>` / **Env:** `KC_DB_DRIVER_<DATASOURCE>` | *String* | |
| **`db-enabled-<datasource>`** — 명명된 데이터소스 `<datasource>`를 런타임에 활성화해야 하는지 여부입니다. **CLI:** `--db-enabled-<datasource>` / **Env:** `KC_DB_ENABLED_<DATASOURCE>` | `true`, `false` | `true` |
| **`db-kind-<datasource>`** (빌드 시) — 명명된 `<datasource>`에 사용됩니다. 데이터베이스 벤더입니다. 프로덕션 모드에서 기본값인 `dev-file`은 더 이상 사용되지 않으므로 db를 명시적으로 지정해야 합니다. **CLI:** `--db-kind-<datasource>` / **Env:** `KC_DB_KIND_<DATASOURCE>` | `dev-file`, `dev-mem`, `mariadb`, `mssql`, `mysql`, `oracle`, `postgres`, `tidb` | |
| **`db-log-slow-queries-threshold-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 설정된 임계값보다 느린 SQL 문을 org.hibernate.SQL_SLOW 로거와 info 로그 레벨로 기록합니다. **CLI:** `--db-log-slow-queries-threshold-<datasource>` / **Env:** `KC_DB_LOG_SLOW_QUERIES_THRESHOLD_<DATASOURCE>` | *Integer* | `10000` |
| **`db-password-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 데이터베이스 사용자의 비밀번호입니다. **CLI:** `--db-password-<datasource>` / **Env:** `KC_DB_PASSWORD_<DATASOURCE>` | *String* | |
| **`db-pool-initial-size-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 연결 풀의 초기 크기입니다. **CLI:** `--db-pool-initial-size-<datasource>` / **Env:** `KC_DB_POOL_INITIAL_SIZE_<DATASOURCE>` | *Integer* | |
| **`db-pool-max-size-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 연결 풀의 최대 크기입니다. **CLI:** `--db-pool-max-size-<datasource>` / **Env:** `KC_DB_POOL_MAX_SIZE_<DATASOURCE>` | *Integer* | `100` |
| **`db-pool-min-size-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 연결 풀의 최소 크기입니다. **CLI:** `--db-pool-min-size-<datasource>` / **Env:** `KC_DB_POOL_MIN_SIZE_<DATASOURCE>` | *Integer* | |
| **`db-schema-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 사용할 데이터베이스 스키마입니다. **CLI:** `--db-schema-<datasource>` / **Env:** `KC_DB_SCHEMA_<DATASOURCE>` | *String* | |
| **`db-tls-mode-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 데이터베이스 연결에 대한 TLS 모드를 설정합니다. disabled로 설정하면 드라이버의 기본값을 사용합니다. verify-server로 설정하면 암호화 및 서버 ID 검증이 활성화됩니다. 데이터베이스 서버 인증서 또는 인증 기관(CA) 인증서가 필요합니다. **CLI:** `--db-tls-mode-<datasource>` / **Env:** `KC_DB_TLS_MODE_<DATASOURCE>` | `disabled`, `verify-server` | `disabled` |
| **`db-tls-trust-store-file-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 데이터베이스 서버 ID를 검증하는 데 사용되는 데이터베이스 서버 인증서 또는 인증 기관(CA) 인증서가 포함된 트러스트스토어 파일 경로입니다. **CLI:** `--db-tls-trust-store-file-<datasource>` / **Env:** `KC_DB_TLS_TRUST_STORE_FILE_<DATASOURCE>` | *File* | |
| **`db-tls-trust-store-password-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. db-tls-trust-store-file에 지정된 트러스트스토어 파일에 액세스하기 위한 비밀번호입니다(필요하고 JDBC 드라이버가 지원하는 경우). **CLI:** `--db-tls-trust-store-password-<datasource>` / **Env:** `KC_DB_TLS_TRUST_STORE_PASSWORD_<DATASOURCE>` | *String* | |
| **`db-tls-trust-store-type-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 트러스트스토어 파일의 유형입니다. 일반적인 값으로는 `JKS`(Java KeyStore)와 `PKCS12`가 있습니다. 지정하지 않으면 드라이버의 기본값을 사용합니다. **CLI:** `--db-tls-trust-store-type-<datasource>` / **Env:** `KC_DB_TLS_TRUST_STORE_TYPE_<DATASOURCE>` | *String* | |
| **`db-url-database-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 선택된 벤더의 기본 JDBC URL의 데이터베이스 이름을 설정합니다. `db-url` 옵션이 설정된 경우 이 옵션은 무시됩니다. **CLI:** `--db-url-database-<datasource>` / **Env:** `KC_DB_URL_DATABASE_<DATASOURCE>` | *String* | |
| **`db-url-full-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 전체 데이터베이스 JDBC URL입니다. 제공되지 않으면 선택한 데이터베이스 벤더를 기반으로 기본 URL이 설정됩니다. 예를 들어 `postgres`를 사용하는 경우 기본 JDBC URL은 `jdbc:postgresql://localhost/keycloak`이 됩니다. **CLI:** `--db-url-full-<datasource>` / **Env:** `KC_DB_URL_FULL_<DATASOURCE>` | *String* | |
| **`db-url-host-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 선택된 벤더의 기본 JDBC URL의 호스트 이름을 설정합니다. `db-url` 옵션이 설정된 경우 이 옵션은 무시됩니다. **CLI:** `--db-url-host-<datasource>` / **Env:** `KC_DB_URL_HOST_<DATASOURCE>` | *String* | |
| **`db-url-port-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 선택된 벤더의 기본 JDBC URL의 포트를 설정합니다. `db-url` 옵션이 설정된 경우 이 옵션은 무시됩니다. **CLI:** `--db-url-port-<datasource>` / **Env:** `KC_DB_URL_PORT_<DATASOURCE>` | *Integer* | |
| **`db-url-properties-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 선택된 벤더의 기본 JDBC URL의 속성을 설정합니다. 데이터베이스 벤더가 예상하는 형식에 맞게 속성을 설정하고, 이 속성 값의 시작 부분에 올바른 문자를 추가해야 합니다. `db-url` 옵션이 설정된 경우 이 옵션은 무시됩니다. **CLI:** `--db-url-properties-<datasource>` / **Env:** `KC_DB_URL_PROPERTIES_<DATASOURCE>` | *String* | |
| **`db-username-<datasource>`** — 명명된 `<datasource>`에 사용됩니다. 데이터베이스 사용자의 사용자 이름입니다. **CLI:** `--db-username-<datasource>` / **Env:** `KC_DB_USERNAME_<DATASOURCE>` | *String* | |
| **`transaction-xa-enabled-<datasource>`** (빌드 시) — true로 설정하면 `<datasource>` 데이터소스에 XA가 사용됩니다. **CLI:** `--transaction-xa-enabled-<datasource>` / **Env:** `KC_TRANSACTION_XA_ENABLED_<DATASOURCE>` | `true`, `false` | `true` |
