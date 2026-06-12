---
source: https://www.keycloak.org/observability/keycloak-service-level-indicators
keycloak_version: 26.6.2
translated: 2026-06-03
category: observability
---

# 서비스 수준 지표(SLI)를 통한 성능 모니터링
> 원문 제목(EN): Monitoring performance with Service Level Indicators
> 원문: https://www.keycloak.org/observability/keycloak-service-level-indicators

사용자가 체감하는 성능과 신뢰성을 서비스 수준 지표(Service Level Indicator, SLI) 및 서비스 수준 목표(Service Level Objective, SLO)로 추적합니다.

서비스 수준 지표(SLI)와 서비스 수준 목표(SLO)는 프로덕션 환경에서 Keycloak의 성능과 신뢰성을 모니터링하고 유지하는 데 필수적인 구성 요소입니다.

Google Site Reliability Engineering 책에서는 이를 다음과 같이 정의합니다.

- 서비스 수준 지표(SLI)는 제공되는 서비스 수준의 어떤 측면을 신중하게 정의한 정량적 척도입니다.
- 서비스 수준 목표(SLO)는 SLI로 측정되는 서비스 수준에 대한 목표값 또는 목표 범위입니다.

이를 이해관계자들과 합의하고 추적함으로써, 서비스 운영자는 배포 환경이 사용자의 기대에 부합하며 제공하는 서비스가 과소도 과다도 하지 않도록 보장할 수 있습니다.

## 사전 요구 사항

