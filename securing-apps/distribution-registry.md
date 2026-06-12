---
source: https://www.keycloak.org/securing-apps/distribution-registry
keycloak_version: 26.6.2
translated: 2026-06-03
category: securing-apps
---

# Distribution Registry 설정하기
> 원문 제목(EN): Configuring a Distribution Registry
> 원문: https://www.keycloak.org/securing-apps/distribution-registry

> **참고(NOTE):** Docker Registry는 Distribution Registry로 이름이 변경되었지만, 기능(feature), 엔드포인트(endpoint), 프로토콜(protocol)은 여전히 Docker라는 명칭을 사용합니다.

> **참고(NOTE):** Docker 인증(authentication)은 기본적으로 비활성화되어 있습니다. 활성화 방법은 [기능 활성화 및 비활성화](https://www.keycloak.org/server/features) 가이드를 참조하십시오.

이 섹션에서는 Keycloak을 인증 서버(authentication server)로 사용하도록 Distribution Registry를 설정하는 방법을 설명합니다.

Distribution Registry의 설정 및 구성에 대한 자세한 내용은 [레지스트리 설정하기(Configuring a registry)](https://distribution.github.io/distribution/about/configuration/)를 참조하십시오.

## Distribution Registry 설정 파일을 이용한 설치

보다 복잡한 Distribution Registry 구성을 사용하는 경우, 일반적으로 자체 레지스트리 설정 파일(registry configuration file)을 직접 제공하는 것이 권장됩니다. Keycloak Docker 공급자는 *Registry Config File* 형식 옵션(Format Option)을 통해 이 방법을 지원합니다. 이 옵션을 선택하면 다음과 유사한 출력이 생성됩니다:

```
auth:
  token:
    realm: http://localhost:8080/realms/master/protocol/docker-v2/auth
    service: docker-test
    issuer: http://localhost:8080/realms/master
```

이 출력 내용을 기존 레지스트리 설정 파일에 복사하여 사용할 수 있습니다. 파일 구성 방법에 대한 자세한 내용은 [레지스트리 설정 파일 명세(registry config file specification)](https://distribution.github.io/distribution/about/configuration/)를 참조하거나, [기본 예제(a basic example)](https://github.com/distribution/distribution/blob/main/cmd/registry/config-example.yml)를 시작점으로 활용하십시오.

> **경고(WARNING):** `rootcertbundle` 필드에 Keycloak 렐름(realm)의 공개 키(public key) 위치를 반드시 설정하십시오. 이 인수(argument) 없이는 인증 구성(auth configuration)이 동작하지 않습니다.

## 환경 변수 재정의(override)를 이용한 Distribution Registry 설치

개발 환경이나 개념 증명(POC) 용도의 Docker Registry에는 간단한 환경 변수 재정의(environment variable override)를 사용하는 것이 적합한 경우가 많습니다. 이 방법은 일반적으로 프로덕션 환경에서는 권장되지 않지만, 레지스트리를 빠르게 구동해야 할 때 유용합니다. 클라이언트 상세 정보에서 *Variable Override* 형식 옵션을 사용하면 다음과 유사한 출력이 표시됩니다:

```
REGISTRY_AUTH_TOKEN_REALM: http://localhost:8080/realms/master/protocol/docker-v2/auth
REGISTRY_AUTH_TOKEN_SERVICE: docker-test
REGISTRY_AUTH_TOKEN_ISSUER: http://localhost:8080/realms/master
```

> **경고(WARNING):** `REGISTRY_AUTH_TOKEN_ROOTCERTBUNDLE` 재정의(override)에 Keycloak 렐름(realm)의 공개 키(public key) 위치를 반드시 설정하십시오. 이 인수(argument) 없이는 인증 구성(auth configuration)이 동작하지 않습니다.

## Docker Compose YAML 파일

> **경고(WARNING):** 이 설치 방법은 Keycloak 서버에 대해 인증을 수행하는 Distribution Registry를 빠르게 구동할 수 있도록 하기 위한 것입니다. **개발 목적으로만** 사용하도록 설계되었으며, 프로덕션 환경 또는 프로덕션과 유사한 환경에서는 절대 사용해서는 안 됩니다.

ZIP 파일 설치 메커니즘은 Keycloak 서버와 Distribution Registry의 상호 작용 방식을 이해하려는 개발자를 위한 빠른 시작(quickstart) 방법을 제공합니다. 설정 절차는 다음과 같습니다:

**절차(Procedure)**

1. 원하는 렐름(realm)에서 클라이언트 구성(client configuration)을 생성합니다. 이 시점에는 Distribution Registry가 없어도 됩니다. 빠른 시작이 해당 부분을 처리합니다.
2. *Action* 메뉴에서 **Docker Compose YAML** 옵션을 선택하고, **Download adapter config** 옵션을 선택하여 ZIP 파일을 다운로드합니다.
3. 원하는 위치에 아카이브(archive)를 압축 해제하고 해당 디렉토리를 엽니다.
4. `docker-compose up` 명령으로 Distribution Registry를 시작합니다.

> **참고(NOTE):** Distribution Registry 클라이언트는 'master' 렐름이 아닌 다른 렐름에서 구성하는 것이 권장됩니다. HTTP Basic 인증 흐름(HTTP Basic auth flow)에서는 폼(form)이 표시되지 않기 때문입니다.

위의 설정이 완료되고 Keycloak 서버와 Distribution Registry가 실행 중이면, Docker 인증이 정상적으로 수행되어야 합니다:

```
[user ~]# docker login localhost:5000 -u $username
Password: *******
Login Succeeded
```
