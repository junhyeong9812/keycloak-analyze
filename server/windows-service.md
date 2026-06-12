---
source: https://www.keycloak.org/server/windows-service
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# Keycloak를 Windows 서비스로 실행하기
> 원문 제목(EN): Run Keycloak as a Windows Service
> 원문: https://www.keycloak.org/server/windows-service

Apache Commons Daemon을 사용하여 Keycloak를 Windows 서비스로 설치하고 실행하는 방법을 안내합니다.

이 가이드는 Apache Commons Daemon을 사용하여 Keycloak를 Windows 서비스로 설치하고 실행하는 방법을 설명합니다. 서비스는 `kc.bat`를 "exe" 모드로 실행하므로, `kc.bat start`를 수동으로 실행하는 것과 동일하게 동작합니다. 서비스는 "exe" 모드로 실행되며, Procrun이 `kc.bat start`를 외부 프로세스로 실행합니다. `KC_*`와 같은 환경 변수 및 `conf/keycloak.conf`가 모두 적용됩니다. `kc.bat` 스크립트가 증강(augmentation) 및 빌드 로직을 처리하므로, 서비스가 수동 시작과 정확히 동일하게 동작합니다.

## Apache Commons Daemon 설정

Keycloak를 Windows 서비스로 실행하려면 Apache Commons Daemon Procrun 바이너리(`prunsrv.exe`)가 필요합니다. 플랫폼에 맞는 버전을 다운로드하십시오: https://downloads.apache.org/commons/daemon/binaries/windows/

다운로드한 `prunsrv.exe`를 Keycloak의 `bin` 폴더에 복사합니다.

```bash
copy "path\to\prunsrv.exe" "%KEYCLOAK_HOME%\bin\prunsrv.exe"
```

64비트 시스템에는 amd64 바이너리를, 32비트 시스템에는 x86 바이너리를 사용하십시오.

## 선택 사항: 사전 빌드(Pre-build)

사전 빌드는 선택 사항입니다. 사전 빌드를 하지 않으면 Keycloak가 첫 번째 시작 시 자동으로 빌드하며, 이 경우 시작 시간이 더 오래 걸립니다.

```bash
bin/kc.bat build --db=postgres
```

## 서비스 설치

Keycloak에는 서비스 설치 및 제거를 간편하게 하는 `tools windows-service` 하위 명령이 포함되어 있습니다.

```bash
bin\kc.bat tools windows-service install --help
```

```bash
bin\kc.bat tools windows-service uninstall --help
```

### 예시

기본 서비스 설치 (기본적으로 로컬 시스템 계정으로 실행):

```bash
bin\kc.bat tools windows-service install --name keycloak
```

수동 시작 및 더 긴 중지 타임아웃(stop timeout) 설정:

```bash
bin\kc.bat tools windows-service install --startup=manual --stop-timeout=60
```

지연 자동 시작(delayed auto-start) 설정:

```bash
bin\kc.bat tools windows-service install --startup=delayed
```

사용자 지정 표시 이름 설정:

```bash
bin\kc.bat tools windows-service install --name=my-keycloak --display-name="My Keycloak Server"
```

`--depends-on`을 사용하면 Keycloak 시작 전에 필요한 Windows 서비스가 먼저 시작되도록 할 수 있습니다(예: 로컬 데이터베이스). Apache Commons Daemon은 기본적으로 `Tcpip`와 `Afd` 네트워크 종속성을 추가할 수 있습니다.

```bash
bin\kc.bat tools windows-service install --depends-on="postgresql-x64-15;Tcpip;Afd"
```

기본적으로 서비스는 로컬 시스템 계정으로 실행되므로 `--service-user`와 `--service-password`를 생략할 수 있습니다(권장). 특정 사용자 계정으로 실행하려면 해당 계정에 "서비스로 로그온(Log on as a service)" 권한이 있어야 합니다.

```bash
bin\kc.bat tools windows-service install --service-user="DOMAIN\Username" --service-password="password"
```

서비스 비밀번호는 환경 변수를 통해 안전하게 제공할 수 있으며, 이 방법이 권장됩니다:

```bash
set KC_SERVICE_PASSWORD=s3cret
bin\kc.bat tools windows-service install --service-user="DOMAIN\Username"
```

서비스 시작:

```bash
net start keycloak
```

서비스 중지:

```bash
net stop keycloak
```

서비스 제거:

```bash
bin\kc.bat tools windows-service uninstall --name keycloak
```

Windows 서비스 콘솔(`services.msc`)에서 상태를 확인하십시오.

## 로깅(Logging)

Keycloak를 서비스로 실행할 때는 파일 로깅을 활성화하는 것이 권장됩니다. [로깅 구성](https://www.keycloak.org/server/logging)을 참조하십시오.

서비스 래퍼(wrapper) 로그(예: `commons-daemon.YYYY-MM-DD.log`)는 서비스 생성 시 지정한 `log-path` 옵션 값을 따릅니다.

## 구성 변경(Configuration Changes)

런타임 구성을 변경하려면:

1. 서비스를 중지합니다: `net stop keycloak`
2. 환경 변수 또는 `conf/keycloak.conf`를 업데이트합니다.
3. 선택적으로 빌드를 다시 실행합니다: `bin\kc.bat build [new-options]`
4. 서비스를 시작합니다: `net start keycloak`

## 문제 해결(Troubleshooting)

### 액세스 거부(Access Denied) 오류

- 서비스가 로컬 시스템 계정(기본값)으로 실행 중인지 확인하거나, 지정된 계정에 "서비스로 로그온(Log on as a service)" 권한이 있는지 확인하십시오.

### 환경 변수로 정의한 옵션이 무시됨

Windows 서비스는 별도의 세션(일반적으로 LocalSystem 계정)에서 실행되며, 서비스를 생성한 사용자의 환경 변수를 상속하지 않습니다. 서비스에서 사용할 수 있도록 필요한 `KC_*` 환경 변수를 시스템 전체(system-wide) 환경 변수로 정의하십시오.

### 서비스 강제 종료

Apache Commons Daemon 래퍼가 응답하지 않게 된 경우:

```bash
taskkill /f /im prunsrv.exe
```

주의: 이 명령은 해당 호스트에서 Procrun이 관리하는 모든 서비스에 영향을 미칩니다.

## 내부 동작: Apache Commons Daemon 구성

서비스를 생성할 때 다음과 같은 Apache Commons Daemon Procrun 설정이 적용됩니다:

- StartMode: `exe` (`kc.bat`를 외부 프로세스로 실행)
- StartImage: `<KEYCLOAK_HOME>\bin\kc.bat`
- StartParams: `start`
- StopMode: `exe`
- StopImage: `<KEYCLOAK_HOME>\bin\kc.bat`
- StopParams: `stop`
- StopTimeout: 구성 가능 (기본값: 30초)

서비스 구성은 다음 Windows 레지스트리 경로에 저장됩니다:

```
HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Apache Software Foundation\ProcRun 2.0\<ServiceName>
```
