---
source: https://www.keycloak.org/server/all-provider-config
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 모든 프로바이더 구성
> 원문 제목(EN): All provider configuration
> 원문: https://www.keycloak.org/server/all-provider-config

프로바이더 구성 옵션을 검토합니다.


## authentication-sessions

### infinispan
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-authentication-sessions--infinispan--auth-sessions-limit`<br>RootAuthenticationSession당 최대 동시 인증 세션 수.<br>**CLI:** `--spi-authentication-sessions--infinispan--auth-sessions-limit`<br>**Env:** `KC_SPI_AUTHENTICATION_SESSIONS__INFINISPAN__AUTH_SESSIONS_LIMIT` | int | 300 |

### remote
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-authentication-sessions--remote--auth-sessions-limit`<br>RootAuthenticationSession당 최대 동시 인증 세션 수.<br>**CLI:** `--spi-authentication-sessions--remote--auth-sessions-limit`<br>**Env:** `KC_SPI_AUTHENTICATION_SESSIONS__REMOTE__AUTH_SESSIONS_LIMIT` | int | 300 |
| `spi-authentication-sessions--remote--max-retries`<br>오류 발생 시 최대 재시도 횟수.<br>0 이하의 값은 재시도를 비활성화합니다.<br>**CLI:** `--spi-authentication-sessions--remote--max-retries`<br>**Env:** `KC_SPI_AUTHENTICATION_SESSIONS__REMOTE__MAX_RETRIES` | int | 10 |
| `spi-authentication-sessions--remote--retry-base-time`<br>기본 백오프(back-off) 시간(밀리초).<br>**CLI:** `--spi-authentication-sessions--remote--retry-base-time`<br>**Env:** `KC_SPI_AUTHENTICATION_SESSIONS__REMOTE__RETRY_BASE_TIME` | int | 10 |

## brute-force-protector

### default-brute-force-detector
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-brute-force-protector--default-brute-force-detector--allow-concurrent-requests`<br>브루트 포스(brute force) 보호에서 동시 로그인을 허용하는지 여부.<br>**CLI:** `--spi-brute-force-protector--default-brute-force-detector--allow-concurrent-requests`<br>**Env:** `KC_SPI_BRUTE_FORCE_PROTECTOR__DEFAULT_BRUTE_FORCE_DETECTOR__ALLOW_CONCURRENT_REQUESTS` | true, false | false |

## cache-embedded

### default
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-cache-embedded--default--action-tokens-owners`<br>actionTokens 분산 캐시의 소유자 수를 설정합니다.<br>클러스터 내 데이터 복사본 수를 정의합니다.<br>**CLI:** `--spi-cache-embedded--default--action-tokens-owners`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__ACTION_TOKENS_OWNERS` | Integer |  |
| `spi-cache-embedded--default--authentication-sessions-owners`<br>authenticationSessions 분산 캐시의 소유자 수를 설정합니다.<br>클러스터 내 데이터 복사본 수를 정의합니다.<br>**CLI:** `--spi-cache-embedded--default--authentication-sessions-owners`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__AUTHENTICATION_SESSIONS_OWNERS` | Integer |  |
| `spi-cache-embedded--default--authorization-max-count`<br>authorization 캐시가 메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--spi-cache-embedded--default--authorization-max-count`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__AUTHORIZATION_MAX_COUNT` | Integer |  |
| `spi-cache-embedded--default--client-sessions-max-count`<br>clientSessions 캐시가 메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--spi-cache-embedded--default--client-sessions-max-count`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__CLIENT_SESSIONS_MAX_COUNT` | Integer |  |
| `spi-cache-embedded--default--client-sessions-owners`<br>clientSessions 분산 캐시의 소유자 수를 설정합니다.<br>클러스터 내 데이터 복사본 수를 정의합니다.<br>**CLI:** `--spi-cache-embedded--default--client-sessions-owners`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__CLIENT_SESSIONS_OWNERS` | Integer |  |
| `spi-cache-embedded--default--config-file`<br>캐시 구성을 로드할 파일을 정의합니다.<br>구성 파일은 conf/ 디렉터리 기준 상대 경로입니다.<br>**CLI:** `--spi-cache-embedded--default--config-file`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__CONFIG_FILE` | String |  |
| `spi-cache-embedded--default--crl-max-count`<br>crl 캐시가 메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--spi-cache-embedded--default--crl-max-count`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__CRL_MAX_COUNT` | Integer |  |
| `spi-cache-embedded--default--keys-max-count`<br>keys 캐시가 메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--spi-cache-embedded--default--keys-max-count`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__KEYS_MAX_COUNT` | Integer |  |
| `spi-cache-embedded--default--login-failures-owners`<br>loginFailures 분산 캐시의 소유자 수를 설정합니다.<br>클러스터 내 데이터 복사본 수를 정의합니다.<br>**CLI:** `--spi-cache-embedded--default--login-failures-owners`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__LOGIN_FAILURES_OWNERS` | Integer |  |
| `spi-cache-embedded--default--machine-name`<br>이 인스턴스가 실행되는 물리적 머신의 이름.<br>동일한 물리적 머신에서 여러 Keycloak 인스턴스가 실행 중인 경우 설정합니다. Infinispan은 이 값을 참조하여 백업 데이터를 서로 다른 머신에 분산합니다.<br>**CLI:** `--spi-cache-embedded--default--machine-name`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__MACHINE_NAME` | String |  |
| `spi-cache-embedded--default--metrics-histograms-enabled`<br>내장 캐시(embedded cache)의 메트릭 히스토그램을 활성화합니다.<br>**CLI:** `--spi-cache-embedded--default--metrics-histograms-enabled`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__METRICS_HISTOGRAMS_ENABLED` | true, false | false |
| `spi-cache-embedded--default--network-bind-address`<br>클러스터링 전송에 사용되는 IP 주소.<br>기본값은 SITE_LOCAL입니다.<br>**CLI:** `--spi-cache-embedded--default--network-bind-address`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__NETWORK_BIND_ADDRESS` | String |  |
| `spi-cache-embedded--default--network-bind-port`<br>클러스터링 전송이 바인딩할 포트.<br>기본값은 7800 포트입니다.<br>**CLI:** `--spi-cache-embedded--default--network-bind-port`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__NETWORK_BIND_PORT` | Integer |  |
| `spi-cache-embedded--default--network-external-address`<br>클러스터 내 다른 인스턴스가 이 노드에 접속할 때 사용할 IP 주소.<br>이 인스턴스가 방화벽 뒤에 있는 경우 등 cache-embedded-network-bind-address와 다를 경우에만 설정합니다.<br>**CLI:** `--spi-cache-embedded--default--network-external-address`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__NETWORK_EXTERNAL_ADDRESS` | String |  |
| `spi-cache-embedded--default--network-external-port`<br>클러스터 내 다른 인스턴스가 이 노드에 접속할 때 사용할 포트.<br>이 인스턴스가 방화벽 뒤에 있는 경우 등 cache-embedded-network-bind-port와 다를 경우에만 설정합니다.<br>**CLI:** `--spi-cache-embedded--default--network-external-port`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__NETWORK_EXTERNAL_PORT` | Integer |  |
| `spi-cache-embedded--default--node-name`<br>현재 노드의 이름을 설정합니다.<br>로그 등을 더 알아보기 쉽게 하기 위한 식별 이름입니다.<br>**CLI:** `--spi-cache-embedded--default--node-name`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__NODE_NAME` | String |  |
| `spi-cache-embedded--default--offline-client-sessions-max-count`<br>offlineClientSessions 캐시가 메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--spi-cache-embedded--default--offline-client-sessions-max-count`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__OFFLINE_CLIENT_SESSIONS_MAX_COUNT` | Integer |  |
| `spi-cache-embedded--default--offline-sessions-max-count`<br>offlineSessions 캐시가 메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--spi-cache-embedded--default--offline-sessions-max-count`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__OFFLINE_SESSIONS_MAX_COUNT` | Integer |  |
| `spi-cache-embedded--default--rack-name`<br>이 인스턴스가 실행되는 랙(rack)의 이름.<br>동일한 물리적 랙에서 여러 Keycloak 인스턴스가 실행 중인 경우 설정합니다. Infinispan은 이 값을 참조하여 백업 데이터를 서로 다른 랙에 분산합니다.<br>**CLI:** `--spi-cache-embedded--default--rack-name`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__RACK_NAME` | String |  |
| `spi-cache-embedded--default--realms-max-count`<br>realms 캐시가 메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--spi-cache-embedded--default--realms-max-count`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__REALMS_MAX_COUNT` | Integer |  |
| `spi-cache-embedded--default--sessions-max-count`<br>sessions 캐시가 메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--spi-cache-embedded--default--sessions-max-count`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__SESSIONS_MAX_COUNT` | Integer |  |
| `spi-cache-embedded--default--sessions-owners`<br>sessions 분산 캐시의 소유자 수를 설정합니다.<br>클러스터 내 데이터 복사본 수를 정의합니다.<br>**CLI:** `--spi-cache-embedded--default--sessions-owners`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__SESSIONS_OWNERS` | Integer |  |
| `spi-cache-embedded--default--site-name`<br>이 인스턴스가 실행되는 사이트(가용 영역)의 이름.<br>서로 다른 가용 영역에서 Keycloak을 실행하는 경우 설정합니다. Infinispan은 이 값을 참조하여 백업 데이터를 서로 다른 사이트에 분산합니다.<br>**CLI:** `--spi-cache-embedded--default--site-name`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__SITE_NAME` | String |  |
| `spi-cache-embedded--default--users-max-count`<br>users 캐시가 메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--spi-cache-embedded--default--users-max-count`<br>**Env:** `KC_SPI_CACHE_EMBEDDED__DEFAULT__USERS_MAX_COUNT` | Integer |  |

## cache-remote

