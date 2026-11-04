[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)

# 아키텍처

[![문서 홈](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/home.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Home) [![API 명세](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/api.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/API) ![아키텍처](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/architecture-selected.svg) [![핵심 구현](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/core.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation) [![로컬 실행](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/local.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Local-Setup)

<br>

**업무 규칙을 판단하는 코드와 HTTP, JPA를 다루는 코드를 분리했습니다.** 이 문서는 그 경계를 나눈 이유와 실제 조회 기능에 적용한 방식을 설명합니다.

<br><br>

## 01. 구조를 나눈 이유

### 규칙과 저장 처리가 한곳에 섞이는 문제

경기 생성과 참가 승인에는 모집 상태, 남은 정원, 신청 상태처럼 함께 확인해야 하는 조건이 있습니다. 이 흐름에 JPA 엔티티 변환과 저장 처리까지 섞이면, 업무 규칙이 어디서 결정되는지 따라가기 어려워집니다.

GameMatch에서는 **유스케이스가 필요한 동작을 포트로 정의하고, JPA 어댑터가 그 계약을 구현하는 방식**을 선택했습니다.

<br>

### 계층형으로도 가능하지만, 경계를 명시적으로 유지

계층형 구조에서도 책임을 잘 나누면 같은 목적을 달성할 수 있습니다. 헥사고날을 선택한 이유는 기술 이름 자체보다, 저장 구현을 변경할 때 업무 흐름까지 함께 수정하지 않도록 계약을 코드로 드러내기 위해서입니다.

| 얻으려는 효과 | 적용 방식 |
| --- | --- |
| 업무 흐름을 읽기 쉽게 유지 | 유스케이스에는 처리 순서와 포트 호출을 배치 |
| 조회 변경의 영향 범위 제한 | JPA 조회와 엔티티 변환은 영속성 어댑터에 배치 |
| 외부 저장소 없이 규칙 검증 | 포트에 테스트 구현을 연결할 수 있는 경계 마련 |

<br>

> [!NOTE]
> **감수한 비용**
>
> 포트와 어댑터, 모델 변환 코드가 늘어납니다. 단순한 조회도 여러 파일을 거칠 수 있으므로, 구조를 나누는 것 자체를 성과로 보지 않고 변경 범위가 실제로 줄어드는지 살펴봅니다.

<br><br>

---

<br>

## 02. 요청 처리와 의존 방향

![웹 입력부터 유스케이스와 영속성 어댑터까지의 책임 분리](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/architecture-boundary.svg)

위 그림의 화살표는 **실행 중 호출 순서**입니다. 소스 코드에서는 영속성 어댑터가 애플리케이션의 출력 포트를 구현합니다. 유스케이스가 JPA 어댑터의 구체 클래스에 직접 의존하는 구조는 아닙니다.

<br>

```text
애플리케이션 계층
  유스케이스 ── 사용 ──> 출력 포트
                           ↑ 구현
외부 계층                  │
  JPA 영속성 어댑터 ────────┘
```

<br>

| 영역 | 담당하는 일 | 경계 밖에 두는 일 |
| --- | --- | --- |
| 웹 어댑터 | 요청 해석과 응답 변환 | 저장 쿼리 작성 |
| 애플리케이션 | 처리 순서와 외부 동작의 계약 | JPA 구현 세부 사항 |
| 도메인 | 모델과 업무 규칙 | HTTP 요청과 DB 연결 |
| 영속성 어댑터 | 조회, 저장, 엔티티 변환 | HTTP 응답 작성 |

<br><br>

---

<br>

## 03. 게임 프로필 검색에 적용

프로필은 게임과 사용자를 `gameId`, `userId`로 참조합니다. 검색 유스케이스는 조회 계약을 사용하고, 연결된 데이터를 어떤 SQL로 가져올지는 영속성 어댑터가 처리합니다.

출력 포트 `LoadGameUsersPort`는 목록과 전체 건수 조회를 구분합니다.

```java
List<GameUserProfile> loadGameUsersByNicknamePrefix(
        String nickname, Long gameId, int page, int size);

long countGameUsersByNicknamePrefix(String nickname, Long gameId);
```

<br>

반복 조회를 줄일 때도 이 계약을 유지했습니다. 어댑터 안에서 페이지의 ID를 모아 일괄 조회하도록 바꾸었고, 성능 개선을 위해 JPA 연관관계를 새로 추가하지 않았습니다.

**설계 경계가 조회 최적화의 변경 범위를 제한한 사례입니다.** 구체적인 코드와 검증 결과는 [게임 프로필 검색 구현](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation#게임-프로필-검색에서-반복-조회-줄이기)에서 이어집니다.

<br><br>

## 관련 설계 자료

- [GM-33 검색 조회 전략](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/docs/adr/GM-33-game-user-search-query-strategy.md)
- [ERD](https://dbdiagram.io/d/6a4a1df736d348d1206ca849)
- [DB 마이그레이션 기준](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/docs/database-migration.md)

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)
