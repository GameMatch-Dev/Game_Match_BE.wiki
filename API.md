[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)

# GameMatch API

[![문서 홈](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/home.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Home) ![API 명세](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/api-selected.svg) [![아키텍처](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/architecture.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/core.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation) [![로컬 실행](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/local.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Local-Setup)

<br>

신버전의 인증, 게임 조회, 게임 프로필 API와 구버전의 친선경기, 커뮤니티 등 주요 API를 한곳에서 확인할 수 있습니다. 요청 필드와 응답 DTO의 상세 정의는 각 기능 아래의 소스 링크에서 확인할 수 있습니다.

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
| 프로필 검색 | `GET /game-users/search` | 게임 프로필을 페이지 단위로 검색합니다. |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/src/main/java/com/hd/gamematch/gameuser/adapter/in/web/GameUserController.java)

<br>

> [!NOTE]
> **프로필 검색의 조회 전략**
>
> 목록마다 게임과 사용자를 다시 조회하던 흐름을 일괄 조회로 변경했습니다. 처리 코드와 SQL 횟수 검증은 [핵심 구현](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation#게임-프로필-검색의-반복-조회-개선)에서 설명합니다.

<br><br>

---

## 구버전에서 제공하는 기능

아래 경로는 구버전 백엔드 기준입니다. 신버전과 겹치는 게임 조회와 프로필 조회, 생성, 검색은 위 표를 기준으로 삼았습니다. 구버전의 자체 로그인, 가입, 휴대폰 인증 흐름은 신버전 카카오 로그인과 분리되어 있어 통합 목록에서 제외했습니다.

### 게임 프로필 보완

| 메서드와 경로 | 동작 |
| --- | --- |
| `GET /game-users/users/{userId}/games/{gameId}` | 특정 사용자의 게임별 프로필 조회 |
| `PATCH /game-users/{gameUserId}` | 프로필 닉네임과 그룹 수정 |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/Siwon-Choi/Game_Match_BE_Legacy/blob/78f7b36a87768796428a45e7ca0db3b39a34ede4/src/main/java/com/example/game_match/gameuser/controller/GameUserController.java)

<br>

### 게임 그룹

| 메서드와 경로 | 동작 |
| --- | --- |
| `GET /game-groups` | 그룹 목록 조회 |
| `GET /game-groups/{groupId}` | 그룹 상세 조회 |
| `GET /game-groups/{groupId}/game-users` | 그룹의 게임 프로필 목록 조회 |
| `POST /game-groups` | 그룹 생성 |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/Siwon-Choi/Game_Match_BE_Legacy/blob/78f7b36a87768796428a45e7ca0db3b39a34ede4/src/main/java/com/example/game_match/gamegroup/controller/GameGroupController.java)

<br>

### 친선경기

| 메서드와 경로 | 동작 |
| --- | --- |
| `POST /friendly-matches` | 친선경기 모집 등록 |
| `GET /friendly-matches/search` | 친선경기 검색 |
| `GET /friendly-matches/{matchId}` | 친선경기 상세 조회 |
| `GET /friendly-matches/hosted` | 주최한 경기 목록 조회 |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/Siwon-Choi/Game_Match_BE_Legacy/blob/78f7b36a87768796428a45e7ca0db3b39a34ede4/src/main/java/com/example/game_match/friendlymatch/controller/FriendlyMatchController.java)

<br>

### 참가 신청

| 메서드와 경로 | 동작 |
| --- | --- |
| `POST /friendly-matches/{matchId}/requests` | 경기 참가 신청 |
| `GET /friendly-matches/{matchId}/requests/count` | 신청 건수 조회 |
| `GET /friendly-matches/{matchId}/requests` | 경기별 신청 목록 조회 |
| `GET /friendly-matches/{matchId}/requests/conflict-check` | 신청 일정 충돌 확인 |
| `GET /game-users/{gameUserId}/match-requests` | 프로필별 신청 목록 조회 |
| `GET /match-requests/{requestId}` | 신청 상세 조회 |
| `GET /match-requests/{requestId}/match-id` | 신청에 연결된 경기 ID 조회 |
| `GET /match-requests/{requestId}/status` | 신청 상태 조회 |
| `PATCH /match-requests/{requestId}/status` | 신청 상태 변경 |
| `PATCH /match-requests/{requestId}/cancel` | 신청 취소 |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/Siwon-Choi/Game_Match_BE_Legacy/blob/78f7b36a87768796428a45e7ca0db3b39a34ede4/src/main/java/com/example/game_match/matchrequest/controller/MatchRequestController.java)

