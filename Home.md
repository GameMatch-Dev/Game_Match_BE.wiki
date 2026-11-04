[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)

# GameMatch 개발 문서

![문서 홈](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/home-selected.svg) [![API 명세](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/api.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/API) [![아키텍처](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/architecture.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/core.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation) [![로컬 실행](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/local.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Local-Setup)

<br>

**GameMatch는 같은 게임을 하는 사람을 찾고 친선경기를 함께 열 수 있는 서비스입니다.**

사용자는 게임별로 닉네임과 그룹을 등록하고, 다른 플레이어의 프로필을 검색할 수 있습니다. 게임 커뮤니티에서는 게시글과 댓글로 소통합니다.

## 친선경기 진행 흐름

1. **경기 모집** — 주최자가 게임과 경기 일정, 모집 인원을 정해 경기를 등록합니다.
2. **참가 신청** — 참가자는 게임별로 경기를 검색하고, 일정과 모집 현황을 확인해 신청합니다.
3. **승인과 참가 확정** — 주최자가 신청을 검토하고 승인하면 참가 명단에 반영됩니다.
