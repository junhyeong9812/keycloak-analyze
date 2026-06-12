---
source: https://www.keycloak.org/high-availability/introduction
keycloak_version: 26.6.2
translated: 2026-06-03
category: high-availability
---

# 고가용성(High Availability) 개요
> 원문 제목(EN): High availability overview
> 원문: https://www.keycloak.org/high-availability/introduction

Keycloak는 다양한 고가용성(high-availability) 아키텍처로 배포할 수 있으며, 시스템 관리자는 자신의 요구 사항에 가장 적합한 배포 유형을 선택할 수 있습니다. 올바른 아키텍처를 결정할 때는 배포의 용이성, 비용, 장애 허용(fault-tolerance) 보장이 중요한 고려 사항입니다.

## 아키텍처(Architectures)

이 문서에서는 Keycloak를 배포하는 두 가지 고가용성 아키텍처를 설명합니다: 단일 클러스터(single-cluster) 배포와 멀티 클러스터(multi-cluster) 배포입니다.

### 단일 클러스터(Single-cluster) 배포

필요한 네트워크 지연(network latency) 및 데이터베이스 구성을 갖추고, 선택적으로 여러 가용 영역(availability zone) 또는 데이터 센터(data center)에 걸쳐 단일 클러스터에 Keycloak를 배포하려면 [Single-cluster deployments](https://www.keycloak.org/high-availability/single-cluster/introduction)를 참고하세요.

**장점(Advantages)**

- 외부 의존성(external dependencies)이 없습니다.
- 투명한 네트워킹(transparent networking)을 갖춘 단일 Kubernetes 클러스터 또는 가상 머신(virtual machine) 집합에 배포할 수 있습니다.
- 여러 가용 영역 또는 데이터 센터에 배포한 경우, 가용 영역 장애 또는 데이터 센터 장애를 허용합니다.

**단점(Disadvantages)**

- Kubernetes 클러스터가 단일 장애 지점(single point of failure)입니다:
  - 컨트롤 플레인(control-plane) 장애가 모든 Keycloak 파드(pod)에 영향을 줄 수 있습니다.

### 멀티 클러스터(Multi-cluster) 배포

필요한 네트워크 지연 및 데이터베이스 구성을 갖추고, 예를 들어 두 개의 가용 영역 또는 데이터 센터에 각각 위치한 서로 다른 Kubernetes 클러스터에 배포된 두 Keycloak 클러스터를 연결하려면 [Multi-cluster deployments](https://www.keycloak.org/high-availability/multi-cluster/introduction)를 참고하세요.

**장점(Advantages)**

- 가용 영역 장애를 허용합니다.
- Kubernetes 클러스터 장애를 허용합니다.
- 투명한 네트워킹을 제공하지 않는 두 네트워크를 연결합니다.
- 별도의 배포가 필요한 경우 규정 준수(regulatory compliance)를 충족합니다.

**단점(Disadvantages)**

- 복잡성(Complexity):
  - 외부 로드 밸런서(external load-balancer)가 필요합니다.
  - 각 사이트(site)에 별도의 Infinispan 클러스터가 필요합니다.
- 비용(Cost):
  - 추가 로드 밸런서가 필요합니다.
  - 외부 Infinispan 클러스터를 위한 추가 컴퓨팅 자원이 필요합니다.
  - 두 개의 Kubernetes 컨트롤 플레인을 프로비저닝해야 합니다.
- 세 개 이상의 가용 영역에서는 지원되지 않습니다.

### 다음 단계(Next Steps)

다양한 고가용성 아키텍처와 지원되는 구성에 대해 더 알아보려면 각각의 가이드를 참고하세요.

- [Single-cluster deployments](https://www.keycloak.org/high-availability/single-cluster/introduction)
- [Multi-cluster deployments](https://www.keycloak.org/high-availability/multi-cluster/introduction)