### default
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-cache-remote--default--auth-realm`<br>인증에 사용할 Infinispan 서버 렐름(realm)을 지정합니다.<br>**CLI:** `--spi-cache-remote--default--auth-realm`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__AUTH_REALM` | String | default |
| `spi-cache-remote--default--backup-sites`<br>외부 Infinispan 클러스터가 Keycloak 데이터를 백업할 백업 사이트 이름 목록을 구성합니다.<br>**CLI:** `--spi-cache-remote--default--backup-sites`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__BACKUP_SITES` | List |  |
| `spi-cache-remote--default--client-intelligence`<br>Hot Rod 클라이언트의 인텔리전스(intelligence) 수준을 지정합니다.<br>**CLI:** `--spi-cache-remote--default--client-intelligence`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__CLIENT_INTELLIGENCE` | BASIC, TOPOLOGY_AWARE, HASH_DISTRIBUTION_AWARE | HASH_DISTRIBUTION_AWARE |
| `spi-cache-remote--default--connection-pool-exhausted-action`<br>서버 풀에서 연결을 요청할 때 풀이 소진된 경우의 동작을 지정합니다.<br>**CLI:** `--spi-cache-remote--default--connection-pool-exhausted-action`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__CONNECTION_POOL_EXHAUSTED_ACTION` | EXCEPTION, WAIT, CREATE_NEW | CREATE_NEW |
| `spi-cache-remote--default--connection-pool-max-active`<br>Infinispan 서버 인스턴스당 최대 연결 수를 설정합니다.<br>**CLI:** `--spi-cache-remote--default--connection-pool-max-active`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__CONNECTION_POOL_MAX_ACTIVE` | Integer | 16 |
| `spi-cache-remote--default--hostname`<br>외부 Infinispan 클러스터의 호스트명.<br>**CLI:** `--spi-cache-remote--default--hostname`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__HOSTNAME` | String |  |
| `spi-cache-remote--default--password`<br>외부 Infinispan 클러스터 인증을 위한 비밀번호.<br>It is optional if connecting to an unsecure external Infinispan cluster. If the option is specified, cache-remote-username is required as well.<br>**CLI:** `--spi-cache-remote--default--password`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__PASSWORD` | String |  |
| `spi-cache-remote--default--port`<br>외부 Infinispan 클러스터의 포트.<br>**CLI:** `--spi-cache-remote--default--port`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__PORT` | Integer | 11222 |
| `spi-cache-remote--default--properties-file`<br>Hot Rod 클라이언트 구성이 담긴 프로퍼티 파일의 경로.<br>**CLI:** `--spi-cache-remote--default--properties-file`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__PROPERTIES_FILE` | File |  |
| `spi-cache-remote--default--sasl-mechanism`<br>Infinispan 서버 연결에 사용할 SASL 메커니즘을 선택합니다.<br>**CLI:** `--spi-cache-remote--default--sasl-mechanism`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__SASL_MECHANISM` | String | SCRAM-SHA-512 |
| `spi-cache-remote--default--tls-enabled`<br>보안이 적용된 원격 Infinispan 서버와 통신하기 위한 TLS 지원을 활성화합니다.<br>프로덕션 환경에서 활성화하는 것을 권장합니다.<br>**CLI:** `--spi-cache-remote--default--tls-enabled`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__TLS_ENABLED` | true, false | true |
| `spi-cache-remote--default--tls-sni-hostname`<br>Infinispan 서버 연결을 위한 TLS SNI 호스트명을 지정합니다.<br>**CLI:** `--spi-cache-remote--default--tls-sni-hostname`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__TLS_SNI_HOSTNAME` | String |  |
| `spi-cache-remote--default--username`<br>외부 Infinispan 클러스터 인증을 위한 사용자 이름.<br>It is optional if connecting to an unsecure external Infinispan cluster. If the option is specified, cache-remote-password is required as well.<br>**CLI:** `--spi-cache-remote--default--username`<br>**Env:** `KC_SPI_CACHE_REMOTE__DEFAULT__USERNAME` | String |  |

## ciba-auth-channel

### ciba-http-auth-channel
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-ciba-auth-channel--ciba-http-auth-channel--http-authentication-channel-uri`<br>인증 채널의 HTTP(S) URI.<br>**CLI:** `--spi-ciba-auth-channel--ciba-http-auth-channel--http-authentication-channel-uri`<br>**Env:** `KC_SPI_CIBA_AUTH_CHANNEL__CIBA_HTTP_AUTH_CHANNEL__HTTP_AUTHENTICATION_CHANNEL_URI` | string |  |

## client-policy-executor

