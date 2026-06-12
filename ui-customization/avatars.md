---
source: https://www.keycloak.org/ui-customization/avatars
keycloak_version: 26.6.2
translated: 2026-06-03
category: ui-customization
---

# 아바타 사용하기
> 원문 제목(EN): Using Avatars
> 원문: https://www.keycloak.org/ui-customization/avatars

관리자 콘솔(Admin console)과 계정 콘솔(Account console) 모두 사용자 경험을 개인화하기 위한 아바타(avatar) 사용을 지원합니다. Keycloak은 OIDC 표준 `picture` 클레임(claim)을 사용하여 아바타를 지원합니다.

`picture` 클레임의 값은 URI여야 합니다. 해당 URI는 관리자 콘솔 또는 계정 콘솔의 상단 헤더(masthead) 영역에 표시될 아바타 이미지를 가리켜야 합니다.

## 관리자 콘솔에서 picture 속성 설정하기

사용자가 아바타 URI를 지정할 수 있도록 하는 가장 간단한 방법은 사용자 프로필(User profile)에 `picture` 속성(attribute)을 추가하는 것입니다. 관리자 콘솔에서 `Realm Settings → User profile` 탭으로 이동하면 됩니다.

다음은 `picture` 속성의 설정 예시입니다:

![관리자 콘솔에서의 picture 속성 일반 설정](https://www.keycloak.org/resources/images/guides/ui-customization/picture-attribute-general-settings.png)

_관리자 콘솔에서의 사용자 프로필 picture 속성 설정_

## 아바타 적용 결과

다음은 picture 속성에 URI가 저장된 후 계정 콘솔에서 나타나는 결과입니다:

![아바타가 표시된 계정 콘솔](https://www.keycloak.org/resources/images/guides/ui-customization/account-console-with-avatar.png)

_계정 콘솔에 표시된 아바타_

## 중요 경고

> **주의(CAUTION):** 사용자가 직접 URI를 지정할 수 있도록 허용하면 보안상 문제가 발생할 수 있습니다. 아바타 이미지에는 악성 코드(malware)가 포함될 수 있습니다. 따라서 이미지가 신뢰할 수 있는 출처에서 제공되는지 반드시 확인해야 합니다. 실용적인 접근 방식 중 하나는 `picture` 속성에 정규식(regular expression) 유효성 검사기를 설정하여 URI를 제한하는 것입니다.

![아바타 유효성 검사](https://www.keycloak.org/resources/images/guides/ui-customization/avatar-validation.png)

_사용자 프로필 picture 속성에 대한 정규식(RegExp) 유효성 검사기_
