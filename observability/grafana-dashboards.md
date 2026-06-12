---
source: https://www.keycloak.org/observability/grafana-dashboards
keycloak_version: 26.6.2
translated: 2026-06-03
category: observability
---

# 대시보드에서 활동 시각화하기
> 원문 제목(EN): Visualizing activities in dashboards
> 원문: https://www.keycloak.org/observability/grafana-dashboards

Keycloak은 배포 내부에서 일어나는 일을 관찰할 수 있도록 메트릭(metrics)을 제공합니다.
메트릭이 시간에 따라 어떻게 변화하는지 파악하려면, 메트릭을 수집하고 그래프로 시각화하는 것이 도움이 됩니다.

이 가이드는 실행 중인 Grafana 인스턴스에서 수집된 Keycloak 메트릭을 시각화하는 방법을 안내합니다.

## 사전 요구사항(Prerequisites)

- Keycloak 메트릭이 활성화되어 있어야 합니다. 자세한 내용은 [메트릭으로 인사이트 얻기(Gaining insights with metrics)](https://www.keycloak.org/observability/configuration-metrics) 가이드를 참고하세요.
- Grafana 인스턴스가 실행 중이고, Keycloak 메트릭이 Prometheus 인스턴스에 수집되고 있어야 합니다.
- HTTP 요청 지연 히트맵(heatmap)이 올바르게 동작하려면, `http-metrics-histograms-enabled`를 `true`로 설정하여 HTTP 메트릭에 대한 히스토그램(histogram)을 활성화해야 합니다.

## Keycloak Grafana 대시보드

Grafana 대시보드는 Grafana 인스턴스에 가져오는(import) JSON 파일 형태로 배포됩니다.
Keycloak Grafana 대시보드의 JSON 정의 파일은 [keycloak/keycloak-grafana-dashboard GitHub 저장소](https://github.com/keycloak/keycloak-grafana-dashboard)에서 제공됩니다.

아래 단계에 따라 JSON 파일 정의를 다운로드하세요.

1. 아래 표를 참고하여 사용할 `keycloak-grafana-dashboards` 브랜치를 확인하세요.

   | Keycloak 버전 | `keycloak-grafana-dashboards` 브랜치/태그 |
   |---|---|
   | 26.1 - 26.2 | `26.2.0` |
   | >= 26.3 | `main` |

2. GitHub 저장소를 클론(clone)합니다.

   ```
   git clone -b BRANCH_FROM_STEP_1 https://github.com/keycloak/keycloak-grafana-dashboard.git
   ```

3. 대시보드 파일은 `keycloak-grafana-dashboard/dashboards` 디렉토리에 있습니다.

다음 섹션에서는 각 대시보드의 용도를 설명합니다.

### Keycloak 트러블슈팅(troubleshooting) 대시보드

이 대시보드는 JSON 파일 `keycloak-troubleshooting-dashboard.json`에서 제공됩니다.

대시보드 상단에는 [서비스 수준 지표(Service Level Indicators)로 성능 모니터링하기](https://www.keycloak.org/observability/keycloak-service-level-indicators)에 정의된 SLI(서비스 수준 지표) 그래프가 표시됩니다.
이 대시보드는 Keycloak 배포를 트러블슈팅할 때 [메트릭을 이용한 트러블슈팅(Troubleshooting using metrics)](https://www.keycloak.org/observability/metrics-for-troubleshooting) 가이드와 함께 활용할 수도 있습니다. 예를 들어, SLI 그래프가 예상한 결과를 나타내지 않을 때 유용합니다.

![트러블슈팅 대시보드](https://www.keycloak.org/resources/images/guides/observability/keycloak-troubleshooting-grafana-dashboard.png)

*그림 1. 트러블슈팅 대시보드*

### Keycloak 용량 계획(capacity planning) 대시보드

이 대시보드는 JSON 파일 `keycloak-capacity-planning-dashboard.json`에서 제공됩니다.

이 대시보드는 Keycloak 배포가 처리하는 부하(load)를 추정할 때 중요한 메트릭을 보여줍니다.
예를 들어, Keycloak이 수행하는 비밀번호 검증 횟수나 로그인 플로우(login flow) 횟수를 확인할 수 있습니다.
이 메트릭에 대한 자세한 내용은 [자체 제공 메트릭(Self-provided metrics)](https://www.keycloak.org/observability/metrics-for-troubleshooting-keycloak) 가이드를 참고하세요.

> **참고(NOTE):** 이 대시보드가 올바르게 동작하려면 Keycloak 이벤트 메트릭이 활성화되어 있어야 합니다. 활성화 방법은 [이벤트 메트릭으로 사용자 활동 모니터링하기(Monitoring user activities with event metrics)](https://www.keycloak.org/observability/event-metrics) 가이드를 참고하세요.

![용량 계획 대시보드](https://www.keycloak.org/resources/images/guides/observability/keycloak-capacity-planning-dashboard.png)

*그림 2. 용량 계획 대시보드*

## 대시보드 가져오기(Import)

1. Grafana 왼쪽 메뉴에서 대시보드 페이지를 엽니다.
2. **New**를 클릭한 다음 **Import**를 클릭합니다.
3. **Upload dashboard JSON file**을 클릭하고 가져올 대시보드의 JSON 파일을 선택합니다.
4. Prometheus 데이터 소스를 선택합니다.
5. **Import**를 클릭합니다.

> **팁(TIP):** Grafana 대시보드에는 Kubernetes가 삽입하는 레이블(label)이 포함되어 있습니다.
> 베어메탈(bare-metal) 배포 환경에서도 아래와 같이 Prometheus 설정 파일에 누락된 레이블을 추가하여 대시보드를 사용할 수 있습니다.
>
> **Prometheus Scrape Configuration**
> ```yaml
> scrape_configs:
>   # The job name is added as a label `job=<job_name>` to any time series scraped from this config.
>   - job_name: "keycloak-service"
>     static_configs:
>       - targets: ["localhost:9000", "localhost:9001", "localhost:9002"]
>         labels:
>           namespace: 'keycloak'
>           container: 'keycloak'
>     relabel_configs:
>       - source_labels: [__address__]
>         target_label: pod
> ```

## 대시보드 내보내기(Export)

대시보드를 JSON 형식으로 내보내는 것이 유용한 경우가 있습니다. 예를 들어, 당사의 대시보드 저장소에 변경 사항을 제안하고 싶을 때 활용할 수 있습니다.

1. 내보내려는 대시보드를 엽니다.
2. 대시보드 이름 옆 왼쪽 상단 모서리에 있는 **share** (![Grafana 공유 아이콘](https://www.keycloak.org/resources/images/guides/observability/grafana-share-icon.svg))를 클릭합니다.
3. **Export** 탭을 클릭합니다.
4. **Export for sharing externally**를 활성화합니다.
5. 결과 JSON을 저장할 위치에 따라 **Save to file**을 클릭하거나, **View JSON**을 클릭한 다음 **Copy to Clipboard**를 클릭합니다.

## 추가 참고 자료

[예시(exemplar)로 이상값 및 오류 분석하기(Analyzing outliers and errors with exemplars)](https://www.keycloak.org/observability/exemplars) 가이드에서 대시보드에 트레이스(trace)를 연결하는 방법을 계속해서 읽어보세요.
