# Enjoy 개발 컨벤션

작성일: 2026-12-02 · 프론트엔드와 백엔드 공통 협업 기준

기존 프로젝트의 예시·환경을 Enjoy 기준으로 수정했다. 제품 정책은 REQUIREMENTS와 최신 사용자 결정이 우선한다. 도입 예정 도구는 설치·실행 완료와 구분한다. 이 문서 작성만으로 GitHub 브랜치 보호나 테스트 도구가 설정되는 것은 아니다.

## 📁 1. Branch 명명 규칙

브랜치는 작업 종류, 관련 역할, 작업 목적이 명확하게 드러나도록 작성합니다.

### 브랜치 구조

| 브랜치명 | 용도 |
| --- | --- |
| `main` | Production 배포용 최종 브랜치 |
| `develop` | 프론트·백엔드 각 저장소의 개발 통합 브랜치 |
| `feature/*` | 새로운 기능 및 화면 개발 |
| `fix/*` | 기능 또는 화면 오류 수정 |
| `refactor/*` | 기능 변경 없는 코드 구조 개선 |
| `test/*` | 테스트 코드 추가 및 수정 |
| `docs/*` | 문서 추가 및 수정 |
| `hotfix/*` | Production 긴급 장애 수정 |
| `release/*` | 배포 및 버전 준비 |

### 브랜치 작성 형식

```
{작업유형}/{역할}-{작업명}#이슈번호
```

예시:

```
feature/auth-login#12
feature/content-list#24
feature/community-post-form#31
fix/auth-redirect#45
refactor/common-api-client#52
test/auth-login-form#61
docs/common-branch-guide#70
hotfix/auth-login-error#83
release/common-v0-1-0#90
```

### 역할명 (예시)

| 역할 | 설명 |
| --- | --- |
| `auth` | 로그인 및 회원가입 |
| `common` | 공통 기능 또는 여러 역할에 걸친 기능 |
| `content` | 콘텐츠 목록·상세·등록 요청 |
| `experience` | 개인 경험·저장 목록 |
| `community` | 소개·댓글·경험 후 답장·피드 |
| `profile` | 프로필·취향·팔로우·차단 |
| `recommendation` | AI 추천 |
| `letter` | AI 레터·발행 |
| `ai` | AI 초안·공통 작업 큐 |
| `billing` | 결제·이용권·구독·환불 |
| `notification` | 알림함 |
| `admin` | 관리자 기능 |

### 작성 규칙

- 브랜치명은 영문으로 작성합니다.
- 역할과 작업명은 영문 소문자·숫자·하이픈을 사용합니다. `/`는 유형 구분, `#숫자`는 이슈 번호 표기로 허용합니다.
- 언더스코어 `_`는 사용하지 않습니다.
- 이슈 번호 앞에는 하이픈을 추가하지 않습니다.
- 브랜치명만 보고 작업 범위를 알 수 있도록 작성합니다.

---

## 🔀 2. Branch 운영 방식

### 일반 작업

일반 작업 브랜치는 `develop`에서 생성하고 `develop`으로 PR을 보냅니다.

```
develop
├── feature/*
├── fix/*
├── refactor/*
├── test/*
└── docs/*
```

작업 흐름:

```
develop 최신화
→ 작업 브랜치 생성
→ 기능 개발
→ 작업 브랜치 Push
→ develop 대상 PR 생성
→ 코드 리뷰
→ develop 병합
```

브랜치명에서 역할은 사람의 프론트/백엔드 담당이 아니라 기능 도메인입니다. 한 사람이 기능 전체를 맡는 원칙을 유지합니다. 이슈 번호는 해당 저장소 기준입니다. 두 저장소 연결 작업은 이슈 링크를 서로 기록합니다.

`develop`이 아직 없다면 팀이 `main`에서 한 번만 생성·공유한 후 시작합니다. 문서를 읽었다고 이미 존재한다고 가정하지 않습니다.

작업 시작 전:

```bash
git switch develop
git pull origin develop
```

