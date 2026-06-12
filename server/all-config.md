---
source: https://www.keycloak.org/server/all-config
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 전체 구성(All configuration)
> 원문 제목(EN): All configuration
> 원문: https://www.keycloak.org/server/all-config

Keycloak의 빌드 옵션(build option) 및 구성(configuration) 전체 목록입니다.

각 항목은 다음 정보를 포함합니다:
- **옵션 키**: 설정 파일이나 환경 변수에서 사용하는 옵션 이름
- **타입 또는 값**: 허용되는 값 유형 또는 열거형 값 목록
- **기본값**: 별도로 설정하지 않을 경우 사용되는 값

> **참고:** 빌드 옵션(build option)은 `kc.sh build` 명령 실행 시에만 적용됩니다. 구성 옵션은 서버 시작 시 적용됩니다.


## 캐시(Cache)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`cache`**<br>고가용성(high-availability)을 위한 캐시 메커니즘을 정의합니다.<br><br>By default in production mode, a `ispn` cache is used to create a cluster between multiple server nodes. By default in development mode, a `local` cache disables clustering and is intended for development and testing purposes.<br><br>**CLI:** `--cache`  
**Env:** `KC_CACHE` | `ispn`, `local` |  |
| **`cache-config-file`**<br>캐시 구성을 로드할 파일을 정의합니다.<br><br>The configuration file is relative to the `conf/` directory.<br><br>**CLI:** `--cache-config-file`  
**Env:** `KC_CACHE_CONFIG_FILE` | *File* |  |
| **`cache-config-mutate`**<br>기본 캐시 구성의 변경 허용 여부를 결정합니다.<br><br>This is only recommended for advanced use-cases where the default cache configurations are proven to be problematic. The only supported way to change the default cache configurations is via the other `cache-...` options.<br><br>**CLI:** `--cache-config-mutate`  
**Env:** `KC_CACHE_CONFIG_MUTATE` | `true`, `false` | `false` |
| **`cache-embedded-authorization-max-count`**<br>authorization 캐시가 메모리에 저장할 수 있는 최대 항목 수입니다.<br><br>**CLI:** `--cache-embedded-authorization-max-count`  
**Env:** `KC_CACHE_EMBEDDED_AUTHORIZATION_MAX_COUNT` | *Integer* |  |
| **`cache-embedded-client-sessions-max-count`**<br>clientSessions 캐시가 메모리에 저장할 수 있는 최대 항목 수입니다.<br><br>**CLI:** `--cache-embedded-client-sessions-max-count`  
**Env:** `KC_CACHE_EMBEDDED_CLIENT_SESSIONS_MAX_COUNT`<br><br>*embedded Infinispan clusters configured일 때만 사용 가능* | *Integer* |  |
| **`cache-embedded-crl-max-count`**<br>crl 캐시가 메모리에 저장할 수 있는 최대 항목 수입니다.<br><br>**CLI:** `--cache-embedded-crl-max-count`  
**Env:** `KC_CACHE_EMBEDDED_CRL_MAX_COUNT` | *Integer* |  |
| **`cache-embedded-keys-max-count`**<br>keys 캐시가 메모리에 저장할 수 있는 최대 항목 수입니다.<br><br>**CLI:** `--cache-embedded-keys-max-count`  
**Env:** `KC_CACHE_EMBEDDED_KEYS_MAX_COUNT` | *Integer* |  |
| **`cache-embedded-mtls-enabled`**<br>Keycloak 서버 간의 네트워크 통신을 암호화합니다.<br><br>If no additional parameters about a keystore and truststore are provided, ephemeral key pairs and certificates are created and rotated automatically, which is recommended for standard setups.<br><br>**CLI:** `--cache-embedded-mtls-enabled`  
**Env:** `KC_CACHE_EMBEDDED_MTLS_ENABLED`<br><br>*a TCP based cache-stack is used일 때만 사용 가능* | `true`, `false` | `true` |
| **`cache-embedded-mtls-key-store-file`**<br>키스토어(Keystore) 파일 경로입니다.<br><br>The Keystore must contain the certificate to use by the TLS protocol. By default, it looks up `cache-mtls-keystore.p12` under conf/ directory.<br><br>**CLI:** `--cache-embedded-mtls-key-store-file`  
**Env:** `KC_CACHE_EMBEDDED_MTLS_KEY_STORE_FILE`<br><br>*property 'cache-embedded-mtls-enabled' is enabled일 때만 사용 가능* | *String* |  |
| **`cache-embedded-mtls-key-store-password`**<br>키스토어에 액세스하기 위한 비밀번호입니다.<br><br>**CLI:** `--cache-embedded-mtls-key-store-password`  
**Env:** `KC_CACHE_EMBEDDED_MTLS_KEY_STORE_PASSWORD`<br><br>*property 'cache-embedded-mtls-enabled' is enabled일 때만 사용 가능* | *String* |  |
| **`cache-embedded-mtls-rotation-interval-days`**<br>자동 JGroups MTLS 인증서의 갱신 주기(일 단위)입니다.<br><br>**CLI:** `--cache-embedded-mtls-rotation-interval-days`  
**Env:** `KC_CACHE_EMBEDDED_MTLS_ROTATION_INTERVAL_DAYS`<br><br>*property 'cache-embedded-mtls-enabled' is enabled일 때만 사용 가능* | *Integer* | `30` |
| **`cache-embedded-mtls-trust-store-file`**<br>트러스트스토어(Truststore) 파일 경로입니다.<br><br>It should contain the trusted certificates or the Certificate Authority that signed the certificates. By default, it lookup `cache-mtls-truststore.p12` under conf/ directory.<br><br>**CLI:** `--cache-embedded-mtls-trust-store-file`  
**Env:** `KC_CACHE_EMBEDDED_MTLS_TRUST_STORE_FILE`<br><br>*property 'cache-embedded-mtls-enabled' is enabled일 때만 사용 가능* | *String* |  |
| **`cache-embedded-mtls-trust-store-password`**<br>트러스트스토어에 액세스하기 위한 비밀번호입니다.<br><br>**CLI:** `--cache-embedded-mtls-trust-store-password`  
**Env:** `KC_CACHE_EMBEDDED_MTLS_TRUST_STORE_PASSWORD`<br><br>*property 'cache-embedded-mtls-enabled' is enabled일 때만 사용 가능* | *String* |  |
| **`cache-embedded-network-bind-address`**<br>클러스터링 전송(clustering transport)에 사용되는 IP 주소입니다.<br><br>By default, SITE_LOCAL is used.<br><br>**CLI:** `--cache-embedded-network-bind-address`  
**Env:** `KC_CACHE_EMBEDDED_NETWORK_BIND_ADDRESS`<br><br>*Infinispan clustered embedded is enabled일 때만 사용 가능* | *String* |  |
| **`cache-embedded-network-bind-port`**<br>클러스터링 전송이 바인딩할 포트입니다.<br><br>By default, port 7800 is used.<br><br>**CLI:** `--cache-embedded-network-bind-port`  
**Env:** `KC_CACHE_EMBEDDED_NETWORK_BIND_PORT`<br><br>*Infinispan clustered embedded is enabled일 때만 사용 가능* | *Integer* |  |
| **`cache-embedded-network-external-address`**<br>클러스터 내 다른 인스턴스가 이 노드에 연결하는 데 사용할 IP 주소입니다.<br><br>Set only if it is different to cache-embedded-network-bind-address, for example when this instance is behind a firewall.<br><br>**CLI:** `--cache-embedded-network-external-address`  
**Env:** `KC_CACHE_EMBEDDED_NETWORK_EXTERNAL_ADDRESS`<br><br>*Infinispan clustered embedded is enabled일 때만 사용 가능* | *String* |  |
| **`cache-embedded-network-external-port`**<br>클러스터 내 다른 인스턴스가 이 노드에 연결하는 데 사용할 포트입니다.<br><br>Set only if it is different to cache-embedded-network-bind-port, for example when this instance is behind a firewall<br><br>**CLI:** `--cache-embedded-network-external-port`  
**Env:** `KC_CACHE_EMBEDDED_NETWORK_EXTERNAL_PORT`<br><br>*Infinispan clustered embedded is enabled일 때만 사용 가능* | *Integer* |  |
| **`cache-embedded-offline-client-sessions-max-count`**<br>offlineClientSessions 캐시가 메모리에 저장할 수 있는 최대 항목 수입니다.<br><br>**CLI:** `--cache-embedded-offline-client-sessions-max-count`  
**Env:** `KC_CACHE_EMBEDDED_OFFLINE_CLIENT_SESSIONS_MAX_COUNT`<br><br>*embedded Infinispan clusters configured일 때만 사용 가능* | *Integer* |  |
| **`cache-embedded-offline-sessions-max-count`**<br>offlineSessions 캐시가 메모리에 저장할 수 있는 최대 항목 수입니다.<br><br>**CLI:** `--cache-embedded-offline-sessions-max-count`  
**Env:** `KC_CACHE_EMBEDDED_OFFLINE_SESSIONS_MAX_COUNT`<br><br>*embedded Infinispan clusters configured일 때만 사용 가능* | *Integer* |  |
| **`cache-embedded-realms-max-count`**<br>realms 캐시가 메모리에 저장할 수 있는 최대 항목 수입니다.<br><br>**CLI:** `--cache-embedded-realms-max-count`  
**Env:** `KC_CACHE_EMBEDDED_REALMS_MAX_COUNT` | *Integer* |  |
| **`cache-embedded-sessions-max-count`**<br>sessions 캐시가 메모리에 저장할 수 있는 최대 항목 수입니다.<br><br>**CLI:** `--cache-embedded-sessions-max-count`  
**Env:** `KC_CACHE_EMBEDDED_SESSIONS_MAX_COUNT`<br><br>*embedded Infinispan clusters configured일 때만 사용 가능* | *Integer* |  |
| **`cache-embedded-users-max-count`**<br>users 캐시가 메모리에 저장할 수 있는 최대 항목 수입니다.<br><br>**CLI:** `--cache-embedded-users-max-count`  
**Env:** `KC_CACHE_EMBEDDED_USERS_MAX_COUNT` | *Integer* |  |
| **`cache-metrics-histograms-enabled`**<br>임베디드 캐시의 메트릭에 히스토그램(histogram)을 활성화합니다.<br><br>**CLI:** `--cache-metrics-histograms-enabled`  
**Env:** `KC_CACHE_METRICS_HISTOGRAMS_ENABLED`<br><br>*metrics are enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`cache-remote-backup-sites`**<br>외부 Infinispan 클러스터가 Keycloak 데이터를 백업할 백업 사이트 이름 목록을 구성합니다.<br><br>**CLI:** `--cache-remote-backup-sites`  
**Env:** `KC_CACHE_REMOTE_BACKUP_SITES`<br><br>*remote host is set일 때만 사용 가능* | *List* |  |
| **`cache-remote-host`**<br>외부 Infinispan 클러스터의 호스트명입니다.<br><br>Available only when feature `multi-site` or `clusterless` is set.<br><br>**CLI:** `--cache-remote-host`  
**Env:** `KC_CACHE_REMOTE_HOST` | *String* |  |
| **`cache-remote-password`**<br>외부 Infinispan 클러스터 인증용 비밀번호입니다.<br><br>It is optional if connecting to an unsecure external Infinispan cluster. If the option is specified, `cache-remote-username` is required as well.<br><br>**CLI:** `--cache-remote-password`  
**Env:** `KC_CACHE_REMOTE_PASSWORD`<br><br>*remote host is set일 때만 사용 가능* | *String* |  |
| **`cache-remote-port`**<br>외부 Infinispan 클러스터의 포트입니다.<br><br>**CLI:** `--cache-remote-port`  
**Env:** `KC_CACHE_REMOTE_PORT`<br><br>*remote host is set일 때만 사용 가능* | *Integer* | `11222` |
| **`cache-remote-tls-enabled`**<br>보안이 적용된 원격 Infinispan 서버와 통신하기 위한 TLS 지원을 활성화합니다.<br><br>Recommended to be enabled in production.<br><br>**CLI:** `--cache-remote-tls-enabled`  
**Env:** `KC_CACHE_REMOTE_TLS_ENABLED`<br><br>*remote host is set일 때만 사용 가능* | `true`, `false` | `true` |
| **`cache-remote-username`**<br>외부 Infinispan 클러스터 인증용 사용자 이름입니다.<br><br>It is optional if connecting to an unsecure external Infinispan cluster. If the option is specified, `cache-remote-password` is required as well.<br><br>**CLI:** `--cache-remote-username`  
**Env:** `KC_CACHE_REMOTE_USERNAME`<br><br>*remote host is set일 때만 사용 가능* | *String* |  |
| **`cache-stack`**<br>클러스터 통신 및 노드 검색에 사용할 기본 스택(stack)을 정의합니다.<br><br>Defaults to `jdbc-ping` if not set.<br><br>**CLI:** `--cache-stack`  
**Env:** `KC_CACHE_STACK`<br><br>*'cache' type is set to 'ispn'일 때만 사용 가능* | `jdbc-ping`, `kubernetes` (deprecated), `jdbc-ping-udp` (deprecated), `tcp` (deprecated), `udp` (deprecated), `ec2` (deprecated), `azure` (deprecated), `google` (deprecated), or any |  |