### client-id-metadata-document
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-client-policy-executor--client-id-metadata-document--cimd-provider-name`<br>CIMD에 사용할 프로바이더(provider).<br>**CLI:** `--spi-client-policy-executor--client-id-metadata-document--cimd-provider-name`<br>**Env:** `KC_SPI_CLIENT_POLICY_EXECUTOR__CLIENT_ID_METADATA_DOCUMENT__CIMD_PROVIDER_NAME` | string | persistent-cimd |
| `spi-client-policy-executor--client-id-metadata-document--max-cache-time`<br>CIMD의 클라이언트 메타데이터 최대 캐시 시간(초).<br>**CLI:** `--spi-client-policy-executor--client-id-metadata-document--max-cache-time`<br>**Env:** `KC_SPI_CLIENT_POLICY_EXECUTOR__CLIENT_ID_METADATA_DOCUMENT__MAX_CACHE_TIME` | int | 259200 |
| `spi-client-policy-executor--client-id-metadata-document--min-cache-time`<br>CIMD의 클라이언트 메타데이터 최소 캐시 시간(초).<br>**CLI:** `--spi-client-policy-executor--client-id-metadata-document--min-cache-time`<br>**Env:** `KC_SPI_CLIENT_POLICY_EXECUTOR__CLIENT_ID_METADATA_DOCUMENT__MIN_CACHE_TIME` | int | 300 |
| `spi-client-policy-executor--client-id-metadata-document--upper-limit-metadata-bytes`<br>CIMD의 클라이언트 메타데이터 상한값(바이트).<br>**CLI:** `--spi-client-policy-executor--client-id-metadata-document--upper-limit-metadata-bytes`<br>**Env:** `KC_SPI_CLIENT_POLICY_EXECUTOR__CLIENT_ID_METADATA_DOCUMENT__UPPER_LIMIT_METADATA_BYTES` | int | 5000 |

## connections-http-client

### default
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-connections-http-client--default--allow-redirects`<br>HTTP 리다이렉트 추적을 허용할지 여부.<br>기본값: false. 이 옵션은 deprecated 되었으며, 하위 호환성을 위해서만 제공되며 향후 릴리스에서 제거될 예정입니다.<br>**CLI:** `--spi-connections-http-client--default--allow-redirects`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__ALLOW_REDIRECTS` | true, false | false |
| `spi-connections-http-client--default--backoff-multiplier`<br>재시도 간 지수 백오프(exponential backoff)의 배수.<br>예를 들어 초기 백오프가 1000ms이고 배수가 2.0이면 재시도 지연 시간은 1000ms, 2000ms, 4000ms 순으로 증가합니다.<br>**CLI:** `--spi-connections-http-client--default--backoff-multiplier`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__BACKOFF_MULTIPLIER` | string | 2.0 |
| `spi-connections-http-client--default--client-key-password`<br>키 비밀번호.<br>**CLI:** `--spi-connections-http-client--default--client-key-password`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__CLIENT_KEY_PASSWORD` | string | -1 |
| `spi-connections-http-client--default--client-keystore`<br>TLS 연결 설정 시 키 자료를 읽어올 키스토어의 파일 경로.<br>**CLI:** `--spi-connections-http-client--default--client-keystore`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__CLIENT_KEYSTORE` | string |  |
| `spi-connections-http-client--default--client-keystore-password`<br>키스토어 비밀번호.<br>**CLI:** `--spi-connections-http-client--default--client-keystore-password`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__CLIENT_KEYSTORE_PASSWORD` | string |  |
| `spi-connections-http-client--default--connection-pool-size`<br>총 최대 연결 수 값을 할당합니다.<br>**CLI:** `--spi-connections-http-client--default--connection-pool-size`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__CONNECTION_POOL_SIZE` | int |  |
| `spi-connections-http-client--default--connection-request-timeout-millis`<br>새 연결 또는 풀에서 연결을 얻으려 할 때의 타임아웃.<br>**CLI:** `--spi-connections-http-client--default--connection-request-timeout-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__CONNECTION_REQUEST_TIMEOUT_MILLIS` | long | 5000 |
| `spi-connections-http-client--default--connection-ttl-millis`<br>지속 연결(persistent connection)의 최대 생존 시간(밀리초)을 설정합니다.<br>**CLI:** `--spi-connections-http-client--default--connection-ttl-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__CONNECTION_TTL_MILLIS` | long | -1 |
| `spi-connections-http-client--default--disable-cookies`<br>상태(쿠키) 관리를 비활성화합니다.<br>**CLI:** `--spi-connections-http-client--default--disable-cookies`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__DISABLE_COOKIES` | true, false | true |
| `spi-connections-http-client--default--disable-trust-manager`<br>신뢰 관리 및 호스트명 검증을 비활성화합니다.<br>참고: 이것은 보안 취약점이므로, 통신 중인 호스트의 신원을 검증할 수 없거나 검증을 원하지 않는 경우에만 설정하세요.<br>**CLI:** `--spi-connections-http-client--default--disable-trust-manager`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__DISABLE_TRUST_MANAGER` | true, false | false |
| `spi-connections-http-client--default--establish-connection-timeout-millis`<br>초기 소켓 연결 시 타임아웃.<br>connection-request-timeout-millis보다 작을 경우에만 유효합니다.<br>**CLI:** `--spi-connections-http-client--default--establish-connection-timeout-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__ESTABLISH_CONNECTION_TIMEOUT_MILLIS` | long | -1 |
| `spi-connections-http-client--default--initial-backoff-millis`<br>첫 번째 재시도 전 초기 백오프 시간(밀리초).<br>**CLI:** `--spi-connections-http-client--default--initial-backoff-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__INITIAL_BACKOFF_MILLIS` | long | 1000 |
| `spi-connections-http-client--default--jitter-factor`<br>백오프 시간에 적용할 지터(jitter) 계수.<br>0.5 값은 실제 백오프 시간이 계산된 지수 백오프 시간의 50%~150% 사이가 됨을 의미합니다.<br>**CLI:** `--spi-connections-http-client--default--jitter-factor`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__JITTER_FACTOR` | string | 0.5 |
| `spi-connections-http-client--default--max-connection-idle-time-millis`<br>풀에서 유휴 연결을 제거하는 시간(밀리초)을 설정합니다.<br>**CLI:** `--spi-connections-http-client--default--max-connection-idle-time-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__MAX_CONNECTION_IDLE_TIME_MILLIS` | long | 900000 |
| `spi-connections-http-client--default--max-consumed-response-size`<br>클라이언트가 소비하는 응답의 최대 크기(서비스 거부 공격 방지용).<br>**CLI:** `--spi-connections-http-client--default--max-consumed-response-size`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__MAX_CONSUMED_RESPONSE_SIZE` | long | 10000000 |
| `spi-connections-http-client--default--max-pooled-per-route`<br>라우트별 최대 연결 수 값을 할당합니다.<br>**CLI:** `--spi-connections-http-client--default--max-pooled-per-route`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__MAX_POOLED_PER_ROUTE` | int | 64 |
| `spi-connections-http-client--default--max-retries`<br>모든 발신 HTTP 요청의 최대 재시도 횟수.<br>0으로 설정하면 재시도를 비활성화합니다(기본값).<br>**CLI:** `--spi-connections-http-client--default--max-retries`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__MAX_RETRIES` | int | 0 |
| `spi-connections-http-client--default--proxy-mappings`<br>정규식 기반 호스트명 패턴과 프록시 URI를 hostnamePattern;proxyUri 형식으로 조합하여 나타냅니다.<br>**CLI:** `--spi-connections-http-client--default--proxy-mappings`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__PROXY_MAPPINGS` | string |  |
| `spi-connections-http-client--default--reuse-connections`<br>연결을 재사용할지 여부.<br>**CLI:** `--spi-connections-http-client--default--reuse-connections`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__REUSE_CONNECTIONS` | true, false | true |
| `spi-connections-http-client--default--socket-timeout-millis`<br>소켓 비활성 타임아웃.<br>**CLI:** `--spi-connections-http-client--default--socket-timeout-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__SOCKET_TIMEOUT_MILLIS` | long | 5000 |
| `spi-connections-http-client--default--use-jitter`<br>여러 클라이언트가 동시에 재시도할 때 동기화된 재시도 폭주를 방지하기 위해 백오프 시간에 지터를 적용할지 여부.<br>**CLI:** `--spi-connections-http-client--default--use-jitter`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__DEFAULT__USE_JITTER` | true, false | true |

### opentelemetry
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-connections-http-client--opentelemetry--allow-redirects`<br>HTTP 리다이렉트 추적을 허용할지 여부.<br>기본값: false. 이 옵션은 deprecated 되었으며, 하위 호환성을 위해서만 제공되며 향후 릴리스에서 제거될 예정입니다.<br>**CLI:** `--spi-connections-http-client--opentelemetry--allow-redirects`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__ALLOW_REDIRECTS` | true, false | false |
| `spi-connections-http-client--opentelemetry--backoff-multiplier`<br>재시도 간 지수 백오프(exponential backoff)의 배수.<br>예를 들어 초기 백오프가 1000ms이고 배수가 2.0이면 재시도 지연 시간은 1000ms, 2000ms, 4000ms 순으로 증가합니다.<br>**CLI:** `--spi-connections-http-client--opentelemetry--backoff-multiplier`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__BACKOFF_MULTIPLIER` | string | 2.0 |
| `spi-connections-http-client--opentelemetry--client-key-password`<br>키 비밀번호.<br>**CLI:** `--spi-connections-http-client--opentelemetry--client-key-password`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__CLIENT_KEY_PASSWORD` | string | -1 |
| `spi-connections-http-client--opentelemetry--client-keystore`<br>TLS 연결 설정 시 키 자료를 읽어올 키스토어의 파일 경로.<br>**CLI:** `--spi-connections-http-client--opentelemetry--client-keystore`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__CLIENT_KEYSTORE` | string |  |
| `spi-connections-http-client--opentelemetry--client-keystore-password`<br>키스토어 비밀번호.<br>**CLI:** `--spi-connections-http-client--opentelemetry--client-keystore-password`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__CLIENT_KEYSTORE_PASSWORD` | string |  |
| `spi-connections-http-client--opentelemetry--connection-pool-size`<br>총 최대 연결 수 값을 할당합니다.<br>**CLI:** `--spi-connections-http-client--opentelemetry--connection-pool-size`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__CONNECTION_POOL_SIZE` | int |  |
| `spi-connections-http-client--opentelemetry--connection-request-timeout-millis`<br>새 연결 또는 풀에서 연결을 얻으려 할 때의 타임아웃.<br>**CLI:** `--spi-connections-http-client--opentelemetry--connection-request-timeout-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__CONNECTION_REQUEST_TIMEOUT_MILLIS` | long | 5000 |
| `spi-connections-http-client--opentelemetry--connection-ttl-millis`<br>지속 연결(persistent connection)의 최대 생존 시간(밀리초)을 설정합니다.<br>**CLI:** `--spi-connections-http-client--opentelemetry--connection-ttl-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__CONNECTION_TTL_MILLIS` | long | -1 |
| `spi-connections-http-client--opentelemetry--disable-cookies`<br>상태(쿠키) 관리를 비활성화합니다.<br>**CLI:** `--spi-connections-http-client--opentelemetry--disable-cookies`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__DISABLE_COOKIES` | true, false | true |
| `spi-connections-http-client--opentelemetry--disable-trust-manager`<br>신뢰 관리 및 호스트명 검증을 비활성화합니다.<br>참고: 이것은 보안 취약점이므로, 통신 중인 호스트의 신원을 검증할 수 없거나 검증을 원하지 않는 경우에만 설정하세요.<br>**CLI:** `--spi-connections-http-client--opentelemetry--disable-trust-manager`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__DISABLE_TRUST_MANAGER` | true, false | false |
| `spi-connections-http-client--opentelemetry--establish-connection-timeout-millis`<br>초기 소켓 연결 시 타임아웃.<br>connection-request-timeout-millis보다 작을 경우에만 유효합니다.<br>**CLI:** `--spi-connections-http-client--opentelemetry--establish-connection-timeout-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__ESTABLISH_CONNECTION_TIMEOUT_MILLIS` | long | -1 |
| `spi-connections-http-client--opentelemetry--initial-backoff-millis`<br>첫 번째 재시도 전 초기 백오프 시간(밀리초).<br>**CLI:** `--spi-connections-http-client--opentelemetry--initial-backoff-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__INITIAL_BACKOFF_MILLIS` | long | 1000 |
| `spi-connections-http-client--opentelemetry--jitter-factor`<br>백오프 시간에 적용할 지터(jitter) 계수.<br>0.5 값은 실제 백오프 시간이 계산된 지수 백오프 시간의 50%~150% 사이가 됨을 의미합니다.<br>**CLI:** `--spi-connections-http-client--opentelemetry--jitter-factor`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__JITTER_FACTOR` | string | 0.5 |
| `spi-connections-http-client--opentelemetry--max-connection-idle-time-millis`<br>풀에서 유휴 연결을 제거하는 시간(밀리초)을 설정합니다.<br>**CLI:** `--spi-connections-http-client--opentelemetry--max-connection-idle-time-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__MAX_CONNECTION_IDLE_TIME_MILLIS` | long | 900000 |
| `spi-connections-http-client--opentelemetry--max-consumed-response-size`<br>클라이언트가 소비하는 응답의 최대 크기(서비스 거부 공격 방지용).<br>**CLI:** `--spi-connections-http-client--opentelemetry--max-consumed-response-size`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__MAX_CONSUMED_RESPONSE_SIZE` | long | 10000000 |
| `spi-connections-http-client--opentelemetry--max-pooled-per-route`<br>라우트별 최대 연결 수 값을 할당합니다.<br>**CLI:** `--spi-connections-http-client--opentelemetry--max-pooled-per-route`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__MAX_POOLED_PER_ROUTE` | int | 64 |
| `spi-connections-http-client--opentelemetry--max-retries`<br>모든 발신 HTTP 요청의 최대 재시도 횟수.<br>0으로 설정하면 재시도를 비활성화합니다(기본값).<br>**CLI:** `--spi-connections-http-client--opentelemetry--max-retries`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__MAX_RETRIES` | int | 0 |
| `spi-connections-http-client--opentelemetry--proxy-mappings`<br>정규식 기반 호스트명 패턴과 프록시 URI를 hostnamePattern;proxyUri 형식으로 조합하여 나타냅니다.<br>**CLI:** `--spi-connections-http-client--opentelemetry--proxy-mappings`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__PROXY_MAPPINGS` | string |  |
| `spi-connections-http-client--opentelemetry--reuse-connections`<br>연결을 재사용할지 여부.<br>**CLI:** `--spi-connections-http-client--opentelemetry--reuse-connections`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__REUSE_CONNECTIONS` | true, false | true |
| `spi-connections-http-client--opentelemetry--socket-timeout-millis`<br>소켓 비활성 타임아웃.<br>**CLI:** `--spi-connections-http-client--opentelemetry--socket-timeout-millis`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__SOCKET_TIMEOUT_MILLIS` | long | 5000 |
| `spi-connections-http-client--opentelemetry--use-jitter`<br>여러 클라이언트가 동시에 재시도할 때 동기화된 재시도 폭주를 방지하기 위해 백오프 시간에 지터를 적용할지 여부.<br>**CLI:** `--spi-connections-http-client--opentelemetry--use-jitter`<br>**Env:** `KC_SPI_CONNECTIONS_HTTP_CLIENT__OPENTELEMETRY__USE_JITTER` | true, false | true |

## connections-jpa

### quarkus
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-connections-jpa--quarkus--initialize-empty`<br>비어 있는 경우 데이터베이스를 초기화합니다.<br>If set to false the database has to be manually initialized. If you want to manually initialize the database set migrationStrategy to manual which will create a file with SQL commands to initialize the database.<br>**CLI:** `--spi-connections-jpa--quarkus--initialize-empty`<br>**Env:** `KC_SPI_CONNECTIONS_JPA__QUARKUS__INITIALIZE_EMPTY` | true, false | true |
| `spi-connections-jpa--quarkus--migration-export`<br>수동 데이터베이스 초기화/마이그레이션 파일을 저장할 경로.<br>**CLI:** `--spi-connections-jpa--quarkus--migration-export`<br>**Env:** `KC_SPI_CONNECTIONS_JPA__QUARKUS__MIGRATION_EXPORT` | string |  |
| `spi-connections-jpa--quarkus--migration-strategy`<br>데이터베이스 마이그레이션에 사용할 전략.<br>Valid values are update, manual and validate. Update will automatically migrate the database schema. Manual will export the required changes to a file with SQL commands that you can manually execute on the database. Validate will simply check if the database is up-to-date.<br>**CLI:** `--spi-connections-jpa--quarkus--migration-strategy`<br>**Env:** `KC_SPI_CONNECTIONS_JPA__QUARKUS__MIGRATION_STRATEGY` | update, manual, validate | update |