작업 브랜치 생성 예시:

```bash
git switch -c "feature/auth-login#12"
```

### Production 배포

배포할 기능이 모두 `develop`에 병합되면 Release PR을 생성합니다.

```
develop → main
```

`main` 브랜치에는 직접 Push하지 않습니다.

### Hotfix

Production에서 긴급한 장애가 발생한 경우 `main`을 기준으로 Hotfix 브랜치를 생성합니다.

```
main
→ hotfix/*
→ main
→ Production 배포 확인
→ 동일한 수정 내용을 develop에 반영
```

---

## ✍️ 3. Commit Message 규칙

커밋 메시지는 다음 형식을 사용합니다.

```
[TYPE] 작업 내용#이슈번호
```

예시:

```
[FEATURE] 로그인 화면 구현#12
[FIX] 로그인 후 이동 경로 오류 수정#24
[REFACTOR] 공통 API 요청 로직 분리#31
[TEST] 로그인 폼 유효성 검사 테스트 추가#42
[DOCS] GitHub 협업 규칙 수정#55
[HOTFIX] Production 로그인 불가 문제 수정#68
[RELEASE] v0.1.0 배포 준비#74
```

### Type 종류

| Type | 설명 |
| --- | --- |
| `FEATURE` | 새로운 기능 또는 화면 추가 |
| `FIX` | 기능, UI 또는 API 오류 수정 |
| `REFACTOR` | 기능 변경 없는 코드 구조 개선 |
| `TEST` | 테스트 코드 추가 및 수정 |
| `DOCS` | 문서 추가 및 수정 |
| `HOTFIX` | Production 긴급 장애 수정 |
| `RELEASE` | 배포 및 버전 관련 작업 |

### 작성 규칙

- Type은 대문자로 작성합니다.
- Type은 대괄호로 감쌉니다.
- Type 뒤에는 한 칸 띄어씁니다.
- 작업 내용은 50자 이내로 작성합니다.
- 작업 내용 끝에는 마침표를 붙이지 않습니다.
- 완료형보다 명령문 형태로 작성합니다.
- 관련 이슈가 있다면 마지막에 이슈 번호를 작성합니다.

좋은 예시:

```
[FEATURE] 콘텐츠 목록 조회 구현#15
```

피해야 할 예시:

```
콘텐츠 목록 조회 기능을 구현했습니다.
```

### 커밋 본문

추가 설명이 필요한 경우 커밋 본문에는 **무엇을 변경했는지**, **왜 변경했는지** 작성합니다.

```
[FIX] 로그인 오류 메시지 분기 처리#24

중복 로그인과 토큰 만료 상황에서 동일한 안내 문구가 표시되는 문제를 수정했습니다.
백엔드 오류 코드를 기준으로 사용자 안내 문구를 분리했습니다.
```

---

## 🔖 4. Issue 규칙

작업을 시작하기 전에 관련 이슈를 생성합니다.

### Issue 종류

- FEATURE
- FIX
- REFACTOR
- TEST
- DOCS
- HOTFIX
- RELEASE

### Issue 작성 내용

- 작업 목적
- 관련 역할
- 상세 작업 내용
- 관련 화면 및 라우트
- API 및 데이터 연동
- 완료 조건
- 관련 브랜치
- 참고 자료

이슈 생성 후 이슈 번호를 포함해 브랜치를 생성합니다.

```
feature/content-list#15
```

---

## 🔗 5. Pull Request 규칙

### PR 제목

```
[TYPE] 작업 내용
```

예시:

```
[FEATURE] 로그인 화면 구현
[FIX] 소개 작성 검증 오류 수정
[REFACTOR] API 요청 모듈 구조 개선
[TEST] 콘텐츠 검색 테스트 추가
[DOCS] GitHub 협업 규칙 수정
[HOTFIX] Production 로그인 장애 수정
[RELEASE] v0.1.0 초기 기능 배포
```

### PR 작성 규칙