## 구성(Config)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`config-keystore`**<br>KeyStore 구성 소스(Configuration Source)의 경로를 지정합니다.<br><br>**CLI:** `--config-keystore`  
**Env:** `KC_CONFIG_KEYSTORE` | *String* |  |
| **`config-keystore-password`**<br>KeyStore 구성 소스의 비밀번호를 지정합니다.<br><br>**CLI:** `--config-keystore-password`  
**Env:** `KC_CONFIG_KEYSTORE_PASSWORD` | *String* |  |
| **`config-keystore-type`**<br>KeyStore 구성 소스의 유형을 지정합니다.<br><br>**CLI:** `--config-keystore-type`  
**Env:** `KC_CONFIG_KEYSTORE_TYPE` | *String* | `PKCS12` |

## 데이터베이스(Database)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`db`**<br>데이터베이스 벤더(vendor)입니다.<br><br>In production mode the default value of `dev-file` is deprecated, you should explicitly specify the db instead.<br><br>**CLI:** `--db`  
**Env:** `KC_DB` | `dev-file`, `dev-mem`, `mariadb`, `mssql`, `mysql`, `oracle`, `postgres`, `tidb` | `dev-file` |
| **`db-connect-timeout`**<br>JDBC 드라이버 연결 제한 시간(connection timeout) 및 로그인 제한 시간(login timeout)을 설정합니다.<br><br>May be an ISO 8601 duration value, an integer number of seconds, or an integer followed by one of [ms, h, m, s, d].<br><br>**CLI:** `--db-connect-timeout`  
**Env:** `KC_DB_CONNECT_TIMEOUT` | *String* | `10s` |
| **`db-debug-jpql`**<br>JPA SQL 문 생성을 디버그하기 위해 SQL 문에 JPQL 정보를 주석으로 추가합니다.<br><br>**CLI:** `--db-debug-jpql`  
**Env:** `KC_DB_DEBUG_JPQL` | `true`, `false` | `false` |
| **`db-driver`**<br>JDBC 드라이버의 완전한 정규화 클래스 이름(fully qualified class name)입니다.<br><br>If not set, a default driver is set accordingly to the chosen database.<br><br>**CLI:** `--db-driver`  
**Env:** `KC_DB_DRIVER` | *String* |  |
| **`db-log-slow-queries-threshold`**<br>설정된 임계값보다 느린 SQL 문을 로거로 기록합니다.<br><br>hibernate.SQL_SLOW and log-level info.<br><br>**CLI:** `--db-log-slow-queries-threshold`  
**Env:** `KC_DB_LOG_SLOW_QUERIES_THRESHOLD` | *Integer* | `10000` |
| **`db-password`**<br>데이터베이스 사용자의 비밀번호입니다.<br><br>**CLI:** `--db-password`  
**Env:** `KC_DB_PASSWORD` | *String* |  |
| **`db-pool-initial-size`**<br>연결 풀의 초기 크기입니다.<br><br>**CLI:** `--db-pool-initial-size`  
**Env:** `KC_DB_POOL_INITIAL_SIZE` | *Integer* |  |
| **`db-pool-max-lifetime`**<br>The maximum time a connection remains in the pool, after which it will be closed upon return and replaced as necessary.<br><br>May be an ISO 8601 duration value, an integer number of seconds, or an integer followed by one of [ms, h, m, s, d].<br><br>**CLI:** `--db-pool-max-lifetime`  
**Env:** `KC_DB_POOL_MAX_LIFETIME` | *String* |  |
| **`db-pool-max-size`**<br>연결 풀의 최대 크기입니다.<br><br>**CLI:** `--db-pool-max-size`  
**Env:** `KC_DB_POOL_MAX_SIZE` | *Integer* | `100` |
| **`db-pool-min-size`**<br>연결 풀의 최소 크기입니다.<br><br>**CLI:** `--db-pool-min-size`  
**Env:** `KC_DB_POOL_MIN_SIZE` | *Integer* |  |
| **`db-schema`**<br>사용할 데이터베이스 스키마(schema)입니다.<br><br>**CLI:** `--db-schema`  
**Env:** `KC_DB_SCHEMA` | *String* |  |
| **`db-tls-mode`**<br>데이터베이스 연결의 TLS 모드를 설정합니다.<br><br>If disabled, it uses the driver&#8217;s default value. When set to verify-server, it enables encryption and server identity verification. The database server certificate or Certificate Authority (CA) certificate is required.<br><br>**CLI:** `--db-tls-mode`  
**Env:** `KC_DB_TLS_MODE` | `disabled`, `verify-server` | `disabled` |
| **`db-tls-trust-store-file`**<br>The path to the truststore file containing the database server certificates or Certificate Authority (CA) certificates used to verify the database server&#8217;s identity.<br><br>**CLI:** `--db-tls-trust-store-file`  
**Env:** `KC_DB_TLS_TRUST_STORE_FILE` | *File* |  |
| **`db-tls-trust-store-password`**<br>The password to access the truststore file specified in db-tls-trust-store-file (if required and supported by the JDBC driver).<br><br>**CLI:** `--db-tls-trust-store-password`  
**Env:** `KC_DB_TLS_TRUST_STORE_PASSWORD` | *String* |  |
| **`db-tls-trust-store-type`**<br>트러스트스토어 파일의 유형입니다.<br><br>Common values include `JKS` (Java KeyStore) and `PKCS12`. If not specified, it uses the driver&#8217;s default.<br><br>**CLI:** `--db-tls-trust-store-type`  
**Env:** `KC_DB_TLS_TRUST_STORE_TYPE` | *String* |  |
| **`db-url`**<br>전체 데이터베이스 JDBC URL입니다.<br><br>If not provided, a default URL is set based on the selected database vendor. For instance, if using `postgres`, the default JDBC URL would be `jdbc:postgresql://localhost/keycloak`.<br><br>**CLI:** `--db-url`  
**Env:** `KC_DB_URL` | *String* |  |
| **`db-url-database`**<br>선택한 벤더의 기본 JDBC URL에서 데이터베이스 이름을 설정합니다.<br><br>If the `db-url` option is set, this option is ignored.<br><br>**CLI:** `--db-url-database`  
**Env:** `KC_DB_URL_DATABASE` | *String* |  |
| **`db-url-host`**<br>선택한 벤더의 기본 JDBC URL에서 호스트명을 설정합니다.<br><br>If the `db-url` option is set, this option is ignored.<br><br>**CLI:** `--db-url-host`  
**Env:** `KC_DB_URL_HOST` | *String* |  |
| **`db-url-port`**<br>선택한 벤더의 기본 JDBC URL에서 포트를 설정합니다.<br><br>If the `db-url` option is set, this option is ignored.<br><br>**CLI:** `--db-url-port`  
**Env:** `KC_DB_URL_PORT` | *Integer* |  |
| **`db-url-properties`**<br>선택한 벤더의 기본 JDBC URL의 속성을 설정합니다.<br><br>Make sure to set the properties accordingly to the format expected by the database vendor, as well as appending the right character at the beginning of this property value. If the `db-url` option is set, this option is ignored.<br><br>**CLI:** `--db-url-properties`  
**Env:** `KC_DB_URL_PROPERTIES` | *String* |  |
| **`db-username`**<br>데이터베이스 사용자의 사용자 이름입니다.<br><br>**CLI:** `--db-username`  
**Env:** `KC_DB_USERNAME` | *String* |  |