## cors

### default
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-cors--default--allowed-headers`<br>CORS 요청에 추가로 허용되는 헤더의 쉼표 구분 목록.<br>**CLI:** `--spi-cors--default--allowed-headers`<br>**Env:** `KC_SPI_CORS__DEFAULT__ALLOWED_HEADERS` | string |  |

## credential

### keycloak-password
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-credential--keycloak-password--validations-counter-tags`<br>비밀번호 유효성 검사 카운터 메트릭 게시 시 사용할 태그의 쉼표 구분 목록.<br>**CLI:** `--spi-credential--keycloak-password--validations-counter-tags`<br>**Env:** `KC_SPI_CREDENTIAL__KEYCLOAK_PASSWORD__VALIDATIONS_COUNTER_TAGS` | realm, algorithm, hashing_strength, outcome | realm,algorithm,hashing_strength,outcome |

## crl-storage

### infinispan
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-crl-storage--infinispan--cache-time`<br>CRL이 캐시되는 간격(초).<br>The next update time of the CRL is always a minimum if present.
Zero or a negative value means CRL is cached until the next update time specified in the CRL (or infinite if the
CRL does not contain the next update).<br>**CLI:** `--spi-crl-storage--infinispan--cache-time`<br>**Env:** `KC_SPI_CRL_STORAGE__INFINISPAN__CACHE_TIME` | int | -1 |
| `spi-crl-storage--infinispan--min-time-between-requests`<br>CRL을 가져오기 위한 두 요청 간의 최소 간격(초).<br>The CRL is not updated
from the URL again until this minimum time has passed since the previous refresh. In theory
this option is never used if the CRL is refreshed correctly in the next update time.
The interval should be a positive number. Default 10 seconds.<br>**CLI:** `--spi-crl-storage--infinispan--min-time-between-requests`<br>**Env:** `KC_SPI_CRL_STORAGE__INFINISPAN__MIN_TIME_BETWEEN_REQUESTS` | int | 10 |

## datastore

### legacy
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-datastore--legacy--allow-migrate-existing-database-to-snapshot`<br>By default, it is not allowed to run the snapshot/development server against the database, which was previously migrated to some officially released server version.<br>As an attempt of doing this indicates that you are trying to run development server against production database, which can result in a loss or corruption of data, and also does not allow upgrading. If it is really intended, you can use this option, which will allow to use nightly/development server against production database when explicitly switch to true. This option is recommended just in the development environments and should be never used in the production!<br>**CLI:** `--spi-datastore--legacy--allow-migrate-existing-database-to-snapshot`<br>**Env:** `KC_SPI_DATASTORE__LEGACY__ALLOW_MIGRATE_EXISTING_DATABASE_TO_SNAPSHOT` | true, false | false |

## device-representation

### device-representation
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-device-representation--device-representation--cache-size`<br>로컬 캐시에 파싱된 user-agent 값의 최대 수를 설정합니다.<br>**CLI:** `--spi-device-representation--device-representation--cache-size`<br>**Env:** `KC_SPI_DEVICE_REPRESENTATION__DEVICE_REPRESENTATION__CACHE_SIZE` | Integer | 2048 |

## events-listener

### email
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-events-listener--email--exclude-events`<br>사용자 계정으로 이메일을 통해 전송되지 않아야 하는 이벤트의 쉼표 구분 목록.<br>**CLI:** `--spi-events-listener--email--exclude-events`<br>**Env:** `KC_SPI_EVENTS_LISTENER__EMAIL__EXCLUDE_EVENTS` | authreqid_to_token, authreqid_to_token_error, client_delete, client_delete_error, client_info, client_info_error, client_initiated_account_linking, client_initiated_account_linking_error, client_login, client_login_error, client_register, client_register_error, client_update, client_update_error, code_to_token, code_to_token_error, custom_required_action, custom_required_action_error, delete_account, delete_account_error, execute_action_token, execute_action_token_error, execute_actions, execute_actions_error, federated_identity_link, federated_identity_link_error, federated_identity_override_link, federated_identity_override_link_error, grant_consent, grant_consent_error, identity_provider_first_login, identity_provider_first_login_error, identity_provider_link_account, identity_provider_link_account_error, identity_provider_login, identity_provider_login_error, identity_provider_post_login, identity_provider_post_login_error, identity_provider_response, identity_provider_response_error, identity_provider_retrieve_token, identity_provider_retrieve_token_error, impersonate, impersonate_error, introspect_token, introspect_token_error, invalid_signature, invalid_signature_error, invite_org, invite_org_error, jwt_authorization_grant, jwt_authorization_grant_error, login, login_error, logout, logout_error, oauth2_device_auth, oauth2_device_auth_error, oauth2_device_code_to_token, oauth2_device_code_to_token_error, oauth2_device_verify_user_code, oauth2_device_verify_user_code_error, oauth2_extension_grant, oauth2_extension_grant_error, permission_token, permission_token_error, pushed_authorization_request, pushed_authorization_request_error, refresh_token, refresh_token_error, register, register_error, register_node, register_node_error, remove_credential, remove_credential_error, remove_federated_identity, remove_federated_identity_error, remove_totp, remove_totp_error, reset_password, reset_password_error, restart_authentication, restart_authentication_error, revoke_grant, revoke_grant_error, send_identity_provider_link, send_identity_provider_link_error, send_reset_password, send_reset_password_error, send_verify_email, send_verify_email_error, token_exchange, token_exchange_error, unregister_node, unregister_node_error, update_consent, update_consent_error, update_credential, update_credential_error, update_email, update_email_error, update_password, update_password_error, update_profile, update_profile_error, update_totp, update_totp_error, user_disabled_by_permanent_lockout, user_disabled_by_permanent_lockout_error, user_disabled_by_temporary_lockout, user_disabled_by_temporary_lockout_error, user_info_request, user_info_request_error, user_session_deleted, user_session_deleted_error, validate_access_token, validate_access_token_error, verifiable_credential_create_offer, verifiable_credential_create_offer_error, verifiable_credential_nonce_request, verifiable_credential_nonce_request_error, verifiable_credential_offer_request, verifiable_credential_offer_request_error, verifiable_credential_pre_authorized_grant, verifiable_credential_pre_authorized_grant_error, verifiable_credential_request, verifiable_credential_request_error, verify_email, verify_email_error, verify_profile, verify_profile_error |  |
| `spi-events-listener--email--include-events`<br>사용자 계정으로 이메일을 통해 전송되어야 하는 이벤트의 쉼표 구분 목록.<br>**CLI:** `--spi-events-listener--email--include-events`<br>**Env:** `KC_SPI_EVENTS_LISTENER__EMAIL__INCLUDE_EVENTS` | authreqid_to_token, authreqid_to_token_error, client_delete, client_delete_error, client_info, client_info_error, client_initiated_account_linking, client_initiated_account_linking_error, client_login, client_login_error, client_register, client_register_error, client_update, client_update_error, code_to_token, code_to_token_error, custom_required_action, custom_required_action_error, delete_account, delete_account_error, execute_action_token, execute_action_token_error, execute_actions, execute_actions_error, federated_identity_link, federated_identity_link_error, federated_identity_override_link, federated_identity_override_link_error, grant_consent, grant_consent_error, identity_provider_first_login, identity_provider_first_login_error, identity_provider_link_account, identity_provider_link_account_error, identity_provider_login, identity_provider_login_error, identity_provider_post_login, identity_provider_post_login_error, identity_provider_response, identity_provider_response_error, identity_provider_retrieve_token, identity_provider_retrieve_token_error, impersonate, impersonate_error, introspect_token, introspect_token_error, invalid_signature, invalid_signature_error, invite_org, invite_org_error, jwt_authorization_grant, jwt_authorization_grant_error, login, login_error, logout, logout_error, oauth2_device_auth, oauth2_device_auth_error, oauth2_device_code_to_token, oauth2_device_code_to_token_error, oauth2_device_verify_user_code, oauth2_device_verify_user_code_error, oauth2_extension_grant, oauth2_extension_grant_error, permission_token, permission_token_error, pushed_authorization_request, pushed_authorization_request_error, refresh_token, refresh_token_error, register, register_error, register_node, register_node_error, remove_credential, remove_credential_error, remove_federated_identity, remove_federated_identity_error, remove_totp, remove_totp_error, reset_password, reset_password_error, restart_authentication, restart_authentication_error, revoke_grant, revoke_grant_error, send_identity_provider_link, send_identity_provider_link_error, send_reset_password, send_reset_password_error, send_verify_email, send_verify_email_error, token_exchange, token_exchange_error, unregister_node, unregister_node_error, update_consent, update_consent_error, update_credential, update_credential_error, update_email, update_email_error, update_password, update_password_error, update_profile, update_profile_error, update_totp, update_totp_error, user_disabled_by_permanent_lockout, user_disabled_by_permanent_lockout_error, user_disabled_by_temporary_lockout, user_disabled_by_temporary_lockout_error, user_info_request, user_info_request_error, user_session_deleted, user_session_deleted_error, validate_access_token, validate_access_token_error, verifiable_credential_create_offer, verifiable_credential_create_offer_error, verifiable_credential_nonce_request, verifiable_credential_nonce_request_error, verifiable_credential_offer_request, verifiable_credential_offer_request_error, verifiable_credential_pre_authorized_grant, verifiable_credential_pre_authorized_grant_error, verifiable_credential_request, verifiable_credential_request_error, verify_email, verify_email_error, verify_profile, verify_profile_error | All events |

