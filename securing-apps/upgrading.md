---
source: https://www.keycloak.org/securing-apps/upgrading
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# Keycloak 클라이언트 라이브러리 업그레이드
> 원문 제목(EN): Upgrading the Keycloak Client Libraries
> 원문: https://www.keycloak.org/securing-apps/upgrading

클라이언트 라이브러리(client libraries)는 다음 아티팩트(artifact)들을 말합니다:

- Java 관리 클라이언트(admin client) - Maven 아티팩트 `org.keycloak:keycloak-admin-client`
- Java 인가 클라이언트(authorization client) - Maven 아티팩트 `org.keycloak:keycloak-authz-client`
- Java 정책 집행자(policy enforcer) - Maven 아티팩트 `org.keycloak:keycloak-policy-enforcer`
- 위의 다른 클라이언트 라이브러리들이 사용하는 Java 공통 클래스 - Maven 아티팩트 `org.keycloak:keycloak-client-common-synced`

클라이언트 라이브러리는 마지막으로 지원되는 Keycloak 서버 버전과 함께 지원됩니다.

클라이언트 라이브러리가 더 오래된 Keycloak 서버 릴리스에서도 동작할 수는 있지만, 이는 보장되지 않으며 공식적으로 지원되지 않습니다.

Java 관리 클라이언트와 같은 클라이언트 라이브러리의 Javadoc을 참조하여, 어떤 엔드포인트(endpoint)와 파라미터(parameter)가 어떤 Keycloak 서버 버전에서 지원되는지 확인해야 할 수 있습니다. 관리 클라이언트에 대한 추가 내용은 [Keycloak 관리 클라이언트](https://www.keycloak.org/securing-apps/admin-client#_admin_client_compatibility) 가이드의 "Keycloak 서버와의 호환성" 항목을 참조하십시오.
