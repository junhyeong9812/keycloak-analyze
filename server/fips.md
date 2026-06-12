---
source: https://www.keycloak.org/server/fips
keycloak_version: 26.6.2
translated: 2026-06-03
category: server
---

# FIPS 140-2 지원
> 원문 제목(EN): FIPS 140-2 support
> 원문: https://www.keycloak.org/server/fips

FIPS 준수(compliance)를 위한 Keycloak 서버 설정 방법을 설명합니다.

연방 정보 처리 표준(Federal Information Processing Standard Publication) 140-2, 즉 FIPS 140-2는 암호화 모듈(cryptographic modules)을 승인하는 데 사용되는 미국 정부의 컴퓨터 보안 표준입니다. Keycloak은 FIPS 140-2 준수 모드로 실행하는 것을 지원합니다. 이 경우 Keycloak은 기능 수행 시 FIPS 승인 암호화 알고리즘만 사용합니다.

> **참고(NOTE):** Keycloak FIPS 140-2 통합은 OpenJDK 25로 테스트되었지만, 기반이 되는 BouncyCastle FIPS 라이브러리는 OpenJDK 25에 대해 공식적으로 검증되지 않았습니다. 따라서 FIPS 140-2 준수를 위해서는 여전히 OpenJDK 21에서 Keycloak을 사용하는 것이 권장됩니다.

