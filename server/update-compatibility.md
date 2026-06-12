---
source: https://www.keycloak.org/server/update-compatibility
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 롤링 업데이트 가능 여부 확인
> 원문 제목(EN): Checking if rolling updates are possible
> 원문: https://www.keycloak.org/server/update-compatibility

업데이트 호환성(update compatibility) 명령을 사용하면, 피처(feature) 활성화/비활성화, Keycloak 버전 변경, 설정 변경 또는 프로바이더(provider)·테마(theme) 변경 시 롤링 업데이트(rolling update) 전략으로 배포를 업데이트할 수 있는지 확인할 수 있습니다.
결과는 롤링 업데이트가 가능한지, 아니면 재생성 업데이트(recreate update)가 필요한지를 보여줍니다.

현재 버전에서는 이전 버전과 새 버전의 Keycloak 버전이 동일한 경우에만 롤링 업데이트가 가능하다고 표시합니다.
향후 Keycloak 버전에서는 설정, 이미지, 버전의 추가 정보를 활용하여 롤링 업데이트 가능 여부를 판단하는 방식으로 동작이 변경될 수 있습니다.

이 기능은 완전히 스크립트화(scriptable)가 가능하므로, 업데이트 절차에서 해당 정보를 이용해 변경 내용에 따라 롤링 또는 재생성 전략을 선택할 수 있습니다.
또한 GitOps에 친화적이며, 이전 설정의 메타데이터를 파일에 저장해 둘 수 있습니다. CI/CD 파이프라인에서 이 파일과 새 설정을 함께 사용하여 롤링 업데이트 가능 여부를 판단할 수 있습니다.

