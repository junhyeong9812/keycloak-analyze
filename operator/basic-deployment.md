---
source: https://www.keycloak.org/operator/basic-deployment
keycloak_version: 26.6.2
translated: 2026-06-03
category: operator
---

# 기본 Keycloak 배포
> 원문 제목(EN): Basic Keycloak deployment
> 원문: https://www.keycloak.org/operator/basic-deployment

Operator를 사용하여 Keycloak을 설치합니다.

## 기본 Keycloak 배포 수행

이 가이드는 Operator를 사용하여 Kubernetes 또는 OpenShift에서 기본 Keycloak 배포를 수행하는 방법을 설명합니다.

### 배포 준비

Keycloak Operator가 클러스터 네임스페이스에 설치되어 실행 중이면, 다른 배포 전제 조건을 설정할 수 있습니다.

- 데이터베이스(Database)
- 호스트명(Hostname)
- TLS 인증서(TLS Certificate) 및 관련 키

#### 데이터베이스

데이터베이스는 Keycloak이 설치된 클러스터 네임스페이스에서 접근 가능한 상태여야 합니다.
지원되는 데이터베이스 목록은 [데이터베이스 구성](https://www.keycloak.org/server/db)을 참조하세요.
Keycloak Operator는 데이터베이스를 관리하지 않으므로, 직접 프로비저닝해야 합니다. 클라우드 공급자의 제공 서비스를 확인하거나 데이터베이스 Operator 사용을 고려하세요.

개발 목적으로는 임시(ephemeral) PostgreSQL 파드 설치를 사용할 수 있습니다. 프로비저닝하려면 아래 방법을 따르세요:

YAML 파일 `example-postgres.yaml`을 작성합니다:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgresql-db
spec:
  serviceName: postgresql-db-service
  selector:
    matchLabels:
      app: postgresql-db
  replicas: 1
  template:
    metadata:
      labels:
        app: postgresql-db
    spec:
      containers:
        - name: postgresql-db
          image: postgres:15
          volumeMounts:
            - mountPath: /data
              name: cache-volume
          env:
            - name: POSTGRES_USER
              value: testuser
            - name: POSTGRES_PASSWORD
              value: testpassword
            - name: PGDATA
              value: /data/pgdata
            - name: POSTGRES_DB
              value: keycloak
      volumes:
        - name: cache-volume
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: postgres-db
spec:
  selector:
    app: postgresql-db
  type: LoadBalancer
  ports:
  - port: 5432
    targetPort: 5432
```

변경 사항을 적용합니다:

```bash
kubectl apply -f example-postgres.yaml
```

#### 호스트명

프로덕션 준비 설치를 위해서는 Keycloak에 접속할 수 있는 호스트명이 필요합니다.
사용 가능한 구성에 대해서는 [호스트명 구성 (v2)](https://www.keycloak.org/server/hostname)을 참조하세요.

개발 목적으로, 이 가이드에서는 `test.keycloak.org`를 사용합니다.

OpenShift에서 실행하면서 ingress가 활성화되어 있고, `spec.ingress.classname`이 `openshift-default`로 설정된 경우, Keycloak CR에서 `spec.hostname.hostname`을 비워 둘 수 있습니다.
Operator는 CR의 저장된 버전에 기본 호스트명을 할당합니다. 이는 명시적인 호스트 없이 생성되는 OpenShift Route와 유사하게 `ingress-namespace.appsDomain` 형태가 됩니다.
`appsDomain`이 변경되거나 다른 이유로 다른 호스트명이 필요한 경우, Keycloak CR을 업데이트하세요.

> **참고(NOTE):** `hostname-admin` 또는 더 이상 사용되지 않는(deprecated) `hostname-admin-url`을 설정하면, ingress를 활성화하더라도 관리자 접근을 위한 ingress는 별도로 생성되지 않습니다.
> 별도의 호스트명을 통한 관리자 접근은 일반적으로 접근 제한이 필요하지만, 현재 Keycloak CR로는 이를 표현할 수 없습니다.
> 또한 기본 ingress가 관리자 엔드포인트(admin endpoints) 접근을 차단하지 않으므로, 관리자 엔드포인트에 별도 호스트명을 사용하는 경우 Keycloak CR을 통한 ingress 처리를 아예 활성화하지 않는 것이 나을 수 있습니다.

#### TLS 인증서 및 키

인증서와 키를 발급받으려면 인증 기관(Certification Authority)에 문의하세요.

개발 목적으로는 다음 명령을 입력하여 자체 서명(self-signed) 인증서를 얻을 수 있습니다:

```bash
openssl req -subj '/CN=test.keycloak.org/O=Test Keycloak./C=US' -newkey rsa:2048 -nodes -keyout key.pem -x509 -days 365 -out certificate.pem
```

클러스터 네임스페이스에 Secret으로 설치하려면 다음 명령을 입력하세요:

```bash
kubectl create secret tls example-tls-secret --cert certificate.pem --key key.pem
```

### Keycloak 배포

Keycloak을 배포하려면 Keycloak 커스텀 리소스 정의(CRD, Custom Resource Definition)를 기반으로 커스텀 리소스(CR, Custom Resource)를 생성합니다.

> **참고(NOTE):** OpenShift에서는 HTTP/2가 활성화된 passthrough Route에서 와일드카드 인증서를 사용할 수 없습니다. 와일드카드 인증서와 기본 IngressClass를 사용하는 경우 OpenShift의 다음 Keycloak CR이 이러한 Route를 생성합니다. 이 상황에서는 이 주제 뒷부분의 "Keycloak 배포에 접근하기"를 참고하여 TLS 종료(TLS Termination) 또는 OpenShift re-encrypt Route를 사용하도록 yaml을 수정하세요.

데이터베이스 자격 증명(credentials)은 별도의 Secret에 저장하는 것을 권장합니다. 다음 명령을 입력하세요:

```bash
kubectl create secret generic keycloak-db-secret \
  --from-literal=username=[your_database_username] \
  --from-literal=password=[your_database_password]
```

Keycloak CRD를 사용하여 여러 필드를 사용자 정의할 수 있습니다. 기본 배포의 경우 다음 방법을 따를 수 있습니다:

YAML 파일 `example-kc.yaml`을 작성합니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  instances: 1
  db:
    vendor: postgres
    host: postgres-db
    usernameSecret:
      name: keycloak-db-secret
      key: username
    passwordSecret:
      name: keycloak-db-secret
      key: password
  http:
    tlsSecret: example-tls-secret
  hostname:
    hostname: test.keycloak.org
  proxy:
    headers: xforwarded # double check your reverse proxy sets and overwrites the X-Forwarded-* headers
```

변경 사항을 적용합니다:

```bash
kubectl apply -f example-kc.yaml
```

Keycloak 인스턴스가 클러스터에 프로비저닝되었는지 확인하려면, 다음 명령을 입력하여 생성된 CR의 상태를 확인하세요:

```bash
kubectl get keycloaks/example-kc -o go-template='{{range .status.conditions}}CONDITION: {{.type}}{{"\n"}}  STATUS: {{.status}}{{"\n"}}  MESSAGE: {{.message}}{{"\n"}}{{end}}'
```

배포가 준비되면 다음과 유사한 출력을 확인할 수 있습니다:

```bash
CONDITION: Ready
  STATUS: true
  MESSAGE:
CONDITION: HasErrors
  STATUS: false
  MESSAGE:
CONDITION: RollingUpdate
  STATUS: false
  MESSAGE:
```

### Keycloak 배포에 접근하기

Keycloak 배포는 제공된 호스트명을 통해 접근할 수 있는 기본 Ingress를 통해 노출될 수 있습니다.

기본 IngressClass 인스턴스가 여러 개 있는 설치 환경이나 OpenShift 4.12 이상에서 실행하는 경우, `ingress` spec에 `className` 속성을 원하는 클래스 이름으로 설정하여 `ingressClassName`을 지정해야 합니다:

YAML 파일 `example-kc.yaml`을 편집합니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
    ...
    ingress:
      className: openshift-default
```

> **참고(NOTE):** Operator는 기본 IngressClass를 사용하는 OpenShift에서 TLS passthrough 또는 TLS 종료에 대한 기대치에 맞도록 Ingress에 어노테이션(annotation)을 추가합니다.
> TLS 종료에 대한 자세한 내용은 아래를 참조하세요.

#### 기본 Ingress와 함께 사용하는 프록시 모드

Operator는 기본 IngressClass를 사용하는 OpenShift에서 TLS 종료 또는 passthrough에 대한 기대치에 맞도록 Ingress에 어노테이션을 추가합니다.
이러한 이유로 TLS 재암호화(TLS reencryption)는 아직 기본 Ingress에서 지원되지 않지만, `http` 및 `ingress` spec 모두에 `tlsSecret`을 지정하는 방법으로 시작할 수 있습니다.
원하는 시나리오에서 추가적인 Ingress 또는 Service 어노테이션이 필요한지 확인하기 위해 IngressClass 및 플랫폼의 요구 사항을 꼭 확인하세요.

TLS passthrough는 앞서 나온 `example-kc` 예시에서 볼 수 있습니다. `http` 구성에 `tlsSecret`을 연결하고, Ingress를 활성화된 상태로 두되 `tlsSecret`을 지정하지 않으면 활성화됩니다.

TLS 종료(edge mode)는 `ingress` spec에 `tlsSecret`을 연결하고 HTTP 접근을 활성화하면 사용됩니다.

TLS 종료 YAML 예시:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  instances: 1
  db:
    vendor: postgres
    host: postgres-db
    usernameSecret:
      name: keycloak-db-secret
      key: username
    passwordSecret:
      name: keycloak-db-secret
      key: password
  http:
    httpEnabled: true
  ingress:
    tlsSecret: example-tls-secret
  hostname:
    hostname: test.keycloak.org
  proxy:
    headers: xforwarded # double check your reverse proxy sets and overwrites the X-Forwarded-* headers
```

#### 사용자 정의 접근(Custom Access)

기본 ingress가 사용 사례에 맞지 않는 경우, `ingress` spec의 `enabled` 속성을 `false`로 설정하여 비활성화하세요:

YAML 파일 `example-kc.yaml`을 편집합니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
    ...
    ingress:
      enabled: false
```

변경 사항을 적용합니다:

```bash
kubectl apply -f example-kc.yaml
```

그런 다음 `<keycloak-cr-name>-service` 서비스를 가리키는 대체 ingress 리소스를 제공할 수 있습니다. 예를 들어, OpenShift에서는 HTTP/2가 활성화된 passthrough Route에서 와일드카드 인증서를 사용할 수 없습니다. TLS가 활성화된 OpenShift의 Keycloak CR에서 기본 IngressClass와 함께 와일드카드 인증서를 사용하면 이러한 Route가 생성됩니다. 이 경우 `.spec.ingress.enabled: false`로 내장 ingress를 비활성화해야 합니다. 그런 다음 reencrypt Route를 생성하여 접근을 제공할 수 있습니다:

```yaml
$ oc create route reencrypt --service=<keycloak-cr-name>-service --cert=<configured-certificate> --key=<certificate-key> --dest-ca-cert=<ca-certificate> --ca-cert=<ca-certificate> --hostname=<hostname>
```

디버깅 및 개발 목적으로는 포트 포워드(port forward)를 사용하여 Keycloak 서비스에 직접 연결하는 것을 고려하세요. 예를 들어 다음 명령을 입력하세요:

```bash
kubectl port-forward service/example-kc-service 8443:8443
```

#### Ingress Controller에 맞는 역방향 프록시 설정 구성

Operator는 서버가 수락해야 할 역방향 프록시(reverse proxy) 헤더를 구성하는 것을 지원합니다. 여기에는 `Forwarded` 및 `X-Forwarded-*` 헤더가 포함됩니다.

Ingress 구현체가 `Forwarded` 또는 `X-Forwarded-*` 헤더를 설정하고 덮어쓰는 경우, Keycloak CR에서 다음과 같이 반영할 수 있습니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  ...
  proxy:
    headers: forwarded|xforwarded
```

> **참고(NOTE):** `proxy.headers` 필드가 지정되지 않은 경우, Operator는 기본적으로 `proxy=passthrough`를 암묵적으로 설정하는 레거시 동작으로 폴백(fallback)합니다. 이로 인해 서버 로그에 지원 중단(deprecation) 경고가 발생합니다. 이 폴백은 향후 릴리스에서 제거될 예정입니다.

> **경고(WARNING):** `proxy.headers` 필드를 사용할 때는, Ingress가 `Forwarded` 또는 `X-Forwarded-*` 헤더를 각각 올바르게 설정하고 덮어쓰는지 확인하세요. 이 헤더를 설정하려면 Ingress Controller 문서를 참조하세요. passthrough TLS는 Ingress가 요청 헤더를 수정할 수 없으므로, reencrypt 또는 edge TLS 종료로 구성하는 것을 고려하세요.
> 잘못된 구성은 Keycloak을 보안 취약점에 노출시킬 수 있습니다.

자세한 내용은 [역방향 프록시 구성](https://www.keycloak.org/server/reverseproxy) 가이드를 참조하세요.

### 관리 콘솔 접근

Keycloak을 배포하면 Operator가 임의의 초기 관리자(admin) `username`과 `password`를 생성하고, 해당 자격 증명을 CR과 동일한 네임스페이스에 basic-auth Secret 오브젝트로 저장합니다.

> **경고(WARNING):** 프로덕션 전환 전에 기본 관리자 자격 증명을 변경하고 Keycloak에서 MFA(다단계 인증)를 활성화하세요.

초기 관리자 자격 증명을 가져오려면 Secret을 읽고 디코딩해야 합니다.
Secret 이름은 Keycloak CR 이름에 고정 접미사 `-initial-admin`을 추가한 형태입니다.
`example-kc` CR의 사용자 이름과 비밀번호를 가져오려면 다음 명령을 입력하세요:

```bash
kubectl get secret example-kc-initial-admin -o jsonpath='{.data.username}' | base64 --decode
kubectl get secret example-kc-initial-admin -o jsonpath='{.data.password}' | base64 --decode
```

이 자격 증명을 사용하여 관리 콘솔(Admin Console) 또는 Admin REST API에 접근할 수 있습니다.

### 보안 고려 사항(Security Considerations)

> **경고(WARNING):** Keycloak 또는 KeycloakRealmImport CR을 생성하거나 편집할 수 있는 모든 사용자는 네임스페이스 수준의 관리자여야 합니다.

Keycloak CR 이미지를 설정하는 것은 높은 수준의 신뢰가 필요합니다. 실행 중인 이미지는 최소한 환경 변수로 사용되는 모든 Secret에 접근할 수 있기 때문입니다.

마찬가지로, 지원되지 않는 `podTemplate`은 Operator 자체와 동일한 권한이 부여될 수 있는 대체 워크로드를 배포할 수 있는 기능을 제공합니다. 이는 네임스페이스의 Secret에 접근하는 권한을 포함합니다.