- 관련 이슈를 연결합니다.
- 작업 내용을 구체적으로 작성합니다.
- 변경된 화면이 있다면 스크린샷을 첨부합니다.
- 테스트 방법과 결과를 작성합니다.
- 리뷰가 필요한 부분을 작성합니다.
- 작성자 외 팀원 1명 승인, 수정 요청·충돌 해결·실행 가능한 필수 검사 통과 후 Squash Merge합니다.
- 병합 후 사용이 끝난 작업 브랜치를 정리합니다.

프론트와 백엔드 모두 아래 Base 기준을 적용합니다. 실제 원격 브랜치·보호 규칙은 별도 설정 후 확인합니다.

- 일반 PR의 Base 브랜치는 `develop`으로 설정합니다.
- Release PR의 Base 브랜치는 `main`으로 설정합니다.
- Hotfix PR의 Base 브랜치는 `main`으로 설정합니다.

이슈 참조는 PR 본문에 `Refs #12`로 기록할 수 있습니다. 자동 종료를 원하면 `Closes #12`를 사용하되, GitHub는 기본 브랜치를 대상으로 하는 PR에서 종료 키워드를 해석합니다. `develop`이 기본 브랜치가 아니라면 develop 병합만으로 자동 종료를 기대하지 않습니다. 기능 PR이 develop에 병합되고 필요한 확인이 끝나면 이슈를 종료합니다. 자동 종료되지 않으면 직접 종료합니다.

같은 저장소 이슈 종료 예시:

```
Closes #12
```

---

## 💻 6. 코드 작성 규칙

### 공통 규칙

- 함수와 변수는 하나의 역할만 수행하도록 작성합니다.
- 컴포넌트의 책임이 커지면 작은 단위로 분리합니다.
- 함수가 어떤 역할을 하는지 필요한 경우 주석으로 설명합니다.
- 주석은 코드 자체보다 해당 구현을 선택한 이유를 설명합니다.
- 의미 없는 축약어를 사용하지 않습니다.
- 사용하지 않는 코드와 주석은 제거합니다.
- 디버깅용 `console.log`는 작업 완료 전에 제거합니다.

### 네이밍 규칙

| 대상 | 규칙 | 예시 |
| --- | --- | --- |
| 변수 및 함수 | camelCase | `getUserInfo`, `isLoading` |
| React 컴포넌트 | PascalCase | `LoginForm`, `ProjectCard` |
| 상수 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| 커스텀 훅 | `use` 접두사 + camelCase | `useAuth`, `useProjectForm` |
| 컴포넌트 파일 | PascalCase | `LoginForm.tsx` |
| 훅 파일 | camelCase | `useAuth.ts` |
| 유틸리티 파일 | camelCase | `formatDate.ts` |
| 타입 및 인터페이스 | PascalCase | `ProjectResponse` |
| CSS 클래스 | kebab-case | `login-button` |

