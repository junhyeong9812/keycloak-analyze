---
source: https://www.keycloak.org/observability/metrics-for-troubleshooting
keycloak_version: 26.6.2
translated: 2026-06-03
category: observability
---

# 메트릭을 활용한 문제 해결
> 원문 제목(EN): Troubleshooting using metrics
> 원문: https://www.keycloak.org/observability/metrics-for-troubleshooting

오류 및 성능 문제 해결을 위해 메트릭을 활용합니다.

실행 중인 Keycloak 배포 환경에서는 시스템이 어떻게 동작하는지, 그리고 서비스 수준 목표(SLO, Service Level Objectives)를 충족하는지 이해하는 것이 중요합니다.
SLO에 대한 자세한 내용은 [서비스 수준 지표로 성능 모니터링](https://www.keycloak.org/observability/keycloak-service-level-indicators) 가이드를 참조하십시오.

이 가이드는 "SLO가 충족되지 않을 때 무엇을 할 수 있는가?"라는 질문에 답하는 방향을 제시합니다.

Keycloak은 여러 컴포넌트(component)로 구성되어 있으며, 그 중 하나의 문제나 잘못된 설정이 서비스 수준 지표(SLI)를 바람직하지 않은 수치로 이끌 수 있습니다.

이 가이드에서 제공하는 지침은 다음 예시를 통해 설명됩니다:

---

**관찰:** 지연 시간(latency) 서비스 수준 목표가 충족되지 않습니다.

**문제를 나타내는 메트릭:**

1. Keycloak의 데이터베이스 연결 풀(connection pool)이 자주 고갈되며, 풀에서 연결을 가져오기 위해 스레드가 대기 중입니다.
2. Keycloak의 `users` 캐시 적중률(cache hit ratio)이 약 5%로 낮습니다. 이는 20번의 사용자 검색 중 1번만 캐시에서 사용자 데이터를 가져오고, 나머지는 데이터베이스에서 로드해야 한다는 의미입니다.

**제안된 가능한 완화 방법:**

- `users` 캐시 크기를 더 높은 값으로 늘려 데이터베이스 읽기 횟수를 줄입니다.
- 연결 풀의 연결 수를 늘립니다. 이를 위해 데이터베이스의 메트릭을 확인하고, 예를 들어 사용 가능한 프로세서 수를 늘리는 등의 방법으로 더 높은 부하에 맞게 조정해야 합니다.

---

> **참고(NOTE):**
>
> - 이 가이드는 Keycloak 메트릭에 초점을 맞춥니다. 데이터베이스 자체의 문제 해결은 범위를 벗어납니다.
> - 이 가이드는 일반적인 지침을 제공합니다. 구성 변경 사항은 항상 이전 구성과 새 구성에 대한 메트릭을 비교하는 성능 테스트를 수행하여 확인해야 합니다.

> **참고(NOTE):**
>
> 아래 메트릭에 대한 Grafana 대시보드는 [대시보드에서 활동 시각화](https://www.keycloak.org/observability/grafana-dashboards) 가이드에서 확인할 수 있습니다.

## Keycloak 주요 메트릭 목록

- [자체 제공 메트릭(Self-provided metrics)](https://www.keycloak.org/observability/metrics-for-troubleshooting-keycloak)
- [JVM 메트릭](https://www.keycloak.org/observability/metrics-for-troubleshooting-jvm)
- [데이터베이스 메트릭(Database Metrics)](https://www.keycloak.org/observability/metrics-for-troubleshooting-database)
- [HTTP 메트릭](https://www.keycloak.org/observability/metrics-for-troubleshooting-http)
- [로컬 캐싱 메트릭(Local caching metrics)](https://www.keycloak.org/observability/metrics-for-troubleshooting-cache)
- [단일 클러스터 배포(Single-cluster deployments)](https://www.keycloak.org/high-availability/single-cluster/introduction) 메트릭
  - [클러스터링 메트릭(Clustering metrics)](https://www.keycloak.org/observability/metrics-for-troubleshooting-clustering-and-network)
  - [단일 클러스터 배포를 위한 임베디드 Infinispan 메트릭(Embedded Infinispan metrics for single-cluster deployments)](https://www.keycloak.org/observability/metrics-for-troubleshooting-embedded-caches)
- [멀티 클러스터 배포(Multi-cluster deployments)](https://www.keycloak.org/high-availability/multi-cluster/introduction) 메트릭
  - [멀티 클러스터 배포를 위한 임베디드 Infinispan 메트릭(Embedded Infinispan metrics for multi-cluster deployments)](https://www.keycloak.org/observability/metrics-for-troubleshooting-embedded-caches-multi-cluster)
  - [외부 Infinispan 메트릭(External Infinispan metrics)](https://www.keycloak.org/observability/metrics-for-troubleshooting-external-infinispan-multi-cluster)
