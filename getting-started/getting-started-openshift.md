---
source: https://www.keycloak.org/getting-started/getting-started-openshift
keycloak_version: 26.6.2
translated: 2026-06-03
category: getting-started
---

# OpenShift
> 원문 제목(EN): OpenShift
> 원문: https://www.keycloak.org/getting-started/getting-started-openshift

OpenShift에서 Keycloak을 시작해보세요.

## 시작하기 전에

사용하려는 Keycloak의 용도에 맞게 머신 또는 컨테이너 플랫폼이 충분한 메모리와 CPU를 제공할 수 있는지 확인하세요. 운영 환경 규모 산정을 시작하는 방법은 [CPU 및 메모리 리소스 규모 산정 개념](https://www.keycloak.org/high-availability/single-cluster/concepts-memory-and-cpu-sizing)을 참조하세요.

1. [Red Hat Code Ready Containers](https://code-ready.github.io/crc/)를 설치하고, 문서의 단계에 따라 로컬 OpenShift 클러스터를 설치합니다.

2. 다음 명령을 입력하여 클러스터가 정상 동작하는지 확인합니다:

   ```bash
   crc status
   ```

3. 클러스터가 동작 중인지 확인하려면 다음과 유사한 출력을 확인합니다.

   ```
   CRC VM:          Running
   OpenShift:       Running
   ...
   ```

4. `developer` 사용자로 로그인합니다:

   ```bash
   oc login -u developer -p developer
   ```

5. 다음 명령을 입력하여 `keycloak`이라는 프로젝트를 생성합니다:

   ```bash
   oc new-project keycloak
   ```

## Keycloak 시작

1. 프로젝트에서 Keycloak 서버를 시작하려면 다음 명령을 입력합니다:

   ```bash
   oc process -f https://raw.githubusercontent.com/keycloak/keycloak-quickstarts/refs/heads/main/openshift/keycloak.yaml \
       -p KC_BOOTSTRAP_ADMIN_USERNAME=admin \
       -p KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
       -p NAMESPACE=keycloak \
   | oc create -f -
   ```

   이 예시에서 사용자 이름과 비밀번호는 `admin`입니다.

2. 위 명령이 완료되면, 다음과 유사한 메시지를 확인합니다:

   ```bash
   service/keycloak created
   route.route.openshift.io/keycloak created
   deploymentconfig.apps.openshift.io/keycloak created.
   ```

   이 시점에서 OpenShift는 Keycloak 파드(pod) 및 관련 리소스를 프로비저닝합니다. 이 과정에서 OpenShift는 Keycloak 서버 이미지를 풀(pull)하려고 시도합니다. 이 작업은 네트워크 연결 상태에 따라 다소 시간이 걸릴 수 있습니다.

3. Keycloak이 프로비저닝되었는지 확인하려면 다음 명령을 실행합니다:

   ```bash
   oc get pods
   ```

4. 잠시 후, 파드가 준비 완료되었음을 나타내는 다음과 유사한 메시지를 확인합니다:

   ```bash
   NAME                READY     STATUS      RESTARTS   AGE
   keycloak-1-deploy   0/1       Completed   0          1h
   keycloak-1-l9kdx    1/1       Running     0          1h
   ```

5. 서버가 프로비저닝되면, 다음 명령을 입력하여 Keycloak URL을 확인합니다:

   ```bash
   KEYCLOAK_URL=https://$(oc get route keycloak --template='{{ .spec.host }}') &&
   echo "" &&
   echo "Keycloak:                 $KEYCLOAK_URL" &&
   echo "Keycloak Admin Console:   $KEYCLOAK_URL/admin" &&
   echo "Keycloak Account Console: $KEYCLOAK_URL/realms/myrealm/account" &&
   echo ""
   ```

> **참고(NOTE):** 서버 레플리카(replica)를 두 개 이상 사용하려면 [스케일링(Scaling)](https://www.keycloak.org/getting-started/getting-started-scaling-and-tuning#horizontal-scaling) 가이드를 참조하세요.

이 URL들은 이 가이드 전반에 걸쳐 필요하므로 기억해 두세요. 계정 콘솔의 URL은 영역(realm)을 먼저 생성해야 하므로 지금은 동작하지 않습니다.

## 관리자 콘솔 로그인

1. Keycloak 관리자 콘솔(Admin Console)로 이동합니다.

2. 앞에서 생성한 사용자 이름과 비밀번호로 로그인합니다.

## 영역(Realm) 생성

Keycloak에서 영역(realm)은 테넌트(tenant)와 동일한 개념입니다. 각 영역은 관리자가 애플리케이션과 사용자의 격리된 그룹을 생성할 수 있게 합니다. 처음에는 Keycloak에 `master`라는 단일 영역이 포함되어 있습니다. 이 영역은 Keycloak 자체를 관리하는 목적으로만 사용하고, 애플리케이션 관리에는 사용하지 마세요.

다음 단계에 따라 첫 번째 영역을 생성합니다.

1. Keycloak 관리자 콘솔을 엽니다.

2. 왼쪽 열에서 **Manage realms**를 클릭합니다.

3. **Create realm**을 클릭합니다.

4. **Realm name** 필드에 `myrealm`을 입력합니다.

5. **Create**를 클릭합니다.

![Add realm](https://www.keycloak.org/resources/images/guides/add-realm.png)
*그림 1. 영역 추가*

## 사용자 생성

처음에는 영역에 사용자가 없습니다. 다음 단계에 따라 사용자를 생성합니다:

1. **Current realm** 옆에 **myrealm** 영역이 선택되어 있는지 확인합니다.

2. 왼쪽 메뉴에서 **Users**를 클릭합니다.

3. **Create new user**를 클릭합니다.

4. 다음 값으로 폼을 작성합니다:
   - **Username**: `myuser`
   - **First name**: 원하는 이름
   - **Last name**: 원하는 성

5. **Create**를 클릭합니다.

![Create user](https://www.keycloak.org/resources/images/guides/add-user.png)
*그림 2. 사용자 생성*

이 사용자가 로그인하려면 비밀번호가 필요합니다. 초기 비밀번호를 설정하려면:

1. 페이지 상단의 **Credentials**를 클릭합니다.

2. **Set password** 폼에 비밀번호를 입력합니다.

3. **Temporary**를 **Off**로 전환하여 사용자가 첫 로그인 시 비밀번호를 변경하지 않아도 되도록 합니다.

![Set password](https://www.keycloak.org/resources/images/guides/set-password.png)
*그림 3. 비밀번호 설정*

## 계정 콘솔(Account Console) 로그인

이제 계정 콘솔에 로그인하여 이 사용자가 올바르게 구성되었는지 확인할 수 있습니다.

1. Keycloak 계정 콘솔을 엽니다.

2. `myuser`와 앞에서 생성한 비밀번호로 로그인합니다.

계정 콘솔의 사용자는 프로필 수정, 이중 인증(two-factor authentication) 추가, 아이덴티티 공급자(identity provider) 계정 연결 등 계정을 관리할 수 있습니다.

![Keycloak Account Console](https://www.keycloak.org/resources/images/guides/account-console.png)

## 첫 번째 애플리케이션 보호

첫 번째 애플리케이션을 보호하려면 먼저 애플리케이션을 Keycloak 인스턴스에 등록합니다:

1. Keycloak 관리자 콘솔을 엽니다.

2. **Current realm** 옆의 **myrealm**을 클릭합니다.

3. **Clients**를 클릭합니다.

4. **Create client**를 클릭합니다.

5. 다음 값으로 폼을 작성합니다:
   - **Client type**: `OpenID Connect`
   - **Client ID**: `myclient`

   ![Add client](https://www.keycloak.org/resources/images/guides/add-client-1.png)
   *그림 4. 클라이언트 추가*

6. **Next**를 클릭합니다.

7. **Standard flow**가 활성화되어 있는지 확인합니다.

8. **Next**를 클릭합니다.

9. **Login settings** 아래에서 다음과 같이 변경합니다:
   - **Valid redirect URIs**를 `https://www.keycloak.org/app/*`로 설정합니다.
   - **Web origins**를 `https://www.keycloak.org`로 설정합니다.

10. **Save**를 클릭합니다.

![Update client](https://www.keycloak.org/resources/images/guides/add-client-2.png)
*그림 5. 클라이언트 업데이트*

클라이언트가 성공적으로 생성되었는지 확인하려면 [Keycloak 웹사이트](https://www.keycloak.org/app/)의 SPA 테스트 애플리케이션을 사용할 수 있습니다.

1. https://www.keycloak.org/app/ 을 엽니다.

2. `Keycloak URL`을 Keycloak 인스턴스의 URL로 변경합니다.

3. **Save**를 클릭합니다.

4. **Sign in**을 클릭하여 앞서 시작한 Keycloak 서버를 통해 이 애플리케이션에 인증합니다.

## 다음 단계

Keycloak을 운영 환경에서 실행하기 전에 다음 작업들을 고려하세요:

- PostgreSQL 같은 운영 환경에 적합한 데이터베이스로 전환합니다.
- 자체 인증서로 SSL을 구성합니다.
- 관리자 비밀번호를 보다 안전한 비밀번호로 변경합니다.

자세한 내용은 [서버 가이드](https://www.keycloak.org/guides#server)를 참조하세요.
