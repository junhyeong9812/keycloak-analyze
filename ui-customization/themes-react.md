---
source: https://www.keycloak.org/ui-customization/themes-react
keycloak_version: 26.6.2
translated: 2026-06-03
category: ui-customization
---

# npm UI 패키지 사용하기
> 원문 제목(EN): Using the npm UI packages
> 원문: https://www.keycloak.org/ui-customization/themes-react

커스터마이징(customization)에 대한 또 다른 최종적인 접근 방식은, 관리 콘솔(Admin Console)이나 계정 콘솔(Account Console)의 일부 구성 요소를 그대로 가져다가 자신의 React 애플리케이션에서 사용하는 것입니다.

이 콘솔들을 완전히 커스터마이징하려면, 앞서 언급된 React 기반의 npm 패키지를 사용할 수 있습니다.
두 가지 패키지가 제공됩니다:

- `@keycloak/keycloak-admin-ui`: 관리 콘솔의 기본 테마(base theme)입니다.
- `@keycloak/keycloak-account-ui`: 계정 콘솔의 기본 테마입니다. 두 패키지 모두 공개 npm 저장소에서 이용할 수 있습니다.

## 패키지 설치

패키지를 설치하려면 다음 명령을 실행하십시오:

```bash
pnpm install @keycloak/keycloak-account-ui
```

## 패키지 사용

이 페이지들을 사용하려면, 컴포넌트(component) 계층 구조에 `KeycloakProvider`를 추가하여 필요한 클라이언트(client), 렐름(realm), URL을 설정합니다.

```javascript
import { KeycloakProvider } from "@keycloak/keycloak-ui-shared";

//...

<KeycloakProvider environment={{
      serverBaseUrl: "http://localhost:8080",
      realm: "master",
      clientId: "security-admin-console"
  }}>
  {/* rest of you application */}
</KeycloakProvider>
```

## 페이지 번역

페이지 번역(translation)은 `i18next` 라이브러리를 사용합니다.
설정 방법은 [react-i18next 웹사이트](https://react.i18next.com/)에서 설명한 대로 구성할 수 있습니다.
제공된 번역을 사용하려면, 프로젝트에 `i18next-http-backend`를 추가하고 다음 설정을 포함하십시오:

```javascript
backend: {
  loadPath: `http://localhost:8080/resources/master/account/{lng}}`,
  parse: (data: string) => {
    const messages = JSON.parse(data);

    const result: Record<string, string> = {};
    messages.forEach((v) => (result[v.key] = v.value)); //need to convert to record
    return result;
  },
},
```

## 페이지 활용

페이지를 더 깊이 통합하는 방법을 보려면, [나만의 콘솔 만들기(Creating your own Console)](#creating-your-own-console) 챕터에서 해당 도구의 출력 결과를 참고하는 것을 권장합니다.