Next.js의 `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `route.ts` 등 예약 파일명은 프레임워크 규칙을 따릅니다. 파일명 PascalCase 규칙을 적용해 바꾸지 않습니다. Server Component를 기본으로 두고 상태·이벤트·브라우저 API가 필요한 경계만 Client Component로 구성합니다. `"use client"`를 모든 파일에 넣지 않습니다.

### TypeScript 규칙

- `var`는 사용하지 않습니다.
- 변경되지 않는 값은 `const`를 사용합니다.
- 값이 변경되어야 하는 경우에만 `let`을 사용합니다.
- `any` 타입은 사용을 지양합니다.
- `any`가 불가피하다면 사용 이유를 주석으로 작성합니다.
- API 요청 및 응답 데이터에는 타입을 작성합니다.
- 컴포넌트 Props 타입을 명시합니다.
- 중복되는 타입은 공통 타입으로 분리합니다.

### React 규칙

- 함수형 컴포넌트를 사용합니다.
- 일반 컴포넌트와 함수는 기본적으로 화살표 함수로 작성합니다. Next.js가 지정한 page·layout·Route Handler export와 서버/클라이언트 제약은 프레임워크 규칙을 우선합니다.
- 하나의 컴포넌트가 너무 많은 역할을 담당하지 않도록 분리합니다.
- 반복되는 로직은 커스텀 훅으로 분리합니다.
- 중첩 삼항 연산자는 사용을 지양합니다.
- 중첩 삼항 연산자가 불가피한 경우 동작을 설명하는 주석을 작성합니다.
- 리스트 렌더링 시 안정적인 `key`를 사용합니다.
- 불필요한 상태와 Effect 사용을 줄입니다.

---

## 🎨 7. Styling 규칙

- Tailwind CSS 유틸리티 클래스를 사용합니다.
- 별도 CSS 파일 생성은 공통 스타일 등 필요한 경우로 제한합니다.
- 동일한 스타일 조합이 반복되면 컴포넌트로 분리합니다.
- 인라인 스타일은 동적으로 계산되는 값에만 사용합니다.
- 임의의 색상보다 프로젝트 디자인 토큰을 우선 사용합니다.
- 모바일과 데스크톱 화면을 모두 확인합니다.

---

## 📂 8. 폴더 구조

Next.js App Router와 도메인 단위 구조를 사용합니다.

코드는 **페이지를 구성하는 코드**, **기능별 코드**, **여러 기능에서 공유하는 코드**로 나누어 관리합니다.

여기서 ‘도메인’은 로그인·회원가입, 게시글, 알림처럼 **관련된 기능을 묶은 단위**를 뜻합니다.

**폴더 구조 예시**

아래는 구조를 설명하기 위한 예시입니다. 모든 폴더를 처음부터 만들 필요는 없으며, 개발하면서 필요한 폴더만 추가합니다.

```
src/
├── app/                         # 페이지와 URL 경로 구성
│   ├── (auth)/                  # 로그인·회원가입 페이지를 묶는 그룹
│   │   ├── login/
│   │   │   └── page.tsx         # 로그인 페이지: /login
│   │   └── signup/
│   │       └── page.tsx         # 회원가입 페이지: /signup
│   ├── admin/
│   │   └── page.tsx             # 관리자 페이지: /admin
│   ├── layout.tsx               # 전체 페이지의 공통 틀
│   └── page.tsx                 # 메인 페이지: /
│
├── features/                    # 기능별 코드
│   ├── auth/                    # 로그인·회원가입 기능
│   │   ├── components/          # 로그인 폼 등 인증 전용 UI
│   │   ├── hooks/               # 인증 관련 상태·동작 처리
│   │   ├── services/            # 로그인·회원가입 API 호출
│   │   ├── types/               # 인증 관련 데이터 타입
│   │   └── utils/               # 입력값 검증 등 보조 함수
│   └── common/                  # 여러 기능이 공유하는 기능 코드
│
├── components/
│   └── ui/                      # 공통 버튼, 입력창, 모달
│
├── hooks/                       # 여러 기능에서 사용하는 훅
├── lib/                         # 공통 API 요청 도구·외부 SDK 설정
├── services/                    # 여러 기능이 공유하는 API 호출
├── types/                       # 프로젝트 공통 데이터 타입
└── utils/                       # 프로젝트 공통 계산·변환 함수
```

### 폴더 작성 규칙

### 1. 페이지와 경로 — `src/app`

- 페이지, 레이아웃, 라우팅 관련 코드를 작성합니다.
- 라우팅은 URL에 따라 어떤 페이지를 보여줄지 정하는 것을 뜻합니다.
- `page.tsx`는 해당 경로의 페이지를 정의합니다.
- `layout.tsx`는 여러 페이지에서 공유하는 화면의 틀을 정의합니다.
- 복잡한 기능 로직은 `features`로 분리합니다.

| 파일 위치 | 접속 주소 |
| --- | --- |
| `app/page.tsx` | `/` |
| `app/(auth)/login/page.tsx` | `/login` |
| `app/(auth)/signup/page.tsx` | `/signup` |
| `app/admin/page.tsx` | `/admin` |

`(auth)`처럼 괄호로 감싼 폴더는 **Route Group**입니다. 관련 페이지를 묶거나 그룹별 레이아웃을 적용할 때 사용하며, 폴더 이름은 URL에 포함되지 않습니다.

**괄호는 페이지를 비공개로 만드는 기능이 아닙니다.** 로그인 여부 확인이나 관리자 접근 제한은 별도로 구현해야 합니다.

### 2. 기능별 코드 — `src/features`

특정 기능에서만 사용하는 코드를 한곳에 모읍니다.

예를 들어 로그인·회원가입 기능은 `features/auth`에 작성합니다.

| 하위 폴더 | 역할 | 예시 |
| --- | --- | --- |
| `components` | 해당 기능 전용 화면 요소 | 로그인 폼 |
| `hooks` | 해당 기능의 상태·동작을 재사용하는 훅 | 로그인 상태 확인 |
| `services` | 해당 기능 전용 API 호출 | 로그인 요청 |
| `types` | 해당 기능의 데이터 형태 정의 | 로그인 요청 타입 |
| `utils` | 계산·변환·검증 함수 | 이메일 형식 검사 |

여러 도메인이 공유하는 기능 코드는 `features/common`에 둡니다. 단순 버튼 같은 공통 UI나 일반적인 계산 함수는 각각 `components/ui`, `utils`에 둡니다.

### 3. 공통 UI — `src/components/ui`

여러 기능에서 사용하는 버튼, 입력창, 모달 등을 작성합니다.

- 로그인 화면과 게시글 화면에서 함께 쓰는 버튼 → `components/ui`
- 로그인 화면에서만 쓰는 로그인 폼 → `features/auth/components`

### 4. 공통 훅 — `src/hooks`

여러 기능에서 반복해서 사용하는 상태·동작을 커스텀 훅으로 작성합니다.

예를 들어 여러 화면이 사용하는 화면 크기 감지 훅은 `hooks`에, 인증 기능에서만 사용하는 훅은 `features/auth/hooks`에 둡니다.

### 5. 공통 연결·설정 — `src/lib`

API 클라이언트, 인증·쿠키 처리 도구, 외부 SDK 초기화처럼 다른 기능의 기반이 되는 코드를 작성합니다.

API 클라이언트는 백엔드 주소, 요청 헤더, 응답·오류 처리 등을 공통으로 관리하는 도구입니다.

```
lib/api.ts → 공통 API 요청 방법 정의
```

### 6. API 호출 — `services`

`lib`의 공통 API 클라이언트를 사용하여 실제 API 요청 함수를 작성합니다.

| 사용 범위 | 위치 |
| --- | --- |
| 여러 기능에서 공유 | `src/services` |
| 특정 기능에서만 사용 | `src/features/<기능명>/services` |

```
lib/api.ts
└── 공통 요청 방법 정의

