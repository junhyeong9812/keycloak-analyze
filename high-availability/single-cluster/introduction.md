---
source: https://www.keycloak.org/high-availability/single-cluster/introduction
keycloak_version: 26.6.2
translated: 2026-06-03
category: high-availability
---

# 단일 클러스터 배포(Single-cluster deployments)
> 원문 제목(EN): Single-cluster deployments
> 원문: https://www.keycloak.org/high-availability/single-cluster/introduction

단일 Keycloak 클러스터를 배포합니다. 선택적으로 여러 가용 영역(availability zone)에 걸쳐 배포할 수 있습니다.

## 단일 클러스터 설정을 사용해야 하는 경우

Keycloak 단일 클러스터 설정은 다음과 같은 사용 사례를 대상으로 합니다:

- 단일 Kubernetes 클러스터처럼 투명한 네트워킹(transparent networking)을 갖춘 인프라에 배포하는 경우.
- 정상 상태의 모든 Keycloak 인스턴스가 사용자 요청을 처리하기를 원하는 경우.
- 단일 AWS 리전(Region) 또는 이에 상응하는 저지연(low-latency) 환경으로 제한된 경우.
- 유지 관리를 위한 계획된 중단(planned outages)을 허용하는 경우.
- 정해진 사용자 수 및 요청 수 범위 내에 있는 경우.
- 주기적인 중단의 영향을 수용할 수 있는 경우.
- 필요한 네트워크 지연 시간(network latency)과 데이터베이스 구성을 갖춘 데이터 센터에 배포되는 경우.

## 테스트된 구성(Tested Configuration)

당사는 다음 구성으로 Keycloak을 정기적으로 테스트합니다:

