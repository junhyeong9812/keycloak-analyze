---
source: https://www.keycloak.org/observability/telemetry
keycloak_version: 26.6.2
translated: 2026-06-03
category: observability
---

# OpenTelemetry로 옵저버빌리티 스택 중앙화하기
> 원문 제목(EN): Centralize your observability stack with OpenTelemetry
> 원문: https://www.keycloak.org/observability/telemetry

[OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/) (OTel)는 분산 시스템 전반에서 텔레메트리(telemetry) 데이터를 일관되고 신뢰할 수 있는 방식으로 수집하기 위해 설계된 오픈 소스 옵저버빌리티(observability) 프레임워크입니다.
이 프로젝트는 [Cloud Native Computing Foundation (CNCF)](https://www.cncf.io/projects/opentelemetry/)의 인큐베이팅(incubating) 프로젝트입니다.
목표는 현대 애플리케이션에서 텔레메트리 데이터를 계측(instrument), 생성 및 내보내기 위한 통합 표준과 도구 세트를 제공하여 복잡한 서비스를 모니터링, 디버깅하고 이해하기 쉽게 만드는 것입니다.

Keycloak의 목표는 OpenTelemetry 로그(Logs), 메트릭(Metrics), 트레이스(Traces)를 지원하여 추가적인 배포 오버헤드 없이 중앙화된 옵저버빌리티 스택을 구성하는 것입니다.

## 일반 옵션

Keycloak은 텔레메트리 데이터 내보내기에 대한 전역 설정을 지원합니다.
즉, 지원되는 모든 컴포넌트에 사용될 단일 [OpenTelemetry 컬렉터(collector)](https://opentelemetry.io/docs/collector/)에 대한 연결 파라미터를 구성할 수 있습니다.

OpenTelemetry를 활성화하려면 최소 하나의 컴포넌트가 켜져 있어야 합니다. 예를 들어 [트레이스(Traces)](#트레이스)를 활성화할 수 있습니다.

> **참고(NOTE):** OpenTelemetry 기능은 기본적으로 *활성화*되어 있습니다. OpenTelemetry 컴포넌트를 비활성화하려면 해당 기능을 비활성화하십시오.

### 엔드포인트(Endpoint)

`telemetry-endpoint` 옵션을 사용하여 모든 컴포넌트에서 공유되는 OpenTelemetry 컬렉터의 전역 엔드포인트를 구성할 수 있습니다.
기본값은 `http://localhost:4317`입니다.

CLI를 통해 엔드포인트를 다음과 같이 변경할 수 있습니다:

```bash
bin/kc.[sh|bat] start --telemetry-endpoint=http://my-otel-endpoint:4317
```

### 서비스 이름(Service name)

텔레메트리 데이터의 내보내기 주체를 식별하는 데 사용되는 전역 OpenTelemetry 서비스 이름을 구성할 수 있습니다.
기본 서비스 이름은 `telemetry-service-name` 속성을 통해 지정된 `keycloak`이며, 이 값은 `telemetry-resource-attributes` 속성에서 정의된 `service.name`보다 우선합니다.

CLI를 통해 서비스 이름을 다음과 같이 변경할 수 있습니다:

```bash
bin/kc.[sh|bat] start --telemetry-service-name=my-keycloak-iam
```

### 프로토콜(Protocol)

Keycloak과 OpenTelemetry 컬렉터 간의 통신 채널로 사용되는 전역 OpenTelemetry 전송 프로토콜을 구성할 수 있습니다.
기본값은 `grpc`입니다.

Keycloak이 지원하는 통신 프로토콜은 다음과 같습니다:

- `grpc` (기본값)
- `http/protobuf`

CLI를 통해 프로토콜을 다음과 같이 변경할 수 있습니다:

```bash
bin/kc.[sh|bat] start --telemetry-protocol=http/protobuf
```

### 요청 헤더(Request headers)

OpenTelemetry 컬렉터로 텔레메트리 데이터를 내보낼 때 전송될 사용자 정의 요청 헤더를 구성할 수 있습니다.
이는 인증 토큰이나 텔레메트리 백엔드에서 요구하는 기타 사용자 정의 헤더를 제공하는 데 유용합니다.

`telemetry-header-<header>` 옵션을 사용하여 모든 텔레메트리 컴포넌트(로그, 메트릭, 트레이스)에 대한 헤더를 설정합니다.

옵션 이름에서 `<header>` 부분을 사용자 정의 헤더 이름으로 교체하십시오.

```bash
bin/kc.[sh|bat] start --telemetry-header-Authorization='Bearer my-token' --telemetry-header-X-Custom-Header=custom-value
```

> **참고(NOTE):** 컴포넌트별 헤더는 해당 컴포넌트에 대해 일반 헤더보다 우선합니다.

## Keycloak CR(Operator)을 통한 구성

Keycloak CR은 텔레메트리에 대한 일급 시민(first-class citizen) 구성 옵션을 가지고 있습니다. 이는 다음과 같이 `spec.telemetry` 스탠자(stanza) 아래에 구성할 수 있습니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  telemetry:
    endpoint: http://my-telemetry:4317          # default 'http://localhost:4317'
    serviceName: my-best-keycloak-telemetry     # default 'keycloak'
    protocol: http/protobuf                     # default 'grpc'
    resourceAttributes:
      service.namespace: keycloak-namespace-telemetry
```

이 필드들은 `telemetry-*` 서버 옵션과 1:1 연관 관계를 갖습니다.

### 모든 OpenTelemetry 컴포넌트 활성화

OpenTelemetry 메트릭, 로그, 트레이스를 활성화하려면 Keycloak CR을 다음과 같이 구성합니다:

> **경고(WARNING):** OpenTelemetry 로그 및 메트릭은 프리뷰/실험적 기능입니다.

```yaml
apiVersion: k8s.keycloak.org/v2alpha1
kind: Keycloak
metadata:
  name: example-kc
spec:
  features:
    enabled:
      - opentelemetry-logs
      - opentelemetry-metrics
  telemetry:
    endpoint: http://my-telemetry:4317
    serviceName: my-best-keycloak-telemetry
    protocol: grpc
  tracing:
    enabled: true
  additionalOptions:
    - name: telemetry-logs-enabled
      value: "true"
    - name: telemetry-metrics-enabled
      value: "true"
    - name: metrics-enabled
      value: "true"
```

## 트레이스(Traces)

[루트 원인 분석을 위한 트레이싱 가이드](https://www.keycloak.org/observability/tracing)를 참조하십시오.

트레이스를 다른 OpenTelemetry 컬렉터로 내보내려는 경우, 트레이싱(Tracing) 옵션을 통해 전역 OpenTelemetry 설정을 재정의할 수 있습니다.

## 로그(Logs)

> **참고(NOTE):**
> OpenTelemetry 로그 지원은 **프리뷰(Preview)** 상태이며 완전히 지원되지 않습니다. 이 기능은 기본적으로 비활성화되어 있습니다.
>
> 서버를 시작할 때 `--features=preview` 또는 `--features=opentelemetry-logs`를 사용하여 활성화하십시오.

> **참고(NOTE):** OpenTelemetry 기능(`opentelemetry`)이 켜져 있어야 합니다(기본값).

Keycloak의 로그를 OpenTelemetry 컬렉터로 내보내고, OpenTelemetry를 지원하는 다양한 로깅 백엔드에서 관리할 수 있습니다.

### 로그 활성화(Enable Logs)

CLI를 통해 OpenTelemetry 로그를 다음과 같이 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] start --features=opentelemetry-logs --telemetry-logs-enabled=true
```

로깅 설정 방법에 대한 자세한 내용은 [로깅 구성 가이드](https://www.keycloak.org/server/logging)를 참조하십시오.

### 로그 레벨(Log level)

기본적으로 모든 로그 레벨이 Keycloak에 의해 내보내집니다.
`telemetry-logs-level` 옵션을 통해 내보낼 가장 상세한 로그 레벨을 선택적으로 구성할 수 있습니다.

`telemetry-logs-level` 옵션은 OpenTelemetry로 내보낼 로그를 필터링하는 반면, `log-level` 및 `log-level-<category>`는 Keycloak이 생성하는 로그를 제어합니다.

텔레메트리 필터는 이미 생성된 로그에 적용되므로, `log-level=WARN`인 경우 `telemetry-logs-level=DEBUG`로 설정해도 `DEBUG` 로그는 내보내지지 않습니다.

예를 들어 `WARN` 및 `ERROR` 로그만 내보내려는 경우, CLI를 통해 로그 레벨을 다음과 같이 변경할 수 있습니다:

```bash
bin/kc.[sh|bat] start --telemetry-logs-level=WARN
```

### 요청 헤더(Request headers)

일반 헤더 구성에서 설명한 바와 같이, 로그를 내보낼 때 사용할 사용자 정의 요청 헤더를 구성할 수 있습니다.

```bash
bin/kc.[sh|bat] start --telemetry-logs-header-Authorization='Bearer logs-token'
```

## 메트릭(Metrics)

> **경고(WARNING):** OpenTelemetry 메트릭 기능은 현재 실험적 단계이며, 프로덕션 환경에서의 사용을 권장하지 않습니다.

> **참고(NOTE):** 메트릭 기능이 동작하려면 OpenTelemetry 기능 `opentelemetry`가 비활성화되어 있어서는 안 됩니다.

OpenTelemetry 메트릭을 통합하기 위해 Keycloak은 [Micrometer-to-OpenTelemetry 브리지(bridge)](https://quarkus.io/guides/telemetry-micrometer-to-opentelemetry)를 사용합니다.
이 브리지는 Micrometer로 생성된 메트릭을 OpenTelemetry 컬렉터로 내보내는 기능을 제공합니다.
즉, Micrometer 또는 OpenTelemetry 메트릭을 통해 생성된 모든 메트릭이 OpenTelemetry로 내보내집니다.

Micrometer와 OTel 메트릭 사이에는 일부 [API 및 시맨틱 컨벤션(Semantic convention) 차이점](https://quarkus.io/guides/telemetry-micrometer-to-opentelemetry#metric-differences-between-micrometer-and-opentelemetry)이 있으므로, 필요한 모든 메트릭이 내보내지는지 확인해야 합니다.

### 메트릭 활성화(Enable Metrics)

CLI를 통해 OpenTelemetry 메트릭을 다음과 같이 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] start --features=opentelemetry-metrics --telemetry-metrics-enabled=true --metrics-enabled=true
```

> **참고(NOTE):** 메트릭(`metrics-enabled`)도 함께 활성화해야 합니다.

메트릭 설정 방법에 대한 자세한 내용은 아래의 구성 옵션을 참조하거나 [메트릭으로 인사이트 얻기 가이드](https://www.keycloak.org/observability/configuration-metrics)를 방문하십시오.

### 요청 헤더(Request headers)

일반 헤더 구성에서 설명한 바와 같이, 메트릭을 내보낼 때 사용할 사용자 정의 요청 헤더를 구성할 수 있습니다.

```bash
bin/kc.[sh|bat] start --telemetry-metrics-header-Authorization='Bearer metrics-token'
```

## 개발 환경 설정(Development setup)

개발 목적으로 [Grafana OTel-LGTM 서비스](https://github.com/grafana/docker-otel-lgtm)를 사용할 수 있습니다. 이 서비스에는 OpenTelemetry 컬렉터와 로그(Loki), 메트릭(Prometheus), 트레이스(Tempo)를 위한 백엔드가 포함되어 있습니다.

![그림 1. 서비스 아키텍처](https://www.keycloak.org/resources/images/guides/observability/grafana-otel-lgtm.png)

*그림 1. 서비스 아키텍처*

Docker/Podman을 사용하여 다음과 같이 서비스를 시작할 수 있습니다:

```shell
docker run -p 3000:3000 -p 4317:4317 -p 4318:4318 --rm -ti grafana/otel-lgtm
```

그런 다음 `localhost:3000`에 접속하여 Grafana UI로 이동하면 OpenTelemetry 컬렉터로 전송된 모든 데이터를 탐색할 수 있습니다.

## 관련 옵션(Relevant options)

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`telemetry-endpoint`**<br>OpenTelemetry에 연결할 엔드포인트.<br>**CLI:** `--telemetry-endpoint`<br>**Env:** `KC_TELEMETRY_ENDPOINT`<br>사용 가능한 OpenTelemetry 컴포넌트(로그, 메트릭, 트레이스) 중 하나라도 켜져 있을 때만 사용 가능 | *String* | `http://localhost:4317` |
| **`telemetry-header-<header>`**<br>내보내기 요청에 포함될 일반 OpenTelemetry 헤더 (주로 Authorization 헤더 제공에 유용).<br>특수 문자가 포함된 헤더 또는 대소문자 구분이 있는 사용자 정의 헤더에 대한 환경 변수 설정 방법은 문서를 참조하십시오.<br>**CLI:** `--telemetry-header-<header>`<br>**Env:** `KC_TELEMETRY_HEADER_<HEADER>`<br>사용 가능한 OpenTelemetry 컴포넌트(로그, 메트릭, 트레이스) 중 하나라도 켜져 있을 때만 사용 가능 | *String* | |
| **`telemetry-protocol`**<br>서버와 OpenTelemetry 컬렉터 간 통신에 사용되는 OpenTelemetry 프로토콜.<br>**CLI:** `--telemetry-protocol`<br>**Env:** `KC_TELEMETRY_PROTOCOL`<br>사용 가능한 OpenTelemetry 컴포넌트(로그, 메트릭, 트레이스) 중 하나라도 켜져 있을 때만 사용 가능 | `grpc`, `http/protobuf` | `grpc` |
| **`telemetry-resource-attributes`**<br>텔레메트리 생산자를 특징짓는 OpenTelemetry 리소스 속성.<br>`key1=val1,key2=val2` 형식의 값.<br>**CLI:** `--telemetry-resource-attributes`<br>**Env:** `KC_TELEMETRY_RESOURCE_ATTRIBUTES`<br>사용 가능한 OpenTelemetry 컴포넌트(로그, 메트릭, 트레이스) 중 하나라도 켜져 있을 때만 사용 가능 | *List* | |
| **`telemetry-service-name`**<br>OpenTelemetry 서비스 이름.<br>`telemetry-resource-attributes` 속성에 정의된 `service.name`보다 우선합니다.<br>**CLI:** `--telemetry-service-name`<br>**Env:** `KC_TELEMETRY_SERVICE_NAME`<br>사용 가능한 OpenTelemetry 컴포넌트(로그, 메트릭, 트레이스) 중 하나라도 켜져 있을 때만 사용 가능 | *String* | `keycloak` |

### 트레이스(Traces)

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`tracing-enabled`** *(빌드 옵션)*<br>OpenTelemetry 트레이싱 활성화.<br>**CLI:** `--tracing-enabled`<br>**Env:** `KC_TRACING_ENABLED`<br>'opentelemetry' 기능이 활성화된 경우에만 사용 가능 | `true`, `false` | `false` |
| **`tracing-endpoint`**<br>트레이스에 연결할 OpenTelemetry 엔드포인트.<br>값이 지정되지 않으면 `telemetry-endpoint` 옵션의 값을 상속합니다.<br>**CLI:** `--tracing-endpoint`<br>**Env:** `KC_TRACING_ENDPOINT`<br>트레이싱이 활성화된 경우에만 사용 가능 | *String* | `http://localhost:4317` |
| **`tracing-protocol`**<br>텔레메트리 데이터에 사용되는 OpenTelemetry 프로토콜.<br>값이 지정되지 않으면 `telemetry-protocol` 옵션의 값을 상속합니다.<br>**CLI:** `--tracing-protocol`<br>**Env:** `KC_TRACING_PROTOCOL`<br>트레이싱이 활성화된 경우에만 사용 가능 | `grpc`, `http/protobuf` | `grpc` |
| **`tracing-resource-attributes`**<br>텔레메트리 생산자를 특징짓기 위해 내보낸 트레이스에 포함되는 OpenTelemetry 리소스 속성.<br>`key1=val1,key2=val2` 형식의 값. 값이 지정되지 않으면 `telemetry-resource-attributes` 옵션의 값을 상속합니다. 자세한 내용은 트레이싱 가이드를 참조하십시오.<br>**CLI:** `--tracing-resource-attributes`<br>**Env:** `KC_TRACING_RESOURCE_ATTRIBUTES`<br>트레이싱이 활성화된 경우에만 사용 가능<br>**더 이상 사용되지 않음(DEPRECATED).** 리소스 속성은 트레이싱과 직접적인 관련이 없으며, 우선순위가 높은 Telemetry 옵션을 사용해야 합니다. 대신 `telemetry-resource-attributes`를 사용하십시오. | *List* | |
| **`tracing-service-name`**<br>OpenTelemetry 서비스 이름.<br>`tracing-resource-attributes` 속성에 정의된 `service.name`보다 우선합니다. 값이 지정되지 않으면 `telemetry-service-name` 옵션의 값을 상속합니다.<br>**CLI:** `--tracing-service-name`<br>**Env:** `KC_TRACING_SERVICE_NAME`<br>트레이싱이 활성화된 경우에만 사용 가능<br>**더 이상 사용되지 않음(DEPRECATED).** 서비스 이름은 트레이싱과 직접적인 관련이 없으며, 우선순위가 높은 Telemetry 옵션을 사용해야 합니다. 대신 `telemetry-service-name`을 사용하십시오. | *String* | `keycloak` |

### 로그(Logs)

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`telemetry-logs-enabled`** *(빌드 옵션)*<br>OpenTelemetry 로그를 처리하는 대상으로 로그 내보내기 활성화.<br>**CLI:** `--telemetry-logs-enabled`<br>**Env:** `KC_TELEMETRY_LOGS_ENABLED`<br>기능 'opentelemetry-logs:v1'이 활성화된 경우에만 사용 가능 | `true`, `false` | `false` |
| **`telemetry-logs-endpoint`**<br>로그를 내보낼 OpenTelemetry 엔드포인트.<br>값이 지정되지 않으면 `telemetry-endpoint` 옵션의 값을 상속합니다.<br>**CLI:** `--telemetry-logs-endpoint`<br>**Env:** `KC_TELEMETRY_LOGS_ENDPOINT`<br>텔레메트리 로그 기능('telemetry-logs-enabled')이 활성화된 경우에만 사용 가능 | *String* | |
| **`telemetry-logs-header-<header>`**<br>로그 내보내기 요청에 포함될 OpenTelemetry 헤더 (주로 Authorization 헤더 제공에 유용).<br>특수 문자가 포함된 헤더 또는 대소문자 구분이 있는 사용자 정의 헤더에 대한 환경 변수 설정 방법은 문서를 참조하십시오.<br>**CLI:** `--telemetry-logs-header-<header>`<br>**Env:** `KC_TELEMETRY_LOGS_HEADER_<HEADER>`<br>텔레메트리 로그 기능('telemetry-logs-enabled')이 활성화된 경우에만 사용 가능 | *String* | |
| **`telemetry-logs-level`**<br>텔레메트리 엔드포인트로 내보낼 가장 상세한 로그 레벨.<br>자세한 내용은 텔레메트리 가이드를 참조하십시오.<br>**CLI:** `--telemetry-logs-level`<br>**Env:** `KC_TELEMETRY_LOGS_LEVEL`<br>텔레메트리 로그 기능('telemetry-logs-enabled')이 활성화된 경우에만 사용 가능 | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` | `all` |
| **`telemetry-logs-protocol`**<br>로그 내보내기에 사용되는 OpenTelemetry 프로토콜.<br>값이 지정되지 않으면 `telemetry-protocol` 옵션의 값을 상속합니다.<br>**CLI:** `--telemetry-logs-protocol`<br>**Env:** `KC_TELEMETRY_LOGS_PROTOCOL`<br>텔레메트리 로그 기능('telemetry-logs-enabled')이 활성화된 경우에만 사용 가능 | `grpc`, `http/protobuf` | |

### 메트릭(Metrics)

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`metrics-enabled`** *(빌드 옵션)*<br>서버가 메트릭을 노출해야 하는지 여부.<br>활성화된 경우, 메트릭은 `/metrics` 엔드포인트에서 사용 가능합니다.<br>**CLI:** `--metrics-enabled`<br>**Env:** `KC_METRICS_ENABLED` | `true`, `false` | `false` |
| **`telemetry-metrics-enabled`** *(빌드 옵션)*<br>OpenTelemetry 메트릭을 처리하는 대상으로 메트릭 내보내기 활성화.<br>**CLI:** `--telemetry-metrics-enabled`<br>**Env:** `KC_TELEMETRY_METRICS_ENABLED`<br>메트릭과 기능 'opentelemetry-metrics:v1'이 모두 활성화된 경우에만 사용 가능 | `true`, `false` | `false` |
| **`telemetry-metrics-endpoint`**<br>메트릭을 위해 연결할 OpenTelemetry 엔드포인트.<br>값이 지정되지 않으면 `telemetry-endpoint` 옵션의 값을 상속합니다.<br>**CLI:** `--telemetry-metrics-endpoint`<br>**Env:** `KC_TELEMETRY_METRICS_ENDPOINT`<br>메트릭('metrics-enabled')과 텔레메트리 메트릭 기능('telemetry-metrics-enabled')이 모두 활성화된 경우에만 사용 가능 | *String* | |
| **`telemetry-metrics-header-<header>`**<br>메트릭 내보내기 요청에 포함될 OpenTelemetry 헤더 (주로 Authorization 헤더 제공에 유용).<br>특수 문자가 포함된 헤더 또는 대소문자 구분이 있는 사용자 정의 헤더에 대한 환경 변수 설정 방법은 문서를 참조하십시오.<br>**CLI:** `--telemetry-metrics-header-<header>`<br>**Env:** `KC_TELEMETRY_METRICS_HEADER_<HEADER>`<br>메트릭('metrics-enabled')과 텔레메트리 메트릭 기능('telemetry-metrics-enabled')이 모두 활성화된 경우에만 사용 가능 | *String* | |
| **`telemetry-metrics-interval`**<br>OpenTelemetry 메트릭 데이터를 처리하는 대상으로의 두 메트릭 내보내기 시도 시작 간격.<br>java.time.Duration의 간소화된 시간 단위 형식을 허용합니다(예: 5000ms, 30s, 5m, 1h). 값이 숫자만인 경우 초 단위 시간을 나타냅니다.<br>**CLI:** `--telemetry-metrics-interval`<br>**Env:** `KC_TELEMETRY_METRICS_INTERVAL`<br>메트릭('metrics-enabled')과 텔레메트리 메트릭 기능('telemetry-metrics-enabled')이 모두 활성화된 경우에만 사용 가능 | *String* | `60s` |
| **`telemetry-metrics-protocol`**<br>메트릭 텔레메트리 데이터에 사용되는 OpenTelemetry 프로토콜.<br>값이 지정되지 않으면 `telemetry-protocol` 옵션의 값을 상속합니다.<br>**CLI:** `--telemetry-metrics-protocol`<br>**Env:** `KC_TELEMETRY_METRICS_PROTOCOL`<br>메트릭('metrics-enabled')과 텔레메트리 메트릭 기능('telemetry-metrics-enabled')이 모두 활성화된 경우에만 사용 가능 | `grpc`, `http/protobuf` | |