features/auth/services/login.ts
└── 공통 요청 도구를 사용해 로그인 API 호출
```

컴포넌트마다 별도의 API 클라이언트를 만들지 않고 공통 도구를 사용합니다.

### 7. 공통 타입 — `src/types`

프로젝트 전체에서 사용하는 데이터 형태를 정의합니다.

특정 기능에서만 사용하는 타입은 해당 기능의 `types`에 둡니다.

### 8. 공통 순수 함수 — `src/utils`

날짜 표시, 숫자 포맷, 데이터 변환처럼 여러 기능에서 사용하는 함수를 작성합니다.

순수 함수는 같은 입력에 같은 결과를 반환하며, 외부 상태 변경이나 API 요청 같은 부수 효과가 없는 함수를 뜻합니다.

특정 기능에서만 사용하는 함수는 해당 기능의 `utils`에 둡니다.

### 공통 운영 원칙

- 기존 코드와 폴더를 먼저 확인하고 같은 역할의 코드를 재사용합니다.
- 특정 기능에서만 사용하는 코드는 해당 기능 폴더에 둡니다.
- 여러 기능이 공유할 필요가 생기면 적절한 공통 폴더로 분리합니다.
- 폴더 위치가 애매한 경우 팀원과 먼저 논의합니다.
- 현재 전역 상태 관리 라이브러리는 사용하지 않습니다. 도입이 필요하면 팀원과 논의한 후 결정합니다.

---

## 🧪 9. 테스트와 검증

### 실제 현재 상태

프론트 package.json에는 dev·build·start·lint만 있다. Jest·Playwright 및 test·test:e2e 스크립트는 아직 없다. 채택한 테스트 방향과 현재 설치 상태를 구분한다. 백엔드는 JUnit5와 Spring Boot Test·Security Test를 사용하며 Testcontainers는 필요 시 도입한다.

| 구분 | 현재 실행 | 도입 후 계획 |
|---|---|---|
| 프론트 빌드·타입 | npm.cmd run build | 유지 |
| 프론트 정적 검사 | npm.cmd run lint | 유지 |
| 프론트 단위·컴포넌트 | 아직 도구·스크립트 없음 | Jest, unit-tests/ |
| 프론트 E2E | 아직 도구·스크립트 없음 | Playwright, tests/ |
| 백엔드 컴파일 | .\gradlew.bat compileJava | 유지 |
| 백엔드 테스트 | .\gradlew.bat test | DB 의존 검증 환경 분리·Testcontainers 검토 |

테스트 도입 시 설치·설정·스크립트·예시 테스트를 같이 PR로 추가한다. 그 전에는 npm run test/test:e2e 성공을 요구하거나 실행했다고 기록하지 않는다. 기본 contextLoads는 DB_PASSWORD와 로컬 DB가 필요할 수 있으며 개인 DB 초기화로 우회하지 않는다.

- 핵심 정상·예외 흐름과 API 성공·실패, 로딩·오류·빈 상태를 검증한다.
- 순서에 의존하지 않는 테스트를 작성한다. DB 테스트는 개인 데이터를 지우지 않는 격리 환경을 사용한다.
- AI 저장·사용 확정·환불·재시도·콜백의 중복 처리를 검증한다. 실제 Gemini 대량 호출은 부하 테스트와 분리한다.
- PR에는 실행한 명령과 결과를 쓰고 미실행 항목과 이유를 명시한다. 문서만 바뀌면 링크·정합성을 확인하고 코드 테스트를 억지로 실행하지 않는다.

---

## 🛠️ 10. 개발 환경 및 설정

- **Framework:** Next.js App Router
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Package Manager:** npm
- **Unit Test:** Jest 도입 예정 — 현재 미설치
- **E2E Test:** Playwright 도입 예정 — 현재 미설치
- **Local Server:** `npm run dev`
- **Local Port:** 프론트 `3000`, 백엔드 `8080`, Windows PostgreSQL `5432`
- **Environment File:** `.env.local`

현재 확정 프론트: Next.js16.4.6·React19.3.0·TypeScript5.9.3·Tailwind4.3.3·ESLint9.39.5(현재 잠금파일 기준). npm 사용, 구체 버전은 package.json·package-lock.json으로 공유합니다. Node는 팀 기준을 통일하고 버전을 기록합니다. 도입하지 않은 전역 상태 라이브러리를 임의 추가하지 않습니다.

백엔드: Java17·Spring Boot3.5.16·Gradle Wrapper8.14.4·PostgreSQL17·JPA·Flyway. 로컬은 각자 Windows PostgreSQL을 사용합니다. 배포는 별도 DB입니다. compose.yaml의5433은 선택 예시이며 현재 기본 주소와 혼용하지 않습니다.

프론트 루트 `.env.local`:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:8080
```

