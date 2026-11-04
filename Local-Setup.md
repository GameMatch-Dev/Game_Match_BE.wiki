[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)

# 로컬 실행

[![문서 홈](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/home.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Home) [![API 명세](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/api.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/API) [![아키텍처](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/architecture.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/core.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation) ![로컬 실행](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/local-selected.svg)

<br>

백엔드 저장소에서 테스트를 실행하고 애플리케이션을 기동하는 절차입니다. **JDK 17, MySQL 연결 정보, 인증 관련 환경 변수**를 먼저 준비합니다.

<br>

![환경 준비와 애플리케이션 기동 시 스키마 처리 순서](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/setup-overview.svg)

<br><br>

## 01. 실행 환경 준비

| 항목 | 기준 |
| --- | --- |
| Java | JDK 17 |
| 빌드 도구 | 저장소의 Gradle Wrapper |
| 데이터베이스 | 새 빈 MySQL 데이터베이스 |
| 설정 기준 | 저장소의 [환경 변수 예시](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/.env.example) |

명령은 백엔드 저장소 루트에서 실행합니다. `.env.example`은 변수 목록을 확인하기 위한 파일입니다. 값을 파일에 적는 것만으로 적용된다고 가정하지 말고, IDE 실행 설정이나 터미널 환경 변수로 주입합니다.

<br><br>

---

<br>

## 02. 환경 변수 설정

### 데이터베이스 연결

| 변수 | 용도 |
| --- | --- |
| `SPRING_DATASOURCE_URL` | MySQL JDBC 연결 주소 |
| `SPRING_DATASOURCE_USERNAME` | DB 사용자 |
| `SPRING_DATASOURCE_PASSWORD` | DB 비밀번호 |

<br>

### 로그인과 토큰 설정

| 변수 | 용도 |
| --- | --- |
| `KAKAO_REST_API_KEY` | 카카오 앱의 REST API 키 |
| `KAKAO_CLIENT_SECRET` | 카카오 클라이언트 시크릿 |
| `FRONTEND_LOGIN_REDIRECT_URI` | 로그인 완료 후 이동할 프런트엔드 주소 |
| `AUTH_JWT_SECRET` | JWT 서명 비밀값. 기본값 없이 직접 설정 |
| `AUTH_JWT_ISSUER` | 토큰 발급자. 기본값 `gamematch` |
| `CORS_ALLOWED_ORIGINS` | 허용할 프런트엔드 Origin. 여러 값은 쉼표로 구분 |

카카오에 등록하는 백엔드 콜백 경로는 `/auth/kakao/callback`입니다. 로그인 완료 후 이동하는 프런트엔드 주소와 구분해 설정합니다.

<br><br>

---

<br>

## 03. 테스트와 애플리케이션 실행

### Windows PowerShell

```powershell
./gradlew.bat test
./gradlew.bat bootRun
```

<br>

### macOS / Linux

```sh
./gradlew test
./gradlew bootRun
```

`test`는 테스트를 실행하고, `bootRun`은 서버를 기동합니다. 테스트 실행 성공과 실제 DB 및 카카오 연동 성공은 별도로 확인합니다.

<br><br>

---

<br>

## 04. 최초 실행 시 DB 처리

Flyway가 `V1__create_initial_schema.sql`을 적용하고, Hibernate는 `ddl-auto: validate`로 엔티티와 스키마의 일치를 검증합니다. 이후 스키마 변경은 기존 V1 수정 대신 새 마이그레이션 파일로 추가합니다.

<br>

> [!IMPORTANT]
> 이미 테이블이나 데이터가 있는 DB에는 초기 마이그레이션을 그대로 적용하지 않습니다. 기존 상태를 확인하고 baseline과 별도 마이그레이션 계획을 정해야 합니다.

<br>

### 실행이 막힐 때 확인할 위치

| 증상 | 먼저 확인할 설정 |
| --- | --- |
| DB 연결 실패 | JDBC 주소, DB 계정, MySQL 실행 상태 |
| JWT 설정 오류 | 실행 프로세스에 `AUTH_JWT_SECRET`이 전달됐는지 |
| 로그인 리다이렉트 실패 | 카카오 콜백과 프런트엔드 리다이렉트 주소 |
| 브라우저 요청 차단 | 실제 Origin과 `CORS_ALLOWED_ORIGINS` |
| 스키마 검증 실패 | Flyway 실행 기록과 엔티티 매핑 |

세부 기준은 [DB 마이그레이션 문서](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/docs/database-migration.md)에서 확인할 수 있습니다.

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/GameMatch-Dev/Game_Match_BE/assets/back.svg)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)
