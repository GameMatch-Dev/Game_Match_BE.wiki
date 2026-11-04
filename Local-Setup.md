[![프로젝트 README](https://img.shields.io/badge/README-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)

# 로컬 실행

[![문서 홈](https://img.shields.io/badge/%EB%AC%B8%EC%84%9C%20%ED%99%88-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Home) [![API 명세](https://img.shields.io/badge/API%20%EB%AA%85%EC%84%B8-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/API) [![아키텍처](https://img.shields.io/badge/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Architecture) [![핵심 구현](https://img.shields.io/badge/%ED%95%B5%EC%8B%AC%20%EA%B5%AC%ED%98%84-475569?style=for-the-badge)](https://github.com/GameMatch-Dev/Game_Match_BE/wiki/Core-Implementation) ![로컬 실행](https://img.shields.io/badge/%EB%A1%9C%EC%BB%AC%20%EC%8B%A4%ED%96%89-0969DA?style=for-the-badge)

## 준비와 실행

JDK 17을 준비한 뒤 백엔드 저장소 루트에서 Gradle Wrapper를 사용합니다.

```sh
./gradlew test
./gradlew bootRun
```

Windows PowerShell에서는 `./gradlew.bat test`와 `./gradlew.bat bootRun`을 실행합니다.

## 환경 변수

MySQL을 연결할 때는 `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`를 실행 환경에 설정합니다. 카카오 로그인까지 확인할 때는 `KAKAO_REST_API_KEY`, `KAKAO_CLIENT_SECRET`, `FRONTEND_LOGIN_REDIRECT_URI`와 JWT 설정을 준비합니다. 프런트엔드 주소가 다르면 `CORS_ALLOWED_ORIGINS`도 맞춥니다. 변수 이름과 예시 값은 저장소의 [`.env.example`](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/.env.example)을 기준으로 합니다.

프로필별 DB 설정과 스키마 적용 방식은 [DB 마이그레이션 문서](https://github.com/GameMatch-Dev/Game_Match_BE/blob/main/docs/database-migration.md)를 참고합니다.

---

[![프로젝트 README](https://img.shields.io/badge/README-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/GameMatch-Dev/Game_Match_BE/tree/docs/readme-review)