## 데이터베이스 - 추가 데이터소스(Database - additional datasources)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`db-debug-jpql-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>Add JPQL information as comments to SQL statements to debug JPA SQL statement generation.<br><br>**CLI:** `--db-debug-jpql-&lt;datasource&gt;`  
**Env:** `KC_DB_DEBUG_JPQL_&lt;DATASOURCE&gt;` | `true`, `false` | `false` |
| **`db-driver-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The fully qualified class name of the JDBC driver. If not set, a default driver is set accordingly to the chosen database.<br><br>**CLI:** `--db-driver-&lt;datasource&gt;`  
**Env:** `KC_DB_DRIVER_&lt;DATASOURCE&gt;` | *String* |  |
| **`db-enabled-&lt;datasource&gt;`**<br>이름이 지정된 데이터소스 `<datasource>`를 런타임에 활성화할지 여부입니다.<br><br>**CLI:** `--db-enabled-&lt;datasource&gt;`  
**Env:** `KC_DB_ENABLED_&lt;DATASOURCE&gt;` | `true`, `false` | `true` |
| **`db-kind-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The database vendor. In production mode the default value of `dev-file` is deprecated, you should explicitly specify the db instead.<br><br>**CLI:** `--db-kind-&lt;datasource&gt;`  
**Env:** `KC_DB_KIND_&lt;DATASOURCE&gt;` | `dev-file`, `dev-mem`, `mariadb`, `mssql`, `mysql`, `oracle`, `postgres`, `tidb` |  |
| **`db-log-slow-queries-threshold-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>Log SQL statements slower than the configured threshold with logger org.hibernate.SQL_SLOW and log-level info.<br><br>**CLI:** `--db-log-slow-queries-threshold-&lt;datasource&gt;`  
**Env:** `KC_DB_LOG_SLOW_QUERIES_THRESHOLD_&lt;DATASOURCE&gt;` | *Integer* | `10000` |
| **`db-password-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The password of the database user.<br><br>**CLI:** `--db-password-&lt;datasource&gt;`  
**Env:** `KC_DB_PASSWORD_&lt;DATASOURCE&gt;` | *String* |  |
| **`db-pool-initial-size-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The initial size of the connection pool.<br><br>**CLI:** `--db-pool-initial-size-&lt;datasource&gt;`  
**Env:** `KC_DB_POOL_INITIAL_SIZE_&lt;DATASOURCE&gt;` | *Integer* |  |
| **`db-pool-max-size-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The maximum size of the connection pool.<br><br>**CLI:** `--db-pool-max-size-&lt;datasource&gt;`  
**Env:** `KC_DB_POOL_MAX_SIZE_&lt;DATASOURCE&gt;` | *Integer* | `100` |
| **`db-pool-min-size-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The minimal size of the connection pool.<br><br>**CLI:** `--db-pool-min-size-&lt;datasource&gt;`  
**Env:** `KC_DB_POOL_MIN_SIZE_&lt;DATASOURCE&gt;` | *Integer* |  |
| **`db-schema-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The database schema to be used.<br><br>**CLI:** `--db-schema-&lt;datasource&gt;`  
**Env:** `KC_DB_SCHEMA_&lt;DATASOURCE&gt;` | *String* |  |
| **`db-tls-mode-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>Sets the TLS mode for the database connection. If disabled, it uses the driver&#8217;s default value. When set to verify-server, it enables encryption and server identity verification. The database server certificate or Certificate Authority (CA) certificate is required.<br><br>**CLI:** `--db-tls-mode-&lt;datasource&gt;`  
**Env:** `KC_DB_TLS_MODE_&lt;DATASOURCE&gt;` | `disabled`, `verify-server` | `disabled` |
| **`db-tls-trust-store-file-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The path to the truststore file containing the database server certificates or Certificate Authority (CA) certificates used to verify the database server&#8217;s identity.<br><br>**CLI:** `--db-tls-trust-store-file-&lt;datasource&gt;`  
**Env:** `KC_DB_TLS_TRUST_STORE_FILE_&lt;DATASOURCE&gt;` | *File* |  |
| **`db-tls-trust-store-password-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The password to access the truststore file specified in db-tls-trust-store-file (if required and supported by the JDBC driver).<br><br>**CLI:** `--db-tls-trust-store-password-&lt;datasource&gt;`  
**Env:** `KC_DB_TLS_TRUST_STORE_PASSWORD_&lt;DATASOURCE&gt;` | *String* |  |
| **`db-tls-trust-store-type-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The type of the truststore file. Common values include `JKS` (Java KeyStore) and `PKCS12`. If not specified, it uses the driver&#8217;s default.<br><br>**CLI:** `--db-tls-trust-store-type-&lt;datasource&gt;`  
**Env:** `KC_DB_TLS_TRUST_STORE_TYPE_&lt;DATASOURCE&gt;` | *String* |  |
| **`db-url-database-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>Sets the database name of the default JDBC URL of the chosen vendor. If the `db-url` option is set, this option is ignored.<br><br>**CLI:** `--db-url-database-&lt;datasource&gt;`  
**Env:** `KC_DB_URL_DATABASE_&lt;DATASOURCE&gt;` | *String* |  |
| **`db-url-full-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The full database JDBC URL. If not provided, a default URL is set based on the selected database vendor. For instance, if using `postgres`, the default JDBC URL would be `jdbc:postgresql://localhost/keycloak`.<br><br>**CLI:** `--db-url-full-&lt;datasource&gt;`  
**Env:** `KC_DB_URL_FULL_&lt;DATASOURCE&gt;` | *String* |  |
| **`db-url-host-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>Sets the hostname of the default JDBC URL of the chosen vendor. If the `db-url` option is set, this option is ignored.<br><br>**CLI:** `--db-url-host-&lt;datasource&gt;`  
**Env:** `KC_DB_URL_HOST_&lt;DATASOURCE&gt;` | *String* |  |
| **`db-url-port-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>Sets the port of the default JDBC URL of the chosen vendor. If the `db-url` option is set, this option is ignored.<br><br>**CLI:** `--db-url-port-&lt;datasource&gt;`  
**Env:** `KC_DB_URL_PORT_&lt;DATASOURCE&gt;` | *Integer* |  |
| **`db-url-properties-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>Sets the properties of the default JDBC URL of the chosen vendor. Make sure to set the properties accordingly to the format expected by the database vendor, as well as appending the right character at the beginning of this property value. If the `db-url` option is set, this option is ignored.<br><br>**CLI:** `--db-url-properties-&lt;datasource&gt;`  
**Env:** `KC_DB_URL_PROPERTIES_&lt;DATASOURCE&gt;` | *String* |  |
| **`db-username-&lt;datasource&gt;`**<br>이름이 지정된 `<datasource>`에 사용됩니다.<br><br>The username of the database user.<br><br>**CLI:** `--db-username-&lt;datasource&gt;`  
**Env:** `KC_DB_USERNAME_&lt;DATASOURCE&gt;` | *String* |  |

## 트랜잭션(Transaction)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`transaction-default-timeout`**<br>기본 트랜잭션(transaction) 제한 시간입니다.<br><br>May be an ISO 8601 duration value, an integer number of seconds, or an integer followed by one of [ms, h, m, s, d].<br><br>**CLI:** `--transaction-default-timeout`  
**Env:** `KC_TRANSACTION_DEFAULT_TIMEOUT` | *String* | `5m` |
| **`transaction-setup-timeout`**<br>데이터베이스 마이그레이션(migration)/가져오기(import)/내보내기(export) 트랜잭션의 제한 시간입니다.<br><br>May be an ISO 8601 duration value, an integer number of seconds, or an integer followed by one of [ms, h, m, s, d].<br><br>**CLI:** `--transaction-setup-timeout`  
**Env:** `KC_TRANSACTION_SETUP_TIMEOUT` | *String* | `30m` |
| **`transaction-xa-enabled`**<br>`true`로 설정하면 XA 데이터소스가 사용됩니다.<br><br>**CLI:** `--transaction-xa-enabled`  
**Env:** `KC_TRANSACTION_XA_ENABLED` | `true`, `false` | `false` |
| **`transaction-xa-enabled-&lt;datasource&gt;`**<br>`true`로 설정하면 `<datasource>` 데이터소스에 XA가 사용됩니다.<br><br>**CLI:** `--transaction-xa-enabled-&lt;datasource&gt;`  
**Env:** `KC_TRANSACTION_XA_ENABLED_&lt;DATASOURCE&gt;` | `true`, `false` | `true` |

## 기능(Feature)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`feature-&lt;name&gt;`**<br>특정 기능(feature) `<feature>`을 활성화/비활성화합니다.<br><br>It takes precedence over the `features`, and `features-disabled` options. Possible values are: `enabled`, `disabled`, or specific version (lowercase) that will be enabled (f.e. `v2`)<br><br>**CLI:** `--feature-&lt;name&gt;`  
**Env:** `KC_FEATURE_&lt;NAME&gt;` | *String* |  |
| **`features`**<br>하나 이상의 기능(feature) 세트를 활성화합니다.<br><br>**CLI:** `--features`  
**Env:** `KC_FEATURES` | `account-api[:v1]`, `account[:v3]`, `admin-api[:v1]`, `admin-fine-grained-authz[:v1,v2]`, `admin[:v2]`, `authorization[:v1]`, `ciba[:v1]`, `cimd[:v1]`, `client-admin-api[:v2]`, `client-auth-federated[:v1]`, `client-policies[:v1]`, `client-secret-rotation[:v1]`, `client-types[:v1]`, `clusterless[:v1]`, `db-tidb[:v1]`, `declarative-ui[:v1]`, `device-flow[:v1]`, `docker[:v1]`, `dpop[:v1]`, `dynamic-scopes[:v1]`, `fips[:v1]`, `hostname[:v2]`, `http-optimized-serializers[:v1]`, `identity-brokering-api[:v1,v2]`, `impersonation[:v1]`, `instagram-broker[:v1]`, `ipa-tuura-federation[:v1]`, `jwt-authorization-grant[:v1]`, `kerberos[:v1]`, `kubernetes-service-accounts[:v1]`, `log-mdc[:v1]`, `login[:v2,v1]`, `logout-all-sessions[:v1]`, `multi-site[:v1]`, `oid4vc-vci-preauth-code[:v1]`, `oid4vc-vci[:v1]`, `openapi[:v1]`, `opentelemetry-logs[:v1]`, `opentelemetry-metrics[:v1]`, `opentelemetry[:v1]`, `organization[:v1]`, `par[:v1]`, `passkeys-conditional-ui-authenticator[:v1]`, `passkeys[:v1]`, `persistent-user-sessions[:v1]`, `preview`, `quick-theme[:v1]`, `recovery-codes[:v1]`, `resource-indicators[:v1]`, `rolling-updates[:v1,v2]`, `scim-api[:v1]`, `scripts[:v1]`, `spiffe[:v1]`, `step-up-authentication-saml[:v1]`, `step-up-authentication[:v1]`, `token-exchange-external-internal[:v2]`, `token-exchange-standard[:v2]`, `token-exchange[:v1]`, `transient-users[:v1]`, `update-email[:v1]`, `user-event-metrics[:v1]`, `web-authn[:v1]`, `workflows[:v1]` |  |
| **`features-disabled`**<br>하나 이상의 기능(feature) 세트를 비활성화합니다.<br><br>**CLI:** `--features-disabled`  
**Env:** `KC_FEATURES_DISABLED` | `account`, `account-api`, `admin`, `admin-api`, `admin-fine-grained-authz`, `authorization`, `ciba`, `cimd`, `client-admin-api`, `client-auth-federated`, `client-policies`, `client-secret-rotation`, `client-types`, `clusterless`, `db-tidb`, `declarative-ui`, `device-flow`, `docker`, `dpop`, `dynamic-scopes`, `fips`, `http-optimized-serializers`, `identity-brokering-api`, `impersonation`, `instagram-broker`, `ipa-tuura-federation`, `jwt-authorization-grant`, `kerberos`, `kubernetes-service-accounts`, `log-mdc`, `login`, `logout-all-sessions`, `multi-site`, `oid4vc-vci`, `oid4vc-vci-preauth-code`, `openapi`, `opentelemetry`, `opentelemetry-logs`, `opentelemetry-metrics`, `organization`, `par`, `passkeys`, `passkeys-conditional-ui-authenticator`, `persistent-user-sessions`, `preview`, `quick-theme`, `recovery-codes`, `resource-indicators`, `scim-api`, `scripts`, `spiffe`, `step-up-authentication`, `step-up-authentication-saml`, `token-exchange`, `token-exchange-external-internal`, `token-exchange-standard`, `transient-users`, `update-email`, `user-event-metrics`, `web-authn`, `workflows` |  |

## 호스트명 v2(Hostname v2)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`hostname`**<br>서버가 노출되는 주소입니다.<br><br>Can be a full URL, or just a hostname. When only hostname is provided, scheme, port and context path are resolved from the request.<br><br>**CLI:** `--hostname`  
**Env:** `KC_HOSTNAME`<br><br>*hostname:v2 feature is enabled일 때만 사용 가능* | *String* |  |
| **`hostname-admin`**<br>관리 콘솔(administration console)에 접근하기 위한 주소입니다.<br><br>Use this option if you are exposing the administration console using a reverse proxy on a different address than specified in the `hostname` option.<br><br>**CLI:** `--hostname-admin`  
**Env:** `KC_HOSTNAME_ADMIN`<br><br>*hostname:v2 feature is enabled일 때만 사용 가능* | *String* |  |
| **`hostname-backchannel-dynamic`**<br>호스트명, 스키마, 포트 및 컨텍스트 경로를 포함한 백채널(backchannel) URL의 동적 확인을 활성화합니다.<br><br>Set to true if your application accesses Keycloak via a private network. If set to true, `hostname` option needs to be specified as a full URL.<br><br>**CLI:** `--hostname-backchannel-dynamic`  
**Env:** `KC_HOSTNAME_BACKCHANNEL_DYNAMIC`<br><br>*hostname:v2 feature is enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`hostname-debug`**<br>/realms/master/hostname-debug에서 접근 가능한 호스트명 디버그 페이지를 토글합니다.<br><br>**CLI:** `--hostname-debug`  
**Env:** `KC_HOSTNAME_DEBUG`<br><br>*hostname:v2 feature is enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`hostname-strict`**<br>요청 헤더에서 호스트명을 동적으로 확인하는 기능을 비활성화합니다.<br><br>Should always be set to true in production, unless your reverse proxy overwrites the Host header. If enabled, the `hostname` option needs to be specified.<br><br>**CLI:** `--hostname-strict`  
**Env:** `KC_HOSTNAME_STRICT`<br><br>*hostname:v2 feature is enabled일 때만 사용 가능* | `true`, `false` | `true` |

## HTTP(S)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`http-accept-non-normalized-paths`**<br>If the server should accept paths that are not normalized according to RFC3986 or that contain a double slash (`//`) or semicolon (`;`).<br><br>While accepting those requests might be relevant for legacy applications, it is recommended to disable it to allow for more concise URL filtering.<br><br>**CLI:** `--http-accept-non-normalized-paths`  
**Env:** `KC_HTTP_ACCEPT_NON_NORMALIZED_PATHS` | `true`, `false` | `false` |
| **`http-enabled`**<br>HTTP 리스너(listener)를 활성화합니다.<br><br>Enabled by default in development mode. Typically not enabled in production unless the server is fronted by a TLS termination proxy.<br><br>**CLI:** `--http-enabled`  
**Env:** `KC_HTTP_ENABLED` | `true`, `false` | `false` |
| **`http-host`**<br>HTTP 호스트입니다.<br><br>In prod mode or when running on Windows Subsystem For Linux the default is to bind to all network addresses (0.0.0.0), which means the server may be accessible from other machines on your network. Otherwise defaults to localhost.<br><br>**CLI:** `--http-host`  
**Env:** `KC_HTTP_HOST` | *String* |  |
| **`http-max-queued-requests`**<br>대기 중인 HTTP 요청의 최대 수입니다.<br><br>Use this to shed load in an overload situation. Excess requests will return a "503 Server not Available" response.<br><br>**CLI:** `--http-max-queued-requests`  
**Env:** `KC_HTTP_MAX_QUEUED_REQUESTS` | *Integer* |  |
| **`http-metrics-histograms-enabled`**<br>HTTP 서버 요청 지속 시간에 대한 기본 버킷을 사용하는 히스토그램을 활성화합니다.<br><br>**CLI:** `--http-metrics-histograms-enabled`  
**Env:** `KC_HTTP_METRICS_HISTOGRAMS_ENABLED`<br><br>*metrics are enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`http-metrics-slos`**<br>HTTP 서버 요청에 대한 서비스 수준 목표(Service level objectives)입니다.<br><br>Use this instead of the default histogram, or use it in combination to add additional buckets. Specify a list of comma-separated values defined in milliseconds. Example with buckets from 5ms to 10s: 5,10,25,50,250,500,1000,2500,5000,10000<br><br>**CLI:** `--http-metrics-slos`  
**Env:** `KC_HTTP_METRICS_SLOS`<br><br>*metrics are enabled일 때만 사용 가능* | *String* |  |
| **`http-pool-max-threads`**<br>최대 스레드(thread) 수입니다.<br><br>If this is not specified then it will be automatically sized to the greater of 4 * the number of available processors and 50. For example if there are 4 processors the max threads will be 50. If there are 48 processors it will be 192.<br><br>**CLI:** `--http-pool-max-threads`  
**Env:** `KC_HTTP_POOL_MAX_THREADS` | *Integer* |  |
| **`http-port`**<br>사용되는 HTTP 포트입니다.<br><br>**CLI:** `--http-port`  
**Env:** `KC_HTTP_PORT` | *Integer* | `8080` |
| **`http-relative-path`**<br>리소스를 제공하기 위한 `/` 기준의 상대 경로를 설정합니다.<br><br>The path must start with a `/`.<br><br>**CLI:** `--http-relative-path`  
**Env:** `KC_HTTP_RELATIVE_PATH` | *String* | `/` |
| **`https-certificate-file`**<br>PEM 형식의 서버 인증서 또는 인증서 체인 파일 경로입니다.<br><br>**CLI:** `--https-certificate-file`  
**Env:** `KC_HTTPS_CERTIFICATE_FILE` | *File* |  |
| **`https-certificate-key-file`**<br>PEM 형식의 개인 키 파일 경로입니다.<br><br>**CLI:** `--https-certificate-key-file`  
**Env:** `KC_HTTPS_CERTIFICATE_KEY_FILE` | *File* |  |
| **`https-certificates-reload-period`**<br>https-* 옵션에서 참조하는 키스토어, 트러스트스토어 및 인증서 파일을 다시 로드하는 간격입니다.<br><br>May be an ISO 8601 duration value, an integer number of seconds, or an integer followed by one of [ms, h, m, s, d]. Must be greater than 30 seconds. Use -1 to disable.<br><br>**CLI:** `--https-certificates-reload-period`  
**Env:** `KC_HTTPS_CERTIFICATES_RELOAD_PERIOD` | *String* | `1h` |
| **`https-cipher-suites`**<br>사용할 암호화 스위트(cipher suite)입니다.<br><br>If none is given, a reasonable default is selected.<br><br>**CLI:** `--https-cipher-suites`  
**Env:** `KC_HTTPS_CIPHER_SUITES` | *String* |  |
| **`https-client-auth`**<br>클라이언트 인증(client authentication)을 요청/필수로 지정하도록 서버를 구성합니다.<br><br>**CLI:** `--https-client-auth`  
**Env:** `KC_HTTPS_CLIENT_AUTH` | `none`, `request`, `required` | `none` |
| **`https-key-store-file`**<br>별도의 파일을 지정하는 대신 인증서 정보를 보관하는 키스토어(key store)입니다.<br><br>**CLI:** `--https-key-store-file`  
**Env:** `KC_HTTPS_KEY_STORE_FILE` | *File* |  |
| **`https-key-store-password`**<br>키스토어 파일의 비밀번호입니다.<br><br>**CLI:** `--https-key-store-password`  
**Env:** `KC_HTTPS_KEY_STORE_PASSWORD` | *String* | `password` |
| **`https-key-store-type`**<br>키스토어 파일의 유형입니다.<br><br>If not given, the type is automatically detected based on the file extension. If `fips-mode` is set to `strict` and no value is set, it defaults to `BCFKS`.<br><br>**CLI:** `--https-key-store-type`  
**Env:** `KC_HTTPS_KEY_STORE_TYPE` | *String* |  |
| **`https-port`**<br>사용되는 HTTPS 포트입니다.<br><br>**CLI:** `--https-port`  
**Env:** `KC_HTTPS_PORT` | *Integer* | `8443` |
| **`https-protocols`**<br>명시적으로 활성화할 프로토콜 목록입니다.<br><br>If a value is not supported by the JRE / security configuration, it will be silently ignored.<br><br>**CLI:** `--https-protocols`  
**Env:** `KC_HTTPS_PROTOCOLS` | `TLSv1.3`, `TLSv1.2`, or any | `TLSv1.3,TLSv1.2` |
| **`https-trust-store-file`**<br>신뢰할 인증서 정보를 보관하는 트러스트스토어(trust store)입니다.<br><br>**CLI:** `--https-trust-store-file`  
**Env:** `KC_HTTPS_TRUST_STORE_FILE` | *File* |  |
| **`https-trust-store-password`**<br>트러스트스토어 파일의 비밀번호입니다.<br><br>**CLI:** `--https-trust-store-password`  
**Env:** `KC_HTTPS_TRUST_STORE_PASSWORD` | *String* |  |
| **`https-trust-store-type`**<br>트러스트스토어 파일의 유형입니다.<br><br>If not given, the type is automatically detected based on the file extension. If `fips-mode` is set to `strict` and no value is set, it defaults to `BCFKS`.<br><br>**CLI:** `--https-trust-store-type`  
**Env:** `KC_HTTPS_TRUST_STORE_TYPE` | *String* |  |
| **`shutdown-delay`**<br>서버가 종료를 준비하는 사전 종료(pre-shutdown) 단계의 길이입니다.<br><br>May be an ISO 8601 duration value, an integer number of seconds, or an integer followed by one of [ms, h, m, s, d]. This period allows for loadbalancer reconfiguration and draining of TLS/HTTP keepalive connections.<br><br>**CLI:** `--shutdown-delay`  
**Env:** `KC_SHUTDOWN_DELAY` | *String* | `1s` |
| **`shutdown-timeout`**<br>현재 실행 중인 HTTP 요청이 완료될 때까지 기다리는 종료 대기 시간입니다.<br><br>May be an ISO 8601 duration value, an integer number of seconds, or an integer followed by one of [ms, h, m, s, d].<br><br>**CLI:** `--shutdown-timeout`  
**Env:** `KC_SHUTDOWN_TIMEOUT` | *String* | `1s` |

