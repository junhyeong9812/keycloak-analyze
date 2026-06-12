---
source: https://www.keycloak.org/operator/realm-import
keycloak_version: 26.6.2
translated: 2026-06-03
category: operator
---

# 렐름 임포트 자동화
> 원문 제목(EN): Automating a realm import
> 원문: https://www.keycloak.org/operator/realm-import

오퍼레이터(operator)를 사용하여 렐름(realm) 임포트를 자동화합니다.

## Keycloak 렐름 임포트

Keycloak Operator를 사용하면 Keycloak 배포(Deployment)에 대해 렐름 임포트를 수행할 수 있습니다.

> **참고(NOTE):**
> - 동일한 이름의 렐름이 Keycloak에 이미 존재하는 경우, 해당 렐름은 덮어쓰지 않습니다.
> - 렐름 임포트 CR(Custom Resource)은 새 렐름 생성만 지원하며, 기존 렐름의 업데이트 또는 삭제는 지원하지 않습니다. Keycloak에서 직접 수행한 렐름 변경 사항은 CR에 다시 동기화되지 않습니다.
> - 렐름이 임포트된 후에는 렐름 임포트 CR을 삭제해야 합니다. 이렇게 하면 관련된 Kubernetes Job 및 Pod 리소스가 정리됩니다.

### 렐름 임포트 커스텀 리소스 생성

다음은 렐름 임포트 커스텀 리소스(CR)의 예시입니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: KeycloakRealmImport
metadata:
  name: my-realm-kc
spec:
  keycloakCRName: <name of the keycloak CR>
  realm:
    ...
```

이 CR은 `keycloakCRName` 필드에 정의된 Keycloak 배포 CR과 동일한 네임스페이스(namespace)에 생성해야 합니다.
`realm` 필드는 전체 [RealmRepresentation](https://www.keycloak.org/docs-api/26.6.2/rest-api//index.html#RealmRepresentation)을 허용합니다.

`RealmRepresentation`을 얻는 권장 방법은 내보내기(export) 기능을 활용하는 것입니다. 자세한 내용은 [렐름 임포트 및 익스포트](https://www.keycloak.org/server/importExport)를 참조하십시오.

1. 렐름을 단일 파일로 내보냅니다.
2. JSON 파일을 YAML로 변환합니다.
3. 획득한 YAML 파일을 `realm` 키의 본문으로 복사하여 붙여넣되, 들여쓰기가 올바른지 확인합니다.

### 렐름 임포트 CR 적용

`kubectl`을 사용하여 올바른 클러스터 네임스페이스에 CR을 생성합니다:

YAML 파일 `example-realm-import.yaml`을 생성합니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: KeycloakRealmImport
metadata:
  name: my-realm-kc
spec:
  keycloakCRName: <name of the keycloak CR>
  realm:
    id: example-realm
    realm: example-realm
    displayName: ExampleRealm
    enabled: true
```

변경 사항을 적용합니다:

```bash
kubectl apply -f example-realm-import.yaml
```

실행 중인 임포트의 상태를 확인하려면 다음 명령어를 입력합니다:

```bash
kubectl get keycloakrealmimports/my-realm-kc -o go-template='{{range .status.conditions}}CONDITION: {{.type}}{{"\n"}}  STATUS: {{.status}}{{"\n"}}  MESSAGE: {{.message}}{{"\n"}}{{end}}'
```

임포트가 성공적으로 완료되면 출력 결과는 다음 예시와 같이 표시됩니다:

```bash
CONDITION: Done
  STATUS: true
  MESSAGE:
CONDITION: Started
  STATUS: false
  MESSAGE:
CONDITION: HasErrors
  STATUS: false
  MESSAGE:
```

### 플레이스홀더(Placeholders)

임포트는 환경 변수를 참조하는 플레이스홀더를 지원합니다. 자세한 내용은 [렐름 임포트 및 익스포트](https://www.keycloak.org/server/importExport)를 참조하십시오.
`KeycloakRealmImport` CR은 `spec.placeholders` 스탠자(stanza)를 통해 이 기능을 활용할 수 있습니다. 예시는 다음과 같습니다:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: KeycloakRealmImport
metadata:
  name: my-realm-kc
spec:
  keycloakCRName: <name of the keycloak CR>
  placeholders:
    ENV_KEY:
      secret:
        name: SECRET_NAME
        key: SECRET_KEY
    ...
```

위 예시에서 플레이스홀더 치환이 활성화되며, `ENV_KEY` 키를 가진 환경 변수가 Secret `SECRET_NAME`의 키 `SECRET_KEY`에 해당하는 값으로부터 생성됩니다.
현재는 Secret만 지원되며, Secret은 Keycloak CR과 동일한 네임스페이스에 있어야 합니다.

### 보안 고려 사항(Security Considerations)

> **경고(WARNING):** KeycloakRealmImport CR을 생성하거나 편집할 수 있는 모든 사람은 네임스페이스 수준의 관리자여야 합니다.

플레이스홀더 치환은 민감한 정보를 포함한 모든 환경 변수에 접근할 수 있도록 허용합니다.
