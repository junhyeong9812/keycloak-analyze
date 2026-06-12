---
source: https://www.keycloak.org/operator/installation
keycloak_version: 26.6.2
translated: 2026-06-03
category: operator
---

# Keycloak Operator 설치
> 원문 제목(EN): Keycloak Operator Installation
> 원문: https://www.keycloak.org/operator/installation

Kubernetes 및 OpenShift에 Keycloak Operator를 설치합니다.

## Keycloak Operator 설치하기

이 가이드는 Kubernetes 또는 OpenShift 클러스터에 Keycloak Operator를 설치하는 방법을 설명합니다.

### Operator Lifecycle Manager를 이용한 설치

Kubernetes 환경에서 Keycloak Operator를 설치하는 권장 방법은 Operator Lifecycle Manager(OLM)를 사용하는 것입니다.

#### 사전 요구 사항

- 환경에 OLM이 설치되어 있어야 합니다. 자세한 내용은 [OLM 설치](https://github.com/operator-framework/operator-lifecycle-manager/blob/master/doc/install/install.md#install-a-release)를 참고하십시오.
- cluster-admin 권한 또는 관리자가 부여한 동등한 수준의 권한이 필요합니다.

#### OpenShift 웹 콘솔 사용

아래 절차는 Keycloak Operator를 설치하는 방법을 설명합니다. OLM을 사용한 Operator 설치에 대한 일반적인 안내는 [OLM으로 Operator 설치하기](https://olm.operatorframework.io/docs/tasks/install-operator-with-olm/)를 참고하십시오. 기본 카탈로그(Catalog)에서 Keycloak Operator의 이름은 `keycloak-operator`입니다. Operator를 찾으려면 반드시 `fast` 채널을 사용해야 합니다.

이 절차는 OpenShift 클러스터에서 수행합니다.

1. OpenShift Container Platform 웹 콘솔을 엽니다.
2. 왼쪽 열에서 **Home**, **Operators**, **OperatorHub**를 차례로 클릭합니다.
3. 검색 입력란에 "keycloak"을 입력하여 검색합니다.
4. 검색 결과 목록에서 Keycloak Operator를 선택합니다.
5. 화면에 표시되는 안내를 따릅니다.

   **fast** 채널에서 설치하고 있는지 확인합니다.

Operator가 설치된 네임스페이스(namespace)를 감시하도록 하거나, 원하는 단일 네임스페이스를 감시하도록 선택할 수 있습니다.

#### OLM 업그레이드에 대한 수동 승인 설정

> **경고(WARNING):**
>
> **중요: OLM 자동 업그레이드**
>
> 기본적으로 OLM은 새 버전이 릴리스될 때 Keycloak Operator를 자동으로 업데이트합니다. 이로 인해 다음과 같은 여러 심각한 문제가 발생할 수 있습니다:
>
> - 기본 Keycloak 이미지를 사용하는 경우, Operator는 해당 Keycloak 버전과 일치하는 이미지를 사용하므로, Operator가 업그레이드될 때 **의도치 않은 Keycloak 업그레이드**가 발생할 수 있습니다.
> - **커스텀 이미지를 사용하는 경우에도**, 주요(major) Operator 업그레이드는 기존 Keycloak CR 구성과의 심각한 호환성 문제를 유발할 수 있으며, 수동 개입이 필요할 수 있습니다.
> - Keycloak CR의 새 필드 또는 동작 변경이 기존 배포(deployment)에 영향을 줄 수 있습니다.
> - 데이터베이스 마이그레이션(migration) 관련 변경으로 인해 이전 Keycloak 버전으로의 다운그레이드(downgrade)가 불가능할 수 있습니다.
>
> **권장 사항:**
>
> **Keycloak Operator에는 수동 승인 모드(manual approval mode)를 강력히 권장합니다.** 이를 통해 다음을 보장할 수 있습니다:
>
> 1. 업그레이드를 승인하기 전에 릴리스 노트를 검토하고 마이그레이션 변경 사항을 확인합니다.
> 2. 업그레이드를 위한 유지 관리 기간(maintenance window)을 예약합니다.
> 3. 비운영(non-production) 환경에서 먼저 업그레이드를 테스트합니다.
> 4. 문제 발생 시 이전 Keycloak으로 다운그레이드할 수 있도록 데이터베이스를 백업합니다.

OLM의 자동 업그레이드를 방지하려면 Operator 설치 시 승인 전략을 `Manual`로 설정합니다:

##### OpenShift 웹 콘솔 사용

Operator를 설치할 때 업데이트 승인 전략 섹션에서 `Manual` 승인을 선택합니다.

##### CLI 사용

커맨드라인(command-line) 설치의 경우, `installPlanApproval: Manual`이 설정된 Subscription을 생성합니다:

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: keycloak-operator
  namespace: <target-namespace>
spec:
  channel: fast
  name: keycloak-operator
  source: <catalog-source>
  sourceNamespace: <catalog-namespace>
  installPlanApproval: Manual
```

설치 후에는 모든 업그레이드에 OLM 인터페이스 또는 CLI를 통한 수동 승인이 필요합니다.

### Operator Lifecycle Manager 없이 kubectl을 사용한 설치

`kubectl` 명령을 사용하여 일반 Kubernetes 클러스터에 Operator를 설치할 수 있습니다:

1. 다음 명령을 입력하여 CRD(Custom Resource Definition)를 설치합니다:

   ```bash
   kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.6.2/kubernetes/keycloaks.k8s.keycloak.org-v1.yml
   kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.6.2/kubernetes/keycloakrealmimports.k8s.keycloak.org-v1.yml
   ```

2. 다음 명령을 실행하여 `keycloak` 네임스페이스에 Keycloak Operator 배포를 설치합니다:

   ```bash
   kubectl create namespace keycloak
   kubectl -n keycloak apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.6.2/kubernetes/kubernetes.yml
   ```

Operator는 설치된 네임스페이스를 감시합니다. `-n` 옵션을 사용하여 다른 네임스페이스를 지정할 수 있지만, `ClusterRoleBinding` 주체(subject)도 함께 업데이트해야 합니다. 예를 들어, `custom-namespace` 네임스페이스에 설치하려면 다음 명령을 실행합니다:

+

```bash
kubectl create namespace custom-namespace
kubectl -n custom-namespace apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.6.2/kubernetes/kubernetes.yml
kubectl patch clusterrolebinding keycloak-operator-clusterrole-binding --type='json' -p='[{"op": "replace", "path": "/subjects/0/namespace", "value":"custom-namespace"}]'
# if you have existing keycloaks, restart the operator after patching the clusterrolebinding
kubectl rollout restart -n custom-namespace Deployment/keycloak-operator
```

### 여러 Operator 설치

현재 Operator가 여러 네임스페이스 또는 모든 네임스페이스를 감시하는 기능은 완전히 지원되지 않습니다. 여러 네임스페이스를 감시해야 하는 경우, 여러 Operator를 설치할 수 있습니다.

이 방법을 사용할 경우 다음 사항에 유의하십시오:

- 모든 Operator는 클러스터 전체에 설치되는 CRD(Custom Resource Definition)를 공유합니다.
- 최신 Operator 버전의 CRD 리비전(revision)은 오랫동안 잘 사용 중단(deprecated)된 필드의 최종 제거를 제외하고는 호환성이 깨지는 변경을 도입하지 않습니다. 따라서 새로운 CRD는 일반적으로 하위 호환성을 유지합니다.
- 마지막으로 설치된 CRD가 사용됩니다. 이는 OLM 설치에도 적용되며, 마지막으로 설치된 Operator 버전이 클러스터에 CRD가 이미 존재하더라도 이를 설치하고 덮어씁니다.
- 구형 CRD는 새로운 Operator가 사용하는 새 필드와 정방향 호환(forward compatible)되지 않을 수 있습니다. OLM을 사용하는 경우, 커스텀 리소스(custom resource)가 설치될 CRD와 호환되는지 확인하므로, 새 필드 사용으로 인해 구형 Operator 버전의 동시 설치가 방지될 수 있습니다.
- 새로운 CRD에서 도입된 필드는 구형 Operator에서 지원되지 않습니다. 구형 Operator는 인식할 수 없는 필드를 역직렬화(deserializing)하는 오류와 함께 해당 필드를 사용하는 CR 처리에 실패합니다.

따라서 여러 Operator를 설치하는 시나리오에서는 다양한 버전으로 인한 잠재적인 문제를 최소화하기 위해 버전을 최대한 일치시키는 것을 권장합니다.

### Operator 업그레이드

서버 커스텀 이미지 버전은 일반적으로 Operator 버전과 일치할 것으로 예상되지만, Operator 업그레이드 중에 이를 올바르게 유지하는 것이 어려울 수 있습니다.

권장되는 접근 방식은 먼저 CR(Custom Resource)을 새 버전을 사용하는 커스텀 이미지로 업데이트하는 것입니다. CR 구성은 일반적으로 호환되지만, 주요(major) 버전 변경의 경우에는 해당되지 않을 수 있으므로, 모든 버전 변경에 대한 업그레이드 노트를 반드시 확인하십시오. Operator가 관리하는 모든 Keycloak 인스턴스가 업데이트되면, Operator를 새 대상 버전으로 업데이트합니다.

주요 버전 변경이나 버그로 인해 구형 Operator가 새 커스텀 이미지 버전과 호환되지 않는 경우, 커스텀 이미지를 업데이트할 때 구형 Operator를 중지한 후 Keycloak CR이 최신 상태가 되면 새 Operator 버전을 실행해야 합니다.

Operator를 중지하려면 제거하거나 Deployment의 레플리카(replica)를 0으로 축소합니다:

```bash
kubectl scale deployment/keycloak-operator --replicas=0
```

Operator가 서버 버전 변경을 처리하는 방법을 이해하려면 [롤링 업데이트로 다운타임 방지하기](https://www.keycloak.org/operator/rolling-updates)를 참고하십시오.
