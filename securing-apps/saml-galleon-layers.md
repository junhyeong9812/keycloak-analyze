---
source: https://www.keycloak.org/securing-apps/saml-galleon-layers
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# WildFly 및 EAP를 위한 Keycloak SAML Galleon 피처 팩
> 원문 제목(EN): Keycloak SAML Galleon feature pack for WildFly and EAP
> 원문: https://www.keycloak.org/securing-apps/saml-galleon-layers

Keycloak SAML Galleon 피처 팩을 사용하여 WildFly 및 EAP에서 애플리케이션을 보호하는 방법을 설명합니다.

SAML 어댑터(adapter)는 WildFly 29 이상을 위한 Galleon 피처 팩(feature pack)으로 배포됩니다. 해당 주제에 대한 자세한 내용은 [WildFly 문서](https://docs.wildfly.org/32/WildFly_Elytron_Security.html#Keycloak_SAML_Integration)를 참조하십시오. 동일한 옵션이 [JBoss EAP 8 GA](https://docs.redhat.com/en/documentation/red_hat_jboss_enterprise_application_platform/8.0/html-single/using_single_sign-on_with_jboss_eap/index#securing-applications-with-saml_securing-applications-deployed-on-server-with-single-sign-on)에도 제공됩니다.

최신 Wildfly/EAP에서 실행되는 JakartaEE 애플리케이션과 Keycloak을 통합하는 예제는 [Keycloak Quickstart GitHub 저장소](https://github.com/keycloak/keycloak-quickstarts)의 `servlet-saml-service-provider` Jakarta 폴더를 참조하십시오.

## 설치(Installation)

피처 팩의 프로비저닝(provision)은 각각 [wildfly-maven-plugin](https://docs.wildfly.org/wildfly-maven-plugin), [wildfly-jar-maven-plugin](https://docs.wildfly.org/bootablejar/) 또는 [eap-maven-plugin](https://docs.redhat.com/en/documentation/red_hat_jboss_enterprise_application_platform/8.0/html/using_jboss_eap_on_openshift_container_platform/assembly_provisioning-a-jboss-eap-server-using-the-maven-plugin_default)을 사용하여 수행합니다.

### wildfly maven plugin을 사용한 프로비저닝 예제

```xml
<plugin>
    <groupId>org.wildfly.plugins</groupId>
    <artifactId>wildfly-maven-plugin</artifactId>
    <version>5.0.0.Final</version>
    <configuration>
        <feature-packs>
            <feature-pack>
                <location>wildfly@maven(org.jboss.universe:community-universe)#32.0.1.Final</location>
            </feature-pack>
            <feature-pack>
                <groupId>org.keycloak</groupId>
                <artifactId>keycloak-saml-adapter-galleon-pack</artifactId>
                <version>26.6.2</version>
            </feature-pack>
        </feature-packs>
        <layers>
            <layer>core-server</layer>
            <layer>web-server</layer>
            <layer>jaxrs-server</layer>
            <layer>datasources-web-server</layer>
            <layer>webservices</layer>
            <layer>keycloak-saml</layer>
            <layer>keycloak-client-saml</layer>
            <layer>keycloak-client-saml-ejb</layer>
        </layers>
    </configuration>
    <executions>
        <execution>
            <goals>
                <goal>package</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

### wildfly jar maven plugin을 사용한 프로비저닝 예제

```xml
<plugin>
    <groupId>org.wildfly.plugins</groupId>
    <artifactId>wildfly-jar-maven-plugin</artifactId>
    <version>11.0.2.Final</version>
    <configuration>
        <feature-packs>
            <feature-pack>
                <location>wildfly@maven(org.jboss.universe:community-universe)#32.0.1.Final</location>
            </feature-pack>
            <feature-pack>
                <groupId>org.keycloak</groupId>
                <artifactId>keycloak-saml-adapter-galleon-pack</artifactId>
                <version>26.6.2</version>
            </feature-pack>
        </feature-packs>
        <layers>
            <layer>core-server</layer>
            <layer>web-server</layer>
            <layer>jaxrs-server</layer>
            <layer>datasources-web-server</layer>
            <layer>webservices</layer>
            <layer>keycloak-saml</layer>
            <layer>keycloak-client-saml</layer>
            <layer>keycloak-client-saml-ejb</layer>
        </layers>
    </configuration>
    <executions>
        <execution>
            <goals>
                <goal>package</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

### EAP maven plugin을 사용한 프로비저닝 예제

```xml
<plugin>
    <groupId>org.jboss.eap.plugins</groupId>
    <artifactId>eap-maven-plugin</artifactId>
    <version>1.0.0.Final-redhat-00014</version>
    <configuration>
        <channels>
            <channel>
                <manifest>
                    <groupId>org.jboss.eap.channels</groupId>
                    <artifactId>eap-8.0</artifactId>
                </manifest>
            </channel>
        </channels>
        <feature-packs>
            <feature-pack>
                <location>org.keycloak:keycloak-saml-adapter-galleon-pack</location>
            </feature-pack>
        </feature-packs>
        <layers>
            <layer>core-server</layer>
            <layer>web-server</layer>
            <layer>jaxrs-server</layer>
            <layer>datasources-web-server</layer>
            <layer>webservices</layer>
            <layer>keycloak-saml</layer>
            <layer>keycloak-client-saml</layer>
            <layer>keycloak-client-saml-ejb</layer>
        </layers>
    </configuration>
    <executions>
        <execution>
            <goals>
                <goal>package</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

## 구성(Configuration)

SAML 클라이언트 어댑터는 WAR 배포 내에 위치한 XML 파일 `/WEB-INF/keycloak-saml.xml`로 구성됩니다. 구성 파일은 다음과 같은 형태입니다:

```xml
<keycloak-saml-adapter xmlns="urn:keycloak:saml:adapter"
                       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                       xsi:schemaLocation="urn:keycloak:saml:adapter {saml_adapter_xsd_urn}">
    <SP entityID="http://localhost:8081/sales-post-sig/"
        sslPolicy="EXTERNAL"
        nameIDPolicyFormat="urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified"
        logoutPage="/logout.jsp"
        forceAuthentication="false"
        isPassive="false"
        turnOffChangeSessionIdOnLogin="false"
        autodetectBearerOnly="false">
        <Keys>
            <Key signing="true" >
                <KeyStore resource="/WEB-INF/keystore.jks" password="store123">
                    <PrivateKey alias="http://localhost:8080/sales-post-sig/" password="test123"/>
                    <Certificate alias="http://localhost:8080/sales-post-sig/"/>
                </KeyStore>
            </Key>
        </Keys>
        <PrincipalNameMapping policy="FROM_NAME_ID"/>
        <RoleIdentifiers>
            <Attribute name="Role"/>
        </RoleIdentifiers>
        <RoleMappingsProvider id="properties-based-role-mapper">
            <Property name="properties.resource.location" value="/WEB-INF/role-mappings.properties"/>
        </RoleMappingsProvider>
        <IDP entityID="idp"
             signaturesRequired="true">
        <SingleSignOnService requestBinding="POST"
                             bindingUrl="http://localhost:8081/realms/demo/protocol/saml"
                    />

            <SingleLogoutService
                    requestBinding="POST"
                    responseBinding="POST"
                    postBindingUrl="http://localhost:8081/realms/demo/protocol/saml"
                    redirectBindingUrl="http://localhost:8081/realms/demo/protocol/saml"
                    />
            <Keys>
                <Key signing="true">
                    <KeyStore resource="/WEB-INF/keystore.jks" password="store123">
                        <Certificate alias="demo"/>
                    </KeyStore>
                </Key>
            </Keys>
        </IDP>
     </SP>
</keycloak-saml-adapter>
```

`${…}` 구문을 시스템 속성(System property) 치환에 사용할 수 있습니다. 예를 들어 `${jboss.server.config.dir}`와 같이 사용합니다.
XML 구성 파일의 각 요소에 대한 자세한 정보는 [Keycloak SAML Galleon 피처 팩 상세 구성](https://www.keycloak.org/securing-apps/saml-galleon-layers-detailed-config)을 참조하십시오.

### WAR 보호하기(Securing a WAR)

이 섹션에서는 WAR 패키지 내의 파일에 구성을 추가하고 편집하여 WAR를 직접 보호하는 방법을 설명합니다.

`keycloak-saml.xml`을 생성하고 WAR의 `WEB-INF` 디렉터리에 배치한 후에는, `web.xml`에서 `auth-method`를 `KEYCLOAK-SAML`로 설정해야 합니다.
또한 표준 서블릿 보안을 사용하여 URL에 역할 기반 제약(role-base constraints)을 지정해야 합니다.
다음은 *web.xml* 파일 예제입니다:

```xml
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
         version="6.0">

	<module-name>customer-portal</module-name>

    <security-constraint>
        <web-resource-collection>
            <web-resource-name>Admins</web-resource-name>
            <url-pattern>/admin/*</url-pattern>
        </web-resource-collection>
        <auth-constraint>
            <role-name>admin</role-name>
        </auth-constraint>
        <user-data-constraint>
            <transport-guarantee>CONFIDENTIAL</transport-guarantee>
        </user-data-constraint>
    </security-constraint>
    <security-constraint>
        <web-resource-collection>
            <web-resource-name>Customers</web-resource-name>
            <url-pattern>/customers/*</url-pattern>
        </web-resource-collection>
        <auth-constraint>
            <role-name>user</role-name>
        </auth-constraint>
        <user-data-constraint>
            <transport-guarantee>CONFIDENTIAL</transport-guarantee>
        </user-data-constraint>
    </security-constraint>

    <login-config>
        <auth-method>KEYCLOAK-SAML</auth-method>
        <realm-name>this is ignored currently</realm-name>
    </login-config>

    <security-role>
        <role-name>admin</role-name>
    </security-role>
    <security-role>
        <role-name>user</role-name>
    </security-role>
</web-app>
```

`auth-method` 설정을 제외한 모든 표준 서블릿 설정을 사용합니다.

### Keycloak SAML 서브시스템을 사용하여 WAR 보호하기(Securing WARs using the Keycloak SAML Subsystem)

Keycloak으로 WAR를 보호하기 위해 반드시 WAR를 직접 열어야 하는 것은 아닙니다.
대신 Keycloak SAML 어댑터 서브시스템(Subsystem)을 통해 외부에서 WAR를 보호할 수 있습니다.
`auth-method`로 KEYCLOAK-SAML을 지정할 필요는 없지만, `web.xml`에 `security-constraints`는 여전히 정의해야 합니다.
하지만 `WEB-INF/keycloak-saml.xml` 파일을 생성할 필요는 없습니다.
이 메타데이터는 대신 서버의 `domain.xml` 또는 `standalone.xml` 서브시스템 구성 섹션 내의 XML로 정의됩니다.

```xml
<extensions>
  <extension module="org.keycloak.keycloak-saml-adapter-subsystem"/>
</extensions>

<profile>
  <subsystem xmlns="urn:jboss:domain:keycloak-saml:1.1">
    <secure-deployment name="WAR MODULE NAME.war">
      <SP entityID="APPLICATION URL">
        ...
      </SP>
    </secure-deployment>
  </subsystem>
</profile>
```

`secure-deployment`의 `name` 속성은 보호하려는 WAR를 식별합니다.
해당 값은 `web.xml`에 정의된 `module-name`에 `.war`를 붙인 것입니다.
나머지 구성은 [일반 어댑터 구성(General Adapter Config)](#구성configuration)에 정의된 `keycloak-saml.xml` 구성과 동일한 XML 구문을 사용합니다.

구성 예제:

```xml
<subsystem xmlns="urn:jboss:domain:keycloak-saml:1.1">
  <secure-deployment name="saml-post-encryption.war">
    <SP entityID="http://localhost:8080/sales-post-enc/"
        sslPolicy="EXTERNAL"
        nameIDPolicyFormat="urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified"
        logoutPage="/logout.jsp"
        forceAuthentication="false">
      <Keys>
        <Key signing="true" encryption="true">
          <KeyStore resource="/WEB-INF/keystore.jks" password="store123">
            <PrivateKey alias="http://localhost:8080/sales-post-enc/" password="test123"/>
            <Certificate alias="http://localhost:8080/sales-post-enc/"/>
          </KeyStore>
        </Key>
      </Keys>
      <PrincipalNameMapping policy="FROM_NAME_ID"/>
      <RoleIdentifiers>
        <Attribute name="Role"/>
      </RoleIdentifiers>
      <IDP entityID="idp">
        <SingleSignOnService signRequest="true"
            validateResponseSignature="true"
            requestBinding="POST"
            bindingUrl="http://localhost:8080/realms/saml-demo/protocol/saml"/>

        <SingleLogoutService
            validateRequestSignature="true"
            validateResponseSignature="true"
            signRequest="true"
            signResponse="true"
            requestBinding="POST"
            responseBinding="POST"
            postBindingUrl="http://localhost:8080/realms/saml-demo/protocol/saml"
            redirectBindingUrl="http://localhost:8080/realms/saml-demo/protocol/saml"/>
        <Keys>
          <Key signing="true" >
            <KeyStore resource="/WEB-INF/keystore.jks" password="store123">
              <Certificate alias="saml-demo"/>
            </KeyStore>
          </Key>
        </Keys>
      </IDP>
    </SP>
   </secure-deployment>
</subsystem>
```

### JSESSIONID 쿠키의 SameSite 값 설정하기(Setting SameSite value for JSESSIONID cookie)

브라우저들은 쿠키의 `SameSite` 속성 기본값을 `Lax`로 설정할 계획입니다. 이 설정은 요청이 동일한 도메인에서 시작된 경우에만 애플리케이션으로 쿠키가 전송됨을 의미합니다. 이 동작은 SAML POST 바인딩(POST binding)에 영향을 줄 수 있으며, 해당 기능이 비활성화될 수 있습니다. SAML 어댑터의 완전한 기능을 유지하려면, 컨테이너에서 생성하는 `JSESSIONID` 쿠키의 `SameSite` 값을 `None`으로 설정하는 것을 권장합니다. 그렇지 않으면 Keycloak에 요청할 때마다 컨테이너의 세션이 초기화될 수 있습니다.

> **참고(NOTE):** `SameSite` 속성을 `None`으로 설정하지 않으려면, 허용 가능한 경우 REDIRECT 바인딩으로 전환하거나 이 우회 방법이 필요 없는 OIDC 프로토콜로 전환하는 것을 고려하십시오.

Wildfly/EAP에서 `JSESSIONID` 쿠키의 `SameSite` 값을 `None`으로 설정하려면, 애플리케이션의 `WEB-INF` 디렉터리에 다음 내용을 담은 `undertow-handlers.conf` 파일을 추가하십시오.

```
samesite-cookie(mode=None, cookie-pattern=JSESSIONID)
```

이 구성 지원은 Wildfly 버전 19.1.0부터 사용 가능합니다.

## 아이덴티티 제공자(Identity Provider)에 등록하기(Registering with an Identity Provider)

각 서블릿 기반 어댑터에 대해, assert consumer service URL(어설션 소비자 서비스 URL) 및 single logout service(단일 로그아웃 서비스)로 등록하는 엔드포인트(endpoint)는 `/saml`이 추가된 서블릿 애플리케이션의 기본 URL이어야 합니다. 즉, `https://example.com/contextPath/saml` 형태입니다.

## 로그아웃(Logout)

웹 애플리케이션에서 로그아웃하는 방법은 여러 가지가 있습니다.
Jakarta EE 서블릿 컨테이너의 경우, `HttpServletRequest.logout()`을 호출할 수 있습니다. 다른 브라우저 애플리케이션의 경우, 보안 제약이 있는 웹 애플리케이션의 아무 URL에 쿼리 파라미터 GLO를 추가하여 접근할 수 있습니다. 예: `http://myapp?GLO=true`. 브라우저에 SSO 세션이 있는 경우 이를 통해 로그아웃됩니다.

### 클러스터 환경에서의 로그아웃(Logout in clustered environment)

내부적으로 SAML 어댑터는 SAML 세션 인덱스, 프린시펄(principal) 이름(알고 있는 경우), HTTP 세션 ID 간의 매핑을 저장합니다.
이 매핑은 배포 가능한(distributable) 애플리케이션에 대해 JBoss 애플리케이션 서버 제품군(WildFly 10/11, EAP 6/7) 전체 클러스터에서 유지될 수 있습니다. 전제 조건으로, HTTP 세션이 클러스터 전체에 분산되어야 합니다(즉, 애플리케이션의 `web.xml`에 `<distributable/>` 태그로 표시).

이 기능을 활성화하려면 `/WEB_INF/web.xml` 파일에 다음 섹션을 추가하십시오:

```xml
<context-param>
    <param-name>keycloak.sessionIdMapperUpdater.classes</param-name>
    <param-value>org.keycloak.adapters.saml.wildfly.infinispan.InfinispanSessionCacheIdMapperUpdater</param-value>
</context-param>
```

배포의 세션 캐시 이름이 *deployment-cache*인 경우, SAML 매핑에 사용되는 캐시는 *deployment-cache*.ssoCache로 명명됩니다. 캐시 이름은 컨텍스트 파라미터 `keycloak.sessionIdMapperUpdater.infinispan.cacheName`으로 재정의할 수 있습니다. 캐시를 포함하는 캐시 컨테이너는 배포 세션 캐시를 포함하는 것과 동일하지만, 컨텍스트 파라미터 `keycloak.sessionIdMapperUpdater.infinispan.containerName`으로 재정의할 수 있습니다.

기본적으로 SAML 매핑 캐시의 구성은 세션 캐시에서 파생됩니다. 구성은 다른 캐시와 마찬가지로 서버의 캐시 구성 섹션에서 수동으로 재정의할 수 있습니다.

현재 안정적인 서비스를 제공하려면 SAML 세션 캐시에 복제 캐시(replicated cache)를 사용하는 것이 권장됩니다.
분산 캐시(distributed cache)를 사용하면 SAML 로그아웃 요청이 SAML 세션 인덱스와 HTTP 세션 매핑에 접근할 수 없는 노드에 도달하여 로그아웃에 실패할 수 있습니다.

### 다중 클러스터 배포에서의 로그아웃(Logout in multi-cluster deployments)

여러 데이터 센터(data center)에 걸친 세션을 처리하는 경우 특별한 처리가 필요합니다. 다음 시나리오를 상상해 보십시오:

1. 로그인 요청이 데이터 센터 1의 클러스터 내에서 처리됩니다.
2. 관리자가 특정 SAML 세션에 대한 로그아웃 요청을 발행하고, 해당 요청이 데이터 센터 2에 도달합니다.

데이터 센터 2는 데이터 센터 1(및 HTTP 세션을 공유하는 다른 모든 데이터 센터)에 존재하는 모든 세션을 로그아웃해야 합니다.

이 경우를 처리하기 위해, [위에서 설명한](#클러스터-환경에서의-로그아웃logout-in-clustered-environment) SAML 세션 캐시는 개별 클러스터 내에서뿐만 아니라 모든 데이터 센터에 걸쳐 복제되어야 합니다. 예를 들어 [독립형 Infinispan/JDG 서버를 통해](https://docs.redhat.com/en/documentation/red_hat_data_grid/6.6/html/administration_and_configuration_guide/chap-externalize_sessions#Externalize_HTTP_Session_from_JBoss_EAP_6.x_to_JBoss_Data_Grid) 복제할 수 있습니다:

1. 독립형 Infinispan/JDG 서버에 캐시를 추가해야 합니다.
2. 이전 항목의 캐시를 해당 SAML 세션 캐시의 원격 저장소(remote store)로 추가해야 합니다.

배포 시 SAML 세션 캐시에서 원격 저장소가 발견되면, 변경 사항을 감시하고 로컬 SAML 세션 캐시를 그에 따라 업데이트합니다.

## 어설션 속성 가져오기(Obtaining assertion attributes)

SAML 로그인 성공 후, 애플리케이션 코드는 SAML 어설션(assertion)과 함께 전달된 속성 값을 가져오고 싶을 수 있습니다.
`HttpServletRequest.getUserPrincipal()`은 `Principal` 객체를 반환하며, 이를 `org.keycloak.adapters.saml.SamlPrincipal`이라는 Keycloak 특정 클래스로 형변환(typecast)할 수 있습니다.
이 객체를 통해 원시(raw) 어설션을 조회하거나 속성 값을 조회하는 편의 함수(convenience functions)를 사용할 수 있습니다.

```java
package org.keycloak.adapters.saml;

public class SamlPrincipal implements Serializable, Principal {
    /**
     * Get full saml assertion
     *
     * @return
     */
    public AssertionType getAssertion() {
       ...
    }

    /**
     * Get SAML subject sent in assertion
     *
     * @return
     */
    public String getSamlSubject() {
        ...
    }

    /**
     * Subject nameID format
     *
     * @return
     */
    public String getNameIDFormat() {
        ...
    }

    @Override
    public String getName() {
        ...
    }

    /**
     * Convenience function that gets Attribute value by attribute name
     *
     * @param name
     * @return
     */
    public List<String> getAttributes(String name) {
        ...

    }

    /**
     * Convenience function that gets Attribute value by attribute friendly name
     *
     * @param friendlyName
     * @return
     */
    public List<String> getFriendlyAttributes(String friendlyName) {
        ...
    }

    /**
     * Convenience function that gets first  value of an attribute by attribute name
     *
     * @param name
     * @return
     */
    public String getAttribute(String name) {
        ...
    }

    /**
     * Convenience function that gets first  value of an attribute by attribute name
     *
     *
     * @param friendlyName
     * @return
     */
    public String getFriendlyAttribute(String friendlyName) {
        ...
    }

    /**
     * Get set of all assertion attribute names
     *
     * @return
     */
    public Set<String> getAttributeNames() {
        ...
    }

    /**
     * Get set of all assertion friendly attribute names
     *
     * @return
     */
    public Set<String> getFriendlyNames() {
        ...
    }
}
```

## 오류 처리(Error Handling)

Keycloak은 서블릿 기반 클라이언트 어댑터를 위한 일부 오류 처리 기능을 제공합니다.
인증 중 오류가 발생하면 클라이언트 어댑터는 `HttpServletResponse.sendError()`를 호출합니다.
`web.xml` 파일 내에서 `error-page`를 설정하여 원하는 방식으로 오류를 처리할 수 있습니다.
클라이언트 어댑터는 400, 401, 403, 500 오류를 발생시킬 수 있습니다.

```xml
<error-page>
    <error-code>403</error-code>
    <location>/ErrorHandler</location>
</error-page>
```

클라이언트 어댑터는 또한 가져올 수 있는 `HttpServletRequest` 속성을 설정합니다.
속성 이름은 `org.keycloak.adapters.spi.AuthenticationError`입니다.
이 객체를 `org.keycloak.adapters.saml.SamlAuthenticationError`로 형변환하십시오.
이 클래스는 발생한 상황을 정확히 알려줍니다.
이 속성이 설정되지 않은 경우, 어댑터가 해당 오류 코드를 발생시킨 것이 아닙니다.

```java
public class SamlAuthenticationError implements AuthenticationError {
    public static enum Reason {
        EXTRACTION_FAILURE,
        INVALID_SIGNATURE,
        ERROR_STATUS
    }

    public Reason getReason() {
        return reason;
    }
    public StatusResponseType getStatus() {
        return status;
    }
}
```

## 문제 해결(Troubleshooting)

문제를 해결하는 가장 좋은 방법은 클라이언트 어댑터와 Keycloak 서버 모두에서 SAML에 대한 디버깅을 활성화하는 것입니다. 로깅 프레임워크를 사용하여 `org.keycloak.saml` 패키지의 로그 레벨을 `DEBUG`로 설정하십시오. 이를 활성화하면 서버로 전송되고 서버로부터 수신되는 SAML 요청 및 응답 문서를 확인할 수 있습니다.

## 멀티 테넌시(Multi Tenancy)

SAML은 멀티 테넌시(Multi Tenancy)를 지원합니다. 즉, 단일 대상 애플리케이션(WAR)을 여러 Keycloak 렐름(realm)으로 보호할 수 있습니다. 렐름은 동일한 Keycloak 인스턴스 또는 다른 인스턴스에 있을 수 있습니다.

이를 위해 애플리케이션은 여러 `keycloak-saml.xml` 어댑터 구성 파일을 가져야 합니다.

서로 다른 어댑터 구성 파일을 가진 WAR 여러 인스턴스를 서로 다른 컨텍스트 경로에 배포할 수도 있지만, 이는 불편할 수 있으며 컨텍스트 경로 이외의 기준으로 렐름을 선택하고 싶을 수도 있습니다.

Keycloak은 커스텀 구성 리졸버(config resolver)를 사용할 수 있도록 하므로, 각 요청에 사용할 어댑터 구성을 선택할 수 있습니다. SAML에서 구성은 로그인 처리에서만 중요합니다. 사용자가 로그인하면 세션이 인증되고, 반환된 `keycloak-saml.xml`이 다르더라도 상관없습니다. 따라서 동일한 세션에 동일한 구성을 반환하는 것이 올바른 접근 방식입니다.

이를 구현하려면 `org.keycloak.adapters.saml.SamlConfigResolver`의 구현체를 만드십시오. 다음 예제는 `Host` 헤더를 사용하여 적절한 구성을 찾고, 해당 구성과 관련 요소를 애플리케이션의 Java 클래스패스에서 로드합니다:

```java
package example;

import java.io.InputStream;
import org.keycloak.adapters.saml.SamlConfigResolver;
import org.keycloak.adapters.saml.SamlDeployment;
import org.keycloak.adapters.saml.config.parsers.DeploymentBuilder;
import org.keycloak.adapters.saml.config.parsers.ResourceLoader;
import org.keycloak.adapters.spi.HttpFacade;
import org.keycloak.saml.common.exceptions.ParsingException;

public class SamlMultiTenantResolver implements SamlConfigResolver {

    @Override
    public SamlDeployment resolve(HttpFacade.Request request) {
        String host = request.getHeader("Host");
        String realm = null;
        if (host.contains("tenant1")) {
            realm = "tenant1";
        } else if (host.contains("tenant2")) {
            realm = "tenant2";
        } else {
            throw new IllegalStateException("Not able to guess the keycloak-saml.xml to load");
        }

        InputStream is = getClass().getResourceAsStream("/" + realm + "-keycloak-saml.xml");
        if (is == null) {
            throw new IllegalStateException("Not able to find the file /" + realm + "-keycloak-saml.xml");
        }

        ResourceLoader loader = new ResourceLoader() {
            @Override
            public InputStream getResourceAsStream(String path) {
                return getClass().getResourceAsStream(path);
            }
        };

        try {
            return new DeploymentBuilder().build(is, loader);
        } catch (ParsingException e) {
            throw new IllegalStateException("Cannot load SAML deployment", e);
        }
    }
}
```

또한 `web.xml`의 `keycloak.config.resolver` context-param으로 사용할 `SamlConfigResolver` 구현체를 구성해야 합니다:

```xml
<web-app>
    ...
    <context-param>
        <param-name>keycloak.config.resolver</param-name>
        <param-value>example.SamlMultiTenantResolver</param-value>
    </context-param>
</web-app>
```

## Keycloak 특정 오류(Keycloak specific errors)

Keycloak 서버는 SAML 응답으로 클라이언트 애플리케이션에 오류를 전송할 수 있으며, 다음과 같은 SAML 상태(status)를 포함할 수 있습니다:

```xml
<samlp:Status>
  <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Responder">
    <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:AuthnFailed"/>
  </samlp:StatusCode>
  <samlp:StatusMessage>authentication_expired</samlp:StatusMessage>
</samlp:Status>
```

Keycloak은 사용자가 인증되어 SSO 세션이 있지만, 현재 브라우저 탭에서 인증 세션(authentication session)이 만료되어 Keycloak 서버가 자동으로 SSO 재인증을 수행하고 성공 응답으로 클라이언트에 리디렉션할 수 없을 때 이 오류를 전송합니다. 클라이언트 애플리케이션이 이런 유형의 오류를 수신하면, 즉시 인증을 재시도하고 Keycloak 서버에 새 SAML 요청을 전송하는 것이 이상적입니다. 이 경우 SSO 세션으로 인해 일반적으로 항상 사용자가 인증되고 다시 리디렉션됩니다.
SAML 어댑터는 서버에서 해당 상태가 반환되면 자동으로 재시도를 수행합니다.
자세한 내용은 [서버 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/#_authentication-sessions)를 참조하십시오.