FIPS 140-2 모드에서 실행하려면 Keycloak이 FIPS 140-2가 활성화된 시스템 위에서 실행되어야 합니다. 이 요구 사항은 일반적으로 설치 중에 FIPS가 활성화된 RHEL 또는 Fedora를 의미합니다. 자세한 내용은 [RHEL 문서](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html-single/security_hardening/index#assembly_installing-the-system-in-fips-mode_security-hardening)를 참조하십시오. 시스템이 FIPS 모드에 있으면 기반 OpenJDK도 FIPS 모드에 있게 되며 [FIPS가 활성화된 보안 공급자(security providers)](https://access.redhat.com/documentation/en-us/openjdk/17/html/configuring_openjdk_17_on_rhel_with_fips/openjdk-default-fips-configuration)만 사용합니다.

시스템이 FIPS 모드인지 확인하려면 명령줄에서 다음 명령어를 실행하십시오:

```bash
fips-mode-setup --check
```

시스템이 FIPS 모드가 아닌 경우 다음 명령어로 활성화할 수 있지만, 이후에 FIPS를 활성화하는 것보다 설치 시점부터 FIPS 모드로 시스템을 구성하는 것이 권장됩니다:

```bash
fips-mode-setup --enable
```

## BouncyCastle 라이브러리

Keycloak은 내부적으로 많은 암호화 유틸리티에 BouncyCastle 라이브러리를 사용합니다. Keycloak에 기본으로 포함된 BouncyCastle 라이브러리 버전은 FIPS 준수가 아님을 유의하십시오. 그러나 BouncyCastle은 FIPS 검증 버전의 라이브러리도 제공합니다. FIPS 검증된 BouncyCastle 라이브러리는 Keycloak이 공식 지원을 제공할 수 없으므로 Keycloak에 포함되어 있지 않습니다. 따라서 FIPS 준수 모드로 실행하려면 BouncyCastle-FIPS 바이너리(bits)를 직접 다운로드하여 Keycloak 배포판에 추가해야 합니다. Keycloak이 fips 모드로 실행될 때 기본 BouncyCastle 바이너리 대신 BCFIPS 바이너리를 사용하게 되어 FIPS 준수를 달성합니다.

### BouncyCastle FIPS 바이너리

BouncyCastle FIPS는 [BouncyCastle 공식 페이지](https://www.bouncycastle.org/download/bouncy-castle-java-fips/)에서 다운로드할 수 있습니다. 다운로드 후 배포판의 `KEYCLOAK_HOME/providers` 디렉토리에 추가할 수 있습니다. BouncyCastle Keycloak 의존성과 호환되는 적절한 버전을 사용해야 합니다. 필요한 지원 BCFIPS 바이너리는 다음과 같습니다:

- bc-fips 버전 2.1.2
- bctls-fips 버전 2.1.22
- bcpkix-fips 버전 2.1.10
- bcutil-fips 버전 2.1.5

## 키스토어 생성

Keycloak 서버 SSL에 사용할 `pkcs12` 또는 `bcfks` 키스토어를 생성할 수 있습니다.

### PKCS12 키스토어

`p12`(또는 `pkcs12`) 키스토어(및/또는 트러스트스토어)는 BCFIPS 비승인 모드(non-approved mode)에서 잘 작동합니다.

PKCS12 키스토어는 RHEL 9의 OpenJDK 21 Java에서 표준 방식으로 생성할 수 있습니다. 예를 들어 다음 명령어를 사용하여 키스토어를 생성할 수 있습니다:

```bash
keytool -genkeypair -sigalg SHA512withRSA -keyalg RSA -storepass passwordpassword \
  -keystore $KEYCLOAK_HOME/conf/server.keystore \
  -alias localhost \
  -dname CN=localhost -keypass passwordpassword
```

FIPS 모드에서 `pkcs12` 키스토어는 비밀(대칭) 키를 관리하지 **않습니다**. 이 제한은 `pkcs12` 키스토어 유형 내에서 이런 유형의 키를 허용하지 않는 `BCFIPS` 공급자에 의해 부과됩니다.

시스템이 FIPS 모드일 때 `java.security` 파일은 FIPS가 활성화된 보안 공급자를 사용하도록 변경되므로 추가 구성이 필요하지 않습니다. 또한 PKCS12 키스토어에서는 keytool 명령어를 사용하여 PBE(password-based encryption, 패스워드 기반 암호화) 키를 간단히 저장할 수 있으므로, Keycloak KeyStore Vault 및/또는 KeyStore Config Source에 구성 속성을 저장하는 데 이상적입니다. 자세한 내용은 [Keycloak 구성하기](https://www.keycloak.org/server/configuration) 및 [볼트 사용하기](https://www.keycloak.org/server/vault)를 참조하십시오.

### BCFKS 키스토어

BCFKS 키스토어를 생성하려면 BouncyCastle FIPS 라이브러리와 커스텀 보안 파일이 필요합니다.

먼저 `/tmp/kc.keystore-create.java.security`와 같은 헬퍼 파일을 만들 수 있습니다. 파일 내용에는 다음 속성만 있으면 됩니다:

```
securerandom.strongAlgorithms=PKCS11:SunPKCS11-NSS-FIPS
```

다음으로 아래와 같은 명령어를 입력하여 키스토어를 생성합니다:

```bash
keytool -keystore $KEYCLOAK_HOME/conf/server.keystore \
  -storetype bcfks \
  -providername BCFIPS \
  -providerclass org.bouncycastle.jcajce.provider.BouncyCastleFipsProvider \
  -provider org.bouncycastle.jcajce.provider.BouncyCastleFipsProvider \
  -providerpath $KEYCLOAK_HOME/providers/bc-fips-*.jar \
  -alias localhost \
  -genkeypair -sigalg SHA512withRSA -keyalg RSA -storepass passwordpassword \
  -dname CN=localhost -keypass passwordpassword \
  -J-Djava.security.properties=/tmp/kc.keystore-create.java.security
```

> **경고(WARNING):** 자체 서명(self-signed) 인증서는 데모 목적으로만 사용하며, 프로덕션 환경으로 이동할 때는 이 인증서를 적절한 인증서로 교체하십시오.

`bcfks` 유형의 키스토어/트러스트스토어에 대한 다른 모든 조작을 수행할 때도 유사한 옵션이 필요합니다.

## 서버 실행

**BCFIPS를 비승인 모드로 서버를 실행하려면 다음 명령어를 입력하십시오**

```bash
bin/kc.[sh|bat] start --features=fips --hostname=localhost --https-key-store-password=passwordpassword --log-level=INFO,org.keycloak.common.crypto:TRACE,org.keycloak.crypto:TRACE
```

> **참고(NOTE):** 비승인 모드에서는 기본 키스토어 유형(및 기본 트러스트스토어 유형)이 PKCS12입니다. 따라서 위에서 설명한 대로 BCFKS 키스토어를 생성한 경우, `--https-key-store-type=bcfks` 명령어도 사용해야 합니다. 트러스트스토어를 사용하려면 트러스트스토어에도 유사한 명령어가 필요할 수 있습니다.

> **참고(NOTE):** 모든 것이 예상대로 작동하면 프로덕션에서 로깅을 비활성화할 수 있습니다.

## 엄격 모드(Strict mode)

`fips-mode` 옵션이 있으며, `fips` 기능이 활성화되면 자동으로 `non-strict`로 설정됩니다. 이는 BCFIPS를 "비승인 모드(non-approved mode)"로 실행함을 의미합니다. 더 안전한 대안은 `--features=fips --fips-mode=strict`를 사용하는 것으로, 이 경우 BouncyCastle FIPS는 "승인 모드(approved mode)"를 사용합니다. 이 옵션을 사용하면 암호화 및 보안 알고리즘에 더 엄격한 보안 요구 사항이 적용됩니다.

> **참고(NOTE):** 엄격 모드에서는 기본 키스토어 유형(및 기본 트러스트스토어 유형)이 BCFKS입니다. 다른 키스토어 유형을 사용하려면 적절한 유형과 함께 `--https-key-store-type` 옵션을 사용해야 합니다. 트러스트스토어를 사용하려면 트러스트스토어에도 유사한 명령어가 필요할 수 있습니다.

서버 시작 시 시작 로그에 다음과 같이 `Approved Mode`에 대한 메모와 함께 `KC` 공급자가 포함되어 있는지 확인할 수 있습니다:

```
FIPS1402Provider created: KC(BCFIPS version 2.0102 Approved Mode, FIPS-JVM: enabled)
```

### 엄격 모드에서의 암호화 제한 사항

- 앞의 섹션에서 언급했듯이, 엄격 모드는 `pkcs12` 키스토어와 함께 작동하지 않을 수 있습니다. 앞서 언급한 대로 다른 키스토어(예: `bcfks`)를 사용해야 합니다. 또한 엄격 모드 사용 시 Keycloak에서 `jks`와 `pkcs12` 키스토어가 지원되지 않습니다. 예를 들어 관리자 콘솔에서 OIDC 또는 SAML 클라이언트의 키스토어를 가져오거나 생성하는 경우, 또는 영역 키(realm keys)의 `java-keystore` 공급자에서도 해당됩니다.

- 사용자 비밀번호는 14자 이상이어야 합니다. Keycloak은 기본적으로 PBKDF2 기반 패스워드 인코딩을 사용합니다. BCFIPS 승인 모드에서는 PBKDF2 알고리즘으로 패스워드가 최소 112비트(실질적으로 14자) 이상이어야 합니다. 짧은 비밀번호를 허용하려면 SPI `password-hashing`의 `pbkdf2-sha512` 공급자의 `max-padding-length` 속성을 14로 설정하여 이 알고리즘으로 생성된 해시를 검증할 때 추가 패딩을 제공하십시오. 이 설정은 이전에 저장된 비밀번호와도 하위 호환됩니다. 예를 들어 사용자 데이터베이스가 비-FIPS 환경에 있고 짧은 비밀번호를 사용하는 경우, BCFIPS 승인 모드의 Keycloak으로 이를 검증하면 비밀번호가 작동합니다. 따라서 서버 시작 시 다음과 같은 옵션을 사용할 수 있습니다:

```
--spi-password-hashing--pbkdf2-sha512--max-padding-length=14
```

> **참고(NOTE):** 위 옵션을 사용해도 FIPS 준수가 깨지지 않습니다. 하지만 더 긴 비밀번호가 어떤 경우에도 모범 사례임을 유의하십시오. 예를 들어 현대 브라우저에 의해 자동 생성된 비밀번호는 14자보다 길기 때문에 이 요구 사항을 충족합니다. max-padding-length 옵션을 생략하려면 영역(realm)의 비밀번호 정책을 최소 14자 이상으로 설정할 수 있습니다.

> **참고(NOTE):** Keycloak 24 이전 버전에서 마이그레이션하거나, 기본 해싱 알고리즘을 재정의하도록 비밀번호 정책을 명시적으로 설정한 경우, 일부 사용자가 `pbkdf2-sha256`과 같은 이전 알고리즘을 사용할 수 있습니다. 이 경우 `--spi-password-hashing--pbkdf2-sha256--max-padding-length=14` 옵션을 추가하여 이전 `pbkdf2-sha256`으로 해시된 비밀번호를 가진 사용자가 로그인할 수 있도록 고려하십시오. 해당 사용자의 비밀번호가 14자 미만일 수 있기 때문입니다.

- 1024비트 RSA 키는 작동하지 않습니다(최소 2048비트). 이는 Keycloak 영역 자체에서 사용하는 키(관리자 콘솔의 `Keys` 탭에 있는 영역 키)뿐만 아니라 클라이언트 키와 IDP 키에도 적용됩니다.

- HMAC SHA-XXX 키는 최소 112비트(또는 14자 이상)이어야 합니다. 예를 들어 클라이언트 인증 방식으로 `Signed JWT with Client Secret`(또는 OIDC 표기법의 `client-secret-jwt`)을 사용하는 OIDC 클라이언트를 사용하는 경우, 클라이언트 시크릿은 14자 이상이어야 합니다. 보안을 위해 Keycloak 서버에서 생성한 클라이언트 시크릿을 사용하는 것이 권장되며, 이는 항상 이 요구 사항을 충족합니다.

- bc-fips 버전 1.0.2.4는 PKCS 1.5 RSA 암호화의 전환 기간 종료를 처리합니다. 따라서 알고리즘 `RSA1_5`을 사용하는 JSON 웹 암호화(JWE, JSON Web Encryption)는 엄격 모드에서 기본적으로 허용되지 않습니다(BC는 현재 하위 호환성 옵션으로 시스템 속성 `-Dorg.bouncycastle.rsa.allow_pkcs15_enc=true`를 제공합니다). `RSA-OAEP`와 `RSA-OAEP-256`은 이전과 같이 여전히 사용 가능합니다.

## 기타 제한 사항

SAML이 작동하려면 보안 공급자에 `XMLDSig` 보안 공급자가 있는지 확인하십시오. Kerberos가 작동하려면 `SunJGSS` 보안 공급자가 있는지 확인하십시오. OpenJDK 21을 사용하는 FIPS 활성화 RHEL 9에서는 `XMLDSig` 보안 공급자가 기본적으로 `java.security`에 이미 활성화되어 있을 수 있으며, 최신 OpenJDK 17에서도 마찬가지입니다. 하지만 이전 OpenJDK 17에서는 기본적으로 활성화되어 있지 않을 수 있어 SAML이 실질적으로 작동하지 않을 수 있습니다.

SAML이 작동하도록 하려면 `JAVA_HOME/conf/security/java.security`의 fips 공급자 목록에 공급자를 수동으로 추가할 수 있습니다. 예를 들어 FIPS 보안 공급자에 아직 없는 경우 다음과 같은 줄을 추가하십시오:

```
fips.provider.7=XMLDSig
```

이 보안 공급자를 추가하면 잘 작동합니다. 실제로 FIPS 준수이며 OpenJDK 21과 최신 버전의 OpenJDK 17에는 기본적으로 추가되어 있습니다. 자세한 내용은 [bugzilla](https://bugzilla.redhat.com/show_bug.cgi?id=1940064)를 참조하십시오.

> **참고(NOTE):** `JAVA_HOME/conf/security/java.security`를 살펴보고 여기에 구성된 모든 공급자를 확인하고 번호가 일치하는지 확인하는 것이 좋습니다. 다시 말해, `fips.provider.7`은 이 파일에 `fips.provider.N` 접두사가 붙은 공급자가 이미 6개 구성되어 있다고 가정합니다.

Java 내부의 `java.security` 파일을 편집하지 않으려면 커스텀 java 보안 파일(예: `kc.java.security`)을 만들고 XMLDSig 공급자를 해당 파일에 추가하는 단일 속성만 추가할 수 있습니다. 그런 다음 이 속성 파일을 첨부하여 Keycloak 서버를 시작하십시오:

```
-Djava.security.properties=/location/to/your/file/kc.java.security
```

Kerberos/SPNEGO의 경우, `SunJGSS` 보안 공급자는 아직 완전히 FIPS 준수가 아닙니다. 따라서 FIPS를 준수하려면 보안 공급자 목록에 추가하지 않는 것이 좋습니다. `KERBEROS` 기능은 FIPS 플랫폼에서 실행되고 보안 공급자를 사용할 수 없는 경우 Keycloak에서 기본적으로 비활성화됩니다. 자세한 내용은 [bugzilla](https://bugzilla.redhat.com/show_bug.cgi?id=2051628)를 참조하십시오.

## FIPS 호스트에서 CLI 실행

클라이언트 등록 CLI(`kcreg.sh|bat` 스크립트) 또는 관리자 CLI(`kcadm.sh|bat` 스크립트)를 실행하려면, CLI도 일반 BouncyCastle 의존성 대신 BouncyCastle FIPS 의존성을 사용해야 합니다. 이를 위해 jar 파일을 CLI 라이브러리 폴더에 복사하면 됩니다. CLI 도구는 해당 BCFIPS jar가 있는 것을 감지하면 자동으로 일반 BC 대신 BCFIPS 의존성을 사용합니다(사용되는 버전은 위 내용 참조). 예를 들어 CLI를 실행하기 전에 다음과 같은 명령어를 사용하십시오:

```
cp $KEYCLOAK_HOME/providers/bc-fips-*.jar $KEYCLOAK_HOME/bin/client/lib/
cp $KEYCLOAK_HOME/providers/bctls-fips-*.jar $KEYCLOAK_HOME/bin/client/lib/
cp $KEYCLOAK_HOME/providers/bcutil-fips-*.jar $KEYCLOAK_HOME/bin/client/lib/
```

> **참고(NOTE):** CLI에서 BCFKS 트러스트스토어/키스토어를 사용하려고 하면, 이 트러스트스토어가 기본 java 키스토어 유형이 아니기 때문에 문제가 발생할 수 있습니다. java 보안 속성에서 기본값으로 지정하는 것이 좋습니다. 예를 들어 kcadm|kcreg 클라이언트로 작업을 수행하기 전에 unix 기반 시스템에서 다음 명령어를 실행하십시오:

```
echo "keystore.type=bcfks
fips.keystore.type=bcfks" > /tmp/kcadm.java.security
export KC_OPTS="-Djava.security.properties=/tmp/kcadm.java.security"
```

## 컨테이너에서 FIPS 모드의 Keycloak 서버

컨테이너 내에서 FIPS 모드의 Keycloak을 실행하려면 "호스트"도 FIPS 모드를 사용해야 합니다. 그러면 컨테이너가 상위 호스트로부터 FIPS 모드를 "상속"합니다. 자세한 내용은 RHEL 문서의 [이 섹션](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/security_hardening/using-the-system-wide-cryptographic-policies_security-hardening#enabling-fips-mode-in-a-container_using-the-system-wide-cryptographic-policies)을 참조하십시오.

Keycloak 컨테이너 이미지는 FIPS 모드의 호스트에서 실행될 때 자동으로 fips 모드가 됩니다. 그러나 Keycloak 컨테이너가 시작될 때 BCFIPS jar(BC jar 대신)와 적절한 옵션을 사용하는지 확인하십시오.

이와 관련하여 [컨테이너에서 Keycloak 실행하기](https://www.keycloak.org/server/containers)에서 설명한 대로 자체 컨테이너 이미지를 빌드하고 BCFIPS 등을 사용하도록 조정하는 것이 가장 좋습니다.

예를 들어 현재 디렉토리에서 `files` 하위 디렉토리를 만들고 다음을 추가할 수 있습니다:

- 위에서 설명한 BC FIPS jar 파일
- 커스텀 키스토어 파일 - 예: `keycloak-fips.keystore.bcfks`
- SAML용 공급자가 추가된 보안 파일 `kc.java.security` (OpenJDK 21 또는 최신 OpenJDK 17에서는 필요하지 않음)

그런 다음 현재 디렉토리에 다음과 유사한 `Containerfile`을 만드십시오:

Containerfile:
```dockerfile
FROM quay.io/keycloak/keycloak:latest as builder

ADD files /tmp/files/

WORKDIR /opt/keycloak
RUN cp /tmp/files/*.jar /opt/keycloak/providers/
RUN cp /tmp/files/keycloak-fips.keystore.* /opt/keycloak/conf/server.keystore
RUN cp /tmp/files/kc.java.security /opt/keycloak/conf/

RUN /opt/keycloak/bin/kc.sh build --features=fips --fips-mode=strict

FROM quay.io/keycloak/keycloak:latest
COPY --from=builder /opt/keycloak/ /opt/keycloak/

ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]
```

그런 다음 [컨테이너에서 Keycloak 실행하기](https://www.keycloak.org/server/containers)에서 설명한 대로 FIPS를 최적화된 Docker 이미지로 빌드하고 시작하십시오. 이 단계에서는 이미지 시작 시 위에서 설명한 인수를 사용해야 합니다.

## 비-FIPS 환경에서 마이그레이션

이전에 비-fips 환경에서 Keycloak을 사용했던 경우, 데이터를 포함하여 FIPS 환경으로 마이그레이션할 수 있습니다. 그러나 이전 섹션에서 언급한 것처럼 제한 사항 및 고려 사항이 존재합니다:

- Keycloak 25부터 비밀번호 해싱의 기본 알고리즘은 `argon2`입니다. 그러나 이 알고리즘은 FIPS 140-2를 지원하지 않습니다. 즉, 사용자가 `argon2`로 비밀번호를 해시한 경우 FIPS 환경으로 전환 후 로그인할 수 없습니다. FIPS 환경으로 마이그레이션할 계획이라면 처음부터(사용자가 생성되기 전에) 영역의 비밀번호 정책을 설정하고 기본 알고리즘을 FIPS 준수인 `pbkdf2-sha512`로 재정의하는 것을 고려하십시오. 이 전략은 FIPS 환경으로의 마이그레이션을 원활하게 합니다. 그렇지 않고 사용자가 이미 `argon2` 비밀번호를 사용 중인 경우, FIPS 환경으로 마이그레이션한 후 사용자에게 비밀번호를 재설정하도록 요청하십시오. 예를 들어 "비밀번호를 잊으셨나요?"를 사용하도록 안내하거나 모든 사용자에게 비밀번호 재설정 이메일을 발송하십시오.

- 키스토어에 의존하는 모든 Keycloak 기능이 지원되는 키스토어 유형만 사용하는지 확인하십시오. 이는 엄격 또는 비엄격 모드 사용 여부에 따라 다릅니다.

- Kerberos 인증이 작동하지 않을 수 있습니다. 인증 흐름이 `Kerberos` 인증자를 사용하는 경우, FIPS 환경으로 마이그레이션할 때 이 인증자가 자동으로 `DISABLED`로 전환됩니다. FIPS 환경으로 전환하기 전에 영역에서 `Kerberos` 사용자 스토리지 공급자를 제거하고 LDAP 공급자에서 `Kerberos` 관련 기능을 비활성화하는 것이 권장됩니다.

위의 요구 사항 외에도 FIPS 엄격 모드로 전환하기 전에 다음을 확인하십시오:

- 키(예: 영역 또는 클라이언트 키)에 의존하는 모든 Keycloak 기능이 최소 2048비트 이상의 RSA 키를 사용하는지 확인하십시오.
- `Signed JWT with Client Secret`을 사용하는 클라이언트가 14자 이상의 시크릿을 사용하는지 확인하십시오(이상적으로는 생성된 시크릿 사용).
- 앞서 설명한 비밀번호 길이 제한. 사용자의 비밀번호가 14자 미만인 경우, 앞서 언급한 대로 PBKDF2 공급자의 max padding length를 14로 설정하여 서버를 시작해야 합니다. 이 옵션을 피하려면 새 환경에서 첫 번째 인증 시 모든 사용자에게 비밀번호를 재설정하도록 요청할 수 있습니다(예: `비밀번호를 잊으셨나요?` 링크 사용).

## 비-FIPS 시스템에서의 Keycloak FIPS 모드

Keycloak은 FIPS가 활성화된 RHEL 8 시스템 및 `ubi8` 이미지에서 지원 및 테스트됩니다. RHEL 9(및 `ubi9` 이미지)에서도 지원됩니다. 비-RHEL 호환 플랫폼이나 FIPS가 활성화되지 않은 플랫폼에서 실행하는 경우 FIPS 준수를 엄격하게 보장할 수 없으며 공식적으로 지원할 수 없습니다.

그럼에도 그러한 시스템에서 Keycloak을 실행해야 한다면, `java.security` 파일에 구성된 보안 공급자를 최소한 업데이트할 수 있습니다. 이 업데이트는 FIPS 준수에 해당하지 않지만, 최소한 설정이 그에 가깝습니다. 앞서 설명한 대로 재정의된 보안 공급자 목록만 포함된 커스텀 보안 파일을 제공하여 수행할 수 있습니다. 권장 공급자 목록은 [OpenJDK 21 문서](https://access.redhat.com/documentation/en-us/red_hat_build_of_openjdk/21/html/configuring_red_hat_build_of_openjdk_21_on_rhel_with_fips)를 참조하십시오.

시작 시 Keycloak 서버 로그를 확인하여 올바른 보안 공급자가 사용되고 있는지 확인할 수 있습니다. 앞의 Keycloak 시작 명령어에서 설명한 대로 암호화 관련 Keycloak 패키지에 대한 TRACE 로깅이 활성화되어 있어야 합니다.
