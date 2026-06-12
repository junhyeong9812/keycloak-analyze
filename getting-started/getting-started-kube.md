---
source: https://www.keycloak.org/getting-started/getting-started-kube
keycloak_version: 26.6.2
translated: 2026-06-03
category: getting-started
---

# Kubernetes
> 원문 제목(EN): Kubernetes
> 원문: https://www.keycloak.org/getting-started/getting-started-kube

Kubernetes에서 Keycloak을 시작합니다.

## 시작하기 전에

머신 또는 컨테이너 플랫폼이 원하는 Keycloak 사용 방식에 맞게 충분한 메모리와 CPU를 제공할 수 있는지 확인하세요.
프로덕션 환경의 크기 조정을 시작하는 방법에 대한 자세한 내용은 [CPU 및 메모리 리소스 크기 조정 개념](https://www.keycloak.org/high-availability/single-cluster/concepts-memory-and-cpu-sizing)을 참조하세요.

Minikube가 설치되어 있는지 확인하고, 가급적 Ingress 애드온(addon)이 활성화된 상태여야 합니다.

Ingress 애드온이 활성화되어 있는지 확인하려면 다음 명령을 입력하세요:

```bash
minikube addons list
```

Ingress 애드온이 활성화되지 않은 경우, 다음 명령을 입력하여 활성화하세요:

```bash
minikube addons enable ingress
```

## Keycloak 시작

Keycloak QuickStarts 저장소에는 Kubernetes에 Keycloak을 배포하는 데 도움이 되는 예제 파일들이 포함되어 있습니다.

첫 번째 단계로, 다음 명령을 입력하여 Keycloak StatefulSet과 서비스(service)를 생성하세요:

```bash
kubectl create -f https://raw.githubusercontent.com/keycloak/keycloak-quickstarts/refs/heads/main/kubernetes/keycloak.yaml
```

이 명령은 Kubernetes에서 Keycloak을 시작하고, 사용자 이름 `admin`과 비밀번호 `admin`으로 초기 관리자 사용자를 생성합니다.

> **참고(NOTE):** 서버 레플리카(replica)를 두 개 이상 원하는 경우, [스케일링(Scaling)](https://www.keycloak.org/getting-started/getting-started-scaling-and-tuning#horizontal-scaling) 가이드를 참조하세요.

### Ingress 애드온이 활성화된 경우 Keycloak 접근

이제 다음 명령을 입력하여 Keycloak에 대한 Ingress를 생성하세요:

```bash
wget -q -O - https://raw.githubusercontent.com/keycloak/keycloak-quickstarts/refs/heads/main/kubernetes/keycloak-ingress.yaml | \
sed "s/KEYCLOAK_HOST/keycloak.$(minikube ip).nip.io/" | \
kubectl create -f -
```

`wget`과 `sed`를 사용할 수 없는 경우, 파일을 직접 다운로드하고 `KEYCLOAK_HOST`를 `keycloak.<minikube ip address>.nip.io`로 수동으로 교체하세요.

다음 명령을 입력하여 Keycloak URL을 확인하세요:

```bash
KEYCLOAK_URL=https://keycloak.$(minikube ip).nip.io &&
echo "" &&
echo "Keycloak:                 $KEYCLOAK_URL" &&
echo "Keycloak Admin Console:   $KEYCLOAK_URL/admin" &&
echo "Keycloak Account Console: $KEYCLOAK_URL/realms/myrealm/account" &&
echo ""
```

### Ingress 없이 Keycloak 접근

Ingress 애드온이 활성화되지 않은 경우, 별도의 셸(shell)에서 다음 명령을 입력하세요:

```bash
minikube tunnel
```

이제 다음 URL을 통해 Keycloak에 접근할 수 있습니다:

```bash
KEYCLOAK_URL=http://$(minikube ip):$(kubectl get services/keycloak -o go-template='{{(index .spec.ports 0).nodePort}}') &&
echo "" &&
echo "Keycloak:                 $KEYCLOAK_URL" &&
echo "Keycloak Admin Console:   $KEYCLOAK_URL/admin" &&
echo "Keycloak Account Console: $KEYCLOAK_URL/realms/myrealm/account" &&
echo ""
```

이 URL들을 기억해 두세요. 이 가이드의 지침을 따라가면서 필요하게 됩니다. 계정 콘솔(Account Console)의 URL은 아직 동작하지 않으며, 렐름(realm)을 먼저 생성해야 합니다.

## 관리자 콘솔에 로그인

1. Keycloak 관리자 콘솔(Admin Console)로 이동합니다.
2. 앞서 생성한 사용자 이름과 비밀번호로 로그인합니다.

## 렐름 생성

Keycloak에서 렐름(realm)은 테넌트(tenant)와 동일합니다. 각 렐름은 관리자가 애플리케이션과 사용자의 독립된 그룹을 생성할 수 있도록 합니다. 처음에 Keycloak은 `master`라는 단일 렐름을 포함합니다. 이 렐름은 Keycloak 관리 전용으로만 사용하고, 어떠한 애플리케이션 관리에도 사용하지 마세요.

다음 단계에 따라 첫 번째 렐름을 생성하세요.

1. Keycloak 관리자 콘솔을 엽니다.
2. 왼쪽 열에서 **Manage realms**를 클릭합니다.
3. **Create realm**을 클릭합니다.
4. **Realm name** 필드에 `myrealm`을 입력합니다.
5. **Create**를 클릭합니다.

![Add realm](https://www.keycloak.org/resources/images/guides/add-realm.png)

*그림 1. 렐름 추가*

## 사용자 생성

처음에 렐름에는 사용자가 없습니다. 다음 단계에 따라 사용자를 생성하세요:

1. **Current realm** 옆에 **myrealm** 렐름에 있는지 확인합니다.
2. 왼쪽 메뉴에서 **Users**를 클릭합니다.
3. **Create new user**를 클릭합니다.
4. 다음 값으로 폼을 작성합니다:
   - **Username**: `myuser`
   - **First name**: 임의의 이름
   - **Last name**: 임의의 성
5. **Create**를 클릭합니다.

![Create user](https://www.keycloak.org/resources/images/guides/add-user.png)

*그림 2. 사용자 생성*

이 사용자는 로그인하기 위한 비밀번호가 필요합니다. 초기 비밀번호를 설정하려면:

1. 페이지 상단의 **Credentials**를 클릭합니다.
2. **Set password** 폼에 비밀번호를 입력합니다.
3. **Temporary**를 **Off**로 전환하여 사용자가 첫 번째 로그인 시 이 비밀번호를 변경하지 않아도 되도록 합니다.

![Set password](https://www.keycloak.org/resources/images/guides/set-password.png)

*그림 3. 비밀번호 설정*

## 계정 콘솔에 로그인

이제 계정 콘솔(Account Console)에 로그인하여 이 사용자가 올바르게 구성되었는지 확인할 수 있습니다.

1. Keycloak 계정 콘솔을 엽니다.
2. `myuser`와 앞서 생성한 비밀번호로 로그인합니다.

계정 콘솔의 사용자로서 프로필 수정, 이중 인증(two-factor authentication) 추가, ID 공급자(identity provider) 계정 연결 등을 포함한 계정을 관리할 수 있습니다.

![Keycloak Account Console](https://www.keycloak.org/resources/images/guides/account-console.png)

## 첫 번째 애플리케이션 보호

첫 번째 애플리케이션을 보호하려면, 먼저 Keycloak 인스턴스에 애플리케이션을 등록합니다:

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
9. **Login settings** 아래에서 다음을 변경합니다:
   - **Valid redirect URIs**를 `https://www.keycloak.org/app/*`으로 설정합니다.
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

Keycloak을 프로덕션 환경에서 실행하기 전에 다음 작업을 고려하세요:

- PostgreSQL과 같은 프로덕션 준비가 된 데이터베이스로 전환합니다.
- 자체 인증서로 SSL을 구성합니다.
- 관리자 비밀번호를 더 안전한 비밀번호로 변경합니다.

자세한 내용은 [서버 가이드](https://www.keycloak.org/guides#server)를 참조하세요.
