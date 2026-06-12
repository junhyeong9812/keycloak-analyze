---
source: https://www.keycloak.org/server/keycloak-truststore
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 신뢰할 수 있는 인증서 구성
> 원문 제목(EN): Configuring trusted certificates
> 원문: https://www.keycloak.org/server/keycloak-truststore

TLS를 통해 통신하기 위한 Keycloak 트러스트스토어(Truststore)를 구성합니다.

Keycloak이 외부 서비스와 통신하거나 TLS를 통해 들어오는 연결을 처리할 때, 신뢰할 수 있는 서버에 연결하고 있음을 보장하기 위해 원격 인증서를 검증해야 합니다. 이는 중간자 공격(man-in-the-middle attack)을 방지하기 위해 필요합니다.

이러한 클라이언트 또는 서버의 인증서, 혹은 해당 인증서에 서명한 CA(인증 기관)는 트러스트스토어(truststore)에 등록되어야 합니다. 그런 다음 이 트러스트스토어를 Keycloak에서 사용하도록 구성합니다.

## 시스템 트러스트스토어 구성

기존의 Java 기본 트러스트스토어 인증서는 항상 신뢰됩니다. JRE가 인식하지 못하는 자체 서명(self-signed) 인증서나 내부 인증 기관(CA)을 사용하는 경우와 같이 추가 인증서가 필요한 경우, 해당 인증서를 `conf/truststores` 디렉토리 또는 그 하위 디렉토리에 배치할 수 있습니다. 인증서는 PEM 파일이거나 `.p12`, `.pfx`, `.pkcs12` 확장자를 가진 PKCS12 파일 형식이어야 합니다. PKCS12 파일의 경우, 인증서는 암호화되지 않은 상태여야 합니다. 즉, 비밀번호가 없어야 합니다.

대체 경로가 필요한 경우, `--truststore-paths` 옵션을 사용하여 PEM 또는 PKCS12 파일이 위치한 추가 파일 또는 디렉토리를 지정하십시오. 경로는 Keycloak을 실행한 위치를 기준으로 한 상대 경로이므로, 절대 경로를 사용하는 것을 권장합니다. 디렉토리를 지정하면 해당 디렉토리 내에서 트러스트스토어 파일을 재귀적으로 탐색합니다.

해당하는 모든 인증서가 포함된 후, 트러스트스토어는 `javax.net.ssl` 속성을 통해 시스템 기본 트러스트스토어로 사용되며, Keycloak 내부에서도 기본으로 사용됩니다.

예시:

```bash
bin/kc.[sh|bat] start --truststore-paths=/opt/truststore/myTrustStore.pfx,/opt/other-truststore/myOtherTrustStore.pem
```

`javax.net.ssl` 트러스트스토어 시스템 속성을 직접 설정하는 것도 가능하지만, `--truststore-paths`를 사용하는 것을 권장합니다.

## 클러스터 CA 인증서 (Kubernetes 및 OpenShift)

Kubernetes 또는 OpenShift에서 Keycloak을 실행할 경우, 파일 시스템에 존재하는 경우 서버는 잘 알려진 클러스터 인증 기관(CA) 인증서를 시스템 트러스트스토어에 자동으로 포함합니다:

- Kubernetes 서비스 계정 CA: `/var/run/secrets/kubernetes.io/serviceaccount/ca.crt`
- OpenShift 서비스 CA: `/var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt`

이 동작은 기본으로 활성화되어 있으며 Operator 없이도 작동합니다. 다음 옵션으로 제어할 수 있습니다:

- `--truststore-kubernetes-enabled=true|false` (기본값: `true`)

클러스터 CA를 자동으로 신뢰하는 동작을 완전히 비활성화하려면:

```bash
bin/kc.[sh|bat] start --truststore-kubernetes-enabled=false
```

해당 파일이 컨테이너에 마운트되지 않은 경우, 옵션 값에 관계없이 포함되지 않습니다.