## HTTP 액세스 로그(HTTP Access log)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`http-access-log-enabled`**<br>HTTP 액세스 로깅(access logging)이 활성화되었는지 여부입니다.<br><br>By default this will log records in console.<br><br>**CLI:** `--http-access-log-enabled`  
**Env:** `KC_HTTP_ACCESS_LOG_ENABLED` | `true`, `false` | `false` |
| **`http-access-log-exclude`**<br>일부 경로를 로깅에서 제외하는 데 사용할 수 있는 정규 표현식입니다.<br><br>For instance, `/realms/my-realm/.*` will exclude all subsequent endpoints for realm `my-realm` from the log.<br><br>**CLI:** `--http-access-log-exclude`  
**Env:** `KC_HTTP_ACCESS_LOG_EXCLUDE`<br><br>*HTTP Access log is enabled일 때만 사용 가능* | *String* |  |
| **`http-access-log-file-enabled`**<br>HTTP 액세스 로깅을 별도의 파일에 기록할지 여부입니다.<br><br>**CLI:** `--http-access-log-file-enabled`  
**Env:** `KC_HTTP_ACCESS_LOG_FILE_ENABLED`<br><br>*HTTP Access log is enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`http-access-log-file-name`**<br>The HTTP access log file base name, which will create a log file name concatenating base and suffix (e.<br><br>g. `keycloak-http-access.log`). The file is located in the `/data/log` directory of the distribution.<br><br>**CLI:** `--http-access-log-file-name`  
**Env:** `KC_HTTP_ACCESS_LOG_FILE_NAME`<br><br>*HTTP Access logging to file is enabled일 때만 사용 가능* | *String* | `keycloak-http-access` |
| **`http-access-log-file-rotate`**<br>HTTP 액세스 로그 파일을 매일 회전(rotation)할지 여부입니다.<br><br>**CLI:** `--http-access-log-file-rotate`  
**Env:** `KC_HTTP_ACCESS_LOG_FILE_ROTATE`<br><br>*HTTP Access logging to file is enabled일 때만 사용 가능* | `true`, `false` | `true` |
| **`http-access-log-file-suffix`**<br>HTTP 액세스 로그 파일 접미사(suffix)입니다.<br><br>When rotation is enabled, a date-based suffix `.{yyyy-MM-dd}` is added before the specified suffix. If multiple rotations occur on the same day, an incremental index is appended to the date.<br><br>**CLI:** `--http-access-log-file-suffix`  
**Env:** `KC_HTTP_ACCESS_LOG_FILE_SUFFIX`<br><br>*HTTP Access logging to file is enabled일 때만 사용 가능* | *String* | `.log` |
| **`http-access-log-masked-cookies`**<br>Set of HTTP Cookie headers whose values must be masked when the `long` pattern or `%{ALL_REQUEST_HEADERS}` format is enabled with the `http-access-log-pattern` option.<br><br>Selected security sensitive cookies are always masked.<br><br>**CLI:** `--http-access-log-masked-cookies`  
**Env:** `KC_HTTP_ACCESS_LOG_MASKED_COOKIES`<br><br>*HTTP Access log is enabled일 때만 사용 가능* | *List* |  |
| **`http-access-log-masked-headers`**<br>Set of HTTP headers whose values must be masked when the `long` pattern or `%{ALL_REQUEST_HEADERS}` format is enabled with the `http-access-log-pattern` option.<br><br>Selected security sensitive headers are always masked.<br><br>**CLI:** `--http-access-log-masked-headers`  
**Env:** `KC_HTTP_ACCESS_LOG_MASKED_HEADERS`<br><br>*HTTP Access log is enabled일 때만 사용 가능* | *List* |  |
| **`http-access-log-pattern`**<br>HTTP 액세스 로그 패턴입니다.<br><br>You can use the available named formats, or use custom format described in Quarkus documentation.<br><br>**CLI:** `--http-access-log-pattern`  
**Env:** `KC_HTTP_ACCESS_LOG_PATTERN`<br><br>*HTTP Access log is enabled일 때만 사용 가능* | `common`, `combined`, `long`, or any | `common` |