Next.js 환경변수는 변경 후 개발 서버를 재시작합니다. NEXT_PUBLIC_은 브라우저에 공개되므로 비밀키를 넣지 않습니다. 백엔드 DB_PASSWORD는 IntelliJ 실행 환경변수 또는 실행 프로세스에 주입하며 .env 자동 로딩을 가정하지 않습니다.

환경변수 파일은 GitHub에 올리지 않습니다.

```
.env
.env.local
.env.development.local
.env.production.local
.env*.local
```

공유할 환경변수 이름은 `.env.example`에 작성하고 비밀값은 넣지 않습니다. 공개 로컬 API 주소는 예시 값으로 공유할 수 있습니다.

---

## 💬 11. 코드 리뷰 원칙

- 수정 요청에는 이유를 함께 작성합니다.
- 가능한 경우 대안을 함께 제시합니다.
- 이해되지 않는 코드는 질문 형태로 리뷰합니다.
- 칭찬과 긍정적인 피드백도 적극적으로 작성합니다.
- 긴급하지 않은 리뷰는 충분한 검토 시간을 제공합니다.

---

## 📌 12. 버전 관리 규칙

프로젝트 버전은 다음 형식을 사용합니다.

```
vMAJOR.MINOR.PATCH
```

예시:

```
v0.1.0
v0.2.0
v0.2.1
```

