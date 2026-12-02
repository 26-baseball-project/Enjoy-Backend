# Enjoy Backend

영화·책·장소·음악의 실제 경험을 소개하고 취향을 공유하는 커뮤니티의 백엔드입니다. 현재는 초기 환경과 V1 DB 스키마를 구성한 단계이며 비즈니스 기능은 구현 전입니다.

## 개발 환경

- Java 17 / Spring Boot 3.5.16 / Gradle Wrapper 8.14.4
- PostgreSQL 17, Flyway, Spring Data JPA
- Spring Security, OAuth2 Client, Mail, Actuator

## 로컬 실행

1. Java17 및 PostgreSQL17을 준비합니다. IntelliJ의 Project SDK·Gradle JVM도17로 설정합니다.
2. 로컬 PostgreSQL `localhost:5432`에 로그인 가능한 `enjoy` 역할과 해당 역할이 소유한 `enjoy_dev` DB를 만듭니다.
3. IntelliJ의 EnjoyBackendApplication 실행 환경변수에 `DB_PASSWORD`를 설정합니다. `.env`가 Spring에서 자동으로 로드되는 것은 아닙니다.
4. 애플리케이션을 실행합니다. Flyway가 빈 DB에 V1을 적용합니다. 기본 포트는8080입니다.

환경변수가 설정된 PowerShell에서는 다음 명령도 사용할 수 있습니다.

```powershell
.\gradlew.bat --version
.\gradlew.bat compileJava
.\gradlew.bat bootRun
```

현재 기본 Spring Security가 적용되어 있으므로 서버 시작 성공과 인증 API 구현 완료는 다릅니다. 테스트의 contextLoads도 DB·환경변수가 필요할 수 있습니다.

```powershell
.\gradlew.bat test
```

적용된 `V1__init_schema.sql`은 수정하지 않습니다. 다음 스키마 변경은 새 Flyway 파일로 추가합니다. 로컬 더미·개인 테스트·배포용 데이터는 분리합니다.

`compose.yaml`은 선택적인 Docker DB 예시(호스트5433)입니다. 현재 Windows 로컬 DB5432와는 별개이며 기본 실행에 필요하지 않습니다. 사용할 경우 접속 주소와 환경변수를 따로 맞춥니다.

## AI 작업과 인계

[AGENTS.md](AGENTS.md)를 먼저 읽고 지정된 순서로 문서와 실제 코드를 확인합니다.

- [프로젝트 개요](docs/PROJECT_CONTEXT.md)
- [현재 진행 상태](docs/PROJECT_STATUS.md)
- [기술·제품 결정](docs/DECISIONS.md)
- [요구사항](docs/REQUIREMENTS.md)
- [새 AI 채팅 시작 방법](docs/HANDOFF.md)

실제 비밀번호·토큰·API 키와 `.env`, IDE 설정·빌드 산출물은 커밋하지 않습니다. 두 사람은 각자 로컬 DB에서 개발하고 같은 Flyway 이력을 사용합니다.

팀원은 [로컬 환경 설정 가이드](docs/TEAM_SETUP.md)를 따라 저장소 복제·로컬 DB·실행 환경변수를 준비합니다.


공통 API·목록·시간·리뷰 확정 기준은 [COMMON_API_CONTRACT.md](docs/COMMON_API_CONTRACT.md)를 확인합니다. 정책 확정과 실제 구현 상태는 진행 문서에서 구분합니다.
