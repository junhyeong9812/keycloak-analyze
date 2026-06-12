---
source: https://www.keycloak.org/ui-customization/welcome-theme
keycloak_version: 26.6.2
translated: 2026-06-03
category: ui-customization
---

# 환영 테마(Welcome Theme) 커스터마이징
> 원문 제목(EN): Customizing the Welcome Theme
> 원문: https://www.keycloak.org/ui-customization/welcome-theme

환영 테마(welcome theme)는 Keycloak 서버의 기본 페이지를 요청했을 때 제공되는 웹 페이지입니다. 예를 들어 서버가 로컬 머신의 8080 포트에 배포되어 있다면, `http://localhost:8080`에 접속했을 때 환영 테마가 표시됩니다.

기본적으로 환영 테마는 최초 관리자 사용자를 생성하는 초기 설정 시에만 사용됩니다. 초기 관리자가 생성된 이후에는 환영 페이지로 이동하면 관리자 콘솔(Admin Console)로 리다이렉트됩니다. 그러나 이 동작은 변경할 수 있으며, 환영 테마를 완전히 커스터마이징하거나 교체할 수 있습니다.

환영 테마는 특정 렐름(realm)에 연결되어 있지 않기 때문에, 다른 테마처럼 관리자 콘솔에서 선택할 수 없습니다.

환영 테마를 변경하려면, [테마 만들기(Creating a theme)](#_creating-a-theme)에서 설명하는 절차에 따라 새로운 환영 테마를 생성하고 배포합니다. 그런 다음, `spi-theme--welcome-theme` 옵션을 사용하여 Keycloak 서버를 시작합니다.

```bash
bin/kc.[sh|bat] start --spi-theme--welcome-theme=custom-theme
```
