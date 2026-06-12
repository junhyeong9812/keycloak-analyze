---
source: https://www.keycloak.org/server/logging
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 로깅 설정
> 원문 제목(EN): Configuring logging
> 원문: https://www.keycloak.org/server/logging

로깅(logging)은 Keycloak을 이해하고 운영하는 데 핵심적인 메커니즘입니다.
Keycloak의 상태 모니터링, 문제 디버깅, 그리고 중요한 이벤트에 대한 감사 추적을 유지하는 데 도움을 줍니다.

루트(root) 로그 레벨 또는 `org.hibernate`, `org.keycloak`과 같이 더 구체적인 카테고리에 대해 로깅을 설정할 수 있습니다.
또한 각 로그 핸들러(log handler)별로 로그 레벨을 개별 조정하는 것도 가능합니다.

Keycloak에서 로깅은 단순히 로그 레벨을 설정하는 것을 넘어서, 서로 다른 핸들러로 출력을 분배하거나, 성능을 위한 비동기(asynchronous) 로깅을 사용하거나, HTTP 액세스 로그를 캡처하는 등의 다양한 기능을 제공합니다.
이러한 기능들을 통해 운영 요구 사항에 맞게 로깅을 조정하고, 관찰 가능성(observability) 플랫폼과 통합할 수 있습니다.

Keycloak은 내부적으로 JBoss Logging 프레임워크를 사용합니다.

## 사용 가능한 로그 핸들러

| **Console** | **File** | **Syslog** |
|---|---|---|
| 표준 출력으로 로그를 남깁니다 | 디스크에 로그를 저장합니다 | Syslog 서버로 로그를 전송합니다 |

로그 핸들러를 활성화하려면 다음 명령을 입력하세요:

```bash
bin/kc.[sh|bat] start --log="<handler1>,<handler2>"
```

특정 로그 핸들러 설정 방법에 대한 자세한 내용은 다음을 참조하세요:

- [Console 로깅](https://www.keycloak.org/server/logging/console)
- [File 로깅](https://www.keycloak.org/server/logging/file)
- [Syslog 로깅](https://www.keycloak.org/server/logging/syslog)

## 로그 레벨

다음 표는 사용 가능한 로그 레벨을 정의합니다.

| 레벨 | 설명 |
|---|---|
| FATAL | 어떠한 요청도 처리할 수 없는 심각한 장애 |
| ERROR | 요청 처리 불가로 이어지는 중요한 오류 또는 문제 |
| WARN | 즉각적인 수정이 필요하지 않을 수도 있는 비심각성 오류 또는 문제 |
| INFO | Keycloak 라이프사이클 이벤트 또는 중요한 정보. 발생 빈도가 낮음 |
| DEBUG | 데이터베이스 로그 등 디버깅 목적의 더 상세한 정보. 발생 빈도가 높음 |
| TRACE | 가장 상세한 디버깅 정보. 발생 빈도가 매우 높음 |
| ALL | 모든 로그 메시지에 대한 특별 레벨 |
| OFF | 로깅을 완전히 끄는 특별 레벨 (권장하지 않음) |

### 루트 로그 레벨 설정

더 구체적인 카테고리 로거에 대한 로그 레벨 설정이 없는 경우, 상위(enclosing) 카테고리가 대신 사용됩니다. 상위 카테고리도 없다면, 루트 로거의 레벨이 사용됩니다.

루트 로그 레벨을 설정하려면 다음 명령을 입력하세요:

```bash
bin/kc.[sh|bat] start --log-level=<root-level>
```

이 명령에 대한 지침:

- `<root-level>` 자리에는 위 표에 정의된 레벨 중 하나를 입력하세요.
- 로그 레벨은 대소문자를 구분하지 않습니다. 예를 들어 `DEBUG` 또는 `debug` 모두 사용할 수 있습니다.
- 실수로 로그 레벨을 두 번 설정한 경우, 목록에서 마지막에 나오는 값이 로그 레벨이 됩니다. 예를 들어, `--log-level="info,...,DEBUG,..."` 구문을 포함하면 루트 로거는 `DEBUG`가 됩니다.

### 카테고리별 로그 레벨 설정

Keycloak의 특정 영역에 대해 서로 다른 로그 레벨을 설정할 수 있습니다. 다음 명령을 사용하여 다른 로그 레벨을 적용하고 싶은 카테고리 목록을 쉼표로 구분하여 입력하세요:

```bash
bin/kc.[sh|bat] start --log-level="<root-level>,<org.category1>:<org.category1-level>"
```

특정 카테고리에 적용된 설정은, 더 구체적인 하위 카테고리를 별도로 지정하지 않는 한, 해당 카테고리의 모든 하위 카테고리에도 적용됩니다.

예시:

```bash
bin/kc.[sh|bat] start --log-level="INFO,org.hibernate:debug,org.hibernate.hql.internal.ast:info"
```

이 예시는 다음 로그 레벨을 설정합니다:

- 모든 로거에 대한 루트 로그 레벨이 INFO로 설정됩니다.
- hibernate 로그 레벨은 일반적으로 debug로 설정됩니다.
- SQL 추상 구문 트리(abstract syntax tree)가 장황한 로그 출력을 생성하지 않도록, 특정 하위 카테고리 `org.hibernate.hql.internal.ast`를 info로 설정합니다. 결과적으로 SQL 추상 구문 트리는 `debug` 레벨 대신 생략됩니다.

### 개별 옵션으로 레벨 설정

카테고리별 로그 레벨을 설정할 때, `log-level` 옵션 대신 `log-level-<category>` 형태의 개별 옵션으로도 로그 레벨을 설정할 수 있습니다.
이 방법은 이전에 설정된 `log-level` 옵션을 덮어쓰지 않으면서 선택한 카테고리의 로그 레벨을 설정하고 싶을 때 유용합니다.

예시: 서버를 다음과 같이 시작하는 경우:

```bash
bin/kc.[sh|bat] start --log-level="INFO,org.hibernate:debug"
```

그런 다음 환경 변수 `KC_LOG_LEVEL_ORG_KEYCLOAK=trace`를 설정하여 `org.keycloak` 카테고리의 로그 레벨을 변경할 수 있습니다.

`log-level-<category>` 옵션은 `log-level`보다 우선순위가 높습니다. 이를 통해 `log-level` 옵션에서 설정된 값을 재정의할 수 있습니다.
예를 들어 위 CLI 예시에서 `KC_LOG_LEVEL_ORG_HIBERNATE=trace`를 설정하면, `org.hibernate` 카테고리는 `debug` 대신 `trace` 레벨을 사용합니다.

환경 변수를 사용할 때는 카테고리 이름을 대문자로 변환하고 점(`.`)을 밑줄(`_`)로 교체해야 한다는 점을 유의하세요.
다른 설정 소스를 사용할 때는 카테고리 이름을 그대로 입력해야 합니다. 예를 들어:

```bash
bin/kc.[sh|bat] start --log-level="INFO,org.hibernate:debug" --log-level-org.keycloak=trace
```

### 각 핸들러별 로그 레벨 지정

`log-level` 속성은 전역 루트 로그 레벨과 선택된 카테고리의 레벨을 지정합니다.
그러나 현대 애플리케이션 요구 사항을 충족하기 위해서는 로그 레벨에 대한 더 세밀한 접근 방식이 필요합니다.

특정 핸들러의 로그 레벨을 설정하기 위해, `log-<handler>-level` 형식의 속성(여기서 `<handler>`는 사용 가능한 로그 핸들러)이 도입되었습니다.

로그 레벨 설정 속성의 형태는 다음과 같습니다:

- `log-console-level` - Console 로그 핸들러
- `log-file-level` - File 로그 핸들러
- `log-syslog-level` - Syslog 로그 핸들러

> **참고(NOTE):** `log-<handler>-level` 속성은 해당 로그 핸들러가 활성화된 경우에만 사용 가능합니다.
> 자세한 내용은 아래 로그 핸들러 설정을 참조하세요.

[로그 레벨](#로그-레벨) 섹션에 명시된 로그 레벨만 허용되며, **반드시 소문자여야 합니다**.
현재 로그 핸들러에 대한 특정 카테고리 지정은 지원되지 않습니다.

#### 일반 원칙

각 핸들러에 로그 레벨을 설정하더라도 `log-level` 속성에 지정된 루트 레벨을 **재정의하지 않는다**는 점을 이해해야 합니다.
로그 핸들러는 전체 로깅 시스템의 최대 상세도(verbosity)를 나타내는 루트 로그 레벨을 따릅니다.
즉, 개별 로그 핸들러는 루트 로거보다 덜 상세하게 설정할 수 있지만, 더 상세하게는 설정할 수 없습니다.

구체적으로, 핸들러에 특정 로그 레벨을 정의했다고 해서 해당 로그 레벨의 레코드가 출력에 반드시 나타나는 것은 아닙니다.
이 경우 루트 `log-level`도 함께 고려해야 합니다.
로그 핸들러 레벨은 루트 로그 레벨에 대한 **제한(restriction)**을 제공하며, 로그 핸들러의 기본 로그 레벨은 `all`로, 별도의 제한이 없습니다.

#### 예시

예시: 파일 핸들러에는 `debug`, 콘솔 핸들러에는 `info`:

```bash
bin/kc.[sh|bat] start --log=console,file --log-level=debug --log-console-level=info
```

루트 로그 레벨이 `debug`로 설정되어 있으므로 모든 로그 핸들러가 이 값을 상속합니다. 파일 로그 핸들러도 마찬가지입니다.
콘솔에서 `debug` 레코드를 숨기려면, 콘솔 핸들러의 최소(최소 심각도) 레벨을 `info`로 설정해야 합니다.

예시: 모든 핸들러에는 `warn`, 파일 핸들러에만 `debug`:

```bash
bin/kc.[sh|bat] start --log=console,file,syslog --log-level=debug --log-console-level=warn --log-syslog-level=warn
```

루트 레벨은 가장 상세한 필요 레벨(이 경우 `debug`)로 설정해야 하고, 다른 로그 핸들러는 그에 맞게 조정해야 합니다.

예시: 모든 핸들러에는 `info`, Syslog 핸들러에는 `debug`+`org.keycloak.events:trace`:

```bash
bin/kc.[sh|bat] start --log=console,file,syslog --log-level=debug,org.keycloak.events:trace, --log-syslog-level=trace --log-console-level=info --log-file-level=info
```

`org.keycloak.events:trace`를 확인하려면, Syslog 핸들러에 대해 `trace` 레벨을 설정해야 합니다.

## 로그 메시지에 컨텍스트 추가

각 로그 라인에 현재 요청을 실행 중인 렐름(realm)과 클라이언트 등 추가 컨텍스트 정보를 포함할 수 있습니다.

`log-mdc-enabled` 옵션을 사용하여 활성화하세요.

설정 예시:

```bash
bin/kc.[sh|bat] start --log-mdc-enabled=true
```

출력 예시:

```
2025-06-20 14:13:01,772 {kc.clientId=security-admin-console, kc.realmName=master} INFO ...
```

`log-mdc-keys` 설정 옵션을 사용하여 추가할 키를 지정하세요.

## 로그 핸들러에서 다른 JSON 형식 사용

모든 로그 핸들러는 JSON 형식의 구조화된(structured) 로그 출력을 지원합니다.
`log-<handler>-output=json` 형식의 속성(여기서 `<handler>`는 로그 핸들러)으로 활성화할 수 있습니다.

생성되는 JSON의 형식이 다른 것이 필요하다면, 다음 JSON 출력 형식을 활용할 수 있습니다:

- `default` (기본값)
- `ecs`

`ecs` 값은 [ECS](https://www.elastic.co/guide/en/ecs-logging/overview/current/intro.html)(Elastic Common Schema)를 가리킵니다.

ECS는 Elastic 솔루션과 함께 사용할 공통 필드 집합을 정의하는 오픈소스 커뮤니티 기반 명세입니다.
ECS 명세는 단일 표준을 만들기 위해 OpenTelemetry가 관리하는 [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/)와 통합되고 있습니다.

JSON 출력 형식을 변경하기 위해 `log-<handler>-json-format` 형식의 속성(여기서 `<handler>`는 로그 핸들러)이 도입되었습니다:

- `log-console-json-format` - Console 로그 핸들러
- `log-file-json-format` - File 로그 핸들러
- `log-syslog-json-format` - Syslog 로그 핸들러

### 서비스 필드 사용자 정의

JSON 로그 출력을 사용할 때, Keycloak은 로그 항목에 `service.name` 및 경우에 따라 `service.environment` 필드를 포함합니다.
기본적으로 `service.name`은 `keycloak`으로 설정되며, `service.environment`는 기본 JSON 형식에서 설정되지 않습니다.
ECS 형식의 경우, `service.environment`는 Quarkus 프로파일(예: `prod`)로 설정됩니다.

다음 옵션을 사용하여 모든 로그 핸들러에서 이 필드들을 사용자 정의할 수 있습니다:

- `log-service-name` - `service.name` 필드를 설정합니다 (기본값: `keycloak`)
- `log-service-environment` - `service.environment` 필드를 설정합니다

이 옵션들은 JSON 출력이 활성화된 모든 로그 핸들러(`console`, `file`, `syslog`)에 적용됩니다.

예시:

```bash
bin/kc.[sh|bat] start --log-console-output=json --log-service-name=my-keycloak --log-service-environment=production
```

### 예시

콘솔 로그 핸들러에 **ECS**(Elastic Common Schema) 형식의 JSON 로그를 적용하려면 다음 명령을 입력하세요:

```bash
bin/kc.[sh|bat] start --log-console-output=json --log-console-json-format=ecs
```

예시 로그 메시지:

```json
{"@timestamp":"2025-02-03T14:53:22.539484211+01:00","event.sequence":9608,"log.logger":"io.quarkus","log.level":"INFO","message":"Keycloak 999.0.0-SNAPSHOT on JVM (powered by Quarkus 3.17.8) started in 4.615s. Listening on: http://0.0.0.0:8080","process.thread.name":"main","process.thread.id":1,"mdc":{},"ndc":"","host.hostname":"host-name","process.name":"/usr/lib/jvm/jdk-21.0.3+9/bin/java","process.pid":77561,"data_stream.type":"logs","ecs.version":"1.12.2","service.environment":"prod","service.name":"Keycloak","service.version":"999.0.0-SNAPSHOT"}
```

## 비동기 로깅

Keycloak은 **높은 처리량(high throughput)**과 **낮은 지연 시간(low latency)**이 필요한 배포 환경에 유용할 수 있는 비동기 로깅(asynchronous logging)을 지원합니다.
비동기 로깅은 별도의 스레드를 사용하여 모든 로그 레코드 처리를 담당합니다.
로깅 핸들러는 동기 로깅과 정확히 동일한 방식으로 호출되지만, 별도의 스레드에서 처리됩니다.
모든 Keycloak 로그 핸들러에 대해 비동기 로깅을 활성화할 수 있습니다.
비동기 로깅이 활성화된 각 로그 핸들러에 대해 전용 스레드가 생성됩니다.

비동기 로깅의 기반 메커니즘은 로그 레코드 처리를 위한 큐(queue)를 사용합니다.
모든 새 로그 레코드는 큐에 추가된 후 비동기 로깅이 활성화된 특정 로그 핸들러로 전달됩니다.
각 로그 핸들러는 별도의 큐를 가집니다.

큐가 이미 가득 찬 경우, 메인 스레드를 블록하고 큐에 여유 공간이 생길 때까지 대기합니다.

### 비동기 로깅을 사용해야 하는 경우

- 들어오는 요청에 대해 **더 낮은 지연 시간**이 필요한 경우
- **더 높은 처리량**이 필요한 경우
- **소규모 워커 스레드 풀**을 사용하며 로깅을 별도 스레드로 오프로드하려는 경우
- **I/O 집약적인 로그 핸들러**의 영향을 줄이고 싶은 경우
- **원격 목적지**(예: 네트워크 syslog 서버)에 로그를 기록하며 워커 스레드 블로킹을 방지하려는 경우

> **경고(WARNING):** 비동기 로깅을 활성화하면 추가적인 별도 스레드와 내부 큐로 인해 **추가적인 메모리 오버헤드**가 발생할 수 있습니다.
> 이 경우 리소스가 제한된 환경에서는 사용하지 않는 것이 권장됩니다.
> 또한, 예기치 않은 서버 종료 시 **로그 레코드 손실**의 위험이 있습니다.

### 비동기 로깅 활성화

`log-async` 속성을 사용하여 모든 로그 핸들러에 대해 비동기 로깅을 전역으로 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] start --log-async=true
```

또는 `log-<handler>-async` 형식의 속성(여기서 `<handler>`는 로그 핸들러)을 사용하여 특정 핸들러에 대해서만 비동기 로깅을 활성화할 수 있습니다.
특정 핸들러에 대한 속성이 설정되지 않은 경우, 상위 `log-async` 속성의 값이 사용됩니다.

다음과 같이 사용할 수 있습니다:

```bash
bin/kc.[sh|bat] start --log-console-async=true --log-file-async=true --log-syslog-async=true
```

- `log-console-async` - Console 로그 핸들러
- `log-file-async` - File 로그 핸들러
- `log-syslog-async` - Syslog 로그 핸들러

### 큐 길이 변경

비동기 로깅에 사용되는 큐의 크기를 변경할 수 있습니다.
기본 크기는 큐에 **512**개의 로그 레코드입니다.

큐 길이를 다음과 같이 변경할 수 있습니다:

```bash
bin/kc.[sh|bat] start --log-console-async-queue-length=512 --log-file-async-queue-length=512 --log-syslog-async-queue-length=512
```

이 속성들은 해당 특정 로그 핸들러에 대해 비동기 로깅이 활성화된 경우에만 사용 가능합니다.

## HTTP 액세스 로깅

Keycloak은 들어오는 HTTP 요청의 세부 정보를 기록하는 HTTP 액세스 로깅(HTTP Access Logging)을 지원합니다.
액세스 로그는 디버깅 및 트래픽 분석에 자주 사용되지만, 보안 감사 및 컴플라이언스 모니터링에도 중요합니다. 관리자가 접근 패턴을 추적하고, 의심스러운 활동을 식별하며, 감사 추적을 유지하는 데 도움을 줍니다.

이 로그는 `INFO` 레벨로 작성됩니다. 따라서 로깅 설정에 이 레벨이 포함되어 있는지 확인해야 합니다 — 전역적으로(예: `log-level=info`) 또는 액세스 로그 카테고리별로(예: `log-level=org.keycloak.http.access-log:info`).
HTTP 액세스 로그가 활성화되면, `INFO` 레벨이 Keycloak의 기본 로그 레벨이므로 기본적으로 표시됩니다.

### 활성화 방법

`http-access-log-enabled` 속성을 사용하여 HTTP 액세스 로깅을 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] start --http-access-log-enabled=true
```

### 로그 형식/패턴 변경

`http-access-log-pattern` 속성을 사용하여 액세스 로그 레코드의 형식/패턴을 변경할 수 있습니다:

```bash
bin/kc.[sh|bat] start --http-access-log-pattern=combined
```

사전 정의된 이름 패턴:

- `common` (기본값) - 요청에 대한 기본 정보를 출력합니다
- `combined` - 요청에 대한 기본 정보 + 리퍼러(referer) 및 사용자 에이전트(user agent) 정보를 출력합니다
- `long` - 모든 헤더를 포함한 요청에 대한 종합적인 정보를 출력합니다

또한 필요한 데이터를 로깅하기 위한 자체 패턴을 지정할 수도 있습니다. 예를 들어:

```bash
bin/kc.[sh|bat] start --http-access-log-pattern='%A %{METHOD} %{REQUEST_URL} %{i,User-Agent}'
```

> **경고(WARNING):** HTTP 액세스 로그는 `Authorization`, `Cookie` 또는 외부 API 키 참조와 같은 민감한 HTTP 헤더를 포함할 수 있습니다.
> `Authorization` 헤더와 선택된 민감한 쿠키는 HTTP 액세스 로그에서 자동으로 마스킹됩니다. 그러나 마스킹되는 항목 목록이 완전하지 않을 수 있습니다. `long` 패턴을 사용하거나 커스텀 형식으로 헤더를 출력할 때는 주의하세요 — 개발 목적으로만 사용해야 합니다. 마스킹 항목 목록을 확장하려면 아래를 참조하세요.

사용 가능한 변수의 전체 목록은 [Quarkus 문서](https://quarkus.io/guides/http-reference#configuring-http-access-logs)를 참조하세요.

### 특정 HTTP 헤더 및 쿠키 마스킹

선택된 민감한 HTTP 헤더와 쿠키는 HTTP 액세스 로그에서 자동으로 마스킹됩니다.

마스킹되는 민감한 HTTP 헤더:

- `Authorization`

마스킹되는 민감한 Keycloak 쿠키:

- `AUTH_SESSION_ID`
- `KC_AUTH_SESSION_HASH`
- `KEYCLOAK_IDENTITY`
- `KEYCLOAK_SESSION`
- `AUTH_SESSION_ID_LEGACY`
- `KEYCLOAK_IDENTITY_LEGACY`
- `KEYCLOAK_SESSION_LEGACY`

마스킹 항목 목록을 확장하려면(예: 커스텀 확장에서 사용하는 헤더 및 쿠키 수용), `http-access-log-masked-headers`와 `http-access-log-masked-cookies` 옵션을 설정하세요.

```bash
bin/kc.[sh|bat] start --http-access-log-enabled=true --http-access-log-masked-headers=X-Custom,Y-Api-Token --http-access-log-masked-cookies=MY_COOKIE,MY_SECOND_COOKIE
```

### 특정 URL 경로 제외

특정 URL 경로를 HTTP 액세스 로깅에서 제외하여 기록되지 않도록 할 수 있습니다.

정규식(regular expression)을 사용하여 제외할 수 있습니다. 예를 들어:

```bash
bin/kc.[sh|bat] start --http-access-log-exclude='/realms/my-internal-realm/.*'
```

이 경우, `/realms/my-internal-realm/` 및 이후 경로에 대한 모든 호출은 HTTP 액세스 로그에서 제외됩니다.

### 전용 파일에 로테이션과 함께 로그 기록

HTTP 액세스 로그를 일반 서버 로그에 보관하는 대신 전용 로그 파일에 기록할 수 있습니다.
이를 통해 HTTP 액세스 로그를 서버 로그와 분리하고 감사 추적을 유지할 수 있습니다.
파일 로깅이 활성화되면, HTTP 액세스 로그는 콘솔에 기록되지 않습니다.

#### 파일 로깅 활성화

다음과 같이 파일 로깅을 활성화할 수 있습니다:

```bash
bin/kc.[sh|bat] start --http-access-log-enabled=true --http-access-log-file-enabled=true
```

이렇게 하면 배포 디렉토리의 `/data/log` 폴더에 `keycloak-http-access.log`라는 파일이 자동으로 생성됩니다.

#### 파일 이름 및 확장자 변경

`http-access-log-file-name` 속성을 사용하여 로그 파일의 이름을 변경할 수 있습니다.
파일 확장자(기본값은 `.log`)를 변경하려면 `http-access-log-file-suffix` 속성을 사용하세요.

예를 들어, HTTP 액세스 로그를 `my-http-logs.txt` 파일에 기록하려면:

```bash
bin/kc.[sh|bat] start --http-access-log-enabled=true --http-access-log-file-enabled=true --http-access-log-file-name=my-http-logs --http-access-log-file-suffix=txt
```

#### 파일 로테이션

기본적으로 HTTP 액세스 로그 파일은 매일 로테이션됩니다.

일별 로테이션이 발생하면, 전날 로그 파일 이름에 날짜 기반 접미사 `.{yyyy-MM-dd}`가 추가되어 날짜별로 액세스 로그가 분리됩니다(예: `keycloak-http-access.2052-02-29.log`).

로테이션을 비활성화하려면 다음 설정을 사용하세요:

```bash
bin/kc.[sh|bat] start --http-access-log-enabled=true --http-access-log-file-enabled=true --http-access-log-file-rotate=false
```

## 텔레메트리 로그 내보내기 (OpenTelemetry)

배포 환경에서 중앙 집중식 로그 관리를 위해 OpenTelemetry 로그를 OpenTelemetry 수집기(collector)로 내보낼 수 있습니다.

자세한 내용은 [OpenTelemetry를 통한 관찰 가능성 스택 중앙화](https://www.keycloak.org/observability/telemetry) 가이드를 참조하세요.

## 관련 옵션

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`log`**<br>쉼표로 구분된 목록으로 하나 이상의 로그 핸들러를 활성화합니다.<br>**CLI:** `--log`<br>**Env:** `KC_LOG` | `console`, `file`, `syslog` | `console` |
| **`log-async`**<br>모든 핸들러에 비동기로 로그를 기록할지 여부를 나타냅니다.<br>**CLI:** `--log-async`<br>**Env:** `KC_LOG_ASYNC` | `true`, `false` | `false` |
| **`log-level`**<br>루트 카테고리의 로그 레벨 또는 개별 카테고리와 해당 레벨의 쉼표 구분 목록입니다. 루트 카테고리의 경우 카테고리를 지정할 필요가 없습니다.<br>**CLI:** `--log-level`<br>**Env:** `KC_LOG_LEVEL` | *List* | `info` |
| **`log-level-<category>`**<br>카테고리의 로그 레벨입니다. `log-level` 옵션보다 우선합니다.<br>**CLI:** `--log-level-<category>`<br>**Env:** `KC_LOG_LEVEL_<CATEGORY>` | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` | |
| **`log-service-environment`**<br>모든 로그 핸들러에 대한 JSON 로그 항목의 `service.environment` 필드를 설정합니다. ECS 형식에서는 설정되지 않은 경우 Quarkus 프로파일로 기본 설정됩니다.<br>**CLI:** `--log-service-environment`<br>**Env:** `KC_LOG_SERVICE_ENVIRONMENT` | *String* | |
| **`log-service-name`**<br>모든 로그 핸들러에 대한 JSON 로그 항목의 `service.name` 필드를 설정합니다.<br>**CLI:** `--log-service-name`<br>**Env:** `KC_LOG_SERVICE_NAME` | *String* | `keycloak` |

### Console

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`log-console-async`**<br>콘솔에 비동기로 로그를 기록할지 여부를 나타냅니다. 설정하지 않으면 상위 속성 `log-async`의 값이 사용됩니다. Console 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-console-async`<br>**Env:** `KC_LOG_CONSOLE_ASYNC` | `true`, `false` | `false` |
| **`log-console-async-queue-length`**<br>콘솔 로깅 시 플러시 전 큐 길이입니다. Console 로그 핸들러가 활성화되고 비동기 로깅이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-console-async-queue-length`<br>**Env:** `KC_LOG_CONSOLE_ASYNC_QUEUE_LENGTH` | *Integer* | `512` |
| **`log-console-color`**<br>콘솔 로깅 시 색상을 활성화 또는 비활성화합니다. 설정되지 않으면 터미널이 색상을 지원하는지 자동으로 감지합니다. Console 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-console-color`<br>**Env:** `KC_LOG_CONSOLE_COLOR` | `true`, `false` | |
| **`log-console-format`**<br>비구조화 콘솔 로그 항목의 형식입니다. 형식에 공백이 포함된 경우 `"<format>"`으로 값을 이스케이프 처리하세요. Console 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-console-format`<br>**Env:** `KC_LOG_CONSOLE_FORMAT` | *String* | `%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n` |
| **`log-console-include-mdc`**<br>콘솔 로그에 MDC 정보를 포함합니다. `log-console-format` 옵션이 지정된 경우 이 옵션은 효과가 없습니다. Console 로그 핸들러와 MDC 로깅이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-console-include-mdc`<br>**Env:** `KC_LOG_CONSOLE_INCLUDE_MDC` | `true`, `false` | `true` |
| **`log-console-include-trace`**<br>콘솔 로그에 트레이싱(tracing) 정보를 포함합니다. `log-console-format` 옵션이 지정된 경우 이 옵션은 효과가 없습니다. Console 로그 핸들러와 Tracing이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-console-include-trace`<br>**Env:** `KC_LOG_CONSOLE_INCLUDE_TRACE` | `true`, `false` | `true` |
| **`log-console-json-format`**<br>생성되는 JSON의 형식을 설정합니다. Console 로그 핸들러가 활성화되고 출력이 'json'으로 설정된 경우에만 사용 가능합니다.<br>**CLI:** `--log-console-json-format`<br>**Env:** `KC_LOG_CONSOLE_JSON_FORMAT` | `default`, `ecs` | `default` |
| **`log-console-level`**<br>콘솔 핸들러의 로그 레벨을 설정합니다. 출력에 표시되는 로그의 가장 상세한 레벨을 지정합니다. 전체 로깅 시스템의 최대 상세도를 나타내는 `log-level` 옵션에 지정된 레벨을 따릅니다. 자세한 내용은 로깅 가이드를 확인하세요. Console 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-console-level`<br>**Env:** `KC_LOG_CONSOLE_LEVEL` | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` | `all` |
| **`log-console-output`**<br>로그 출력을 JSON 또는 기본(plain) 비구조화 로깅으로 설정합니다. Console 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-console-output`<br>**Env:** `KC_LOG_CONSOLE_OUTPUT` | `default`, `json` | `default` |

### File

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`log-file`**<br>로그 파일 경로와 파일 이름을 설정합니다. File 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file`<br>**Env:** `KC_LOG_FILE` | *File* | `data/log/keycloak.log` |
| **`log-file-async`**<br>파일 로그에 비동기로 로그를 기록할지 여부를 나타냅니다. 설정하지 않으면 상위 속성 `log-async`의 값이 사용됩니다. File 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-async`<br>**Env:** `KC_LOG_FILE_ASYNC` | `true`, `false` | `false` |
| **`log-file-async-queue-length`**<br>파일 로그 기록 시 플러시 전 큐 길이입니다. File 로그 핸들러가 활성화되고 비동기 로깅이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-async-queue-length`<br>**Env:** `KC_LOG_FILE_ASYNC_QUEUE_LENGTH` | *Integer* | `512` |
| **`log-file-format`**<br>파일 로그 항목에 특정 형식을 설정합니다. File 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-format`<br>**Env:** `KC_LOG_FILE_FORMAT` | *String* | `%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n` |
| **`log-file-include-mdc`**<br>파일 로그에 MDC 정보를 포함합니다. `log-file-format` 옵션이 지정된 경우 이 옵션은 효과가 없습니다. File 로그 핸들러와 MDC 로깅이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-include-mdc`<br>**Env:** `KC_LOG_FILE_INCLUDE_MDC` | `true`, `false` | `true` |
| **`log-file-include-trace`**<br>파일 로그에 트레이싱 정보를 포함합니다. `log-file-format` 옵션이 지정된 경우 이 옵션은 효과가 없습니다. File 로그 핸들러와 Tracing이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-include-trace`<br>**Env:** `KC_LOG_FILE_INCLUDE_TRACE` | `true`, `false` | `true` |
| **`log-file-json-format`**<br>생성되는 JSON의 형식을 설정합니다. File 로그 핸들러가 활성화되고 출력이 'json'으로 설정된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-json-format`<br>**Env:** `KC_LOG_FILE_JSON_FORMAT` | `default`, `ecs` | `default` |
| **`log-file-level`**<br>파일 핸들러의 로그 레벨을 설정합니다. 출력에 표시되는 로그의 가장 상세한 레벨을 지정합니다. 전체 로깅 시스템의 최대 상세도를 나타내는 `log-level` 옵션에 지정된 레벨을 따릅니다. 자세한 내용은 로깅 가이드를 확인하세요. File 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-level`<br>**Env:** `KC_LOG_FILE_LEVEL` | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` | `all` |
| **`log-file-output`**<br>로그 출력을 JSON 또는 기본(plain) 비구조화 로깅으로 설정합니다. File 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-output`<br>**Env:** `KC_LOG_FILE_OUTPUT` | `default`, `json` | `default` |
| **`log-file-rotation-enabled`**<br>로그 파일 로테이션을 활성화합니다. File 로그 핸들러가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-rotation-enabled`<br>**Env:** `KC_LOG_FILE_ROTATION_ENABLED` | `true`, `false` | `true` |
| **`log-file-rotation-file-suffix`**<br>로그 파일 핸들러 로테이션 파일 접미사를 설정합니다. 사용 시 접미사를 기준으로 파일이 로테이션됩니다. 예: `.yyyy-MM-dd`로 설정하면 매일 로테이션됩니다. 접미사가 `.zip` 또는 `.gz`로 끝나면 로테이션 파일도 압축됩니다. File 로그 핸들러가 활성화되고 로그 파일 로테이션이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-rotation-file-suffix`<br>**Env:** `KC_LOG_FILE_ROTATION_FILE_SUFFIX` | *String* | |
| **`log-file-rotation-max-backup-index`**<br>보관할 백업 로그 파일의 최대 수입니다. File 로그 핸들러가 활성화되고 로그 파일 로테이션이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-rotation-max-backup-index`<br>**Env:** `KC_LOG_FILE_ROTATION_MAX_BACKUP_INDEX` | *Integer* | `5` |
| **`log-file-rotation-max-file-size`**<br>로테이션이 실행되는 최대 로그 파일 크기입니다. 크기 접미사를 지원합니다(예: 10M, 1G). File 로그 핸들러가 활성화되고 로그 파일 로테이션이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-rotation-max-file-size`<br>**Env:** `KC_LOG_FILE_ROTATION_MAX_FILE_SIZE` | *String* | `10M` |
| **`log-file-rotation-rotate-on-boot`**<br>서버 시작 시 로그 파일을 로테이션할지 여부를 나타냅니다. File 로그 핸들러가 활성화되고 로그 파일 로테이션이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-file-rotation-rotate-on-boot`<br>**Env:** `KC_LOG_FILE_ROTATION_ROTATE_ON_BOOT` | `true`, `false` | `true` |

### Syslog

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`log-syslog-app-name`**<br>RFC5424 형식으로 메시지를 포맷할 때 사용되는 앱 이름을 설정합니다. Syslog가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-app-name`<br>**Env:** `KC_LOG_SYSLOG_APP_NAME` | *String* | `keycloak` |
| **`log-syslog-async`**<br>Syslog에 비동기로 로그를 기록할지 여부를 나타냅니다. 설정하지 않으면 상위 속성 `log-async`의 값이 사용됩니다. Syslog가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-async`<br>**Env:** `KC_LOG_SYSLOG_ASYNC` | `true`, `false` | `false` |
| **`log-syslog-async-queue-length`**<br>Syslog 로깅 시 플러시 전 큐 길이입니다. Syslog가 활성화되고 비동기 로깅이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-async-queue-length`<br>**Env:** `KC_LOG_SYSLOG_ASYNC_QUEUE_LENGTH` | *Integer* | `512` |
| **`log-syslog-counting-framing`**<br>`true`인 경우, 전송되는 메시지 앞에 메시지 크기가 접두사로 붙습니다. `protocol-dependent`인 경우, `log-syslog-protocol`이 `tcp` 또는 `ssl-tcp`이면 기본값이 `true`, 그렇지 않으면 `false`입니다. Syslog가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-counting-framing`<br>**Env:** `KC_LOG_SYSLOG_COUNTING_FRAMING` | `true`, `false`, `protocol-dependent` | `protocol-dependent` |
| **`log-syslog-endpoint`**<br>Syslog 서버의 IP 주소와 포트를 설정합니다. Syslog가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-endpoint`<br>**Env:** `KC_LOG_SYSLOG_ENDPOINT` | *String* | `localhost:514` |
| **`log-syslog-format`**<br>Syslog 항목에 특정 형식을 설정합니다. Syslog가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-format`<br>**Env:** `KC_LOG_SYSLOG_FORMAT` | *String* | `%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n` |
| **`log-syslog-include-mdc`**<br>Syslog에 MDC 정보를 포함합니다. `log-syslog-format` 옵션이 지정된 경우 이 옵션은 효과가 없습니다. Syslog 핸들러와 MDC 로깅이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-include-mdc`<br>**Env:** `KC_LOG_SYSLOG_INCLUDE_MDC` | `true`, `false` | `true` |
| **`log-syslog-include-trace`**<br>Syslog에 트레이싱 정보를 포함합니다. `log-syslog-format` 옵션이 지정된 경우 이 옵션은 효과가 없습니다. Syslog 핸들러와 Tracing이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-include-trace`<br>**Env:** `KC_LOG_SYSLOG_INCLUDE_TRACE` | `true`, `false` | `true` |
| **`log-syslog-json-format`**<br>생성되는 JSON의 형식을 설정합니다. Syslog가 활성화되고 출력이 'json'으로 설정된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-json-format`<br>**Env:** `KC_LOG_SYSLOG_JSON_FORMAT` | `default`, `ecs` | `default` |
| **`log-syslog-level`**<br>Syslog 핸들러의 로그 레벨을 설정합니다. 출력에 표시되는 로그의 가장 상세한 레벨을 지정합니다. 전체 로깅 시스템의 최대 상세도를 나타내는 `log-level` 옵션에 지정된 레벨을 따릅니다. 자세한 내용은 로깅 가이드를 확인하세요. Syslog가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-level`<br>**Env:** `KC_LOG_SYSLOG_LEVEL` | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` | `all` |
| **`log-syslog-max-length`**<br>전송 가능한 메시지의 최대 길이(바이트)를 설정합니다. 길이에는 헤더와 메시지가 포함됩니다. 설정하지 않으면 `log-syslog-type`이 rfc5424(기본값)인 경우 2048, rfc3164인 경우 1024가 기본값입니다. Syslog가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-max-length`<br>**Env:** `KC_LOG_SYSLOG_MAX_LENGTH` | *String* | |
| **`log-syslog-output`**<br>Syslog 출력을 JSON 또는 기본(plain) 비구조화 로깅으로 설정합니다. Syslog가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-output`<br>**Env:** `KC_LOG_SYSLOG_OUTPUT` | `default`, `json` | `default` |
| **`log-syslog-protocol`**<br>Syslog 서버에 연결하는 데 사용할 프로토콜을 설정합니다. Syslog가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-protocol`<br>**Env:** `KC_LOG_SYSLOG_PROTOCOL` | `tcp`, `udp`, `ssl-tcp` | `tcp` |
| **`log-syslog-type`**<br>전송 메시지 포맷에 사용할 Syslog 유형을 설정합니다. Syslog가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-syslog-type`<br>**Env:** `KC_LOG_SYSLOG_TYPE` | `rfc5424`, `rfc3164` | `rfc5424` |

### HTTP 액세스 로그

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`http-access-log-enabled`**<br>HTTP 액세스 로깅 활성화 여부입니다. 기본적으로 콘솔에 레코드를 로그합니다.<br>**CLI:** `--http-access-log-enabled`<br>**Env:** `KC_HTTP_ACCESS_LOG_ENABLED` | `true`, `false` | `false` |
| **`http-access-log-exclude`**<br>로깅에서 일부 경로를 제외하는 데 사용할 수 있는 정규식입니다. 예를 들어 `/realms/my-realm/.*`는 렐름 `my-realm`의 모든 후속 엔드포인트를 로그에서 제외합니다. HTTP 액세스 로그가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--http-access-log-exclude`<br>**Env:** `KC_HTTP_ACCESS_LOG_EXCLUDE` | *String* | |
| **`http-access-log-file-enabled`**<br>HTTP 액세스 로깅을 별도 파일에 수행할지 여부입니다. HTTP 액세스 로그가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--http-access-log-file-enabled`<br>**Env:** `KC_HTTP_ACCESS_LOG_FILE_ENABLED` | `true`, `false` | `false` |
| **`http-access-log-file-name`**<br>HTTP 액세스 로그 파일 기본 이름으로, 기본 이름과 접미사를 연결한 로그 파일 이름을 생성합니다(예: `keycloak-http-access.log`). 파일은 배포 디렉토리의 `/data/log`에 위치합니다. HTTP 액세스 파일 로깅이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--http-access-log-file-name`<br>**Env:** `KC_HTTP_ACCESS_LOG_FILE_NAME` | *String* | `keycloak-http-access` |
| **`http-access-log-file-rotate`**<br>HTTP 액세스 로그 파일을 매일 로테이션할지 여부입니다. HTTP 액세스 파일 로깅이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--http-access-log-file-rotate`<br>**Env:** `KC_HTTP_ACCESS_LOG_FILE_ROTATE` | `true`, `false` | `true` |
| **`http-access-log-file-suffix`**<br>HTTP 액세스 로그 파일 접미사입니다. 로테이션이 활성화된 경우, 날짜 기반 접미사 `.{yyyy-MM-dd}`가 지정된 접미사 앞에 추가됩니다. 같은 날에 여러 번 로테이션이 발생하면 날짜에 순차적 인덱스가 추가됩니다. HTTP 액세스 파일 로깅이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--http-access-log-file-suffix`<br>**Env:** `KC_HTTP_ACCESS_LOG_FILE_SUFFIX` | *String* | `.log` |
| **`http-access-log-masked-cookies`**<br>`http-access-log-pattern` 옵션에서 `long` 패턴 또는 `%{ALL_REQUEST_HEADERS}` 형식이 활성화될 때 값을 마스킹해야 하는 HTTP 쿠키 헤더 집합입니다. 선택된 보안 민감 쿠키는 항상 마스킹됩니다. HTTP 액세스 로그가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--http-access-log-masked-cookies`<br>**Env:** `KC_HTTP_ACCESS_LOG_MASKED_COOKIES` | *List* | |
| **`http-access-log-masked-headers`**<br>`http-access-log-pattern` 옵션에서 `long` 패턴 또는 `%{ALL_REQUEST_HEADERS}` 형식이 활성화될 때 값을 마스킹해야 하는 HTTP 헤더 집합입니다. 선택된 보안 민감 헤더는 항상 마스킹됩니다. HTTP 액세스 로그가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--http-access-log-masked-headers`<br>**Env:** `KC_HTTP_ACCESS_LOG_MASKED_HEADERS` | *List* | |
| **`http-access-log-pattern`**<br>HTTP 액세스 로그 패턴입니다. 사용 가능한 이름 형식을 사용하거나 Quarkus 문서에 설명된 커스텀 형식을 사용할 수 있습니다. HTTP 액세스 로그가 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--http-access-log-pattern`<br>**Env:** `KC_HTTP_ACCESS_LOG_PATTERN` | `common`, `combined`, `long`, 또는 임의의 값 | `common` |

### 매핑 진단 컨텍스트(MDC, Mapped Diagnostic Context)

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`log-mdc-enabled`** *(빌드 옵션)*<br>렐름 및 기타 정보를 매핑 진단 컨텍스트에 추가할지 여부를 나타냅니다. 모든 요소에는 `kc.` 접두사가 붙습니다. log-mdc 미리보기 기능이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-mdc-enabled`<br>**Env:** `KC_LOG_MDC_ENABLED` | `true`, `false` | `false` |
| **`log-mdc-keys`**<br>매핑 진단 컨텍스트에 추가할 정보를 쉼표로 구분된 목록으로 정의합니다. MDC 로깅이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--log-mdc-keys`<br>**Env:** `KC_LOG_MDC_KEYS` | `realmName`, `clientId`, `userId`, `ipAddress`, `org`, `sessionId`, `authenticationSessionId`, `authenticationTabId` | `realmName,clientId,org,sessionId,authenticationSessionId,authenticationTabId` |

### 텔레메트리 로그 (OpenTelemetry)

| | *타입* 또는 값 | 기본값 |
|---|---|---|
| **`telemetry-logs-enabled`** *(빌드 옵션)*<br>OpenTelemetry 로그를 처리하는 대상으로 로그 내보내기를 활성화합니다. 'opentelemetry-logs:v1' 기능이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--telemetry-logs-enabled`<br>**Env:** `KC_TELEMETRY_LOGS_ENABLED` | `true`, `false` | `false` |
| **`telemetry-logs-endpoint`**<br>로그를 내보낼 OpenTelemetry 엔드포인트입니다. 지정하지 않으면 `telemetry-endpoint` 옵션의 값이 상속됩니다. 텔레메트리 로그 기능('telemetry-logs-enabled')이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--telemetry-logs-endpoint`<br>**Env:** `KC_TELEMETRY_LOGS_ENDPOINT` | *String* | |
| **`telemetry-logs-header-<header>`**<br>로그 내보내기 요청의 일부가 될 OpenTelemetry 헤더입니다(주로 Authorization 헤더 제공에 유용합니다). 특수 문자 또는 커스텀 대소문자 구분 헤더를 포함하는 환경 변수 설정 방법은 문서를 참조하세요. 텔레메트리 로그 기능('telemetry-logs-enabled')이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--telemetry-logs-header-<header>`<br>**Env:** `KC_TELEMETRY_LOGS_HEADER_<HEADER>` | *String* | |
| **`telemetry-logs-level`**<br>텔레메트리 엔드포인트로 내보내는 가장 상세한 로그 레벨입니다. 자세한 내용은 Telemetry 가이드를 확인하세요. 텔레메트리 로그 기능('telemetry-logs-enabled')이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--telemetry-logs-level`<br>**Env:** `KC_TELEMETRY_LOGS_LEVEL` | `off`, `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `all` | `all` |
| **`telemetry-logs-protocol`**<br>로그 내보내기에 사용되는 OpenTelemetry 프로토콜입니다. 지정하지 않으면 `telemetry-protocol` 옵션의 값이 상속됩니다. 텔레메트리 로그 기능('telemetry-logs-enabled')이 활성화된 경우에만 사용 가능합니다.<br>**CLI:** `--telemetry-logs-protocol`<br>**Env:** `KC_TELEMETRY_LOGS_PROTOCOL` | `grpc`, `http/protobuf` | |