- Keycloak에 대해 메트릭(metrics)이 활성화되어 있어야 하며, 아래에서 정의하는 SLO에 대해 측정할 지연 시간(latency)을 위해 `http-metrics-slos` 옵션이 설정되어 있어야 합니다. 자세한 내용은 [메트릭으로 인사이트 얻기](https://www.keycloak.org/observability/configuration-metrics) 가이드를 참조하십시오.
- 메트릭을 수집하는 모니터링 시스템이 필요합니다. 이하 단락에서는 Prometheus 또는 PromQL 쿼리 언어를 지원하는 유사한 시스템을 사용한다고 가정합니다.

## 제공 서비스의 정의

다음 서비스 정의는 이후 단계에서 적절한 SLI와 SLO를 식별하는 데 사용됩니다. 사용자가 체감하는 동작을 반영해야 합니다.

> Keycloak 사용자로서,
>
> - 로그인하고,
> - 토큰을 갱신하며,
> - 로그아웃할 수 있기를 원합니다.
>
> 이를 통해 인증에 Keycloak을 사용하는 애플리케이션을 사용할 수 있습니다.

## SLI 및 SLO 정의

다음은 위의 서비스 설명과 Keycloak에서 사용 가능한 메트릭을 기반으로 한 SLI 및 SLO 예시입니다.

> **참고(NOTE):** 이 SLO들은 시스템의 실제 부하와 무관하게 정의되어 있으며, 이는 예상된 것입니다. 개별 사용자는 느린 응답을 받을 때 시스템 부하를 신경 쓰지 않기 때문입니다.
>
> 동시에, 이해관계자와 서비스 수준 협약(Service Level Agreement, SLA)을 맺는 경우, Keycloak을 운영하는 당사자는 Keycloak이 수신하는 트래픽의 한도를 정의하는 것이 이익입니다. 시스템 부하가 증가하고 확장 임계값에 도달하면 응답 시간이 길어지고 오류율이 높아질 수 있기 때문입니다.

| 특성(Characteristic) | 서비스 수준 지표(SLI) | 서비스 수준 목표(SLO)<sup>*</sup> | 메트릭 소스(Metric Source) |
|---|---|---|---|
| 가용성(Availability) | 모니터링 시스템이 측정한, Keycloak이 요청에 응답할 수 있는 시간의 비율 | Keycloak은 한 달 중 99.9%의 시간 동안 가용해야 합니다 (월 44분 이하의 중단). | Prometheus 서버가 Keycloak 인스턴스에서 메트릭을 스크레이핑할 수 있는지를 나타내는 Prometheus의 `up` 메트릭을 사용합니다. |
| 지연 시간(Latency) | 서버가 측정한 인증 관련 HTTP 요청의 응답 시간 | 30일 기준으로 인증 관련 요청의 95%가 250ms 이내에 완료되어야 합니다. | `http_server_requests_seconds_bucket` 및 `http_server_requests_seconds_count`를 사용하여 특정 엔드포인트의 지연 시간과 응답 시간 분포(Response Time Distribution)를 추적하는 Keycloak 서버 측 메트릭. |
| 오류(Errors) | 서버 문제로 인해 서버가 측정한 실패한 인증 요청 | 30일 기준으로 인증 요청에서 서버 문제로 인한 오류율이 0.1% 미만이어야 합니다. | `http_server_requests_seconds_count` 메트릭에서 `outcome` 태그를 `SERVER_ERROR` 값으로 필터링하여 서버 측 오류를 식별합니다. |

<sup>*</sup> 이 SLO 목표값은 예시이며, 사용 사례 및 배포 환경에 맞게 조정해야 합니다.

## PromQL 쿼리

다음은 Kubernetes 환경에서 작성된 예시 쿼리로, Prometheus를 모니터링 도구로 사용합니다.
이 쿼리들은 청사진(blueprint)으로 제공되며, 다른 런타임이나 모니터링 환경에 맞게 수정이 필요합니다.

> **참고(NOTE):** 프로덕션 환경에서는, 알림이나 라이브 대시보드에 사용할 경우 리소스를 너무 많이 사용하지 않도록 이 쿼리나 서브쿼리를 [기록 규칙(recording rule)](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)으로 교체하는 것을 고려할 수 있습니다.

### 가용성(Availability)

이 메트릭은 Keycloak 인스턴스가 가용하고 Prometheus 스크레이핑 요청에 응답 중이면 최소 1 이상의 값을 가지며, 서비스가 중단되거나 도달할 수 없는 경우 0이 됩니다.

그런 다음 Grafana와 같은 도구를 사용하여 30일 시간 범위를 표시하고, 해당 시간 창에서 메트릭의 평균을 계산합니다.

```
count_over_time(
  sum (up{
    container="keycloak", (1)
    namespace="$namespace"
  } > 0)[30d:15s]
) (2)
/
count_over_time(vector(1)[30d:15s]) (3)
```

1. 추가 태그로 Keycloak 노드를 필터링합니다.
2. 주어진 범위와 간격에서 최소 하나의 Keycloak 노드가 가용했던 모든 데이터 포인트의 수를 셉니다.
3. 동일한 범위와 간격에서 전체 데이터 포인트 수로 나눕니다.

> **참고(NOTE):** Grafana에서는 `30d:15s` 값을 `$_range:$_interval`로 교체하여 대시보드에서 선택한 시간 범위에 대한 가용성 SLI를 계산할 수 있습니다.

### 인증 요청의 지연 시간(Latency of authentication requests)

이 Prometheus 쿼리는 특정 네임스페이스와 파드를 대상으로, 지난 30일 동안 특정 Keycloak 엔드포인트에 대한 전체 인증 요청 대비 0.25초 이내에 완료된 인증 요청의 비율을 계산합니다.

이 예시는 Keycloak 설정에서 `http-metrics-slos`에 `250` 값이 포함되어 있어야 합니다. 이는 250ms보다 빠른 요청과 느린 요청에 대한 버킷이 기록되어야 함을 나타냅니다.
`http-metrics-histograms-enabled`를 `true`로 설정하면 추가 버킷을 캡처하여 성능 문제 해결에 도움이 될 수 있습니다.

```
sum(
  rate(
    http_server_requests_seconds_bucket{
      uri=~"/realms/{realm}/protocol/{protocol}.*|/realms/{realm}/login-actions.*", (1)
      le="0.25", (2)
      container="keycloak", (3)
      namespace="$namespace"}
    [30d] (4)
  )
) without (le,uri,status,outcome,method,pod,instance) (5)
/
sum(
  rate(
    http_server_requests_seconds_count{
      uri=~"/realms/{realm}/protocol/{protocol}.*|/realms/{realm}/login-actions.*", (1)
      container="keycloak",
      namespace="$namespace"}
    [30d] (3)
  )
) without (le,uri,status,outcome,method,pod,instance) (5)
```

1. 로그인과 관련된 URL
2. SLO에서 정의한 응답 시간
3. 추가 태그로 Keycloak 노드를 필터링합니다.
4. SLO에서 지정한 시간 범위
5. 단일 합계를 생성하는 데 필요한 만큼의 레이블을 무시합니다.

> **참고(NOTE):** Grafana에서는 `30d` 값을 `$__range`로 교체하여 대시보드에서 선택한 시간 범위에 대한 지연 시간 SLI를 계산할 수 있습니다.

### 인증 요청의 오류(Errors for authentication requests)

이 Prometheus 쿼리는 특정 네임스페이스를 대상으로, 지난 30일 동안 전체 인증 요청 대비 서버 측 오류를 반환한 인증 요청의 비율을 계산합니다.

```
sum(
  rate(
    http_server_requests_seconds_count{
      uri=~"/realms/{realm}/protocol/{protocol}.*|/realms/{realm}/login-actions.*", (1)
      outcome="SERVER_ERROR", (2)
      container="keycloak", (3)
      namespace="$namespace"}
    [30d] (4)
  )
) without (le,uri,status,outcome,method,pod,instance) (5)
/
sum(
  rate(
    http_server_requests_seconds_count{
      uri=~"/realms/{realm}/protocol/{protocol}.*|/realms/{realm}/login-actions.*", (1)
      container="keycloak", (3)
      namespace="$namespace"}
    [30d] (4)
  )
) without (le,uri,status,outcome,method,pod,instance) (5)
```

1. 로그인과 관련된 URL
2. 서버 오류(HTTP 상태 5xx)로 응답한 모든 요청을 필터링합니다.
3. 추가 태그로 Keycloak 노드를 필터링합니다.
4. SLO에서 지정한 시간 범위
5. 단일 합계를 생성하는 데 필요한 만큼의 레이블을 무시합니다.

> **참고(NOTE):** Grafana에서는 `30d` 값을 `$__range`로 교체하여 대시보드에서 선택한 시간 범위에 대한 오류 SLI를 계산할 수 있습니다.

## 추가 참고 자료(Further Reading)

- [Google SRE Book: 서비스 수준 목표](https://sre.google/sre-book/service-level-objectives/)
- [Prometheus PromQL 기초](https://prometheus.io/docs/prometheus/latest/querying/basics/)