> **경고(WARNING):** `https-client-auth`가 명시적인 `https-trust-store-file` 없이 `required` 또는 `request`로 설정된 경우, mTLS 클라이언트 인증서 유효성 검사는 시스템 트러스트스토어로 폴백(fallback)됩니다. `truststore-kubernetes-enabled=true`인 상태에서는 Kubernetes 클러스터 CA가 서명한 인증서가 유효한 클라이언트 인증서로 허용됩니다. 이를 원하지 않는 경우, `https-trust-store-file`을 명시적으로 설정하거나 `truststore-kubernetes-enabled`를 비활성화하십시오.

## 호스트명 검증 정책

`tls-hostname-verifier` 속성을 사용하면 TLS 연결에서 호스트명이 검증되는 방식을 세부적으로 조정할 수 있습니다.

- `DEFAULT` (기본값): 서브도메인 이름에 와일드카드(예: `*.foo.com`)를 허용하여 동일한 수준의 이름(예: `a.foo.com`은 허용, `a.b.foo.com`은 불허)과 매칭합니다. [https://publicsuffix.org/list/](https://publicsuffix.org/list/) 기반의 퍼블릭 접미사(public suffix) 규칙과 예외가 적용됩니다.
- `ANY`: 호스트명이 검증되지 않습니다. 이 모드는 프로덕션 환경에서 사용해서는 안 됩니다.
- `WILDCARD` (deprecated): 서브도메인 이름에 와일드카드(예: `*.foo.com`)를 허용하여 여러 수준을 포함한 모든 것(예: `a.b.foo.com`)과 매칭합니다. 대신 `DEFAULT`를 사용하십시오.
- `STRICT` (deprecated): 서브도메인 이름에 와일드카드(예: `*.foo.com`)를 허용하여 동일한 수준의 이름(예: `a.foo.com`은 허용, `a.b.foo.com`은 불허)과 매칭하며, 일부 제한된 예외가 있습니다. 대신 `DEFAULT`를 사용하십시오.

  이 설정은 LDAP 보안 연결에는 적용되지 않습니다. LDAP 보안 연결은 엄격한 호스트명 검사를 요구합니다.

## 관련 옵션

|  | *유형* 또는 값 | 기본값 |
|---|---|---|
| **`tls-hostname-verifier`**<br><br>아웃바운드 HTTPS 및 SMTP 요청에 대한 TLS 호스트명 검증 정책입니다.<br><br>ANY는 프로덕션 환경에서 사용해서는 안 됩니다.<br><br>**CLI:** `--tls-hostname-verifier`<br>**Env:** `KC_TLS_HOSTNAME_VERIFIER`<br><br>STRICT와 WILDCARD는 deprecated 되었으며, 대신 DEFAULT를 사용하십시오.<br>**Deprecated 값: `STRICT`, `WILDCARD`** | `ANY`, `WILDCARD` (deprecated), `STRICT` (deprecated), `DEFAULT` | `DEFAULT` |
| **`truststore-kubernetes-enabled`**<br><br>활성화된 경우, 서버는 컨테이너 환경에서 실행 시 `/var/run/secrets/kubernetes.io/serviceaccount/ca.crt`의 기본 Kubernetes 서비스 계정 CA 인증서와 `/var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt`의 OpenShift 서비스 CA 인증서를 자동으로 포함합니다.<br><br>**CLI:** `--truststore-kubernetes-enabled`<br>**Env:** `KC_TRUSTSTORE_KUBERNETES_ENABLED` | `true`, `false` | `true` |
| **`truststore-paths`**<br><br>시스템 트러스트스토어로 사용할 pkcs12 파일(p12, pfx, pkcs12 파일 확장자), PEM 파일, 또는 이러한 파일들이 포함된 디렉토리 목록입니다.<br><br>**CLI:** `--truststore-paths`<br>**Env:** `KC_TRUSTSTORE_PATHS` | *List* |  |
