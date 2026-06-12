---
source: https://www.keycloak.org/server/configuration-provider
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 프로바이더 설정하기
> 원문 제목(EN): Configuring providers
> 원문: https://www.keycloak.org/server/configuration-provider

서버는 확장성을 염두에 두고 설계되었으며, 이를 위해 여러 개의 서비스 프로바이더 인터페이스(Service Provider Interface, SPI)를 제공합니다. 각 SPI는 서버에 특정 기능을 제공하는 역할을 담당합니다. 이 가이드에서는 SPI와 해당 프로바이더(provider) 설정에 관한 핵심 개념을 이해할 수 있습니다.

이 가이드를 읽고 나면, 여기서 설명하는 개념과 절차를 활용하여 프로바이더를 설치, 제거, 활성화, 비활성화, 설정하는 방법을 이해할 수 있습니다. 서버 기능을 확장하기 위해 직접 구현한 프로바이더도 마찬가지입니다.

## 설정 옵션 형식(Configuration option format)

프로바이더는 특정 설정 형식을 사용하여 구성할 수 있습니다. 형식은 다음과 같습니다:

```
spi-<spi-id>--<provider-id>--<property>=<value>
```

또는 여러 프로바이더 간에 모호성이 없는 경우 다음 형식을 사용할 수 있습니다:

```
spi-<spi-id>-<provider-id>-<property>=<value>
```

`<spi-id>`는 설정하려는 SPI의 이름입니다.

`<provider-id>`는 설정하려는 프로바이더의 ID입니다. 이는 해당 프로바이더 팩토리(provider factory) 구현에 설정된 ID입니다.

`<property>`는 특정 프로바이더에 설정하려는 실제 속성(property) 이름입니다.

> **참고(NOTE):** 속성 이름 `enabled`는 프로바이더를 활성화하거나 비활성화하기 위해 사실상 예약되어 있습니다.

이러한 이름(spi, provider, property 모두)은 소문자로 작성해야 하며, `myKeycloakProvider`와 같이 카멜 케이스(camel-case)인 경우 대문자 앞에 대시(`-`)를 포함하여 `my-keycloak-provider`와 같이 표기해야 합니다.

예를 들어 `HttpClientSpi` SPI의 경우, SPI의 이름은 `connectionsHttpClient`이며 사용 가능한 프로바이더 구현 중 하나는 `default`라는 이름입니다. `connectionPoolSize` 속성을 설정하려면 다음과 같은 설정 옵션을 사용합니다:

```
spi-connections-http-client--default--connection-pool-size=10
```

### 프로바이더 설정 옵션 지정하기