### jboss-logging
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-events-listener--jboss-logging--error-level`<br>오류 메시지의 로그 레벨.<br>**CLI:** `--spi-events-listener--jboss-logging--error-level`<br>**Env:** `KC_SPI_EVENTS_LISTENER__JBOSS_LOGGING__ERROR_LEVEL` | debug, error, fatal, info, trace, warn | warn |
| `spi-events-listener--jboss-logging--include-representation`<br>"true"이면 JSON 관리자 객체와 함께 "representation" 필드도 메시지에 추가됩니다.<br>관리자 이벤트에 대한 표현(representation)을 포함하도록 렐름도 구성되어야 합니다.<br>**CLI:** `--spi-events-listener--jboss-logging--include-representation`<br>**Env:** `KC_SPI_EVENTS_LISTENER__JBOSS_LOGGING__INCLUDE_REPRESENTATION` | true, false | false |
| `spi-events-listener--jboss-logging--quotes`<br>값에 사용할 따옴표로, " 또는 '와 같이 한 문자여야 합니다.<br>따옴표가 필요하지 않은 경우 "none"을 사용하세요.<br>**CLI:** `--spi-events-listener--jboss-logging--quotes`<br>**Env:** `KC_SPI_EVENTS_LISTENER__JBOSS_LOGGING__QUOTES` | string | " |
| `spi-events-listener--jboss-logging--sanitize`<br>true이면 로그 메시지에서 줄 바꿈을 방지하기 위해 정제됩니다.<br>false이면 메시지가 정제(sanitize)되지 않습니다.<br>**CLI:** `--spi-events-listener--jboss-logging--sanitize`<br>**Env:** `KC_SPI_EVENTS_LISTENER__JBOSS_LOGGING__SANITIZE` | true, false | true |
| `spi-events-listener--jboss-logging--success-level`<br>성공 메시지의 로그 레벨.<br>**CLI:** `--spi-events-listener--jboss-logging--success-level`<br>**Env:** `KC_SPI_EVENTS_LISTENER__JBOSS_LOGGING__SUCCESS_LEVEL` | debug, error, fatal, info, trace, warn | debug |

## export

### dir
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-export--dir--dir`<br>내보낼 디렉터리.<br>**CLI:** `--spi-export--dir--dir`<br>**Env:** `KC_SPI_EXPORT__DIR__DIR` | string |  |
| `spi-export--dir--realm-name`<br>내보낼 렐름.<br>**CLI:** `--spi-export--dir--realm-name`<br>**Env:** `KC_SPI_EXPORT__DIR__REALM_NAME` | string |  |
| `spi-export--dir--users-export-strategy`<br>사용자 내보내기 전략.<br>**CLI:** `--spi-export--dir--users-export-strategy`<br>**Env:** `KC_SPI_EXPORT__DIR__USERS_EXPORT_STRATEGY` | string | DIFFERENT_FILES |
| `spi-export--dir--users-per-file`<br>내보낸 파일당 사용자 수.<br>**CLI:** `--spi-export--dir--users-per-file`<br>**Env:** `KC_SPI_EXPORT__DIR__USERS_PER_FILE` | int | 50 |

### single-file
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-export--single-file--file`<br>내보낼 파일.<br>**CLI:** `--spi-export--single-file--file`<br>**Env:** `KC_SPI_EXPORT__SINGLE_FILE__FILE` | string |  |
| `spi-export--single-file--realm-name`<br>내보낼 렐름.<br>**CLI:** `--spi-export--single-file--realm-name`<br>**Env:** `KC_SPI_EXPORT__SINGLE_FILE__REALM_NAME` | string |  |

## group

### jpa
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-group--jpa--escape-slashes-in-group-path`<br>true이면 경로로 변환할 때 그룹 이름의 슬래시(/)가 물결 기호(~)로 이스케이프됩니다.<br>**CLI:** `--spi-group--jpa--escape-slashes-in-group-path`<br>**Env:** `KC_SPI_GROUP__JPA__ESCAPE_SLASHES_IN_GROUP_PATH` | true, false | false |
| `spi-group--jpa--searchable-attributes`<br>클라이언트 속성 검색에서 허용되는 쉼표 구분 속성 목록.<br>**CLI:** `--spi-group--jpa--searchable-attributes`<br>**Env:** `KC_SPI_GROUP__JPA__SEARCHABLE_ATTRIBUTES` | string |  |

## import

### dir
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-import--dir--dir`<br>가져올 디렉터리.<br>**CLI:** `--spi-import--dir--dir`<br>**Env:** `KC_SPI_IMPORT__DIR__DIR` | string |  |
| `spi-import--dir--realm-name`<br>내보낼 렐름.<br>**CLI:** `--spi-import--dir--realm-name`<br>**Env:** `KC_SPI_IMPORT__DIR__REALM_NAME` | string |  |
| `spi-import--dir--strategy`<br>가져오기 전략: IGNORE_EXISTING(기존 무시), OVERWRITE_EXISTING(기존 덮어쓰기).<br>**CLI:** `--spi-import--dir--strategy`<br>**Env:** `KC_SPI_IMPORT__DIR__STRATEGY` | string |  |

### single-file
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-import--single-file--file`<br>가져올 파일.<br>**CLI:** `--spi-import--single-file--file`<br>**Env:** `KC_SPI_IMPORT__SINGLE_FILE__FILE` | string |  |
| `spi-import--single-file--realm-name`<br>내보낼 렐름.<br>**CLI:** `--spi-import--single-file--realm-name`<br>**Env:** `KC_SPI_IMPORT__SINGLE_FILE__REALM_NAME` | string |  |
| `spi-import--single-file--strategy`<br>가져오기 전략: IGNORE_EXISTING(기존 무시), OVERWRITE_EXISTING(기존 덮어쓰기).<br>**CLI:** `--spi-import--single-file--strategy`<br>**Env:** `KC_SPI_IMPORT__SINGLE_FILE__STRATEGY` | string |  |

## jgroups-mtls

### default
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-jgroups-mtls--default--enabled`<br>Keycloak 서버 간의 네트워크 통신을 암호화합니다.<br>If no additional parameters about a keystore and truststore are provided, ephemeral key pairs and certificates are created and rotated automatically, which is recommended for standard setups.<br>**CLI:** `--spi-jgroups-mtls--default--enabled`<br>**Env:** `KC_SPI_JGROUPS_MTLS__DEFAULT__ENABLED` | true, false | true |
| `spi-jgroups-mtls--default--keystore-file`<br>키스토어(Keystore) 파일 경로.<br>The Keystore must contain the certificate to use by the TLS protocol. By default, it looks up cache-mtls-keystore.p12 under conf/ directory.<br>**CLI:** `--spi-jgroups-mtls--default--keystore-file`<br>**Env:** `KC_SPI_JGROUPS_MTLS__DEFAULT__KEYSTORE_FILE` | String |  |
| `spi-jgroups-mtls--default--keystore-password`<br>키스토어에 접근하기 위한 비밀번호.<br>**CLI:** `--spi-jgroups-mtls--default--keystore-password`<br>**Env:** `KC_SPI_JGROUPS_MTLS__DEFAULT__KEYSTORE_PASSWORD` | Password |  |
| `spi-jgroups-mtls--default--rotation`<br>자동 JGroups MTLS 인증서의 교체 주기(일).<br>**CLI:** `--spi-jgroups-mtls--default--rotation`<br>**Env:** `KC_SPI_JGROUPS_MTLS__DEFAULT__ROTATION` | Integer | 30 |
| `spi-jgroups-mtls--default--truststore-file`<br>트러스트스토어 파일 경로.<br>It should contain the trusted certificates or the Certificate Authority that signed the certificates. By default, it lookup cache-mtls-truststore.p12 under conf/ directory.<br>**CLI:** `--spi-jgroups-mtls--default--truststore-file`<br>**Env:** `KC_SPI_JGROUPS_MTLS__DEFAULT__TRUSTSTORE_FILE` | String |  |
| `spi-jgroups-mtls--default--truststore-password`<br>트러스트스토어(Truststore)에 접근하기 위한 비밀번호.<br>**CLI:** `--spi-jgroups-mtls--default--truststore-password`<br>**Env:** `KC_SPI_JGROUPS_MTLS__DEFAULT__TRUSTSTORE_PASSWORD` | Password |  |

## load-balancer-check

### remote
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-load-balancer-check--remote--poll-interval`<br>연결 가용성 확인을 위한 원격 캐시 폴링(poll) 간격(밀리초).<br>**CLI:** `--spi-load-balancer-check--remote--poll-interval`<br>**Env:** `KC_SPI_LOAD_BALANCER_CHECK__REMOTE__POLL_INTERVAL` | int | 5000 |

