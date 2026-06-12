---
source: https://www.keycloak.org/observability/health
keycloak_version: 26.6.2
translated: 2026-06-03
category: observability
---

# 헬스 체크로 인스턴스 상태 추적하기
> 원문 제목(EN): Tracking instance status with health checks
> 원문: https://www.keycloak.org/observability/health

헬스 REST 엔드포인트를 호출하여 인스턴스가 시작을 완료하고 요청을 처리할 준비가 되었는지 확인합니다.

Keycloak은 헬스 체크(health check)를 기본으로 지원합니다. 이 가이드는 Keycloak 헬스 체크를 활성화하고 사용하는 방법을 설명합니다.
Keycloak 헬스 체크는 기본적으로 관리 포트(management port) `9000`에 노출됩니다. 자세한 내용은 [관리 인터페이스 구성(Configuring the Management Interface)](https://www.keycloak.org/server/management-interface)을 참조하세요.

`http-management-health-enabled` 옵션이 `false`이면 헬스 엔드포인트는 관리 포트에 노출되지 않고 기본 HTTP(S) 포트에 그대로 남습니다.
이 옵션이 `false`인 경우 프록시에서 `/health`로 유입되는 원치 않는 외부 트래픽을 차단해야 합니다.

## Keycloak 헬스 체크 엔드포인트

Keycloak은 4개의 헬스 엔드포인트를 노출합니다:

- `/health/started` - 라이브니스 프로브(liveness probe)가 인계받기 전 Keycloak의 초기 시작 시 사용되는 스타트업 프로브(startup probe)입니다.
- `/health/live` - Keycloak이 실행 중인지 확인합니다. 이 프로브가 실패하면 애플리케이션을 폐기(종료, 셧다운)하고 다시 시작해야 합니다.
- `/health/ready` - Keycloak이 요청을 처리할 준비가 되었는지 확인합니다. 레디니스 프로브(readiness probe)가 성공한 후에만 새로 시작된 인스턴스로 직접 트래픽을 보내야 합니다. 이 프로세스가 실패하면 애플리케이션은 새로운 요청을 일시적으로 처리할 수 없으므로 트래픽을 다른 곳으로 전환해야 합니다.
- `/health` - 애플리케이션의 모든 헬스 체크 프로세스를 집계합니다.

이 엔드포인트들은 성공 시 HTTP 상태 코드 `200 OK`를, 실패 시 `503 Service Unavailable`를 반환하며, 아래와 같은 JSON 객체를 응답합니다:

체크별 추가 정보가 없는 엔드포인트의 성공 응답:
```json
{
    "status": "UP",
    "checks": []
}
```

체크별 추가 정보가 있는 엔드포인트의 성공 응답:
```json
{
    "status": "UP",
    "checks": [
        {
            "name": "Keycloak Initialized",
            "status": "UP"
        },
        {
            "name": "Graceful Shutdown",
            "status": "UP"
        },
        {
            "name": "Keycloak cluster health check",
            "status": "UP"
        },
        {
            "name": "Keycloak database connections async health check",
            "status": "UP"
        }
    ]
}
```

더 자세한 설명은 [와이어 포맷(wire format)](https://github.com/microprofile/microprofile-health/blob/main/spec/src/main/asciidoc/protocol-wireformat.asciidoc)을 참조하세요.

## 헬스 체크 활성화

빌드 타임(build time) 옵션 `health-enabled`를 사용하여 헬스 체크를 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] build --health-enabled=true
```

헬스 엔드포인트가 활성화되면, 기본적으로 비동기 서버 부트스트랩(async server bootstrap)도 함께 활성화됩니다. 이로 인해 부트스트랩이 진행되는 동안 HTTP 포트가 열려 있게 됩니다. 자세한 내용은 [프로덕션을 위한 Keycloak 구성(Configuring Keycloak for production)](https://www.keycloak.org/server/configuration-production#server-bootstrap-behavior)을 참조하세요.

## 헬스 체크 사용

Keycloak 컨테이너 이미지에서 `curl` 및 기타 패키지를 제거하는 보안 조치로 인해, 컨테이너 내부에서 HTTPS 엔드포인트를 대상으로 체크를 실행할 수 없습니다.

Keycloak을 컨테이너에서 사용하지 않거나, 컨테이너 외부에서 헬스 체크를 실행하는 경우에는 어떤 도구를 사용해도 헬스 체크 엔드포인트에 접근할 수 있습니다.

### curl

간단한 HTTP HEAD 요청을 사용하여 Keycloak의 `live` 또는 `ready` 상태를 확인할 수 있습니다. `curl`은 이 용도에 적합한 HTTP 클라이언트입니다.

Keycloak이 컨테이너에 배포된 경우, 앞서 언급한 보안 조치로 인해 커스텀 이미지를 사용하거나 컨테이너 외부에서 다음 명령을 실행해야 합니다. 예를 들어:

```bash
curl --head -fsS http://localhost:9000/health/ready
```

명령이 상태 코드 0으로 반환되면, 호출한 엔드포인트에 따라 Keycloak이 `live` 또는 `ready` 상태입니다. 그렇지 않으면 문제가 있는 것입니다.

### Kubernetes

Kubernetes가 헬스 엔드포인트를 외부에서 모니터링할 수 있도록 [HTTP 프로브(HTTP Probe)](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#http-probes)를 정의하세요. 라이브니스 커맨드(liveness command)는 사용하지 마세요.

> **참고(NOTE):** `https-client-auth`를 `required`로 설정하여 mTLS를 구성하는 경우, 이 구성은 관리 인터페이스에도 상속됩니다. 헬스 엔드포인트에 HTTP를 사용하도록 별도로 구성하지 않은 경우, 프로브 요청에 유효한 클라이언트 인증서가 필요하지 않도록 `https-management-client-auth`를 `request` 또는 `none`으로 설정하는 것이 좋습니다.

### HEALTHCHECK

Containerfile의 `HEALTHCHECK` 명령어는 컨테이너가 실행되는 동안 주기적으로 컨테이너 내부에서 실행될 명령을 정의합니다. Keycloak 컨테이너에는 CLI HTTP 클라이언트가 설치되어 있지 않지만, TCP 소켓으로의 리다이렉트에 대한 BASH 지원을 활용하여 헬스 체크 엔드포인트로 간단한 HTTP 요청을 만들 수 있습니다:

```bash
{ printf 'HEAD /health/ready HTTP/1.0\r\n\r\n' >&0; grep 'HTTP/1.0 200'; } 0<>/dev/tcp/localhost/9000
```

위의 코드는 `http-relative-path`(`http-management-relative-path`) 및 `http-management-port`와 같은 Keycloak 옵션 값에 의존합니다. 이 값들이 변경된 경우 코드도 그에 맞게 수정해야 합니다.

> **참고(NOTE):** 위에 표시된 `HEALTHCHECK`는 ready 엔드포인트를 기반으로 합니다. 이는 정보 제공 목적이나 컨테이너가 요청을 받을 수 있는지 확인하는 데 적합합니다. 컨테이너를 재시작해야 하는지 여부를 결정하는 데는 사용해서는 안 됩니다.

[TLS 구성(Configuring TLS)](https://www.keycloak.org/server/enabletls)에 표시된 대로 TLS를 활성화하면, 관리 인터페이스도 TLS를 사용합니다. 관리 인터페이스 엔드포인트의 사용 방법에 따라, 다음 경우에는 일반 HTTP 헬스 체크를 유지할 수 있습니다:

- `http-management-scheme`을 `http`로 설정하여 관리 인터페이스가 HTTPS가 아닌 HTTP를 사용하는 경우.
- 또는 `http-management-health-enabled`를 `false`로 설정하여 메인 인터페이스에 헬스 체크를 활성화하고, `http-enabled`를 `true`로 설정하여 HTTP로 접근 가능한 경우. 이 시나리오에서는 프록시가 HTTP 포트(기본값 8080)나 헬스 엔드포인트(기본값 /health)로의 외부 트래픽을 허용해서는 안 됩니다.

## 사용 가능한 체크(Available Checks)

아래 표는 사용 가능한 체크 목록을 보여줍니다.

| 체크(Check) | 설명(Description) | 메트릭 필요 여부(Requires Metrics) |
|---|---|---|
| Database | 데이터베이스 연결 풀의 상태를 반환합니다. | Yes |
| Cluster | 클러스터의 상태(네트워크 파티션)를 반환합니다. | No |
| Graceful shutdown | 사전 종료(pre-shutdown) 단계가 시작되면 "DOWN"을 반환하기 시작합니다. | No |
| Keycloak Initialized | 서버 초기화 상태를 반환합니다. | No |

일부 체크의 경우, **메트릭 필요 여부(Requires Metrics)** 열에 표시된 대로 메트릭(metrics)도 활성화해야 합니다. 메트릭을 활성화하려면 다음과 같이 `metrics-enabled` 옵션을 사용하세요:

```bash
bin/kc.[sh|bat] build --health-enabled=true --metrics-enabled=true
```

클러스터 헬스 체크는 캐시 전송 스택(cache transport stacks) `jdbc-ping` 또는 `jdbc-ping-udp`가 사용되는 클러스터 구성에서만 사용 가능합니다.

## 관련 옵션(Relevant options)

| | 타입(Type) 또는 값(Values) | 기본값(Default) |
|---|---|---|
| **`health-enabled`** *(빌드 옵션)*<br><br>서버가 헬스 체크 엔드포인트를 노출해야 하는지 여부입니다.<br><br>활성화되면 `/health`, `/health/ready`, `/health/live` 엔드포인트에서 헬스 체크를 사용할 수 있습니다.<br><br>**CLI:** `--health-enabled`<br>**Env:** `KC_HEALTH_ENABLED` | `true`, `false` | `false` |
