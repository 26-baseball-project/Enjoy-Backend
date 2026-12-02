# Enjoy 프로젝트 컨텍스트

## 서비스와 범위

직접 경험한 영화·책·장소·음악을 소개하고 다른 사람의 취향을 발견하는 커뮤니티다. 핵심 가치 순서는 실제 경험 → 취향 소개 → 사람 발견. 음악은 곡·앨범·아티스트를 지원한다. 만14세 이상, 2명 풀스택 포트폴리오 프로젝트이며 개발 목표 기간은 약1개월이다.

반응형 웹 우선, 이후 앱. 콘텐츠는 관리자 등록·수정, 없는 콘텐츠는 회원이 등록 요청. 단기간 개발을 위해 직접 준비한 가상 콘텐츠 데이터를 사용한다. 현재 지도/GIS·좌표·모임·영화 예매·책 구매는 제외한다. 장소는 가상 주소 텍스트다. 실제 판매 대상은 AI 추천권과 초안 월 이용권의 PG 테스트 결제다.

## 사용자 흐름

회원가입·로그인 → 관심 설정 → 콘텐츠 탐색 → 본인 경험 기록 → 소개 공개 → 팔로우·태그 피드 → 경험 예정 저장 → 실제 경험 → 원 소개에 경험 후 답장.

AI A는 경험 메모를 초안으로 정리하고 사용자가 확인 후 게시한다. AI 추천은 조건에 맞는 등록 콘텐츠3개와 이유를 제공한다. AI B는 화·금 오전8시 신규 소개1장을 레터로 전달한다. 구체 조건은 REQUIREMENTS 참조.

## 기능 소유권

| 담당 | 기능 전체 범위 |
|---|---|
| 사용자 | 콘텐츠·등록 요청·관리자, AI B 레터, AI 추천, 상품·주문·PG3종 직접 연동·권한·구독·환불·원장, 공통 AI 큐·Docker·CI/CD·AWS 기반 |
| 팀원 | 계정·메일·소셜3종·토큰, 프로필·취향·팔로우·차단, 경험·저장·소개·사진·회차·댓글·답장·피드/검색, 알림·신고/검수, AI A 초안 |

각자가 맡은 기능의 프론트·백엔드·DB·관리자·테스트를 끝까지 담당한다. 초기 환경은 사용자 백엔드, 팀원 프론트로 분담한다. 프론트 담당자만 프론트를 개발한다는 의미가 아니다. 연결되는 공통 API는 먼저 합의한다.

## 로컬 실행 기준

- 작업 폴더: `C:\EnjoyProject\enjoy-backend`
- 실제 패키지: `com.enjoybackend`, main: `EnjoyBackendApplication`
- Java17 / Boot3.5.16 / Gradle8.14.4 / PostgreSQL17
- DB `localhost:5432/enjoy_dev`, 사용자 `enjoy`, 환경변수 `DB_PASSWORD`
- 로컬 Windows PostgreSQL을 각자 사용. pgAdmin은 관리 도구이며 팀원 DB 동기화 도구가 아니다.
- 배포는 별도 DB와 배포용 데이터 사용. 로컬 더미를 자동으로 옮기지 않는다.

IntelliJ Project SDK와 Gradle JVM을17로 맞추고 실행 설정에 DB_PASSWORD를 넣는다. `.env`가 존재한다고 Spring이 자동으로 읽는 것은 아니다. 환경변수를 설정한 PowerShell에서는 `./gradlew.bat bootRun`을 사용한다.

## 코드와 문서 구분

현재 구현은 프로젝트 뼈대·DB 연결·V1 생성까지다. 계정·콘텐츠·AI·결제 기능은 아직 미구현이다. Swagger·Testcontainers·인증 보안 구성·프론트 버전·AWS 구성을 완료로 간주하지 않는다.

설계상의 패키지 예: common, identity, content, experience, community, notification, ai, recommendation, letter, billing, administration. 아직 실제 디렉터리로 전부 생성한 것은 아니다.

## 자료

- 상세 요구사항은 저장소의 `docs/REQUIREMENTS.md`에서 읽는다.
- 피그마: https://stamp-morse-04958920.figma.site
- 원본 명세 v4는 작성 PC의 `C:\Users\cheay\Desktop\취향_공유_플랫폼_상세_요구사항_명세서_v4.docx`에서 확인했다. 동료 PC에 이 경로가 있다고 가정하지 않는다.
- 사용자 지정 원격: https://github.com/26-baseball-project/Enjoy-Backend.git (야구 조직 이름은 유지하되 Enjoy 전용 저장소). 로컬 main 연결 완료, 푸시 인증 상태는 PROJECT_STATUS 참조.

2026-12-02 확인: 프론트는 Next.js16.4.6·React19.3.0·Tailwind4.3.3·TypeScript5.9.3·ESLint9.39.5(잠금파일), 포트3000. 과거 React/Vite 제안은 대체됨. 협업은 docs/DEVELOPMENT_CONVENTION.md 적용.

## 확정 공통 기준

2026-12-02 승인. docs/COMMON_API_CONTRACT.md 참조. 응답·오류·페이지·시간·PR 기준은 더 이상 공통 미정 사항이 아니다. 이미지 로컬 저장→저장소 분리→배포 시S3 연결 방향 확정. 세부 경로·API는 기능 착수 시 명세화. 사용자 공통 백엔드, 팀원 공통 프론트 초기 구성. CodeRabbit은 Private·무료만 사용한다. 실제 구현과 설치는 아직 별도 단계다.
