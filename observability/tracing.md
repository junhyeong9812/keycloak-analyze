---
source: https://www.keycloak.org/observability/tracing
keycloak_version: 26.6.2
translated: 2026-06-03
category: observability
---

# 트레이싱을 활용한 근본 원인 분석
> 원문 제목(EN): Root cause analysis with tracing
> 원문: https://www.keycloak.org/observability/tracing

OpenTelemetry 트레이싱을 사용하여 요청 생명주기(request lifecycle) 동안 정보를 기록함으로써 Keycloak 및 연결된 시스템의 지연 및 오류에 대한 근본 원인을 파악합니다.

이 가이드는 [OpenTelemetry](https://opentelemetry.io/) (OTel)를 활용하여 Keycloak에서 분산 트레이싱(distributed tracing)을 활성화하고 구성하는 방법을 설명합니다.
트레이싱은 각 요청의 생명주기를 상세하게 모니터링할 수 있도록 하여 문제를 빠르게 식별하고 진단하며, 더 효율적인 디버깅과 유지 관리를 가능하게 합니다.

성능 병목(bottleneck) 지점에 대한 귀중한 인사이트를 제공하며, 시스템 전반 및 시스템 경계를 넘어 전체 효율성을 최적화하는 데 도움이 됩니다.
Keycloak은 애플리케이션 트레이스의 원활한 통합 및 노출을 제공하는 [Quarkus OTel 확장](https://quarkus.io/guides/opentelemetry-tracing)을 지원합니다.

## 트레이싱 활성화

빌드 타임 옵션(build time option) `tracing-enabled`를 사용하여 트레이스 노출을 다음과 같이 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] start --tracing-enabled=true
```

기본적으로 트레이스 내보내기(exporter)는 `gRPC` 프로토콜과 엔드포인트 `http://localhost:4317`을 사용하여 데이터를 배치(batch)로 전송합니다.

기본 서비스 이름은 `tracing-service-name` 속성으로 지정된 `keycloak`이며, 이는 `tracing-resource-attributes` 속성에 정의된 `service.name`보다 우선 적용됩니다.

`tracing-resource-attributes` 속성을 통해 제공할 수 있는 리소스 어트리뷰트(resource attribute)에 대한 자세한 내용은 [Quarkus OpenTelemetry Resource](https://quarkus.io/guides/opentelemetry#resource) 가이드를 참조하십시오.

> **경고(WARNING):** `tracing-service-name`과 `tracing-resource-attributes` 속성은 **더 이상 사용되지 않습니다(deprecated)**. 대신 각각 `telemetry-service-name`과 `telemetry-resource-attributes`를 사용해야 합니다.

> **참고(NOTE):** 트레이싱은 `opentelemetry` 기능이 **활성화**된 경우에만 활성화할 수 있습니다 (기본값으로 활성화되어 있음).

더 많은 트레이싱 설정은 아래의 모든 가능한 구성 항목을 참조하십시오.

## 개발 설정

캡처된 Keycloak 트레이스를 확인하려면 [Jaeger](https://www.jaegertracing.io/) 트레이싱 플랫폼을 활용하는 기본 설정을 사용할 수 있습니다.
개발 목적으로는 jaeger-all-in-one을 사용하여 트레이스를 가능한 한 쉽게 확인할 수 있습니다.

> **참고(NOTE):** Jaeger-all-in-one에는 Jaeger 에이전트, OTel 콜렉터, 그리고 쿼리 서비스/UI가 포함되어 있습니다.
> 별도의 콜렉터를 설치할 필요 없이, 트레이스 데이터를 Jaeger에 직접 전송할 수 있습니다.

```bash
podman|docker run --name jaeger \
-p 16686:16686 \
-p 4317:4317 \
-p 4318:4318 \
jaegertracing/all-in-one
```

### 노출된 포트

`16686`
: Jaeger UI

`4317`
: OpenTelemetry Protocol gRPC 수신기 (기본값)

`4318`
: OpenTelemetry Protocol HTTP 수신기

`http://localhost:16686/`에서 Jaeger UI를 방문하여 트레이싱 정보를 확인할 수 있습니다.
Jaeger UI는 임의의 Keycloak 트레이스와 함께 다음과 같이 표시될 수 있습니다:

![Jaeger UI](https://www.keycloak.org/resources/images/guides/jaeger-tracing.png)

## 트레이스의 정보

### 스팬(Spans)

Keycloak은 다음 활동에 대해 스팬(span)을 생성합니다:

- 수신 HTTP 요청
- 데이터베이스 연결 획득을 포함한 발신 데이터베이스 요청
- LDAP 서버 연결을 포함한 발신 LDAP 요청
- IdP 브로커리지(brokerage)를 포함한 발신 HTTP 요청

### 태그(Tags)

Keycloak은 요청 유형에 따라 트레이스에 태그를 추가합니다. 모든 태그는 `kc.` 접두사가 붙습니다.

태그 예시는 다음과 같습니다:

`kc.clientId`
: 클라이언트 ID

`kc.realmName`
: 렐름(realm) 이름

`kc.sessionId`
: 사용자 세션 ID

`kc.token.id`
: 토큰에 명시된 `id`

`kc.token.issuer`
: 토큰에 명시된 `issuer`

`kc.token.sid`
: 토큰에 명시된 `sid`

`kc.authenticationSessionId`
: 인증 세션 ID

`kc.authenticationTabId`
: 인증 탭 ID

### 로그(Logs)

트레이스가 샘플링(sampling)되면 요청 중에 생성된 모든 사용자 이벤트(user event)가 포함됩니다.
예를 들어 사용자 이벤트에서 찾을 수 있는 모든 세부 정보 및 ID를 포함한 `LOGIN`, `LOGOUT` 또는 `REFRESH_TOKEN` 이벤트가 포함됩니다.

LDAP 통신 오류도 스택 트레이스(stack trace)와 실패한 작업의 세부 정보와 함께 기록된 트레이스의 로그 항목으로 표시됩니다.

## 로그의 트레이스 ID

트레이싱이 활성화되면 트레이스 ID는 활성화된 모든 로그 핸들러(log handler)의 로그 메시지에 포함됩니다 ([로깅 구성](https://www.keycloak.org/server/logging)에서 자세한 내용 참조).
이는 로그 이벤트를 요청 실행과 연관 짓는 데 유용하며, 더 나은 추적 가능성(traceability)과 디버깅을 제공할 수 있습니다.
동일한 요청에서 발생한 모든 로그 라인은 로그에서 동일한 `traceId`를 가집니다.

로그 메시지에는 아래에 설명된 샘플링(sampling)과 관련된 `sampled` 플래그도 포함되어 있으며, 해당 스팬이 샘플링되어 콜렉터로 전송되었는지 여부를 나타냅니다.

로그 레코드의 형식은 다음과 같이 시작할 수 있습니다:

```bash
2024-08-05 15:27:07,144 traceId=b636ac4c665ceb901f7fdc3fc7e80154, parentId=d59cea113d0c2549, spanId=d59cea113d0c2549, sampled=true WARN  [org.keycloak.events] ...
```

### 로그에서 트레이스 ID 숨기기

특정 로그 핸들러에서 트레이스 ID를 숨기려면 연관된 Keycloak 옵션 `log-<handler-name>-include-trace`를 지정하면 됩니다. 여기서 `<handler-name>`은 로그 핸들러의 이름입니다.
예를 들어 `console` 로그에서 트레이스 정보를 비활성화하려면 다음과 같이 끌 수 있습니다:

```bash
bin/kc.[sh|bat] start --tracing-enabled=true --log=console --log-console-include-trace=false
```

> **참고(NOTE):** 특정 로그 핸들러에 대해 로그 형식을 명시적으로 재정의하면 `*-include-trace` 옵션은 아무런 효과가 없으며 트레이싱이 포함되지 않습니다.

## 샘플링(Sampling)

샘플러(sampler)는 트레이스를 폐기할지 또는 전달할지 결정하며, 콜렉터로 전송되는 수집된 트레이스 수를 제한하여 오버헤드를 효과적으로 줄입니다.
이는 모든 단일 요청을 트레이싱하는 데 드는 막대한 스토리지 비용과 잠재적인 성능 패널티를 방지하고 리소스 소비를 관리하는 데 도움이 됩니다.

> **경고(WARNING):** 프로덕션 환경에서는 인프라 비용을 최소화하기 위해 샘플링을 적절하게 설정해야 합니다.

Keycloak은 다음과 같은 몇 가지 내장 OpenTelemetry 샘플러를 지원합니다:

- `always_on`
- `always_off`
- `traceidratio` (기본값)
- `parentbased_always_on`
- `parentbased_always_off`
- `parentbased_traceidratio`

사용할 샘플러는 `tracing-sampler-type` 속성으로 변경할 수 있습니다.

### 기본 샘플러

Keycloak의 기본 샘플러는 `traceidratio`로, `tracing-sampler-ratio` 속성을 통해 구성 가능한 지정된 비율에 따라 트레이스 샘플링 속도를 제어합니다.

#### 트레이스 비율(Trace ratio)

기본 트레이스 비율은 `1.0`으로, 모든 트레이스가 샘플링되어 콜렉터로 전송됩니다.
비율은 `[0,1]` 범위의 부동소수점(floating-point) 숫자입니다.
예를 들어 비율이 `0.1`이면 트레이스의 10%만 샘플링됩니다.

> **경고(WARNING):** 프로덕션 환경에서는 트레이스 저장소 인프라의 막대한 비용을 방지하고 성능 오버헤드를 방지하기 위해 트레이스 비율을 더 작은 수로 설정해야 합니다.

> **팁(TIP):** 비율을 `0.0`으로 설정하면 *런타임(runtime)* 시 샘플링을 완전히 비활성화할 수 있습니다.

#### 근거(Rationale)

샘플러는 `parentbased_traceidratio` 샘플러를 사용할 때처럼 부모 스팬의 결정과 관계없이 샘플링된 스팬의 현재 비율에 따라 독립적으로 샘플링 결정을 내립니다.

`parentbased_traceidratio` 샘플러는 부모 스팬과 자식 스팬 간의 샘플링 일관성을 보장하기 때문에 선호되는 기본 유형일 수 있습니다.
구체적으로, 부모 스팬이 샘플링되면 모든 자식 스팬도 샘플링됩니다 - 모두 동일한 샘플링 결정.
이는 모든 스팬을 함께 유지하고 불완전한 트레이스를 저장하는 것을 방지하는 데 도움이 됩니다.

그러나 DoS 공격으로 이어지는 특정 보안 위험이 발생할 수 있습니다.
외부 호출자가 트레이스 헤더를 조작하고 부모 스팬을 주입하여 트레이스 저장소를 압도할 수 있습니다.
적절한 HTTP 헤더(특히 `tracestate`) 필터링과 호출자 신뢰에 대한 적절한 조치를 평가해야 합니다.

자세한 내용은 [W3C Trace context](https://www.w3.org/TR/trace-context/#security-considerations) 문서를 참조하십시오.

## Kubernetes 환경에서의 트레이싱

Keycloak Operator를 사용할 때 트레이싱이 활성화되면 배포(deployment)에 관한 특정 정보가 기반 컨테이너에 전파됩니다.

### Keycloak CR을 통한 구성

Keycloak CR을 통해 트레이싱 구성을 변경할 수 있습니다. 자세한 내용은 [고급 구성](https://www.keycloak.org/operator/advanced-configuration#_tracing_opentelemetry)을 참조하십시오.

### Kubernetes 어트리뷰트를 기반으로 트레이스 필터링

트레이싱 백엔드에서 태그를 기반으로 필요한 트레이스를 필터링할 수 있습니다:

- `service.name` - Keycloak 배포 이름
- `k8s.namespace.name` - 네임스페이스(Namespace)
- `host.name` - 파드(Pod) 이름

Keycloak Operator는 관리하는 파드에 포함된 각 Keycloak 컨테이너에 대해 `KC_TRACING_SERVICE_NAME`과 `KC_TRACING_RESOURCE_ATTRIBUTES` 환경 변수를 자동으로 설정합니다.

> **참고(NOTE):** `KC_TRACING_RESOURCE_ATTRIBUTES` 변수에는 (재정의하지 않는 한) 항상 현재 네임스페이스를 나타내는 `k8s.namespace.name` 어트리뷰트가 포함됩니다.

## Freemarker 템플릿에 트레이스 정보 포함

트레이싱이 활성화되면 `traceId` 변수를 사용하여 로그인 테마(login theme)의 Freemarker 템플릿에 트레이스 ID를 포함할 수 있습니다.

기본적으로 기본 로그인 테마는 `error.ftl` 템플릿에 트레이스 ID를 포함합니다.
오류 페이지에 트레이스 ID가 포함되면 사용자가 오류를 겪을 때 이를 보고할 수 있으며, 이를 통해 해당 작업에 대해 추가로 기록된 정보를 빠르게 식별하고 조사하는 데 도움이 됩니다.

이후 이 요청에 대한 모든 로그 메시지에서 트레이스 ID를 확인할 수 있으며, 이 트레이스가 샘플링된 경우 트레이싱 시스템에서도 확인할 수 있습니다.

## 관련 옵션

|  | *유형* 또는 값 | 기본값 |
|---|---|---|
| **`log-console-include-trace`**<br>콘솔 로그에 트레이싱 정보를 포함합니다.<br>`log-console-format` 옵션이 지정된 경우 이 옵션은 효과가 없습니다.<br>**CLI:** `--log-console-include-trace`<br>**Env:** `KC_LOG_CONSOLE_INCLUDE_TRACE`<br>Console 로그 핸들러와 트레이싱이 활성화된 경우에만 사용 가능 | `true`, `false` | `true` |
| **`log-file-include-trace`**<br>파일 로그에 트레이싱 정보를 포함합니다.<br>`log-file-format` 옵션이 지정된 경우 이 옵션은 효과가 없습니다.<br>**CLI:** `--log-file-include-trace`<br>**Env:** `KC_LOG_FILE_INCLUDE_TRACE`<br>File 로그 핸들러와 트레이싱이 활성화된 경우에만 사용 가능 | `true`, `false` | `true` |
| **`log-syslog-include-trace`**<br>Syslog에 트레이싱 정보를 포함합니다.<br>`log-syslog-format` 옵션이 지정된 경우 이 옵션은 효과가 없습니다.<br>**CLI:** `--log-syslog-include-trace`<br>**Env:** `KC_LOG_SYSLOG_INCLUDE_TRACE`<br>Syslog 핸들러와 트레이싱이 활성화된 경우에만 사용 가능 | `true`, `false` | `true` |
| **`tracing-compression`**<br>페이로드를 압축하는 데 사용되는 OpenTelemetry 압축 방법.<br>설정하지 않으면 압축이 비활성화됩니다.<br>**CLI:** `--tracing-compression`<br>**Env:** `KC_TRACING_COMPRESSION`<br>트레이싱이 활성화된 경우에만 사용 가능 | `gzip`, `none` | `none` |
| **`tracing-enabled`** *(빌드 옵션)*<br>OpenTelemetry 트레이싱을 활성화합니다.<br>**CLI:** `--tracing-enabled`<br>**Env:** `KC_TRACING_ENABLED`<br>'opentelemetry' 기능이 활성화된 경우에만 사용 가능 | `true`, `false` | `false` |
| **`tracing-endpoint`**<br>트레이스를 위해 연결할 OpenTelemetry 엔드포인트.<br>값이 주어지지 않으면 `telemetry-endpoint` 옵션에서 값을 상속받습니다.<br>**CLI:** `--tracing-endpoint`<br>**Env:** `KC_TRACING_ENDPOINT`<br>트레이싱이 활성화된 경우에만 사용 가능 | *String* | `http://localhost:4317` |
| **`tracing-header-<header>`**<br>내보내기(exporter) 요청의 일부가 될 OpenTelemetry 헤더 (주로 Authorization 헤더 제공에 유용).<br>특수 문자가 포함된 헤더나 대소문자를 구분하는 사용자 정의 헤더에 대한 환경 변수 설정 방법은 설명서를 확인하십시오.<br>**CLI:** `--tracing-header-<header>`<br>**Env:** `KC_TRACING_HEADER_<HEADER>`<br>트레이싱이 활성화된 경우에만 사용 가능 | *String* |  |
| **`tracing-infinispan-enabled`**<br>내장 Infinispan에 대한 OpenTelemetry 트레이싱을 활성화합니다.<br>**CLI:** `--tracing-infinispan-enabled`<br>**Env:** `KC_TRACING_INFINISPAN_ENABLED`<br>트레이싱과 내장 Infinispan이 활성화된 경우에만 사용 가능 | `true`, `false` | `true` |
| **`tracing-jdbc-enabled`** *(빌드 옵션)*<br>OpenTelemetry JDBC 트레이싱을 활성화합니다.<br>**CLI:** `--tracing-jdbc-enabled`<br>**Env:** `KC_TRACING_JDBC_ENABLED`<br>트레이싱이 활성화된 경우에만 사용 가능 | `true`, `false` | `true` |
| **`tracing-protocol`**<br>원격 측정(telemetry) 데이터에 사용되는 OpenTelemetry 프로토콜.<br>값이 주어지지 않으면 `telemetry-protocol` 옵션에서 값을 상속받습니다.<br>**CLI:** `--tracing-protocol`<br>**Env:** `KC_TRACING_PROTOCOL`<br>트레이싱이 활성화된 경우에만 사용 가능 | `grpc`, `http/protobuf` | `grpc` |
| **`tracing-resource-attributes`**<br>원격 측정 생산자(telemetry producer)를 특성화하기 위해 내보내진 트레이스에 존재하는 OpenTelemetry 리소스 어트리뷰트.<br>`key1=val1,key2=val2` 형식의 값. 값이 주어지지 않으면 `telemetry-resource-attributes` 옵션에서 값을 상속받습니다. 자세한 내용은 트레이싱 가이드를 확인하십시오.<br>**CLI:** `--tracing-resource-attributes`<br>**Env:** `KC_TRACING_RESOURCE_ATTRIBUTES`<br>트레이싱이 활성화된 경우에만 사용 가능<br>**더 이상 사용되지 않음(DEPRECATED).** 리소스 어트리뷰트는 트레이싱과 직접 관련이 없으므로 우선 적용되는 텔레메트리 옵션을 사용해야 합니다. 사용: `telemetry-resource-attributes`. | *List* |  |
| **`tracing-sampler-ratio`**<br>OpenTelemetry 샘플러 비율.<br>스팬이 샘플링될 확률. [0,1] 구간의 double 값이 예상됩니다.<br>**CLI:** `--tracing-sampler-ratio`<br>**Env:** `KC_TRACING_SAMPLER_RATIO`<br>트레이싱이 활성화된 경우에만 사용 가능 | *Double* | `1.0` |
| **`tracing-sampler-type`** *(빌드 옵션)*<br>트레이싱에 사용할 OpenTelemetry 샘플러.<br>**CLI:** `--tracing-sampler-type`<br>**Env:** `KC_TRACING_SAMPLER_TYPE`<br>트레이싱이 활성화된 경우에만 사용 가능 | `always_on`, `always_off`, `traceidratio`, `parentbased_always_on`, `parentbased_always_off`, `parentbased_traceidratio` | `traceidratio` |
| **`tracing-service-name`**<br>OpenTelemetry 서비스 이름.<br>`tracing-resource-attributes` 속성에 정의된 `service.name`보다 우선 적용됩니다. 값이 주어지지 않으면 `telemetry-service-name` 옵션에서 값을 상속받습니다.<br>**CLI:** `--tracing-service-name`<br>**Env:** `KC_TRACING_SERVICE_NAME`<br>트레이싱이 활성화된 경우에만 사용 가능<br>**더 이상 사용되지 않음(DEPRECATED).** 서비스 이름은 트레이싱과 직접 관련이 없으므로 우선 적용되는 텔레메트리 옵션을 사용해야 합니다. 사용: `telemetry-service-name`. | *String* | `keycloak` |
