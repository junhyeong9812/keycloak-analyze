---
source: https://www.keycloak.org/getting-started/getting-started-zip
keycloak_version: 26.6.2
translated: 2026-06-03
category: getting-started
---

# OpenJDK
> 원문 제목(EN): OpenJDK
> 원문: https://www.keycloak.org/getting-started/getting-started-zip

물리 서버 또는 가상 서버에서 Keycloak을 시작합니다.

## 시작하기 전에

머신 또는 컨테이너 플랫폼이 원하는 Keycloak 사용량에 충분한 메모리와 CPU를 제공할 수 있는지 확인합니다.
프로덕션 환경에서의 사이징(sizing) 시작 방법에 대한 자세한 내용은 [CPU 및 메모리 리소스 사이징 개념](https://www.keycloak.org/high-availability/single-cluster/concepts-memory-and-cpu-sizing)을 참조하십시오.

[OpenJDK 25](https://openjdk.java.net/)가 설치되어 있는지 확인합니다.

## Keycloak 다운로드

Keycloak 웹사이트에서 [keycloak-26.6.2.zip](https://github.com/keycloak/keycloak/releases/download/26.6.2/keycloak-26.6.2.zip)을 다운로드하고 압축을 해제합니다.

이 파일의 압축을 해제하면 `keycloak-26.6.2`라는 이름의 디렉토리가 생성됩니다.

## Keycloak 시작

1. 터미널을 열고 `keycloak-26.6.2` 디렉토리로 이동합니다.

2. 다음 명령을 입력합니다:

   - Linux에서 실행:

     ```bash
     bin/kc.sh start-dev
     ```

   - Windows에서 실행:

     ```bash
     bin\kc.bat start-dev
     ```

`start-dev` 옵션을 사용하면 Keycloak이 개발 모드(development mode)로 시작됩니다. 이 모드에서는 Keycloak을 처음 사용해보고 빠르게 실행할 수 있습니다. 이 모드는 새로운 Keycloak 테마 개발 등 개발자에게 편리한 기본 설정을 제공합니다.

> **경고(WARNING):** 기본적으로 Windows Subsystem For Linux의 개발 모드에서 Keycloak 서버는 모든 네트워크 주소(`0.0.0.0`)에 바인딩됩니다. 이는 Keycloak 인스턴스가 로컬 머신뿐만 아니라 네트워크의 다른 머신에서도 접근 가능할 수 있음을 의미합니다.

## 관리자 사용자 생성

Keycloak에는 기본 관리자 사용자가 없습니다. Keycloak을 시작하기 전에 관리자 사용자를 생성해야 합니다.

1. [http://localhost:8080/](http://localhost:8080/)을 엽니다.
2. 원하는 사용자 이름과 비밀번호로 양식을 작성합니다.

## 관리자 콘솔에 로그인

1. [Keycloak 관리자 콘솔](http://localhost:8080/admin)로 이동합니다.
2. 이전에 생성한 사용자 이름과 비밀번호로 로그인합니다.

## 렐름(realm) 생성

Keycloak에서 렐름(realm)은 테넌트(tenant)와 동일합니다. 각 렐름을 통해 관리자는 애플리케이션과 사용자의 격리된 그룹을 만들 수 있습니다. 처음에 Keycloak에는 `master`라는 단일 렐름이 포함되어 있습니다. 이 렐름은 Keycloak 관리에만 사용하고 애플리케이션 관리에는 사용하지 마십시오.

다음 단계를 따라 첫 번째 렐름을 생성합니다.

1. [Keycloak 관리자 콘솔](http://localhost:8080/admin)을 엽니다.
2. 왼쪽 열에서 **Manage realms**를 클릭합니다.
3. **Create realm**을 클릭합니다.
4. **Realm name** 필드에 `myrealm`을 입력합니다.
5. **Create**를 클릭합니다.

![Add realm](https://www.keycloak.org/resources/images/guides/add-realm.png)

*그림 1. 렐름 추가*

## 사용자 생성

처음에는 렐름에 사용자가 없습니다. 다음 단계를 따라 사용자를 생성합니다:

1. **Current realm** 옆에 **myrealm** 렐름이 표시되어 있는지 확인합니다.
2. 왼쪽 메뉴에서 **Users**를 클릭합니다.
3. **Create new user**를 클릭합니다.
4. 다음 값으로 양식을 작성합니다:
   - **Username**: `myuser`
   - **First name**: 원하는 이름
   - **Last name**: 원하는 성
5. **Create**를 클릭합니다.

![Create user](https://www.keycloak.org/resources/images/guides/add-user.png)

*그림 2. 사용자 생성*

이 사용자가 로그인하려면 비밀번호가 필요합니다. 초기 비밀번호를 설정하려면:

1. 페이지 상단의 **Credentials**를 클릭합니다.
2. **Set password** 양식에 비밀번호를 입력합니다.
3. 사용자가 첫 로그인 시 비밀번호를 업데이트하지 않아도 되도록 **Temporary**를 **Off**로 전환합니다.

![Set password](https://www.keycloak.org/resources/images/guides/set-password.png)

*그림 3. 비밀번호 설정*

## 계정 콘솔에 로그인

이제 계정 콘솔(Account Console)에 로그인하여 이 사용자가 올바르게 구성되었는지 확인할 수 있습니다.

1. [Keycloak 계정 콘솔](http://localhost:8080/realms/myrealm/account)을 엽니다.
2. `myuser`와 이전에 생성한 비밀번호로 로그인합니다.

계정 콘솔의 사용자로서 프로필 수정, 이중 인증(two-factor authentication) 추가, ID 공급자(identity provider) 계정 연결 등 자신의 계정을 관리할 수 있습니다.

![Keycloak Account Console](https://www.keycloak.org/resources/images/guides/account-console.png)

## 첫 번째 애플리케이션 보안 적용

첫 번째 애플리케이션을 보안 적용하려면 먼저 Keycloak 인스턴스에 애플리케이션을 등록합니다:

1. [Keycloak 관리자 콘솔](http://localhost:8080/admin)을 엽니다.
2. **Current realm** 옆의 **myrealm**을 클릭합니다.
3. **Clients**를 클릭합니다.
4. **Create client**를 클릭합니다.
5. 다음 값으로 양식을 작성합니다:
   - **Client type**: `OpenID Connect`
   - **Client ID**: `myclient`

   ![Add client](https://www.keycloak.org/resources/images/guides/add-client-1.png)

   *그림 4. 클라이언트 추가*

6. **Next**를 클릭합니다.
7. **Standard flow**가 활성화되어 있는지 확인합니다.
8. **Next**를 클릭합니다.
9. **Login settings** 아래에서 다음 변경을 수행합니다:
   - **Valid redirect URIs**를 `https://www.keycloak.org/app/*`으로 설정합니다.
   - **Web origins**를 `https://www.keycloak.org`으로 설정합니다.
10. **Save**를 클릭합니다.

![Update client](https://www.keycloak.org/resources/images/guides/add-client-2.png)

*그림 5. 클라이언트 업데이트*

클라이언트가 성공적으로 생성되었는지 확인하려면 [Keycloak 웹사이트](https://www.keycloak.org/app/)의 SPA 테스트 애플리케이션을 사용할 수 있습니다.

1. [https://www.keycloak.org/app/](https://www.keycloak.org/app/)을 엽니다.
2. **Save**를 클릭하여 기본 구성을 사용합니다.
3. **Sign in**을 클릭하여 이전에 시작한 Keycloak 서버를 사용해 이 애플리케이션에 인증합니다.

## 다음 단계

Keycloak을 프로덕션 환경에서 실행하기 전에 다음 작업을 고려하십시오:

- PostgreSQL과 같은 프로덕션 준비가 된 데이터베이스로 전환합니다.
- 자체 인증서로 SSL을 구성합니다.
- 관리자 비밀번호를 더 안전한 비밀번호로 변경합니다.

자세한 내용은 [서버 가이드](https://www.keycloak.org/guides#server)를 참조하십시오.
