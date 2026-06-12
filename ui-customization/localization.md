---
source: https://www.keycloak.org/ui-customization/localization
keycloak_version: 26.6.2
translated: 2026-06-03
category: ui-customization
---

# 현지화(Localization)
> 원문 제목(EN): Localization
> 원문: https://www.keycloak.org/ui-customization/localization

UI의 문자열을 현지화(localize)하는 방법을 알아봅니다.

Keycloak은 모든 사용자 인터페이스에서 현지화된 텍스트를 지원합니다.

**사전 요구사항(Prerequisites)**

- Admin Console의 `Realm settings` 섹션에서 해당 렐름(realm)에 대해 국제화(internationalization)를 활성화해야 합니다. [국제화 활성화](https://www.keycloak.org/docs/latest/server_admin/#enabling-internationalization)를 참조하세요.

## 테마에서 메시지 현지화하기

템플릿의 텍스트는 메시지 번들(message bundle)에서 로드됩니다. 테마가 다른 테마를 확장(extend)할 경우, 자식 테마는 부모의 메시지 번들에서 모든 메시지를 상속합니다. 테마에 `<THEME TYPE>/messages/messages_en.properties` 파일을 추가하면 개별 메시지를 재정의(override)할 수 있습니다.

예를 들어, `mytheme`의 로그인 폼에서 `Username`을 `Your Username`으로 바꾸려면, 다음 내용으로 `themes/mytheme/login/messages/messages_en.properties` 파일을 생성합니다:

```
usernameOrEmail=Your Username
```

메시지 내에서 `{0}`, `{1}`과 같은 값은 메시지가 사용될 때 인수로 대체됩니다. 예를 들어, `Log in to {0}`의 `{0}`은 렐름 이름으로 대체됩니다.

이러한 메시지 번들의 텍스트는 UI 및 API로 관리할 수 있는 렐름별 값으로 덮어쓸 수 있습니다.

각 테마는 메시지 키 `theme.<theme-name>.<type>.description`에 로케일별 설명을 가질 수 있습니다.
예를 들어, Account Console의 `keycloak.v3` 테마에 대한 설명을 제공하려면 키 `theme.keycloak.v3.account.description`을 사용합니다.
평소와 같이, 영문 메시지가 다른 모든 언어에 대한 폴백(fallback)이 됩니다.

## 테마에 언어 추가하기

**절차(Procedure)**

1. 테마 디렉토리 안에 `<THEME TYPE>/messages/messages_<LOCALE>.properties` 파일을 생성합니다.
   `<LOCALE>`은 [ResourceBundle#getBundle](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ResourceBundle.html#getBundle(java.lang.String,java.util.Locale,java.lang.ClassLoader))의 규약을 따릅니다.

2. 이 파일을 `<THEME TYPE>/theme.properties`의 `locales` 속성에 추가합니다.
   렐름의 사용자가 특정 언어를 사용할 수 있으려면, login, account, email 테마 타입 모두가 해당 언어를 지원해야 하므로 이 세 가지 테마 타입 각각에 언어를 추가해야 합니다.

   예를 들어, `mytheme` 테마에 노르웨이어 번역을 추가하려면, 다음 내용으로 `themes/mytheme/login/messages/messages_no.properties` 파일을 생성합니다:

   ```
   usernameOrEmail=Brukernavn
   password=Passord
   ```

   메시지에 대한 번역을 생략하면, 해당 메시지는 영어로 표시됩니다.

3. `themes/mytheme/login/theme.properties`를 편집하고 다음을 추가합니다:

   ```
   locales=en,no
   ```

4. `account` 및 `email` 테마 타입에도 동일한 변경을 적용합니다. 이를 위해 `themes/mytheme/account/messages/messages_no.properties` 및 `themes/mytheme/email/messages/messages_no.properties`를 생성합니다. 이 파일들을 비워두면 영어 메시지가 표시됩니다.

5. `themes/mytheme/login/theme.properties`를 `themes/mytheme/account/theme.properties` 및 `themes/mytheme/email/theme.properties`에 복사합니다.

6. 영어 번역에 메시지를 추가하여 언어 선택기에 대한 번역을 추가합니다. `themes/mytheme/account/messages/messages_en.properties` 및 `themes/mytheme/login/messages/messages_en.properties`에 다음을 추가합니다:

   ```
   locale_no=Norsk
   ```

기본적으로 메시지 프로퍼티 파일은 UTF-8로 인코딩되어야 합니다.
Keycloak은 내용을 UTF-8로 읽을 수 없는 경우 ISO-8859-1 처리로 폴백합니다.
유니코드 문자는 Java의 [PropertyResourceBundle](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/PropertyResourceBundle.html) 문서에 설명된 대로 이스케이프할 수 있습니다.

새로운 언어 코드 `zh-Hant` 및 `zh-Hans`로의 마이그레이션을 간소화하기 위해, 클래스로더(classloader) 및 폴더 기반 테마는 이전 언어 코드 `zh-TW` 및 `zh-CN`에 대해서도 `messages_zh_Hant.properties` 및 `messages_zh_Hant.properties` 파일을 인식합니다.
`messages_zh_Hant.properties`의 항목이 `messages_zh_TW.properties`의 항목보다 우선하고, `messages_zh_Hans.properties`의 항목이 `messages_zh_CN.properties`의 항목보다 우선합니다.

**추가 리소스(Additional resources)**

- 현재 로케일이 선택되는 방식에 대한 자세한 내용은 [Locale Selector](https://www.keycloak.org/docs/latest/server_development/#_locale_selector)를 참조하세요.

## 전체 렐름에 대한 현지화 텍스트 재정의하기

렐름 전체에 적용되는 번역을 선언하는 옵션도 있습니다. 렐름 설정에서 키/값 쌍을 지정합니다. 이 방식으로 지정된 키는 테마에 배포된 키/값 쌍을 재정의합니다.

> **주의(CAUTION):** 대부분의 경우, 렐름 재정의(realm override)를 사용하는 것은 Keycloak에서 현지화를 달성하는 권장 방법이 아닙니다. 렐름의 모든 테마가 렐름 재정의로 선언된 키/값 쌍을 사용하기를 원하는지 신중하게 고려하세요.

**렐름 재정의 추가 절차(Procedure to add a realm override)**

1. Admin Console에 로그인합니다.
2. 해당 렐름을 선택합니다.
3. 메뉴에서 **Realm Settings**를 클릭합니다.
4. **Localization** 탭을 클릭합니다.
5. **Realm overrides** 서브탭을 클릭합니다.
6. 옵션 목록에서 언어를 선택합니다.
7. **Add translation**을 클릭합니다.
8. 모달 대화 상자에서 키/값 쌍을 생성합니다.

**Effective message bundles**라는 또 다른 서브탭이 있습니다. 이 서브탭은 테마, 언어, 테마 타입의 조합에 대한 키/값 쌍을 조회하는 도구를 제공합니다. 이 도구를 사용하여 렐름 재정의가 적용되었는지 테스트하고 확인할 수 있습니다.
