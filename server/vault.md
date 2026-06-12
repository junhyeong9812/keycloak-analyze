---
source: https://www.keycloak.org/server/vault
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# 볼트(Vault) 사용하기
> 원문 제목(EN): Using a vault
> 원문: https://www.keycloak.org/server/vault

Keycloak은 Vault SPI(서비스 공급자 인터페이스)의 두 가지 기본 구현을 제공합니다: 일반 텍스트 파일 기반 볼트(file-based vault)와 Java KeyStore 기반 볼트(Java KeyStore-based vault)입니다.

파일 기반 볼트 구현은 Kubernetes/OpenShift 시크릿(secret)에 특히 유용합니다. Kubernetes 시크릿을 Keycloak 컨테이너에 마운트하면, 데이터 필드가 마운트된 폴더 내에 플랫 파일(flat-file) 구조로 제공됩니다.

Java KeyStore 기반 볼트 구현은 베어 메탈(bare metal) 설치 환경에서 시크릿을 저장하는 데 유용합니다. 패스워드로 암호화된 KeyStore 볼트를 사용할 수 있습니다.

## 사용 가능한 통합(Available integrations)

볼트에 저장된 시크릿은 관리 콘솔(Administration Console)의 다음 위치에서 사용할 수 있습니다:

- SMTP 메일 서버 패스워드 가져오기
- LDAP 기반 사용자 페더레이션(User Federation) 사용 시 LDAP 바인드 자격증명(Bind Credential) 가져오기
- 외부 ID 공급자(identity provider) 연동 시 OIDC ID 공급자 클라이언트 시크릿(Client Secret) 가져오기

## 볼트 활성화(Enabling a vault)

파일 기반 볼트를 활성화하려면 먼저 다음 빌드 옵션을 사용하여 Keycloak을 빌드해야 합니다:

```bash
bin/kc.[sh|bat] build --vault=file
```

마찬가지로, Java KeyStore 기반 볼트의 경우 다음 빌드 옵션을 지정해야 합니다:

```bash
bin/kc.[sh|bat] build --vault=keystore
```

## 파일 기반 볼트 구성(Configuring the file-based vault)

### 시크릿 조회를 위한 기본 디렉토리 설정(Setting the base directory to lookup secrets)

Kubernetes/OpenShift 시크릿은 기본적으로 마운트된 파일입니다. 이 파일들이 마운트될 디렉토리를 구성하려면 다음 명령을 입력하세요:

```bash
bin/kc.[sh|bat] start --vault-dir=/my/path
```

### 렐름별 시크릿 파일(Realm-specific secret files)

Kubernetes/OpenShift 시크릿은 Keycloak에서 렐름(realm) 단위로 사용되므로, 파일에 다음과 같은 명명 규칙(naming convention)이 필요합니다:

```bash
${vault.<realmname>_<secretname>}
```

## Java KeyStore 기반 볼트 구성(Configuring the Java KeyStore-based vault)

Java KeyStore 기반 볼트를 사용하려면 먼저 KeyStore 파일을 생성해야 합니다. 다음 명령을 사용할 수 있습니다:

```bash
keytool -importpass -alias <realm-name>_<alias> -keystore keystore.p12 -storepass keystorepassword
```

이후 볼트에 저장할 값을 입력합니다. `-alias` 파라미터의 형식은 사용하는 키 리졸버(key resolver)에 따라 다릅니다. 기본 키 리졸버는 `REALM_UNDERSCORE_KEY`입니다.

이 설정은 기본적으로 SecretKeyEntry 내에 일반적인 PBEKey(패스워드 기반 암호화, password based encryption) 형태로 값을 저장합니다.

그 후 다음 런타임 옵션을 사용하여 Keycloak을 시작할 수 있습니다:

```bash
bin/kc.[sh|bat] start  --vault-file=/path/to/keystore.p12 --vault-pass=<value> --vault-type=<value>
```

`--vault-type` 파라미터는 선택 사항이며 기본값은 `PKCS12`입니다.

볼트에 저장된 시크릿은 (`REALM_UNDERSCORE_KEY` 키 리졸버를 사용하는 경우) 다음 플레이스홀더(placeholder)를 통해 렐름에서 접근할 수 있습니다: `${vault.realm-name_alias}`.

## 시크릿 이름에 밑줄 사용하기(Using underscores in the secret names)

시크릿을 올바르게 처리하려면 `<secretname>` 내의 모든 밑줄을 두 개로 표기해야 합니다. `REALM_UNDERSCORE_KEY` 키 리졸버를 사용하는 경우, `<realmname>` 내의 밑줄도 두 개로 표기되며 `<secretname>`과 `<realmname>`은 단일 밑줄로 구분됩니다.

**예시**

- 렐름 이름: `sso_realm`
- 원하는 이름: `ldap_credential`
- 결과 파일 이름:

```
sso__realm_ldap__credential
```

*sso*와 *realm* 사이, 그리고 *ldap*와 *credential* 사이에 이중 밑줄이 사용된 것에 유의하세요.

키 리졸버에 대한 자세한 내용은 [서버 관리 가이드의 키 리졸버 섹션](https://www.keycloak.org/docs/latest/server_admin/#_vault-key-resolvers)을 참조하세요.

## 예시: Admin 콘솔에서 LDAP 바인드 자격증명 시크릿 사용하기(Example: Use an LDAP bind credential secret in the Admin Console)

**예시 설정**

- `secrettest`라는 이름의 렐름
- 바인드 자격증명(Bind Credential)에 사용할 원하는 이름: `ldapBc`
- 결과 파일 이름: `secrettest_ldapBc`

**Admin 콘솔에서의 사용**

그런 다음 LDAP 사용자 페더레이션을 구성할 때 `Bind Credential` 값으로 `${vault.ldapBc}`를 사용하여 Admin 콘솔에서 이 시크릿을 사용할 수 있습니다.

## 관련 옵션(Relevant options)

| 옵션 | 타입 또는 값 | 기본값 |
|------|-------------|--------|
| `vault` *(빌드 옵션)* — 볼트 공급자를 활성화합니다.<br>**CLI:** `--vault`<br>**Env:** `KC_VAULT` | `file`, `keystore` | |
| `vault-dir` — 설정된 경우, 지정한 디렉토리 내 파일 내용을 읽어 시크릿을 가져올 수 있습니다.<br>**CLI:** `--vault-dir`<br>**Env:** `KC_VAULT_DIR` | *Path* | |
| `vault-file` — 키스토어 파일의 경로입니다.<br>**CLI:** `--vault-file`<br>**Env:** `KC_VAULT_FILE` | *Path* | |
| `vault-pass` — 볼트 키스토어의 패스워드입니다.<br>**CLI:** `--vault-pass`<br>**Env:** `KC_VAULT_PASS` | *String* | |
| `vault-type` — 키스토어 파일의 유형을 지정합니다.<br>**CLI:** `--vault-type`<br>**Env:** `KC_VAULT_TYPE` | *String* | `PKCS12` |