<br>

### 경기 참가

| 메서드와 경로 | 동작 |
| --- | --- |
| `POST /friendly-matches/{matchId}/participations` | 참가 기록 등록 |
| `GET /friendly-matches/{matchId}/participations` | 참가 기록 목록 조회 |
| `GET /friendly-matches/{matchId}/participations/host-group` | 주최 그룹 정보 조회 |
| `GET /friendly-matches/{matchId}/participations/conflict-check` | 참가 일정 충돌 확인 |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/Siwon-Choi/Game_Match_BE_Legacy/blob/78f7b36a87768796428a45e7ca0db3b39a34ede4/src/main/java/com/example/game_match/matchparticipation/controller/MatchParticipationController.java)

<br>

### 게시글

| 메서드와 경로 | 동작 |
| --- | --- |
| `POST /posts` | 게시글 작성 |
| `PUT /posts/{postId}` | 게시글 수정 |
| `DELETE /posts/{postId}` | 게시글 삭제 |
| `GET /posts` | 게시글 목록 조회 |
| `GET /posts/{postId}` | 게시글 상세 조회 |
| `POST /posts/{postId}/views` | 게시글 조회 기록 |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/Siwon-Choi/Game_Match_BE_Legacy/blob/78f7b36a87768796428a45e7ca0db3b39a34ede4/src/main/java/com/example/game_match/post/controller/PostController.java)

<br>

### 댓글

| 메서드와 경로 | 동작 |
| --- | --- |
| `POST /posts/{postId}/comments` | 댓글 작성 |
| `GET /posts/{postId}/comments` | 게시글 댓글 목록 조회 |
| `GET /comments/{commentId}` | 댓글 상세 조회 |
| `PUT /comments/{commentId}` | 댓글 수정 |
| `DELETE /comments/{commentId}` | 댓글 삭제 |
| `GET /comments/{commentId}/replies` | 답글 목록 조회 |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/Siwon-Choi/Game_Match_BE_Legacy/blob/78f7b36a87768796428a45e7ca0db3b39a34ede4/src/main/java/com/example/game_match/comment/controller/CommentController.java)

<br>

### 게시글 이미지

| 메서드와 경로 | 동작 |
| --- | --- |
| `POST /posts/{postId}/images` | 게시글 이미지 등록 |
| `GET /posts/{postId}/images` | 게시글 이미지 조회 |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/Siwon-Choi/Game_Match_BE_Legacy/blob/78f7b36a87768796428a45e7ca0db3b39a34ede4/src/main/java/com/example/game_match/imagepost/controller/ImagePostController.java)

<br>

### 게시글 투표

| 메서드와 경로 | 동작 |
| --- | --- |
| `GET /posts/{postId}/votes/me` | 내 투표 조회 |
| `POST /posts/{postId}/votes` | 투표 요청 |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/Siwon-Choi/Game_Match_BE_Legacy/blob/78f7b36a87768796428a45e7ca0db3b39a34ede4/src/main/java/com/example/game_match/recommendation/controller/PostRecommendationController.java)

<br>

### 친구

| 메서드와 경로 | 동작 |
| --- | --- |
| `GET /game-users/{gameUserId}/friends` | 게임 프로필의 친구 목록 조회 |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/source.svg)](https://github.com/Siwon-Choi/Game_Match_BE_Legacy/blob/78f7b36a87768796428a45e7ca0db3b39a34ede4/src/main/java/com/example/game_match/friendship/controller/FriendshipController.java)

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)
