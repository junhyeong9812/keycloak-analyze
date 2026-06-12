---
source: https://www.keycloak.org/server/directory-structure
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 디렉터리 구조
> 원문 제목(EN): Directory Structure
> 원문: https://www.keycloak.org/server/directory-structure

설치 루트 하위 각 디렉터리의 용도를 이해합니다.

## 설치 위치(Installation Locations)

zip 파일로 설치하는 경우 기본 설치 루트 디렉터리는 `keycloak-26.6.2`이며, 파일 시스템 상 원하는 위치에 생성할 수 있습니다.

`/opt/keycloak`은 [컨테이너에서 Keycloak 실행](https://www.keycloak.org/server/containers), [Docker](https://www.keycloak.org/getting-started/getting-started-docker), [Podman](https://www.keycloak.org/getting-started/getting-started-podman), [Kubernetes](https://www.keycloak.org/getting-started/getting-started-kube), [OpenShift](https://www.keycloak.org/getting-started/getting-started-openshift)를 포함하여 Keycloak의 컨테이너화된 모든 사용 사례에서 서버의 기본 설치 위치입니다.

> **참고(NOTE):** 나머지 문서에서 상대 경로는 설치 루트를 기준으로 합니다. 예를 들어 `conf/file.xml`은 `<install root>/conf/file.xml`을 의미합니다.

## 디렉터리 구조(Directory Structure)

Keycloak 설치 루트 하위에는 다음과 같은 여러 폴더가 존재합니다:

- **bin/** - `kc.sh|bat`, `kcadm.sh|bat`, `kcreg.sh|bat`을 포함하여 서버를 위한 모든 셸 스크립트가 들어 있습니다.
    - **client/** - 내부적으로 사용됩니다.

- **conf/** - `keycloak.conf`를 포함한 구성 파일용 디렉터리입니다. [Keycloak 구성하기](https://www.keycloak.org/server/configuration)를 참조하세요. 구성 파일 경로를 지정하는 많은 옵션이 이 디렉터리를 기준으로 한 상대 경로를 사용합니다.
    - **truststores/** - `truststore-paths` 옵션이 사용하는 기본 경로입니다. [신뢰할 수 있는 인증서 구성하기](https://www.keycloak.org/server/keycloak-truststore)를 참조하세요.

- **data/** - 트랜잭션 로그와 같은 런타임 정보를 서버가 저장하는 디렉터리입니다.
    - **logs/** - 파일 로깅의 기본 디렉터리입니다. [로깅 구성하기](https://www.keycloak.org/server/logging)를 참조하세요.

- **lib/** - 내부적으로 사용됩니다.

- **providers/** - 사용자가 제공하는 의존성(dependency)을 위한 디렉터리입니다. 서버 확장에 대해서는 [프로바이더 구성하기](https://www.keycloak.org/server/configuration-provider)를, JDBC 드라이버 추가 예시는 [데이터베이스 구성하기](https://www.keycloak.org/server/db)를 참조하세요.

- **themes/** - 관리 콘솔(Admin Console) 커스터마이징을 위한 디렉터리입니다. [테마 개발하기](https://www.keycloak.org/docs/latest/server_development/#_themes)를 참조하세요.
