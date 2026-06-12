---
source: https://www.keycloak.org/ui-customization/creating-your-own-console
keycloak_version: 26.6.2
translated: 2026-06-03
category: ui-customization
---

# 나만의 콘솔 만들기
> 원문 제목(EN): Creating your own Console
> 원문: https://www.keycloak.org/ui-customization/creating-your-own-console

관리자 콘솔(Admin Console)과 계정 콘솔(Account Console)의 자체 버전을 만드는 방법을 알아봅니다.

관리자 콘솔과 계정 콘솔은 React 기반으로 만들어져 있습니다. 이 콘솔들의 자체 버전을 만들기 위해 다음과 같은 React 기반 npm 패키지를 사용할 수 있습니다:

- `@keycloak/keycloak-admin-ui`: 관리자 콘솔의 기본 테마입니다.
- `@keycloak/keycloak-account-ui`: 계정 콘솔의 기본 테마입니다.

두 패키지 모두 공개 npm 저장소에서 사용할 수 있습니다.

이 패키지들의 목표는 개발자가 새로운 React 기반 콘솔을 만들 수 있게 하되, 새로운 버전의 Keycloak과도 계속해서 정상 동작할 수 있도록 하는 것입니다.

또한, Keycloak은 시작을 돕는 `create-keycloak-theme`이라는 도구를 제공합니다. 이 도구에 대한 전체 문서는 [여기](https://github.com/keycloak/keycloak/tree/main/js/apps/create-keycloak-theme)에서 확인할 수 있습니다.

## 시작하기

먼저, `create-keycloak-theme` 도구를 설치합니다. 여기서는 `pnpm`을 사용하지만, 일반 `npm`도 사용 가능합니다.

```bash
pnpm install -g create-keycloak-theme
```

다음으로, 이 도구를 사용하여 새 콘솔의 전체 빌드 환경을 구성합니다. 이 예시에서는 새 계정 콘솔을 만들지만, 이후 과정은 관리자 콘솔 생성에도 동일하게 적용됩니다. 관리자 콘솔을 만들 경우에는 다음 명령어에서 `-t` 파라미터만 변경하면 됩니다.

```bash
pnpm create keycloak-theme my-theme -t account
```

다음으로, npm 라이브러리를 설치합니다.

```bash
cd my-theme
pnpm install
```

이제 [Vite](https://vite.dev/guide/)를 사용하는 개발 환경을 시작합니다. 이를 통해 코드 변경 사항이 브라우저에 즉시 반영됩니다.

```bash
pnpm run dev
```

그런 다음 Keycloak 서버를 시작합니다. 서버는 자동으로 다운로드되고 시작되며 개발 환경과 연결됩니다.

```bash
pnpm run start-keycloak
```

이제 모든 준비가 완료되어 개발을 시작할 수 있습니다. 커스텀 계정 콘솔을 확인하려면 브라우저에서 http://localhost:8080/realms/master/account 으로 이동하십시오.

사용자 이름과 비밀번호는 모두 `admin`입니다. 로그인하면 새 계정 콘솔이 렌더링된 것을 볼 수 있습니다:

![custom account console](https://www.keycloak.org/resources/images/guides/ui-customization/custom-account-console.png)

**그림 1. 커스텀 계정 콘솔**

> **참고(NOTE):** 관리자 콘솔을 사용해야 하는 경우, http://localhost:8080 으로 이동하십시오.

## 새 페이지 추가하기

가장 먼저 할 일은 커스텀 계정 콘솔에 새 페이지를 추가하는 것입니다. 이미 이를 위한 템플릿인 `/src/MyPage.tsx`가 존재하는 것을 확인할 수 있습니다.

![myPage](https://www.keycloak.org/resources/images/guides/ui-customization/myPage.png)

**그림 2. MyPage.tsx**

코드에서 주목해야 할 몇 가지 부분이 있습니다. 먼저, 1번째 줄부터 시작하는 import 구문입니다:

```javascript
import {
  AccountEnvironment,
  Page,
  UserRepresentation,
  getPersonalInfo,
  savePersonalInfo,
  useAlerts,
  useEnvironment,
  usePromise,
} from "@keycloak/keycloak-account-ui";
```

이 컴포넌트와 함수들의 import는 앞서 언급한 `@keycloak/keycloak-account-ui` 라이브러리에서 가져오는 것입니다. 이 라이브러리는 새로운 버전의 Keycloak에 맞춰 최신 상태로 유지됩니다. 따라서 릴리스 간에 이 라이브러리를 신뢰할 수 있으며, 커스텀 계정 콘솔 버전이 동작을 멈출 것에 대해 걱정할 필요가 없습니다.

이 라이브러리의 전체 내보내기(export) 목록은 [소스 코드](https://github.com/keycloak/keycloak/blob/main/js/apps/account-ui/src/index.ts)를 참고하십시오.

참고로, 대신 관리자 콘솔을 만드는 경우에는 [소스 코드](https://github.com/keycloak/keycloak/blob/main/js/apps/admin-ui/src/index.ts)를 참고하십시오.

좌측 내비게이션에 `MyPage.tsx`에 대한 링크가 이미 존재하며, 이는 `myPage`로 표시됩니다. 해당 링크를 클릭하면 `MyPage.tsx`가 동작하는 것을 볼 수 있습니다. 이는 `routes.tsx` 파일에서 설정된 것입니다.

`myPage`에 대한 `routes.tsx`의 중요한 부분은 다음과 같습니다:

```javascript
import { MyPage } from "./MyPage";
```

```javascript
export const MyPageRoute: RouteObject = {
  path: "myPage",
  element: <MyPage />,
};

export const RootRoute: RouteObject = {
  path: decodeURIComponent(new URL(environment.baseUrl).pathname),
  element: <App />,
  errorElement: <>Error</>,
  children: [
    PersonalInfoRoute,
    DeviceActivityRoute,
    LinkedAccountsRoute,
    SigningInRoute,
    ApplicationsRoute,
    GroupsRoute,
    ResourcesRoute,
    MyPageRoute,
  ],
};
```

마지막으로 주목할 점은, 개발 환경에서 `MyPage.tsx`로의 내비게이션 링크가 "myPage"로 렌더링된다는 것입니다. "My Page"로 렌더링되는 것이 더 적합합니다. 다행히, 커스텀 계정 콘솔의 프로덕션 빌드를 진행하면 올바르게 렌더링됩니다. `myPage`는 런타임에 적절한 언어로 해석될 로컬라이제이션(localization) 키입니다. 영어의 키와 값을 확인하려면 `\maven-resources\theme\my-account\account\messages\messages_en.properties`에서 확인하십시오.

## 기존 페이지 수정하기

Keycloak에 이미 존재하는 계정 콘솔 페이지 중 하나를 수정하고 싶을 수 있습니다. 한 가지 방법은 이전 섹션의 방법을 사용하여 전체 페이지를 직접 다시 만드는 것입니다.

하지만 대신 Keycloak 프로젝트의 소스 코드에서 시작하고 싶을 수도 있습니다. 그 경우, 모든 페이지의 소스 코드는 Keycloak GitHub 프로젝트의 [여기](https://github.com/keycloak/keycloak/tree/main/js/apps/account-ui/src)에서 찾을 수 있습니다.

예시로, 기기 활동(Device Activity) 페이지(`DeviceActivity.tsx`)를 사용하겠습니다. 각 기기의 세부 정보를 제거하고 싶다고 가정해 봅시다. 시작 화면은 다음과 같습니다:

![device activity before](https://www.keycloak.org/resources/images/guides/ui-customization/device-activity-before.png)

**그림 3. DeviceActivity.tsx에서 표시된 세부 정보를 제거하려는 경우**

원본 소스 코드를 수정하고 `@keycloak/keycloak-account-ui`에서 제공하는 페이지를 대체해야 합니다.

먼저, [GitHub](https://github.com/keycloak/keycloak/blob/main/js/apps/account-ui/src/account-security/DeviceActivity.tsx)에서 DeviceActivity.tsx를 다운로드합니다.

그런 다음 템플릿에서 세부 정보 블록을 제거하고, 사용하지 않는 import도 제거합니다.

이 외에도 새 페이지가 커스텀 계정 콘솔에서 정상 동작하도록 하기 위해 몇 가지 추가 변경이 필요합니다.

다음 import들은 이제 `@keycloak/keycloak-account-ui` 라이브러리에서 가져오게 됩니다:

```javascript
import { deleteSession, getDevices } from "../api/methods";
import {
  ClientRepresentation,
  DeviceRepresentation,
  SessionRepresentation,
} from "../api/representations";*/
import { Page } from "../components/page/Page";
```

새로운 import 구문은 다음과 같습니다:

```javascript
import {
  AccountEnvironment,
  Page,
  usePromise,
  DeviceRepresentation,
  SessionRepresentation,
  deleteSession,
  getDevices,
  useAlerts,
  useEnvironment, // <---- ui-shared에서 이동됨
} from "@keycloak/keycloak-account-ui";
```

`useEnvironment` 함수도 이 import에 추가된 것에 유의하십시오.

마지막으로 처리해야 할 문제는 PatternFly 아이콘입니다. 이 아이콘들은 프로젝트의 다른 곳에서 참조되지 않습니다. 따라서 이를 의존성으로 추가해야 합니다.

```bash
pnpm install @patternfly/react-icons
```

마지막으로, 기존 기기 활동 페이지를 새 버전으로 교체하기 위해 `routes.tsx`를 수정해야 합니다. 이는 단순히 `@keycloak/keycloak-account-ui`에서 `DeviceActivity` import를 제거하고, 새 소스 파일을 가리키는 import를 추가하면 됩니다:

```javascript
import { DeviceActivity } from "./DeviceActivity";
```

이 모든 작업이 완료되면, 새 기기 활동 페이지는 다음과 같이 표시됩니다:

![device activity after](https://www.keycloak.org/resources/images/guides/ui-customization/device-activity-after.png)

**그림 4. 세부 정보가 제거된 DeviceActivity.tsx**

## 커스텀 콘솔 배포하기

마지막 단계는 커스텀 콘솔을 빌드하고 배포하는 것입니다. 이를 위해 [Maven을 설치](https://maven.apache.org/)해야 할 수 있습니다. Maven이 설치되면 다음을 실행합니다:

```bash
mvn package
```

빌드가 성공하면 `/target` 디렉토리에 jar 파일이 생성됩니다. 이 jar 파일은 Keycloak 서버의 `/providers` 디렉토리에 복사하여 프로덕션 환경에 배포할 수 있습니다.
