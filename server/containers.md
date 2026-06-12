---
source: https://www.keycloak.org/server/containers
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 컨테이너에서 Keycloak 실행하기
> 원문 제목(EN): Running Keycloak in a container
> 원문: https://www.keycloak.org/server/containers

이 가이드는 컨테이너 실행 시 최적의 경험을 제공할 수 있도록 Keycloak 컨테이너 이미지를 최적화하고 실행하는 방법을 설명합니다.

## 맞춤형 최적화 컨테이너 이미지 생성하기

기본 Keycloak 컨테이너 이미지는 구성 및 최적화가 가능한 상태로 제공됩니다.

Keycloak 컨테이너를 가장 빠르게 시작하려면, 컨테이너 빌드 중에 `build` 단계를 실행하여 이미지를 생성하세요.
이 단계는 이후 컨테이너 이미지의 모든 시작(start) 단계에서 시간을 절약해 줍니다.

### 최적화된 Keycloak Containerfile 작성하기

> **참고(NOTE):** Containerfile은 기능적으로 Dockerfile과 동일하며 동일한 문법을 사용합니다.
> "Containerfile"이라는 용어는 Podman이나 Buildah와 같이 Docker가 아닌 환경에서도 도구에 종속되지 않는 표현을 위해 사용됩니다.
> Docker를 사용하는 경우 두 가지 옵션이 있습니다: 파일 이름을 `Dockerfile`로 지정(Docker가 기본적으로 인식)하거나, `Containerfile`이라는 이름을 유지하고 `-f` 플래그를 사용하여 명시적으로 지정합니다:
>
> ```
> docker build -f Containerfile -t mykeycloak .
> ```

다음 `Containerfile`은 헬스(health) 및 메트릭(metrics) 엔드포인트를 활성화하고, 토큰 교환(token exchange) 기능을 활성화하며, PostgreSQL 데이터베이스를 사용하는 사전 구성된 Keycloak 이미지를 생성합니다.

Containerfile:
```dockerfile
FROM quay.io/keycloak/keycloak:latest AS builder

# Enable health and metrics support
ENV KC_HEALTH_ENABLED=true
ENV KC_METRICS_ENABLED=true

# Configure a database vendor
ENV KC_DB=postgres

WORKDIR /opt/keycloak
# for demonstration purposes only, please make sure to use proper certificates in production instead
RUN keytool -genkeypair -storepass password -storetype PKCS12 -keyalg RSA -keysize 2048 -dname "CN=server" -alias server -ext "SAN:c=DNS:localhost,IP:127.0.0.1" -keystore conf/server.keystore
RUN /opt/keycloak/bin/kc.sh build

FROM quay.io/keycloak/keycloak:latest
COPY --from=builder /opt/keycloak/ /opt/keycloak/

# change these values to point to a running postgres instance
ENV KC_DB=postgres
ENV KC_DB_URL=<DBURL>
ENV KC_DB_USERNAME=<DBUSERNAME>
ENV KC_DB_PASSWORD=<DBPASSWORD>
ENV KC_HOSTNAME=localhost
ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]
```

빌드 프로세스는 여러 단계로 구성됩니다:

- `build` 명령을 실행하여 서버 빌드 옵션을 설정하고 최적화된 이미지를 생성합니다.
- `build` 단계에서 생성된 파일이 새 이미지로 복사됩니다.
- 최종 이미지에서는 컨테이너 실행 시 다시 설정할 필요가 없도록 호스트명(hostname)과 데이터베이스에 대한 추가 구성 옵션이 설정됩니다.
- 엔트리포인트(entrypoint)에서 `kc.sh`는 배포판의 모든 하위 명령에 대한 접근을 가능하게 합니다.

커스텀 프로바이더(provider)를 설치하려면, JAR 파일을 `/opt/keycloak/providers` 디렉토리에 포함하는 단계를 추가하면 됩니다.
이 단계는 아래와 같이 `build` 명령을 `RUN`하는 줄 이전에 위치해야 합니다:

