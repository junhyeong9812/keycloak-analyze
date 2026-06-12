---
source: https://www.keycloak.org/securing-apps/client-registration-cli
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# CLI를 이용한 클라이언트 등록 자동화
> 원문 제목(EN): Automating client registration with the CLI
> 원문: https://www.keycloak.org/securing-apps/client-registration-cli

클라이언트 등록 CLI(Client Registration CLI)는 애플리케이션 개발자가 Keycloak과 연동할 때 셀프 서비스 방식으로 새 클라이언트를 구성할 수 있도록 제공되는 명령줄 인터페이스(CLI) 도구입니다. Keycloak 클라이언트 등록 REST 엔드포인트와 상호작용하기 위해 특별히 설계되었습니다.

Keycloak을 사용하는 모든 애플리케이션은 클라이언트 구성을 생성하거나 획득해야 합니다. 일반적으로 고유한 호스트 이름에서 호스팅되는 각각의 새 애플리케이션마다 새 클라이언트를 구성합니다. 애플리케이션이 Keycloak과 상호작용할 때, 애플리케이션은 클라이언트 ID로 자신을 식별하며, Keycloak은 이를 통해 로그인 페이지, 싱글 사인온(SSO) 세션 관리 및 기타 서비스를 제공합니다.

클라이언트 등록 CLI를 사용하면 명령줄에서 애플리케이션 클라이언트를 구성할 수 있으며, 쉘 스크립트에서도 활용할 수 있습니다.

특정 사용자가 `Client Registration CLI`를 사용할 수 있도록 하려면, Keycloak 관리자가 일반적으로 Admin Console을 사용하여 적절한 역할을 가진 새 사용자를 구성하거나, 클라이언트 등록 REST API에 대한 접근 권한을 부여하는 새 클라이언트 및 클라이언트 시크릿을 구성합니다.

## 클라이언트 등록 CLI에서 사용할 새 일반 사용자 구성

**절차**

