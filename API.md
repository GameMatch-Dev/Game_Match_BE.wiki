[![프로젝트 README](https://img.shields.io/badge/README-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)

# GameMatch API

[![문서 홈](https://img.shields.io/badge/%EB%AC%B8%EC%84%9C%20%ED%99%88-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Home) ![API 명세](https://img.shields.io/badge/API%20%EB%AA%85%EC%84%B8-0969DA?style=for-the-badge) [![아키텍처](https://img.shields.io/badge/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Architecture) [![핵심 구현](https://img.shields.io/badge/%ED%95%B5%EC%8B%AC%20%EA%B5%AC%ED%98%84-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation) [![로컬 실행](https://img.shields.io/badge/%EB%A1%9C%EC%BB%AC%20%EC%8B%A4%ED%96%89-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Local-Setup)

아래 표는 이 저장소의 컨트롤러에서 확인한 인증, 게임, 게임 프로필 API입니다. 요청 필드와 응답 DTO는 링크된 소스에서 확인할 수 있습니다.

## 인증

| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 카카오 로그인 시작 | `GET /auth/kakao/authorize` | 카카오 인증 요청을 시작합니다. |
| 토큰 교환 | `POST /auth/token` | 로그인 후 토큰을 교환합니다. |
| 내 계정 | `GET /auth/me` | 인증된 사용자 정보를 조회합니다. |

[![컨트롤러 코드](https://img.shields.io/badge/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC%20%EC%BD%94%EB%93%9C-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/src/main/java/com/hd/gamematch/auth/adapter/in/web/AuthController.java)

## 게임 조회

| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 게임 목록 | `GET /games` | 등록된 게임을 조회합니다. |
| 게임 상세 | `GET /games/{gameId}` | 지정한 게임 정보를 조회합니다. |

[![컨트롤러 코드](https://img.shields.io/badge/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC%20%EC%BD%94%EB%93%9C-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/src/main/java/com/hd/gamematch/game/adapter/in/web/GameController.java)

## 게임 프로필

| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 프로필 생성 | `POST /game-users` | 게임별 사용자 프로필을 만듭니다. |
| 프로필 상세 | `GET /game-users/{gameUserId}` | 게임 프로필 하나를 조회합니다. |
| 내 게임 프로필 | `GET /game-users/me/games/{gameId}` | 해당 게임에 등록한 내 프로필을 조회합니다. |
| 프로필 수정 | `PATCH /game-users/{gameUserId}` | 지정한 게임 프로필을 수정합니다. |
| 프로필 검색 | `GET /game-users/search` | 게임 프로필을 페이지 단위로 검색합니다. |

[![컨트롤러 코드](https://img.shields.io/badge/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC%20%EC%BD%94%EB%93%9C-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/src/main/java/com/hd/gamematch/gameuser/adapter/in/web/GameUserController.java)

---

[![프로젝트 README](https://img.shields.io/badge/README-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)
