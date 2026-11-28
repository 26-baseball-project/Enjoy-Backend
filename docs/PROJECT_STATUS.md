# Enjoy 프로젝트 진행 상태

마지막 갱신: 2026-11-29 한국 시간. 현재 단계: 백엔드 초기 환경 확인 완료 후 AI 인계 문서 작성, Git 초기 커밋 완료, GitHub 인증 실패로 푸시 대기.

## 확인된 완료

- [x] 새 Enjoy 프로젝트 생성. 실제 패키지 com.enjoybackend.
- [x] Java17, Boot3.5.16, Gradle Wrapper8.14.4 설정을 실제 파일에서 확인.
- [x] Web·Validation·JPA·PostgreSQL·Flyway·Security·OAuth2 Client·Mail·Actuator·Lombok·DevTools 의존성 확인.
- [x] Windows PostgreSQL17 설치, pgAdmin에서 enjoy 역할과 enjoy_dev DB 생성: 사용자 진행 보고와 실행 로그.
- [x] psql enjoy 접속 성공. DB_PASSWORD 오타 수정 후 Spring DB 연결 성공.
- [x] V1__init_schema.sql 존재, CREATE TABLE59개와 context_hidden_at·답장 FK 수정 확인.
- [x] 사용자 제공 2026-11-29 00:04 실행 로그에서 Successfully applied 1 migration ... v1 및 8080 서버 시작 확인.
- [x] .gitignore의 .env·.env.*·.idea·build·.gradle 제외 확인.
- [x] 야구 인계 구조를 참고한 AGENTS·컨텍스트·상태·결정·요구사항 Markdown 작성.

## 아직 미완료 또는 미검증

- [x] Git init(main)·원격 연결·초기 커밋 be53773 완료. 원격 주소: https://github.com/26-baseball-project/Enjoy-Backend.git
- [ ] 초기 push: GitHub Invalid username or token 오류. Credential Manager 재로그인 필요. 원격 반영 완료로 보고하지 않음.
- [x] 초기 커밋 파일명·설정의 credential 패턴 검토. .env·IDE·빌드 제외 및 DB_PASSWORD 환경변수 참조 확인. 코드 테스트는 새로 실행하지 않음.
- [ ] DB_PASSWORD를 안전하게 설정한 테스트 실행. compileJava는 사용자 성공 보고이나 clean test 통과 근거 없음.
- [ ] 재시작 시 Flyway 재실행 없음 확인 및 저장된 마이그레이션 이력 조회.
- [ ] Actuator health HTTP 응답 직접 확인. 서버 시작 로그만 확인됨.
- [ ] 공통 응답·오류·보안·CORS·OpenAPI·환경 분리.
- [ ] 기능별 API 목록/요청/응답/권한/멱등성 계약 확정.
- [ ] 팀원 프론트 초기 설정, 두 사람 각자 PC에서 양쪽 저장소 실행·연결.
- [ ] 콘텐츠·커뮤니티·로그인·AI·결제 등 실제 비즈니스 기능.
- [ ] PG 테스트/정기결제 지원 확인, OAuth/메일/Gemini 설정, AWS·성능 검증.

## 다음 권장 순서

1. 인계 문서와 실제 상태를 읽고 Git 저장소·원격 주소를 확인한다.
2. 프로젝트 폴더에서만 Git 초기화·원격 연결. 기존 원격 README가 있으면 이력을 먼저 가져와 충돌을 안전하게 해결한다. force push 금지.
3. 비밀값·IDE·빌드 산출물 제외 확인 후 사용자 허용 범위 내 초기 커밋/푸시.
4. README 실행 방법·환경변수 이름·로컬 DB 준비·마이그레이션을 정리하고 팀원 재현 확인.
5. 공통 계약을 정하고 첫 수직 기능인 콘텐츠 목록·상세를 개발한다. 팀원 계정 기능과 병행한다.

## 운영 메모

- DB_PASSWORD는 IntelliJ 실행 환경변수이며 값은 문서·로그에 기록하지 않는다.
- 저장소의 compose.yaml과 .env는 이전 Docker 설정 잔여 파일일 수 있다. 현재 로컬 실행에 쓰는 것으로 간주하지 말고 필요성을 확인한 후 정리한다. 본 작업에서 삭제하지 않음.
- Spring Security 기본 자동 설정 상태. 인증 설계는 확정했어도 JWT 구현이 완료된 것은 아님.
- DB 원본 구조는 이미 V1 적용. 다음 구조 변경은 새 버전 마이그레이션으로 작성.

## 최근 기록

### 2026-11-29
DB_PASSWORD 오타 해결, psql·Spring 연결 성공, V1 적용 및 59개 테이블 생성 확인. Git 미초기화 확인. AI 채팅 인계를 위한 Markdown 문서 생성. 문서 작업으로 코드·V1·DB·Git 이력은 변경하지 않았다. 이번 문서 작업에서 테스트를 새로 실행하지 않았다.

### 2026-11-28
새 Enjoy 프로젝트 환경 설정 진행. Java17·Boot3.5.16·Gradle8.14.4로 통일. Docker DB 대신 Windows 로컬 PostgreSQL 사용으로 변경.

### 2026-11-27
요구사항 v4·피그마 정책·ERD V2 설계 진행. 설계 반영과 실제 기능 구현을 분리해 기록.

### 2026-11-29 Git 초기 저장
원격은 빈 저장소로 조회됨. main 초기화·원격 연결·README 작성·초기 커밋 완료. 푸시는 저장된 GitHub 인증 거부로 실패. 사용자 브라우저 재인증 후 git push -u origin main 필요. 기능·DB·V1 변경 없음. 요구사항 문서 끝 공백행 정리.