```dockerfile
# A example build step that downloads a JAR file from a URL and adds it to the providers directory
FROM quay.io/keycloak/keycloak:latest as builder

...

# Add the provider JAR file to the providers directory
ADD --chown=keycloak:keycloak --chmod=644 <MY_PROVIDER_JAR_URL> /opt/keycloak/providers/myprovider.jar

...

# Context: RUN the build command
RUN /opt/keycloak/bin/kc.sh build
```

### 추가 RPM 패키지 설치하기

`FROM quay.io/keycloak/keycloak` 단계에서 새 소프트웨어를 설치하려고 하면 `microdnf`, `dnf`, 심지어 `rpm`도 설치되어 있지 않다는 것을 알게 됩니다. 또한 `bash` 셸과 Keycloak 자체를 실행하기 위한 것들만 포함된 최소한의 패키지만 사용 가능합니다. 이는 Keycloak 컨테이너의 공격 표면(attack surface)을 줄이는 보안 강화 조치 때문입니다.

먼저, 다른 방법으로 사용 사례를 구현할 수 있는지 검토하여 최종 컨테이너에 새 RPM 설치를 피할 수 있는지 고려하세요:

- Containerfile의 `RUN curl` 명령은 `ADD`로 대체할 수 있습니다. `ADD` 명령은 원격 URL을 기본으로 지원합니다.
- 일부 일반적인 CLI 도구는 Linux 파일시스템을 창의적으로 활용하여 대체할 수 있습니다. 예를 들어, `ip addr show tap0`는 `cat /sys/class/net/tap0/address`로 대체됩니다.
- RPM이 필요한 작업은 이미지 빌드의 이전 단계로 이동하고 결과물만 복사할 수 있습니다.

다음은 예시입니다. 이전 빌드 단계에서 `update-ca-trust`를 실행한 후 결과를 복사하는 방법:

```dockerfile
FROM registry.access.redhat.com/ubi9 AS ubi-micro-build
COPY mycertificate.crt /etc/pki/ca-trust/source/anchors/mycertificate.crt
RUN update-ca-trust

FROM quay.io/keycloak/keycloak
COPY --from=ubi-micro-build /etc/pki /etc/pki
```

반드시 필요한 경우에는 ubi-micro에서 확립된 두 단계 패턴을 따라 새 RPM을 설치할 수 있습니다:

```dockerfile
FROM registry.access.redhat.com/ubi9 AS ubi-micro-build
RUN mkdir -p /mnt/rootfs
RUN dnf install --installroot /mnt/rootfs <package names go here> --releasever 9 --setopt install_weak_deps=false --nodocs -y && \
    dnf --installroot /mnt/rootfs clean all && \
    rpm --root /mnt/rootfs -e --nodeps setup

FROM quay.io/keycloak/keycloak
COPY --from=ubi-micro-build /mnt/rootfs /
```

이 방법은 `/mnt/rootfs`라는 chroot를 사용하여 지정한 패키지와 그 의존성만 설치되도록 하며, 추측 없이 두 번째 단계로 쉽게 복사할 수 있습니다.

> **경고(WARNING):** 일부 패키지는 대규모 의존성 트리를 갖습니다. 새 RPM을 설치하면 의도치 않게 컨테이너의 공격 표면이 증가할 수 있습니다. 설치된 패키지 목록을 신중하게 확인하세요.

### 커스텀 ENTRYPOINT 셸 스크립트

커스텀 엔트리포인트 스크립트를 사용하는 경우, 정상적인 종료(graceful shutdown)에 필수적인 종료 신호를 받을 수 있도록 `exec`를 사용하여 Keycloak을 시작하세요.

ENTRYPOINT 셸 스크립트의 올바른 방법:
```bash
#!/bin/bash

# (add your custom logic here)

# Run the 'exec' command as the last step of the script.
# As it replaces the current shell process, no additional shell commands will run after the 'exec' command.
exec /opt/keycloak/bin/kc.sh start "$@"
```

