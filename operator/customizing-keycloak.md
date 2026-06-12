---
source: https://www.keycloak.org/operator/customizing-keycloak
keycloak_version: 26.6.2
translated: 2026-06-03
category: operator
---

# 사용자 정의 Keycloak 이미지 사용하기
> 원문 제목(EN): Using custom Keycloak images
> 원문: https://www.keycloak.org/operator/customizing-keycloak

Keycloak 컨테이너를 커스터마이즈하고 최적화합니다.

## Operator와 함께 사용하는 Keycloak 사용자 정의 이미지

Keycloak 커스텀 리소스(CR, Custom Resource)를 사용하면 Keycloak 서버에 사용할 사용자 정의 컨테이너 이미지를 지정할 수 있습니다.

> **참고(NOTE):** Operator와 Operand의 완전한 호환성을 보장하려면, 사용자 정의 이미지에서 사용하는 Keycloak 릴리스 버전이 Operator의 버전과 일치하는지 확인하십시오.

### 권장 사례(Best practice)

기본 Keycloak 이미지를 사용할 경우, Pod가 시작될 때마다 서버가 비용이 많이 드는 재증강(re-augmentation) 작업을 수행합니다. 이 지연을 피하려면, 이미지 빌드 시점에 증강(augmentation)이 내장된 사용자 정의 이미지를 제공하면 됩니다.

사용자 정의 이미지를 사용하면, 컨테이너 빌드 시 Keycloak의 *빌드 타임(build-time)* 설정과 확장(extension)도 함께 지정할 수 있습니다.

> **경고(WARNING):** 최적화된 사용자 정의 이미지를 사용할 때는, `health-enabled` 및 `metrics-enabled` 옵션을 Containerfile 내에서 명시적으로 설정해야 합니다.

이러한 이미지를 빌드하는 방법에 대한 지침은 [컨테이너에서 Keycloak 실행하기](https://www.keycloak.org/server/containers)를 참조하십시오.

### 사용자 정의 Keycloak 이미지 제공하기

사용자 정의 이미지를 제공하려면, 다음 예시와 같이 Keycloak CR의 `image` 필드를 정의합니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  instances: 1
  image: quay.io/my-company/my-keycloak:latest
  http:
    tlsSecret: example-tls-secret
  hostname:
    hostname: test.keycloak.org
```

> **참고(NOTE):** 사용자 정의 이미지를 사용할 경우, 전용 필드나 `additionalOptions`를 통해 전달된 모든 빌드 타임 옵션은 무시됩니다.

> **참고(NOTE):** Operator는 사용자 정의 이미지에 지정된 구성 옵션을 **인식하지 못합니다**. Operator가 인식해야 하는 구성, 즉 서비스 및 프로브(probe) 설정 시 반영되는 TLS 및 HTTP(S) 설정은 Keycloak CR을 통해 지정하십시오.

### 비최적화 사용자 정의 이미지(Non-optimized custom image)

사전 증강된(pre-augmented) 이미지를 사용하는 것이 권장 사례이지만, 비최적화된 사용자 정의 이미지를 사용하거나 이미 증강된 이미지에 빌드 타임 속성을 함께 사용하고자 하는 경우에도 가능합니다. 다음 예시와 같이 `startOptimized` 필드를 `false`로 설정하기만 하면 됩니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  instances: 1
  image: quay.io/my-company/my-keycloak:latest
  startOptimized: false
  http:
    tlsSecret: example-tls-secret
  hostname:
    hostname: test.keycloak.org
```

이 경우, 매번 시작 시마다 재증강(re-augmentation) 비용이 발생한다는 점을 유의하십시오.