### Version Update 기준

| 유형 | 증가 예시 | 기준 |
| --- | --- | --- |
| `MAJOR` | `v1.0.0 → v2.0.0` | 기존 버전과 호환되지 않는 구조 또는 사용 방식 변경 |
| `MINOR` | `v1.0.0 → v1.1.0` | 새로운 기능, 화면 또는 API 연동 추가 |
| `PATCH` | `v1.0.0 → v1.0.1` | 버그, UI, 성능 또는 문서 수정 |

---

## 📖 13. Release 규칙

여러 작업이 `develop`에 병합되고 배포 준비가 완료되면 Release PR을 생성합니다.

```
feature/* → develop
fix/* → develop
refactor/* → develop
test/* → develop
docs/* → develop

develop → main
```

### Release Note 분류

- `Added`: 새로 추가된 기능
- `Changed`: 기존 기능, UI, 구조 또는 로직 변경
- `Fixed`: 버그 및 오류 수정

Release PR에는 다음 내용을 포함합니다.

- 배포 버전
- 포함된 기능과 수정 사항
- 관련 이슈와 PR
- 통합 테스트 결과
- 배포 전 확인 사항
- 배포 후 확인 사항
- 위험 요소
- 롤백 계획

---

## 🏷️ 14. Git Tag

Production 배포가 완료되면 해당 버전의 Git Tag를 생성합니다.

```bash
git tag v0.1.0
git push origin v0.1.0
```

태그 목록 확인:

```bash
git tag
```

잘못 생성한 로컬 태그 삭제:

```bash
git tag -d v0.1.0
```

공유된 태그는 임의로 삭제·이동하지 않습니다. 잘못된 원격 태그는 팀 합의와 영향 확인 후 별도 절차로 정리합니다.

---
## 15 백엔드 코드와 Flyway

- 기본 패키지는 실제 코드의 `com.enjoybackend`. 클래스 PascalCase, 메서드·변수 camelCase, 상수 UPPER_SNAKE_CASE, SQL 이름 snake_case.
- 기능별 패키지에 Controller·서비스·Repository·DTO를 필요한 만큼 분리. Entity를 API 응답으로 직접 반환하지 않는다.
- 입력은 Bean Validation, 타인 데이터·차단·상태는 서버 권한 검증. 공통 보안·오류·응답·CORS 변경은 상대와 공유한다.
- Java17 문법·API 기준 유지. 비밀번호·토큰·Gemini/PG/OAuth 비밀값을 로그·문서에 남기지 않는다.
- JPA ddl-auto=validate, 스키마는 Flyway. 이미 적용한 `V1__init_schema.sql`은 수정 금지.
- DB 변경 전 최신화하고 노션에 다음 버전·담당·변경 내용을 예약한다. `V2__add_content_field.sql`과 `V2__add_user_field.sql`은 설명이 달라도 중복 버전이다.
- 버전 번호만 나누지 말고 PR 병합·적용 순서도 맞춘다. V2 전에 V3을 적용하지 않도록 조율한다. 기존 누락을 outOfOrder·repair·baseline으로 임의 우회하지 않는다.
- 데이터 구조는 SQL 파일로 공유, 개인 로컬 데이터는 자동 동기화하지 않는다. 공통 개발 시드는 운영/배포 데이터와 분리한다.