## 헬스(Health)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`health-enabled`**<br>서버가 헬스 체크(health check) 엔드포인트를 노출해야 하는지 여부입니다.<br><br>If enabled, health checks are available at the `/health`, `/health/ready` and `/health/live` endpoints.<br><br>**CLI:** `--health-enabled`  
**Env:** `KC_HEALTH_ENABLED` | `true`, `false` | `false` |

## 관리(Management)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`http-management-health-enabled`**<br>관리 인터페이스에 헬스 엔드포인트를 노출할지 여부입니다.<br><br>If false, health endpoints will be exposed on the main interface.<br><br>**CLI:** `--http-management-health-enabled`  
**Env:** `KC_HTTP_MANAGEMENT_HEALTH_ENABLED`<br><br>*health is enabled일 때만 사용 가능* | `true`, `false` | `true` |
| **`http-management-port`**<br>관리 인터페이스(management interface)의 포트입니다.<br><br>Relevant only when something is exposed on the management interface - see the guide for details.<br><br>**CLI:** `--http-management-port`  
**Env:** `KC_HTTP_MANAGEMENT_PORT` | *Integer* | `9000` |
| **`http-management-relative-path`**<br>관리 인터페이스에서 리소스를 제공하기 위한 `/` 기준의 상대 경로를 설정합니다.<br><br>The path must start with a `/`. If not given, the value is inherited from HTTP options. Relevant only when something is exposed on the management interface - see the guide for details.<br><br>**CLI:** `--http-management-relative-path`  
**Env:** `KC_HTTP_MANAGEMENT_RELATIVE_PATH` | *String* | `/` |
| **`http-management-scheme`**<br>관리 인터페이스의 스키마(scheme)를 구성합니다.<br><br>If `inherited`, the management interface will inherit the HTTPS settings of the main interface. If `http`, the management interface will be accessible via HTTP - it will not inherit HTTPS settings and cannot be configured for HTTPS.<br><br>**CLI:** `--http-management-scheme`  
**Env:** `KC_HTTP_MANAGEMENT_SCHEME` | `http`, `inherited` | `inherited` |
| **`https-management-certificate-file`**<br>관리 서버의 PEM 형식 서버 인증서 또는 인증서 체인 파일 경로입니다.<br><br>If not given, the value is inherited from HTTP options. Relevant only when something is exposed on the management interface - see the guide for details.<br><br>**CLI:** `--https-management-certificate-file`  
**Env:** `KC_HTTPS_MANAGEMENT_CERTIFICATE_FILE`<br><br>*http-management-scheme is inherited일 때만 사용 가능* | *File* |  |
| **`https-management-certificate-key-file`**<br>관리 서버의 PEM 형식 개인 키 파일 경로입니다.<br><br>If not given, the value is inherited from HTTP options. Relevant only when something is exposed on the management interface - see the guide for details.<br><br>**CLI:** `--https-management-certificate-key-file`  
**Env:** `KC_HTTPS_MANAGEMENT_CERTIFICATE_KEY_FILE`<br><br>*http-management-scheme is inherited일 때만 사용 가능* | *File* |  |
| **`https-management-certificates-reload-period`**<br>Interval on which to reload key store, trust store, and certificate files referenced by https-management-* options for the management server.<br><br>May be an ISO 8601 duration value, an integer number of seconds, or an integer followed by one of [ms, h, m, s, d]. Must be greater than 30 seconds. Use -1 to disable. If not given, the value is inherited from HTTP options. Relevant only when something is exposed on the management interface - see the guide for details.<br><br>**CLI:** `--https-management-certificates-reload-period`  
**Env:** `KC_HTTPS_MANAGEMENT_CERTIFICATES_RELOAD_PERIOD`<br><br>*http-management-scheme is inherited일 때만 사용 가능* | *String* | `1h` |
| **`https-management-client-auth`**<br>관리 인터페이스에서 클라이언트 인증을 요청/필수로 지정하도록 구성합니다.<br><br>If not given, the value is inherited from HTTP options. Relevant only when something is exposed on the management interface - see the guide for details.<br><br>**CLI:** `--https-management-client-auth`  
**Env:** `KC_HTTPS_MANAGEMENT_CLIENT_AUTH` | `none`, `request`, `required` | `none` |
| **`https-management-key-store-file`**<br>관리 서버에서 별도의 파일을 지정하는 대신 인증서 정보를 보관하는 키스토어입니다.<br><br>If not given, the value is inherited from HTTP options. Relevant only when something is exposed on the management interface - see the guide for details.<br><br>**CLI:** `--https-management-key-store-file`  
**Env:** `KC_HTTPS_MANAGEMENT_KEY_STORE_FILE`<br><br>*http-management-scheme is inherited일 때만 사용 가능* | *File* |  |
| **`https-management-key-store-password`**<br>관리 서버 키스토어 파일의 비밀번호입니다.<br><br>If not given, the value is inherited from HTTP options. Relevant only when something is exposed on the management interface - see the guide for details.<br><br>**CLI:** `--https-management-key-store-password`  
**Env:** `KC_HTTPS_MANAGEMENT_KEY_STORE_PASSWORD`<br><br>*http-management-scheme is inherited일 때만 사용 가능* | *String* | `password` |
| **`legacy-observability-interface`**<br>If metrics/health endpoints should be exposed on the main HTTP server (not recommended).<br><br>If set to true, the management interface is disabled.<br><br>**CLI:** `--legacy-observability-interface`  
**Env:** `KC_LEGACY_OBSERVABILITY_INTERFACE` | `true`, `false` | `false` |

## 메트릭(Metrics)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`metrics-enabled`**<br>서버가 메트릭(metrics)을 노출해야 하는지 여부입니다.<br><br>If enabled, metrics are available at the `/metrics` endpoint.<br><br>**CLI:** `--metrics-enabled`  
**Env:** `KC_METRICS_ENABLED` | `true`, `false` | `false` |

## 프록시(Proxy)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`proxy-headers`**<br>서버가 수락해야 하는 프록시(proxy) 헤더입니다.<br><br>Misconfiguration might leave the server exposed to security vulnerabilities. Takes precedence over the deprecated proxy option.<br><br>**CLI:** `--proxy-headers`  
**Env:** `KC_PROXY_HEADERS` | `forwarded`, `xforwarded` |  |
| **`proxy-protocol-enabled`**<br>서버가 프록시 뒤에서 요청을 처리할 때 HA PROXY 프로토콜을 사용해야 하는지 여부입니다.<br><br>When set to true, the remote address returned will be the one from the actual connecting client. Cannot be enabled when the `proxy-headers` is used.<br><br>**CLI:** `--proxy-protocol-enabled`  
**Env:** `KC_PROXY_PROTOCOL_ENABLED` | `true`, `false` | `false` |
| **`proxy-trusted-addresses`**<br>신뢰할 수 있는 프록시 주소의 쉼표로 구분된 목록입니다.<br><br>If set, then proxy headers from other addresses will be ignored. By default all addresses are trusted. A trusted proxy address is specified as an IP address (IPv4 or IPv6) or Classless Inter-Domain Routing (CIDR) notation. Available only when proxy-headers is set.<br><br>**CLI:** `--proxy-trusted-addresses`  
**Env:** `KC_PROXY_TRUSTED_ADDRESSES` | *List* |  |

## 볼트(Vault)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`vault`**<br>볼트(vault) 프로바이더를 활성화합니다.<br><br>**CLI:** `--vault`  
**Env:** `KC_VAULT` | `file`, `keystore` |  |
| **`vault-dir`**<br>설정된 경우, 지정된 디렉토리 내 파일 내용을 읽어 비밀(secret)을 가져올 수 있습니다.<br><br>**CLI:** `--vault-dir`  
**Env:** `KC_VAULT_DIR` | *Path* |  |
| **`vault-file`**<br>키스토어 파일의 경로입니다.<br><br>**CLI:** `--vault-file`  
**Env:** `KC_VAULT_FILE` | *Path* |  |
| **`vault-pass`**<br>볼트 키스토어의 비밀번호입니다.<br><br>**CLI:** `--vault-pass`  
**Env:** `KC_VAULT_PASS` | *String* |  |
| **`vault-type`**<br>키스토어 파일의 유형을 지정합니다.<br><br>**CLI:** `--vault-type`  
**Env:** `KC_VAULT_TYPE` | *String* | `PKCS12` |

