---
source: https://www.keycloak.org/operator/advanced-configuration
keycloak_version: 26.6.2
translated: 2026-06-03
category: operator
---

# 고급 설정
> 원문 제목(EN): Advanced configuration
> 원문: https://www.keycloak.org/operator/advanced-configuration

Keycloak CR의 고급 측면을 세부 조정합니다.

## 고급 설정

이 가이드는 Keycloak 배포의 고급 설정을 위해 커스텀 리소스(Custom Resources, CR)를 사용하는 방법을 설명합니다.

### 서버 설정 세부 사항

많은 서버 옵션이 Keycloak CR의 일급 시민(first-class citizen) 필드로 노출되어 있습니다. CR의 구조는 Keycloak의 설정 구조를 기반으로 합니다. 예를 들어, 서버의 `https-port`를 설정하려면 CR에서도 유사한 패턴을 따라 `httpsPort` 필드를 사용합니다. 다음 예시는 복잡한 서버 설정이지만, 서버 옵션과 Keycloak CR 간의 관계를 잘 보여줍니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  db:
    vendor: postgres
    usernameSecret:
      name: usernameSecret
      key: usernameSecretKey
    passwordSecret:
      name: passwordSecret
      key: passwordSecretKey
    host: host
    database: database
    port: 123
    schema: schema
    poolInitialSize: 1
    poolMinSize: 2
    poolMaxSize: 30
  http:
    httpEnabled: true
    httpPort: 8180
    httpsPort: 8543
    tlsSecret: my-tls-secret
  hostname:
    hostname: https://my-hostname.tld
    admin: https://my-hostname.tld/admin
    strict: false
    backchannelDynamic: true
  features:
    enabled:
      - docker
      - authorization
    disabled:
      - admin
      - step-up-authentication
  transaction:
    xaEnabled: false
```

> **경고(WARNING):** 위 값들은 예시용입니다. 실제 환경과 워크로드에 맞는 적절한 값을 선택하십시오.

옵션 목록은 Keycloak CRD를 참조하고, 각 옵션 및 허용 값에 대한 지침은 [모든 설정(All configuration)](https://www.keycloak.org/server/all-config)을 참조하십시오.

#### 추가 옵션(Additional options)

일부 전문가 수준의 서버 옵션은 Keycloak CR의 전용 필드로 제공되지 않습니다. 누락된 필드의 예시는 다음과 같습니다:

- Keycloak 내부 구현에 대한 깊은 이해가 필요한 필드
- Kubernetes 환경과 관련이 없는 필드
- 사용하는 프로바이더(provider) 구현에 따라 동적으로 변하는 프로바이더 설정 필드

Keycloak CR의 `additionalOptions` 필드를 사용하면 Keycloak이 키-값(key-value) 쌍 형태로 모든 가용 설정을 수용할 수 있습니다. Keycloak CR에 누락된 옵션을 포함하려면 이 필드를 사용하십시오. 옵션 설정에 대한 자세한 내용은 [모든 설정(All configuration)](https://www.keycloak.org/server/all-config)을 참조하십시오.

값은 아래 예시와 같이 일반 텍스트 문자열이나 Secret 객체 참조로 표현할 수 있습니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  ...
  additionalOptions:
    - name: spi-connections-http-client--default--connection-pool-size
      secret: # Secret reference
        name: http-client-secret # Name of the Secret
        key: poolSize # Name of the Key in the Secret
    - name: spi-email-template--mycustomprovider--enabled
      value: 'true' # Plain text value. Use quotes for numbers and boolean values.
```

