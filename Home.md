[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)

# GameMatch 개발 문서

![문서 홈](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/home-selected.svg) [![API 명세](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/api.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/API) [![아키텍처](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/architecture.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/core.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation) [![로컬 실행](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/local.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Local-Setup)

<br>

게임별 커뮤니티에서 유저를 찾고, 친선경기를 모집하거나 참가를 신청하는 서비스입니다.

**서비스 화면과 전체 기능은 프로젝트 README에, 구현의 이유와 검증 내용은 이 위키에 정리했습니다.**

<br>

![서비스 이해와 구현 확인을 위한 문서 탐색 흐름](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/docs-overview.svg)

<br><br>

## 어떤 내용이 궁금한가요?

### 요청과 응답이 궁금하다면

[API 명세](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/API)에서 인증, 게임 조회, 게임 프로필의 요청 경로와 역할을 확인할 수 있습니다. 각 기능 아래에는 해당 컨트롤러로 이동하는 링크를 두었습니다.

<br>

### 구조를 선택한 이유가 궁금하다면

[아키텍처](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Architecture)에서 헥사고날을 선택한 배경, 포트와 어댑터의 책임, 구조를 나누면서 감수한 비용을 설명합니다.

<br>

### 문제를 해결한 과정이 궁금하다면

[핵심 구현](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation)에서 반복 조회, 경기별 신청 집계, 동시 승인 사례를 다룹니다. 각 사례는 문제, 처리 흐름, 선택 이유, 검증 결과 순서로 읽을 수 있습니다.

<br>

### 직접 실행하려면

[로컬 실행](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Local-Setup)에서 준비 사항과 환경 변수, 테스트와 실행 명령을 확인할 수 있습니다.

<br><br>

---

## 구현과 검증의 범위

게임 프로필 검색은 저장소 구현과 통합 테스트를 근거로 설명합니다. 친선경기 목록의 SQL 횟수와 동시 승인 결과는 별도 비교 시험의 조건을 함께 기재했습니다.

서로 다른 실험 수치를 서비스 전체의 성능으로 합쳐 해석하지 않도록, 각 사례에서 측정 대상과 범위를 구분했습니다.

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)