## 로깅(Logging)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`log`**<br>쉼표로 구분된 목록으로 하나 이상의 로그 핸들러(log handler)를 활성화합니다.<br><br>**CLI:** `--log`  
**Env:** `KC_LOG` | `console`, `file`, `syslog` | `console` |
| **`log-async`**<br>모든 핸들러에 비동기적으로 로그를 기록할지 여부를 나타냅니다.<br><br>**CLI:** `--log-async`  
**Env:** `KC_LOG_ASYNC` | `true`, `false` | `false` |
| **`log-console-async`**<br>콘솔에 비동기적으로 로그를 기록할지 여부를 나타냅니다.<br><br>If not set, value from the parent property `log-async` is used.<br><br>**CLI:** `--log-console-async`  
**Env:** `KC_LOG_CONSOLE_ASYNC`<br><br>*Console log handler is activated일 때만 사용 가능* | `true`, `false` | `false` |
| **`log-console-async-queue-length`**<br>콘솔에 로그를 기록할 때 쓰기 플러시(flush) 전에 사용할 큐 길이입니다.<br><br>**CLI:** `--log-console-async-queue-length`  
**Env:** `KC_LOG_CONSOLE_ASYNC_QUEUE_LENGTH`<br><br>*Console log handler is activated and asynchronous logging is enabled일 때만 사용 가능* | *Integer* | `512` |
| **`log-console-color`**<br>콘솔에 로그를 기록할 때 색상 사용을 활성화하거나 비활성화합니다.<br><br>If this is not present then an attempt will be made to guess if the terminal supports color.<br><br>**CLI:** `--log-console-color`  
**Env:** `KC_LOG_CONSOLE_COLOR`<br><br>*Console log handler is activated일 때만 사용 가능* | `true`, `false` |  |
| **`log-console-format`**<br>비구조화(unstructured) 콘솔 로그 항목의 형식입니다.<br><br>If the format has spaces in it, escape the value using "<format>".<br><br>**CLI:** `--log-console-format`  
**Env:** `KC_LOG_CONSOLE_FORMAT`<br><br>*Console log handler is activated일 때만 사용 가능* | *String* | `%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n` |
| **`log-console-include-mdc`**<br>콘솔 로그에 MDC 정보를 포함합니다.<br><br>If the `log-console-format` option is specified, this option has no effect.<br><br>**CLI:** `--log-console-include-mdc`  
**Env:** `KC_LOG_CONSOLE_INCLUDE_MDC`<br><br>*Console log handler and MDC logging are activated일 때만 사용 가능* | `true`, `false` | `true` |
| **`log-console-include-trace`**<br>콘솔 로그에 추적(tracing) 정보를 포함합니다.<br><br>If the `log-console-format` option is specified, this option has no effect.<br><br>**CLI:** `--log-console-include-trace`  
**Env:** `KC_LOG_CONSOLE_INCLUDE_TRACE`<br><br>*Console log handler and Tracing is activated일 때만 사용 가능* | `true`, `false` | `true` |
| **`log-console-json-format`**<br>생성되는 JSON의 형식을 설정합니다.<br><br>**CLI:** `--log-console-json-format`  
**Env:** `KC_LOG_CONSOLE_JSON_FORMAT`<br><br>*Console log handler is activated and output is set to 'json'일 때만 사용 가능* | `default`, `ecs` | `default` |
| **`log-console-level`**<br>콘솔 핸들러의 로그 레벨을 설정합니다.<br><br>It specifies the most verbose log level for logs shown in the output. It respects levels specified in the `log-level` option, which represents the maximal verbosity for the whole logging system. For more information, check the Logging guide.<br><br>**CLI:** `--log-console-level`  
**Env:** `KC_LOG_CONSOLE_LEVEL`<br><br>*Console log handler is activated일 때만 사용 가능* | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` | `all` |
| **`log-console-output`**<br>로그 출력을 JSON 또는 기본(일반) 비구조화 로깅으로 설정합니다.<br><br>**CLI:** `--log-console-output`  
**Env:** `KC_LOG_CONSOLE_OUTPUT`<br><br>*Console log handler is activated일 때만 사용 가능* | `default`, `json` | `default` |
| **`log-file`**<br>로그 파일 경로 및 파일명을 설정합니다.<br><br>**CLI:** `--log-file`  
**Env:** `KC_LOG_FILE`<br><br>*File log handler is activated일 때만 사용 가능* | *File* | `data/log/keycloak.log` |
| **`log-file-async`**<br>파일 로그에 비동기적으로 로그를 기록할지 여부를 나타냅니다.<br><br>If not set, value from the parent property `log-async` is used.<br><br>**CLI:** `--log-file-async`  
**Env:** `KC_LOG_FILE_ASYNC`<br><br>*File log handler is activated일 때만 사용 가능* | `true`, `false` | `false` |
| **`log-file-async-queue-length`**<br>파일 로그에 로그를 기록할 때 쓰기 플러시 전에 사용할 큐 길이입니다.<br><br>**CLI:** `--log-file-async-queue-length`  
**Env:** `KC_LOG_FILE_ASYNC_QUEUE_LENGTH`<br><br>*File log handler is activated and asynchronous logging is enabled일 때만 사용 가능* | *Integer* | `512` |
| **`log-file-format`**<br>파일 로그 항목에 특정 형식을 설정합니다.<br><br>**CLI:** `--log-file-format`  
**Env:** `KC_LOG_FILE_FORMAT`<br><br>*File log handler is activated일 때만 사용 가능* | *String* | `%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n` |
| **`log-file-include-mdc`**<br>파일 로그에 MDC 정보를 포함합니다.<br><br>If the `log-file-format` option is specified, this option has no effect.<br><br>**CLI:** `--log-file-include-mdc`  
**Env:** `KC_LOG_FILE_INCLUDE_MDC`<br><br>*File log handler and MDC logging are activated일 때만 사용 가능* | `true`, `false` | `true` |
| **`log-file-include-trace`**<br>파일 로그에 추적 정보를 포함합니다.<br><br>If the `log-file-format` option is specified, this option has no effect.<br><br>**CLI:** `--log-file-include-trace`  
**Env:** `KC_LOG_FILE_INCLUDE_TRACE`<br><br>*File log handler and Tracing is activated일 때만 사용 가능* | `true`, `false` | `true` |
| **`log-file-json-format`**<br>생성되는 JSON의 형식을 설정합니다.<br><br>**CLI:** `--log-file-json-format`  
**Env:** `KC_LOG_FILE_JSON_FORMAT`<br><br>*File log handler is activated and output is set to 'json'일 때만 사용 가능* | `default`, `ecs` | `default` |
| **`log-file-level`**<br>파일 핸들러의 로그 레벨을 설정합니다.<br><br>It specifies the most verbose log level for logs shown in the output. It respects levels specified in the `log-level` option, which represents the maximal verbosity for the whole logging system. For more information, check the Logging guide.<br><br>**CLI:** `--log-file-level`  
**Env:** `KC_LOG_FILE_LEVEL`<br><br>*File log handler is activated일 때만 사용 가능* | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` | `all` |
| **`log-file-output`**<br>로그 출력을 JSON 또는 기본(일반) 비구조화 로깅으로 설정합니다.<br><br>**CLI:** `--log-file-output`  
**Env:** `KC_LOG_FILE_OUTPUT`<br><br>*File log handler is activated일 때만 사용 가능* | `default`, `json` | `default` |
| **`log-file-rotation-enabled`**<br>로그 파일 회전(rotation)을 활성화합니다.<br><br>**CLI:** `--log-file-rotation-enabled`  
**Env:** `KC_LOG_FILE_ROTATION_ENABLED`<br><br>*File log handler is activated일 때만 사용 가능* | `true`, `false` | `true` |
| **`log-file-rotation-file-suffix`**<br>로그 파일 핸들러 회전 파일 접미사(suffix)를 설정합니다.<br><br>When used, the file will be rotated based on its suffix. Example: `.yyyy-MM-dd` to rotate daily. Note: If the suffix ends with `.zip` or `.gz`, the rotation file will also be compressed.<br><br>**CLI:** `--log-file-rotation-file-suffix`  
**Env:** `KC_LOG_FILE_ROTATION_FILE_SUFFIX`<br><br>*File log handler is activated and log file rotation is enabled일 때만 사용 가능* | *String* |  |
| **`log-file-rotation-max-backup-index`**<br>보관할 최대 백업 로그 파일 수입니다.<br><br>**CLI:** `--log-file-rotation-max-backup-index`  
**Env:** `KC_LOG_FILE_ROTATION_MAX_BACKUP_INDEX`<br><br>*File log handler is activated and log file rotation is enabled일 때만 사용 가능* | *Integer* | `5` |
| **`log-file-rotation-max-file-size`**<br>회전(rotation)이 실행되기 전의 최대 로그 파일 크기입니다.<br><br>Supports size suffixes (e.g. 10M, 1G).<br><br>**CLI:** `--log-file-rotation-max-file-size`  
**Env:** `KC_LOG_FILE_ROTATION_MAX_FILE_SIZE`<br><br>*File log handler is activated and log file rotation is enabled일 때만 사용 가능* | *String* | `10M` |
| **`log-file-rotation-rotate-on-boot`**<br>서버 시작 시 로그 파일을 회전할지 여부를 나타냅니다.<br><br>**CLI:** `--log-file-rotation-rotate-on-boot`  
**Env:** `KC_LOG_FILE_ROTATION_ROTATE_ON_BOOT`<br><br>*File log handler is activated and log file rotation is enabled일 때만 사용 가능* | `true`, `false` | `true` |
| **`log-level`**<br>루트 카테고리의 로그 레벨 또는 쉼표로 구분된 개별 카테고리와 해당 레벨 목록입니다.<br><br>For the root category, you don&#8217;t need to specify a category.<br><br>**CLI:** `--log-level`  
**Env:** `KC_LOG_LEVEL` | *List* | `info` |
| **`log-level-&lt;category&gt;`**<br>카테고리의 로그 레벨입니다.<br><br>Takes precedence over the `log-level` option.<br><br>**CLI:** `--log-level-&lt;category&gt;`  
**Env:** `KC_LOG_LEVEL_&lt;CATEGORY&gt;` | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` |  |
| **`log-mdc-enabled`**<br>Indicates whether to add information about the realm and other information to the mapped diagnostic context.<br><br>All elements will be prefixed with `kc.`<br><br>**CLI:** `--log-mdc-enabled`  
**Env:** `KC_LOG_MDC_ENABLED`<br><br>*log-mdc preview feature is enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`log-mdc-keys`**<br>Defines which information should be added to the mapped diagnostic context as a comma-separated list.<br><br>**CLI:** `--log-mdc-keys`  
**Env:** `KC_LOG_MDC_KEYS`<br><br>*MDC logging is enabled일 때만 사용 가능* | `realmName`, `clientId`, `userId`, `ipAddress`, `org`, `sessionId`, `authenticationSessionId`, `authenticationTabId` | `realmName,clientId,org,sessionId,authenticationSessionId,authenticationTabId` |
| **`log-service-environment`**<br>`service.environment` 로그 출력 속성을 설정합니다.<br><br>environment` field in JSON log entries for all log handlers. In ECS format, defaults to the Quarkus profile if not set.<br><br>**CLI:** `--log-service-environment`  
**Env:** `KC_LOG_SERVICE_ENVIRONMENT` | *String* |  |
| **`log-service-name`**<br>`service.name` 로그 출력 속성을 설정합니다.<br><br>name` field in JSON log entries for all log handlers.<br><br>**CLI:** `--log-service-name`  
**Env:** `KC_LOG_SERVICE_NAME` | *String* | `keycloak` |
| **`log-syslog-app-name`**<br>RFC5424 형식으로 메시지를 포맷할 때 사용할 앱 이름을 설정합니다.<br><br>**CLI:** `--log-syslog-app-name`  
**Env:** `KC_LOG_SYSLOG_APP_NAME`<br><br>*Syslog is activated일 때만 사용 가능* | *String* | `keycloak` |
| **`log-syslog-async`**<br>Syslog에 비동기적으로 로그를 기록할지 여부를 나타냅니다.<br><br>If not set, value from the parent property `log-async` is used.<br><br>**CLI:** `--log-syslog-async`  
**Env:** `KC_LOG_SYSLOG_ASYNC`<br><br>*Syslog is activated일 때만 사용 가능* | `true`, `false` | `false` |
| **`log-syslog-async-queue-length`**<br>Syslog에 로그를 기록할 때 쓰기 플러시 전에 사용할 큐 길이입니다.<br><br>**CLI:** `--log-syslog-async-queue-length`  
**Env:** `KC_LOG_SYSLOG_ASYNC_QUEUE_LENGTH`<br><br>*Syslog is activated and asynchronous logging is enabled일 때만 사용 가능* | *Integer* | `512` |
| **`log-syslog-counting-framing`**<br>`true`인 경우, 전송되는 메시지에 메시지 크기가 접두사로 붙습니다.<br><br>If `protocol-dependent`, the default value is `true` when `log-syslog-protocol` is `tcp` or `ssl-tcp`, otherwise `false`.<br><br>**CLI:** `--log-syslog-counting-framing`  
**Env:** `KC_LOG_SYSLOG_COUNTING_FRAMING`<br><br>*Syslog is activated일 때만 사용 가능* | `true`, `false`, `protocol-dependent` | `protocol-dependent` |
| **`log-syslog-endpoint`**<br>Syslog 서버의 IP 주소와 포트를 설정합니다.<br><br>**CLI:** `--log-syslog-endpoint`  
**Env:** `KC_LOG_SYSLOG_ENDPOINT`<br><br>*Syslog is activated일 때만 사용 가능* | *String* | `localhost:514` |
| **`log-syslog-format`**<br>Syslog 항목에 특정 형식을 설정합니다.<br><br>**CLI:** `--log-syslog-format`  
**Env:** `KC_LOG_SYSLOG_FORMAT`<br><br>*Syslog is activated일 때만 사용 가능* | *String* | `%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n` |
| **`log-syslog-include-mdc`**<br>Syslog에 MDC 정보를 포함합니다.<br><br>If the `log-syslog-format` option is specified, this option has no effect.<br><br>**CLI:** `--log-syslog-include-mdc`  
**Env:** `KC_LOG_SYSLOG_INCLUDE_MDC`<br><br>*Syslog handler and MDC logging are activated일 때만 사용 가능* | `true`, `false` | `true` |
| **`log-syslog-include-trace`**<br>Syslog에 추적 정보를 포함합니다.<br><br>If the `log-syslog-format` option is specified, this option has no effect.<br><br>**CLI:** `--log-syslog-include-trace`  
**Env:** `KC_LOG_SYSLOG_INCLUDE_TRACE`<br><br>*Syslog handler and Tracing is activated일 때만 사용 가능* | `true`, `false` | `true` |
| **`log-syslog-json-format`**<br>생성되는 JSON의 형식을 설정합니다.<br><br>**CLI:** `--log-syslog-json-format`  
**Env:** `KC_LOG_SYSLOG_JSON_FORMAT`<br><br>*Syslog is activated and output is set to 'json'일 때만 사용 가능* | `default`, `ecs` | `default` |
| **`log-syslog-level`**<br>Syslog 핸들러의 로그 레벨을 설정합니다.<br><br>It specifies the most verbose log level for logs shown in the output. It respects levels specified in the `log-level` option, which represents the maximal verbosity for the whole logging system. For more information, check the Logging guide.<br><br>**CLI:** `--log-syslog-level`  
**Env:** `KC_LOG_SYSLOG_LEVEL`<br><br>*Syslog is activated일 때만 사용 가능* | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` | `all` |
| **`log-syslog-max-length`**<br>전송 가능한 메시지의 최대 바이트 길이를 설정합니다.<br><br>The length includes the header and the message. If not set, the default value is 2048 when `log-syslog-type` is rfc5424 (default) and 1024 when `log-syslog-type` is rfc3164.<br><br>**CLI:** `--log-syslog-max-length`  
**Env:** `KC_LOG_SYSLOG_MAX_LENGTH`<br><br>*Syslog is activated일 때만 사용 가능* | *String* |  |
| **`log-syslog-output`**<br>Syslog 출력을 JSON 또는 기본(일반) 비구조화 로깅으로 설정합니다.<br><br>**CLI:** `--log-syslog-output`  
**Env:** `KC_LOG_SYSLOG_OUTPUT`<br><br>*Syslog is activated일 때만 사용 가능* | `default`, `json` | `default` |
| **`log-syslog-protocol`**<br>Syslog 서버 연결에 사용할 프로토콜을 설정합니다.<br><br>**CLI:** `--log-syslog-protocol`  
**Env:** `KC_LOG_SYSLOG_PROTOCOL`<br><br>*Syslog is activated일 때만 사용 가능* | `tcp`, `udp`, `ssl-tcp` | `tcp` |
| **`log-syslog-type`**<br>전송 메시지 형식 지정에 사용할 Syslog 유형을 설정합니다.<br><br>**CLI:** `--log-syslog-type`  
**Env:** `KC_LOG_SYSLOG_TYPE`<br><br>*Syslog is activated일 때만 사용 가능* | `rfc5424`, `rfc3164` | `rfc5424` |

