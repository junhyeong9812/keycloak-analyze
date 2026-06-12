---
source: https://www.keycloak.org/observability/exemplars
keycloak_version: 26.6.2
translated: 2026-06-03
category: observability
---

# 예시(Exemplar)로 이상값과 오류 분석하기
> 원문 제목(EN): Analyzing outliers and errors with exemplars
> 원문: https://www.keycloak.org/observability/exemplars

메트릭(metric)은 여러 이벤트에 대한 집계(aggregation)이며, 시스템이 정의된 범위 내에서 운영되고 있는지 여부를 보여줍니다.
메트릭은 오류율이나 꼬리 지연 시간(tail latency)을 모니터링하고, 알림(alerting)을 설정하거나 성능 최적화를 진행하는 데 유용합니다.
그러나 집계 특성상 메트릭에 보고된 지연 시간이나 오류의 근본 원인을 찾기가 어렵습니다.

오류 및 지연 시간의 근본 원인은 트레이싱(tracing)을 활성화함으로써 파악할 수 있습니다.
메트릭을 기록된 트레이스(trace)에 연결하기 위한 개념으로 [예시(exemplar)](https://grafana.com/docs/grafana/latest/fundamentals/exemplars/)가 있습니다.

예시가 설정되면, Keycloak은 마지막으로 기록된 트레이스를 예시로 포함하여 메트릭을 보고합니다.
Grafana와 같은 대시보드 도구는 메트릭 대시보드의 예시를 트레이스 뷰에 연결할 수 있습니다.

예시를 지원하는 메트릭은 다음과 같습니다:

- `http_server_requests_seconds_count` (히스토그램 포함)  
  이 메트릭에 대한 자세한 내용은 [HTTP 메트릭](https://www.keycloak.org/observability/metrics-for-troubleshooting-http) 가이드를 참조하세요.

- `keycloak_credentials_password_hashing_validations_total`  
  이 메트릭에 대한 자세한 내용은 [자체 제공 메트릭](https://www.keycloak.org/observability/metrics-for-troubleshooting-keycloak) 가이드를 참조하세요.

- `keycloak_user_events_total`  
  이 메트릭에 대한 자세한 내용은 [자체 제공 메트릭](https://www.keycloak.org/observability/metrics-for-troubleshooting-keycloak) 가이드를 참조하세요.

아래는 지연 시간에 대한 히트맵(heatmap) 시각화 스크린샷으로, 분홍색 표시 중 하나에 마우스를 올렸을 때 예시가 표시되는 모습입니다.

![exemplar](https://www.keycloak.org/resources/images/guides/observability/exemplar.png)

**그림 1. 예시가 포함된 히트맵 다이어그램**

## 예시 설정하기

예시를 활용하려면 다음 단계를 수행하세요:

1. [메트릭으로 인사이트 얻기](https://www.keycloak.org/observability/configuration-metrics) 가이드에 설명된 대로 Keycloak의 메트릭을 활성화합니다.

2. [트레이싱으로 근본 원인 분석](https://www.keycloak.org/observability/tracing) 가이드에 설명된 대로 Keycloak의 트레이싱을 활성화합니다.

3. 모니터링 시스템에서 예시 저장소(exemplar storage)를 활성화합니다.

   Prometheus의 경우, 이는 [활성화가 필요한 미리 보기 기능(preview feature)](https://prometheus.io/docs/prometheus/latest/feature_flags/#exemplars-storage)입니다.

4. `OpenMetricsText1.0.0` 프로토콜을 사용하여 메트릭을 수집(scrape)합니다. 이 프로토콜은 Prometheus에서 기본적으로 활성화되어 있지 않습니다.

   Kubernetes 환경에서 `ServiceMonitor` 또는 유사한 리소스를 사용하는 경우, 커스텀 리소스(custom resource)의 spec에 다음을 추가하여 설정할 수 있습니다:

   ```
   apiVersion: monitoring.coreos.com/v1
   kind: ServiceMonitor
   metadata:
     ...
   spec:
     scrapeProtocols:
       - OpenMetricsText1.0.0
   ```

5. 트레이스에 연결할 메트릭 데이터소스(datasource)를 설정합니다.

   Grafana와 Prometheus를 사용하는 경우, Prometheus 데이터소스에 `exemplarTraceIdDestinations`를 설정하면 Jaeger 또는 Tempo와 같은 도구에서 제공하는 트레이싱 데이터소스를 가리키게 됩니다.

6. 대시보드에서 예시를 활성화합니다.

   예시를 표시하려는 각 대시보드의 각 쿼리에서 **Exemplars** 토글을 활성화하세요.
   올바르게 설정되면, 대시보드에 작은 점이나 별 모양이 나타나며 이를 클릭하면 트레이스를 볼 수 있습니다.

> **참고(NOTE):**
> - 수집 프로토콜을 지정하지 않으면, Prometheus는 기본적으로 콘텐츠 협상(content negotiation) 시 이를 전송하지 않으며, Keycloak은 예시를 포함하지 않는 PrometheusText 프로토콜로 폴백(fallback)합니다.
> - 트레이싱과 메트릭을 활성화했더라도 요청 샘플링(request sampling)에서 트레이스가 기록되지 않았다면, 노출된 메트릭에 예시가 포함되지 않습니다.
> - 브라우저로 메트릭 엔드포인트에 접근하면, 콘텐츠 협상으로 인해 PrometheusText 형식이 반환되며 예시를 볼 수 없습니다.

## 예시가 올바르게 동작하는지 확인하기

Keycloak의 예시 설정이 올바른지 확인하려면 다음 단계를 수행하세요:

1. Keycloak의 메트릭 및 트레이싱 설정 지침을 따릅니다.

2. 테스트 목적으로, 트레이싱 비율(tracing ratio)을 `1.0`으로 설정하여 모든 트레이스를 기록합니다.
   운영(production) 시스템에서 권장하는 샘플링 설정은 [트레이싱으로 근본 원인 분석](https://www.keycloak.org/observability/tracing#sampling)을 참조하세요.

3. Keycloak 인스턴스에 로그인하여 일부 트레이스를 생성합니다.

4. 다음과 유사한 명령으로 메트릭을 수집하고, 예시가 설정된 메트릭을 검색합니다:

   ```
   $ curl -s http://localhost:9000/metrics \
   -H 'Accept: application/openmetrics-text; version=1.0.0; charset=utf-8' \
   | grep "#.*trace_id"
   ```

   결과는 다음과 유사하게 출력되어야 합니다. 스팬(span) ID와 트레이스 ID가 추가된 `#` 이후를 확인하세요:

   ```
   http_server_requests_seconds_count {...} ... # {span_id="...",trace_id="..."} ...
   ```