1. 관리자(`admin`)로 Admin Console(예: http://localhost:8080)에 로그인합니다.
2. 관리할 렐름(realm)을 선택합니다.
3. 기존 사용자를 사용하려면 해당 사용자를 선택하여 편집하고, 그렇지 않으면 새 사용자를 생성합니다.
4. **Role Mapping**, **Assign role**을 선택합니다. 옵션 목록에서 **Filter by clients**를 클릭합니다. 검색창에 `manage-clients`를 입력합니다. 해당 역할을 선택하거나, master 렐름에 있는 경우 `NAME`이 대상 렐름의 이름인 **NAME-realm** 항목을 선택합니다. master 렐름의 사용자는 다른 모든 렐름에 대한 접근 권한을 부여받을 수 있습니다.
5. **Assign**을 클릭하여 전체 클라이언트 관리 권한 세트를 부여합니다. 읽기 전용으로는 **view-clients**를, 새 클라이언트 생성을 위해서는 **create-client**를 선택할 수도 있습니다.
6. **Available Roles**, **manage-client**를 선택하여 전체 클라이언트 관리 권한 세트를 부여합니다. 읽기 전용으로는 **view-clients**를, 새 클라이언트 생성을 위해서는 **create-client**를 선택할 수도 있습니다.

> **참고(NOTE):** 이 권한은 초기 액세스 토큰(Initial Access Token) 또는 등록 액세스 토큰(Registration Access Token)을 사용하지 않고도 작업을 수행할 수 있는 기능을 사용자에게 부여합니다(자세한 내용은 [클라이언트 등록 서비스 사용](https://www.keycloak.org/securing-apps/client-registration#_authentication) 참조).

사용자에게 `realm-management` 역할을 아무것도 할당하지 않을 수도 있습니다. 이 경우 사용자는 클라이언트 등록 CLI로 로그인은 할 수 있지만 초기 액세스 토큰 없이는 사용할 수 없습니다. 토큰 없이 어떤 작업을 수행하려고 하면 **403 Forbidden** 오류가 발생합니다.

관리자는 Admin Console의 Clients 영역에 있는 **Initial Access Token** 탭에서 초기 액세스 토큰을 발급할 수 있습니다.

## 클라이언트 등록 CLI와 함께 사용할 클라이언트 구성

기본적으로 서버는 클라이언트 등록 CLI를 `admin-cli` 클라이언트로 인식하며, 이는 모든 새 렐름에 대해 자동으로 구성됩니다. 사용자 이름으로 로그인할 때는 추가적인 클라이언트 구성이 필요하지 않습니다.

**절차**

1. 클라이언트 등록 CLI에 별도의 클라이언트 구성을 사용하려면 클라이언트(예: `reg-cli`)를 생성합니다.
2. **Standard Flow Enabled**의 체크를 해제합니다.
3. **Client authentication**을 **On**으로 전환하여 보안을 강화합니다.
4. 사용할 계정 유형을 선택합니다.
   a. 클라이언트와 연관된 서비스 계정을 사용하려면 **Service accounts roles**를 체크합니다.
   b. 일반 사용자 계정을 선호하는 경우 **Direct access grants**를 체크합니다.
5. **Next**를 클릭합니다.
6. **Save**를 클릭합니다.
7. **Credentials** 탭을 클릭합니다.

   `Client Id and Secret` 또는 `Signed JWT`를 구성합니다.

8. 서비스 계정 역할을 사용하는 경우 **Service Account Roles** 탭을 클릭합니다.

   서비스 계정의 접근 권한을 구성할 역할을 선택합니다. 어떤 역할을 선택해야 하는지에 대한 자세한 내용은 [클라이언트 등록 CLI에서 사용할 새 일반 사용자 구성](#클라이언트-등록-cli에서-사용할-새-일반-사용자-구성)을 참조하십시오.

9. **Save**를 클릭합니다.

`kcreg config credentials`를 실행할 때 `--secret` 옵션을 사용하여 구성된 시크릿을 제공합니다.

- `kcreg config credentials`를 실행할 때 사용할 `clientId`를 지정합니다(예: `--client reg-cli`).
- 서비스 계정이 활성화된 경우, `kcreg config credentials` 실행 시 사용자를 지정하지 않고 클라이언트 시크릿 또는 키스토어 정보만 제공할 수 있습니다.

## 클라이언트 등록 CLI 설치

클라이언트 등록 CLI는 Keycloak 서버 배포판 내부에 패키징되어 있습니다. `bin` 디렉토리 안에서 실행 스크립트를 찾을 수 있습니다. Linux 스크립트는 `kcreg.sh`이며, Windows 스크립트는 `kcreg.bat`입니다.

파일 시스템의 어느 위치에서든 클라이언트를 사용할 수 있도록 설정할 때 Keycloak 서버 디렉토리를 `PATH`에 추가합니다.

예를 들어:

- Linux:

```
$ export PATH=$PATH:$KEYCLOAK_HOME/bin
$ kcreg.sh
```

- Windows:

```
c:\> set PATH=%PATH%;%KEYCLOAK_HOME%\bin
c:\> kcreg
```

`KEYCLOAK_HOME`은 Keycloak 서버 배포판의 압축이 해제된 디렉토리를 가리킵니다.

## 클라이언트 등록 CLI 사용

**절차**

1. 자격 증명으로 로그인하여 인증된 세션을 시작합니다.
2. `Client Registration REST` 엔드포인트에서 명령을 실행합니다.

   예를 들어:

   - Linux:

   ```
   $ kcreg.sh config credentials --server http://localhost:8080 --realm demo --user user --client reg-cli
   $ kcreg.sh create -s clientId=my_client -s 'redirectUris=["http://localhost:8980/myapp/*"]'
   $ kcreg.sh get my_client
   ```

   - Windows:

   ```
   c:\> kcreg config credentials --server http://localhost:8080 --realm demo --user user --client reg-cli
   c:\> kcreg create -s clientId=my_client -s "redirectUris=[\"http://localhost:8980/myapp/*\"]"
   c:\> kcreg get my_client
   ```

   > **참고(NOTE):** 프로덕션 환경에서는 네트워크 스니퍼에 토큰이 노출되지 않도록 `https:`로 Keycloak에 접근해야 합니다.

3. 서버의 인증서가 Java의 기본 인증서 트러스트스토어에 포함된 신뢰할 수 있는 인증 기관(CA) 중 하나에서 발급되지 않은 경우, `truststore.jks` 파일을 준비하고 클라이언트 등록 CLI가 이를 사용하도록 지시합니다.

   예를 들어:

   - Linux:

   ```
   $ kcreg.sh config truststore --trustpass $PASSWORD ~/.keycloak/truststore.jks
   ```

   - Windows:

   ```
   c:\> kcreg config truststore --trustpass %PASSWORD% %HOMEPATH%\.keycloak\truststore.jks
   ```

### 로그인

**절차**

1. 클라이언트 등록 CLI로 로그인할 때 서버 엔드포인트 URL과 렐름을 지정합니다.
2. 사용자 이름 또는 클라이언트 ID를 지정합니다. 클라이언트 ID를 사용하면 특수 서비스 계정이 사용됩니다. 사용자 이름을 사용하는 경우 지정된 사용자의 비밀번호를 사용해야 합니다. 클라이언트 ID를 사용하는 경우 비밀번호 대신 클라이언트 시크릿 또는 `Signed JWT`를 사용합니다.

로그인 방법에 관계없이, 로그인하는 계정은 클라이언트 등록 작업을 수행할 수 있는 적절한 권한이 있어야 합니다. 비마스터 렐름의 계정은 동일한 렐름 내의 클라이언트만 관리할 수 있는 권한을 가질 수 있다는 점에 유의하십시오. 다른 렐름을 관리해야 하는 경우, 다른 렐름에서 여러 사용자를 구성하거나 `master` 렐름에 단일 사용자를 만들고 다른 렐름의 클라이언트를 관리하기 위한 역할을 추가할 수 있습니다.

클라이언트 등록 CLI를 사용하여 사용자를 구성할 수 없습니다. Admin Console 웹 인터페이스 또는 Admin Client CLI를 사용하여 사용자를 구성하십시오. 자세한 내용은 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/)를 참조하십시오.

`kcreg`가 성공적으로 로그인하면 권한 부여 토큰을 수신하고 이후 호출에 사용할 수 있도록 개인 구성 파일에 저장합니다. 구성 파일에 대한 자세한 내용은 [대체 구성 작업](#대체-구성-작업)을 참조하십시오.

클라이언트 등록 CLI 사용에 대한 자세한 내용은 내장 도움말을 참조하십시오.

예를 들어:

- Linux:

```
$ kcreg.sh help
```

- Windows:

```
c:\> kcreg help
```

인증된 세션 시작에 대한 자세한 내용은 `kcreg config credentials --help`를 참조하십시오.

### 대체 구성 작업

기본적으로 클라이언트 등록 CLI는 사용자의 홈 디렉토리 아래의 기본 위치인 `./.keycloak/kcreg.config`에 구성 파일을 자동으로 유지합니다. `--config` 옵션을 사용하여 다른 파일이나 위치를 지정함으로써 여러 인증된 세션을 병렬로 유지할 수 있습니다. 단일 스레드에서 단일 구성 파일에 연결된 작업을 수행하는 가장 안전한 방법입니다.

> **중요(IMPORTANT):** 구성 파일을 시스템의 다른 사용자에게 표시되지 않도록 하십시오. 구성 파일에는 비공개로 유지해야 하는 액세스 토큰과 시크릿이 포함되어 있습니다.

불편하더라도 모든 명령에 `--no-config` 옵션을 사용하여 구성 파일 내부에 시크릿을 저장하지 않을 수 있습니다. 이 경우 더 많은 토큰 요청이 필요합니다. 각 `kcreg` 호출 시 모든 인증 정보를 지정합니다.

### 초기 액세스 토큰 및 등록 액세스 토큰

사용하려는 Keycloak 서버에 계정이 구성되지 않은 개발자도 클라이언트 등록 CLI를 사용할 수 있습니다. 이는 렐름 관리자가 개발자에게 초기 액세스 토큰(Initial Access Token)을 발급하는 경우에만 가능합니다. 이 토큰을 언제 어떻게 발급하고 배포할지는 렐름 관리자가 결정합니다. 렐름 관리자는 초기 액세스 토큰의 최대 유효 기간과 해당 토큰으로 생성할 수 있는 클라이언트의 총 수를 제한할 수 있습니다.

개발자가 초기 액세스 토큰을 받으면, `kcreg config credentials`로 인증하지 않고도 새 클라이언트를 생성하는 데 사용할 수 있습니다. 초기 액세스 토큰은 구성 파일에 저장되거나 `kcreg create` 명령의 일부로 지정될 수 있습니다.

예를 들어:

- Linux:

```
$ kcreg.sh config initial-token $TOKEN
$ kcreg.sh create -s clientId=myclient
```

또는

```
$ kcreg.sh create -s clientId=myclient -t $TOKEN
```

- Windows:

```
c:\> kcreg config initial-token %TOKEN%
c:\> kcreg create -s clientId=myclient
```

또는

```
c:\> kcreg create -s clientId=myclient -t %TOKEN%
```

초기 액세스 토큰을 사용하는 경우, 서버 응답에는 새로 발급된 등록 액세스 토큰(Registration Access Token)이 포함됩니다. 해당 클라이언트에 대한 이후의 모든 작업은 해당 토큰으로 인증하여 수행해야 하며, 이 토큰은 해당 클라이언트에 대해서만 유효합니다.

클라이언트 등록 CLI는 개인 구성 파일을 자동으로 사용하여 이 토큰을 관련 클라이언트와 함께 저장하고 사용합니다. 모든 클라이언트 작업에 동일한 구성 파일을 사용하는 한, 개발자는 이 방법으로 생성된 클라이언트를 읽기, 업데이트 또는 삭제할 때 인증할 필요가 없습니다.

초기 액세스 토큰 및 등록 액세스 토큰에 대한 자세한 내용은 [클라이언트 등록 서비스 사용](https://www.keycloak.org/securing-apps/client-registration#_authentication)을 참조하십시오.

클라이언트 등록 CLI에서 토큰을 구성하는 방법에 대한 자세한 내용은 `kcreg config initial-token --help` 및 `kcreg config registration-token --help` 명령을 실행하십시오.

### 클라이언트 구성 생성

자격 증명으로 인증하거나 초기 액세스 토큰을 구성한 후의 첫 번째 작업은 일반적으로 새 클라이언트를 생성하는 것입니다. 종종 준비된 JSON 파일을 템플릿으로 사용하고 일부 속성을 설정하거나 재정의하고 싶을 수 있습니다.

다음 예제는 JSON 파일을 읽고, 파일에 포함된 클라이언트 ID를 재정의하고, 다른 속성을 설정하고, 성공적으로 생성된 후 구성을 표준 출력으로 출력하는 방법을 보여줍니다.

- Linux:

```
$ kcreg.sh create -f client-template.json -s clientId=myclient -s baseUrl=/myclient -s 'redirectUris=["/myclient/*"]' -o
```

- Windows:

```
C:\> kcreg create -f client-template.json -s clientId=myclient -s baseUrl=/myclient -s "redirectUris=[\"/myclient/*\"]" -o
```

`kcreg create` 명령에 대한 자세한 내용은 `kcreg create --help`를 실행하십시오.

`kcreg attrs`를 사용하여 사용 가능한 속성을 나열할 수 있습니다. 많은 구성 속성은 유효성이나 일관성이 확인되지 않는다는 점에 유의하십시오. 적절한 값을 지정하는 것은 사용자의 책임입니다. 템플릿에 id 필드가 없어야 하며 `kcreg create` 명령에 대한 인수로 지정하지 않아야 합니다.

### 클라이언트 구성 조회

`kcreg get` 명령을 사용하여 기존 클라이언트를 조회할 수 있습니다.

예를 들어:

- Linux:

```
$ kcreg.sh get myclient
```

- Windows:

```
C:\> kcreg get myclient
```

또한 클라이언트 구성을 어댑터 구성 파일로 조회하여 웹 애플리케이션과 함께 패키징할 수 있습니다.

예를 들어:

- Linux:

```
$ kcreg.sh get myclient -e install > keycloak.json
```

- Windows:

```
C:\> kcreg get myclient -e install > keycloak.json
```

`kcreg get` 명령에 대한 자세한 내용은 `kcreg get --help` 명령을 실행하십시오.

### 클라이언트 구성 수정

클라이언트 구성을 업데이트하는 방법에는 두 가지가 있습니다.

첫 번째 방법은 현재 구성을 가져와 파일에 저장하고 편집한 후 다시 서버에 게시하여 완전히 새로운 상태를 서버에 제출하는 것입니다.

예를 들어:

- Linux:

```
$ kcreg.sh get myclient > myclient.json
$ vi myclient.json
$ kcreg.sh update myclient -f myclient.json
```

- Windows:

```
C:\> kcreg get myclient > myclient.json
C:\> notepad myclient.json
C:\> kcreg update myclient -f myclient.json
```

두 번째 방법은 현재 클라이언트를 가져와 필드를 설정하거나 삭제한 다음 한 단계로 다시 게시하는 것입니다.

예를 들어:

- Linux:

```
$ kcreg.sh update myclient -s enabled=false -d redirectUris
```

- Windows:

```
C:\> kcreg update myclient -s enabled=false -d redirectUris
```

인수로 너무 많은 값을 지정하지 않아도 되도록 적용할 변경 사항만 포함된 파일을 사용할 수도 있습니다. 이 경우 `--merge`를 지정하여 클라이언트 등록 CLI가 JSON 파일을 완전한 새 구성으로 처리하는 것이 아니라 기존 구성에 적용할 속성 집합으로 처리하도록 지시합니다.

예를 들어:

- Linux:

```
$ kcreg.sh update myclient --merge -d redirectUris -f mychanges.json
```

- Windows:

```
C:\> kcreg update myclient --merge -d redirectUris -f mychanges.json
```

`kcreg update` 명령에 대한 자세한 내용은 `kcreg update --help` 명령을 실행하십시오.

### 클라이언트 구성 삭제

다음 예제를 사용하여 클라이언트를 삭제합니다.

- Linux:

```
$ kcreg.sh delete myclient
```

- Windows:

```
C:\> kcreg delete myclient
```

`kcreg delete` 명령에 대한 자세한 내용은 `kcreg delete --help` 명령을 실행하십시오.

### 유효하지 않은 등록 액세스 토큰 갱신

`--no-config` 모드를 사용하여 생성, 읽기, 업데이트, 삭제(CRUD) 작업을 수행할 때, 클라이언트 등록 CLI는 등록 액세스 토큰(Registration Access Token)을 처리할 수 없습니다. 이 경우 클라이언트에 대해 가장 최근에 발급된 등록 액세스 토큰을 추적할 수 없게 되어, **manage-clients** 권한이 있는 계정으로 인증하지 않고는 해당 클라이언트에 대한 추가적인 CRUD 작업을 수행하는 것이 불가능해집니다.

권한이 있는 경우, 클라이언트에 대한 새 등록 액세스 토큰을 발급하여 표준 출력으로 출력하거나 선택한 구성 파일에 저장할 수 있습니다. 그렇지 않은 경우 렐름 관리자에게 클라이언트에 대한 새 등록 액세스 토큰을 발급하여 보내달라고 요청해야 합니다. 그런 다음 `--token` 옵션을 통해 모든 CRUD 명령에 전달할 수 있습니다. 또한 `kcreg config registration-token` 명령을 사용하여 새 토큰을 구성 파일에 저장하고, 그 이후부터는 클라이언트 등록 CLI가 자동으로 처리하도록 할 수 있습니다.

`kcreg update-token` 명령에 대한 자세한 내용은 `kcreg update-token --help` 명령을 실행하십시오.

## 문제 해결

- **Q:** 로그인 시 다음 오류가 발생합니다: **Parameter client_assertion_type is missing [invalid_client]**.

  **A:** 이 오류는 클라이언트가 `Signed JWT` 토큰 자격 증명으로 구성되어 있음을 의미합니다. 즉, 로그인 시 `--keystore` 매개변수를 사용해야 합니다.
