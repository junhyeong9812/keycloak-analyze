---
source: https://www.keycloak.org/securing-apps/authz-client
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# Keycloak 인가 클라이언트
> 원문 제목(EN): Keycloak authorization client
> 원문: https://www.keycloak.org/securing-apps/authz-client

Keycloak authz 클라이언트를 사용하여 권한(permission)을 관리하고 확인합니다.

요구사항에 따라, 리소스 서버(resource server)는 원격으로 리소스를 관리하거나 프로그래밍 방식으로 권한을 확인할 수 있어야 합니다.
Java를 사용하는 경우, Authorization Client API를 통해 Keycloak Authorization Services에 접근할 수 있습니다.

이 API는 서버가 제공하는 Token Endpoint, Resource 및 Permission 관리 엔드포인트 등 다양한 엔드포인트에 접근하려는 리소스 서버를 대상으로 합니다.

## Maven 의존성

```xml
<dependencies>
    <dependency>
        <groupId>org.keycloak</groupId>
        <artifactId>keycloak-authz-client</artifactId>
        <version>26.0.9</version>
    </dependency>
</dependencies>
```

## 설정(Configuration)

클라이언트 설정은 다음과 같이 `keycloak.json` 파일에 정의합니다:

```json
{
  "realm": "hello-world-authz",
  "auth-server-url" : "http://localhost:8080",
  "resource" : "hello-world-authz-service",
  "credentials": {
    "secret": "secret"
  }
}
```

- **realm** (필수)

  렐름(realm)의 이름입니다.

- **auth-server-url** (필수)

  Keycloak 서버의 기본 URL입니다. 다른 모든 Keycloak 페이지 및 REST 서비스 엔드포인트는 이 값을 기반으로 파생됩니다. 일반적으로 `https://host:port` 형식입니다.

- **resource** (필수)

  애플리케이션의 client-id입니다. 각 애플리케이션은 애플리케이션을 식별하는 데 사용되는 client-id를 가집니다.

