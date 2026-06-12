---
source: https://www.keycloak.org/observability/configuration-metrics
keycloak_version: 26.6.2
translated: 2026-06-03
category: observability
---

# 메트릭으로 인사이트 얻기
> 원문 제목(EN): Gaining insights with metrics
> 원문: https://www.keycloak.org/observability/configuration-metrics

실행 중인 Keycloak 인스턴스의 상태와 활동에 대한 인사이트를 얻기 위해 메트릭(metrics)을 수집합니다.

Keycloak에는 메트릭 지원이 내장되어 있습니다. 이 가이드에서는 서버 메트릭을 활성화하고 구성하는 방법을 설명합니다.

## 메트릭 활성화(Enabling Metrics)

빌드 타임 옵션(build time option) `metrics-enabled`를 사용하여 메트릭을 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] start --metrics-enabled=true
```

## 메트릭 조회(Querying Metrics)

Keycloak은 관리 인터페이스(management interface)의 다음 엔드포인트에서 메트릭을 노출합니다:

- `/metrics`

관리 인터페이스에 대한 자세한 내용은 [관리 인터페이스 구성(Configuring the Management Interface)](https://www.keycloak.org/server/management-interface)을 참조하십시오.
엔드포인트의 응답은 `application/openmetrics-text` 콘텐츠 타입을 사용하며, Prometheus(OpenMetrics) 텍스트 형식을 기반으로 합니다. 아래 스니펫은 응답의 예시입니다:

```
# HELP base_gc_total Displays the total number of collections that have occurred. This attribute lists -1 if the collection count is undefined for this collector.
# TYPE base_gc_total counter
base_gc_total{name="G1 Young Generation",} 14.0
# HELP jvm_memory_usage_after_gc_percent The percentage of long-lived heap pool used after the last GC event, in the range [0..1]
# TYPE jvm_memory_usage_after_gc_percent gauge
jvm_memory_usage_after_gc_percent{area="heap",pool="long-lived",} 0.0
# HELP jvm_threads_peak_threads The peak live thread count since the Java virtual machine started or peak was reset
# TYPE jvm_threads_peak_threads gauge
jvm_threads_peak_threads 113.0
# HELP agroal_active_count Number of active connections. These connections are in use and not available to be acquired.
# TYPE agroal_active_count gauge
agroal_active_count{datasource="default",} 0.0
# HELP base_memory_maxHeap_bytes Displays the maximum amount of memory, in bytes, that can be used for memory management.
# TYPE base_memory_maxHeap_bytes gauge
base_memory_maxHeap_bytes 1.6781410304E10
# HELP process_start_time_seconds Start time of the process since unix epoch.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.675188449054E9
# HELP system_load_average_1m The sum of the number of runnable entities queued to available processors and the number of runnable entities running on the available processors averaged over a period of time
# TYPE system_load_average_1m gauge
system_load_average_1m 4.005859375

...
```

## 다음 단계(Next steps)

메트릭 사용 방법을 알아보려면 [서비스 수준 지표로 성능 모니터링(Monitoring performance with Service Level Indicators)](https://www.keycloak.org/observability/keycloak-service-level-indicators) 및 [메트릭을 활용한 문제 해결(Troubleshooting using metrics)](https://www.keycloak.org/observability/metrics-for-troubleshooting) 가이드를 읽어보십시오.

## 관련 옵션(Relevant options)

|  | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`cache-metrics-histograms-enabled`**<br><br>내장 캐시(embedded caches)에 대한 메트릭 히스토그램(histograms)을 활성화합니다.<br><br>**CLI:** `--cache-metrics-histograms-enabled`<br>**Env:** `KC_CACHE_METRICS_HISTOGRAMS_ENABLED`<br><br>메트릭이 활성화된 경우에만 사용 가능 | `true`, `false` | `false` |
| **`http-metrics-histograms-enabled`**<br><br>HTTP 서버 요청 지속 시간에 대한 기본 버킷(default buckets)을 포함한 히스토그램을 활성화합니다.<br><br>**CLI:** `--http-metrics-histograms-enabled`<br>**Env:** `KC_HTTP_METRICS_HISTOGRAMS_ENABLED`<br><br>메트릭이 활성화된 경우에만 사용 가능 | `true`, `false` | `false` |
| **`http-metrics-slos`**<br><br>HTTP 서버 요청에 대한 서비스 수준 목표(service level objectives)입니다.<br><br>기본 히스토그램 대신 사용하거나, 추가 버킷을 추가하기 위해 조합하여 사용합니다. 밀리초 단위로 정의된 쉼표로 구분된 값 목록을 지정합니다. 5ms에서 10s까지의 버킷 예시: `5,10,25,50,250,500,1000,2500,5000,10000`<br><br>**CLI:** `--http-metrics-slos`<br>**Env:** `KC_HTTP_METRICS_SLOS`<br><br>메트릭이 활성화된 경우에만 사용 가능 | *String* |  |
| **`metrics-enabled`** *(빌드 옵션)*<br><br>서버가 메트릭을 노출해야 하는지 여부입니다.<br><br>활성화하면 메트릭이 `/metrics` 엔드포인트에서 사용 가능합니다.<br><br>**CLI:** `--metrics-enabled`<br>**Env:** `KC_METRICS_ENABLED` | `true`, `false` | `false` |
