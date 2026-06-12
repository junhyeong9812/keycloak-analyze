---
source: https://www.keycloak.org/securing-apps/admin-client
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# Keycloak 관리자 클라이언트
> 원문 제목(EN): Keycloak admin client
> 원문: https://www.keycloak.org/securing-apps/admin-client

Keycloak Admin REST API에 접근하고 활용하기 위해 Keycloak 관리자 클라이언트(admin client)를 사용하는 방법을 설명합니다.

Keycloak 관리자 클라이언트는 Keycloak Admin REST API에 대한 접근과 사용을 용이하게 해주는 Java 라이브러리입니다.
이 라이브러리는 런타임에 Java 11 이상을 요구합니다(RESTEasy 의존성이 이 요구사항을 강제합니다).
애플리케이션에서 사용하려면 `keycloak-admin-client` 라이브러리에 대한 의존성을 추가하십시오.
예를 들어 Maven을 사용하는 경우 다음과 같이 추가합니다:

```xml
<dependency>
    <groupId>org.keycloak</groupId>
    <artifactId>keycloak-admin-client</artifactId>
    <version>26.0.9</version>
</dependency>
```

다음 예제는 Java 클라이언트 라이브러리를 사용하여 master 렐름(realm)의 세부 정보를 가져오는 방법을 보여줍니다:

```java
import org.keycloak.admin.client.Keycloak;
import org.keycloak.representations.idm.RealmRepresentation;
...

Keycloak keycloak = Keycloak.getInstance(
    "http://localhost:8080",
    "master",
    "admin",
    "password",
    "admin-cli");
RealmRepresentation realm = keycloak.realm("master").toRepresentation();
```

관리자 클라이언트에 대한 전체 Javadoc은 [API Documentation](https://www.keycloak.org/docs/latest/api_documentation/)에서 확인할 수 있습니다.

## Keycloak 서버와의 호환성(Compatibility with Keycloak server)

Keycloak 관리자 클라이언트는 여러 버전의 Keycloak 서버와 함께 동작하는 것을 목표로 합니다. 관리자 클라이언트는 클라이언트보다 이후에 릴리즈된 최신 버전의 Keycloak 서버뿐만 아니라, 이전에 릴리즈된 구버전의 Keycloak 서버와도 함께 지원될 수 있습니다.
이러한 변경의 결과로, 요청/응답 본문의 JSON 속성을 나타내는 하위 "표현(representation)" 클래스의 Java 필드(예: 이전 섹션에 표시된 `RealmRepresentation` 클래스)가 클라이언트와 서버 간에 정확히 동일하지 않을 수 있습니다.

호환성 문제를 방지하려면, 관리자 클라이언트가 내부적으로 사용하는 `com.fasterxml.jackson.databind.ObjectMapper` 클래스가 다음 두 가지 속성으로 초기화되어 있는지 확인하십시오:

```
objectMapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);
objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
```

위에서 설명한 관리자 클라이언트 생성의 기본적인 방법을 사용하는 경우, 관리자 클라이언트는 기본적으로 `ObjectMapper`를 생성하는 데 `org.keycloak.admin.client.JacksonProvider` 클래스를 사용하며, 이 클래스가 위 속성들을 자동으로 추가하므로 해당 속성들은 기본적으로 추가됩니다. 그러나 `Keycloak` 객체를 생성할 때 자체적인 `customJacksonProvider`를 주입하는 경우, 호환성 문제를 피하려면 ObjectMapper가 위의 속성으로 초기화되어 있는지 확인하십시오.

예를 들어, 아래에 설명된 방식으로 자체 `MyCustomJacksonProvider` 클래스를 사용하여 관리자 클라이언트를 인스턴스화하는 상황을 고려해보십시오:

```java
Keycloak.getInstance(
                "http://localhost:8080",
                "master",
                "admin",
                "admin",
                "admin-cli",
                null,
                null,
                new MyCustomJacksonProvider()
        );
```

이 경우, `MyCustomJacksonProvider` 클래스가 `org.keycloak.admin.client.JacksonProvider` 클래스를 상속(extends)하는지 확인하거나, 위에서 설명한 방식으로 `ObjectMapper`를 수동으로 구성하십시오.
`KeycloakBuilder`를 사용하여 관리자 클라이언트를 생성하고 RestEasy 클라이언트를 수동으로 주입하고 생성하는 경우에도 동일한 주의가 필요합니다.
