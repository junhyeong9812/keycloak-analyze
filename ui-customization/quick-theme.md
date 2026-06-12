---
source: https://www.keycloak.org/ui-customization/quick-theme
keycloak_version: 26.6.2
translated: 2026-06-03
category: ui-customization
---

# Quick Theme로 커스터마이징하기
> 원문 제목(EN): Customizing with Quick Theme
> 원문: https://www.keycloak.org/ui-customization/quick-theme

> **경고(WARNING):** 이 가이드는 현재 미리보기(preview) 상태인 기능을 설명합니다. 계속 개발 중인 이 기능에 대해 피드백을 제공해 주세요.

"Quick Theme"는 새로운 로고와 색상으로 테마를 빠르고 쉽게 만들 수 있는 실험적(experimental) 기능입니다. 계정 콘솔(Account Console), 관리 콘솔(Admin Console), 그리고 로그인 페이지에 대한 브랜딩 및 스킨 적용에 필요한 대부분의 작업을 이 기능만으로 처리할 수 있는 경우가 많습니다.

## Quick Theme 활성화하기

"Quick Theme" 기능은 실험적 기능이므로, 서버를 시작할 때 기능 플래그(feature flag)를 사용하여 이 기능을 활성화해야 합니다.

예를 들어:

```bash
bin/kc.[sh|bat] start --features=quick-theme
```

## 로고 및 색상 설정하기

아래에 "Quick Theme" 도구가 표시되어 있습니다. 이 도구로 만드는 테마는 기본 Keycloak 테마를 확장합니다. 따라서 도구를 사용하여 새 테마를 만들 때는 기본 색상과 이미지로 시작합니다.

![Quick Theme 개요](https://www.keycloak.org/resources/images/guides/ui-customization/quick-theme-overview.png)

*그림 1. Quick Theme*

아래에서 볼 수 있듯이, 색상이나 이미지를 변경하면 테마의 다양한 요소에서 색상과 이미지가 어떻게 함께 표시될지 미리 볼 수 있습니다. 색상 옵션은 Keycloak이 테마를 만들 때 사용하는 [PatternFly 전역 CSS 변수(global CSS variables)](https://www.patternfly.org/developer-resources/global-css-variables/)에 해당합니다.

![변경 후 미리보기](https://www.keycloak.org/resources/images/guides/ui-customization/simple-quick-theme-changes.png)

*그림 2. 변경 후 미리보기*

> **팁(TIP):**
>
> "Quick Theme" 도구는 브라우저의 기본 색상 선택기(color chooser)를 사용합니다. Chrome 등 일부 색상 선택기에는 화면에서 색상을 찾을 수 있는 유용한 도구가 있습니다. 대화 상자의 왼쪽에 있는 "스포이드(dropper)" 아이콘에 주목하세요.
>
> ![스포이드 도구가 있는 색상 선택기](https://www.keycloak.org/resources/images/guides/ui-customization/color-chooser.png)
>
> *그림 3. 스포이드 도구가 있는 색상 선택기*
>
> 이 "스포이드" 도구를 사용하면 로고의 색상과 일치하는 배경색을 선택할 수 있습니다.
>
> ![스포이드 도구로 색상 찾기](https://www.keycloak.org/resources/images/guides/ui-customization/easy-theme-find-color.png)
>
> *그림 4. 스포이드 도구로 색상 찾기*

새 테마가 완성되면 **Download theme JAR**을 클릭하여 배포 준비가 된 테마 JAR을 다운로드하세요.

### 테마 배포하기

테마 아카이브 jar를 다운로드했으면, 이제 배포하고 테스트할 차례입니다. 아카이브를 Keycloak에 배포하려면 Keycloak의 `providers/` 디렉토리에 추가하고, 서버가 이미 실행 중이라면 서버를 재시작하세요.

> **주의(CAUTION):** 보안상의 이유로, 출처를 확실히 알 수 없는 테마는 절대 배포하지 마세요. 이미지는 공격 벡터(attack vector)가 될 수 있습니다. 이러한 이유로 Keycloak은 관리 콘솔을 통한 테마 자동 배포를 허용하지 않습니다. 프로덕션 서버에 대한 파일 접근 권한을 가진 관리자만이 프로덕션 환경에서 테마를 배포해야 합니다.

또 다른 배포 옵션은 아카이브를 `themes/` 디렉토리에 압축 해제(unjar)하는 것입니다. 이 옵션을 사용하면 테마를 살펴보고 수동으로 변경할 수 있습니다.

많은 압축 유틸리티 또는 "zip 도구"가 `jar` 파일을 지원하며, 이를 사용하여 파일을 압축 해제할 수 있습니다. 그러한 유틸리티가 없다면 Java JDK와 함께 제공되는 `jar` 유틸리티를 사용할 수 있습니다.

```bash
jar xf quick-theme.jar
```

### 새 테마 사용해 보기

테마에는 제공한 이미지와 색상이 포함됩니다. 이는 계정 콘솔(Account Console), 관리 콘솔(Admin Console), 그리고 로그인 페이지 전체에 걸쳐 나타납니다.

"Quick Theme" 아카이브 jar가 배포되면, [테마 챕터(Themes chapter)](#themes)에 나와 있는 절차를 사용하여 완전히 테스트할 수 있습니다. 기본적으로는 Realm settings → Themes 탭에서 새 테마를 선택하기만 하면 됩니다.
