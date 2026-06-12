---
source: https://www.keycloak.org/server/supported-configurations
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 지원 구성
> 원문 제목(EN): Supported Configurations
> 원문: https://www.keycloak.org/server/supported-configurations

Keycloak를 프로덕션 환경에서 실행할 때 테스트되고 지원되는 플랫폼(platform), 버전, 구성(configuration)에 대한 개요를 제공합니다.

## Java 가상 머신(Java Virtual Machine)

Keycloak는 실행을 위해 자바 가상 머신(JVM)이 필요합니다. 다음 자바 개발 키트(JDK) 버전이 지원됩니다:

- OpenJDK 17 (LTS)
- OpenJDK 21 (LTS)
- OpenJDK 25 (LTS)

> **참고(NOTE):** 최신 성능 개선 사항을 활용하려면, 프로덕션 배포에는 지원되는 최신 JDK 버전을 사용할 것을 권장합니다. 현재는 OpenJDK 25입니다.

### 컨테이너 이미지(Container Image)

Keycloak는 OpenJDK 21을 사용하는 공식 컨테이너 이미지를 제공합니다. 커스텀 확장(extension)을 작성할 때 이 점을 고려하십시오. 컨테이너 이미지에 대한 자세한 내용은 [Running Keycloak in a container](https://www.keycloak.org/server/containers)를 참조하십시오.

## 런타임 플랫폼(Runtime Platform)

Keycloak는 다양한 환경에 배포할 수 있습니다:

- **베어 메탈(Bare Metal) / 가상 머신(Virtual Machines)** - Linux 또는 Windows 서버에 직접 설치
- **컨테이너(Containers)** - Docker, Podman
- **Kubernetes** - OpenShift 4.18-4.21 (Kubernetes API 1.31-1.34에 해당)

> **참고(NOTE):** OpenShift가 아닌 다른 Kubernetes 배포판(Amazon EKS, Azure Kubernetes Service 등)은 최선 노력(best-effort) 방식으로만 지원됩니다. 즉, 지원되는 Kubernetes API 또는 OpenShift 버전에 고유한 문제에 대해서는 지원이 제공되지만, 특정 Kubernetes 배포판에서만 재현되는 문제는 지원되지 않을 수 있습니다.

> **참고(NOTE):** 각 환경의 지원 버전은 해당 벤더가 현재 지원하는 버전으로 제한됩니다. 예를 들어, OpenShift의 경우 Red Hat이 현재 지원하는 버전만 Keycloak에서 지원됩니다.

## 지원 데이터베이스(Supported Databases)

Keycloak는 다양한 관계형 데이터베이스(relational database)를 기본 지원합니다. 아래 표는 지원되는 데이터베이스와 테스트된 버전을 나열합니다.

| 데이터베이스 | 지원 버전 |
|---|---|
| MariaDB Server | 11.8 (LTS), 11.4 (LTS), 10.11 (LTS), 10.6 (LTS) |
| Microsoft SQL Server | 2022, 2019 |
| MySQL | 8.4 (LTS), 8.0 (LTS) |
| Oracle Database | 23.x (즉, 23.5+), 19c (19.3+) (**참고:** Oracle RAC도 동일한 데이터베이스 엔진 버전 사용 시 지원됨, 예: 23.5+, 19.3+) |
| PostgreSQL | 18.x, 17.x, 16.x, 15.x, 14.x |
| EnterpriseDB Advanced | 18.x, 17.x |
| Amazon Aurora PostgreSQL | 17.x, 16.x, 15.x |
| Azure SQL Database | 최신(latest) |
| Azure SQL Managed Instance | 최신(latest) |

지원되는 데이터베이스 구성에 대한 자세한 내용은 [Configuring the database](https://www.keycloak.org/server/db) 가이드를 참조하십시오.

## 지원 브라우저(Supported Browsers)

로그인 페이지, 관리자 콘솔(Admin Console), 계정 콘솔(Account Console)을 포함한 Keycloak UI는 다음 브라우저에서 지원됩니다:

| 브라우저 | 지원 버전 |
|---|---|
| Google Chrome | 최신 안정 버전(Latest stable version) |
| Mozilla Firefox | 최신 안정 버전(Latest stable version) |
| Microsoft Edge | 최신 안정 버전(Latest stable version) |
| Apple Safari | 최신 안정 버전(Latest stable version) |

> **참고(NOTE):** 브라우저의 데스크톱 및 모바일 버전 모두 지원됩니다.

> **참고(NOTE):** 관리자 콘솔과 계정 콘솔은 JavaScript가 활성화되어 있어야 합니다. 전체 기능을 사용하려면 브라우저가 ES6+, WebAuthn, Web Crypto API를 포함한 최신 웹 표준을 지원해야 합니다.

## 클러스터링 및 고가용성(Clustering and High Availability)

Keycloak는 외부 Infinispan 16.0.8을 사용하여 고가용성(high availability)과 확장성(scalability)을 위한 클러스터링(clustering)을 지원합니다. 자세한 내용은 [High availability overview](https://www.keycloak.org/high-availability/introduction)를 참조하십시오.

## 하드웨어 요구 사항(Hardware Requirements)

Keycloak 실행에 필요한 하드웨어 요구 사항은 예상 부하(load)와 배포 환경에 따라 달라집니다. 다양한 배포 시나리오에 대한 하드웨어 사이징 권장 사항은 [High availability overview](https://www.keycloak.org/high-availability/introduction)를 참조하십시오.

## 추가 리소스(Additional Resources)

보다 자세한 구성 정보는 다음을 참조하십시오:

- [Configuring Keycloak for production](https://www.keycloak.org/server/configuration-production)
- [Configuring the database](https://www.keycloak.org/server/db)
- [Running Keycloak in a container](https://www.keycloak.org/server/containers)
- [High availability overview](https://www.keycloak.org/high-availability/introduction)