## login-protocol

### openid-connect
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-login-protocol--openid-connect--add-req-params-fail-fast`<br>Whether the fail-fast strategy should be enforced in case if the limit for some standard OIDC parameter or additional OIDC parameter is not met for the parameters sent to the OIDC authentication or token endpoints.<br>If false, then all additional request parameters to not meet the configuration are silently ignored. If true, an exception will be raised and request to the OIDC authentication or token endpoints will not be allowed.<br>**CLI:** `--spi-login-protocol--openid-connect--add-req-params-fail-fast`<br>**Env:** `KC_SPI_LOGIN_PROTOCOL__OPENID_CONNECT__ADD_REQ_PARAMS_FAIL_FAST` | true, false | false |
| `spi-login-protocol--openid-connect--add-req-params-max-number`<br>OIDC 인증 또는 토큰 엔드포인트로 전송되는 추가 요청 파라미터의 최대 수.<br>As 'additional request parameter' is meant some custom parameter not directly treated as standard OIDC/OAuth2 protocol parameter. Additional parameters might be useful for example to add custom claims to the OIDC token (in case that also particular protocol mappers are configured).<br>**CLI:** `--spi-login-protocol--openid-connect--add-req-params-max-number`<br>**Env:** `KC_SPI_LOGIN_PROTOCOL__OPENID_CONNECT__ADD_REQ_PARAMS_MAX_NUMBER` | int | 5 |
| `spi-login-protocol--openid-connect--add-req-params-max-overall-size`<br>모든 추가 요청 파라미터 값의 합계 최대 크기.<br>추가 요청 파라미터에 대한 자세한 내용은 add-req-params-max-number를 참조하세요.<br>**CLI:** `--spi-login-protocol--openid-connect--add-req-params-max-overall-size`<br>**Env:** `KC_SPI_LOGIN_PROTOCOL__OPENID_CONNECT__ADD_REQ_PARAMS_MAX_OVERALL_SIZE` | int | 2147483647 |
| `spi-login-protocol--openid-connect--add-req-params-max-size`<br>단일 추가 요청 파라미터 값의 최대 크기. 추가 요청 파라미터에 대한 자세한 내용은 add-req-params-max-number를 참조하세요.<br>**CLI:** `--spi-login-protocol--openid-connect--add-req-params-max-size`<br>**Env:** `KC_SPI_LOGIN_PROTOCOL__OPENID_CONNECT__ADD_REQ_PARAMS_MAX_SIZE` | int | 2000 |
| `spi-login-protocol--openid-connect--allow-token-introspection-without-audience-check`<br>모든 클라이언트에 대해 대상(audience) 검증 없이 토큰 인트로스펙션(introspection)을 허용합니다.<br>이 옵션은 deprecated 되었으며 향후 릴리스에서 제거될 예정입니다.<br>**CLI:** `--spi-login-protocol--openid-connect--allow-token-introspection-without-audience-check`<br>**Env:** `KC_SPI_LOGIN_PROTOCOL__OPENID_CONNECT__ALLOW_TOKEN_INTROSPECTION_WITHOUT_AUDIENCE_CHECK` | true, false | false |
| `spi-login-protocol--openid-connect--allow-userinfo-with-lightweight-access-token`<br>UserInfo 엔드포인트에서 경량(lightweight) 액세스 토큰 사용을 허용합니다.<br>이 옵션은 deprecated 되었으며 향후 릴리스에서 제거될 예정입니다.<br>**CLI:** `--spi-login-protocol--openid-connect--allow-userinfo-with-lightweight-access-token`<br>**Env:** `KC_SPI_LOGIN_PROTOCOL__OPENID_CONNECT__ALLOW_USERINFO_WITH_LIGHTWEIGHT_ACCESS_TOKEN` | true, false | false |
| `spi-login-protocol--openid-connect--req-params-default-max-size`<br>OIDC 인증 또는 토큰 엔드포인트로 전송되는 표준 OIDC 파라미터의 기본 최대 길이.<br>This applies to most of the standard parameters like for example state, nonce etc. The exception is login_hint parameter, which has maximum length of 255 characters.<br>**CLI:** `--spi-login-protocol--openid-connect--req-params-default-max-size`<br>**Env:** `KC_SPI_LOGIN_PROTOCOL__OPENID_CONNECT__REQ_PARAMS_DEFAULT_MAX_SIZE` | int | 4000 |
| `spi-login-protocol--openid-connect--req-params-max-size--login_hint`<br>지정된 파라미터에 대해 재정의된, OIDC 인증 또는 토큰 엔드포인트로 전송되는 표준 파라미터의 최대 길이.<br>Useful if some standard OIDC parameter should have different limit than req-params-default-max-size. It is needed to add the name of the parameter after this prefix into the configuration. In this example, the login_hint parameter is used, but this format is supported for any known standard OIDC/OAuth2 parameter.<br>**CLI:** `--spi-login-protocol--openid-connect--req-params-max-size--login_hint`<br>**Env:** `KC_SPI_LOGIN_PROTOCOL__OPENID_CONNECT__REQ_PARAMS_MAX_SIZE__LOGIN_HINT` | int |  |

### saml
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-login-protocol--saml--max-inflating-size`<br>REDIRECT 바인딩의 최대 인플레이팅(inflating) 크기(바이트).<br>**CLI:** `--spi-login-protocol--saml--max-inflating-size`<br>**Env:** `KC_SPI_LOGIN_PROTOCOL__SAML__MAX_INFLATING_SIZE` | long | 131072 |

## login-failure

### remote
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-login-failure--remote--max-retries`<br>오류 발생 시 최대 재시도 횟수.<br>0 이하의 값은 재시도를 비활성화합니다.<br>**CLI:** `--spi-login-failure--remote--max-retries`<br>**Env:** `KC_SPI_LOGIN_FAILURE__REMOTE__MAX_RETRIES` | int | 10 |
| `spi-login-failure--remote--retry-base-time`<br>기본 백오프(back-off) 시간(밀리초).<br>**CLI:** `--spi-login-failure--remote--retry-base-time`<br>**Env:** `KC_SPI_LOGIN_FAILURE__REMOTE__RETRY_BASE_TIME` | int | 10 |

## mapped-diagnostic-context

### default
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-mapped-diagnostic-context--default--mdc-keys`<br>매핑된 진단 컨텍스트(Mapped Diagnostic Context)에 추가할 MDC 키의 쉼표 구분 목록.<br>**CLI:** `--spi-mapped-diagnostic-context--default--mdc-keys`<br>**Env:** `KC_SPI_MAPPED_DIAGNOSTIC_CONTEXT__DEFAULT__MDC_KEYS` | realmName, clientId, userId, ipAddress, org, sessionId, authenticationSessionId, authenticationTabId |  |

## password-hashing

### argon2
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-password-hashing--argon2--cpu-cores`<br>해싱에 사용할 최대 병렬 CPU 코어 수.<br>**CLI:** `--spi-password-hashing--argon2--cpu-cores`<br>**Env:** `KC_SPI_PASSWORD_HASHING__ARGON2__CPU_CORES` | int |  |
| `spi-password-hashing--argon2--hash-length`<br>해시 길이.<br>**CLI:** `--spi-password-hashing--argon2--hash-length`<br>**Env:** `KC_SPI_PASSWORD_HASHING__ARGON2__HASH_LENGTH` | int | 32 |
| `spi-password-hashing--argon2--iterations`<br>반복 횟수.<br>**CLI:** `--spi-password-hashing--argon2--iterations`<br>**Env:** `KC_SPI_PASSWORD_HASHING__ARGON2__ITERATIONS` | int | 5 |
| `spi-password-hashing--argon2--memory`<br>메모리 크기(KB).<br>**CLI:** `--spi-password-hashing--argon2--memory`<br>**Env:** `KC_SPI_PASSWORD_HASHING__ARGON2__MEMORY` | int | 7168 |
| `spi-password-hashing--argon2--parallelism`<br>병렬 처리 수준.<br>**CLI:** `--spi-password-hashing--argon2--parallelism`<br>**Env:** `KC_SPI_PASSWORD_HASHING__ARGON2__PARALLELISM` | int | 1 |
| `spi-password-hashing--argon2--type`<br>유형.<br>**CLI:** `--spi-password-hashing--argon2--type`<br>**Env:** `KC_SPI_PASSWORD_HASHING__ARGON2__TYPE` | id, d, i | id |
| `spi-password-hashing--argon2--version`<br>버전.<br>**CLI:** `--spi-password-hashing--argon2--version`<br>**Env:** `KC_SPI_PASSWORD_HASHING__ARGON2__VERSION` | 1.3, 1.0 | 1.3 |

## password-policy

### password-blacklist
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-password-policy--password-blacklist--check-interval-seconds`<br>서버가 비밀번호 파일의 변경 여부를 확인하고 다시 로드해야 하는 간격(초).<br>0으로 설정하면 다시 로드를 비활성화합니다.<br>**CLI:** `--spi-password-policy--password-blacklist--check-interval-seconds`<br>**Env:** `KC_SPI_PASSWORD_POLICY__PASSWORD_BLACKLIST__CHECK_INTERVAL_SECONDS` | string | 60 |
| `spi-password-policy--password-blacklist--false-positive-probability`<br>유효한 비밀번호를 거부하는 블룸 필터(bloom filter)의 위양성(false positive) 확률.<br>**CLI:** `--spi-password-policy--password-blacklist--false-positive-probability`<br>**Env:** `KC_SPI_PASSWORD_POLICY__PASSWORD_BLACKLIST__FALSE_POSITIVE_PROBABILITY` | string | 0.0001 |