## 16 API 기록과 공통 변경

- 각 담당자가 API를 만들면서 노션에 즉시 기록한다. 경로·메서드·담당·화면·권한·요청/응답·실패·진행 상태를 포함한다.
- 다른 기능과 연결되는 계약은 구현 전에 필요한 필드·상태를 공유한다. 실제 구현과 노션이 달라지면 같이 수정한다.
- API는 /api, 날짜는 ISO8601, 목록은20개 기준. 공통 응답·오류·페이지·시간 계약은 사용자 승인으로 확정되었으며 [공통 API 계약](COMMON_API_CONTRACT.md)을 따른다.
- 주요 경합·멱등성 규칙은 REQUIREMENTS와 DECISIONS 참조. 클라이언트 버튼 비활성화만으로 서버 중복 처리를 대신하지 않는다.
- 공통 파일·잠금파일·Flyway를 변경하면 이유와 영향을 PR에 적는다. package-lock.json 변경을 무조건 삭제하거나 npm audit fix --force를 임의 실행하지 않는다.

## 17 AI 작업과 인계

- 루트 AGENTS와 연결 문서, 실제 코드를 먼저 읽는다. 이 컨벤션은 과거 codex/ 접두어 및 소문자 conventional commit 예시를 대체한다.
- 작업 이슈와 팀 브랜치 규칙을 사용한다. 이슈를 만들지 않았다면 임의 번호를 지어내지 않는다.
- 작업 후 상태 문서를 갱신하고 정책 변경은 결정 기록에 남긴다. 기능별 풀스택 단독 담당과 환경 초기 설정 담당을 구분한다.
- 이 문서 갱신으로 브랜치·이슈·보호 규칙·Jest·Playwright를 자동 생성하지 않는다. 실제 설정·실행 결과를 별도로 기록한다.

참고: GitHub 이슈 자동 종료 조건 https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue

## 18 확정 공통 API와 협업 계약 2026-12-02

상태: 확정. [COMMON_API_CONTRACT.md](COMMON_API_CONTRACT.md)가 세부 형식의 기준이다.

- 성공 ApiResponse(timestamp/status/code/message/data), 오류 ErrorResponse(timestamp/status/errorCode/message/fieldErrors/traceId). details는 필요한 API에만 명세한 구조로 제공.
- 오류 코드는 의미 기반 영문 대문자·언더스코어. fieldErrors 기본[], 빈 데이터 성공200+data:null. 초기204 미사용, 생성201, 비동기 접수202.
- 모든 초기 목록 page0 시작·20개 고정, 요청 size 미노출. content/page/size/totalElements/totalPages/first/last. 커서·최대100개는 초기 제외.
- 발생시각 UTC·ISO8601, 화면KST, 날짜는 날짜 타입. 이용기간 시작 포함·종료 제외. 기존 레터·월권 달력 정책 유지.
- 사람1명 승인·Squash Merge, develop 병합 후 필요한 확인 완료 시 이슈 종료. 기존 브랜치 형식 유지.
- 공통 백엔드 기반은 사용자, 프론트 API 클라이언트·레이아웃은 팀원 초기 구성. API는 구현하면서 노션 갱신, 연결 계약은 사전 공유.
- 이미지 로컬 저장, DB 식별자·메타데이터, 저장소 접근 분리 후 배포 시S3 연결. 경로·업로드/삭제 API는 기능 착수 시 상세화.
- CodeRabbit Private·무료만, 추가 과금·공개 전환 없음, 사람 리뷰 대체/필수 병합 조건 아님. 설치·기능 확인은 별도.
- 위 내용은 정책 확정이며 DTO·CORS·traceId·테스트·GitHub 설정·도구 설치 완료는 아니다.
