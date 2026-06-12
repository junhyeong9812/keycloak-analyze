---
source: https://www.keycloak.org/securing-apps/mod-auth-openidc
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# mod_auth_openidc Apache HTTPD 모듈 설정
> 원문 제목(EN): Configuring the mod_auth_openidc Apache HTTPD Module
> 원문: https://www.keycloak.org/securing-apps/mod-auth-openidc

> **경고(WARNING):** Keycloak은 mod_auth_openidc에 대한 공식 지원을 제공하지 않습니다. 아래 지침은 최선의 노력(best-effort)으로 작성된 것이며, 최신 내용이 아닐 수 있습니다. 자세한 내용은 공식 mod_auth_openidc 문서를 참조하시기 바랍니다.

[mod_auth_openidc](https://github.com/OpenIDC/mod_auth_openidc)는 OpenID Connect를 위한 Apache HTTP 플러그인입니다. 사용하는 언어/환경이 Apache HTTPD를 프록시(proxy)로 사용하는 것을 지원한다면, *mod_auth_openidc*를 사용하여 OpenID Connect로 웹 애플리케이션을 보호할 수 있습니다. 이 모듈의 설정은 본 문서의 범위를 벗어납니다. 설정에 대한 자세한 내용은 *mod_auth_openidc* GitHub 저장소를 참조하시기 바랍니다.

*mod_auth_openidc*를 설정하려면 다음이 필요합니다.

- client_id
- client_secret
- 애플리케이션의 redirect_uri
- Keycloak openid-configuration URL
- *mod_auth_openidc* 전용 Apache HTTPD 모듈 설정

설정 예시는 다음과 같습니다.

```
LoadModule auth_openidc_module modules/mod_auth_openidc.so

ServerName ${HOSTIP}

<VirtualHost *:80>

    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html

    #this is required by mod_auth_openidc
    OIDCCryptoPassphrase a-random-secret-used-by-apache-oidc-and-balancer

    OIDCProviderMetadataURL ${KC_ADDR}/realms/${KC_REALM}/.well-known/openid-configuration

    OIDCClientID ${CLIENT_ID}
    OIDCClientSecret ${CLIENT_SECRET}
    OIDCRedirectURI http://${HOSTIP}/${CLIENT_APP_NAME}/redirect_uri

    # maps the preferred_username claim to the REMOTE_USER environment variable
    OIDCRemoteUserClaim preferred_username

    <Location /${CLIENT_APP_NAME}/>
        AuthType openid-connect
        Require valid-user
    </Location>
</VirtualHost>
```

mod_auth_openidc 설정 방법에 대한 자세한 내용은 [mod_auth_openidc](https://github.com/OpenIDC/mod_auth_openidc) 프로젝트 페이지에서 확인할 수 있습니다.
