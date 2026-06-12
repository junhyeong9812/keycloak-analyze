---
source: https://www.keycloak.org/server/bootstrap-admin-recovery
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 관리자 계정 부트스트랩 및 복구
> 원문 제목(EN): Bootstrapping and recovering an admin account
> 원문: https://www.keycloak.org/server/bootstrap-admin-recovery

임시 관리자 계정을 생성하여 Keycloak을 부트스트랩(bootstrap)하고 접근 권한을 복구합니다.

## 임시 관리자 계정

아래에 설명된 방법 중 하나를 사용하여 생성된 사용자 또는 서비스 관리자 계정은 **임시(temporary)** 계정입니다. 이 계정은 영구적이고 보다 안전한 관리자 접근 권한을 확보하는 데 필요한 작업을 수행하는 동안에만 존재해야 합니다. 이후에는 계정을 수동으로 삭제해야 합니다. 관리 콘솔(Administration Console)의 경고 배너, 레이블, 로그 메시지 등 다양한 UI/UX 요소를 통해 Keycloak 관리자에게 해당 계정이 임시 계정임을 알립니다.

## Keycloak 시작 시 임시 관리자 계정 부트스트랩

Keycloak의 `start` 및 `start-dev` 명령은 임시 관리자 사용자와 관리자 서비스 계정(service account)을 모두 부트스트랩하는 옵션을 지원합니다. 이 옵션들은 표준 구성(configuration) 옵션이므로, 환경 변수나 CLI 파라미터 등 [구성 소스](https://www.keycloak.org/server/configuration#_configuring_sources_for_keycloak)에서 지정할 수 있습니다. 예를 들어, 다음 예시는 `start` 및 `start-dev` 명령에 CLI 파라미터를 사용하여 각각 임시 관리자 사용자와 관리자 서비스 계정을 부트스트랩하는 방법을 보여줍니다:

```bash
bin/kc.[sh|bat] start --bootstrap-admin-username tmpadm --bootstrap-admin-password pass
```

```bash
bin/kc.[sh|bat] start-dev --bootstrap-admin-client-id tmpadm --bootstrap-admin-client-secret secret
```

사용자 이름 또는 클라이언트 ID 값은 생략할 수 있습니다. 자세한 내용은 아래의 [기본값](#기본값) 섹션을 참조하십시오.

이 옵션들의 목적은 오직 임시 관리자 계정을 부트스트랩하는 것입니다. 이 계정들은 master 렐름(realm)이 아직 존재하지 않는 Keycloak 서버의 최초 시작 시에만 생성됩니다. 계정은 항상 master 렐름에 생성됩니다. 분실된 관리자 접근 권한을 복구하려면 아래 섹션에 설명된 전용 명령을 사용하십시오.

## 전용 명령을 사용한 관리자 사용자 또는 서비스 계정 부트스트랩

`bootstrap-admin` 명령은 Keycloak 최초 시작 이전에도 실행할 수 있습니다. 단, 이 명령을 사용하기 전에 모든 Keycloak 노드를 중지해야 합니다. 이 명령을 실행하면 초기 master 렐름 생성이 트리거되므로, 나중에 서버를 처음 시작할 때 관리자 사용자 및 서비스 계정을 부트스트랩하는 시작 옵션은 무시됩니다.

또한, 전용 명령은 Keycloak 서버가 시작될 때 사용하는 것과 동일한 옵션(예: `db` 옵션)으로 실행하는 것을 강력히 권장합니다.

[Keycloak 구성](https://www.keycloak.org/server/configuration)에 설명된 대로 `build` 명령으로 최적화된 버전의 Keycloak을 빌드한 경우, `--optimized` 명령줄 옵션을 사용하면 Keycloak이 빌드 확인을 건너뛰어 더 빠른 시작 시간을 얻을 수 있습니다.
이렇게 할 때는 명령줄에서 빌드 타임 옵션을 제거하고 런타임 옵션만 유지하십시오.

> **참고(NOTE):** `--optimized`를 사용하지 않는 경우, `bootstrap-admin` 명령이 암묵적으로 최적화된 빌드를 생성하거나 업데이트할 수 있다는 점에 유의하십시오. 서버 인스턴스와 동일한 머신에서 명령을 실행하는 경우, 이로 인해 서버의 다음 시작에 영향을 미칠 수 있습니다.

### 관리자 사용자 생성

임시 관리자 사용자를 생성하려면 다음 명령을 실행하십시오:

```bash
bin/kc.[sh|bat] bootstrap-admin user
```

다른 파라미터가 지정되지 않고 해당 환경 변수도 설정되지 않은 경우, 필요한 정보를 입력하라는 프롬프트가 표시됩니다. 기본값을 사용하려면 사용자 이름 값을 생략할 수 있습니다. 자세한 내용은 아래의 [기본값](#기본값) 및 [환경 변수](#환경-변수) 섹션을 참조하십시오.

또는 파라미터를 명령에 직접 지정할 수 있습니다:

```bash
bin/kc.[sh|bat] bootstrap-admin user --username tmpadm --password:env PASS_VAR
```

이 명령은 사용자 이름 `tmpadm`과 환경 변수에서 가져온 비밀번호로 임시 관리자 사용자를 생성합니다.

### 서비스 계정 생성

자동화된 시나리오에서는 임시 관리자 서비스 계정이 임시 관리자 사용자보다 더 적합한 대안이 될 수 있습니다.

임시 관리자 서비스 계정을 생성하려면 다음 명령을 실행하십시오:

```bash
bin/kc.[sh|bat] bootstrap-admin service
```

마찬가지로, 해당 환경 변수나 추가 파라미터가 설정되지 않은 경우 필요한 정보를 입력하라는 프롬프트가 표시됩니다. 기본값을 사용하려면 클라이언트 ID 값을 생략할 수 있습니다. 자세한 내용은 아래의 [기본값](#기본값) 및 [환경 변수](#환경-변수) 섹션을 참조하십시오.

또는 파라미터를 명령에 직접 지정할 수 있습니다:

```bash
bin/kc.[sh|bat] bootstrap-admin service --client-id tmpclient --client-secret:env=SECRET_VAR
```

이 명령은 클라이언트 ID `tmpclient`와 환경 변수에서 가져온 시크릿(secret)으로 임시 관리자 서비스 계정을 생성합니다.

## 보안이 강화된 렐름에 대한 접근 권한 재획득

렐름에 패스워드리스(passwordless), OTP, 또는 기타 고급 인증 방법이 적용되어 있고 관리자 접근 권한을 분실한 경우, 렐름에 대한 분실된 관리자 접근 권한을 복구하기 위해 관리자 서비스 계정을 생성해야 합니다. 서비스 계정이 생성된 후에는 모든 필요한 작업을 수행하기 위해 Keycloak 인스턴스에 대한 인증이 필요합니다:

```bash
bin/kcadm.[sh|bat] config credentials --server http://localhost:8080 --realm master --client <service_account_client_name> --secret <service_account_secret>
```

다음으로, `credentialId`를 검색합니다. 이 예시에서는 OTP 자격 증명(credential)이 관련된 항목입니다. 다음 명령을 사용하여 `CredentialRepresentation` 객체 배열을 가져오고 `type`이 `otp`로 설정된 항목을 찾습니다:

```bash
bin/kcadm.[sh|bat] get users/{userId}/credentials -r {realm-name}
```

마지막으로, 검색된 ID를 사용하여 고급 인증 방법(이 경우 OTP)을 제거할 수 있습니다:

```bash
bin/kcadm.[sh|bat] delete users/{userId}/credentials/{credentialId} -r {realm-name}
```

## 기본값

시작 옵션과 전용 명령 시나리오 모두에서, 사용자 이름과 클라이언트 ID는 선택 사항이며, 사용자 및 서비스 계정 모두 기본값으로 `temp-admin`이 사용됩니다.

## 파라미터 프롬프트 비활성화

파라미터에 대한 프롬프트를 비활성화하려면 `--no-prompt` 파라미터를 사용할 수 있습니다. 예를 들어:

```bash
bin/kc.[sh|bat] bootstrap-admin user --username tmpadm --no-prompt
```

해당 환경 변수가 설정되지 않은 경우, 필수 비밀번호 파라미터가 누락되었다는 오류 메시지와 함께 명령이 실패합니다.

`--no-prompt` 파라미터는 사용자 이름 또는 클라이언트 ID를 생략해야 하는 경우에 유용합니다. 예를 들어:

```bash
bin/kc.[sh|bat] bootstrap-admin user --password:env PASS_VAR --no-prompt
```

이 명령은 확인 프롬프트 없이 기본 사용자 이름으로 임시 관리자 사용자를 생성합니다. 자세한 내용은 위의 [기본값](#기본값) 섹션을 참조하십시오.

## 환경 변수

`bootstrap-admin user` 명령의 경우, 사용자 이름과 비밀번호 모두 환경 변수로 선택적으로 설정할 수 있습니다:

```bash
bin/kc.[sh|bat] bootstrap-admin user --username:env <YourUsernameEnv> --password:env <YourPassEnv>
```

`bootstrap-admin service` 명령의 경우, 클라이언트 ID는 선택 사항이며 기본값은 `temp-admin`이고, 클라이언트 시크릿은 환경 변수로 설정해야 합니다:

```bash
bin/kc.[sh|bat] bootstrap-admin service --client-id:env <YourClientIdEnv> --client-secret:env <YourSecretEnv>
```