## public-key-storage

### infinispan
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-public-key-storage--infinispan--max-cache-time`<br>모든 키 메서드를 통해 가져온 키가 캐시되는 최대 간격(초).<br>When all keys for the entry are retrieved there is no way to detect if a key is missing (different to the case when the key is retrieved via ID for example). In that situation this option forces a refresh from time to time. This time can be overriden by the protocol (for example using cacheDuration or validUntil in the SAML descriptor). Default 24 hours.<br>**CLI:** `--spi-public-key-storage--infinispan--max-cache-time`<br>**Env:** `KC_SPI_PUBLIC_KEY_STORAGE__INFINISPAN__MAX_CACHE_TIME` | int | 86400 |
| `spi-public-key-storage--infinispan--min-time-between-requests`<br>새 공개 키를 가져오기 위한 두 요청 간의 최소 간격(초).<br>The server will always try to download new public keys when a single key is requested and not found. However it will avoid the download if the previous refresh was done less than 10 seconds ago (by default). This behavior is used to avoid DoS attacks against the external keys endpoint.<br>**CLI:** `--spi-public-key-storage--infinispan--min-time-between-requests`<br>**Env:** `KC_SPI_PUBLIC_KEY_STORAGE__INFINISPAN__MIN_TIME_BETWEEN_REQUESTS` | int | 10 |

## required-action

### CONFIGURE_RECOVERY_AUTHN_CODES
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--CONFIGURE_RECOVERY_AUTHN_CODES--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--CONFIGURE_RECOVERY_AUTHN_CODES--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__CONFIGURE_RECOVERY_AUTHN_CODES__MAX_AUTH_AGE` | String | 300 |
| `spi-required-action--CONFIGURE_RECOVERY_AUTHN_CODES--warning_threshold`<br>When user has smaller amount of remaining recovery codes on his account than the value configured here, account console will show warning to the user, which will recommend him to setup new set of recovery codes.<br>**CLI:** `--spi-required-action--CONFIGURE_RECOVERY_AUTHN_CODES--warning_threshold`<br>**Env:** `KC_SPI_REQUIRED_ACTION__CONFIGURE_RECOVERY_AUTHN_CODES__WARNING_THRESHOLD` | Integer | 4 |

### CONFIGURE_TOTP
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--CONFIGURE_TOTP--add-recovery-codes`<br>이 옵션이 활성화되면 사용자는 OTP 구성에 따라 복구 코드를 구성해야 합니다.<br>If the user already has recovery codes configured, Keycloak will not ask for setting them up.
As a prerequisite, enable the recovery codes required action and enable recovery codes in your authentication flow.<br>**CLI:** `--spi-required-action--CONFIGURE_TOTP--add-recovery-codes`<br>**Env:** `KC_SPI_REQUIRED_ACTION__CONFIGURE_TOTP__ADD_RECOVERY_CODES` | true, false | false |
| `spi-required-action--CONFIGURE_TOTP--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--CONFIGURE_TOTP--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__CONFIGURE_TOTP__MAX_AUTH_AGE` | String | 300 |

### TERMS_AND_CONDITIONS
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--TERMS_AND_CONDITIONS--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--TERMS_AND_CONDITIONS--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__TERMS_AND_CONDITIONS__MAX_AUTH_AGE` | String | 300 |

### UPDATE_EMAIL
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--UPDATE_EMAIL--email-resend-cooldown-seconds`<br>또 다른 이메일 인증 이메일이 전송될 수 있기 전의 최소 지연 시간(초).<br>**CLI:** `--spi-required-action--UPDATE_EMAIL--email-resend-cooldown-seconds`<br>**Env:** `KC_SPI_REQUIRED_ACTION__UPDATE_EMAIL__EMAIL_RESEND_COOLDOWN_SECONDS` | String | 30 |
| `spi-required-action--UPDATE_EMAIL--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--UPDATE_EMAIL--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__UPDATE_EMAIL__MAX_AUTH_AGE` | String | 300 |
| `spi-required-action--UPDATE_EMAIL--verify-email`<br>활성화되면 렐름 수준에서 이메일 인증이 활성화되어 있는지 여부와 관계없이 사용자는 강제로 이메일을 인증해야 합니다.<br>그렇지 않으면 렐름 수준 설정을 기반으로 인증합니다.<br>**CLI:** `--spi-required-action--UPDATE_EMAIL--verify-email`<br>**Env:** `KC_SPI_REQUIRED_ACTION__UPDATE_EMAIL__VERIFY_EMAIL` | true, false | false |

### UPDATE_PASSWORD
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--UPDATE_PASSWORD--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--UPDATE_PASSWORD--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__UPDATE_PASSWORD__MAX_AUTH_AGE` | String | 300 |

### UPDATE_PROFILE
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--UPDATE_PROFILE--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--UPDATE_PROFILE--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__UPDATE_PROFILE__MAX_AUTH_AGE` | String | 300 |

### VERIFY_EMAIL
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--VERIFY_EMAIL--email-resend-cooldown-seconds`<br>또 다른 이메일 인증 이메일이 전송될 수 있기 전의 최소 지연 시간(초).<br>**CLI:** `--spi-required-action--VERIFY_EMAIL--email-resend-cooldown-seconds`<br>**Env:** `KC_SPI_REQUIRED_ACTION__VERIFY_EMAIL__EMAIL_RESEND_COOLDOWN_SECONDS` | String | 30 |
| `spi-required-action--VERIFY_EMAIL--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--VERIFY_EMAIL--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__VERIFY_EMAIL__MAX_AUTH_AGE` | String | 300 |

### VERIFY_PROFILE
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--VERIFY_PROFILE--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--VERIFY_PROFILE--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__VERIFY_PROFILE__MAX_AUTH_AGE` | String | 300 |

### delete_credential
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--delete_credential--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--delete_credential--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__DELETE_CREDENTIAL__MAX_AUTH_AGE` | String | 300 |

### idp_link
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--idp_link--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--idp_link--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__IDP_LINK__MAX_AUTH_AGE` | String | 300 |

### update_user_locale
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--update_user_locale--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--update_user_locale--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__UPDATE_USER_LOCALE__MAX_AUTH_AGE` | String | 300 |

### verifiable_credential_offer
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--verifiable_credential_offer--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--verifiable_credential_offer--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__VERIFIABLE_CREDENTIAL_OFFER__MAX_AUTH_AGE` | String | 300 |

### webauthn-register
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--webauthn-register--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--webauthn-register--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__WEBAUTHN_REGISTER__MAX_AUTH_AGE` | String | 300 |

### webauthn-register-passwordless
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-required-action--webauthn-register-passwordless--max_auth_age`<br>마지막 인증 후 이 작업을 사용할 수 있는 기간(초)을 구성합니다. 이 기간이 지나면 사용자는 재인증이 필요합니다.<br>This parameter is used just in the context of AIA when the kc_action parameter is available in the request, which is for instance when user himself updates his password in the account console.<br>**CLI:** `--spi-required-action--webauthn-register-passwordless--max_auth_age`<br>**Env:** `KC_SPI_REQUIRED_ACTION__WEBAUTHN_REGISTER_PASSWORDLESS__MAX_AUTH_AGE` | String | 300 |

## resource-encoding

### gzip
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-resource-encoding--gzip--excluded-content-types`<br>인코딩에서 제외할 content-type의 공백 구분 목록.<br>**CLI:** `--spi-resource-encoding--gzip--excluded-content-types`<br>**Env:** `KC_SPI_RESOURCE_ENCODING__GZIP__EXCLUDED_CONTENT_TYPES` | string | image/png image/jpeg |

## security-profile

### default
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-security-profile--default--name`<br>사용할 보안 구성 파일의 이름.<br>파일 이름.json은 클래스패스 및 conf 설치 폴더에서 검색됩니다.<br>**CLI:** `--spi-security-profile--default--name`<br>**Env:** `KC_SPI_SECURITY_PROFILE__DEFAULT__NAME` | string |  |

## single-use-object

### infinispan
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-single-use-object--infinispan--persist-revoked-tokens`<br>취소된 토큰이 재시작 후에도 지속적으로 저장되는지 여부.<br>**CLI:** `--spi-single-use-object--infinispan--persist-revoked-tokens`<br>**Env:** `KC_SPI_SINGLE_USE_OBJECT__INFINISPAN__PERSIST_REVOKED_TOKENS` | true, false | true |

### remote
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-single-use-object--remote--persist-revoked-tokens`<br>취소된 토큰이 재시작 후에도 지속적으로 저장되는지 여부.<br>**CLI:** `--spi-single-use-object--remote--persist-revoked-tokens`<br>**Env:** `KC_SPI_SINGLE_USE_OBJECT__REMOTE__PERSIST_REVOKED_TOKENS` | true, false | true |

## sticky-session-encoder

### infinispan
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-sticky-session-encoder--infinispan--should-attach-route`<br>특정 세션을 소유한 노드를 반영하기 위해 경로(route)를 쿠키에 첨부해야 하는지 여부.<br>**CLI:** `--spi-sticky-session-encoder--infinispan--should-attach-route`<br>**Env:** `KC_SPI_STICKY_SESSION_ENCODER__INFINISPAN__SHOULD_ATTACH_ROUTE` | true, false | true |

### remote
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-sticky-session-encoder--remote--should-attach-route`<br>특정 세션을 소유한 노드를 반영하기 위해 경로(route)를 쿠키에 첨부해야 하는지 여부.<br>**CLI:** `--spi-sticky-session-encoder--remote--should-attach-route`<br>**Env:** `KC_SPI_STICKY_SESSION_ENCODER__REMOTE__SHOULD_ATTACH_ROUTE` | true, false | true |

## storage

### ldap
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-storage--ldap--secure-referral`<br>보안 LDAP 리퍼럴(referral)만 허용합니다(deprecated).<br>**CLI:** `--spi-storage--ldap--secure-referral`<br>**Env:** `KC_SPI_STORAGE__LDAP__SECURE_REFERRAL` | true, false | true |

