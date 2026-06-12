---
source: https://www.keycloak.org/operator/rolling-updates
keycloak_version: 26.6.2
translated: 2026-06-03
category: operator
---

# 롤링 업데이트(rolling update)로 다운타임 방지하기
> 원문 제목(EN): Avoiding downtime with rolling updates
> 원문: https://www.keycloak.org/operator/rolling-updates

최적화 이미지에서 테마, 프로바이더(provider), 또는 설정을 변경할 때 다운타임을 방지합니다.

기본적으로 Keycloak Operator는 설정 변경 시 다운타임 없이 롤링 업데이트(rolling update)를 수행하며, 이미지 이름이나 태그가 변경될 때는 다운타임이 발생하는 재생성 업데이트(recreate update)를 수행합니다.

이 가이드는 Keycloak Operator가 가능한 경우 자동으로 롤링 업데이트를 수행하도록 구성하여 다운타임을 최소화하는 방법과, 롤링 업데이트에 대한 자동 감지를 재정의하는 방법을 설명합니다.

예를 들어, 다음과 같은 경우에 다운타임을 방지하기 위해 사용합니다.

- 테마 업데이트,
- 커스텀 또는 최적화 이미지의 프로바이더나 빌드 타임 설정, 또는
- Keycloak의 패치 릴리스(patch release) 배포.

## 지원되는 업데이트 전략(Update Strategies)

Operator는 다음과 같은 업데이트 전략을 지원합니다.

**롤링 업데이트(Rolling Updates)**
StatefulSet을 롤링 방식으로 업데이트하여, 최소 두 개의 복제본(replica)이 실행 중인 경우 다운타임을 방지합니다.

**재생성 업데이트(Recreate Updates)**
업데이트를 적용하기 전에 StatefulSet을 축소(scale down)하여, 일시적인 다운타임이 발생합니다.

## 업데이트 전략 구성하기

Keycloak CR YAML 정의의 `spec` 섹션 내에서 업데이트 전략을 지정합니다.

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: example-kc
spec:
  update:
    strategy: RecreateOnImageChange|Auto|Explicit # (1)
    revision: "abc" # (2)
```

1. 원하는 업데이트 전략을 여기에 설정합니다.
2. `Explicit` 전략에서 사용하는 리비전(revision) 값입니다. 다른 전략에서는 무시됩니다.

**표 1. 가능한 필드 값**

| 값 | 다운타임 발생 시점 | 설명 |
|---|---|---|
| `RecreateOnImageChange` (기본값) | 이미지 이름 또는 태그 변경 시 | Keycloak 26.1 이하의 동작을 모방합니다. image 필드가 변경되면, Operator는 새 이미지를 적용하기 전에 StatefulSet을 축소합니다. |
| `Auto` | 호환되지 않는 변경 시 | Keycloak Operator가 롤링 업데이트 또는 재생성 업데이트 중 어느 것이 가능한지 감지합니다. Keycloak은 패치 릴리스에 대해 롤링 업데이트를 지원합니다. Keycloak 버전이 동일하거나 동일한 `major.minor` 릴리스 스트림 내에서 더 새로운 패치 버전으로 업그레이드하는 경우 롤링 업데이트를 수행합니다. 롤링 업데이트 가능 여부를 판단하기 위해 설정, 이미지, 버전을 사용합니다. 미래 버전에서는 이 결정을 위해 추가 정보를 사용할 수 있습니다. |
| `Explicit` | `revision` 필드가 변경될 때만 | Keycloak Operator가 `spec.update.revision` 값을 확인합니다. 이전 배포와 일치하면 롤링 업데이트를 수행합니다. |

### `Auto` 및 `Explicit` 업데이트 전략 이해하기

`Auto` 업데이트 전략을 사용할 때, Keycloak Operator는 자동으로 Job을 시작하여 롤링 업데이트의 실현 가능성을 평가합니다.
이 프로세스에 대한 자세한 내용은 [롤링 업데이트 가능 여부 확인](https://www.keycloak.org/server/update-compatibility) 가이드를 참조하십시오.
이 프로세스는 검사 시간 동안 클러스터 리소스를 소비하며, StatefulSet 업데이트가 시작되기 전에 약간의 지연을 유발합니다.

> **경고(WARNING):** Keycloak CR이 `unsupported` 구성 매개변수의 일부로 `podTemplate`을 구성한 경우, Keycloak Operator는 시작된 Job에 해당 설정을 사용하기 위해 최선을 다합니다. 그러나 `podTemplate` 기능의 유연성과 지원되지 않는 특성으로 인해 일부 설정이 누락될 수 있습니다.
>
> 결과적으로, Operator는 `podTemplate`의 변경사항이나 `podTemplate` 내의 Secrets, ConfigMaps 또는 Volumes에서 가져온 정보로부터 롤링 업데이트가 가능한지에 대해 잘못된 결론을 도출할 수 있습니다.
>
> 따라서 지원되지 않는 `podTemplate`을 사용 중인 경우, 다른 업데이트 전략 중 하나를 사용해야 할 수 있습니다.

`Explicit` 업데이트 전략은 업데이트 결정을 사용자에게 위임합니다.
`revision` 필드는 사용자가 제어하는 트리거(trigger)로 작동합니다.
Keycloak Operator는 `revision` 값 자체를 해석하지 않지만, `revision`이 변경되지 않은 상태에서 Custom Resource(CR)에 변경이 있을 경우 롤링 업데이트가 실행됩니다.

자동 Operator 업그레이드와 함께 이를 사용할 때는 주의가 필요합니다.
Operator Lifecycle Manager(OLM)가 Keycloak Operator를 업그레이드할 수 있으며, `Explicit` 업데이트 전략이 사용 중인 경우 Operator가 실제로 지원되지 않는 상황에서 롤링 업데이트를 시도함으로써 예기치 않은 동작이나 배포 실패가 발생할 수 있습니다.
**`Explicit` 업데이트 전략을 사용 중인 경우, 업그레이드 전에 비프로덕션(non-production) 환경에서 철저한 테스트를 수행할 것을 강력히 권장합니다.**

### CR 상태(Statuses)

`RecreateUpdateUsed`의 Keycloak CR 상태는 마지막 업데이트 작업 중에 사용된 업데이트 전략을 나타냅니다.
`lastTransitionTime` 필드는 마지막 업데이트가 발생한 시점을 나타냅니다.
이 정보를 사용하여 Operator가 취한 작업과 결정을 관찰할 수 있습니다.

**표 2. 조건 상태(Condition statuses)**

| 상태 | 설명 |
|---|---|
| `Unknown` | 초기 상태입니다. 업데이트가 수행되지 않았음을 의미합니다. |
| `False` | Operator가 마지막 업데이트에서 롤링 업데이트 전략을 적용했습니다. |
| `True` | Operator가 마지막 업데이트에서 재생성 업데이트 전략을 적용했습니다. `message` 필드에 이 전략이 선택된 이유가 설명됩니다. |
