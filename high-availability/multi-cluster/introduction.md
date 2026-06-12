---
source: https://www.keycloak.org/high-availability/multi-cluster/introduction
keycloak_version: 26.6.2
translated: 2026-06-03
category: high-availability
---

# 멀티 클러스터 배포

> 원문 제목(EN): Multi-cluster deployments
> 원문: https://www.keycloak.org/high-availability/multi-cluster/introduction

독립적인 Kubernetes 클러스터에 있는 여러 Keycloak 배포를 연결합니다.

Keycloak은 내장된 Infinispan 캐시를 통해 서로 연결되는 여러 Keycloak 인스턴스로 구성된 배포를 지원합니다. 로드 밸런서는 이러한 인스턴스들에 부하를 고르게 분산할 수 있습니다.
이러한 설정은 투명한 네트워크(transparent network)를 대상으로 하며, 자세한 내용은 [단일 클러스터 배포(Single-cluster deployments)](https://www.keycloak.org/high-availability/single-cluster/introduction)를 참조하십시오.

멀티 클러스터 설정은 추가 컴포넌트를 더함으로써, 일부 환경에서 필요할 수 있는 추가적인 고가용성(high availability)을 제공하기 위해 비투명 네트워크(non-transparent network)를 연결할 수 있습니다.

## 멀티 클러스터 설정을 사용해야 하는 경우

Keycloak의 멀티 클러스터 배포 기능은 다음과 같은 사용 사례를 대상으로 합니다:

- 단일 AWS 리전 또는 이에 준하는 저지연 설정으로 제한된 경우.
- 유지보수를 위한 계획된 중단(planned outage)을 허용하는 경우.
- 정의된 사용자 수 및 요청 수 범위 내에 해당하는 경우.
- 주기적인 중단의 영향을 수용할 수 있는 경우.
- 요구되는 네트워크 지연 시간 및 데이터베이스 구성이 갖춰진 데이터 센터에 배포하는 경우.

## 테스트된 구성(Tested Configuration)

우리는 다음 구성으로 Keycloak을 정기적으로 테스트합니다:

- 동일한 AWS 리전 내에 있는 두 개의 OpenShift 단일-AZ 클러스터
  - ROSA HCP를 사용하여 [Red Hat OpenShift Service on AWS](https://www.redhat.com/en/technologies/cloud-computing/openshift/aws) (ROSA)로 프로비저닝됨.
  - 모든 워커 노드는 단일 가용 영역(Availability Zone)에 위치.
  - OpenShift 버전 4.18.
- Amazon Aurora PostgreSQL 데이터베이스
  - 하나의 가용 영역에 기본(primary) DB 인스턴스가 있고, 두 번째 가용 영역에 동기식으로 복제된 리더(reader)가 있는 고가용성 구성.
  - 버전 17.5.
- 두 ROSA 클러스터로 트래픽을 전송하는 AWS Global Accelerator.
- 장애 조치(failover)를 자동화하기 위해 ROSA의 Prometheus 및 Alert Manager에 의해 트리거되는 AWS Lambda.

## 지원되는 구성(Supported Configuration)

다음 구성이 지원됩니다:

- 동일한 AWS 리전 내에 있는 두 개의 Kubernetes 단일-AZ 클러스터
  - ROSA HCP 또는 ROSA classic을 사용하여 [Red Hat OpenShift Service on AWS](https://www.redhat.com/en/technologies/cloud-computing/openshift/aws) (ROSA)로 프로비저닝됨.
  - 각 Kubernetes 클러스터의 모든 워커는 단일 가용 영역(Availability Zone)에 위치.
  - Kubernetes 버전 1.30.
- Amazon Aurora PostgreSQL 데이터베이스
  - 하나의 가용 영역에 기본 DB 인스턴스가 있고, 두 번째 가용 영역에 동기식으로 복제된 리더가 있는 고가용성 구성.
  - 버전 17.5.
- 두 ROSA 클러스터로 트래픽을 전송하는 AWS Global Accelerator.
- 장애 조치를 자동화하기 위한 AWS Lambda.

동등한 설정도 작동할 수 있지만, 해당 환경의 성능 및 장애 동작을 직접 검증해야 합니다.
[Keycloak Benchmark Project](https://www.keycloak.org/keycloak-benchmark/)에서 기능 테스트, 장애 테스트, 부하 테스트를 제공합니다.

각 항목에 대한 자세한 내용은 [멀티 클러스터 배포의 빌딩 블록(Building blocks multi-cluster deployments)](https://www.keycloak.org/high-availability/multi-cluster/building-blocks) 가이드를 참조하십시오.

## 테스트된 부하(Tested load)

우리는 다음 부하로 Keycloak을 정기적으로 테스트합니다:

- 1,000,000 사용자
- 초당 300 요청

> **중요(IMPORTANT):** 프로덕션 배포는 반드시 가시성(observability) 스택과 통합하여 문제를 조기에 파악하고 문제 발생 시 트러블슈팅을 용이하게 해야 합니다. Keycloak에 대한 추가적인 수요는 문제 격리를 더 어렵게 만들며, 이는 총 사용자 수 및 초당 요청 수가 증가할수록 더욱 중요해집니다.

이 값들로 진행한 테스트에서 명확한 상한선은 발견되지 않았지만, 더 높은 볼륨에 대해서는 수평적 및 수직적으로 확장된 Keycloak 인스턴스와 데이터베이스로 직접 테스트하기를 권장합니다.

자세한 내용은 [CPU 및 메모리 리소스 사이징 개념(Concepts for sizing CPU and memory resources)](https://www.keycloak.org/high-availability/multi-cluster/concepts-memory-and-cpu-sizing) 가이드를 참조하십시오.

## 제한 사항(Limitations)

두 사이트의 추가적인 이중화(redundancy)에도 불구하고 다운타임이 여전히 발생할 수 있습니다:

- 특정 장애 시나리오에서는 최대 5분의 다운타임이 발생할 수 있습니다.
- 특정 장애 시나리오 이후에는 장애가 발생한 사이트를 다시 온라인 상태로 복구하여 이중화를 복원하기 위해 수동 개입이 필요할 수 있습니다.
- 특정 스위치오버(switchover) 시나리오에서는 최대 5분의 다운타임이 발생할 수 있습니다.

제한 사항에 대한 자세한 내용은 [멀티 클러스터 배포 개념(Concepts for multi-cluster deployments)](https://www.keycloak.org/high-availability/multi-cluster/concepts) 가이드를 참조하십시오.

## 다음 단계

각 가이드는 필요한 개념과 빌딩 블록(building block)을 소개합니다.
각 빌딩 블록에 대해, 블루프린트(blueprint)는 완전히 기능하는 예제를 설정하는 방법을 보여줍니다.
프로덕션 설정을 준비할 때는 추가적인 성능 튜닝 및 보안 강화가 권장됩니다.

## 개념 및 빌딩 블록 개요

- [멀티 클러스터 배포 개념(Concepts for multi-cluster deployments)](https://www.keycloak.org/high-availability/multi-cluster/concepts)
- [멀티 클러스터 배포의 빌딩 블록(Building blocks multi-cluster deployments)](https://www.keycloak.org/high-availability/multi-cluster/building-blocks)
- [데이터베이스 연결 풀 개념(Concepts for database connection pools)](https://www.keycloak.org/high-availability/multi-cluster/concepts-database-connections)
- [스레드 풀 구성 개념(Concepts for configuring thread pools)](https://www.keycloak.org/high-availability/multi-cluster/concepts-threads)
- [CPU 및 메모리 리소스 사이징 개념(Concepts for sizing CPU and memory resources)](https://www.keycloak.org/high-availability/multi-cluster/concepts-memory-and-cpu-sizing)
- [Infinispan CLI 명령 자동화 개념(Concepts to automate Infinispan CLI commands)](https://www.keycloak.org/high-availability/multi-cluster/concepts-infinispan-cli-batch)

## 빌딩 블록을 위한 블루프린트

- [여러 가용 영역에 AWS Aurora 배포하기(Deploying AWS Aurora in multiple availability zones)](https://www.keycloak.org/high-availability/multi-cluster/deploy-aurora)
- [Infinispan Operator를 사용한 HA용 Infinispan 배포하기(Deploying Infinispan for HA with the Infinispan Operator)](https://www.keycloak.org/high-availability/multi-cluster/deploy-infinispan-kubernetes-crossdc)
- [Operator를 사용한 HA용 Keycloak 배포하기(Deploying Keycloak for HA with the Operator)](https://www.keycloak.org/high-availability/multi-cluster/deploy-keycloak-kubernetes)
- [AWS Global Accelerator 로드 밸런서 배포하기(Deploying an AWS Global Accelerator load balancer)](https://www.keycloak.org/high-availability/multi-cluster/deploy-aws-accelerator-loadbalancer)
- [응답하지 않는 사이트를 비활성화하는 AWS Lambda 배포하기(Deploying an AWS Lambda to disable a non-responding site)](https://www.keycloak.org/high-availability/multi-cluster/deploy-aws-accelerator-fencing-lambda)

## 운영 절차(Operational procedures)

- [사이트 동기화(Synchronizing sites)](https://www.keycloak.org/high-availability/multi-cluster/operate-synchronize)
- [사이트 오프라인으로 전환(Taking a site offline)](https://www.keycloak.org/high-availability/multi-cluster/operate-site-offline)
- [사이트 온라인으로 전환(Bringing a site online)](https://www.keycloak.org/high-availability/multi-cluster/operate-site-online)
- [멀티 클러스터 배포를 위한 헬스 체크(Health checks for multi-cluster deployments)](https://www.keycloak.org/high-availability/multi-cluster/health-checks)
- [업그레이드 관리(Managing upgrades)](https://www.keycloak.org/high-availability/multi-cluster/upgrades)