- 동일 리전 내 세 개의 AWS 가용 영역에 걸쳐 배포된 OpenShift 클러스터.
  - [Red Hat OpenShift Service on AWS](https://www.redhat.com/en/technologies/cloud-computing/openshift/aws) (ROSA)로 프로비저닝하였으며, ROSA HCP를 사용합니다.
  - 각 가용 영역마다 최소 하나의 워커 노드(worker node).
  - OpenShift 버전 4.18.
- Amazon Aurora PostgreSQL 데이터베이스.
  - 한 가용 영역에 기본 DB 인스턴스(primary DB instance)를 두고, 나머지 가용 영역에 동기적으로 복제된 리더(reader) 인스턴스를 배치하는 고가용성 구성.
  - 버전 17.5.

## 구성(Configuration)

- Kubernetes 클러스터에 배포된 Keycloak.
  - 클라우드 환경의 경우, Keycloak의 지연 시간 요구 사항이 충족된다면 동일 리전 내 여러 가용 영역에 걸쳐 Pod를 스케줄링할 수 있습니다.
  - 온프레미스(on-premise) 환경의 경우, Keycloak의 지연 시간 요구 사항이 충족된다면 여러 데이터 센터에 걸쳐 Pod를 스케줄링할 수 있습니다.
- 가상 머신(virtual machines) 또는 베어 메탈(bare metal)에 배포된 Keycloak.
  - Keycloak의 지연 시간 요구 사항이 충족된다면 동일 클라우드 공급자 리전 내 여러 가용 영역 또는 여러 데이터 센터에 걸쳐 인스턴스를 스케줄링할 수 있습니다.
- Keycloak 인스턴스 간 왕복 지연 시간(round-trip latency)이 10ms 미만이어야 합니다.
- 데이터베이스.
  - 지원되는 데이터베이스 목록은 [데이터베이스 구성하기](https://www.keycloak.org/server/db)를 참고하십시오.
  - 여러 가용 영역에 걸친 배포는 영역 장애를 허용하고 복제본 간 데이터를 동기적으로 복제하는 데이터베이스를 활용해야 합니다.

동등한 설정도 작동할 수 있으나, 해당 환경의 성능 및 장애 동작을 직접 검증해야 합니다. [Keycloak Benchmark Project](https://www.keycloak.org/keycloak-benchmark/)에서 기능 테스트, 장애 테스트 및 부하 테스트를 제공합니다.

각 항목에 대한 자세한 내용은 [단일 클러스터 배포를 위한 빌딩 블록(Building blocks single-cluster deployments)](https://www.keycloak.org/high-availability/single-cluster/building-blocks) 가이드를 참고하십시오.

## 테스트된 부하(Tested load)

당사는 다음 부하로 Keycloak을 정기적으로 테스트합니다:

- 사용자 수: 1,000,000명
- 초당 요청 수: 300건

> **중요(IMPORTANT):** 운영 배포 환경에는 반드시 옵저버빌리티(observability) 스택을 통합하여 문제를 조기에 식별하고, 문제 발생 시 원인을 신속하게 파악할 수 있도록 해야 합니다. Keycloak에 대한 추가적인 부하는 문제 격리를 더 어렵게 만들므로, 총 사용자 수와 초당 요청 수가 증가할수록 이 점이 더욱 중요해집니다.

당사는 다음 부하까지 성공적으로 확장하였습니다:

- 사용자 수: 30,000,000명
- 초당 1,000건의 로그인, 20,000건의 토큰 갱신(token refresh).

이 테스트에는 다음 설정을 사용하였습니다:

- 단일 AWS 리전 내 3개의 가용 영역에 분산된 6개의 Pod로 구성된 단일 클러스터 설정.
  - 각 Pod에 40 vCPU 및 8 GB 메모리 제한 적용.
- 두 개의 가용 영역에 배포된 Amazon Aurora PostgreSQL 멀티 AZ(multi-az) 데이터베이스.
  - 인스턴스 유형: 리더 및 라이터 인스턴스 모두 `db.r8g.16xlarge`.

부하가 증가함에 따라 CPU 사용량도 선형적으로 증가하였습니다. Keycloak이 여기에 문서화된 값 이상으로 확장될 수도 있지만, Keycloak과 데이터베이스에 사용 가능한 리소스(CPU, 메모리)도 그에 맞게 확장해야 합니다.

자세한 내용은 [CPU 및 메모리 리소스 크기 조정 개념(Concepts for sizing CPU and memory resources)](https://www.keycloak.org/high-availability/single-cluster/concepts-memory-and-cpu-sizing) 가이드를 참고하십시오.

> **참고(NOTE):** [Keycloak Benchmark Project](https://www.keycloak.org/keycloak-benchmark/)를 활용하면 운영 환경에 배포하기 전에 배포가 예상 워크로드를 처리할 수 있는지 확인할 수 있습니다.

## 제한 사항(Limitations)

세 개의 가용 영역으로 인한 추가적인 이중화(redundancy)에도 불구하고, 다음과 같은 경우에는 여전히 다운타임(downtime)이 발생할 수 있습니다:

- 동시에 여러 노드 장애가 발생하는 경우.
- Keycloak 업그레이드를 롤아웃(rolling out)하는 경우.
- Kubernetes 클러스터와 같은 인프라가 장애를 겪는 경우.

제한 사항에 대한 자세한 내용은 [단일 클러스터 배포 개념(Concepts for single-cluster deployments)](https://www.keycloak.org/high-availability/single-cluster/concepts) 가이드를 참고하십시오.

## 다음 단계(Next steps)

다양한 가이드에서 필요한 개념과 빌딩 블록(building block)을 소개합니다. 각 빌딩 블록에 대해, 청사진(blueprint)은 완전히 작동하는 예시를 배포하는 방법을 보여줍니다. 운영 설정을 준비할 때는 추가적인 성능 튜닝과 보안 강화가 권장됩니다.

## 개념 및 빌딩 블록 개요(Concept and building block overview)

- [단일 클러스터 배포 개념(Concepts for single-cluster deployments)](https://www.keycloak.org/high-availability/single-cluster/concepts)
- [단일 클러스터 배포 빌딩 블록(Building blocks single-cluster deployments)](https://www.keycloak.org/high-availability/single-cluster/building-blocks)
- [데이터베이스 연결 풀 개념(Concepts for database connection pools)](https://www.keycloak.org/high-availability/single-cluster/concepts-database-connections)
- [스레드 풀 구성 개념(Concepts for configuring thread pools)](https://www.keycloak.org/high-availability/single-cluster/concepts-threads)
- [CPU 및 메모리 리소스 크기 조정 개념(Concepts for sizing CPU and memory resources)](https://www.keycloak.org/high-availability/single-cluster/concepts-memory-and-cpu-sizing)

## 빌딩 블록 청사진(Blueprints for building blocks)

- [여러 가용 영역에 AWS Aurora 배포하기(Deploying AWS Aurora in multiple availability zones)](https://www.keycloak.org/high-availability/single-cluster/deploy-aurora)
- [여러 가용 영역에 CloudNativePG 배포하기(Deploying CloudNativePG in multiple availability zones)](https://www.keycloak.org/high-availability/single-cluster/deploy-cnpg)
- [S3에 예약 백업을 포함한 CloudNativePG 배포하기(Deploying CloudNativePG with scheduled backups to S3)](https://www.keycloak.org/high-availability/single-cluster/deploy-cnpg-with-backup)
- [CloudNativePG 모니터링(Monitoring CloudNativePG)](https://www.keycloak.org/high-availability/single-cluster/monitoring-cnpg)
- [S3 백업에서 CloudNativePG 클러스터 복구하기(Recovering a CloudNativePG cluster from an S3 backup)](https://www.keycloak.org/high-availability/single-cluster/deploy-cnpg-recovery)
- [Operator를 사용하여 여러 가용 영역에 Keycloak 배포하기(Deploying Keycloak across multiple availability-zones with the Operator)](https://www.keycloak.org/high-availability/single-cluster/deploy-keycloak)
- [CloudNativePG 스위치오버 절차(CloudNativePG Switchover Procedure)](https://www.keycloak.org/high-availability/single-cluster/operate-cnpg-switchover)