> **참고(NOTE):** 이 방식으로 정의된 옵션의 이름 형식은 설정 파일에서 지정된 옵션의 키 형식과 동일합니다. 다양한 설정 형식에 대한 자세한 내용은 [Keycloak 설정(Configuring Keycloak)](https://www.keycloak.org/server/configuration)을 참조하십시오.

> **참고(NOTE):** `https-client-auth`를 `required`로 설정하여 mTLS를 구성하면, 이 설정은 관리 인터페이스(management interface)에도 상속됩니다. 헬스 엔드포인트에 HTTP 사용을 별도로 설정하지 않은 경우, 프로브(probe) 요청에 유효한 클라이언트 인증서가 필요하지 않도록 `additionalOption`인 `https-management-client-auth`를 `request` 또는 `none`으로 설정하는 것이 좋습니다.

#### 커스텀 환경 변수(Custom environment variables)

테마 속성이나 `kc.[sh|bat]` 스크립트 변수와 같이 커스텀 환경 변수를 설정해야 할 수도 있습니다. Keycloak CR의 `spec.env` 필드를 사용하면 환경 변수를 직접 설정할 수 있습니다. 오퍼레이터(operator) 내부 로직은 특정 설정값 조회 시 `spec.env`를 참조하지 않으므로, CR에 일급 시민 설정이 있거나 `additionalOption`으로 지정 가능한 항목에는 `spec.env`를 사용하지 마십시오.

JAVA_OPTS_APPEND 설정 예시:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  ...
  env:
    - name: JAVA_OPTS_APPEND
      value: -Djava.net.preferIPv6Addresses=true
```

`additionalOptions`와 유사하게 값을 직접 지정하거나 Secret을 참조할 수 있습니다.

### Secret 참조(Secret References)

Secret 참조(Secret References)는 Keycloak CR의 일부 전용 옵션(예: `tlsSecret`)이나 `additionalOptions`의 값으로 사용됩니다.

마찬가지로 ConfigMap 참조(ConfigMap References)는 `configMapFile`과 같은 옵션에서 사용됩니다.

Secret 또는 ConfigMap 참조를 지정할 때는, 참조된 키를 포함하는 Secret 또는 ConfigMap이 해당 CR과 동일한 네임스페이스(namespace)에 존재해야 합니다.

오퍼레이터는 약 1분마다 참조된 Secret 또는 ConfigMap의 변경 사항을 폴링(poll)합니다. 의미 있는 변경이 감지되면 오퍼레이터는 변경 사항을 반영하기 위해 Keycloak Deployment의 롤링 재시작(rolling restart)을 수행합니다.

### 지원되지 않는 기능(Unsupported features)

CR의 `unsupported` 필드에는 완전히 테스트되지 않은, 기술 프리뷰(Tech Preview) 상태의 실험적 설정 옵션이 포함되어 있습니다.

#### Pod 템플릿(Pod Template)

Pod 템플릿(Pod Template)은 Deployment 템플릿에 사용되는 원시 API 표현입니다. 이 필드는 CR의 최상위 레벨에 해당 사용 사례에 맞는 지원 필드가 없는 경우의 임시 해결 방법입니다.

오퍼레이터는 제공된 템플릿의 필드를 오퍼레이터가 특정 Deployment를 위해 생성한 값과 병합(merge)합니다. 이 기능을 통해 높은 수준의 커스터마이징이 가능하지만, Deployment가 예상대로 동작한다는 보장은 없습니다.

다음 예시는 레이블(labels), 어노테이션(annotations), 볼륨(volumes), 볼륨 마운트(volume mounts)를 주입하는 방법을 보여줍니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  ...
  unsupported:
    podTemplate:
      metadata:
        labels:
          my-label: "keycloak"
      spec:
        containers:
          - volumeMounts:
              - name: test-volume
                mountPath: /mnt/test
        volumes:
          - name: test-volume
            secret:
              secretName: keycloak-additional-secret
```

##### 프로브 설정(Probe Configuration)

Keycloak CR은 세 가지 프로브(readiness, liveness, startup) 각각에 대해 `periodSeconds`와 `failureThreshold`를 설정하는 옵션을 노출합니다.

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  readinessProbe:
    periodSeconds: 20
    failureThreshold: 5
  livenessProbe:
    periodSeconds: 20
    failureThreshold: 5
  startupProbe:
    periodSeconds: 20
    failureThreshold: 5
```

### 필수 옵션 비활성화(Disabling required options)

Keycloak과 Keycloak 오퍼레이터는 보안을 고려한 최상의 프로덕션 준비 환경을 제공합니다. 그러나 개발 단계에서는 핵심 보안 기능을 비활성화할 수 있습니다.

구체적으로, 다음 예시와 같이 호스트네임(hostname)과 TLS를 비활성화할 수 있습니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  ...
  http:
    httpEnabled: true
  hostname:
    strict: false
```

### 리소스 요구사항(Resource requirements)

Keycloak CR은 Keycloak 컨테이너의 컴퓨팅 리소스 관리를 위한 `resources` 옵션 지정을 허용합니다. Keycloak CR을 통해 메인 Keycloak 배포의 리소스를 독립적으로 요청(request)하고 제한(limit)하는 기능과, Realm Import CR을 통한 렐름 임포트(realm import) Job의 리소스 설정 기능을 제공합니다.

값이 지정되지 않은 경우, 기본 `requests` 메모리는 `1700MiB`, `limits` 메모리는 `2GiB`로 설정됩니다. 이 값들은 Keycloak 메모리 관리에 대한 심층 분석을 기반으로 선택되었습니다.

Realm Import CR에 값이 지정되지 않은 경우, Keycloak CR에 지정된 값 또는 위에서 정의된 기본값으로 폴백(fallback)됩니다.

다음과 같이 요구사항에 맞는 커스텀 값을 지정할 수 있습니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  ...
  resources:
    requests:
      cpu: 1200m
      memory: 896Mi
    limits:
      cpu: 6
      memory: 3Gi
```

또한, Keycloak 컨테이너는 힙(heap) 크기에 대한 상대적 값을 제공하여 힙 크기를 더욱 효과적으로 관리합니다. 이는 특정 JVM 옵션을 제공함으로써 달성됩니다.

자세한 내용은 [컨테이너에서 Keycloak 실행(Running Keycloak in a container)](https://www.keycloak.org/server/containers)을 참조하십시오.

### 스케줄링(Scheduling)

Keycloak CR을 통해 서버 Pod 스케줄링의 여러 측면을 제어할 수 있습니다. `scheduling` 스탠자(stanza)는 서버 Pod의 스케줄링 및 배치를 세밀하게 조정하기 위한 선택적 표준 Kubernetes 어피니티(affinity), 톨러레이션(tolerations), 토폴로지 분산 제약(topology spread constraints), 우선순위 클래스 이름(priority class name)을 노출합니다.

모든 스케줄링 필드를 활용한 예시:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  scheduling:
    priorityClassName: custom-high
    affinity:
      podAffinity:
        preferredDuringSchedulingIgnoredDuringExecution:
        - podAffinityTerm:
            labelSelector:
              matchLabels:
                app: keycloak
                app.kubernetes.io/managed-by: keycloak-operator
                app.kubernetes.io/component: server
                topologyKey: topology.kubernetes.io/zone
              weight: 10
    tolerations:
    - key: "some-taint"
      operator: "Exists"
      effect: "NoSchedule"
    topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: DoNotSchedule
      ...
  ...
```

스케줄링 개념에 대한 자세한 내용은 [Kubernetes 문서](https://kubernetes.io/docs/concepts/scheduling-eviction)를 참조하십시오.

커스텀 토폴로지 분산 제약을 지정하지 않으면, Pod에는 가용성 향상을 위해 영역(zone)과 노드(node) 전체에 걸친 분산 제약이 자동으로 적용됩니다. 이러한 기본값은 임포트 및 업데이트 Job에는 영향을 미치지 않으며, 서버 Pod에만 적용됩니다.

#### Job 스케줄링(Job Scheduling)

렐름 임포트 및 업데이트 Job은 Keycloak CR의 `spec.scheduling` 필드에 지정된 경우 서버 Pod의 스케줄링을 상속합니다. 서버 Pod 스케줄링이 매우 제한적이라면 Job Pod가 스케줄 불가능(unschedulable) 상태가 될 수 있습니다. 이 경우 Keycloak CR의 `spec.update.scheduling` 및 `spec.import.scheduling` 필드를 사용하여 Job 스케줄링을 재정의(override)할 수 있습니다.

예를 들어, 다음 설정은 업데이트 Job에서 서버 Pod 스케줄링 사용을 제거합니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  update:
    scheduling: {}
  ...
```

### 관리 인터페이스(Management Interface)

관리 인터페이스의 포트를 변경하려면 Keycloak CR의 일급 시민 필드인 `httpManagement.port`를 사용하십시오. 관리 인터페이스의 속성을 변경하려면 `additionalOptions` 필드를 사용할 수 있습니다.

`port`와 `additionalOptions`는 다음과 같이 지정할 수 있습니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  httpManagement:
    port: 9001
  additionalOptions:
    - name: http-management-relative-path
      value: /management
```

> **참고(NOTE):** 커스텀 이미지를 사용하는 경우, 오퍼레이터는 해당 이미지에 지정된 설정 옵션을 **인식하지 못합니다**. 예를 들어, 관리 인터페이스가 `https`를 사용하더라도, TLS 설정이 커스텀 이미지에 지정된 경우 오퍼레이터는 `http`를 통해 접근합니다. 올바른 TLS 설정을 보장하려면, 오퍼레이터가 이를 반영할 수 있도록 Keycloak CR의 `tlsSecret` 및 `truststores` 필드를 사용하십시오.

자세한 내용은 [관리 인터페이스 설정(Configuring the Management Interface)](https://www.keycloak.org/server/management-interface)을 참조하십시오.

### 트러스트스토어(Truststores)

신뢰할 수 있는 인증서를 제공해야 하는 경우, Keycloak CR은 [신뢰할 수 있는 인증서 설정(Configuring trusted certificates)](https://www.keycloak.org/server/keycloak-truststore)에서 설명하는 서버의 트러스트스토어(truststore) 설정을 위한 최상위 레벨 기능을 제공합니다.

Keycloak spec의 `truststores` 스탠자를 사용하여 PEM 인코딩 파일이나 확장자가 `.p12`, `.pfx`, `.pkcs12`인 PKCS12 파일을 포함하는 Secret 또는 ConfigMap을 지정하십시오. 예시:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  ...
  truststores:
    my-truststore:
      secret:
        name: my-secret
```

my-secret의 내용은 예를 들어 다음과 같은 PEM 파일이 될 수 있습니다:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
stringData:
  cert.pem: |
    -----BEGIN CERTIFICATE-----
    ...
```

Kubernetes 또는 OpenShift 환경에서 실행할 때, 서버는 신뢰할 수 있는 인증서의 잘 알려진 위치가 존재하면 자동으로 포함합니다: `/var/run/secrets/kubernetes.io/serviceaccount/ca.crt` 및 `/var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt`.

이 동작은 현재 서버에 의해 구현되며 기본적으로 활성화되어 있습니다. Keycloak CR의 `additionalOptions`에서 서버 옵션을 사용하여 비활성화할 수 있습니다. 예시:

```yaml
apiVersion: k8s.keycloak.org/v2alpha1
kind: Keycloak
metadata:
  name: example-kc
spec:
  additionalOptions:
    - name: truststore-kubernetes-enabled
      value: "false"
```

Pod에 서비스 계정 토큰이 마운트되는 것을 방지하려면 Keycloak CR spec에서 `automountServiceAccountToken`을 `false`로 설정하십시오. 이렇게 하면 위에서 설명한 Kubernetes CA 트러스트스토어 자동 탐색도 비활성화됩니다. 외부 Infinispan 클러스터, Kubernetes 서비스 계정 ID 프로바이더 또는 Kubernetes API를 암묵적으로 사용하는 커스텀 프로바이더 로직을 사용할 계획이라면 이 옵션을 `false`로 설정할 수 없습니다.

### 관리자 부트스트래핑(Admin Bootstrapping)

새 인스턴스를 생성할 때 Keycloak CR의 `spec.bootstrapAdmin` 스탠자를 사용하여 부트스트랩 사용자 및/또는 서비스 계정을 설정할 수 있습니다. `spec.bootstrapAdmin`을 지정하지 않으면, 오퍼레이터는 사용자 이름 `temp-admin`과 생성된 비밀번호가 포함된 `"metadata.name"-initial-admin`이라는 이름의 Secret을 생성합니다. 부트스트랩 관리자 사용자에 대해 Secret 이름을 지정하면, 해당 Secret에는 `username`과 `password` 키-값 쌍이 포함되어야 합니다. 부트스트랩 관리자 서비스 계정에 대해 Secret 이름을 지정하면, 해당 Secret에는 `client-id`와 `client-secret` 키-값 쌍이 포함되어야 합니다.

클러스터에 이미 마스터 렐름(master realm)이 생성된 경우 `spec.bootstrapAdmin`은 사실상 무시됩니다. 복구 관리자 계정을 생성해야 하는 경우, Pod에 직접 접속하여 CLI 명령을 실행해야 합니다.

임시 관리자 사용자 또는 서비스 계정 부트스트래핑 및 잃어버린 관리자 접근 복구 방법에 대한 자세한 내용은 [관리자 계정 부트스트래핑 및 복구(Bootstrapping and recovering an admin account)](https://www.keycloak.org/server/bootstrap-admin-recovery) 가이드를 참조하십시오.

### 트레이싱(Tracing, OpenTelemetry)

트레이싱(Tracing)은 각 요청의 라이프사이클에 대한 세부 모니터링을 가능하게 하여 문제를 신속하게 식별하고 진단하는 데 도움을 주며, 더 효율적인 디버깅과 유지 관리로 이어집니다.

Keycloak CR 필드를 통해 다음과 같이 트레이싱 설정을 변경할 수 있습니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  tracing:
    enabled: true                             # default 'false'
    endpoint: http://my-tracing:4317          # default 'http://localhost:4317'
    samplerType: parentbased_traceidratio     # default 'traceidratio'
    samplerRatio: 0.01                        # default '1'
    resourceAttributes:
      some.attribute: something
  additionalOptions:
    - name: tracing-jdbc-enabled
      value: false                            # default 'true'
    - name: tracing-header-My-Custom-header
      value: keycloak-custom-header
    - name: tracing-header-Authorization
      secret:
        name: tracing-secret
        key: token
```

이 필드들은 더 많은 정보를 포함하는 `tracing-*` 옵션과 1:1로 대응되어야 합니다.

> **참고(NOTE):** `tracing-jdbc-enabled`는 향후 잘 관리되지 않을 수 있기 때문에 일급 시민으로 승격되지 않았으므로, `additionalOptions` 필드를 통해 설정해야 합니다.

트레이싱에 대한 자세한 내용은 [트레이싱을 통한 근본 원인 분석(Root cause analysis with tracing)](https://www.keycloak.org/observability/tracing)을 참조하십시오.

### 네트워크 정책(Network Policies)

네트워크 정책(NetworkPolicies)을 사용하면 클러스터 내 및 Pod와 외부 세계 간의 트래픽 흐름 규칙을 지정할 수 있습니다. 네트워크 트래픽을 제한하려면 클러스터가 NetworkPolicy 적용을 지원하는 네트워크 플러그인을 사용해야 합니다.

오퍼레이터는 Keycloak Pod의 클러스터링 포트에 대한 접근을 거부하는 NetworkPolicy를 자동으로 생성합니다. HTTP(S) 엔드포인트는 모든 네임스페이스와 외부에서의 트래픽에 열려 있습니다.

NetworkPolicy를 비활성화하려면 아래 예시와 같이 Keycloak CR의 `spec.networkPolicy.enabled`를 설정하십시오.

**네트워크 정책이 활성화된 Keycloak CR:**

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  networkPolicy:
    enabled: false
```

기본적으로 HTTP 엔드포인트와 관리 엔드포인트로의 트래픽은 모든 출처에서 허용됩니다. Keycloak CR을 확장하여 Keycloak이 노출하는 각 엔드포인트에 대한 규칙 목록을 포함할 수 있습니다. 이러한 규칙은 어디서(출처) 트래픽이 허용되는지 지정하여 Keycloak Pod와 통신이 가능하도록 합니다.

**확장된 네트워크 정책 설정:**

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  networkPolicy:
    enabled: true
    http: <list of rules> # (1)
    https: <list of rules> # (2)
    management: <list of rules> # (3)
```

1. HTTP 엔드포인트(기본값: 포트 8080)에 대한 규칙을 정의합니다. 보안상의 이유로 HTTP 엔드포인트는 기본적으로 비활성화되어 있습니다.
2. HTTPS 엔드포인트(기본값: 포트 8443)에 대한 접근 규칙을 정의합니다.
3. 관리 엔드포인트(기본값: 포트 9000)에 대한 접근 규칙을 정의합니다. 관리 엔드포인트는 Kubernetes 프로브(Probes)와 Keycloak 메트릭 노출에 사용됩니다.

규칙 문법은 Kubernetes 네트워크 정책에서 사용하는 것과 동일합니다. 이를 통해 기존 규칙을 Keycloak CR로 쉽게 마이그레이션할 수 있습니다. 자세한 내용은 [규칙 문법(rule syntax)](https://kubernetes.io/docs/concepts/services-networking/network-policies/#behavior-of-to-and-from-selectors)을 참조하십시오.

#### OpenShift 예시(Example with OpenShift)

구체적인 예시로, OpenShift 클러스터에서 실행 중인 Keycloak 배포를 생각해 봅시다. 사용자들이 로그인을 위해 Keycloak에 접근해야 하므로, Keycloak은 인터넷에서 접근 가능해야 합니다.

예시를 더 흥미롭게 만들기 위해, Keycloak이 모니터링되고 있다고 가정합니다. 모니터링은 다음 OpenShift 문서 페이지에 설명된 대로 활성화됩니다: [사용자 정의 프로젝트 모니터링 활성화(enabling Monitoring for user defined projects)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/monitoring/configuring-user-workload-monitoring#enabling-monitoring-for-user-defined-projects_preparing-to-configure-the-monitoring-stack-uwm).

이러한 요구사항을 기반으로 Keycloak CR은 다음과 같습니다(DB 연결 및 보안과 같은 대부분의 부분은 생략됨):

**Keycloak CR:**

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  ingress:
    enabled: true # (1)
  networkPolicy:
    enabled: true
    https:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: openshift-ingress # (2)
    management:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: openshift-user-workload-monitoring # (3)
```

1. 외부 접근을 위한 인그레스(Ingress)를 활성화합니다.
2. 기본 OpenShift 인그레스 클래스 Pod는 `openshift-ingress` 네임스페이스에서 실행됩니다. 이 Pod들에서 Keycloak HTTPS 엔드포인트로의 트래픽을 허용합니다. OpenShift 클러스터 외부에서 오는 트래픽은 이 Pod들을 통과합니다.
3. Prometheus Pod는 `openshift-user-workload-monitoring`에서 실행됩니다. 이 Pod들은 사용 가능한 메트릭을 스크레이핑(scrape)하기 위해 Keycloak에 접근해야 합니다.

NetworkPolicy에 대한 자세한 내용은 [Kubernetes 네트워크 정책 문서(Kubernetes Network Policies documentation)](https://kubernetes.io/docs/concepts/services-networking/network-policies/)를 참조하십시오.

### 서비스 레이블 및 어노테이션 파라미터화(Parameterizing service labels and annotations)

Keycloak 서비스에 커스텀 레이블이나 어노테이션을 설정해야 하는 경우 `spec.http.labels` 및 `spec.http.annotations`를 통해 설정할 수 있습니다.

**커스텀 서비스 레이블 및 어노테이션:**

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  http:
    labels:
      label1: label-value1
      label2: label-value2
    annotations:
      annotation1: annotation-value1
      annotation2: annotation-value2
```

### Kubernetes 서비스 이름 및 포트 설정(Configuring the Kubernetes Service name and port)

기본적으로 오퍼레이터는 컨테이너 포트와 일치하는 포트 번호를 가진 `<cr-name>-service`(예: `example-kc-service`)라는 이름의 Kubernetes 서비스를 생성합니다.

서비스 이름을 재정의하고 Pod가 원래 포트에서 계속 수신하는 동안 서비스에서 다른 포트 번호를 노출할 수 있습니다. 이는 더 깔끔한 URL(예: `https://keycloak.mynamespace.svc:8443` 대신 `https://keycloak.mynamespace.svc`)을 원하거나, 서비스 이름이 안정적으로 유지되어야 하는 기존 배포에서 마이그레이션할 때 유용합니다.

**커스텀 서비스 이름 및 포트:**

```yaml
apiVersion: k8s.keycloak.org/v2alpha1
kind: Keycloak
metadata:
  name: example-kc
spec:
  http:
    httpsPort: 8443          # port the pod listens on (default: 8443)
    serviceHttpsPort: 443    # port exposed on the Service (default: same as httpsPort)
    serviceName: keycloak    # overrides the default "example-kc-service"
```

결과 서비스는 다음과 같습니다:

```yaml
metadata:
  name: keycloak
spec:
  ports:
  - name: https
    port: 443
    targetPort: 8443
```

세 필드 모두 선택 사항입니다. 생략하면 기존 동작이 그대로 유지됩니다. 마찬가지로, `serviceHttpPort`를 사용하여 HTTP 엔드포인트의 포트를 재정의할 수 있습니다.

### ServiceMonitor

`ServiceMonitor` 리소스는 Prometheus가 서비스의 메트릭을 검색하고 스크레이핑하는 방법을 정의하는 데 사용됩니다. Keycloak 오퍼레이터는 배포를 위한 `ServiceMonitor` 리소스를 자동으로 생성합니다. `ServiceMonitor` 리소스를 생성하려면 Kubernetes 클러스터에 적어도 버전 `v0.72.0` 이상의 `monitoring.coreos.com/v1:ServiceMonitor` 커스텀 리소스 정의(CRD)가 설치되어 있어야 합니다.

ServiceMonitor는 `metrics-enabled` 옵션이 설정된 경우에만 생성됩니다.

**Keycloak 메트릭 활성화:**

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  additionalOptions:
    - name: metrics-enabled
      value: "true"
```

오퍼레이터는 다음 spec으로 `ServiceMonitor`를 생성합니다:

**기본 ServiceMonitor:**

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: example-kc # (1)
  namespace: example-namespace # (2)
spec:
  endpoints:
  - interval: 30s
    path: /metrics # (3)
    port: management
    scheme: https # (4)
    scrapeTimeout: 10s
    tlsConfig:
      insecureSkipVerify: true
  namespaceSelector:
    matchNames:
    - example-namespace # (2)
  selector:
    matchLabels:
      app: keycloak
      app.kubernetes.io/instance: example-kc # (2)
      app.kubernetes.io/managed-by: keycloak-operator
  scrapeProtocols:
    - OpenMetricsText1.0.0
```

1. `ServiceMonitor`는 Keycloak CR과 동일한 이름으로 생성됩니다.
2. `ServiceMonitor`는 항상 Keycloak CR과 동일한 네임스페이스에 배포되며, 해당 네임스페이스의 서비스만 매칭합니다.
3. 설정된 경로는 기본값이 `/metrics`이지만, `http-management-relative-path` 값이 설정된 경우 이를 따릅니다.
4. 설정된 스킴(scheme)은 TLS 활성화 여부에 따라 자동으로 변경됩니다.

#### ServiceMonitor 설정 수정(Modify ServiceMonitor configuration)

Keycloak CR spec을 수정하여 생성된 `ServiceMonitor`의 `interval`, `scrapeTimeout` 필드 및 `annotations`, `labels`를 설정할 수 있습니다.

**수정된 ServiceMonitor:**

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  serviceMonitor:
    interval: 10s
    scrapeTimeout: 5s
    labels:
      label1: label-value1
      label2: label-value2
    annotations:
      annotation1: annotation-value1
      annotation2: annotation-value2
```

> **참고(NOTE):** 서비스 모니터 레이블을 사용하면 어떤 Prometheus 인스턴스가 Keycloak에서 메트릭을 스크레이핑할지 결정할 수 있습니다.

#### ServiceMonitor 생성 비활성화(Disable ServiceMonitor creation)

다음과 같이 Keycloak CR을 설정하여 오퍼레이터가 ServiceMonitor를 생성하지 못하도록 할 수 있습니다:

**비활성화된 ServiceMonitor:**

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  serviceMonitor:
    enabled: false
```