- **credentials** (필수)

  애플리케이션의 자격증명(credentials)을 지정합니다. 키는 자격증명 유형(credential type)이고 값은 해당 자격증명 유형의 값인 객체 표기법(object notation)입니다. 자세한 내용은 [전용 섹션](#클라이언트-인증)을 참조하십시오.

설정 파일은 일반적으로 애플리케이션의 클래스패스(classpath)에 위치하며, 클라이언트가 `keycloak.json` 파일을 찾으려고 시도하는 기본 위치입니다.

## 인가 클라이언트 생성

클래스패스에 `keycloak.json` 파일이 있다고 가정하면, 다음과 같이 새로운 `AuthzClient` 인스턴스를 생성할 수 있습니다:

```java
// create a new instance based on the configuration defined in a keycloak.json located in your classpath
AuthzClient authzClient = AuthzClient.create();
```

## 사용자 엔타이틀먼트(entitlement) 조회

다음은 사용자 엔타이틀먼트를 조회하는 방법을 보여주는 예제입니다:

```java
// create a new instance based on the configuration defined in keycloak.json
AuthzClient authzClient = AuthzClient.create();

// create an authorization request
AuthorizationRequest request = new AuthorizationRequest();

// send the entitlement request to the server in order to
// obtain an RPT with all permissions granted to the user
AuthorizationResponse response = authzClient.authorization("alice", "alice").authorize(request);
String rpt = response.getToken();

System.out.println("You got an RPT: " + rpt);

// now you can use the RPT to access protected resources on the resource server
```

다음은 하나 이상의 리소스 집합에 대한 사용자 엔타이틀먼트를 조회하는 방법을 보여주는 예제입니다:

```java
// create a new instance based on the configuration defined in keycloak.json
AuthzClient authzClient = AuthzClient.create();

// create an authorization request
AuthorizationRequest request = new AuthorizationRequest();

// add permissions to the request based on the resources and scopes you want to check access
request.addPermission("Default Resource");

// send the entitlement request to the server in order to
// obtain an RPT with permissions for a single resource
AuthorizationResponse response = authzClient.authorization("alice", "alice").authorize(request);
String rpt = response.getToken();

System.out.println("You got an RPT: " + rpt);

// now you can use the RPT to access protected resources on the resource server
```

## 보호 API를 사용한 리소스 생성

```java
// create a new instance based on the configuration defined in keycloak.json
AuthzClient authzClient = AuthzClient.create();

// create a new resource representation with the information we want
ResourceRepresentation newResource = new ResourceRepresentation();

newResource.setName("New Resource");
newResource.setType("urn:hello-world-authz:resources:example");

newResource.addScope(new ScopeRepresentation("urn:hello-world-authz:scopes:view"));

ProtectedResource resourceClient = authzClient.protection().resource();
ResourceRepresentation existingResource = resourceClient.findByName(newResource.getName());

if (existingResource != null) {
    resourceClient.delete(existingResource.getId());
}

// create the resource on the server
ResourceRepresentation response = resourceClient.create(newResource);
String resourceId = response.getId();

// query the resource using its newly generated id
ResourceRepresentation resource = resourceClient.findById(resourceId);

System.out.println(resource);
```

## RPT 인트로스펙션(introspection)

```java
// create a new instance based on the configuration defined in keycloak.json
AuthzClient authzClient = AuthzClient.create();

// send the authorization request to the server in order to
// obtain an RPT with all permissions granted to the user
AuthorizationResponse response = authzClient.authorization("alice", "alice").authorize();
String rpt = response.getToken();

// introspect the token
TokenIntrospectionResponse requestingPartyToken = authzClient.protection().introspectRequestingPartyToken(rpt);

System.out.println("Token status is: " + requestingPartyToken.getActive());
System.out.println("Permissions granted by the server: ");

for (Permission granted : requestingPartyToken.getPermissions()) {
    System.out.println(granted);
}
```

## 클라이언트 인증

인가 클라이언트가 백채널(backchannel) 요청을 전송해야 할 때, Keycloak 서버에 대해 인증해야 합니다. 기본적으로 클라이언트를 인증하는 세 가지 방법이 있습니다: 클라이언트 ID와 클라이언트 시크릿(client secret), 서명된 JWT(Signed JWT)를 사용한 클라이언트 인증, 또는 클라이언트 시크릿을 사용하는 서명된 JWT를 이용한 클라이언트 인증입니다.

### 클라이언트 ID와 클라이언트 시크릿

이것은 OAuth2 명세에 설명된 전통적인 방법입니다. 클라이언트는 시크릿을 가지고 있으며, 이 시크릿은 클라이언트와 Keycloak 서버 모두에 알려져 있어야 합니다.
Keycloak Admin Console에서 특정 클라이언트의 시크릿을 생성한 후, 애플리케이션 측의 `keycloak.json` 파일에 이 시크릿을 붙여넣을 수 있습니다:

```json
"credentials": {
    "secret": "19666a4f-32dd-4049-b082-684c74115f28"
}
```

### 서명된 JWT를 사용한 클라이언트 인증

이 방법은 [RFC7523](https://datatracker.ietf.org/doc/html/rfc7523) 명세를 기반으로 합니다. 동작 방식은 다음과 같습니다:

- 클라이언트는 개인 키(private key)와 인증서(certificate)를 가지고 있어야 합니다. 인가 클라이언트의 경우, 이는 클라이언트 애플리케이션의 클래스패스 또는 파일 시스템의 어딘가에 있는 기존 `keystore` 파일을 통해 이용할 수 있습니다.

- 인증 시, 클라이언트는 JWT 토큰을 생성하고 개인 키로 서명한 뒤, `client_assertion` 파라미터를 통해 특정 요청으로 Keycloak에 전송합니다.

- Keycloak은 JWT의 서명을 검증할 수 있도록 클라이언트의 공개 키(public key) 또는 인증서를 가지고 있어야 합니다. Keycloak에서는 클라이언트의 클라이언트 자격증명을 설정합니다. 먼저 Admin Console의 `Credentials` 탭에서 클라이언트 인증 방법으로 `Signed JWT`를 선택합니다.
  그런 다음 `Keys` 탭에서 다음 방법 중 하나를 선택할 수 있습니다:

  - Keycloak이 클라이언트의 공개 키를 다운로드할 수 있는 JWKS URL을 설정합니다. 이 옵션은 가장 유연한 방법으로, 클라이언트가 언제든지 키를 교체할 수 있으며 Keycloak은 설정 변경 없이 필요할 때마다 새 키를 다운로드합니다. 즉, Keycloak은 알 수 없는 `kid`(Key ID)로 서명된 토큰을 발견하면 새 키를 다운로드합니다. 다만, 서버에서 이용할 수 있도록 공개 키를 JWKS 형식으로 어딘가에 노출하는 것을 직접 처리해야 합니다.

  - 클라이언트의 공개 키 또는 인증서를 PEM 형식, JWK 형식 또는 keystore에서 업로드합니다. 이 옵션은 공개 키가 하드코딩되므로 클라이언트가 새 키 쌍을 생성할 때 변경해야 합니다.
    본인의 keystore가 없는 경우 Keycloak Admin Console에서 직접 keystore를 생성할 수도 있습니다. 이 옵션은 인가 클라이언트를 사용할 때 가장 쉬운 방법입니다.

이 방법을 설정하려면 `keycloak.json` 파일에 다음과 같이 코드를 작성해야 합니다:

```json
"credentials": {
  "jwt": {
    "client-keystore-file": "classpath:keystore-client.jks",
    "client-keystore-type": "JKS",
    "client-keystore-password": "storepass",
    "client-key-password": "keypass",
    "client-key-alias": "clientkey",
    "token-expiration": 10
  }
}
```

이 설정을 사용하면, keystore 파일 `keystore-client.jks`가 인가 클라이언트를 사용하는 애플리케이션의 클래스패스에 있어야 합니다. `classpath:` 접두사를 사용하지 않으면 클라이언트 애플리케이션이 실행되는 파일 시스템의 임의 파일을 지정할 수 있습니다.

### 클라이언트 시크릿을 사용하는 서명된 JWT를 이용한 클라이언트 인증

이 방법은 개인 키와 인증서 대신 클라이언트 시크릿을 사용한다는 점을 제외하면 서명된 JWT를 사용한 클라이언트 인증과 동일합니다.

클라이언트는 시크릿을 가지고 있으며, 이 시크릿은 인가 클라이언트를 사용하는 애플리케이션과 Keycloak 서버 모두에 알려져 있어야 합니다. Admin Console의 `Credentials` 탭에서 클라이언트 인증 방법으로 `Signed JWT with Client Secret`을 선택한 후, 애플리케이션 측의 `keycloak.json` 파일에 이 시크릿을 붙여넣습니다:

```json
"credentials": {
  "secret-jwt": {
    "secret": "19666a4f-32dd-4049-b082-684c74115f28",
    "algorithm": "HS512"
  }
}
```

`"algorithm"` 필드는 클라이언트 시크릿을 사용하는 서명된 JWT의 알고리즘을 지정합니다. HS256, HS384, HS512 중 하나의 값이어야 합니다. 자세한 내용은 [JSON Web Algorithms (JWA)](https://datatracker.ietf.org/doc/html/rfc7518#section-3.2)를 참조하십시오.

`"algorithm"` 필드는 선택 사항입니다. `keycloak.json` 파일에 `"algorithm"` 필드가 없으면 HS256이 자동으로 적용됩니다.

### 사용자 정의 클라이언트 인증 방법 추가

사용자 정의 클라이언트 인증 방법도 추가할 수 있습니다. 클라이언트 측 및 서버 측 프로바이더(provider)를 모두 구현해야 합니다. 자세한 내용은 [Server Developer Guide](https://www.keycloak.org/docs/latest/server_development/)의 `Authentication SPI` 섹션을 참조하십시오.
