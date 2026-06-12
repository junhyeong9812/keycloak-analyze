---
source: https://www.keycloak.org/server/caching
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 분산 캐시 구성하기
> 원문 제목(EN): Configuring distributed caches
> 원문: https://www.keycloak.org/server/caching

캐싱(caching) 레이어를 구성하여 여러 Keycloak 인스턴스를 클러스터링하고 성능을 향상시킵니다.

Keycloak은 고가용성(high availability)과 다중 노드 클러스터 환경을 위해 설계되었습니다.
현재의 분산 캐시 구현은 고성능 분산 인메모리(in-memory) 데이터 그리드인 [Infinispan](https://infinispan.org) 위에 구축되어 있습니다.

## 분산 캐시 활성화

`start` 명령을 사용하여 Keycloak을 프로덕션 모드로 시작하면, 캐싱이 활성화되고 네트워크에 있는 모든 Keycloak 노드가 자동으로 검색됩니다.

기본적으로 캐시는 TCP 전송을 기반으로 하며 구성된 데이터베이스를 사용하여 클러스터에 참가하는 노드를 추적하는 `jdbc-ping` 스택을 사용합니다.
Keycloak은 미리 정의된 기본 전송 스택(transport stack) 중에서 선택하거나, 이 가이드의 뒷부분에서 설명하는 것처럼 자신만의 커스텀 스택을 정의할 수 있습니다.

분산 Infinispan 캐싱을 명시적으로 활성화하려면 다음 명령을 실행합니다:

```bash
bin/kc.[sh|bat] start --cache=ispn
```

`start-dev` 명령을 사용하여 Keycloak을 개발 모드로 시작하면, Keycloak은 로컬 캐시만 사용하며 `--cache=local` 옵션이 암묵적으로 설정되어 분산 캐시가 완전히 비활성화됩니다.
`local` 캐시 모드는 개발 및 테스트 목적으로만 사용하도록 의도되어 있습니다.

## 캐시 구성하기

Keycloak은 `conf/cache-ispn.xml` 경로에 표준 [Infinispan 설정 파일](https://infinispan.org/docs/stable/titles/configuring/configuring.html)을 제공합니다.
이 파일은 캐시 컨테이너(cache-container)와 JGroups 전송에 사용되는 기본 구성을 포함합니다.

다음 표는 Keycloak이 사용하는 특정 캐시들의 개요를 보여줍니다:

| 캐시 이름 | 캐시 유형 | 설명 |
|---|---|---|
| realms | Local | 영속(persisted) 렐름(realm) 데이터 캐시 |
| users | Local | 영속 사용자 데이터 캐시 |
| authorization | Local | 영속 인가(authorization) 데이터 캐시 |
| keys | Local | 외부 공개 키 캐시 |
| crl | Local | X.509 인증기(authenticator) CRL 캐시 |
| work | Replicated | 노드 간 무효화(invalidation) 메시지 전파 |
| authenticationSessions | Distributed | 인증 프로세스 중 생성/소멸/만료되는 인증 세션 캐시 |
| sessions | Distributed | 영속 사용자 세션 데이터 캐시 |
| clientSessions | Distributed | 영속 클라이언트 세션 데이터 캐시 |
| offlineSessions | Distributed | 영속 오프라인 사용자 세션 데이터 캐시 |
| offlineClientSessions | Distributed | 영속 오프라인 클라이언트 세션 데이터 캐시 |
| loginFailures | Distributed | 로그인 실패 추적, 부정행위 탐지 |
| actionTokens | Distributed | 액션 토큰(action token) 캐시 |

### 캐시 유형 및 기본값

**로컬 캐시(Local caches)**

Keycloak은 데이터베이스에 대한 불필요한 왕복 요청을 피하기 위해 영속 데이터를 로컬에 캐시합니다.

다음 데이터는 로컬 캐시를 사용하여 클러스터의 각 노드에 로컬로 유지됩니다:

- 클라이언트, 역할(role), 그룹 등 관련 데이터를 포함한 **realms**
- 부여된 역할 및 그룹 멤버십 등 관련 데이터를 포함한 **users**
- 리소스(resource), 권한(permission), 정책(policy) 등 관련 데이터를 포함한 **authorization**
- **keys**

realms, users, authorization의 로컬 캐시는 기본적으로 최대 10,000개의 항목을 보유하도록 구성됩니다.
로컬 키 캐시는 기본적으로 최대 1,000개의 항목을 보유하며 기본 만료 시간은 1시간입니다.
따라서 키는 외부 클라이언트나 아이덴티티 공급자(identity provider)로부터 주기적으로 강제 다운로드됩니다.

최적의 런타임 성능을 달성하고 데이터베이스에 대한 추가 왕복 요청을 피하려면, 각 캐시의 최대 항목 수가 데이터베이스 크기와 일치하는지 확인하는 것이 좋습니다. 더 많은 항목을 캐시할수록 서버가 데이터베이스에서 데이터를 가져오는 빈도가 줄어듭니다. 메모리 사용량과 성능 사이의 트레이드오프를 평가해야 합니다.

**로컬 캐시의 무효화(Invalidation of local caches)**

로컬 캐싱은 성능을 향상시키지만 다중 노드 환경에서 과제를 추가합니다.

한 Keycloak 노드가 공유 데이터베이스의 데이터를 업데이트하면, 다른 모든 노드는 이를 인지하여 자신의 캐시에서 해당 데이터를 무효화해야 합니다.

`work` 캐시는 복제 캐시(replicated cache)로, 이러한 무효화 메시지를 전송하는 데 사용됩니다. 이 캐시의 항목/메시지는 수명이 매우 짧으며, 시간이 지남에 따라 이 캐시의 크기가 증가하는 것을 예상해서는 안 됩니다.

**인증 세션(Authentication sessions)**

인증 세션은 사용자가 인증을 시도할 때마다 생성됩니다. 인증 프로세스가 완료되거나 만료 시간에 도달하면 자동으로 소멸됩니다.

`authenticationSessions` 분산 캐시는 인증 프로세스 중에 인증 세션 및 관련 데이터를 저장하는 데 사용됩니다.

분산 캐시에 의존함으로써 인증 세션은 클러스터의 모든 노드에서 사용 가능하므로, 사용자는 인증 상태를 잃지 않고 어떤 노드로도 리다이렉트될 수 있습니다. 그러나 프로덕션 배포에서는 항상 세션 어피니티(session affinity)를 고려하고 사용자를 세션이 처음 생성된 노드로 리다이렉트하는 것을 우선시해야 합니다. 그렇게 함으로써 노드 간의 불필요한 상태 전송을 피하고 CPU, 메모리, 네트워크 활용도를 개선할 수 있습니다.

**사용자 세션(User sessions)**

사용자가 인증되면 사용자 세션이 생성됩니다. 사용자 세션은 활성 사용자와 그 상태를 추적하여 자격증명을 다시 입력하지 않고도 어떤 애플리케이션에든 원활하게 인증할 수 있도록 합니다. 각 애플리케이션에 대해 사용자는 클라이언트 세션으로 인증하며, 이를 통해 서버는 사용자가 인증된 애플리케이션과 애플리케이션별 상태를 추적할 수 있습니다.

사용자 및 클라이언트 세션은 사용자가 로그아웃하거나, 클라이언트가 토큰 취소를 수행하거나, 만료 시간에 도달하면 자동으로 소멸됩니다.

세션 데이터는 기본적으로 데이터베이스에 저장되며 다음 캐시에 온디맨드(on-demand)로 로드됩니다:

- `sessions`
- `clientSessions`

분산 캐시에 의존함으로써 캐시된 사용자 및 클라이언트 세션은 클러스터의 모든 노드에서 사용 가능하므로, 데이터베이스에서 세션 데이터를 로드할 필요 없이 어떤 노드로도 리다이렉트될 수 있습니다. 그러나 프로덕션 배포에서는 항상 세션 어피니티를 고려하고 사용자를 세션이 처음 생성된 노드로 리다이렉트하는 것을 우선시해야 합니다. 그렇게 함으로써 노드 간의 불필요한 상태 전송을 피하고 CPU, 메모리, 네트워크 활용도를 개선할 수 있습니다.

사용자 세션 및 클라이언트 세션에 대한 이러한 인메모리 캐시는 기본적으로 노드당 10,000개의 항목으로 제한되며, 이는 대규모 설치에서 Keycloak의 전체 메모리 사용량을 줄입니다.
내부 캐시는 각 캐시 항목에 대해 단일 소유자(single owner)로만 실행됩니다.

**오프라인 사용자 세션(Offline user sessions)**

OpenID Connect 공급자로서, 서버는 사용자를 인증하고 오프라인 토큰을 발급할 수 있습니다. 성공적인 인증 후 오프라인 토큰을 발급하면, 서버는 오프라인 사용자 세션과 오프라인 클라이언트 세션을 생성합니다.

오프라인 세션을 저장하는 데 다음 캐시가 사용됩니다:

- offlineSessions
- offlineClientSessions

사용자 및 클라이언트 세션 캐시와 마찬가지로, 오프라인 사용자 및 클라이언트 세션 캐시도 기본적으로 노드당 10,000개의 항목으로 제한됩니다. 메모리에서 제거된 항목은 필요할 때 데이터베이스에서 온디맨드로 로드됩니다.

**비밀번호 무차별 대입 감지(Password brute force detection)**

`loginFailures` 분산 캐시는 실패한 로그인 시도에 대한 데이터를 추적하는 데 사용됩니다.
이 캐시는 다중 노드 Keycloak 설정에서 무차별 대입 보호(Brute Force Protection) 기능이 동작하는 데 필요합니다.

**액션 토큰(Action tokens)**

액션 토큰은 사용자가 비동기적으로 작업을 확인해야 하는 시나리오에 사용됩니다. 예를 들어 비밀번호 찾기 흐름에서 발송하는 이메일의 경우가 해당됩니다.
`actionTokens` 분산 캐시는 액션 토큰에 대한 메타데이터를 추적하는 데 사용됩니다.

> **팁(TIP):** `--log-level=info,org.keycloak.connections.infinispan.DefaultInfinispanConnectionProviderFactory:debug`를 구성하여 로그에서 적용된 Infinispan 설정을 확인할 수 있습니다.

### 휘발성 사용자 세션(Volatile user sessions)

기본적으로 일반 사용자 세션은 데이터베이스에 저장되고 캐시에 온디맨드로 로드됩니다.
Keycloak을 구성하여 일반 사용자 세션을 캐시에만 저장하고 데이터베이스 호출을 최소화할 수 있습니다.

이 설정에서는 모든 세션이 인메모리에 저장되므로 두 가지 부작용이 발생합니다:

- 모든 Keycloak 노드가 재시작될 때 세션이 손실됩니다.
- 메모리 소비가 증가합니다.

휘발성 사용자 세션을 사용하는 경우, 캐시가 사용자 및 클라이언트 세션의 신뢰할 수 있는 소스(source of truth)가 됩니다.
Keycloak은 메모리에 저장할 수 있는 항목 수를 자동으로 조정하고, 데이터 손실을 방지하기 위해 복사본(copies) 수를 늘립니다.

이 설정을 활성화하려면 다음 단계를 따르십시오:

1. 다음 명령을 사용하여 `persistent-user-sessions` 기능을 비활성화합니다:

   ```
   bin/kc.sh start --features-disabled=persistent-user-sessions ...
   ```

> **참고(NOTE):** `multi-site` 기능이 활성화된 경우 `persistent-user-sessions`를 비활성화할 수 없습니다.

### 캐시 최대 크기 구성하기

메모리 사용량을 줄이기 위해, 특정 캐시에 저장되는 항목 수의 상한선을 설정할 수 있습니다. 캐시에 상한선을 지정하려면 `--cache-embedded-${CACHE_NAME}-max-count=` 커맨드라인 인수를 제공해야 하며, `${CACHE_NAME}`은 상한선을 적용하려는 캐시 이름으로 교체합니다. 예를 들어, `offlineSessions` 캐시에 `1000`의 상한선을 적용하려면 `--cache-embedded-offline-sessions-max-count=1000`으로 구성합니다. 다음 캐시에는 상한선을 정의할 수 없습니다:
`actionToken`, `authenticationSessions`, `loginFailures`, `work`.

휘발성 세션이 활성화된 경우 `sessions`, `clientSessions`에 대한 최대 캐시 크기 설정은 지원되지 않습니다.

### 자체 캐시 구성 파일 지정하기

자체 캐시 구성 파일을 지정하려면 다음 명령을 실행합니다:

```bash
bin/kc.[sh|bat] start --cache-config-file=my-cache-file.xml
```

구성 파일은 절대 경로 또는 `conf/` 디렉토리를 기준으로 한 상대 경로일 수 있습니다.

### 캐시 구성 기본값 수정하기

Keycloak은 예상되는 구성으로 모든 필요한 캐시를 자동으로 생성합니다. `conf/cache-ispn.xml` 또는 `--cache-config-file`을 통해 제공한 자체 파일에서 추가 캐시를 추가하거나 기본 캐시 구성을 재정의할 수 있습니다.

로그에서 적용된 Infinispan 구성을 확인하려면 `--log-level=info,org.keycloak.connections.infinispan.DefaultInfinispanConnectionProviderFactory:debug`를 구성합니다.

> **경고(WARNING):** XML을 통해 기본 캐시 구성을 재정의하는 것은 기술적으로 가능하지만 지원되지 않습니다.
> 이는 기본 캐시 구성이 문제가 있는 것으로 판명된 고급 사용 사례에만 권장됩니다.
> 기본 캐시 구성을 변경하는 유일하게 지원되는 방법은 `cache-...` 옵션을 통해서입니다.

수정된 기본 캐시 구성이 감지될 때 경고 로그가 출력되는 것을 방지하려면, 다음 옵션을 추가합니다:

```bash
bin/kc.[sh|bat] start --cache-config-mutate=true
```

### 원격 서버를 위한 CLI 옵션

고가용성 및 다중 노드 클러스터 설정을 위한 Keycloak 서버 구성을 위해 `cache-remote-host`, `cache-remote-port`, `cache-remote-username`, `cache-remote-password` CLI 옵션이 도입되어 XML 파일 내의 구성을 간소화합니다.
선언된 CLI 매개변수 중 어느 것이든 존재하면, XML 파일에 원격 저장소(remote store)와 관련된 구성이 없을 것으로 예상됩니다.

#### 보안이 적용되지 않은 Infinispan 서버에 연결하기

> **경고(WARNING):** 프로덕션에서는 보안 비활성화를 권장하지 않습니다!

개발 또는 테스트 환경에서는 보안이 적용되지 않은 Infinispan 서버를 시작하는 것이 더 쉽습니다.
이러한 사용 사례를 위해 CLI 옵션 `cache-remote-tls-enabled`는 Keycloak과 Infinispan 사이의 암호화(TLS)를 비활성화합니다.
Infinispan 서버가 암호화된 연결만 수락하도록 구성된 경우 Keycloak은 시작에 실패합니다.

CLI 옵션 `cache-remote-username`과 `cache-remote-password`는 선택 사항이며, 설정하지 않으면 Keycloak은 자격증명을 제시하지 않고 Infinispan 서버에 연결합니다.
Infinispan 서버에 인증이 활성화된 경우 Keycloak은 시작에 실패합니다.

## 토폴로지 인식 데이터 분산(Topology aware data distribution)

Keycloak을 네트워크 토폴로지(topology)를 인식하도록 구성하면, Infinispan이 데이터를 올바르게 분산할 수 있으므로 하드웨어 장애 시 데이터 가용성이 향상됩니다.
예를 들어 캐시에 `num_owners=2`가 구성된 경우, 가능하면 두 소유자가 동일한 노드에 저장되지 않도록 합니다.

> **참고(NOTE):** 기본적으로 사용자 및 클라이언트 세션은 데이터베이스에 안전하게 저장되며 이 설정의 영향을 받지 않습니다.
> 나머지 분산 캐시는 이 구성의 영향을 받습니다.

구성할 수 있는 토폴로지 정보는 다음과 같습니다:

**Site name(사이트 이름)**

Keycloak 클러스터가 서로 다른 데이터센터 사이에 배포된 경우, 이 옵션을 사용하여 데이터 복제본이 다른 데이터센터에 저장되도록 합니다.
데이터센터가 오프라인이 되거나 장애가 발생할 경우 데이터 손실을 방지합니다.

SPI 옵션 `spi-cache-embedded--default--site-name`(또는 환경 변수 `KC_SPI_CACHE_EMBEDDED__DEFAULT__SITE_NAME`)을 사용합니다.
값 자체는 중요하지 않지만 각 데이터센터는 고유한 값을 가져야 합니다.

예시: `--spi-cache-embedded--default--site-name=site-1`

**Rack name(랙 이름)**

Keycloak 클러스터가 데이터센터의 서로 다른 랙에서 실행되는 경우, 이 옵션을 설정하여 데이터 복제본이 서로 다른 물리적 랙에 저장되도록 합니다.
랙이 갑자기 연결 해제되거나 장애가 발생할 경우 데이터 손실을 방지합니다.

SPI 옵션 `spi-cache-embedded--default--rack-name`(또는 환경 변수 `KC_SPI_CACHE_EMBEDDED__DEFAULT__RACK_NAME`)을 사용합니다.
값 자체는 중요하지 않지만 각 랙은 고유한 값을 가져야 합니다.

예시: `--spi-cache-embedded--default--rack-name=rack-1`

**Machine name(머신 이름)**

예를 들어 가상 머신이나 컨테이너를 사용하여 동일한 물리적 머신에서 여러 Keycloak 인스턴스를 실행하는 경우, 이 옵션을 사용하여 데이터 복제본이 서로 다른 물리적 머신에 저장되도록 합니다.
물리적 머신 장애에 대한 데이터 손실을 방지합니다.

SPI 옵션 `spi-cache-embedded--default--machine-name`(또는 환경 변수 `KC_SPI_CACHE_EMBEDDED__DEFAULT__MACHINE_NAME`)을 사용합니다.
값 자체는 중요하지 않지만 각 머신은 고유한 값을 가져야 합니다.

예시: `--spi-cache-embedded--default--machine-name=machine-1`

> **참고(NOTE):** Keycloak Operator는 Kubernetes 노드를 기반으로 머신 이름을 자동으로 구성합니다.
> 여러 파드(Pod)가 동일한 노드에 스케줄링되더라도 가능한 한 데이터 복제본이 서로 다른 노드에 복제되도록 합니다.
> 단일 노드 장애로 인한 데이터 손실 위험을 더욱 줄이기 위해, 여러 파드가 동일한 노드에 스케줄링되는 것을 방지하는 안티-어피니티(anti-affinity) 규칙 및/또는 토폴로지 분산 제약(topology spread constraints)을 설정하는 것을 권장합니다.

## 전송 스택(Transport stacks)

전송 스택은 클러스터의 Keycloak 노드들이 안정적으로 통신할 수 있도록 합니다.
Keycloak은 다양한 전송 스택을 지원합니다:

- `jdbc-ping`
- `kubernetes`   (deprecated)
- `jdbc-ping-udp`   (deprecated)
- `tcp`   (deprecated)
- `udp`   (deprecated)
- `ec2`   (deprecated)
- `azure`   (deprecated)
- `google`   (deprecated)

특정 캐시 스택을 적용하려면 다음 명령을 실행합니다:

```bash
bin/kc.[sh|bat] start --cache-stack=<stack>
```

기본 스택은 분산 캐시가 활성화된 경우 `jdbc-ping`으로 설정되며, 이는 Keycloak 26.x 릴리스 스트림의 기본값과 하위 호환됩니다.

### 사용 가능한 전송 스택

다음 표는 `--cache-stack` 런타임 옵션 외에 추가 구성 없이 사용할 수 있는 전송 스택을 보여줍니다:

| 스택 이름 | 전송 프로토콜 | 검색(Discovery) |
|---|---|---|
| `jdbc-ping` | TCP | JGroups `JDBC_PING2` 프로토콜을 사용하는 데이터베이스 레지스트리. |
| `jdbc-ping-udp` (deprecated) | UDP | JGroups `JDBC_PING2` 프로토콜을 사용하는 데이터베이스 레지스트리. |

다음 표는 `--cache-stack` 런타임 옵션과 최소한의 구성으로 사용할 수 있는 전송 스택을 보여줍니다:

| 스택 이름 | 전송 프로토콜 | 검색(Discovery) |
|---|---|---|
| `kubernetes` (deprecated) | TCP | JGroups `DNS_PING` 프로토콜을 사용하는 DNS 확인. 헤드리스 서비스(headless service) FQDN으로 `jgroups.dns.query`를 설정해야 합니다. |
| `tcp` (deprecated) | TCP | JGroups `MPING` 프로토콜을 사용하는 IP 멀티캐스트. 각 클러스터에 고유한 `jgroups.mcast_addr` 또는 `jgroups.mcast_port`를 구성하는 방법은 아래를 참조하십시오. |
| `udp` (deprecated) | UDP | JGroups `PING` 프로토콜을 사용하는 IP 멀티캐스트. 각 클러스터에 고유한 `jgroups.mcast_addr` 또는 `jgroups.mcast_port`를 구성하는 방법은 아래를 참조하십시오. |

`tcp`, `udp` 또는 `jdbc-ping-udp` 스택을 사용할 때, 각 클러스터는 서로 다른 멀티캐스트 주소 및/또는 포트를 사용하여 노드가 별개의 클러스터를 형성하도록 해야 합니다.
기본적으로 Keycloak은 `jgroups.mcast_addr`에 대해 `239.6.7.8`을 멀티캐스트 주소로 사용하고, 멀티캐스트 포트 `jgroups.mcast_port`에 대해 `46655`를 사용합니다.

> **참고(NOTE):** `JAVA_OPTS_APPEND` 환경 변수 또는 CLI 명령에서 `-D<property>=<value>`를 사용하여 속성을 전달합니다.

**추가 스택**

위에서 사용 가능한 스택 중 하나를 사용하는 것이 권장됩니다.
추가 스택은 Infinispan에서 제공되지만, 이를 구성하는 방법은 이 가이드의 범위를 벗어납니다.
추가 문서는 [Infinispan 클러스터 전송 설정](https://infinispan.org/docs/stable/titles/embedding/embedding.html#cluster-transport) 및 [JGroups 스택 커스터마이징](https://infinispan.org/docs/stable/titles/embedding/embedding.html#customizing-jgroups-stacks_cluster-transport)을 참조하십시오.

## 전송 스택 보안 설정(Securing transport stacks)

TCP 기반 전송 스택(기본 구성이기도 함)에 대해 TLS를 사용한 암호화가 기본적으로 활성화되어 있습니다.
TCP 기반 전송 스택을 사용하는 한 추가 CLI 옵션이나 캐시 XML 수정은 필요하지 않습니다.

> **참고(NOTE):** `UDP` 또는 `TCP_NIO2` 기반의 전송 스택을 사용하는 경우, 다음과 같이 전송 스택의 암호화를 구성합니다:
>
> 1. `cache-embedded-mtls-enabled` 옵션을 `false`로 설정합니다.
> 2. [JGroups 암호화 문서](http://jgroups.org/manual5/index.html#ENCRYPT) 및 [클러스터 전송 암호화](https://infinispan.org/docs/stable/titles/embedding/embedding.html#secure-cluster-transport)의 문서를 참조합니다.

TLS가 활성화된 경우, Keycloak은 연결을 보호하기 위해 자체 서명된 RSA 2048 비트 인증서를 자동 생성하고 TLS 1.3을 사용하여 통신을 보호합니다.
키와 인증서는 데이터베이스에 저장되어 모든 노드에서 사용 가능합니다.
기본적으로 인증서는 60일 동안 유효하며 런타임에 30일마다 교체됩니다.
이를 변경하려면 `cache-embedded-mtls-rotation-interval-days` 옵션을 사용합니다.

### 서비스 메시(service mesh) 내에서 실행하기

Istio와 같은 서비스 메시를 사용할 때, 상호 인증(mutual authentication)이 올바르게 작동하려면 Keycloak 파드(Pod) 간에 직접 mTLS 통신을 허용해야 할 수 있습니다.
그렇지 않으면 잘못된 인증서가 제시되었음을 나타내는 `JGRP000006: failed accepting connection from peer SSLSocket`과 같은 오류 메시지가 표시될 수 있으며, 클러스터가 올바르게 구성되지 않을 수 있습니다.

그런 다음 Keycloak 파드 간에 직접 mTLS 통신을 허용하거나, 서비스 메시 전송 보안을 사용하여 통신을 암호화하고 피어를 인증하는 방법 중 하나를 선택할 수 있습니다.

Istio를 사용할 때 Keycloak에 대해 직접 mTLS 통신을 허용하려면:

- 다음 구성을 적용하여 직접 통신을 허용합니다.

  ```yaml
  apiVersion: security.istio.io/v1beta1
  kind: PeerAuthentication
  metadata:
    name: infinispan-allow-nomtls
  spec:
    selector:
      matchLabels:
        app: keycloak # (1)
    portLevelMtls:
      "7800": # (2)
        mode: PERMISSIVE
  ```

  1. Keycloak 배포에 맞게 레이블을 업데이트합니다.
  2. 포트 7800이 기본값입니다. 데이터 전송 포트를 변경하는 경우 이를 조정하십시오.

대안으로, mTLS 통신을 비활성화하고 서비스 메시를 사용하여 트래픽을 암호화하려면:

- `cache-embedded-mtls-enabled` 옵션을 `false`로 설정합니다.
- 서비스 메시를 구성하여 데이터 전송 포트(기본값: 7800)에 대해 다른 Keycloak 파드에서의 트래픽만 허용합니다.

### 자체 키와 인증서 제공하기

표준 설정에서는 권장되지 않지만, 특정 설정에서 꼭 필요한 경우 전송 스택에 대한 인증서가 포함된 키스토어(keystore)를 수동으로 구성할 수 있습니다. `cache-embedded-mtls-key-store-file`은 키스토어 경로를 설정하고, `cache-embedded-mtls-key-store-password`는 이를 복호화하는 비밀번호를 설정합니다.
트러스트스토어(truststore)에는 연결을 허용할 유효한 인증서가 포함되어 있으며, `cache-embedded-mtls-trust-store-file`(트러스트스토어 경로)과 `cache-embedded-mtls-trust-store-password`(복호화 비밀번호)로 구성할 수 있습니다.
무단 접근을 제한하려면 항상 각 Keycloak 배포에 자체 서명된 인증서를 사용하십시오.

## 네트워크 포트(Network Ports)

건강한 Keycloak 클러스터링을 위해 일부 네트워크 포트를 열어야 합니다.
아래 표는 `jdbc-ping` 스택에 대해 열어야 하는 TCP 포트와 해당 포트를 통과하는 트래픽에 대한 설명을 보여줍니다.

| 포트 | 옵션 | 속성 | 설명 |
|---|---|---|---|
| `7800` | `cache-embedded-network-bind-port` | `jgroups.bind.port` | 유니캐스트(unicast) 데이터 전송. |
| `57800` | | `jgroups.fd.port-offset` | `FD_SOCK2` 프로토콜에 의한 장애 감지. 소켓의 갑작스러운 닫힘을 수신하여 Keycloak 서버 장애를 의심합니다. `jgroups.fd.port-offset` 속성은 `cache-embedded-network-bind-port` 옵션 또는 `jgroups.bind.port` 속성으로부터의 오프셋을 정의합니다. 기본적으로 오프셋은 50000으로 설정되어 장애 감지 포트가 57800이 됩니다. |

> **참고(NOTE):** 필요한 포트에 대한 옵션이 없는 경우, `JAVA_OPTS_APPEND` 환경 변수 또는 CLI 명령에서 시스템 속성 `-D<property>=<value>`를 사용하여 구성합니다.

## 네트워크 바인드 주소(Network bind address)

건강한 Keycloak 클러스터링을 위해 네트워크 포트는 클러스터의 다른 모든 노드에서 접근 가능한 인터페이스에 바인딩되어야 합니다.

기본적으로 사이트 로컬(non-routable) IP 주소(예: 192.168.0.0/16 또는 10.0.0.0/8 주소 범위)를 선택합니다.

주소를 재정의하려면 `cache-embedded-network-bind-address=<IP>` 옵션을 설정합니다.

다음 특수 값도 인식됩니다:

| 값 | 설명 |
|---|---|
| `GLOBAL` | 사용 가능한 경우 글로벌 IP 주소를 선택합니다. 사용 불가능한 경우 `SITE_LOCAL`로 폴백합니다. |
| `SITE_LOCAL` | 사이트 로컬(non-routable) IP 주소(예: 192.168.0.0 또는 10.0.0.0 주소 범위)를 선택합니다. 이것이 기본값입니다. |
| `LINK_LOCAL` | 169.254.1.0에서 169.254.254.255 사이의 링크 로컬 IP 주소를 선택합니다. |
| `NON_LOOPBACK` | 루프백이 아닌 주소를 선택합니다. |
| `LOOPBACK` | 루프백 주소(예: 127.0.0.1)를 선택합니다. |
| `match-interface:<regex>` | 인터페이스 이름에 대한 패턴과 일치하는 주소를 선택합니다. 예: `match-interface:tun0` 또는 `match-interface:eth.*`. |
| `match-address:<regex>` | 호스트 주소에 대한 패턴과 일치하는 주소를 선택합니다. 예: `match-address:192.168.*`. |
| `match-host:<regex>` | 호스트 이름에 대한 패턴과 일치하는 주소를 선택합니다. 예: `match-host:linux.*`. |

IPv6 전용으로 설정하고 Keycloak이 자동으로 바인드 주소를 선택하게 하려면 다음 설정을 사용합니다:

```bash
export JAVA_OPTS_APPEND="-Djava.net.preferIPv4Stack=false -Djava.net.preferIPv6Addresses=true"
```

JGroups 전송에 대한 자세한 내용은 [JGroups 문서 페이지](http://jgroups.org/manual5/index.html#Transport) 또는 [Infinispan 문서 페이지](https://infinispan.org/docs/stable/titles/embedding/embedding.html#cluster-transport)를 확인하십시오.

## 서로 다른 네트워크에서 인스턴스 실행하기

방화벽 뒤에 있거나 컨테이너 안에 있는 경우처럼 서로 다른 네트워크에서 Keycloak 인스턴스를 실행하는 경우, 서로 다른 인스턴스는 로컬 IP 주소로 서로 도달할 수 없습니다.
이런 경우 로컬 IP 주소로의 포트 포워딩(port forwarding) 규칙(때로는 "가상 서버"라고도 함)을 설정합니다.

포트 포워딩을 사용할 때, 각 노드가 다른 노드에 자신의 외부 주소를 올바르게 알릴 수 있도록 다음 옵션을 사용합니다:

| 옵션 | 설명 |
|---|---|
| `cache-embedded-network-external-port` | Keycloak 클러스터의 다른 인스턴스가 이 노드에 연결하기 위해 사용해야 하는 포트. |
| `cache-embedded-network-external-address` | Keycloak의 다른 인스턴스가 이 노드에 연결하기 위해 사용해야 하는 IP 주소. |

## 클러스터 및 네트워크 상태 확인하기

이 섹션에서는 Keycloak 클러스터가 올바르게 구성되었는지, 인스턴스 간의 네트워크 통신이 예상대로 작동하는지 확인하는 방법을 제공합니다.
고가용성과 데이터 일관성을 보장하기 위해 배포 후 이러한 검사를 수행하는 것이 중요합니다.

클러스터가 올바르게 구성되었는지 확인하려면 다음 위치 중 하나를 확인합니다:

- **관리 UI**

  Keycloak Web UI(일반적으로 `https://<your-host>/admin/master/console/#/master/providers`에서 사용 가능)에 접속합니다.
  **Provider Info** 섹션에서 **connectionsInfinispan** 항목을 찾습니다.
  **Show more**를 클릭하여 세부 정보를 확장합니다.
  클러스터 상태 및 개별 캐시 상태에 대한 정보를 찾을 수 있습니다.

  ![Infinispan Cluster Information in Web UI](https://www.keycloak.org/resources/images/guides/server/infinispan_info.png)

- **로그(Logs)**

  Infinispan은 새 인스턴스가 클러스터에 참가하거나 떠날 때마다 클러스터 뷰를 로그에 기록합니다.
  ID가 `ISPN000094`인 로그 항목을 검색합니다.

  건강한 클러스터 뷰는 예상되는 모든 노드를 표시합니다.
  예시:

  ```text
  ISPN000094: Received new cluster view for channel ISPN: [node1-26186|1] (2) [node1-26186, node2-37007]
  ```

  이 로그 항목은 "ISPN"이라는 이름의 클러스터에 현재 2개의 노드(`node1-26186`과 `node2-37007`)가 있음을 나타냅니다.
  `(2)`는 클러스터의 총 노드 수를 확인합니다.

- **메트릭(Metrics)**

  Keycloak은 Prometheus 엔드포인트를 통해 Infinispan 메트릭을 노출하며, Grafana와 같은 도구에서 시각화할 수 있습니다.
  `vendor_cluster_size` 메트릭은 클러스터의 현재 인스턴스 수를 보여줍니다.
  이 메트릭이 클러스터에 구성된 예상 실행 인스턴스 수와 일치하는지 확인해야 합니다.

  자세한 정보는 [클러스터링 메트릭](https://www.keycloak.org/observability/metrics-for-troubleshooting-clustering-and-network#_cluster_size)을 참조하십시오.

## 캐시에서 메트릭 노출하기

캐시의 메트릭은 메트릭이 활성화된 경우 자동으로 노출됩니다.

캐시 메트릭에 대한 히스토그램(histogram)을 활성화하려면 `cache-metrics-histograms-enabled`를 `true`로 설정합니다.
이러한 메트릭은 지연 시간(latency) 분포에 대한 더 많은 인사이트를 제공하지만, 수집 시 성능에 영향을 줄 수 있으므로 이미 포화된 시스템에서 활성화할 때는 주의해야 합니다.

```bash
bin/kc.[sh|bat] start --metrics-enabled=true --cache-metrics-histograms-enabled=true
```

메트릭 활성화 방법에 대한 자세한 내용은 [메트릭으로 인사이트 얻기](https://www.keycloak.org/observability/configuration-metrics)를 참조하십시오.

## 관련 옵션(Relevant options)

| | 유형 또는 값 | 기본값 |
|---|---|---|
| **`cache`**<br>고가용성을 위한 캐시 메커니즘을 정의합니다.<br>_프로덕션 모드에서는 기본적으로 `ispn` 캐시를 사용하여 여러 서버 노드 간에 클러스터를 생성합니다. 개발 모드에서는 기본적으로 `local` 캐시로 클러스터링을 비활성화하며 개발 및 테스트 목적으로만 사용합니다._<br>**CLI:** `--cache`<br>**Env:** `KC_CACHE` | `ispn`, `local` | |
| **`cache-config-file`**<br>캐시 구성을 로드할 파일을 정의합니다.<br>_구성 파일은 `conf/` 디렉토리에 상대적입니다._<br>**CLI:** `--cache-config-file`<br>**Env:** `KC_CACHE_CONFIG_FILE` | _File_ | |
| **`cache-config-mutate`**<br>기본 캐시 구성에 대한 변경을 허용할지 여부를 결정합니다.<br>_기본 캐시 구성이 문제가 있는 것으로 판명된 고급 사용 사례에만 권장됩니다. 기본 캐시 구성을 변경하는 유일하게 지원되는 방법은 다른 `cache-...` 옵션을 통해서입니다._<br>**CLI:** `--cache-config-mutate`<br>**Env:** `KC_CACHE_CONFIG_MUTATE` | `true`, `false` | `false` |
| **`cache-metrics-histograms-enabled`**<br>임베디드 캐시에 대한 메트릭 히스토그램을 활성화합니다.<br>**CLI:** `--cache-metrics-histograms-enabled`<br>**Env:** `KC_CACHE_METRICS_HISTOGRAMS_ENABLED`<br>_메트릭이 활성화된 경우에만 사용 가능_ | `true`, `false` | `false` |
| **`cache-stack`**<br>클러스터 통신 및 노드 검색에 사용할 기본 스택을 정의합니다.<br>_설정하지 않으면 `jdbc-ping`으로 기본 설정됩니다._<br>**CLI:** `--cache-stack`<br>**Env:** `KC_CACHE_STACK`<br>_'cache' 유형이 'ispn'으로 설정된 경우에만 사용 가능_<br>_설정하지 않은 채로 두어 'jdbc-ping'을 사용합니다._<br>**더 이상 사용되지 않는 값: `azure`, `ec2`, `google`, `jdbc-ping-udp`, `kubernetes`, `tcp`, `udp`** | `jdbc-ping`, `kubernetes` (deprecated), `jdbc-ping-udp` (deprecated), `tcp` (deprecated), `udp` (deprecated), `ec2` (deprecated), `azure` (deprecated), `google` (deprecated), 또는 임의 값 | |

### 임베디드 캐시(Embedded Cache)

| | 유형 또는 값 | 기본값 |
|---|---|---|
| **`cache-embedded-authorization-max-count`**<br>authorization 캐시가 인메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--cache-embedded-authorization-max-count`<br>**Env:** `KC_CACHE_EMBEDDED_AUTHORIZATION_MAX_COUNT` | _Integer_ | |
| **`cache-embedded-client-sessions-max-count`**<br>clientSessions 캐시가 인메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--cache-embedded-client-sessions-max-count`<br>**Env:** `KC_CACHE_EMBEDDED_CLIENT_SESSIONS_MAX_COUNT`<br>_임베디드 Infinispan 클러스터가 구성된 경우에만 사용 가능_ | _Integer_ | |
| **`cache-embedded-crl-max-count`**<br>crl 캐시가 인메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--cache-embedded-crl-max-count`<br>**Env:** `KC_CACHE_EMBEDDED_CRL_MAX_COUNT` | _Integer_ | |
| **`cache-embedded-keys-max-count`**<br>keys 캐시가 인메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--cache-embedded-keys-max-count`<br>**Env:** `KC_CACHE_EMBEDDED_KEYS_MAX_COUNT` | _Integer_ | |
| **`cache-embedded-mtls-enabled`**<br>Keycloak 서버 간의 네트워크 통신을 암호화합니다.<br>_키스토어 및 트러스트스토어에 대한 추가 매개변수가 제공되지 않으면 임시 키 쌍과 인증서가 자동으로 생성되고 교체됩니다. 이는 표준 설정에 권장됩니다._<br>**CLI:** `--cache-embedded-mtls-enabled`<br>**Env:** `KC_CACHE_EMBEDDED_MTLS_ENABLED`<br>_TCP 기반 cache-stack을 사용하는 경우에만 사용 가능_ | `true`, `false` | `true` |
| **`cache-embedded-mtls-key-store-file`**<br>키스토어 파일 경로.<br>_키스토어는 TLS 프로토콜이 사용할 인증서를 포함해야 합니다. 기본적으로 conf/ 디렉토리 아래의 `cache-mtls-keystore.p12`를 검색합니다._<br>**CLI:** `--cache-embedded-mtls-key-store-file`<br>**Env:** `KC_CACHE_EMBEDDED_MTLS_KEY_STORE_FILE`<br>_'cache-embedded-mtls-enabled' 속성이 활성화된 경우에만 사용 가능_ | _String_ | |
| **`cache-embedded-mtls-key-store-password`**<br>키스토어에 접근하기 위한 비밀번호.<br>**CLI:** `--cache-embedded-mtls-key-store-password`<br>**Env:** `KC_CACHE_EMBEDDED_MTLS_KEY_STORE_PASSWORD`<br>_'cache-embedded-mtls-enabled' 속성이 활성화된 경우에만 사용 가능_ | _String_ | |
| **`cache-embedded-mtls-rotation-interval-days`**<br>자동 JGroups MTLS 인증서의 교체 주기(일).<br>**CLI:** `--cache-embedded-mtls-rotation-interval-days`<br>**Env:** `KC_CACHE_EMBEDDED_MTLS_ROTATION_INTERVAL_DAYS`<br>_'cache-embedded-mtls-enabled' 속성이 활성화된 경우에만 사용 가능_ | _Integer_ | `30` |
| **`cache-embedded-mtls-trust-store-file`**<br>트러스트스토어 파일 경로.<br>_신뢰할 수 있는 인증서 또는 인증서에 서명한 인증 기관(CA)을 포함해야 합니다. 기본적으로 conf/ 디렉토리 아래의 `cache-mtls-truststore.p12`를 검색합니다._<br>**CLI:** `--cache-embedded-mtls-trust-store-file`<br>**Env:** `KC_CACHE_EMBEDDED_MTLS_TRUST_STORE_FILE`<br>_'cache-embedded-mtls-enabled' 속성이 활성화된 경우에만 사용 가능_ | _String_ | |
| **`cache-embedded-mtls-trust-store-password`**<br>트러스트스토어에 접근하기 위한 비밀번호.<br>**CLI:** `--cache-embedded-mtls-trust-store-password`<br>**Env:** `KC_CACHE_EMBEDDED_MTLS_TRUST_STORE_PASSWORD`<br>_'cache-embedded-mtls-enabled' 속성이 활성화된 경우에만 사용 가능_ | _String_ | |
| **`cache-embedded-network-bind-address`**<br>클러스터링 전송에 사용되는 IP 주소.<br>_기본적으로 SITE_LOCAL이 사용됩니다._<br>**CLI:** `--cache-embedded-network-bind-address`<br>**Env:** `KC_CACHE_EMBEDDED_NETWORK_BIND_ADDRESS`<br>_임베디드 Infinispan 클러스터가 활성화된 경우에만 사용 가능_ | _String_ | |
| **`cache-embedded-network-bind-port`**<br>클러스터링 전송이 바인딩할 포트.<br>_기본적으로 포트 7800이 사용됩니다._<br>**CLI:** `--cache-embedded-network-bind-port`<br>**Env:** `KC_CACHE_EMBEDDED_NETWORK_BIND_PORT`<br>_임베디드 Infinispan 클러스터가 활성화된 경우에만 사용 가능_ | _Integer_ | |
| **`cache-embedded-network-external-address`**<br>클러스터의 다른 인스턴스가 이 노드에 연결하기 위해 사용해야 하는 IP 주소.<br>_예를 들어 이 인스턴스가 방화벽 뒤에 있는 경우처럼 cache-embedded-network-bind-address와 다른 경우에만 설정합니다._<br>**CLI:** `--cache-embedded-network-external-address`<br>**Env:** `KC_CACHE_EMBEDDED_NETWORK_EXTERNAL_ADDRESS`<br>_임베디드 Infinispan 클러스터가 활성화된 경우에만 사용 가능_ | _String_ | |
| **`cache-embedded-network-external-port`**<br>클러스터의 다른 인스턴스가 이 노드에 연결하기 위해 사용해야 하는 포트.<br>_예를 들어 이 인스턴스가 방화벽 뒤에 있는 경우처럼 cache-embedded-network-bind-port와 다른 경우에만 설정합니다._<br>**CLI:** `--cache-embedded-network-external-port`<br>**Env:** `KC_CACHE_EMBEDDED_NETWORK_EXTERNAL_PORT`<br>_임베디드 Infinispan 클러스터가 활성화된 경우에만 사용 가능_ | _Integer_ | |
| **`cache-embedded-offline-client-sessions-max-count`**<br>offlineClientSessions 캐시가 인메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--cache-embedded-offline-client-sessions-max-count`<br>**Env:** `KC_CACHE_EMBEDDED_OFFLINE_CLIENT_SESSIONS_MAX_COUNT`<br>_임베디드 Infinispan 클러스터가 구성된 경우에만 사용 가능_ | _Integer_ | |
| **`cache-embedded-offline-sessions-max-count`**<br>offlineSessions 캐시가 인메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--cache-embedded-offline-sessions-max-count`<br>**Env:** `KC_CACHE_EMBEDDED_OFFLINE_SESSIONS_MAX_COUNT`<br>_임베디드 Infinispan 클러스터가 구성된 경우에만 사용 가능_ | _Integer_ | |
| **`cache-embedded-realms-max-count`**<br>realms 캐시가 인메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--cache-embedded-realms-max-count`<br>**Env:** `KC_CACHE_EMBEDDED_REALMS_MAX_COUNT` | _Integer_ | |
| **`cache-embedded-sessions-max-count`**<br>sessions 캐시가 인메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--cache-embedded-sessions-max-count`<br>**Env:** `KC_CACHE_EMBEDDED_SESSIONS_MAX_COUNT`<br>_임베디드 Infinispan 클러스터가 구성된 경우에만 사용 가능_ | _Integer_ | |
| **`cache-embedded-users-max-count`**<br>users 캐시가 인메모리에 저장할 수 있는 최대 항목 수.<br>**CLI:** `--cache-embedded-users-max-count`<br>**Env:** `KC_CACHE_EMBEDDED_USERS_MAX_COUNT` | _Integer_ | |

### 원격 캐시(Remote Cache)

| | 유형 또는 값 | 기본값 |
|---|---|---|
| **`cache-remote-backup-sites`**<br>외부 Infinispan 클러스터가 Keycloak 데이터를 백업하는 백업 사이트 이름 목록을 구성합니다.<br>**CLI:** `--cache-remote-backup-sites`<br>**Env:** `KC_CACHE_REMOTE_BACKUP_SITES`<br>_원격 호스트가 설정된 경우에만 사용 가능_ | _List_ | |
| **`cache-remote-host`**<br>외부 Infinispan 클러스터의 호스트 이름.<br>_`multi-site` 또는 `clusterless` 기능이 설정된 경우에만 사용 가능._<br>**CLI:** `--cache-remote-host`<br>**Env:** `KC_CACHE_REMOTE_HOST` | _String_ | |
| **`cache-remote-password`**<br>외부 Infinispan 클러스터 인증을 위한 비밀번호.<br>_보안이 적용되지 않은 외부 Infinispan 클러스터에 연결하는 경우 선택 사항입니다. 옵션이 지정된 경우 `cache-remote-username`도 필요합니다._<br>**CLI:** `--cache-remote-password`<br>**Env:** `KC_CACHE_REMOTE_PASSWORD`<br>_원격 호스트가 설정된 경우에만 사용 가능_ | _String_ | |
| **`cache-remote-port`**<br>외부 Infinispan 클러스터의 포트.<br>**CLI:** `--cache-remote-port`<br>**Env:** `KC_CACHE_REMOTE_PORT`<br>_원격 호스트가 설정된 경우에만 사용 가능_ | _Integer_ | `11222` |
| **`cache-remote-tls-enabled`**<br>보안이 적용된 원격 Infinispan 서버와 통신하기 위한 TLS 지원을 활성화합니다.<br>_프로덕션에서는 활성화를 권장합니다._<br>**CLI:** `--cache-remote-tls-enabled`<br>**Env:** `KC_CACHE_REMOTE_TLS_ENABLED`<br>_원격 호스트가 설정된 경우에만 사용 가능_ | `true`, `false` | `true` |
| **`cache-remote-username`**<br>외부 Infinispan 클러스터 인증을 위한 사용자 이름.<br>_보안이 적용되지 않은 외부 Infinispan 클러스터에 연결하는 경우 선택 사항입니다. 옵션이 지정된 경우 `cache-remote-password`도 필요합니다._<br>**CLI:** `--cache-remote-username`<br>**Env:** `KC_CACHE_REMOTE_USERNAME`<br>_원격 호스트가 설정된 경우에만 사용 가능_ | _String_ | |