프로바이더 설정 옵션은 서버를 시작할 때 제공합니다. 지원되는 모든 설정 소스와 옵션 형식은 [Configuring Keycloak](https://www.keycloak.org/server/configuration)을 참고하십시오. 예를 들어 명령줄 옵션으로 다음과 같이 지정합니다:

`connections-http-client` SPI의 `default` 프로바이더에 `connection-pool-size` 설정하기

```bash
bin/kc.[sh|bat] start --spi-connections-http-client--default--connection-pool-size=10
```

## 빌드 시 옵션(Build time options)

### SPI에 단일 프로바이더 설정하기

SPI에 따라 여러 프로바이더 구현이 공존할 수 있지만, 런타임에는 그 중 하나만 사용됩니다. 이러한 SPI의 경우, 특정 프로바이더가 런타임에 활성화되어 사용될 기본(primary) 구현이 됩니다. 형식은 다음과 같습니다:

```
spi-<spi-id>--provider=<provider-id>
```

> **참고(NOTE):** `spi-<spi-id>-provider=<provider-id>` 형식도 여전히 사용할 수 있지만, 서버가 재증강(reaugmentation)이 필요한 시점을 올바르게 감지하지 못할 수 있습니다.

프로바이더를 단일 프로바이더로 설정하려면 `build` 명령을 다음과 같이 실행합니다:

`email-template` SPI의 단일 프로바이더로 `mycustomprovider` 지정하기

```bash
bin/kc.[sh|bat] build --spi-email-template--provider=mycustomprovider
```

### SPI의 기본 프로바이더 설정하기

SPI에 따라 여러 프로바이더 구현이 공존할 수 있으며, 그 중 하나가 기본적으로 사용됩니다. 이러한 SPI의 경우, 특정 프로바이더가 특별히 지정되지 않는 한 선택되는 기본(default) 구현이 됩니다. 형식은 다음과 같습니다:

```
spi-<spi-id>--provider-default=<provider-id>
```

> **참고(NOTE):** `spi-<spi-id>-provider-default=<provider-id>` 형식도 여전히 사용할 수 있지만, 서버가 재증강(reaugmentation)이 필요한 시점을 올바르게 감지하지 못할 수 있습니다.

기본 프로바이더를 결정하는 데는 다음 로직이 사용됩니다:

1. 명시적으로 설정된 기본 프로바이더
2. 가장 높은 순서(order)를 가진 프로바이더 (순서가 0 이하인 프로바이더는 무시됩니다)
3. ID가 `default`로 설정된 프로바이더

프로바이더를 기본 프로바이더로 설정하려면 `build` 명령을 다음과 같이 실행합니다:

`password-hashing` SPI의 기본 프로바이더로 `mycustomhash` 지정하기

```bash
bin/kc.[sh|bat] build --spi-password-hashing--provider-default=mycustomprovider
```

### 프로바이더 활성화 및 비활성화

형식은 다음과 같습니다:

```
spi-<spi-id>--<provider-id>--enabled=<boolean>
```

> **참고(NOTE):** `spi-<spi-id>-<provider-id>-enabled=<boolean>` 형식도 여전히 사용할 수 있지만, 서버가 재증강(reaugmentation)이 필요한 시점을 올바르게 감지하지 못할 수 있습니다.

프로바이더를 활성화하거나 비활성화하려면 `build` 명령을 다음과 같이 실행합니다:

프로바이더 활성화하기

```bash
bin/kc.[sh|bat] build --spi-email-template--mycustomprovider--enabled=true
```

프로바이더를 비활성화하려면 동일한 명령을 사용하고 `enabled` 속성을 `false`로 설정합니다.

## 프로바이더 설치 및 제거

커스텀 프로바이더는 Java 아카이브(JAR) 파일로 패키징하여 배포판의 `providers` 디렉터리에 복사해야 합니다. 이후 `--optimized` 옵션을 사용하는 경우, JAR 파일의 구현체를 서버의 프로바이더 레지스트리에 반영하기 위해 `build` 명령을 실행해야 합니다.

이 단계는 서버 런타임을 최적화하여 모든 프로바이더가 서버 시작 시점이나 런타임에 발견되는 것이 아니라 사전에 알려질 수 있도록 하기 위해 필요합니다.

> **경고(WARNING):** 신뢰할 수 없는 프로바이더 JAR를 설치하지 마십시오! 애플리케이션 전체에 단일 클래스 로더(class loader)가 사용되며, `providers` 디렉터리의 JAR는 내장 라이브러리보다 우선순위가 높습니다. 또한 프로바이더 로직에서 접근 가능한 상태나 메서드에 대한 내장 샌드박싱(sandboxing)이 없습니다. 프로바이더는 DB 직접 접근, 모든 서버 설정(자격 증명 포함) 읽기 등 서버 프로세스가 할 수 있는 모든 작업을 수행할 수 있습니다.

프로바이더를 제거하려면 `providers` 디렉터리에서 JAR 파일을 삭제하고 `build` 명령을 다시 실행해야 합니다.

## 서드파티 의존성 사용하기

프로바이더를 구현할 때 서버 배포판에 포함되지 않은 서드파티(third-party) 의존성을 사용해야 할 수 있습니다.

이 경우 추가 의존성을 `providers` 디렉터리에 복사하고 `build` 명령을 실행해야 합니다. 이렇게 하면 서버가 해당 추가 의존성에 의존하는 모든 프로바이더에 대해 런타임에 해당 의존성을 사용할 수 있게 됩니다.

## 참고 자료

- [Configuring Keycloak](https://www.keycloak.org/server/configuration)
- [Server Developer Documentation](https://www.keycloak.org/docs/latest/server_development/#_providers)