Keycloak Operator를 사용 중이라면, [Avoiding downtime with rolling updates](https://www.keycloak.org/operator/rolling-updates) 가이드와 `Auto` 전략을 참고하세요.

## 지원되는 업데이트 전략

**롤링 업데이트(Rolling Update)**

이 가이드에서 롤링 업데이트란, 최소 두 개의 노드로 구성된 배포에서 다운타임(downtime) 없이 수행할 수 있는 업데이트입니다.
Keycloak 노드를 하나씩 업데이트하되, 이전 배포의 노드 하나를 종료하고 새 배포 노드를 시작합니다.
다음 Keycloak 노드로 진행하기 전에, 새 노드의 시작 프로브(start-up probe)가 성공을 반환할 때까지 대기하십시오. 시작 프로브 활성화 및 사용 방법에 대한 자세한 내용은 [Tracking instance status with health checks](https://www.keycloak.org/observability/health) 가이드를 참조하세요.

**재생성 업데이트(Recreate Update)**

재생성 업데이트는 다운타임 없이 수행할 수 없으며, 적용 시 다운타임이 발생합니다.
새 버전의 노드를 시작하기 전에 이전 버전을 실행하는 클러스터의 모든 노드를 종료해야 합니다.

## 업데이트된 설정에 대한 업데이트 전략 결정

롤링 업데이트 가능 여부를 판단하려면:

1. 이전 설정으로 업데이트 호환성 명령을 실행하여 필요한 메타데이터를 생성합니다.
2. 새 설정으로 메타데이터를 확인하여 업데이트 전략을 결정합니다.

> **참고(NOTE):** `--optimized`를 사용하지 않는 경우, `update` 명령이 암묵적으로 최적화된 빌드(optimized build)를 생성하거나 업데이트할 수 있습니다. 서버 인스턴스와 동일한 머신에서 명령을 실행하면 다음 서버 시작에 영향을 줄 수 있습니다.

> **경고(WARNING):** 이 명령들의 소비자는 메타데이터 파일의 내부 동작이나 구조에 의존해서는 안 됩니다.
> 대신, 롤링 업데이트 가능 여부를 결정하는 내부 로직에 대한 향후 개선 사항을 활용하려면 `check` 명령의 종료 코드(exit code)에만 의존해야 합니다.

### 메타데이터 생성

메타데이터를 생성하려면, 동일한 Keycloak 버전과 설정 옵션을 사용하여 다음 명령을 실행하십시오:

**현재 배포에서 메타데이터를 생성하고 저장합니다.**

```bash
bin/kc.[sh|bat] update-compatibility metadata --file=/path/to/file.json
```

이 명령은 `start` 명령에서 사용하는 모든 옵션을 허용합니다.
명령은 디버깅 목적으로 JSON 형식의 메타데이터를 콘솔에 출력합니다.
`--file` 파라미터를 사용하면 메타데이터를 파일로 저장할 수 있습니다.
이 파일은 이후의 `check` 명령에서 사용합니다.

> **경고(WARNING):** 위 명령을 실행할 때, 환경 변수나 CLI 인수를 통해 설정된 모든 설정 옵션이 포함되어 있는지 확인하십시오.
>
> 설정 옵션을 하나라도 누락하면 메타데이터가 불완전해지며, 다음 단계에서 잘못된 결과가 보고될 수 있습니다.

### 메타데이터 확인

이 명령은 이전 명령으로 생성된 메타데이터를 확인하고, 현재 설정 및 Keycloak 버전과 비교합니다.
새 Keycloak 버전으로 업데이트하는 경우, 이 명령은 새 버전으로 실행해야 합니다.

**이전 배포의 메타데이터를 확인합니다.**

```bash
bin/kc.[sh|bat] update-compatibility check --file=/path/to/file.json
```

> **경고(WARNING):**
> - 이 명령을 실행할 때, 환경 변수나 CLI 인수를 통해 설정된 모든 설정 옵션이 포함되어 있는지 확인하십시오.
> - 올바른 Keycloak 버전이 사용되고 있는지 확인하십시오.
>
> 이 요구 사항을 충족하지 못하면 잘못된 결과가 나타납니다.

명령은 결과를 콘솔에 출력합니다.
예를 들어, 롤링 업데이트가 가능한 경우 다음과 같이 표시됩니다:

**롤링 업데이트 가능 메시지**

```bash
[OK] Rolling Update is available.
```

롤링 업데이트가 불가능한 경우, 명령은 비호환성에 대한 세부 정보를 제공합니다:

**롤링 업데이트 불가 메시지**

```bash
[keycloak] Rolling Update is not available. 'keycloak.version' is incompatible: 26.2.0 -> 26.2.1 (1)
```

1. 이 예시에서 Keycloak 버전 `26.2.0`은 버전 `26.2.1`과 호환되지 않으며 롤링 업데이트가 불가능합니다.

**명령 종료 코드(Command exit code)**

자동화 파이프라인에서 업데이트 유형을 결정하려면 명령의 종료 코드를 활용하십시오:

| Exit Code | Description |
|-----------|-------------|
| `0` | 롤링 업데이트가 가능합니다. |
| `1` | 예기치 않은 오류가 발생했습니다 (예: 메타데이터 파일이 없거나 손상됨). |
| `2` | 잘못된 CLI 옵션입니다. |
| `3` | 롤링 업데이트가 불가능합니다. 새 설정을 적용하기 전에 배포를 종료해야 합니다. |
| `4` | 롤링 업데이트가 불가능합니다. `rolling-updates` 피처가 비활성화되어 있습니다. |

## 롤링 비호환 변경 사항

다음 설정 변경은 "롤링 업데이트가 불가능하다"는 결과 코드를 반환합니다.

### 피처(Features)

#### 항상 재생성(Recreate always)

다음 피처를 활성화하거나 비활성화하면 재생성 업데이트가 필요합니다:

| Feature | Description |
|---------|-------------|
| `multi-site:v1` | 멀티 사이트 지원(Multi-site support) |
| `persistent-user-sessions:v1` | 재시작 및 업그레이드 시 온라인 사용자 세션 영속성 유지(Persistent online user sessions across restarts and upgrades) |

#### 피처 버전 변경 시 재생성(Recreate on feature version change)

다음 피처의 버전을 변경하면 재생성 업데이트가 트리거됩니다:

| Feature | Description |
|---------|-------------|
| `login:v1` | 레거시 로그인 테마(Legacy Login Theme) |
| `login:v2` | 신규 로그인 테마(New Login Theme) |
| `passkeys-conditional-ui-authenticator:v1` | Passkeys 조건부 UI 인증기(Passkeys conditional UI authenticator) |

### 설정 옵션(Configuration options)

다음 CLI 옵션 중 하나의 값을 변경하면 재생성 업데이트가 트리거됩니다:

**Cache**

| Option | Rationale |
|--------|-----------|
| `--cache` | `ispn`과 `local` 설정은 상호 배타적이므로, 하나에서 다른 것으로 변경하면 데이터 손실이 발생합니다. |
| `--cache-config-file` | 설정 파일 변경 시 캐시 또는 트랜스포트 설정이 호환되지 않아 클러스터가 예상대로 형성되지 않을 수 있습니다. |
| `--cache-stack` | 스택 변경 시 롤링 업데이트 중 클러스터가 형성되지 않고 데이터 손실이 발생합니다. |
| `--cache-embedded-mtls-enabled` | TLS 활성화/비활성화 시 롤링 업데이트 중 클러스터가 형성되지 않고 데이터 손실이 발생합니다. |
| `--cache-remote-host` | 새 원격 캐시에 연결하면 이전에 캐시된 데이터가 손실됩니다. |
| `--cache-remote-port` | 새 원격 캐시에 연결하면 이전에 캐시된 데이터가 손실됩니다. |

> **경고(WARNING):** Keycloak은 `--cache-config-file`을 통해 제공된 캐시 설정 파일의 내용 변경을 검증하지 않습니다.
> 이 파일을 변경하는 경우, 새 설정을 사용하는 노드가 이전 설정을 실행하는 노드와 클러스터를 형성할 수 있는지 검토하고 테스트해야 합니다.
> 클러스터가 형성되지 않는 경우, 새 설정으로 마이그레이션하기 전에 이전 설정을 실행하는 Keycloak을 먼저 종료해야 합니다.

**Database**

| Option | Rationale |
|--------|-----------|
| `--db` | 새 데이터베이스 벤더로의 마이그레이션은 데이터 일관성을 보장하기 위해 모든 클러스터 멤버에 적용되어야 합니다. |
| `--db-schema` | 새 데이터베이스 스키마로의 마이그레이션은 데이터 일관성을 보장하기 위해 모든 클러스터 멤버에 적용되어야 합니다. |
| `--db-url-database` | 새 데이터베이스 이름으로의 마이그레이션은 데이터 일관성을 보장하기 위해 모든 클러스터 멤버에 적용되어야 합니다. |
| `--db-url-host` | 데이터 일관성을 보장하기 위해 모든 클러스터 멤버가 동일한 데이터베이스에 연결해야 합니다. |
| `--db-url-port` | 데이터 일관성을 보장하기 위해 모든 클러스터 멤버가 동일한 데이터베이스에 연결해야 합니다. |

## 패치 릴리즈에 대한 롤링 업데이트

동일한 `major.minor` 릴리즈 스트림 내에서 최신 패치 버전으로 업그레이드할 때, Keycloak은 다운타임 없는 롤링 업데이트를 수행할 수 있습니다.

패치 버전 업그레이드의 호환성을 확인하려면 표준 check 명령을 사용하십시오:

```bash
bin/kc.[sh|bat] update-compatibility check --file=/path/to/file.json
```

권장 설정:

- 업그레이드 진행 중에 사용자가 여러 버전의 Keycloak 사이에서 전환되는 것을 방지하려면 로드 밸런서에서 스티키 세션(sticky sessions)을 활성화하십시오. 이 설정이 없으면 사용자가 Account Console 및 Admin UI를 여러 번 새로 고침해야 하는 상황이 발생할 수 있습니다.

롤링 업데이트 중 지원되는 기능:

- 사용자가 OpenID Connect 클라이언트로 로그인 및 로그아웃할 수 있습니다.
- OpenID Connect 클라이언트가 토큰 갱신, 사용자 정보 엔드포인트 조회 등 모든 작업을 수행할 수 있습니다.

알려진 제한 사항:

- 패치 릴리즈에서 Account Console 또는 Admin UI에 변경이 있는 경우, 업그레이드 전 또는 업그레이드 중에 해당 화면을 열었던 사용자는 업그레이드 중이나 이후에 브라우저에서 탐색할 때 오류 메시지가 표시되고 애플리케이션을 다시 로드하라는 안내를 받을 수 있습니다.

## 추가 참고 자료

Keycloak Operator는 위에서 설명한 기능을 사용하여 롤링 업데이트가 가능한지 판단합니다. 자세한 내용은 [Avoiding downtime with rolling updates](https://www.keycloak.org/operator/rolling-updates) 가이드와 `Auto` 전략을 참고하세요.

## 관련 옵션(Relevant options)

|  | *Type* or Values | Default |
|--|-----------------|---------|
| **`features`** (빌드 옵션)<br><br>하나 이상의 피처 세트를 활성화합니다.<br><br>**CLI:** `--features`<br>**Env:** `KC_FEATURES` | `account-api[:v1]`, `account[:v3]`, `admin-api[:v1]`, `admin-fine-grained-authz[:v1,v2]`, `admin[:v2]`, `authorization[:v1]`, `ciba[:v1]`, `cimd[:v1]`, `client-admin-api[:v2]`, `client-auth-federated[:v1]`, `client-policies[:v1]`, `client-secret-rotation[:v1]`, `client-types[:v1]`, `clusterless[:v1]`, `db-tidb[:v1]`, `declarative-ui[:v1]`, `device-flow[:v1]`, `docker[:v1]`, `dpop[:v1]`, `dynamic-scopes[:v1]`, `fips[:v1]`, `hostname[:v2]`, `http-optimized-serializers[:v1]`, `identity-brokering-api[:v1,v2]`, `impersonation[:v1]`, `instagram-broker[:v1]`, `ipa-tuura-federation[:v1]`, `jwt-authorization-grant[:v1]`, `kerberos[:v1]`, `kubernetes-service-accounts[:v1]`, `log-mdc[:v1]`, `login[:v2,v1]`, `logout-all-sessions[:v1]`, `multi-site[:v1]`, `oid4vc-vci-preauth-code[:v1]`, `oid4vc-vci[:v1]`, `openapi[:v1]`, `opentelemetry-logs[:v1]`, `opentelemetry-metrics[:v1]`, `opentelemetry[:v1]`, `organization[:v1]`, `par[:v1]`, `passkeys-conditional-ui-authenticator[:v1]`, `passkeys[:v1]`, `persistent-user-sessions[:v1]`, `preview`, `quick-theme[:v1]`, `recovery-codes[:v1]`, `resource-indicators[:v1]`, `rolling-updates[:v1,v2]`, `scim-api[:v1]`, `scripts[:v1]`, `spiffe[:v1]`, `step-up-authentication-saml[:v1]`, `step-up-authentication[:v1]`, `token-exchange-external-internal[:v2]`, `token-exchange-standard[:v2]`, `token-exchange[:v1]`, `transient-users[:v1]`, `update-email[:v1]`, `user-event-metrics[:v1]`, `web-authn[:v1]`, `workflows[:v1]` |  |
| **`features-disabled`** (빌드 옵션)<br><br>하나 이상의 피처 세트를 비활성화합니다.<br><br>**CLI:** `--features-disabled`<br>**Env:** `KC_FEATURES_DISABLED` | `account`, `account-api`, `admin`, `admin-api`, `admin-fine-grained-authz`, `authorization`, `ciba`, `cimd`, `client-admin-api`, `client-auth-federated`, `client-policies`, `client-secret-rotation`, `client-types`, `clusterless`, `db-tidb`, `declarative-ui`, `device-flow`, `docker`, `dpop`, `dynamic-scopes`, `fips`, `http-optimized-serializers`, `identity-brokering-api`, `impersonation`, `instagram-broker`, `ipa-tuura-federation`, `jwt-authorization-grant`, `kerberos`, `kubernetes-service-accounts`, `log-mdc`, `login`, `logout-all-sessions`, `multi-site`, `oid4vc-vci`, `oid4vc-vci-preauth-code`, `openapi`, `opentelemetry`, `opentelemetry-logs`, `opentelemetry-metrics`, `organization`, `par`, `passkeys`, `passkeys-conditional-ui-authenticator`, `persistent-user-sessions`, `preview`, `quick-theme`, `recovery-codes`, `resource-indicators`, `scim-api`, `scripts`, `spiffe`, `step-up-authentication`, `step-up-authentication-saml`, `token-exchange`, `token-exchange-external-internal`, `token-exchange-standard`, `transient-users`, `update-email`, `user-event-metrics`, `web-authn`, `workflows` |  |
