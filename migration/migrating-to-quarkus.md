---
source: https://www.keycloak.org/migration/migrating-to-quarkus
keycloak_version: 26.6.2
translated: 2026-06-03
category: migration
---

# Quarkus 배포판으로 마이그레이션
> 원문 제목(EN): Migrating to Quarkus distribution
> 원문: https://www.keycloak.org/migration/migrating-to-quarkus

Keycloak 17부터 기본 배포판(distribution)은 Quarkus 기반으로 변경되었습니다. 레거시 WildFly 기반 배포판은 2022년 6월까지 계속 제공되었으나, 가능한 한 빨리 마이그레이션을 시작할 것을 강력히 권장합니다.

새로운 배포판은 다음을 포함한 여러 가지 호환성을 깨는 변경 사항(breaking changes)을 도입합니다:

- Keycloak 설정 방식이 크게 변경됨
- Quarkus는 애플리케이션 서버가 아닌 애플리케이션을 빌드하는 프레임워크임
- 기본 컨텍스트 경로(context path)에서 `/auth` 제거
- 커스텀 프로바이더(custom provider)의 패키징 및 배포 방식 변경
- Kubernetes 및 OpenShift를 위한 새로운 오퍼레이터(operator)와 CRD

마이그레이션을 시작하기 전에, 새로운 배포판의 설치 및 설정 방법을 이해하기 위해 새로운 [서버 가이드](https://www.keycloak.org/guides#server)를 먼저 읽어볼 것을 강력히 권장합니다.

## 설정 마이그레이션

WildFly 기반의 Keycloak 배포판은 복잡한 XML 파일을 설정에 사용했으며, 이 파일을 조작하기 위해 CLI 도구(`jboss-cli`)가 필요했습니다. 또한 이러한 파일은 이전 버전의 설정을 업그레이드하는 데 오류가 발생하기 쉬운 스크립트를 사용해야 하는 복잡성을 초래했습니다.

새로운 Quarkus 기반 배포판은 단순한 설정 파일을 활용하며, 이에 대응하는 CLI 인수(argument)와 환경 변수를 옵션으로 제공하여 Keycloak 설정을 훨씬 쉽게 만들었습니다. 그러나 이로 인해 이전 배포판의 설정을 자동으로 마이그레이션하는 것은 불가능합니다.

새로운 Quarkus 기반 배포판으로 마이그레이션하려면, 먼저 레거시 배포판에 적용하고 있는 설정 변경 사항을 파악하고, 새로운 [서버 가이드](https://www.keycloak.org/guides#server)에 따라 새 배포판에 필요한 설정을 적용하는 것이 첫 번째 단계입니다.

한 가지 주목할 점은, 새로운 배포판은 설정에 있어 훨씬 더 명확한 의견(opinionated)을 가지고 있다는 것입니다. 더 나은 기본값을 제공하고 직접 설정해야 할 항목을 줄이는 것을 목표로 합니다. 다만, 균형이 항상 맞지 않을 수 있고, 지원되지 않는 사용 사례가 있을 수도 있습니다.

새로운 배포판에서 조정이 필요한 항목을 설정할 수 없는 경우, [GitHub Discussions](https://github.com/keycloak/keycloak/discussions/categories/keycloak-x-quarkus-distribution)에서 토론을 시작해 주세요.

새 릴리스가 나오기 전까지는 `conf/quarkus.properties` 파일을 통해 Quarkus 수준의 설정을 직접 적용하여 새 배포판을 설정할 수 있습니다. Keycloak 팀이 테스트하거나 지원하지 않는 설정을 적용하게 되므로 최소한으로만 사용할 것을 권장합니다.

## Quarkus는 애플리케이션 서버가 아닙니다

WildFly와 달리 Quarkus는 애플리케이션 서버가 아닙니다. 애플리케이션 서버는 애플리케이션을 동적으로 배포하고 런타임에 메모리에 로드되는 항목을 변경할 수 있지만, Quarkus에서는 이것이 불가능합니다.

반면 Quarkus는 컨테이너에 불변성(immutability)을 제공하고, 더 빠른 시작 시간과 더 높은 예측 가능성을 제공합니다.

WildFly 배포판에서는 커스텀 프로바이더를 핫-디플로이(hot-deploy)하거나 데이터베이스 벤더를 런타임 설정으로 변경할 수 있었지만, 이는 더 이상 지원되지 않습니다.

대신 Quarkus 배포판은 런타임을 최적화하는 별도의 빌드 단계(build step)를 제공합니다. 여기서 중요한 점은 빌드 단계가 실제로 Keycloak 소스를 빌드하는 것이 아니라, 증강(augmentation) 프로세스를 통해 런타임을 최적화한다는 것입니다. 이 프로세스는 상당히 빠르며 런타임에 로드되는 항목을 완전히 최적화할 수 있습니다.

이 빌드 단계를 Keycloak 설치의 일부로, CI를 통해, 또는 기본 Keycloak 이미지를 확장하는 커스텀 컨테이너 이미지를 생성하여 수행하는 것을 권장합니다.

그러나 자동 빌드(auto build) 모드도 있어, 이 측면에서는 Keycloak을 WildFly 배포판과 거의 동일하게 동작하게 할 수 있습니다. 이 모드는 시작 시간 패널티가 있지만 여전히 WildFly 배포판보다 런타임을 더 잘 최적화할 수 있습니다.

## 초기 사용자 설정

Keycloak WildFly 배포판에는 Keycloak에 초기 사용자를 추가하는 `add-user-keycloak.sh`라는 스크립트가 포함되어 있었습니다. 이 스크립트는 Quarkus 배포판에는 더 이상 포함되지 않습니다.

초기 관리자 사용자를 추가하려면 사용자 이름과 비밀번호에 대해 환경 변수 `KC_BOOTSTRAP_ADMIN_USERNAME`과 `KC_BOOTSTRAP_ADMIN_PASSWORD`를 설정하세요. Keycloak은 첫 번째 시작 시 이 값을 사용하여 관리 권한을 가진 초기 사용자를 생성합니다. 관리 권한을 가진 첫 번째 사용자가 생성된 후에는 명령줄 도구 `kcadm.sh`(Linux) 또는 `kcadm.bat`(Windows)를 사용하여 추가 사용자를 생성하세요.

## 기본 컨텍스트 경로 변경

기본적으로 새로운 Quarkus 배포판은 컨텍스트 경로(context-path)에서 `/auth`를 제거합니다. `/auth`를 다시 추가하려면 [`http-relative-path`](https://www.keycloak.org/server/all-config?q=http-relative-path&f=build) 빌드 옵션을 사용하세요. 예:

```bash
bin/kc.[sh|bat] start-dev --http-relative-path /auth
```

상대 경로가 지정된 경우, 루트에서 상대 경로로 리다이렉션되는 것은 여전히 가능합니다. 구체적으로, 사용자가 `localhost:8080/`에 접근하면 페이지는 `localhost:8080/auth`로 리다이렉션됩니다.

## 커스텀 프로바이더 마이그레이션

WildFly 배포판과 마찬가지로 커스텀 프로바이더는 배포 디렉토리에 복사하여 Keycloak에 배포합니다. 새로운 배포판에서는 더 이상 존재하지 않는 `standalone/deployments` 대신 `providers` 디렉토리에 프로바이더를 복사해야 합니다. 추가 의존성(dependency)도 `providers` 디렉토리에 복사합니다.

새로운 배포판에서는 커스텀 프로바이더를 위한 별도의 클래스패스(classpath)가 없으므로, 포함하는 추가 의존성에 더 주의를 기울여야 할 수 있습니다. 또한 `EAR` 패키징 형식과 `jboss-deployment-structure.xml` 파일은 더 이상 지원되지 않습니다.

WildFly 배포판은 커스텀 프로바이더를 자동으로 검색하고 Keycloak 실행 중에도 핫-디플로이를 지원했지만, 이는 더 이상 지원되지 않습니다. `providers` 디렉토리의 프로바이더나 의존성을 변경하면 이후에 빌드를 수행하거나 자동 빌드 기능으로 서버를 재시작해야 합니다.

프로바이더가 사용하는 API에 따라 일부 변경이 필요할 수 있습니다. Keycloak SPI의 클래스만 사용한 경우에는 변경이 필요 없을 수 있지만, WildFly의 다른 API를 사용했다면 일부 변경이 필요할 수 있습니다. 또한 세션/스테이트리스 빈(stateless bean)과 같은 JavaEE API는 더 이상 지원되지 않습니다.

## 오퍼레이터를 사용한 마이그레이션

Kubernetes 및 OpenShift에서 Quarkus 배포판을 사용하려면 새로운 오퍼레이터(Operator)를 사용해야 합니다. [이전 오퍼레이터](https://github.com/keycloak/keycloak-operator)는 새로운 배포판을 지원하지 않습니다.

"직접적인" 마이그레이션 경로는 없습니다. 새 오퍼레이터를 사용하여 Keycloak을 설치하려면 새로운 커스텀 리소스(CR, Custom Resource)를 생성하여 Quarkus 배포판 기반의 새로운 Keycloak 배포를 완성해야 합니다.

이전 오퍼레이터와 새 오퍼레이터는 CRD에서 서로 다른 API 그룹(API Group)과 버전을 사용하기 때문에 같은 네임스페이스(namespace)에 공존할 수 있습니다.

이전 오퍼레이터의 apiVersion은 다음과 같습니다:

```yaml
apiVersion: keycloak.org/v1alpha1
```

새 오퍼레이터의 apiVersion은 다음과 같습니다:

```yaml
apiVersion: k8s.keycloak.org/v2alpha1
```

`kubectl` 명령을 사용할 때, 클러스터에 2개의 CRD가 설치되어 있으면 API 그룹을 포함한 완전한 이름을 사용해야 합니다. 예:

```bash
$ kubectl get keycloaks.k8s.keycloak.org
```

새 오퍼레이터는 Client, User, Realm CRD를 직접 지원하지 않습니다. 대신, [Realm 가져오기(Realm import)](https://www.keycloak.org/operator/realm-import.html)를 수행하기 위한 하나의 CRD를 제공합니다. 이 새로운 CR을 사용하여 Realm을 감싸는 형태로 사용자(Users), 클라이언트(Clients) 등을 가져올 수 있습니다.

## X-Forwarded-* 헤더의 우선순위

Quarkus에서 Hostname V1 기능을 사용할 때 `X-Forwarded-Port` 헤더는 `X-Forwarded-Host`에 포함된 포트보다 우선합니다. 이는 `X-Forwarded-Host`에 포함된 포트가 `X-Forwarded-Port`보다 우선순위가 높았던 WildFly 배포판과 다릅니다.
