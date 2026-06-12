---
source: https://www.keycloak.org/securing-apps/mod-auth-mellon
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# mod_auth_mellon Apache 모듈 설정
> 원문 제목(EN): Configuring the mod_auth_mellon Apache Module
> 원문: https://www.keycloak.org/securing-apps/mod-auth-mellon

[mod_auth_mellon](https://github.com/latchset/mod_auth_mellon)은 Apache용 인증 모듈(authentication module)입니다. 사용하는 언어/환경이 Apache HTTPD를 프록시(proxy)로 지원한다면, mod_auth_mellon을 사용하여 SAML로 웹 애플리케이션을 보호할 수 있습니다. 이 모듈에 대한 자세한 내용은 *mod_auth_mellon* GitHub 저장소를 참고하세요.

> **경고(WARNING):** Keycloak은 mod_auth_mellon에 대한 공식 지원을 제공하지 않습니다. 아래의 지침은 최선을 다한 것이며 최신 내용이 아닐 수 있습니다. 이 가이드는 서버가 RHEL 시스템임을 가정합니다. 다른 리눅스 시스템의 경우에도 유사한 단계가 필요할 수 있습니다. 자세한 내용은 mod_auth_mellon의 공식 문서를 참고할 것을 권장합니다.

`mod_auth_mellon`을 설정하려면 다음 파일들이 필요합니다:

- 아이덴티티 제공자(IdP, Identity Provider) 엔티티 디스크립터(entity descriptor) XML 파일: Keycloak 또는 다른 SAML IdP에 대한 연결 정보를 설명합니다.
- SP(서비스 제공자, Service Provider) 엔티티 디스크립터 XML 파일: 보호하려는 애플리케이션의 SAML 연결 및 설정을 설명합니다.
- 개인 키(private key) PEM 파일: 애플리케이션이 문서에 서명하는 데 사용하는 개인 키를 PEM 형식으로 정의하는 텍스트 파일입니다.
- 인증서(certificate) PEM 파일: 애플리케이션의 인증서를 정의하는 텍스트 파일입니다.
- mod_auth_mellon 전용 Apache HTTPD 모듈 설정.

Keycloak 애플리케이션 서버의 렐름(realm)에 클라이언트 애플리케이션을 이미 정의하고 등록한 경우, Keycloak은 Apache HTTPD 모듈 설정을 제외한 모든 파일을 생성할 수 있습니다.

Apache HTTPD 모듈 설정을 생성하려면 다음 절차를 수행하세요.

**절차(Procedure)**

1. SAML 클라이언트의 설치(Installation) 페이지로 이동합니다.
2. **Mod Auth Mellon** 파일 옵션을 선택합니다.

   ![mod_auth_mellon 설정 다운로드](https://www.keycloak.org/resources/images/guides/mod-auth-mellon-config-download.png)

   *그림 1. mod_auth_mellon 설정 다운로드*

3. **다운로드(Download)**를 클릭하여 필요한 XML 디스크립터 및 PEM 파일이 포함된 ZIP 파일을 다운로드합니다.

## Keycloak과 함께 mod_auth_mellon 설정하기

두 개의 호스트(host)가 관여합니다:

- Keycloak이 실행 중인 호스트. Keycloak이 SAML 아이덴티티 제공자(IdP)이므로 `$idp_host`라고 부릅니다.
- 웹 애플리케이션이 실행 중인 호스트. SAML에서 IdP를 사용하는 애플리케이션을 서비스 제공자(SP, service provider)라고 하므로 `$sp_host`라고 부릅니다.

다음의 모든 단계는 `$sp_host`에서 루트(root) 권한으로 수행해야 합니다.

### 패키지 설치

필요한 패키지를 설치하려면 다음이 필요합니다:

- Apache 웹 서버(httpd)
- Apache용 Mellon SAML SP 추가 모듈
- X509 인증서를 생성하기 위한 도구

필요한 패키지를 설치하려면 다음 명령을 실행합니다:

```
yum install httpd mod_auth_mellon mod_ssl openssl
```

### Apache SAML용 설정 디렉토리 생성

Apache의 SAML 사용과 관련된 설정 파일을 한 위치에 보관하는 것이 좋습니다.

Apache 설정 루트인 `/etc/httpd` 아래에 `saml2`라는 새 디렉토리를 생성합니다:

```
mkdir /etc/httpd/saml2
```

### Mellon 서비스 제공자 설정

Apache 추가 모듈의 설정 파일은 `/etc/httpd/conf.d` 디렉토리에 있으며 파일 이름 확장자가 `.conf`입니다. `/etc/httpd/conf.d/mellon.conf` 파일을 생성하고 Mellon의 설정 지시자(directive)를 이 파일에 작성해야 합니다.

Mellon의 설정 지시자는 크게 두 가지 클래스의 정보로 나눌 수 있습니다:

- SAML 인증으로 보호할 URL
- 보호된 URL이 참조될 때 사용할 SAML 매개변수

Apache 설정 지시자는 일반적으로 URL 공간에서 계층적 트리 구조를 따르며, 이를 위치(location)라고 합니다. Mellon이 보호할 하나 이상의 URL 위치를 지정해야 합니다. 각 위치에 적용되는 설정 매개변수를 추가하는 방법은 유연합니다. 모든 필요한 매개변수를 위치 블록에 추가하거나, 특정 보호 위치가 상속하는 URL 위치 계층 구조의 상위에 있는 공통 위치에 Mellon 매개변수를 추가할 수 있습니다(또는 두 가지를 조합할 수도 있습니다). SP가 어떤 위치가 SAML 작업을 트리거하든 동일한 방식으로 동작하는 것이 일반적이므로, 여기서 사용된 예제 설정은 공통 Mellon 설정 지시자를 계층 구조의 루트에 배치하고, Mellon으로 보호할 특정 위치는 최소한의 지시자만으로 정의할 수 있습니다. 이 전략은 보호된 각 위치마다 동일한 매개변수를 중복하는 것을 방지합니다.

이 예제에는 보호된 위치가 하나만 있습니다: `https://$sp_host/private`

Mellon 서비스 제공자를 설정하려면 다음 절차를 수행하세요.

**절차(Procedure)**

1. 다음 내용으로 `/etc/httpd/conf.d/mellon.conf` 파일을 생성합니다:

```xml
 <Location / >
    MellonEnable info
    MellonEndpointPath /mellon/
    MellonSPMetadataFile /etc/httpd/saml2/mellon_metadata.xml
    MellonSPPrivateKeyFile /etc/httpd/saml2/mellon.key
    MellonSPCertFile /etc/httpd/saml2/mellon.crt
    MellonIdPMetadataFile /etc/httpd/saml2/idp_metadata.xml
 </Location>
 <Location /private >
    AuthType Mellon
    MellonEnable auth
    Require valid-user
 </Location>
```

> **참고(NOTE):** 위 코드에서 참조된 일부 파일은 이후 단계에서 생성됩니다.

### mod_auth_mellon이 사용하는 쿠키의 SameSite 값 설정

브라우저는 쿠키의 `SameSite` 속성 기본값을 `Lax`로 설정할 예정입니다. 이 설정은 요청이 동일 도메인에서 발생한 경우에만 쿠키가 애플리케이션에 전송됨을 의미합니다. 이 동작은 SAML POST 바인딩(POST binding)에 영향을 줄 수 있으며 작동하지 않게 될 수도 있습니다. *mod_auth_mellon* 모듈의 완전한 기능을 유지하려면, *mod_auth_mellon*이 생성하는 쿠키의 `SameSite` 값을 `None`으로 설정할 것을 권장합니다. 그렇게 하지 않으면 Keycloak을 사용한 로그인이 불가능해질 수 있습니다.

`SameSite` 값을 `None`으로 설정하려면, `mellon.conf` 파일의 `<Location / >` 태그 안에 다음 설정을 추가합니다.

```xml
MellonSecureCookie On
MellonCookieSameSite none
```

이 설정에 대한 지원은 *mod_auth_mellon* 모듈 버전 0.16.0부터 사용할 수 있습니다.

### 서비스 제공자 메타데이터 생성

SAML에서 IdP와 SP는 XML 형식의 SAML 메타데이터를 교환합니다. 메타데이터의 스키마(schema)는 표준화되어 있어 참여하는 SAML 엔티티들이 서로의 메타데이터를 사용할 수 있습니다. 다음이 필요합니다:

- SP가 활용하는 IdP의 메타데이터
- IdP에 제공되는 SP를 설명하는 메타데이터

SAML 메타데이터의 구성 요소 중 하나는 X509 인증서입니다. 이 인증서는 두 가지 목적으로 사용됩니다:

- 수신 측이 메시지가 예상된 당사자로부터 온 것임을 증명할 수 있도록 SAML 메시지에 서명
- 전송 중 메시지 암호화(TLS로 보호되는 전송에서 SAML 메시지가 발생하기 때문에 거의 사용되지 않음)

이미 인증 기관(CA, Certificate Authority)이 있는 경우 자체 인증서를 사용하거나 자체 서명(self-signed) 인증서를 생성할 수 있습니다. 이 예제에서는 간단하게 자체 서명 인증서를 사용합니다.

Mellon의 SP 메타데이터는 설치된 mod_auth_mellon 버전의 기능을 반영해야 하고, 유효한 SP 메타데이터 XML이어야 하며, X509 인증서를 포함해야 하므로(X509 인증서에 익숙하지 않으면 생성이 까다로울 수 있음), SP 메타데이터를 생성하는 가장 효율적인 방법은 mod_auth_mellon 패키지에 포함된 도구(`mellon_create_metadata.sh`)를 사용하는 것입니다. 생성된 메타데이터는 텍스트 파일이므로 나중에 언제든지 편집할 수 있습니다. 이 도구는 X509 키와 인증서도 생성합니다.

SAML IdP와 SP는 엔티티 ID(EntityID)라는 고유한 이름으로 자신을 식별합니다. Mellon 메타데이터 생성 도구를 사용하려면 다음이 필요합니다:

- 엔티티 ID(EntityID): 일반적으로 SP의 URL이며, 종종 SP 메타데이터를 검색할 수 있는 SP의 URL
- Mellon이 MellonEndPointPath라고 부르는, SP의 SAML 메시지가 소비될 URL

SP 메타데이터를 생성하려면 다음 절차를 수행하세요.

**절차(Procedure)**

1. 몇 가지 헬퍼 쉘 변수를 생성합니다:

   ```
   fqdn=`hostname`
   mellon_endpoint_url="https://${fqdn}/mellon"
   mellon_entity_id="${mellon_endpoint_url}/metadata"
   file_prefix="$(echo "$mellon_entity_id" | sed 's/[^A-Za-z.]/_/g' | sed 's/__*/_/g')"
   ```

2. 다음 명령을 실행하여 Mellon 메타데이터 생성 도구를 호출합니다:

   ```
   /usr/libexec/mod_auth_mellon/mellon_create_metadata.sh $mellon_entity_id $mellon_endpoint_url
   ```

3. 생성된 파일을 목적지(위에서 생성한 `/etc/httpd/conf.d/mellon.conf` 파일에 참조된 경로)로 이동합니다:

   ```
   mv ${file_prefix}.cert /etc/httpd/saml2/mellon.crt
   mv ${file_prefix}.key /etc/httpd/saml2/mellon.key
   mv ${file_prefix}.xml /etc/httpd/saml2/mellon_metadata.xml
   ```

### Keycloak 아이덴티티 제공자에 Mellon 서비스 제공자 추가

전제조건: Keycloak IdP가 `$idp_host`에 이미 설치되어 있어야 합니다.

Keycloak은 모든 사용자, 클라이언트 등이 렐름(realm)이라고 불리는 곳에 그룹화되는 멀티 테넌시(multi tenancy)를 지원합니다. 각 렐름은 다른 렐름과 독립적입니다. Keycloak에서 기존 렐름을 사용할 수 있지만, 이 예제에서는 `test_realm`이라는 새 렐름을 생성하고 사용하는 방법을 보여줍니다.

이 모든 작업은 Keycloak 관리 콘솔(Admin Console)을 사용하여 수행됩니다. 다음 절차를 수행하려면 `$idp_host`의 관리자 사용자 이름과 비밀번호가 필요합니다.

**절차(Procedure)**

1. 관리 콘솔을 열고 관리자 사용자 이름과 비밀번호를 입력하여 로그인합니다.

   관리 콘솔에 로그인하면 기존 렐름이 있습니다. Keycloak을 처음 설정하면 루트 렐름인 master가 기본으로 생성됩니다. 이전에 생성된 렐름은 관리 콘솔 왼쪽 상단 모서리의 드롭다운 목록에 표시됩니다.

2. 렐름 드롭다운 목록에서 **Add realm**을 선택합니다.
3. Name 필드에 `test_realm`을 입력하고 **Create**를 클릭합니다.

#### 렐름의 클라이언트로 Mellon 서비스 제공자 추가

Keycloak에서 SAML SP는 클라이언트(client)라고 알려져 있습니다. SP를 추가하려면 렐름의 클라이언트(Clients) 섹션에 있어야 합니다.

1. 왼쪽의 Clients 메뉴 항목을 클릭하고 **Import client** 버튼을 클릭합니다.
2. **Resource file** 필드에서 위에서 생성한 Mellon SP 메타데이터 파일(`/etc/httpd/saml2/mellon_metadata.xml`)을 제공합니다.

   브라우저가 실행 중인 위치에 따라 브라우저가 파일을 찾을 수 있도록 SP 메타데이터를 `$sp_host`에서 브라우저가 실행 중인 시스템으로 복사해야 할 수도 있습니다.

3. **Save**를 클릭합니다.

#### Mellon SP 클라이언트 편집

중요한 클라이언트 설정 매개변수를 설정하려면 다음 절차를 사용합니다.

**절차(Procedure)**

1. **Force POST Binding**이 켜져 있는지 확인합니다.
2. **Valid Redirect URIs** 목록에 paosResponse를 추가합니다:
3. **Valid Redirect URIs**의 postResponse URL을 복사하여 "+" 바로 아래의 빈 추가 텍스트 필드에 붙여넣습니다.
4. `postResponse`를 `paosResponse`로 변경합니다. (paosResponse URL은 SAML ECP에 필요합니다.)
5. 하단의 **Save**를 클릭합니다.

많은 SAML SP들이 사용자의 그룹 멤버십(group membership)을 기반으로 인증(authorization)을 결정합니다. Keycloak IdP는 사용자 그룹 정보를 관리할 수 있지만, IdP가 SAML 속성(attribute)으로 제공하도록 설정되지 않으면 사용자의 그룹을 제공하지 않습니다.

IdP가 사용자의 그룹을 SAML 속성으로 제공하도록 설정하려면 다음 절차를 수행하세요.

**절차(Procedure)**

1. 클라이언트의 **Client scopes** 탭을 클릭합니다.
2. 첫 번째 행에 배치된 전용 스코프(scope)를 클릭합니다.
3. Mappers 페이지에서 **Add mapper** 버튼을 클릭하고 **By configuration**을 선택합니다.
4. Mapper Type 목록에서 **Group list**를 선택합니다.
5. Name을 `group list`로 설정합니다.
6. SAML 속성 이름을 `groups`로 설정합니다.
7. **Save**를 클릭합니다.

나머지 단계는 `$sp_host`에서 수행됩니다.

#### 아이덴티티 제공자 메타데이터 가져오기

IdP에 렐름을 생성했으므로, Mellon SP가 인식할 수 있도록 이와 관련된 IdP 메타데이터를 가져와야 합니다. 이전에 생성한 `/etc/httpd/conf.d/mellon.conf` 파일에서 `MellonIdPMetadataFile`은 `/etc/httpd/saml2/idp_metadata.xml`로 지정되어 있지만, 지금까지 해당 파일은 `$sp_host`에 존재하지 않았습니다.

IdP에서 해당 파일을 가져오려면 다음 절차를 사용합니다.

**절차(Procedure)**

1. `$idp_host`에 올바른 값을 대입하여 다음 명령을 사용합니다:

   ```
   curl -k -o /etc/httpd/saml2/idp_metadata.xml \
   https://$idp_host/realms/test_realm/protocol/saml/descriptor
   ```

   이제 Mellon이 완전히 설정되었습니다.

2. Apache 설정 파일의 구문 검사를 실행하려면 다음 명령을 사용합니다:

   ```
   apachectl configtest
   ```

   > **참고(NOTE):** Configtest는 apachectl의 `-t` 인수와 동일합니다. 설정 테스트에서 오류가 표시되면 계속 진행하기 전에 수정하세요.

3. Apache 서버를 재시작합니다:

   ```
   systemctl restart httpd.service
   ```

이제 `test_realm`에서 Keycloak을 SAML IdP로 설정하고, `$idp_host` IdP에 대해 인증을 수행하여 URL `$sp_host/protected`(및 그 하위의 모든 항목)를 보호하는 SAML SP로 mod_auth_mellon을 설정했습니다.
