---
source: https://www.keycloak.org/observability/event-metrics
keycloak_version: 26.6.2
translated: 2026-06-03
category: observability
---

# 이벤트 메트릭으로 사용자 활동 모니터링하기
> 원문 제목(EN): Monitoring user activities with event metrics
> 원문: https://www.keycloak.org/observability/event-metrics

이벤트 메트릭(event metrics)은 Keycloak 인스턴스 내 사용자 활동의 집계된 뷰를 제공합니다.

현재는 사용자 이벤트에 대한 메트릭만 수집됩니다.
예를 들어, 로그인 횟수, 로그인 실패 횟수, 또는 토큰 갱신 횟수를 모니터링할 수 있습니다.

메트릭은 표준 메트릭 엔드포인트(metrics endpoint)를 통해 노출되며, 이를 자체 메트릭 수집 시스템에서 활용하여 대시보드(dashboard)와 알림(alert)을 생성할 수 있습니다.

메트릭은 Keycloak 인스턴스별 카운터(counter)로 보고됩니다.
카운터는 인스턴스를 재시작하면 초기화됩니다.
클러스터에서 여러 인스턴스가 실행 중인 경우, 클러스터 전체 뷰를 얻으려면 모든 인스턴스에서 메트릭을 수집하여 집계해야 합니다.

## 이벤트 메트릭 활성화

이벤트 메트릭 수집을 시작하려면, 메트릭을 활성화하고 사용자 이벤트에 대한 메트릭을 활성화해야 합니다.

필요한 시작 파라미터는 다음과 같습니다:

```bash
bin/kc.[sh|bat] start --metrics-enabled=true --event-metrics-user-enabled=true ...
```

기본적으로 각 렐름(realm)마다 별도의 메트릭이 생성됩니다.
메트릭을 클라이언트(client) 및 아이덴티티 프로바이더(identity provider)별로 세분화하려면, 구성 옵션 `event-metrics-user-tags`를 사용하여 해당 메트릭 차원(dimension)을 추가할 수 있습니다.
이 옵션은 클라이언트 및 IDP 수가 적은 설치 환경에서 유용합니다.
클라이언트나 IDP 수가 많은 환경에서는 Keycloak의 메모리 사용량이 증가하고 모니터링 시스템의 부하가 늘어나므로 권장하지 않습니다.

다음은 세 가지 메트릭 차원 모두를 기준으로 메트릭을 세분화하도록 Keycloak을 구성하는 방법입니다:

```bash
bin/kc.[sh|bat] start ... --event-metrics-user-tags=realm,idp,clientId ...
```

Keycloak이 메트릭을 노출할 이벤트를 제한할 수 있습니다.
사용 가능한 이벤트에 대한 개요는 [Server Administration Guide의 이벤트 유형](https://www.keycloak.org/docs/latest/server_admin/#event-types)을 참조하십시오.

다음 예시는 수집 이벤트를 `LOGIN` 및 `LOGOUT` 이벤트로 제한합니다:

```bash
bin/kc.[sh|bat] start ... --event-metrics-user-events=login,logout ...
```

수집되는 메트릭에 대한 설명은 [자체 제공 메트릭(Self-provided metrics)](https://www.keycloak.org/observability/metrics-for-troubleshooting-keycloak)을 참조하십시오.

## 관련 옵션

| | *유형* 또는 값 | 기본값 |
|---|---|---|
| **`metrics-enabled`** (빌드 옵션)<br><br>서버가 메트릭을 노출해야 하는지 여부를 설정합니다.<br><br>활성화하면 `/metrics` 엔드포인트에서 메트릭을 사용할 수 있습니다.<br><br>**CLI:** `--metrics-enabled`<br>**Env:** `KC_METRICS_ENABLED` | `true`, `false` | `false` |
| **`event-metrics-user-enabled`** (빌드 옵션)<br><br>사용자 이벤트를 기반으로 메트릭을 생성합니다.<br><br>**CLI:** `--event-metrics-user-enabled`<br>**Env:** `KC_EVENT_METRICS_USER_ENABLED`<br><br>메트릭이 활성화되어 있고 user-event-metrics 기능이 활성화된 경우에만 사용 가능합니다. | `true`, `false` | `false` |
| **`event-metrics-user-events`**<br><br>사용자 이벤트 메트릭에 수집할 이벤트의 쉼표로 구분된 목록입니다.<br><br>이 옵션을 사용하면 기본적으로 모든 사용자 이벤트가 메트릭을 생성하는 것을 줄일 수 있습니다.<br><br>**CLI:** `--event-metrics-user-events`<br>**Env:** `KC_EVENT_METRICS_USER_EVENTS`<br><br>사용자 이벤트 메트릭이 활성화된 경우에만 사용 가능합니다.<br><br>`remove_totp` 대신 `remove_credential`을, `update_totp` 및 `update_password` 대신 `update_credential`을 사용하십시오.<br>**더 이상 사용되지 않는 값: `remove_totp`, `update_totp`, `update_password`** | `authreqid_to_token`, `client_delete`, `client_info`, `client_initiated_account_linking`, `client_login`, `client_register`, `client_update`, `code_to_token`, `custom_required_action`, `delete_account`, `execute_action_token`, `execute_actions`, `federated_identity_link`, `federated_identity_override_link`, `grant_consent`, `identity_provider_first_login`, `identity_provider_link_account`, `identity_provider_login`, `identity_provider_post_login`, `identity_provider_response`, `identity_provider_retrieve_token`, `impersonate`, `introspect_token`, `invalid_signature`, `invite_org`, `jwt_authorization_grant`, `login`, `logout`, `oauth2_device_auth`, `oauth2_device_code_to_token`, `oauth2_device_verify_user_code`, `oauth2_extension_grant`, `permission_token`, `pushed_authorization_request`, `refresh_token`, `register`, `register_node`, `remove_credential`, `remove_federated_identity`, `remove_totp` (deprecated), `reset_password`, `restart_authentication`, `revoke_grant`, `send_identity_provider_link`, `send_reset_password`, `send_verify_email`, `token_exchange`, `unregister_node`, `update_consent`, `update_credential`, `update_email`, `update_password` (deprecated), `update_profile`, `update_totp` (deprecated), `user_disabled_by_permanent_lockout`, `user_disabled_by_temporary_lockout`, `user_info_request`, `user_session_deleted`, `verifiable_credential_create_offer`, `verifiable_credential_nonce_request`, `verifiable_credential_offer_request`, `verifiable_credential_pre_authorized_grant`, `verifiable_credential_request`, `verify_email`, `verify_profile` | (없음) |
| **`event-metrics-user-tags`**<br><br>사용자 이벤트 메트릭에 수집할 태그(tag)의 쉼표로 구분된 목록입니다.<br><br>높은 메트릭 카디널리티(cardinality)를 피하기 위해 기본적으로 `realm`만 활성화되어 있습니다.<br><br>**CLI:** `--event-metrics-user-tags`<br>**Env:** `KC_EVENT_METRICS_USER_TAGS`<br><br>사용자 이벤트 메트릭이 활성화된 경우에만 사용 가능합니다. | `realm`, `idp`, `clientId` | `realm` |
