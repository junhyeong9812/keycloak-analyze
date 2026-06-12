---
source: https://www.keycloak.org/getting-started/getting-started-scaling-and-tuning
keycloak_version: 26.6.2
translated: 2026-06-03
category: getting-started
---

# 스케일링
> 원문 제목(EN): Scaling
> 원문: https://www.keycloak.org/getting-started/getting-started-scaling-and-tuning

Keycloak을 시작한 후, 다음 스케일링(scaling) 및 튜닝(tuning) 지침을 사용하여 요구되는 부하에 맞게 인스턴스를 조정하는 것을 고려하십시오:

- 리소스 사용량 최소화
- 목표 응답 시간 달성
- 데이터베이스 풀 경합(pool contention) 최소화
- 메모리 부족 오류 또는 과도한 가비지 컬렉션(garbage collection) 오버헤드 해결
- 수평 스케일링(horizontal scaling)을 통한 고가용성(higher availability) 제공

## 수직 스케일링(Vertical Scaling)

Keycloak 워크로드를 모니터링하면서 CPU 또는 메모리가 과소 또는 과다 사용되는지 확인하십시오. JVM(Java Virtual Machine)에서 사용 가능한 리소스를 더 잘 조정하려면 [CPU 및 메모리 리소스 크기 산정 개념](https://www.keycloak.org/high-availability/single-cluster/concepts-memory-and-cpu-sizing)을 참조하십시오.

특히 메모리 부족 오류가 발생할 때, JVM에 사용 가능한 메모리 양을 늘리기 전에, 힙 덤프(heap dump)를 사용하여 메모리 사용량 증가의 원인을 파악하는 것이 가장 좋습니다. 과도한 응답 시간은 HTTP 작업 큐(work queue)가 너무 크다는 것을 나타낼 수도 있으며, 단순히 더 많은 메모리를 제공하는 것보다 부하 분산(load shedding)을 위한 튜닝이 더 나을 수 있습니다. 다음 섹션을 참조하십시오.

### 일반적인 튜닝 옵션(Common Tuning Options)

Keycloak은 사용 가능한 코어 수에 따라 사용되는 스레드(thread) 수를 자동으로 조정합니다. 스레드 수를 수동으로 변경하면 전반적인 처리량(throughput)이 향상될 수 있습니다. 자세한 내용은 [스레드 풀 구성 개념](https://www.keycloak.org/high-availability/single-cluster/concepts-threads)을 참조하십시오. 그러나 스레드 수를 변경할 때는 데이터베이스 연결과 같은 다른 JVM 리소스와 함께 수행해야 합니다. 그렇지 않으면 병목 현상(bottleneck)이 다른 곳으로 이동할 수 있습니다. 자세한 내용은 [데이터베이스 연결 풀 개념](https://www.keycloak.org/high-availability/single-cluster/concepts-database-connections)을 참조하십시오.

대기 중인 작업의 메모리 사용량을 제한하고 부하 분산(load shedding)을 제공하려면 [스레드 풀 구성 개념](https://www.keycloak.org/high-availability/single-cluster/concepts-threads#single-cluster-load-shedding)을 참조하십시오.

데이터베이스 연결을 얻는 데 시간 초과(timeout)가 발생하는 경우, 사용 가능한 연결 수를 늘리는 것을 고려해야 합니다. 자세한 내용은 [데이터베이스 연결 풀 개념](https://www.keycloak.org/high-availability/single-cluster/concepts-database-connections)을 참조하십시오.

### 수직 자동 스케일링(Vertical Autoscaling)

Kubernetes와 같은 일부 플랫폼은 수직 자동 스케일링(vertical autoscaling) 메커니즘을 제공합니다. 수직 자동 스케일링은 서버 인스턴스를 재시작해야 하는 경우 Keycloak에 권장되지 않으며, 이는 현재 Kubernetes의 Java에서의 경우입니다. 대신, 더 높은 CPU 및/또는 메모리 제한을 제공하여 JVM이 필요에 따라 해당 제한 내에서 적응할 수 있도록 하는 것을 고려하십시오.

## 수평 스케일링(Horizontal Scaling)

단일 Keycloak 인스턴스는 가용성 문제에 취약합니다. 인스턴스가 다운되면 다른 인스턴스가 시작될 때까지 전체 서비스 중단이 발생합니다. 서로 다른 머신에서 두 개 이상의 클러스터 멤버를 실행함으로써 Keycloak의 가용성을 크게 높일 수 있습니다.

단일 JVM은 처리할 수 있는 동시 요청 수에 제한이 있습니다. 추가 서버 인스턴스는 데이터베이스나 분산 캐싱(distributed caching)과 같은 연관 리소스가 스케일링을 제한할 때까지 처리량(throughput)의 거의 선형적인 확장을 제공할 수 있습니다.

일반적으로, Keycloak Operator가 수평 스케일링 관련 사항을 처리하도록 허용하는 것을 고려하십시오. Operator를 사용할 때, 수평 스케일링을 위해 Keycloak 커스텀 리소스(custom resource)의 `spec.instances`를 원하는 대로 설정하십시오. 자세한 내용은 [Operator를 사용하여 여러 가용 영역에 Keycloak 배포](https://www.keycloak.org/high-availability/single-cluster/deploy-keycloak)를 참조하십시오.

Operator를 사용하지 않는 경우, 다음 사항을 검토하십시오:

- 인스턴스가 별도의 머신에 있으면 더 높은 가용성이 가능합니다. Kubernetes에서는 Pod 안티-어피니티(anti-affinity)를 사용하여 이를 강제 적용하십시오.
- 분산 캐싱(distributed caching)을 사용하십시오. 멀티 클러스터(multi-cluster) 배포의 경우, 클러스터 멤버들이 동일한 상태를 공유하기 위해 외부 캐싱(external caching)을 사용하십시오. 관련 구성에 대한 자세한 내용은 [분산 캐시 구성](https://www.keycloak.org/server/caching)을 참조하십시오. 내장 Infinispan 캐시는 다음을 포함한 수평 스케일링 고려 사항이 있습니다:
  - 인스턴스들이 서로를 발견할 수 있는 방법이 필요합니다. 자세한 내용은 [분산 캐시 구성](https://www.keycloak.org/server/caching)의 디스커버리(discovery) 항목을 참조하십시오.
  - 이 캐시는 여러 멤버가 동시에 참여하거나 탈퇴하는 것을 원활하게 처리하지 못합니다. 특히, 동시에 탈퇴하는 멤버들은 데이터 손실로 이어질 수 있습니다. Kubernetes에서는 기본 직렬 처리(serial handling)를 사용하는 StatefulSet을 사용하여 Pod가 순차적으로 시작되고 중지되도록 하십시오. Deployment 사용은 지원되지 않으며 권장되지 않습니다.

전체 클러스터를 사용할 수 없을 때 서비스 가용성 손실을 방지하려면 멀티 클러스터 배포에 대한 자세한 내용을 고가용성(high availability) 가이드에서 확인하십시오. [고가용성 개요](https://www.keycloak.org/high-availability/introduction)를 참조하십시오.

### 수평 자동 스케일링(Horizontal Autoscaling)

수평 자동 스케일링(horizontal autoscaling)을 사용하면 필요에 따라 Keycloak 인스턴스를 추가하거나 제거할 수 있습니다. 시작 시간이 즉각적이지 않으며, 시작 시간을 최소화하기 위해 최적화된 이미지(optimized images)를 사용해야 한다는 점을 염두에 두십시오.

Kubernetes에서 Keycloak 커스텀 리소스는 확장 가능(scalable)하므로 [내장 자동 스케일러(built-in autoscaler)](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)의 대상이 될 수 있습니다. 예를 들어, 평균 CPU 사용률을 기준으로 스케일링하려면:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: keycloak-hpa
  namespace: keycloak-cluster
spec:
  scaleTargetRef:
    apiVersion: k8s.keycloak.org/v2beta1
    kind: Keycloak
    name: keycloak
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 80
```

> **참고(NOTE):** 영구 세션(persistent sessions)이 활성화된 경우 메모리 기반 스케일링은 일반적으로 필요하지 않으며, 원격 Infinispan을 사용할 때는 전혀 필요하지 않습니다. 영구 세션 또는 원격 Infinispan을 사용하는 중에 메모리 문제가 발생하면, 문제를 완전히 진단하고 [CPU 및 메모리 리소스 크기 산정 개념](https://www.keycloak.org/high-availability/single-cluster/concepts-memory-and-cpu-sizing) 가이드를 다시 검토하는 것이 가장 좋습니다. 수평 스케일링보다 메모리 요청(request) 및 제한(limit)을 조정하는 것이 더 바람직합니다.

[커스텀 메트릭(custom metrics)](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/#autoscaling-on-multiple-metrics-and-custom-metrics) 사용을 포함한 추가 정보는 [Kubernetes 문서](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)를 참조하십시오.
