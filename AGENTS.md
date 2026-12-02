# Enjoy AI 작업 가이드

이 저장소는 취향 공유 플랫폼 Enjoy의 백엔드다. 과거 야구·좌석 추천 프로젝트와 구분한다. 사용자 지시가 이 문서보다 우선하며, 이미 승인된 작업을 반복 승인 요청으로 중단하지 않는다.

## 작업 시작 순서

1. `docs/PROJECT_CONTEXT.md` — 서비스 범위와 역할
2. `docs/PROJECT_STATUS.md` — 완료 근거, 미완료, 다음 작업
3. `docs/DECISIONS.md` — 확정 결정과 변경 이력
4. `docs/DEVELOPMENT_CONVENTION.md` — 팀 브랜치·커밋·PR·코드·테스트 규칙
5. `docs/COMMON_API_CONTRACT.md` — 확정 응답·목록·시간·리뷰 기준
6. `docs/REQUIREMENTS.md` — 관련 요구사항과 인수 조건
7. 관련 실제 코드·마이그레이션·테스트·Git 상태

작업 전 `Get-Location`과 `git status`로 위치·변경사항을 확인한다. Git이 아직 초기화되지 않았다면 오류를 상태로 기록하고 프로젝트 밖에서 git init하지 않는다. 문서와 코드가 다르면 차이를 명시한다. 구현 현황은 실제 코드·테스트로, 의도한 정책은 최신 사용자 결정으로 확인한다. 불확실한 제품 정책은 임의 확정하지 말고 필요한 항목만 질문한다.

## 현재 기술 기준

- Java 17, Spring Boot 3.5.16, Gradle Groovy DSL과 Wrapper 8.14.4.
- PostgreSQL 17, 현재 사용자 로컬 17.12, Spring Data JPA, Flyway.
- Spring Security, OAuth2 Client, Mail, Validation, Actuator, Lombok, DevTools.
- 현재 로컬 DB는 Windows에 직접 설치한 PostgreSQL이다. Compose·Docker가 기본 DB 실행 방법이라고 가정하지 않는다.
- 프론트는 별도 저장소의 Next.js16.4.6(App Router)·React19.3.0·TypeScript·Tailwind4.3.3·ESLint·npm. 로컬3000, NEXT_PUBLIC_API_URL=http://localhost:8080. Vite 기반이 아니다.
- Gemini 무료량만 사용. OpenAI 등 다른 유료 제공자로 바꾸거나 무료량 소진 시 자동 유료 전환하지 않는다.
- Swagger·JWT 라이브러리·Testcontainers·AWS·앱은 계획과 설치·구현 완료를 구분한다.

## 코드와 공통 계약

- 실제 기본 패키지는 `com.enjoybackend`다. `com.enjoy.backend`로 문서만 보고 바꾸지 않는다.
- 기능/도메인 단위 패키지를 사용한다. 상세 하위 구조는 실제 코드와 합의에 맞춘다.
- Controller에 비즈니스 로직을 몰아넣지 않는다. Entity를 API 입출력으로 직접 노출하지 않는다.
- 요청은 DTO·Bean Validation, 권한·상태·동시성 규칙은 서비스에서 검증한다.
- API는 `/api`, 날짜는 ISO 8601, 빈 목록은 배열. 목록은 page0부터20개 고정·size 요청 미노출. 응답·오류·시간 형식은 docs/COMMON_API_CONTRACT.md 확정 기준을 따른다.
- 인증 실패·권한 없음·대상 없음·검증 오류를 구분한다. 공통 보안·응답·라우터·DB 변경은 상대 담당 영향과 이유를 공유한다.
- 기능은 한 사람이 화면·API·DB·관리자·테스트까지 담당한다. 환경 초기 설정 담당과 기능 담당을 혼동하지 않는다.

## DB와 데이터

- 구조는 Flyway로 관리하고 `ddl-auto=validate` 유지. 적용된 `V1__init_schema.sql`을 고치지 않는다.
- 다음 변경은 미사용 버전의 `V숫자__설명.sql`. 두 사람이 마이그레이션 번호를 조율한다.
- 로컬 개인 테스트 데이터와 공통 개발 시드, 배포용 데이터를 분리한다. 개인 로컬 DB를 동기화하거나 배포로 복사하지 않는다.
- pgAdmin에서 구조만 바꾸고 끝내지 않는다. FK·UNIQUE·NULL·인덱스와 서비스 검증을 함께 검토한다.
- 환불·권한 예약·결과 저장은 같은 결제분의 상태를 잠금 아래 재확인한다. 재시도·콜백은 멱등 처리한다.
- DB·테이블·볼륨 삭제, Flyway clean/repair/baseline, 기존 마이그레이션 변경으로 오류를 우회하지 않는다. 데이터 변경의 필요성과 영향을 확인한다.

## 보안과 비용

- `.env`, 실행 설정, 비밀번호·DB_PASSWORD·JWT·Gemini·PG·OAuth 비밀키를 출력·커밋하지 않는다. 값 확인 대신 설정 존재 여부와 키 이름만 확인한다.
- 비밀값은 프론트 NEXT_PUBLIC_ 등 공개 환경변수에 넣지 않는다. 인증 문제를 해결하려고 trust 인증이나 전체 API permitAll을 적용하지 않는다.
- 로그의 임시 보안 비밀번호도 재출력하지 않는다. 새 채팅에 비밀값 입력을 요구하지 않는다.
- 타인 경험·저장 목록·초안·개인 추천·레터·결제·개인정보 접근을 차단한다. 공개 소개·프로필 취향·팔로우와 구분한다.
- 팀 월 상한 10,000원, 가능한 무료. 외부 실결제·AWS 유료 자원 생성·실제 정기 청구는 테스트 정책과 사용자 승인 범위를 확인한다.

## 검증과 인계

- 문서만 변경했으면 코드 테스트를 억지로 실행하지 말고 링크·모순·실제 파일 일치를 확인한다.
- 코드 변경은 관련 단위·API·DB 테스트를 실행한다. PostgreSQL 의존 검증을 H2 성공으로 대신하지 않는다.
- 기본 테스트는 현재 로컬 DB와 DB_PASSWORD가 필요할 수 있다. 비밀값을 로그에 노출하지 않으며 개인 DB를 무단 초기화하지 않는다.
- `./gradlew.bat compileJava`, `./gradlew.bat test` 등 실제 수행한 명령과 결과를 기록한다. 실행하지 않았다면 명시한다.
- 작업 후 `docs/PROJECT_STATUS.md`를 갱신한다. 중요한 정책·기술 변경은 `docs/DECISIONS.md`, 요구사항 변경은 `docs/REQUIREMENTS.md`도 함께 반영한다.
- 실패·미완료·다음 작업을 남기고 계획을 완료로 체크하지 않는다. 날짜는 한국 시간 실제 작업일 사용.
- 사용자 파일·미커밋 변경을 보존한다. 사용자 지시 없는 push·force push·reset·기존 파일 삭제 금지. 작업 브랜치는 팀 컨벤션의 {유형}/{도메인}-{작업명}#이슈번호를 사용하고 일반 PR은 develop으로 보낸다. 커밋은 [TYPE] 작업 내용#이슈번호. 과거 codex/ 기본값은 대체한다.

## 완료 보고

변경 내용과 파일, 검증 근거, 남은 문제, 다음 단계, 상태 문서 갱신 여부를 간결하게 보고한다. 문서 작성과 실제 기능 구현을 명확히 구분한다.