> **경고(WARNING):** `exec` 없이는 셸 스크립트가 컨테이너에서 PID 1로 남아 `SIGTERM`과 같은 신호가 Keycloak에 도달하는 것을 차단합니다.
> 이로 인해 정상적인 종료가 방지되고 캐시 불일치나 데이터 손실로 이어질 수 있습니다.

### 컨테이너 이미지 빌드하기

실제 컨테이너 이미지를 빌드하려면 Containerfile이 있는 디렉토리에서 다음 명령을 실행하세요:

```bash
podman|docker build . -t mykeycloak -f Containerfile
```

### 최적화된 Keycloak 컨테이너 이미지 시작하기

이미지를 시작하려면 다음을 실행하세요:

```bash
podman|docker run --name mykeycloak -p 8443:8443 -p 9000:9000 \
        -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=change_me \
        mykeycloak \
        start --optimized --hostname=localhost
```

Keycloak은 프로덕션 모드로 시작되며, 보안 HTTPS 통신만 사용하고 `https://localhost:8443`에서 접근 가능합니다.

헬스 체크 엔드포인트는 `https://localhost:9000/health`, `https://localhost:9000/health/ready`, `https://localhost:9000/health/live`에서 사용 가능합니다.

`https://localhost:9000/metrics`를 열면 모니터링 솔루션에서 활용할 수 있는 운영 메트릭이 담긴 페이지를 볼 수 있습니다.

### Docker의 알려진 문제