## 텔레메트리(Telemetry, OpenTelemetry)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`telemetry-endpoint`**<br>연결할 OpenTelemetry 엔드포인트입니다.<br><br>**CLI:** `--telemetry-endpoint`  
**Env:** `KC_TELEMETRY_ENDPOINT`<br><br>*any of available OpenTelemetry components (Logs, Metrics, Traces) is turned on일 때만 사용 가능* | *String* | `http://localhost:4317` |
| **`telemetry-header-&lt;header&gt;`**<br>General OpenTelemetry header that will be part of the exporter request (mainly useful for providing Authorization header).<br><br>Check the documentation on how to set environment variables for headers containing special characters or custom case-sensitive headers.<br><br>**CLI:** `--telemetry-header-&lt;header&gt;`  
**Env:** `KC_TELEMETRY_HEADER_&lt;HEADER&gt;`<br><br>*any of available OpenTelemetry components (Logs, Metrics, Traces) is turned on일 때만 사용 가능* | *String* |  |
| **`telemetry-logs-enabled`**<br>OpenTelemetry 로그를 처리하는 대상으로 로그 내보내기를 활성화합니다.<br><br>**CLI:** `--telemetry-logs-enabled`  
**Env:** `KC_TELEMETRY_LOGS_ENABLED`<br><br>*feature 'opentelemetry-logs:v1' is enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`telemetry-logs-endpoint`**<br>로그를 내보낼 OpenTelemetry 엔드포인트입니다.<br><br>If not given, the value is inherited from the `telemetry-endpoint` option.<br><br>**CLI:** `--telemetry-logs-endpoint`  
**Env:** `KC_TELEMETRY_LOGS_ENDPOINT`<br><br>*Telemetry Logs functionality ('telemetry-logs-enabled') is enabled일 때만 사용 가능* | *String* |  |
| **`telemetry-logs-header-&lt;header&gt;`**<br>OpenTelemetry header that will be part of the log exporter request (mainly useful for providing Authorization header).<br><br>Check the documentation on how to set environment variables for headers containing special characters or custom case-sensitive headers.<br><br>**CLI:** `--telemetry-logs-header-&lt;header&gt;`  
**Env:** `KC_TELEMETRY_LOGS_HEADER_&lt;HEADER&gt;`<br><br>*Telemetry Logs functionality ('telemetry-logs-enabled') is enabled일 때만 사용 가능* | *String* |  |
| **`telemetry-logs-level`**<br>텔레메트리 엔드포인트로 내보내는 가장 상세한 로그 레벨입니다.<br><br>For more information, check the Telemetry guide.<br><br>**CLI:** `--telemetry-logs-level`  
**Env:** `KC_TELEMETRY_LOGS_LEVEL`<br><br>*Telemetry Logs functionality ('telemetry-logs-enabled') is enabled일 때만 사용 가능* | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` | `all` |
| **`telemetry-logs-protocol`**<br>로그 내보내기에 사용되는 OpenTelemetry 프로토콜입니다.<br><br>If not given, the value is inherited from the `telemetry-protocol` option.<br><br>**CLI:** `--telemetry-logs-protocol`  
**Env:** `KC_TELEMETRY_LOGS_PROTOCOL`<br><br>*Telemetry Logs functionality ('telemetry-logs-enabled') is enabled일 때만 사용 가능* | `grpc`, `http/protobuf` |  |
| **`telemetry-metrics-enabled`**<br>OpenTelemetry 메트릭을 처리하는 대상으로 메트릭 내보내기를 활성화합니다.<br><br>**CLI:** `--telemetry-metrics-enabled`  
**Env:** `KC_TELEMETRY_METRICS_ENABLED`<br><br>*metrics and feature 'opentelemetry-metrics:v1' are enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`telemetry-metrics-endpoint`**<br>메트릭을 위해 연결할 OpenTelemetry 엔드포인트입니다.<br><br>If not given, the value is inherited from the `telemetry-endpoint` option.<br><br>**CLI:** `--telemetry-metrics-endpoint`  
**Env:** `KC_TELEMETRY_METRICS_ENDPOINT`<br><br>*metrics ('metrics-enabled') and Telemetry Metrics functionality ('telemetry-metrics-enabled') are enabled일 때만 사용 가능* | *String* |  |
| **`telemetry-metrics-header-&lt;header&gt;`**<br>OpenTelemetry header that will be part of the metrics exporter request (mainly useful for providing Authorization header).<br><br>Check the documentation on how to set environment variables for headers containing special characters or custom case-sensitive headers.<br><br>**CLI:** `--telemetry-metrics-header-&lt;header&gt;`  
**Env:** `KC_TELEMETRY_METRICS_HEADER_&lt;HEADER&gt;`<br><br>*metrics ('metrics-enabled') and Telemetry Metrics functionality ('telemetry-metrics-enabled') are enabled일 때만 사용 가능* | *String* |  |
| **`telemetry-metrics-interval`**<br>The interval between the start of two metric export attempts to the destination handling OpenTelemetry metrics data.<br><br>It accepts simplified format for time units as java.time.Duration (like 5000ms, 30s, 5m, 1h). If the value is only a number, it represents time in seconds.<br><br>**CLI:** `--telemetry-metrics-interval`  
**Env:** `KC_TELEMETRY_METRICS_INTERVAL`<br><br>*metrics ('metrics-enabled') and Telemetry Metrics functionality ('telemetry-metrics-enabled') are enabled일 때만 사용 가능* | *String* | `60s` |
| **`telemetry-metrics-protocol`**<br>메트릭 텔레메트리 데이터에 사용되는 OpenTelemetry 프로토콜입니다.<br><br>If not given, the value is inherited from the `telemetry-protocol` option.<br><br>**CLI:** `--telemetry-metrics-protocol`  
**Env:** `KC_TELEMETRY_METRICS_PROTOCOL`<br><br>*metrics ('metrics-enabled') and Telemetry Metrics functionality ('telemetry-metrics-enabled') are enabled일 때만 사용 가능* | `grpc`, `http/protobuf` |  |
| **`telemetry-protocol`**<br>OpenTelemetry protocol used for the communication between server and OpenTelemetry collector.<br><br>**CLI:** `--telemetry-protocol`  
**Env:** `KC_TELEMETRY_PROTOCOL`<br><br>*any of available OpenTelemetry components (Logs, Metrics, Traces) is turned on일 때만 사용 가능* | `grpc`, `http/protobuf` | `grpc` |
| **`telemetry-resource-attributes`**<br>텔레메트리 생산자를 특성화하는 OpenTelemetry 리소스 속성입니다.<br><br>Values in format `key1=val1,key2=val2`.<br><br>**CLI:** `--telemetry-resource-attributes`  
**Env:** `KC_TELEMETRY_RESOURCE_ATTRIBUTES`<br><br>*any of available OpenTelemetry components (Logs, Metrics, Traces) is turned on일 때만 사용 가능* | *List* |  |
| **`telemetry-service-name`**<br>OpenTelemetry 서비스 이름입니다.<br><br>Takes precedence over `service.name` defined in the `telemetry-resource-attributes` property.<br><br>**CLI:** `--telemetry-service-name`  
**Env:** `KC_TELEMETRY_SERVICE_NAME`<br><br>*any of available OpenTelemetry components (Logs, Metrics, Traces) is turned on일 때만 사용 가능* | *String* | `keycloak` |

## 추적(Tracing)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`tracing-compression`**<br>페이로드(payload) 압축에 사용되는 OpenTelemetry 압축 방법입니다.<br><br>If unset, compression is disabled.<br><br>**CLI:** `--tracing-compression`  
**Env:** `KC_TRACING_COMPRESSION`<br><br>*Tracing is enabled일 때만 사용 가능* | `gzip`, `none` | `none` |
| **`tracing-enabled`**<br>OpenTelemetry 추적(tracing)을 활성화합니다.<br><br>**CLI:** `--tracing-enabled`  
**Env:** `KC_TRACING_ENABLED`<br><br>*'opentelemetry' feature is enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`tracing-endpoint`**<br>추적을 위해 연결할 OpenTelemetry 엔드포인트입니다.<br><br>If not given, the value is inherited from the `telemetry-endpoint` option.<br><br>**CLI:** `--tracing-endpoint`  
**Env:** `KC_TRACING_ENDPOINT`<br><br>*Tracing is enabled일 때만 사용 가능* | *String* | `http://localhost:4317` |
| **`tracing-header-&lt;header&gt;`**<br>OpenTelemetry header that will be part of the exporter request (mainly useful for providing Authorization header).<br><br>Check the documentation on how to set environment variables for headers containing special characters or custom case-sensitive headers.<br><br>**CLI:** `--tracing-header-&lt;header&gt;`  
**Env:** `KC_TRACING_HEADER_&lt;HEADER&gt;`<br><br>*Tracing is enabled일 때만 사용 가능* | *String* |  |
| **`tracing-infinispan-enabled`**<br>임베디드 Infinispan의 OpenTelemetry 추적을 활성화합니다.<br><br>**CLI:** `--tracing-infinispan-enabled`  
**Env:** `KC_TRACING_INFINISPAN_ENABLED`<br><br>*tracing and embedded Infinispan is enabled일 때만 사용 가능* | `true`, `false` | `true` |
| **`tracing-jdbc-enabled`**<br>OpenTelemetry JDBC 추적을 활성화합니다.<br><br>**CLI:** `--tracing-jdbc-enabled`  
**Env:** `KC_TRACING_JDBC_ENABLED`<br><br>*Tracing is enabled일 때만 사용 가능* | `true`, `false` | `true` |
| **`tracing-protocol`**<br>텔레메트리 데이터에 사용되는 OpenTelemetry 프로토콜입니다.<br><br>If not given, the value is inherited from the `telemetry-protocol` option.<br><br>**CLI:** `--tracing-protocol`  
**Env:** `KC_TRACING_PROTOCOL`<br><br>*Tracing is enabled일 때만 사용 가능* | `grpc`, `http/protobuf` | `grpc` |
| **`tracing-resource-attributes`**<br>OpenTelemetry resource attributes present in the exported trace to characterize the telemetry producer.<br><br>Values in format `key1=val1,key2=val2`. If not given, the value is inherited from the `telemetry-resource-attributes` option. For more information, check the Tracing guide.<br><br>**CLI:** `--tracing-resource-attributes`  
**Env:** `KC_TRACING_RESOURCE_ATTRIBUTES`<br><br>*Tracing is enabled일 때만 사용 가능* | *List* |  |
| **`tracing-sampler-ratio`**<br>OpenTelemetry 샘플러(sampler) 비율입니다.<br><br>Probability that a span will be sampled. Expected double value in interval [0,1].<br><br>**CLI:** `--tracing-sampler-ratio`  
**Env:** `KC_TRACING_SAMPLER_RATIO`<br><br>*Tracing is enabled일 때만 사용 가능* | *Double* | `1.0` |
| **`tracing-sampler-type`**<br>추적에 사용할 OpenTelemetry 샘플러입니다.<br><br>**CLI:** `--tracing-sampler-type`  
**Env:** `KC_TRACING_SAMPLER_TYPE`<br><br>*Tracing is enabled일 때만 사용 가능* | `always_on`, `always_off`, `traceidratio`, `parentbased_always_on`, `parentbased_always_off`, `parentbased_traceidratio` | `traceidratio` |
| **`tracing-service-name`**<br>OpenTelemetry 서비스 이름입니다.<br><br>Takes precedence over `service.name` defined in the `tracing-resource-attributes` property. If not given, the value is inherited from the `telemetry-service-name` option.<br><br>**CLI:** `--tracing-service-name`  
**Env:** `KC_TRACING_SERVICE_NAME`<br><br>*Tracing is enabled일 때만 사용 가능* | *String* | `keycloak` |