## truststore

### file
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-truststore--file--file`<br>DEPRECATED: TLS 연결을 검증하기 위해 인증서를 읽어올 트러스트 스토어의 파일 경로.<br>**CLI:** `--spi-truststore--file--file`<br>**Env:** `KC_SPI_TRUSTSTORE__FILE__FILE` | string |  |
| `spi-truststore--file--hostname-verification-policy`<br>DEPRECATED: 호스트명 검증 정책.<br>**CLI:** `--spi-truststore--file--hostname-verification-policy`<br>**Env:** `KC_SPI_TRUSTSTORE__FILE__HOSTNAME_VERIFICATION_POLICY` | ANY, WILDCARD, STRICT, DEFAULT | DEFAULT |
| `spi-truststore--file--password`<br>DEPRECATED: 트러스트 스토어 비밀번호.<br>**CLI:** `--spi-truststore--file--password`<br>**Env:** `KC_SPI_TRUSTSTORE__FILE__PASSWORD` | string |  |
| `spi-truststore--file--type`<br>DEPRECATED: 트러스트스토어의 유형.<br>제공하지 않으면 트러스트스토어 파일 확장자 또는 플랫폼 기본 유형을 기반으로 유형이 감지됩니다.<br>**CLI:** `--spi-truststore--file--type`<br>**Env:** `KC_SPI_TRUSTSTORE__FILE__TYPE` | string |  |

## user-profile

### declarative-user-profile
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-user-profile--declarative-user-profile--admin-read-only-attributes`<br>관리자가 변경할 수 없도록 읽기 전용으로 처리해야 하는 필드를 식별하는 정규식 배열.<br>**CLI:** `--spi-user-profile--declarative-user-profile--admin-read-only-attributes`<br>**Env:** `KC_SPI_USER_PROFILE__DECLARATIVE_USER_PROFILE__ADMIN_READ_ONLY_ATTRIBUTES` | MultivaluedString |  |
| `spi-user-profile--declarative-user-profile--max-email-local-part-length`<br>사용자 프로필 최대 이메일 로컬 파트 길이를 설정합니다.<br>**CLI:** `--spi-user-profile--declarative-user-profile--max-email-local-part-length`<br>**Env:** `KC_SPI_USER_PROFILE__DECLARATIVE_USER_PROFILE__MAX_EMAIL_LOCAL_PART_LENGTH` | String |  |
| `spi-user-profile--declarative-user-profile--read-only-attributes`<br>사용자가 변경할 수 없도록 읽기 전용으로 처리해야 하는 필드를 식별하는 정규식 배열.<br>**CLI:** `--spi-user-profile--declarative-user-profile--read-only-attributes`<br>**Env:** `KC_SPI_USER_PROFILE__DECLARATIVE_USER_PROFILE__READ_ONLY_ATTRIBUTES` | MultivaluedString |  |

## user-session-persister

### jpa
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-user-session-persister--jpa--expiration-batch`<br>만료 배치의 크기를 설정합니다.<br>즉, 삭제 구문당 제거할 만료된 세션 수입니다.<br>**CLI:** `--spi-user-session-persister--jpa--expiration-batch`<br>**Env:** `KC_SPI_USER_SESSION_PERSISTER__JPA__EXPIRATION_BATCH` | Integer | 512 |

## user-sessions

### infinispan
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-user-sessions--infinispan--max-batch-size`<br>배치(batch)의 최대 크기(영구 세션에만 적용됨).<br>**CLI:** `--spi-user-sessions--infinispan--max-batch-size`<br>**Env:** `KC_SPI_USER_SESSIONS__INFINISPAN__MAX_BATCH_SIZE` | int | 4 |
| `spi-user-sessions--infinispan--offline-client-session-cache-entry-lifespan-override`<br>오프라인 클라이언트 세션이 메모리에 유지되어야 하는 시간(초)을 재정의합니다(deprecated, Keycloak 27에서 제거 예정).<br>**CLI:** `--spi-user-sessions--infinispan--offline-client-session-cache-entry-lifespan-override`<br>**Env:** `KC_SPI_USER_SESSIONS__INFINISPAN__OFFLINE_CLIENT_SESSION_CACHE_ENTRY_LIFESPAN_OVERRIDE` | int |  |
| `spi-user-sessions--infinispan--offline-session-cache-entry-lifespan-override`<br>오프라인 사용자 세션이 메모리에 유지되어야 하는 시간(초)을 재정의합니다(deprecated, Keycloak 27에서 제거 예정).<br>**CLI:** `--spi-user-sessions--infinispan--offline-session-cache-entry-lifespan-override`<br>**Env:** `KC_SPI_USER_SESSIONS__INFINISPAN__OFFLINE_SESSION_CACHE_ENTRY_LIFESPAN_OVERRIDE` | int |  |
| `spi-user-sessions--infinispan--session-expiration-period`<br>만료된 세션을 제거하기 위한 만료 작업 실행 주기를 설정합니다.<br>**CLI:** `--spi-user-sessions--infinispan--session-expiration-period`<br>**Env:** `KC_SPI_USER_SESSIONS__INFINISPAN__SESSION_EXPIRATION_PERIOD` | int |  |
| `spi-user-sessions--infinispan--use-batches`<br>데이터베이스에 대한 배치 쓰기를 활성화하거나 비활성화합니다.<br>persistent-user-sessions 기능과 함께 기본적으로 활성화됩니다.<br>**CLI:** `--spi-user-sessions--infinispan--use-batches`<br>**Env:** `KC_SPI_USER_SESSIONS__INFINISPAN__USE_BATCHES` | true, false | false |
| `spi-user-sessions--infinispan--use-caches`<br>캐시를 활성화하거나 비활성화합니다.<br>외부 원격 캐시만 사용하는 외부 기능이 사용되지 않는 한 기본적으로 활성화됩니다.<br>**CLI:** `--spi-user-sessions--infinispan--use-caches`<br>**Env:** `KC_SPI_USER_SESSIONS__INFINISPAN__USE_CACHES` | true, false |  |

### remote
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-user-sessions--remote--batch-size`<br>원격 캐시에서 세션을 스트리밍할 때의 배치 크기.<br>**CLI:** `--spi-user-sessions--remote--batch-size`<br>**Env:** `KC_SPI_USER_SESSIONS__REMOTE__BATCH_SIZE` | int | 1024 |
| `spi-user-sessions--remote--max-retries`<br>오류 발생 시 최대 재시도 횟수.<br>0 이하의 값은 재시도를 비활성화합니다.<br>**CLI:** `--spi-user-sessions--remote--max-retries`<br>**Env:** `KC_SPI_USER_SESSIONS__REMOTE__MAX_RETRIES` | int | 10 |
| `spi-user-sessions--remote--retry-base-time`<br>기본 백오프(back-off) 시간(밀리초).<br>**CLI:** `--spi-user-sessions--remote--retry-base-time`<br>**Env:** `KC_SPI_USER_SESSIONS__REMOTE__RETRY_BASE_TIME` | int | 10 |

## well-known

### oauth-authorization-server
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-well-known--oauth-authorization-server--include-client-scopes`<br>지원되는 스코프 목록을 계산하는 데 클라이언트 스코프를 사용할지 여부.<br>**CLI:** `--spi-well-known--oauth-authorization-server--include-client-scopes`<br>**Env:** `KC_SPI_WELL_KNOWN__OAUTH_AUTHORIZATION_SERVER__INCLUDE_CLIENT_SCOPES` | true, false | true |
| `spi-well-known--oauth-authorization-server--openid-configuration-override`<br>메타데이터를 로드할 파일 경로.<br>절대 파일 경로를 사용하거나, 파일이 서버 클래스패스에 있는 경우 classpath: 접두사를 사용하여 클래스패스에서 파일을 로드할 수 있습니다.<br>**CLI:** `--spi-well-known--oauth-authorization-server--openid-configuration-override`<br>**Env:** `KC_SPI_WELL_KNOWN__OAUTH_AUTHORIZATION_SERVER__OPENID_CONFIGURATION_OVERRIDE` | string |  |

### openid-configuration
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-well-known--openid-configuration--include-client-scopes`<br>지원되는 스코프 목록을 계산하는 데 클라이언트 스코프를 사용할지 여부.<br>**CLI:** `--spi-well-known--openid-configuration--include-client-scopes`<br>**Env:** `KC_SPI_WELL_KNOWN__OPENID_CONFIGURATION__INCLUDE_CLIENT_SCOPES` | true, false | true |
| `spi-well-known--openid-configuration--openid-configuration-override`<br>메타데이터를 로드할 파일 경로.<br>절대 파일 경로를 사용하거나, 파일이 서버 클래스패스에 있는 경우 classpath: 접두사를 사용하여 클래스패스에서 파일을 로드할 수 있습니다.<br>**CLI:** `--spi-well-known--openid-configuration--openid-configuration-override`<br>**Env:** `KC_SPI_WELL_KNOWN__OPENID_CONFIGURATION__OPENID_CONFIGURATION_OVERRIDE` | string |  |

## workflow

### default
| 옵션 | 타입 또는 값 | 기본값 |
|---|---|---|
| `spi-workflow--default--executor-task-timeout`<br>워크플로우 작업이 시간 초과로 표시되기 전의 시간(밀리초).<br>**CLI:** `--spi-workflow--default--executor-task-timeout`<br>**Env:** `KC_SPI_WORKFLOW__DEFAULT__EXECUTOR_TASK_TIMEOUT` | long | 5000 |