- `RUN dnf install` 명령이 과도하게 오래 걸린다면, Docker systemd 서비스의 파일 한계 설정 `LimitNOFILE`이 잘못 구성되어 있을 가능성이 높습니다. 서비스 구성을 1024000과 같이 더 나은 값으로 업데이트하거나, [docker build command](https://docs.docker.com/reference/cli/docker/buildx/build/#ulimit)에서 `--ulimit`을 사용하세요. 예: `--ulimit nofile=1024000`.

- 프로바이더 JAR을 포함하는 경우, `start --optimized` 실행 시 프로바이더 JAR이 변경되었다는 알림과 함께 컨테이너가 실패한다면, 이는 Docker가 `build` 명령에서 기록한 파일 수정 타임스탬프를 런타임에 잘라내거나 다르게 수정하기 때문입니다. 이 경우 `build`를 실행하기 전에 `touch` 명령으로 알려진 타임스탬프를 강제로 설정해야 합니다:

```dockerfile
...
# ADD or copy one or more provider jars
ADD --chown=keycloak:keycloak --chmod=644 some-jar.jar /opt/keycloak/providers/
...
RUN touch -m --date=@1743465600 /opt/keycloak/providers/*
RUN /opt/keycloak/bin/kc.sh build
...
```

## 다른 포트로 컨테이너 노출하기

기본적으로 서버는 `http` 및 `https` 요청을 각각 `8080`과 `8443` 포트를 통해 수신합니다.

다른 포트를 사용하여 컨테이너를 노출하려면 `hostname`을 적절히 설정해야 합니다:

1. 기본 포트가 아닌 다른 포트로 컨테이너 노출하기

```
podman|docker run --name mykeycloak -p 3000:8443 \
        -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=change_me \
        mykeycloak \
        start --optimized --hostname=https://localhost:3000
```

`hostname` 옵션을 전체 URL로 설정하면 `https://localhost:3000`에서 서버에 접근할 수 있습니다.

## 개발 모드에서 Keycloak 시험해 보기

개발이나 테스트 목적으로 컨테이너에서 Keycloak을 가장 쉽게 사용해 보는 방법은 개발 모드(Development mode)를 사용하는 것입니다.
`start-dev` 명령을 사용합니다:

```bash
podman|docker run --name mykeycloak -p 127.0.0.1:8080:8080 \
        -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=change_me \
        quay.io/keycloak/keycloak:latest \
        start-dev
```

이 명령을 실행하면 Keycloak 서버가 개발 모드로 시작됩니다.

이 모드는 안전하지 않은 기본값을 갖고 있으므로 프로덕션 환경에서는 절대 사용하지 마세요.
프로덕션에서 Keycloak을 실행하는 방법에 대한 자세한 내용은 [프로덕션을 위한 Keycloak 구성](https://www.keycloak.org/server/configuration-production)을 참조하세요.

## 표준 Keycloak 컨테이너 실행하기

불변 인프라(immutable infrastructure)와 같은 개념에 맞게 컨테이너는 정기적으로 다시 프로비저닝해야 합니다.
이러한 환경에서는 빠르게 시작하는 컨테이너가 필요하므로, 앞 섹션에서 설명한 대로 최적화된 이미지를 생성해야 합니다.
그러나 환경의 요구사항이 다른 경우, `start` 명령만 실행하여 표준 Keycloak 이미지를 실행할 수 있습니다.
예를 들어:

```bash
podman|docker run --name mykeycloak -p 127.0.0.1:8080:8080 \
        -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=change_me \
        quay.io/keycloak/keycloak:latest \
        start \
        --hostname=localhost --http-enabled=true
        --db=postgres --features=token-exchange \
        --db-url=<JDBC-URL> --db-username=<DB-USER> --db-password=<DB-PASSWORD> \
        --https-key-store-file=<file> --https-key-store-password=<password>
```

이 명령을 실행하면 먼저 빌드 옵션을 감지하여 적용하는 Keycloak 서버가 시작됩니다.
예시에서 `--db=postgres --features=token-exchange` 줄은 데이터베이스 벤더를 PostgreSQL로 설정하고 토큰 교환 기능을 활성화합니다.

그런 다음 Keycloak은 특정 환경에 대한 구성을 적용하고 시작됩니다.
이 방법은 시작 시간이 크게 늘어나고 변경 가능한(mutable) 이미지가 생성되므로, 모범 사례가 아닙니다.

## 컨테이너 실행 시 초기 관리자 자격증명 제공하기

Keycloak은 로컬 네트워크 연결에서만 초기 관리자 사용자 생성을 허용합니다. 컨테이너에서 실행할 때는 해당되지 않으므로, 이미지를 실행할 때 다음 환경변수를 제공해야 합니다:

```bash
# setting the admin username
-e KC_BOOTSTRAP_ADMIN_USERNAME=<admin-user-name>

# setting the initial password
-e KC_BOOTSTRAP_ADMIN_PASSWORD=change_me
```

## 시작 시 Realm 임포트하기

Keycloak 컨테이너에는 `/opt/keycloak/data/import` 디렉토리가 있습니다. 볼륨 마운트 또는 다른 방법으로 해당 디렉토리에 하나 이상의 임포트 파일을 넣고 시작 인수 `--import-realm`을 추가하면, Keycloak 컨테이너가 시작 시 해당 데이터를 임포트합니다! 이 기능은 개발 모드에서만 사용하는 것이 적합합니다.

```bash
podman|docker run --name keycloak_unoptimized -p 127.0.0.1:8080:8080 \
        -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=change_me \
        -v /path/to/realm/data:/opt/keycloak/data/import \
        quay.io/keycloak/keycloak:latest \
        start-dev --import-realm
```

관리자 부트스트래핑 프로세스 개선에 관한 열린 [GitHub Discussion](https://github.com/keycloak/keycloak/discussions/8549)에 자유롭게 참여하세요.

## 다른 메모리 설정 지정하기

Keycloak 컨테이너는 초기 및 최대 힙 크기에 하드코딩된 값을 지정하는 대신, 컨테이너의 전체 메모리 대비 상대적인 값을 사용합니다.
이 동작은 JVM 옵션 `-XX:MaxRAMPercentage=70` 및 `-XX:InitialRAMPercentage=50`으로 구현됩니다.

`-XX:MaxRAMPercentage` 옵션은 컨테이너 전체 메모리의 70%를 최대 힙 크기로 나타냅니다.
`-XX:InitialRAMPercentage` 옵션은 컨테이너 전체 메모리의 50%를 초기 힙 크기로 나타냅니다.
이 값들은 Keycloak 메모리 관리에 대한 심층 분석을 바탕으로 선정되었습니다.

힙 크기가 컨테이너 전체 메모리를 기반으로 동적으로 계산되기 때문에, 컨테이너의 **메모리 한계를 항상 설정**해야 합니다.
이전에는 최대 힙 크기가 512 MB로 설정되어 있었으며, 유사한 값에 근접하려면 메모리 한계를 최소 750 MB로 설정해야 합니다.
소규모 프로덕션 준비 배포의 경우, 권장 메모리 한계는 2 GB입니다.

힙과 관련된 JVM 옵션은 환경변수 `JAVA_OPTS_KC_HEAP`을 설정하여 재정의할 수 있습니다.
`JAVA_OPTS_KC_HEAP`의 기본값은 `kc.sh` 또는 `kc.bat` 스크립트의 소스 코드에서 확인할 수 있습니다.

예를 들어, 다음과 같이 환경변수와 메모리 한계를 지정할 수 있습니다:

```bash
podman|docker run --name mykeycloak -p 127.0.0.1:8080:8080 -m 1g \
        -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=change_me \
        -e JAVA_OPTS_KC_HEAP="-XX:MaxHeapFreeRatio=30 -XX:MaxRAMPercentage=65" \
        quay.io/keycloak/keycloak:latest \
        start-dev
```

> **경고(WARNING):** 메모리 한계가 설정되지 않으면, 힙 크기가 컨테이너 전체 메모리의 70%까지 증가할 수 있어 메모리 소비가 빠르게 늘어납니다.
> JVM이 메모리를 할당하면, 현재 Keycloak GC 설정으로는 OS에 메모리를 돌려주는 것을 꺼립니다.

## 관련 옵션

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`db`** (빌드 옵션)<br><br>데이터베이스 벤더(vendor).<br><br>프로덕션 모드에서 `dev-file`의 기본값은 더 이상 사용되지 않으며(deprecated), 대신 db를 명시적으로 지정해야 합니다.<br><br>**Named key:** `db-kind-<datasource>` (빌드 옵션)<br>**CLI:** `--db`<br>**Env:** `KC_DB` | `dev-file`, `dev-mem`, `mariadb`, `mssql`, `mysql`, `oracle`, `postgres`, `tidb` | `dev-file` |
| **`db-password`**<br><br>데이터베이스 사용자의 비밀번호.<br><br>**Named key:** `db-password-<datasource>`<br>**CLI:** `--db-password`<br>**Env:** `KC_DB_PASSWORD` | *String* | |
| **`db-url`**<br><br>전체 데이터베이스 JDBC URL.<br><br>제공되지 않으면 선택된 데이터베이스 벤더에 따라 기본 URL이 설정됩니다. 예를 들어, `postgres`를 사용하는 경우 기본 JDBC URL은 `jdbc:postgresql://localhost/keycloak`입니다.<br><br>**Named key:** `db-url-full-<datasource>`<br>**CLI:** `--db-url`<br>**Env:** `KC_DB_URL` | *String* | |
| **`db-username`**<br><br>데이터베이스 사용자의 사용자명.<br><br>**Named key:** `db-username-<datasource>`<br>**CLI:** `--db-username`<br>**Env:** `KC_DB_USERNAME` | *String* | |
| **`features`** (빌드 옵션)<br><br>하나 이상의 기능(feature) 세트를 활성화합니다.<br><br>**CLI:** `--features`<br>**Env:** `KC_FEATURES` | `account-api[:v1]`, `account[:v3]`, `admin-api[:v1]`, `admin-fine-grained-authz[:v1,v2]`, `admin[:v2]`, `authorization[:v1]`, `ciba[:v1]`, `cimd[:v1]`, `client-admin-api[:v2]`, `client-auth-federated[:v1]`, `client-policies[:v1]`, `client-secret-rotation[:v1]`, `client-types[:v1]`, `clusterless[:v1]`, `db-tidb[:v1]`, `declarative-ui[:v1]`, `device-flow[:v1]`, `docker[:v1]`, `dpop[:v1]`, `dynamic-scopes[:v1]`, `fips[:v1]`, `hostname[:v2]`, `http-optimized-serializers[:v1]`, `identity-brokering-api[:v1,v2]`, `impersonation[:v1]`, `instagram-broker[:v1]`, `ipa-tuura-federation[:v1]`, `jwt-authorization-grant[:v1]`, `kerberos[:v1]`, `kubernetes-service-accounts[:v1]`, `log-mdc[:v1]`, `login[:v2,v1]`, `logout-all-sessions[:v1]`, `multi-site[:v1]`, `oid4vc-vci-preauth-code[:v1]`, `oid4vc-vci[:v1]`, `openapi[:v1]`, `opentelemetry-logs[:v1]`, `opentelemetry-metrics[:v1]`, `opentelemetry[:v1]`, `organization[:v1]`, `par[:v1]`, `passkeys-conditional-ui-authenticator[:v1]`, `passkeys[:v1]`, `persistent-user-sessions[:v1]`, `preview`, `quick-theme[:v1]`, `recovery-codes[:v1]`, `resource-indicators[:v1]`, `rolling-updates[:v1,v2]`, `scim-api[:v1]`, `scripts[:v1]`, `spiffe[:v1]`, `step-up-authentication-saml[:v1]`, `step-up-authentication[:v1]`, `token-exchange-external-internal[:v2]`, `token-exchange-standard[:v2]`, `token-exchange[:v1]`, `transient-users[:v1]`, `update-email[:v1]`, `user-event-metrics[:v1]`, `web-authn[:v1]`, `workflows[:v1]` | |
| **`hostname`**<br><br>서버가 노출되는 주소.<br><br>전체 URL이거나 호스트명만 입력할 수 있습니다. 호스트명만 제공된 경우, 스킴(scheme), 포트, 컨텍스트 경로는 요청에서 확인됩니다.<br><br>**CLI:** `--hostname`<br>**Env:** `KC_HOSTNAME`<br><br>hostname:v2 기능이 활성화된 경우에만 사용 가능 | *String* | |
| **`https-key-store-file`**<br><br>별도 파일을 지정하는 대신 인증서 정보를 보유하는 키 스토어(key store).<br><br>**CLI:** `--https-key-store-file`<br>**Env:** `KC_HTTPS_KEY_STORE_FILE` | *File* | |
| **`https-key-store-password`**<br><br>키 스토어 파일의 비밀번호.<br><br>**CLI:** `--https-key-store-password`<br>**Env:** `KC_HTTPS_KEY_STORE_PASSWORD` | *String* | `password` |
| **`health-enabled`** (빌드 옵션)<br><br>서버가 헬스 체크 엔드포인트를 노출할지 여부.<br><br>활성화된 경우, `/health`, `/health/ready`, `/health/live` 엔드포인트에서 헬스 체크를 사용할 수 있습니다.<br><br>**CLI:** `--health-enabled`<br>**Env:** `KC_HEALTH_ENABLED` | `true`, `false` | `false` |
| **`metrics-enabled`** (빌드 옵션)<br><br>서버가 메트릭을 노출할지 여부.<br><br>활성화된 경우, `/metrics` 엔드포인트에서 메트릭을 사용할 수 있습니다.<br><br>**CLI:** `--metrics-enabled`<br>**Env:** `KC_METRICS_ENABLED` | `true`, `false` | `false` |