## 이벤트(Events)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`event-metrics-user-enabled`**<br>사용자 이벤트를 기반으로 메트릭을 생성합니다.<br><br>**CLI:** `--event-metrics-user-enabled`  
**Env:** `KC_EVENT_METRICS_USER_ENABLED`<br><br>*metrics are enabled and feature user-event-metrics is enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`event-metrics-user-events`**<br>사용자 이벤트 메트릭에 수집할 이벤트의 쉼표로 구분된 목록입니다.<br><br>This option can be used to reduce the number of metrics created as by default all user events create a metric.<br><br>**CLI:** `--event-metrics-user-events`  
**Env:** `KC_EVENT_METRICS_USER_EVENTS`<br><br>*user event metrics are enabled일 때만 사용 가능* | `authreqid_to_token`, `client_delete`, `client_info`, `client_initiated_account_linking`, `client_login`, `client_register`, `client_update`, `code_to_token`, `custom_required_action`, `delete_account`, `execute_action_token`, `execute_actions`, `federated_identity_link`, `federated_identity_override_link`, `grant_consent`, `identity_provider_first_login`, `identity_provider_link_account`, `identity_provider_login`, `identity_provider_post_login`, `identity_provider_response`, `identity_provider_retrieve_token`, `impersonate`, `introspect_token`, `invalid_signature`, `invite_org`, `jwt_authorization_grant`, `login`, `logout`, `oauth2_device_auth`, `oauth2_device_code_to_token`, `oauth2_device_verify_user_code`, `oauth2_extension_grant`, `permission_token`, `pushed_authorization_request`, `refresh_token`, `register`, `register_node`, `remove_credential`, `remove_federated_identity`, `remove_totp` (deprecated), `reset_password`, `restart_authentication`, `revoke_grant`, `send_identity_provider_link`, `send_reset_password`, `send_verify_email`, `token_exchange`, `unregister_node`, `update_consent`, `update_credential`, `update_email`, `update_password` (deprecated), `update_profile`, `update_totp` (deprecated), `user_disabled_by_permanent_lockout`, `user_disabled_by_temporary_lockout`, `user_info_request`, `user_session_deleted`, `verifiable_credential_create_offer`, `verifiable_credential_nonce_request`, `verifiable_credential_offer_request`, `verifiable_credential_pre_authorized_grant`, `verifiable_credential_request`, `verify_email`, `verify_profile` |  |
| **`event-metrics-user-tags`**<br>사용자 이벤트 메트릭에 수집할 태그(tag)의 쉼표로 구분된 목록입니다.<br><br>By default only `realm` is enabled to avoid a high metrics cardinality.<br><br>**CLI:** `--event-metrics-user-tags`  
**Env:** `KC_EVENT_METRICS_USER_TAGS`<br><br>*user event metrics are enabled일 때만 사용 가능* | `realm`, `idp`, `clientId` | `realm` |

## 트러스트스토어(Truststore)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`tls-hostname-verifier`**<br>발신 HTTPS 및 SMTP 요청에 대한 TLS 호스트명 검증(verification) 정책입니다.<br><br>ANY should not be used in production.<br><br>**CLI:** `--tls-hostname-verifier`  
**Env:** `KC_TLS_HOSTNAME_VERIFIER` | `ANY`, `WILDCARD` (deprecated), `STRICT` (deprecated), `DEFAULT` | `DEFAULT` |
| **`truststore-kubernetes-enabled`**<br>If enabled, the server will automatically include the default Kubernetes service account CA certificate from "/var/run/secrets/kubernetes.<br><br>io/serviceaccount/ca.crt" and the OpenShift service CA certificate from "/var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt" when running in a container environment.<br><br>**CLI:** `--truststore-kubernetes-enabled`  
**Env:** `KC_TRUSTSTORE_KUBERNETES_ENABLED` | `true`, `false` | `true` |
| **`truststore-paths`**<br>List of pkcs12 (p12, pfx, or pkcs12 file extensions), PEM files, or directories containing those files that will be used as a system truststore.<br><br>**CLI:** `--truststore-paths`  
**Env:** `KC_TRUSTSTORE_PATHS` | *List* |  |

## 보안(Security)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`fips-mode`**<br>FIPS 모드를 설정합니다.<br><br>If `non-strict` is set, FIPS is enabled but on non-approved mode. For full FIPS compliance, set `strict` to run on approved mode. This option defaults to `disabled` when `fips` feature is disabled, which is by default. This option defaults to `non-strict` when `fips` feature is enabled.<br><br>**CLI:** `--fips-mode`  
**Env:** `KC_FIPS_MODE` | `non-strict`, `strict` | `disabled` |

## 내보내기(Export)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`dir`**<br>내보낸 데이터 파일이 생성될 디렉토리 경로를 설정합니다.<br><br>**CLI:** `--dir`  
**Env:** `KC_DIR` | *String* |  |
| **`file`**<br>내보낸 데이터로 생성될 파일 경로를 설정합니다.<br><br>To export more than 50000 users, export to a directory with different files instead.<br><br>**CLI:** `--file`  
**Env:** `KC_FILE` | *String* |  |
| **`realm`**<br>내보낼 렐름(realm)의 이름을 설정합니다.<br><br>If not set, all realms are going to be exported.<br><br>**CLI:** `--realm`  
**Env:** `KC_REALM` | *String* |  |
| **`users`**<br>사용자를 내보내는 방식을 설정합니다.<br><br>**CLI:** `--users`  
**Env:** `KC_USERS` | `skip`, `realm_file`, `same_file`, `different_files` | `different_files` |
| **`users-per-file`**<br>파일당 사용자 수를 설정합니다.<br><br>It is used only if `users` is set to `different_files`.<br><br>**CLI:** `--users-per-file`  
**Env:** `KC_USERS_PER_FILE` | *Integer* | `50` |

## 가져오기(Import)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`dir`**<br>파일을 읽을 디렉토리 경로를 설정합니다.<br><br>**CLI:** `--dir`  
**Env:** `KC_DIR` | *String* |  |
| **`file`**<br>읽을 파일의 경로를 설정합니다.<br><br>**CLI:** `--file`  
**Env:** `KC_FILE` | *String* |  |
| **`override`**<br>기존 데이터를 덮어쓸지 여부를 설정합니다.<br><br>If set to false, data will be ignored.<br><br>**CLI:** `--override`  
**Env:** `KC_OVERRIDE` | `true`, `false` | `true` |

## OpenAPI 구성(OpenAPI configuration)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`openapi-enabled`**<br>서버가 OpenAPI 엔드포인트를 노출해야 하는지 여부입니다.<br><br>If enabled, OpenAPI is available at `/openapi`.<br><br>**CLI:** `--openapi-enabled`  
**Env:** `KC_OPENAPI_ENABLED`<br><br>*OpenAPI feature is enabled일 때만 사용 가능* | `true`, `false` | `false` |
| **`openapi-ui-enabled`**<br>서버가 OpenAPI UI 엔드포인트를 노출해야 하는지 여부입니다.<br><br>If enabled, OpenAPI UI is available at `/openapi/ui`.<br><br>**CLI:** `--openapi-ui-enabled`  
**Env:** `KC_OPENAPI_UI_ENABLED`<br><br>*OpenAPI Endpoint is enabled일 때만 사용 가능* | `true`, `false` | `false` |

## 서버 구성(Server configuration)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`server-async-bootstrap`**<br>`true`인 경우, 부트스트랩이 백그라운드에서 실행되는 동안 엔드포인트가 열립니다.<br><br>If false, endpoints are opened after bootstrap completes, ensuring the server is ready to handle requests. Async bootstrap is enabled by default when the health endpoints are also enabled, unless this option is explicitly set to false.<br><br>**CLI:** `--server-async-bootstrap`  
**Env:** `KC_SERVER_ASYNC_BOOTSTRAP` | `true`, `false` |  |

## 부트스트랩 관리자(Bootstrap Admin)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| **`bootstrap-admin-client-id`**<br>임시 부트스트랩(bootstrap) 관리자 서비스 계정의 클라이언트 ID입니다.<br><br>Used only when the master realm is created. Available only when bootstrap admin client secret is set.<br><br>**CLI:** `--bootstrap-admin-client-id`  
**Env:** `KC_BOOTSTRAP_ADMIN_CLIENT_ID` | *String* | `temp-admin` |
| **`bootstrap-admin-client-secret`**<br>임시 부트스트랩 관리자 서비스 계정의 클라이언트 시크릿(secret)입니다.<br><br>Used only when the master realm is created. Use a non-CLI configuration option for this option if possible.<br><br>**CLI:** `--bootstrap-admin-client-secret`  
**Env:** `KC_BOOTSTRAP_ADMIN_CLIENT_SECRET` | *String* |  |
| **`bootstrap-admin-password`**<br>임시 부트스트랩 관리자 비밀번호입니다.<br><br>Used only when the master realm is created. Use a non-CLI configuration option for this option if possible.<br><br>**CLI:** `--bootstrap-admin-password`  
**Env:** `KC_BOOTSTRAP_ADMIN_PASSWORD` | *String* |  |
| **`bootstrap-admin-username`**<br>임시 부트스트랩 관리자 사용자 이름입니다.<br><br>Used only when the master realm is created. Available only when bootstrap admin password is set.<br><br>**CLI:** `--bootstrap-admin-username`  
**Env:** `KC_BOOTSTRAP_ADMIN_USERNAME` | *String* | `temp-admin` |