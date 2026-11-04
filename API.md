[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)

# GameMatch API

[![문서 홈](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/home.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Home) ![API 명세](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/api-selected.svg) [![아키텍처](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/architecture.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/core.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation) [![로컬 실행](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/local.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Local-Setup)

<br>

이 페이지는 저장소의 컨트롤러에서 확인한 **인증, 게임 조회, 게임 프로필 API**를 정리합니다. 요청 필드와 응답 DTO의 상세 정의는 각 기능 아래의 소스 링크에서 확인할 수 있습니다.

<br>

![인증 API와 게임 프로필 API의 사용 흐름](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/api-overview.svg)

<br><br>

## 01. 인증

로그인 시작부터 토큰 교환, 로그인한 계정 확인까지의 API입니다.


| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 카카오 로그인 시작 | `GET /auth/kakao/authorize` | 카카오 인증 요청을 시작합니다. |
| 토큰 교환 | `POST /auth/token` | 로그인 후 토큰을 교환합니다. |
| 내 계정 | `GET /auth/me` | 인증된 사용자 정보를 조회합니다. |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/src/main/java/com/hd/gamematch/auth/adapter/in/web/AuthController.java)

<br><br>

---

<br>

## 02. 게임 조회

게임 프로필을 등록하거나 검색할 때 사용할 게임 정보를 확인합니다.

| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 게임 목록 | `GET /games` | 등록된 게임을 조회합니다. |
| 게임 상세 | `GET /games/{gameId}` | 지정한 게임 정보를 조회합니다. |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/src/main/java/com/hd/gamematch/game/adapter/in/web/GameController.java)

<br><br>

---

<br>

## 03. 게임 프로필

사용자의 게임별 프로필을 관리하고 다른 사용자의 프로필을 검색합니다.

| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 프로필 생성 | `POST /game-users` | 게임별 사용자 프로필을 만듭니다. |
| 프로필 상세 | `GET /game-users/{gameUserId}` | 게임 프로필 하나를 조회합니다. |
| 내 게임 프로필 | `GET /game-users/me/games/{gameId}` | 해당 게임에 등록한 내 프로필을 조회합니다. |
| 프로필 수정 | `PATCH /game-users/{gameUserId}` | 지정한 게임 프로필을 수정합니다. |
| 프로필 검색 | `GET /game-users/search` | 게임 프로필을 페이지 단위로 검색합니다. |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/src/main/java/com/hd/gamematch/gameuser/adapter/in/web/GameUserController.java)

<br>

> [!NOTE]
> **프로필 검색의 조회 전략**
>
> 목록마다 게임과 사용자를 다시 조회하던 흐름을 일괄 조회로 변경했습니다. 처리 코드와 SQL 횟수 검증은 [핵심 구현](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation#게임-프로필-검색에서-반복-조회-줄이기)에서 설명합니다.

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)
