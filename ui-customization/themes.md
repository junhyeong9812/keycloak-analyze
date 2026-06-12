---
source: https://www.keycloak.org/ui-customization/themes
keycloak_version: 26.6.2
translated: 2026-06-03
category: ui-customization
---

# 테마 사용하기
> 원문 제목(EN): Working with themes
> 원문: https://www.keycloak.org/ui-customization/themes

Keycloak은 웹 페이지와 이메일에 대한 테마(theme) 지원을 제공합니다. 이를 통해 최종 사용자 대면 페이지의 모양과 느낌을 커스터마이즈하여 애플리케이션과 통합할 수 있습니다.

![로그인 페이지 - sunrise 예제 테마](https://www.keycloak.org/resources/images/guides/ui-customization/login-sunrise.png)

*sunrise 예제 테마가 적용된 로그인 페이지*

## 테마 유형

테마는 Keycloak의 다양한 측면을 커스터마이즈하기 위해 하나 이상의 유형을 제공할 수 있습니다. 사용 가능한 유형은 다음과 같습니다:

- Account - 계정 콘솔(Account Console)
- Admin - 관리 콘솔(Admin Console)
- Email - 이메일
- Login - 로그인 폼
- Welcome - 환영 페이지

## 테마 구성하기

welcome를 제외한 모든 테마 유형은 관리 콘솔(Admin Console)을 통해 구성됩니다.

**절차**

1. 관리 콘솔에 로그인합니다.
2. 왼쪽 상단 드롭다운 박스에서 해당 렐름(realm)을 선택합니다.
3. 메뉴에서 **Realm Settings**를 클릭합니다.
4. **Themes** 탭을 클릭합니다.

   > **참고(NOTE):** `master` 관리 콘솔의 테마를 설정하려면 `master` 렐름의 Admin Console 테마를 설정해야 합니다.

5. 관리 콘솔의 변경 사항을 확인하려면 페이지를 새로 고칩니다.
6. `spi-theme--welcome-theme` 옵션을 사용하여 welcome 테마를 변경합니다.
7. 예시:

   ```bash
   bin/kc.[sh|bat] start --spi-theme--welcome-theme=custom-theme
   ```

## 기본 테마

Keycloak은 서버 배포판 내부의 JAR 파일 `keycloak-themes-{project_versionMvn}.jar`에 기본 테마가 번들로 제공됩니다.
서버의 루트 `themes` 디렉터리에는 기본적으로 테마가 포함되어 있지 않지만, 기본 테마에 대한 추가 세부 정보가 담긴 README 파일이 있습니다.
업그레이드를 단순화하기 위해 번들된 테마를 직접 편집하지 마십시오. 대신 번들된 테마 중 하나를 확장하는 고유한 테마를 만드세요.

## 테마 만들기

테마는 다음으로 구성됩니다:

- HTML 템플릿([Freemarker Templates](https://freemarker.apache.org/))
- 이미지
- 메시지 번들(message bundles)
- 스타일시트
- 스크립트
- 테마 속성(theme properties)

모든 페이지를 교체할 계획이 아니라면 다른 테마를 확장해야 합니다. 대부분의 경우 기존 테마를 확장하고자 할 것입니다. 또는 관리 콘솔이나 계정 콘솔의 고유한 구현을 제공하려는 경우에는 `base` 테마를 확장하는 것을 고려하세요. `base` 테마는 메시지 번들로 구성되어 있으므로, 이러한 구현은 처음부터 시작해야 하며 메인 `index.ftl` Freemarker 템플릿의 구현을 포함해야 하지만, 메시지 번들의 기존 번역을 활용할 수 있습니다.

테마를 확장할 때 개별 리소스(템플릿, 스타일시트 등)를 재정의할 수 있습니다. HTML 템플릿을 재정의하기로 결정한 경우, 새 버전으로 업그레이드할 때 커스텀 템플릿을 업데이트해야 할 수도 있음을 염두에 두십시오.

테마를 만드는 동안 캐싱을 비활성화하면 Keycloak을 재시작하지 않고도 `themes` 디렉터리에서 직접 테마 리소스를 편집할 수 있어 편리합니다.

**절차**

1. 다음 옵션으로 Keycloak을 실행합니다:

   ```bash
   bin/kc.[sh|bat] start --spi-theme--static-max-age=-1 --spi-theme--cache-themes=false --spi-theme--cache-templates=false
   ```

2. `themes` 디렉터리 안에 디렉터리를 만듭니다.

   디렉터리 이름이 테마 이름이 됩니다. 예를 들어 `mytheme`이라는 테마를 만들려면 `themes/mytheme` 디렉터리를 만드세요.

3. 테마 디렉터리 안에 테마가 제공할 각 유형에 대한 디렉터리를 만듭니다.

   예를 들어, `mytheme` 테마에 login 유형을 추가하려면 `themes/mytheme/login` 디렉터리를 만드세요.

4. 각 유형에 대해 테마의 일부 설정을 지정할 수 있는 `theme.properties` 파일을 만듭니다.

   예를 들어, `themes/mytheme/login` 테마가 `base` 테마를 확장하고 일부 공통 리소스를 가져오도록 구성하려면, `themes/mytheme/login/theme.properties` 파일을 다음 내용으로 만드세요:

   ```
   parent=base
   import=common/keycloak
   ```

   이제 login 유형을 지원하는 테마가 만들어졌습니다.

5. 관리 콘솔에 로그인하여 새 테마를 확인합니다.
6. 해당 렐름을 선택합니다.
7. 메뉴에서 **Realm Settings**를 클릭합니다.
8. **Themes** 탭을 클릭합니다.
9. **Login Theme**에서 **mytheme**을 선택하고 **Save**를 클릭합니다.
10. 렐름의 로그인 페이지를 엽니다.

    애플리케이션을 통해 로그인하거나 계정 콘솔(`/realms/{realm-name}/account`)을 열어 확인할 수 있습니다.

11. 부모 테마 변경 효과를 보려면 `theme.properties`에서 `parent=keycloak`으로 설정하고 로그인 페이지를 새로 고칩니다.

> **참고(NOTE):** 캐싱은 성능에 큰 영향을 미치므로 프로덕션 환경에서는 반드시 다시 활성화하십시오.

> **참고(NOTE):** 테마 캐시의 내용을 수동으로 삭제하려면 서버 배포판의 `data/tmp/kc-gzip-cache` 디렉터리를 삭제하면 됩니다.
> 예를 들어, 이전 서버 실행에서 테마 캐싱을 비활성화하지 않은 채 커스텀 프로바이더나 커스텀 테마를 다시 배포한 경우에 유용합니다.

### 테마 속성

테마 속성은 테마 디렉터리의 `<THEME TYPE>/theme.properties` 파일에 설정됩니다.

- `parent` - 확장할 부모 테마
- `import` - 다른 테마에서 리소스를 가져옴
- `abstract` - 이 속성이 있고 `true`일 경우, 해당 테마는 다른 확장의 기반으로만 사용되며 관리 콘솔의 렐름 테마 페이지에서 선택할 수 없도록 표시됩니다. 이 가이드에 설명된 `base` 테마가 그 예입니다.
- `common` - 공통 리소스 경로를 재정의합니다. 지정하지 않으면 기본값은 `common/keycloak`입니다. 이 값은 Freemarker 템플릿에서 일반적으로 사용되는 `${url.resourcesCommonPath}`와 `${url.resourcesCommonUrl}`의 접미사 값으로 사용됩니다. `${url.resourcesCommonPath}`는 경로만 반환하는 반면, `${url.resourcesCommonUrl}`은 이메일 템플릿에 필요한 스킴과 호스트를 포함한 전체 URL을 반환합니다.
- `styles` - 포함할 스타일의 공백으로 구분된 목록
- `locales` - 지원되는 로케일(locale)의 쉼표로 구분된 목록
- `contentHashPattern` - 파일 이름의 일부로 콘텐츠 해시가 포함된 테마 내 파일 경로의 정규식 패턴. 콘텐츠 해시는 보통 파일 내용의 약식 해시입니다. 해시는 파일 내용이 변경될 때 바뀌며, 보통 JavaScript 애플리케이션 번들링 프로세스를 통해 생성됩니다.

특정 요소 유형에 사용되는 CSS 클래스를 변경하는 데 사용할 수 있는 속성 목록이 있습니다. 이러한 속성 목록은 keycloak 테마의 해당 유형에 있는 theme.properties 파일(`themes/keycloak/<THEME TYPE>/theme.properties`)을 참조하십시오.

커스텀 속성을 추가하고 커스텀 템플릿에서 사용할 수도 있습니다.

그렇게 할 때, 다음 형식을 사용하여 시스템 속성이나 환경 변수를 대입할 수 있습니다:

- `${some.system.property}` - 시스템 속성용
- `${env.ENV_VAR}` - 환경 변수용

시스템 속성이나 환경 변수를 찾을 수 없는 경우를 위해 `${foo\:defaultValue}` 형식으로 기본값을 제공할 수도 있습니다.

> **참고(NOTE):** 기본값이 제공되지 않고 해당하는 시스템 속성이나 환경 변수가 없으면 아무것도 대체되지 않으며 템플릿에 해당 형식 그대로 남게 됩니다.

가능한 예시는 다음과 같습니다:

```properties
javaVersion=${java.version}

unixHome=${env.HOME:Unix home not found}
windowsHome=${env.HOMEPATH:Windows home not found}
```

### 테마에 스타일시트 추가하기

테마에 하나 이상의 스타일시트를 추가할 수 있습니다.

**절차**

1. 테마의 `<THEME TYPE>/resources/css` 디렉터리에 파일을 만듭니다.
2. 이 파일을 `theme.properties`의 `styles` 속성에 추가합니다.

   예를 들어, `mytheme`에 `styles.css`를 추가하려면, 다음 내용으로 `themes/mytheme/login/resources/css/styles.css`를 만드세요:

   ```css
   .login-pf body {
       background: DimGrey none;
   }
   ```

3. `themes/mytheme/login/theme.properties`를 편집하고 다음을 추가합니다:

   ```
   styles=css/styles.css
   ```

4. 변경 사항을 확인하려면 렐름의 로그인 페이지를 엽니다.

   커스텀 스타일시트의 스타일만 적용되는 것을 확인할 수 있습니다.

5. 부모 테마의 스타일을 포함하려면 해당 테마에서 스타일을 불러오세요. `themes/mytheme/login/theme.properties`를 편집하고 `styles`를 다음으로 변경합니다:

   ```
   styles=css/login.css css/styles.css
   ```

   > **참고(NOTE):** 부모 스타일시트의 스타일을 재정의하려면, 사용자 스타일시트가 목록의 마지막에 위치하도록 하십시오.

### 테마에 스크립트 추가하기

테마에 하나 이상의 스크립트를 추가할 수 있습니다.

**절차**

1. 테마의 `<THEME TYPE>/resources/js` 디렉터리에 파일을 만듭니다.
2. `theme.properties`의 `scripts` 속성에 파일을 추가합니다.

   예를 들어, `mytheme`에 `script.js`를 추가하려면, 다음 내용으로 `themes/mytheme/login/resources/js/script.js`를 만드세요:

   ```javascript
   alert('Hello');
   ```

   그런 다음 `themes/mytheme/login/theme.properties`를 편집하고 다음을 추가합니다:

   ```
   scripts=js/script.js
   ```

### 테마에 이미지 추가하기

테마에서 이미지를 사용할 수 있도록 하려면 테마의 `<THEME TYPE>/resources/img` 디렉터리에 이미지를 추가하세요. 이미지는 스타일시트나 HTML 템플릿에서 직접 사용할 수 있습니다.

예를 들어, `mytheme`에 이미지를 추가하려면 `themes/mytheme/login/resources/img/image.jpg`에 이미지를 복사하세요.

그런 다음 커스텀 스타일시트에서 다음과 같이 이미지를 사용할 수 있습니다:

```css
body {
    background-image: url('../img/image.jpg');
    background-size: cover;
}
```

또는 HTML 템플릿에서 직접 사용하려면 커스텀 HTML 템플릿에 다음을 추가하세요:

```html
<img src="${url.resourcesPath}/img/image.jpg" alt="My image description">
```

### 로그인 테마에 커스텀 푸터 추가하기

커스텀 푸터를 사용하려면 커스텀 로그인 테마에 원하는 내용으로 `footer.ftl` 파일을 만드세요.

커스텀 `footer.ftl`의 예시는 다음과 같습니다:

```
<#macro content>
<#-- footer at the end of the login box -->
<div>
    <ul id="kc-login-footer-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</div>
</#macro>
```

### 이메일 테마에 이미지 추가하기

테마에서 이미지를 사용할 수 있도록 하려면 테마의 `<THEME TYPE>/email/resources/img` 디렉터리에 이미지를 추가하세요. 이미지는 HTML 템플릿에서 직접 사용할 수 있습니다.

예를 들어, `mytheme`에 이미지를 추가하려면 `themes/mytheme/email/resources/img/logo.jpg`에 이미지를 복사하세요.

HTML 템플릿에서 직접 사용하려면 커스텀 HTML 템플릿에 다음을 추가하세요:

```html
<img src="${url.resourcesUrl}/img/image.jpg" alt="My image description">
```

이메일 템플릿에서 공통 테마 리소스의 이미지를 참조하려면, 이메일 클라이언트에 필요한 전체 URL(스킴과 호스트 포함)을 제공하는 `url.resourcesCommonUrl`을 사용하세요:

```html
<img src="${url.resourcesCommonUrl}/img/logo.png" alt="My logo">
```

> **참고(NOTE):** 이메일 클라이언트는 상대 경로를 확인할 수 없으므로 이미지에 절대 URL이 필요합니다. 이메일 템플릿에서는 `Path` 상대어(`url.resourcesCommonPath`, `url.resourcesPath`) 대신 `url.resourcesCommonUrl` 또는 `url.resourcesUrl`을 사용하십시오.

### 커스텀 아이덴티티 프로바이더 아이콘 추가하기

Keycloak은 로그인 화면에 표시되는 커스텀 아이덴티티 프로바이더(Identity Provider)의 아이콘 추가를 지원합니다.

**절차**

1. 로그인 `theme.properties` 파일(예: `themes/mytheme/login/theme.properties`)에 `kcLogoIdP-<alias>` 키 패턴으로 아이콘 클래스를 정의합니다.
2. `myProvider` 별칭을 가진 아이덴티티 프로바이더의 경우, 커스텀 테마의 `theme.properties` 파일에 다음과 같이 한 줄을 추가할 수 있습니다:

   ```
   kcLogoIdP-myProvider = fa fa-lock
   ```

모든 아이콘은 PatternFly4 공식 웹사이트에서 사용할 수 있습니다.
소셜 프로바이더의 아이콘은 `base` 로그인 테마 속성(`themes/keycloak/login/theme.properties`)에 이미 정의되어 있으며, 참고용으로 활용할 수 있습니다.

### 커스텀 HTML 템플릿 만들기

Keycloak은 HTML을 생성하고 페이지를 렌더링하기 위해 [Apache Freemarker](https://freemarker.apache.org/) 템플릿을 사용합니다.

페이지 렌더링 방식을 완전히 변경하는 커스텀 템플릿을 만들 수도 있지만, 가능한 한 내장 템플릿을 활용하는 것을 권장합니다. 그 이유는 다음과 같습니다:

- 업그레이드 시, 원본 템플릿에 대한 변경 사항을 적용하기 위해 커스텀 템플릿을 업데이트해야 할 수 있습니다.
- 테마에 [CSS 스타일 구성](#테마에-스타일시트-추가하기)을 통해 UI 디자인 표준 및 지침에 맞게 UI를 조정할 수 있습니다.
- [사용자 프로필(User Profile)](https://www.keycloak.org/docs/latest/server_admin/#user-profile)을 통해 커스텀 사용자 속성을 지원하고 렌더링 방식을 구성할 수 있습니다.

대부분의 경우 Keycloak을 요구에 맞게 조정하기 위해 템플릿을 변경할 필요가 없지만, `<THEME TYPE>/<TEMPLATE>.ftl`을 만들어 자신의 테마에서 개별 템플릿을 재정의할 수 있습니다.
관리 콘솔과 계정 콘솔은 애플리케이션 렌더링에 단일 템플릿 `index.ftl`을 사용합니다.

다른 테마 유형의 템플릿 목록은 `$KEYCLOAK_HOME/lib/lib/main/org.keycloak.keycloak-themes-<VERSION>.jar`의 JAR 파일 내 `theme/base/<THEME_TYPE>` 디렉터리를 참조하세요.

**절차**

1. base 테마에서 자신의 테마로 템플릿을 복사합니다.
2. 필요한 수정 사항을 적용합니다.

   예를 들어, `mytheme` 테마에 커스텀 로그인 폼을 만들려면 `themes/base/login/login.ftl`을 `themes/mytheme/login`으로 복사하고 편집기에서 엽니다.

   첫 번째 줄(`<#import ...>`) 다음에 다음과 같이 `<h1>HELLO WORLD!</h1>`를 추가합니다:

   ```html
   <#import "template.ftl" as layout>
   <h1>HELLO WORLD!</h1>
   ...
   ```

3. 수정된 템플릿을 백업해 두십시오. Keycloak의 새 버전으로 업그레이드할 때 해당하는 경우 원본 템플릿의 변경 사항을 적용하기 위해 커스텀 템플릿을 업데이트해야 할 수 있습니다.

**추가 리소스**

- 템플릿 편집 방법에 대한 자세한 내용은 [FreeMarker Manual](https://freemarker.apache.org/docs/index.html)을 참조하세요.

### 이메일

이메일(예: 비밀번호 복구 이메일)의 제목과 내용을 편집하려면 테마의 `email` 유형에 메시지 번들을 추가하세요. 각 이메일에는 세 가지 메시지가 있습니다: 제목용, 일반 텍스트 본문용, HTML 본문용.

사용 가능한 모든 이메일을 확인하려면 `themes/base/email/messages/messages_en.properties`를 참조하세요.

예를 들어, `mytheme` 테마의 비밀번호 복구 이메일을 변경하려면 다음 내용으로 `themes/mytheme/email/messages/messages_en.properties`를 만드세요:

```
passwordResetSubject=My password recovery
passwordResetBody=Reset password link: {0}
passwordResetBodyHtml=<a href="{0}">Reset password</a>
```

## 테마 배포하기

테마를 Keycloak에 배포하려면 테마 디렉터리를 `themes`에 복사하거나 아카이브(archive)로 배포할 수 있습니다. 개발 중에는 테마를 `themes` 디렉터리에 복사할 수 있지만, 프로덕션 환경에서는 `archive`를 사용하는 것을 고려하세요. `archive`는 테마의 버전 관리 사본을 보관하기 쉽게 해주며, 특히 클러스터링처럼 Keycloak 인스턴스가 여러 개인 경우에 유용합니다.

> **경고(WARNING):** 테마에는 서버가 런타임에 렌더링하는 FreeMarker 템플릿이 포함되어 있으므로, 악의적인 템플릿은 Keycloak 프로세스로 코드를 실행할 수 있습니다. 신뢰할 수 있는 출처의 테마만 설치하고, `themes` 디렉터리와 `providers/` 하위의 테마 JAR에 대한 쓰기 액세스를 신뢰할 수 있는 운영자로 제한하십시오.

**절차**

1. 테마를 아카이브로 배포하려면 테마 리소스가 포함된 JAR 아카이브를 만듭니다.
2. 아카이브에 사용 가능한 테마와 각 테마가 제공하는 유형을 나열하는 `META-INF/keycloak-themes.json` 파일을 추가합니다.

   예를 들어, `mytheme` 테마에 대해 다음 내용으로 `mytheme.jar`를 만듭니다:

   - META-INF/keycloak-themes.json
   - theme/mytheme/login/theme.properties
   - theme/mytheme/login/login.ftl
   - theme/mytheme/login/resources/css/styles.css
   - theme/mytheme/login/resources/img/image.png
   - theme/mytheme/login/messages/messages_en.properties
   - theme/mytheme/email/messages/messages_en.properties

   이 경우 `META-INF/keycloak-themes.json`의 내용은 다음과 같습니다:

   ```json
   {
       "themes": [{
           "name" : "mytheme",
           "types": [ "login", "email" ]
       }]
   }
   ```

   단일 아카이브에 여러 테마가 포함될 수 있으며, 각 테마는 하나 이상의 유형을 지원할 수 있습니다.

Keycloak에 아카이브를 배포하려면 Keycloak의 `providers/` 디렉터리에 추가하고, 이미 실행 중인 경우 서버를 재시작합니다.

## 다크 모드

다크 모드(Dark Mode)는 색상 체계를 어두운 배경에 밝은 텍스트로 변경하는 기능입니다. 예를 들어, Keycloak의 관리 콘솔과 계정 콘솔처럼 PatternFly를 기반으로 하는 테마는 다크 모드를 지원합니다. 그러나 일부 테마는 다양한 이유로 다크 모드가 제대로 작동하지 않을 수 있습니다. 따라서 Keycloak에서는 관리 콘솔에서 다크 모드를 비활성화할 수 있습니다.

**다크 모드 비활성화 절차**

1. 관리 콘솔에 로그인합니다.
2. 해당 렐름을 선택합니다.
3. 메뉴에서 **Realm Settings**를 클릭합니다.
4. **Themes** 탭을 클릭합니다.
5. **Dark mode**를 선택 해제하고 **Save**를 클릭합니다.

활성화된 경우, 운영 체제 설정(예: 밝은 모드 또는 다크 모드) 또는 사용자 에이전트 설정에 따른 사용자 기본 설정을 통해 테마의 다크 변형이 적용됩니다. 비활성화된 경우, 밝은 변형만 사용됩니다. 이 설정은 다크 및 밝은 변형을 모두 지원하는 테마에만 적용됩니다. 이 기능을 지원하지 않는 테마에는 아무 영향도 없습니다.

## 테마에 대한 추가 리소스

- 더 많은 영감을 얻으려면 Keycloak에 번들된 [기본 테마](#기본-테마)를 참조하세요.
- [Keycloak Quickstarts Repository](https://github.com/keycloak/keycloak-quickstarts) - 퀵스타트 리포지토리의 `extension` 디렉터리에는 참고할 수 있는 일부 테마 예시가 포함되어 있습니다.

## 테마 SPI

다음 섹션에서는 테마를 더 세밀하게 제어하는 방법을 설명합니다.

### 테마 셀렉터(Theme selector)

기본적으로 렐름에 구성된 테마가 사용되며, 클라이언트가 로그인 테마를 재정의할 수 있는 예외가 있습니다. 이 동작은 테마 셀렉터(Theme Selector) SPI를 통해 변경할 수 있습니다.

예를 들어, 사용자 에이전트 헤더를 확인하여 데스크탑과 모바일 장치에 대해 서로 다른 테마를 선택하는 데 활용할 수 있습니다.

커스텀 테마 셀렉터를 만들려면 `ThemeSelectorProviderFactory`와 `ThemeSelectorProvider`를 구현해야 합니다.

### 테마 리소스(Theme resources)

커스텀 프로바이더를 구현할 때 추가 템플릿, 리소스, 메시지 번들을 추가해야 하는 경우가 많습니다.

사용 사례 예시로는 추가 템플릿과 리소스가 필요한 [커스텀 인증기(custom authenticator)](https://www.keycloak.org/docs/latest/server_development/index.html#_auth_spi)가 있습니다.

추가 테마 리소스를 로드하는 가장 쉬운 방법은 `theme-resources/templates`에 템플릿, `theme-resources/resources`에 리소스, `theme-resources/messages`에 메시지 번들이 포함된 JAR을 만드는 것입니다.

더 유연한 템플릿 및 리소스 로드 방법을 원한다면 ThemeResourceSPI를 통해 구현할 수 있습니다.
`ThemeResourceProviderFactory`와 `ThemeResourceProvider`를 구현하면 템플릿과 리소스를 로드하는 방법을 정확히 결정할 수 있습니다.

### 로케일 셀렉터(Locale selector)

기본적으로 로케일(locale)은 `LocaleSelectorProvider` 인터페이스를 구현하는 `DefaultLocaleSelectorProvider`를 사용하여 선택됩니다. 국제화(internationalization)가 비활성화된 경우 영어가 기본 언어입니다.

국제화가 활성화된 경우, 로케일은 [서버 관리 문서](https://www.keycloak.org/docs/latest/server_admin/#_user_locale_selection)에 설명된 로직에 따라 결정됩니다.

이 동작은 `LocaleSelectorProvider`와 `LocaleSelectorProviderFactory`를 구현하여 `LocaleSelectorSPI`를 통해 변경할 수 있습니다.

`LocaleSelectorProvider` 인터페이스에는 `RealmModel`과 nullable `UserModel`이 주어졌을 때 로케일을 반환해야 하는 `resolveLocale`이라는 단일 메서드가 있습니다. 실제 요청은 `KeycloakSession#getContext` 메서드에서 사용 가능합니다.

커스텀 구현은 기본 동작의 일부를 재사용하기 위해 `DefaultLocaleSelectorProvider`를 확장할 수 있습니다. 예를 들어, `Accept-Language` 요청 헤더를 무시하려면 커스텀 구현이 기본 프로바이더를 확장하고, `getAcceptLanguageHeaderLocale`을 재정의하여 null 값을 반환하면 됩니다. 그 결과 로케일 선택이 렐름의 기본 언어로 폴백(fall back)됩니다.

### 로케일 셀렉터에 대한 추가 리소스

- 커스텀 프로바이더 생성 및 배포에 대한 자세한 내용은 [서비스 프로바이더 인터페이스(Service Provider Interfaces)](https://www.keycloak.org/docs/latest/server_development/index.html#_providers)를 참조하세요.
