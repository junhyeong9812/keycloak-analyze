---
source: https://www.keycloak.org/server/configuration-production
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 프로덕션 환경을 위한 Keycloak 설정
> 원문 제목(EN): Configuring Keycloak for production
> 원문: https://www.keycloak.org/server/configuration-production

Keycloak 프로덕션 환경은 수천 명의 사용자를 지원하는 온프레미스(on-premise) 배포부터 수백만 명의 사용자를 처리하는 배포까지, 다양한 규모의 배포에 대해 안전한 인증(authentication) 및 권한 부여(authorization)를 제공합니다.

이 가이드는 프로덕션 준비(production ready) Keycloak 환경을 위해 필요한 일반적인 설정 영역을 설명합니다. 이 정보는 실제 구현 방법이 아닌 일반적인 개념에 초점을 맞추고 있으며, 구체적인 구현은 사용자의 환경에 따라 달라집니다. 이 가이드에서 다루는 핵심 사항은 컨테이너화(containerized), 온프레미스, GitOps, Ansible 등 모든 환경에 적용됩니다.

## 프로덕션 환경에서의 지원 설정

Keycloak에서 지원되는 플랫폼, Java 버전, 데이터베이스, 기타 시스템 요구사항에 대한 개요는 [Supported Configurations](https://www.keycloak.org/server/supported-configurations)를 참조하십시오.

## 보안 통신을 위한 TLS

Keycloak은 민감한 데이터를 지속적으로 교환하기 때문에, Keycloak으로의 모든 통신과 Keycloak에서 나가는 모든 통신에는 보안 통신 채널이 필요합니다. 여러 공격 벡터(attack vector)를 방지하기 위해 해당 채널에 TLS를 통한 HTTP, 즉 HTTPS를 활성화합니다.

Keycloak의 보안 통신 채널을 설정하려면 [Configuring TLS](https://www.keycloak.org/server/enabletls)와 [Configuring outgoing HTTP requests](https://www.keycloak.org/server/outgoinghttp)를 참조하십시오.

Keycloak의 캐시(cache) 통신을 보호하려면 [Configuring distributed caches](https://www.keycloak.org/server/caching)를 참조하십시오.

## Keycloak의 호스트명(hostname)

프로덕션 환경에서 Keycloak 인스턴스는 일반적으로 사설 네트워크(private network)에서 실행되지만, Keycloak은 보호할 애플리케이션과 통신하기 위해 특정 공개 엔드포인트(public facing endpoints)를 외부에 노출해야 합니다.

엔드포인트 카테고리의 세부 내용과 공개 호스트명 설정 방법에 대해서는 [Configuring the hostname (v2)](https://www.keycloak.org/server/hostname)를 참조하십시오.

### 다른 호스트명으로 Keycloak 관리 API 및 UI 노출

Keycloak 관리 REST API와 콘솔(Console)은 로그인 플로우(login flows) 등에 사용되는 공개 프론트엔드(public frontend) URL과는 다른 호스트명 또는 컨텍스트 경로(context-path)로 노출하는 것이 모범 사례(best practice)로 여겨집니다. 이 분리를 통해 관리 인터페이스가 공공 인터넷에 노출되지 않도록 하여 공격 표면(attack surface)을 줄일 수 있습니다.

> **경고(WARNING):** REST API가 공개적으로 노출될 의도가 없다면, 역방향 프록시(reverse proxy) 레벨에서 해당 REST API에 대한 접근을 차단해야 합니다.

자세한 내용은 [Configuring the hostname (v2)](https://www.keycloak.org/server/hostname)를 참조하십시오.

## 분산 환경에서의 역방향 프록시(reverse proxy)

[Configuring the hostname (v2)](https://www.keycloak.org/server/hostname)에 더하여, 프로덕션 환경에는 일반적으로 역방향 프록시(reverse proxy) / 로드 밸런서(load balancer) 컴포넌트가 포함됩니다. 이 컴포넌트는 회사 또는 조직에서 사용하는 네트워크에 대한 접근을 분리하고 통합합니다. Keycloak 프로덕션 환경에서 이 컴포넌트는 권장됩니다.

Keycloak에서 프록시 통신 모드를 설정하는 방법에 대해서는 [Configuring a reverse proxy](https://www.keycloak.org/server/reverseproxy)를 참조하십시오. 해당 가이드에서는 공개 접근으로부터 숨겨야 할 경로와 Keycloak이 애플리케이션을 보호할 수 있도록 노출해야 할 경로도 안내합니다.

## 대기 요청 수 제한

프로덕션 환경은 과부하(overload) 상황으로부터 스스로를 보호하여, 가능한 한 많은 유효한 요청에 응답하고 상황이 정상으로 돌아왔을 때 일반 운영을 재개할 수 있어야 합니다. 이를 위한 한 가지 방법은 특정 임계값(threshold)에 도달하면 추가 요청을 거부하는 것입니다.

부하 분산(load shedding)은 환경의 로드 밸런서를 포함한 모든 레벨에서 구현되어야 합니다. 이에 더하여, Keycloak에는 즉시 처리되지 못해 대기열(queue)에 들어가야 하는 요청의 수를 제한하는 기능이 있습니다. 기본적으로는 아무런 제한이 설정되어 있지 않습니다. `http-max-queued-requests` 옵션을 설정하여 대기 요청 수를 환경에 맞는 임계값으로 제한하십시오. 이 제한을 초과하는 요청은 즉시 `503 Server not Available` 응답을 받게 됩니다.

## 서버 부트스트랩(bootstrap) 동작

데이터베이스 마이그레이션(database migrations)과 같은 서버 초기화는 완료하는 데 상당한 시간이 걸릴 수 있습니다. Keycloak이 헬스(health) 엔드포인트를 노출하도록 설정된 경우, 서버는 초기화가 백그라운드에서 진행되는 동안 HTTP(S) 및 관리 엔드포인트를 열게 됩니다. 이를 통해 시작(startup) 및 활성(liveness) 프로브(probe)가 조기에 UP을 보고하여 Kubernetes와 같은 오케스트레이터(orchestrator)가 장시간 실행되는 마이그레이션 중에 컨테이너를 종료하는 것을 방지하면서, 준비(readiness) 프로브는 초기화가 완료될 때까지 DOWN을 보고합니다.

Keycloak을 프록시 또는 로드 밸런서 뒤에서 실행하는 경우, `/health/ready` 경로로 HTTP 헬스 체크를 설정하여 초기화를 완료한 인스턴스에만 트래픽이 라우팅되도록 하십시오.

HTTP 헬스 체크가 불가능하거나 초기화 완료 후에만 서버가 연결을 허용하도록 설정하려면, 다음 옵션으로 Keycloak을 시작하십시오:

```bash
bin/kc.[sh|bat] start --server-async-bootstrap=false
```

이 설정을 사용하면 Keycloak은 부트스트랩이 완료되고 서버가 요청을 처리할 준비가 된 후에만 엔드포인트를 엽니다.

## 프로덕션 등급 데이터베이스

Keycloak이 사용하는 데이터베이스는 Keycloak의 전반적인 성능, 가용성(availability), 신뢰성(reliability) 및 무결성(integrity)에 매우 중요합니다. 지원되는 데이터베이스를 설정하는 방법에 대해서는 [Configuring the database](https://www.keycloak.org/server/db)를 참조하십시오.

## 클러스터(cluster)에서 Keycloak 실행

Keycloak 인스턴스가 다운되어도 사용자가 계속 로그인할 수 있도록 보장하기 위해, 일반적인 프로덕션 환경에는 두 개 이상의 Keycloak 인스턴스가 포함됩니다.

Keycloak은 JGroups와 Infinispan 위에서 실행되며, 이 둘은 클러스터 시나리오를 위한 신뢰할 수 있는 고가용성(high-availability) 스택을 제공합니다. 기본 설정에서 노드 간 통신은 TLS를 사용하여 암호화됩니다.

여러 노드 사용, 다양한 캐시, 환경에 적합한 스택에 대한 자세한 내용은 [Configuring distributed caches](https://www.keycloak.org/server/caching)를 참조하십시오.

### 방화벽(Firewall) 포트 설정

Keycloak 서버 간에 정상적인 네트워크 통신을 위해 일련의 네트워크 포트를 열어야 합니다. [Configuring distributed caches](https://www.keycloak.org/server/caching#network-ports)를 참조하십시오. 해당 문서에서 열어야 할 포트와 그 용도를 설명합니다.

## IPv4 또는 IPv6로 Keycloak 서버 설정

시스템 프로퍼티(system properties) `java.net.preferIPv4Stack`과 `java.net.preferIPv6Addresses`는 IPv4 또는 IPv6 주소와 함께 사용하도록 JVM을 설정하는 데 사용됩니다.

기본적으로 Keycloak은 IPv4 및 IPv6 주소를 통해 동시에 접근할 수 있습니다. IPv4 주소만으로 실행하려면 `java.net.preferIPv4Stack=true` 프로퍼티를 지정해야 합니다. 이 설정은 호스트명에서 IP 주소로의 변환이 항상 IPv4 주소 형태를 반환하도록 보장합니다.

이러한 시스템 프로퍼티는 `JAVA_OPTS_APPEND` 환경 변수를 통해 편리하게 설정할 수 있습니다. 예를 들어, IP 스택 선호도를 IPv4로 변경하려면 다음과 같이 환경 변수를 설정하십시오:

```bash
export JAVA_OPTS_APPEND="-Djava.net.preferIPv4Stack=true"
```

분산 캐시가 클러스터를 구성할 수 있도록 IPv6 전용 서버를 설정하려면, 다음과 같이 환경 변수를 설정하십시오:

```bash
export JAVA_OPTS_APPEND="-Djava.net.preferIPv4Stack=false -Djava.net.preferIPv6Addresses=true"
```

자세한 내용은 [Configuring distributed caches](https://www.keycloak.org/server/caching#network-bind-address)를 참조하십시오.

## 향상된 HTTP 성능 미리보기(Preview)

> **참고(NOTE):** HTTP 레이어의 성능 향상을 위한 최적화된 JSON 직렬화기(serializer)는 **미리보기(Preview)** 기능이며 완전히 지원되지 않습니다. 이 기능은 기본적으로 비활성화되어 있습니다.
>
> 이 기능을 지원(supported) 단계로 승격하기 위해 더 많은 피드백을 수집하고 있습니다. [이 토론](https://github.com/keycloak/keycloak/discussions/43484)에서 문제에 대한 피드백을 공유해 주십시오.
>
> 활성화하려면 `--features=preview` 또는 `--features=http-optimized-serializers` 옵션으로 서버를 시작하십시오.

프로덕션 환경에서 HTTP 레이어의 성능은 매우 중요합니다. 모든 요청이 이 레이어를 통과하므로, 전반적인 시스템 응답성(responsiveness), 확장성(scalability), 사용자 경험의 핵심 요소가 됩니다.

이 기능은 Keycloak이 HTTP 요청과 응답에서 JSON 데이터를 처리하는 방식을 개선합니다. 그 결과 측정 가능한 이점을 갖는 더 효율적인 런타임을 제공합니다:

- 처리량(throughput) 약 5% 향상
- 더 안정적인 응답 시간
- 시스템 리소스 사용량 감소

이러한 개선 사항은 대규모에서 더욱 원활하고 예측 가능한 성능을 보장하는 동시에 프로덕션 시스템 운영 비용을 낮추는 데 도움이 됩니다.

알려진 유일한 절충점(tradeoff)은 특정 작업이 런타임이 아닌 빌드 시간으로 이동함에 따라 빌드 시간이 약 6% 증가한다는 것입니다.

이 기능은 다음과 같이 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] start --features=http-optimized-serializers
```
