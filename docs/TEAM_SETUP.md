# Enjoy 팀원 로컬 개발환경 설정 가이드

2026년 11월 29일 기준 · Windows · 저장소 복제부터 DB 생성과 첫 실행까지

이 문서를 따라 팀원 PC에 별도의 PostgreSQL DB를 만들고, GitHub에서 받은 백엔드를 실행합니다. 작성자 PC의 비밀번호·DB·IntelliJ 실행 설정은 Git에 올라가지 않으므로 직접 설정해야 합니다.

## 1 현재 준비된 것과 직접 준비할 것

| Git에서 받는 것 | 팀원 PC에서 직접 설정할 것 |
| --- | --- |
| 백엔드 코드와 build.gradle | JDK17 설치·JAVA_HOME·IntelliJ SDK/Gradle JVM |
| Gradle Wrapper 8.14.4 | PostgreSQL17 설치·서비스 실행 |
| application.yaml의 DB 접속 형식 | enjoy 역할·비밀번호·enjoy_dev DB |
| V1 SQL과 AI 인계 Markdown | 실행 환경변수 DB_PASSWORD·DB 접속 확인 |

저장소: https://github.com/26-baseball-project/Enjoy-Backend.git

코드 기준: Java17 / Boot3.5.16 / Gradle8.14.4 / PostgreSQL17. 작성자 PC의 DB는17.12입니다. 팀원은 새 Spring 프로젝트를 생성하거나 build.gradle을 다시 작성하지 않습니다.

## 설치할 프로그램

| 지금 필수 | 설명 |
| --- | --- |
| Git for Windows | 저장소 다운로드와 협업 |
| Temurin JDK17 | JRE가 아니라 JDK. 일반 Intel/AMD PC는 Windows x64 MSI |
| IntelliJ IDEA | 기존 설치 사용 가능 |
| PostgreSQL17 + pgAdmin4 | 로컬 DB 서버와 관리 도구 |

프론트도 맡으므로 Node.js·npm·VS Code를 준비합니다. Docker·Redis·AWS CLI·Python·Android Studio는 현재 백엔드 기동의 필수 조건이 아닙니다. Docker DB와 Windows DB를 동시에 준비할 필요는 없습니다.

## 공식 참고

PostgreSQL: https://www.postgresql.org/download/windows/
JDK MSI: https://adoptium.net/installation/windows/
Gradle JVM: https://www.jetbrains.com/help/idea/gradle-jvm-selection.html

# 2 저장소 받기와 Java 설정

## 빈 상위 폴더에서 한 번만 clone

```
New-Item -ItemType Directory -Path 'C:\EnjoyProject' -Force
Set-Location 'C:\EnjoyProject'
git clone https://github.com/26-baseball-project/Enjoy-Backend.git enjoy-backend
Set-Location enjoy-backend
git status
git remote -v
```

enjoy-backend 폴더가 이미 있으면 위 clone을 반복하지 말고 기존 폴더를 확인합니다. clone하면 .git과 origin도 만들어지므로 git init·remote add를 다시 하지 않습니다. 비공개 저장소 접근이 안 되면 조직 초대 수락과 로그인 계정 권한을 확인합니다.

## Java 명령 확인

```
java -version
javac -version
where.exe java
where.exe javac
$env:JAVA_HOME
```

java와 javac가 모두17이어야 합니다. JAVA_HOME은 본인 PC의 JDK17 폴더이며 bin을 붙이지 않습니다. Path에는 해당 JDK의 bin이 우선되어야 합니다. 작성자의 C:\env 경로가 팀원 PC에도 있다고 가정하지 마세요. 수정 뒤 터미널과 IntelliJ를 재실행합니다.

## IntelliJ에서 기존 프로젝트 열기

File → Open → C:\EnjoyProject\enjoy-backend 선택. Gradle 프로젝트로 불러옵니다. 새 프로젝트 생성 메뉴는 사용하지 않습니다.

| 설정 위치 | 값 |
| --- | --- |
| File → Project Structure → Project SDK | 본인 PC의 JDK17 |
| Language level | 17 또는 SDK default |
| Settings → Build Tools → Gradle → Gradle JVM | JDK17 |
| Gradle 배포 방식 | 프로젝트 Wrapper 사용 |

```
.\gradlew.bat --version
.\gradlew.bat compileJava
```

기대 결과: Gradle8.14.4, JVM17, BUILD SUCCESSFUL. 최초에는 의존성 다운로드로 시간이 걸립니다. 컴파일 성공은 DB 연결·기능 구현 검증과는 별개입니다.

# 3 로컬 PostgreSQL과 계정 만들기

## PostgreSQL17 설치

공식 Windows 페이지에서 EDB 설치 프로그램으로 이동해17 계열 Windows x64를 선택합니다. 설치 항목은 PostgreSQL Server·pgAdmin4·Command Line Tools. Stack Builder는 지금 필요하지 않습니다.

관리자 postgres 비밀번호를 본인이 정하고 기록합니다. 포트는5432, Locale은 기본값. 포트 충돌 시 다른 서버가 이미 있는지 먼저 확인하며 기존 DB를 삭제하거나 서비스를 임의 종료하지 않습니다.

## pgAdmin으로 관리자 접속

pgAdmin4 → 왼쪽 Servers → PostgreSQL17. 설치 때 정한 postgres 비밀번호를 입력합니다. 서버가 없으면 Servers 우클릭 → Register → Server를 사용합니다.

| 필드 | 값 |
| --- | --- |
| Name | Enjoy Local |
| Host / Port | localhost / 5432 |
| Maintenance database | postgres |
| Username / Password | postgres / 본인 설치 비밀번호 |

## 프로젝트 계정 enjoy 만들기

왼쪽 PostgreSQL17 아래 Login/Group Roles 우클릭 → Create → Login/Group Role. General은 이 새 창의 탭입니다.

| 탭 | 설정 |
| --- | --- |
| General | Name: enjoy |
| Definition | 프로젝트용 비밀번호 설정 |
| Privileges | Can login? 켜기. Superuser 등 나머지는 끄기 |

Save 후 Databases 우클릭 → Create → Database. Database=enjoy_dev, Owner=enjoy로 저장합니다. 기존 enjoy 역할·DB가 있으면 중복 생성하지 말고 설정을 확인합니다.

postgres는 설치 관리자, enjoy는 애플리케이션 계정입니다. 두 비밀번호를 혼동하지 마세요. 팀원 enjoy 비밀번호는 작성자와 같을 필요가 없습니다. 각자 로컬 데이터는 서로 변경되지 않습니다.

# 4 숨겨진 실행 설정과 DB 연결 확인

## 먼저 DB 계정으로 직접 로그인

```
& 'C:\Program Files\PostgreSQL\17\bin\psql.exe' `
  -h localhost -p 5432 -U enjoy -d enjoy_dev -W
```

비밀번호 요청에 enjoy 비밀번호를 입력합니다. 입력 문자가 보이지 않는 것은 정상입니다. 설치 위치를 바꿨다면 실행 파일 경로도 본인 경로로 바꿉니다.

```
SELECT current_user, current_database();
\q
```

enjoy / enjoy_dev가 나오면 정상입니다. 명령 끝에는 세미콜론을 붙입니다. DB 로그인부터 실패하면 Spring 설정 전에 계정 문제를 해결합니다.

## Git에는 실제 비밀번호가 없음

```
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/enjoy_dev
    username: enjoy
    password: ${DB_PASSWORD}
```

이것은 현재 application.yaml의 DB 부분입니다. 전체 파일을 이 짧은 예시로 덮어쓰지 마세요. ${DB_PASSWORD}를 본인 비밀번호 문자열로 교체해 커밋하지 않습니다.

## IntelliJ 환경변수 등록

상단 실행 설정 → Edit Configurations → 실제 실행할 EnjoyBackendApplication 선택. Environment variables가 없으면 Modify options에서 표시합니다. 편집 표에 다음을 넣습니다.

| Name | Value |
| --- | --- |
| DB_PASSWORD | 본인의 enjoy 계정 비밀번호. 따옴표·DB_PASSWORD= 없이 값만 |

Apply → OK. 기존 실행을 Stop한 뒤 다시 실행합니다. 현재 별도 local 프로필은 필요하지 않습니다. 메인 클래스는 com.enjoybackend.EnjoyBackendApplication입니다.

IntelliJ 환경변수는 다른 PowerShell로 자동 전달되지 않습니다. 현재 .env 자동 로딩 설정도 없습니다. 터미널 bootRun을 쓰려면 그 터미널에 환경변수를 별도로 안전하게 주입하세요. 실제 비밀번호가 보이는 화면·명령·로그를 공유하지 않습니다.

# 5 첫 실행과 테이블 생성 확인

## 처음에는 Flyway가 자동 생성

빈 enjoy_dev DB에 앱을 처음 실행하면 Git에서 받은 src/main/resources/db/migration/V1__init_schema.sql을 Flyway가 적용합니다. pgAdmin에서 SQL을 먼저 수동 실행하거나 테이블59개를 직접 만들지 않습니다.

```
Successfully validated 1 migration
Migrating schema "public" to version "1 - init schema"
Successfully applied 1 migration ... now at version v1
Tomcat started on port 8080
Started EnjoyBackendApplication
```

로그 문구는 버전에 따라 조금 다를 수 있습니다. 두 번째 실행부터는 이미 적용되어 No migration necessary가 나오는 것이 정상입니다. 매번1개 적용 성공이 나와야 하는 것이 아닙니다.

## pgAdmin에서 확인

enjoy_dev → Schemas → public → Tables 우클릭 → Refresh. 서비스 테이블59개와 Flyway 이력 테이블이 생성됩니다. Query Tool에서 아래를 실행할 수 있습니다.

```
SELECT version, description, script, success
FROM public.flyway_schema_history
ORDER BY installed_rank;
```

V1 / init schema / V1__init_schema.sql / true를 확인합니다. 이력 테이블을 직접 수정하거나 삭제하지 않습니다.

## 현재 성공의 의미

| 확인됨 | 아직 완료가 아님 |
| --- | --- |
| DB 연결·V1 적용·서버8080 시작 | 회원가입·JWT·OAuth·메일 발송 |
| 빈 테이블 구조 생성 | AI·결제·콘텐츠 API·더미 데이터 |
| Security 라이브러리 설치 | 제품 로그인 화면·권한 정책 구현 |

브라우저 localhost:8080에서 로그인 화면·401·404가 나올 수 있습니다. 아직 홈페이지/API를 만들지 않았으므로 그것만으로 서버 실패는 아닙니다. 로그인 구현을 대신하려고 전체 API를 허용하지 않습니다.

지금은 더미 데이터 입력을 자동으로 수행하지 않습니다. 테스트 데이터 파일은 이후 공통으로 준비하고 배포 데이터와 분리합니다. 기본 contextLoads 테스트는 DB와 환경변수가 필요하며, 문서 작성 시 전체 테스트 통과를 확인한 상태는 아닙니다.

# 6 문제 발생 시 확인 순서

| 증상 | 확인과 조치 |
| --- | --- |
| java21 / javac17 | where.exe java로 우선 경로 확인. JAVA_HOME만 바꾸지 말고 PATH와 IntelliJ Gradle JVM도17로 맞춤. |
| Illegal character ... distribution url | gradle-wrapper.properties의 distributionUrl 확인. <distribution url> 같은 자리표시자가 아닌 실제8.14.4 URL이어야 함. |
| SQL State 28P01 | enjoy 비밀번호 인증 실패. psql로 직접 로그인 → 성공이면 실제 실행 설정의 DB_PASSWORD 오타·계정·공백 확인. |
| Connection refused | Windows PostgreSQL 서비스 실행, localhost:5432 확인. Docker5433 예시와 혼용하지 않음. |
| database does not exist | Databases에서 enjoy_dev 생성 여부·주소 확인. |
| permission denied for schema public | enjoy_dev의 Owner가 enjoy인지 확인. postgres나 superuser로 앱을 실행해 우회하지 않음. |
| No migrations found | db/migration 경로·V1__init_schema.sql 이름·밑줄2개·리소스 복사 확인. |
| Checksum mismatch / non-empty schema | 적용 V1 변경·수동 테이블 생성 여부 확인. clean·repair·baseline·DB 삭제로 바로 우회하지 말고 담당자와 확인. |
| 8080 already in use | 기존 IntelliJ 실행을 Stop하고 재실행. 다른 앱이면 담당자와 포트 조율. |
| Git clone 접근 실패 | 조직 초대 수락·브라우저 로그인 계정·저장소 쓰기/읽기 권한 확인. 토큰을 채팅에 보내지 않음. |

## 팀에 전달할 오류 정보

실행한 명령, 오류 직전 작업, Caused by와 SQL State, 비밀값을 가린 설정 이름을 전달합니다. 전체 실행 환경변수나 비밀번호를 캡처하지 않습니다. 한글 로그가 깨져도 SQL State와 원인 줄로 먼저 진단합니다.

원인 구분 순서: JDK·컴파일 → PostgreSQL 접속 → DB_PASSWORD 전달 → Flyway → 서버 포트 → API 보안. 작성 과정에서도 비밀번호 오타 때문에 Spring 인증만 실패했고 psql 직접 접속으로 구분했습니다.

# 7 협업과 설정 완료 체크리스트

## 팀원 프론트 환경 초기 설정

팀원은 프론트 저장소의 초기 설정을 맡습니다. 기존 프론트 코드가 있으면 package.json과 잠금파일을 먼저 확인합니다. React·TypeScript·Vite·Node24 계열·npm은 제안이며 pairing 프론트 원본을 확인해 확정한 버전은 아닙니다.

VS Code·Node/npm 준비 → 저장소 초기화/확인 → 폴더·라우터·공통 API 클라이언트 → 환경변수 예시 → dev/build/lint 검증 → README 작성. 서로 같은 Node 패치·잠금파일을 공유합니다. 최초 생성 이후 동료는 npm ci로 설치합니다.

VITE_API_BASE_URL=http://localhost:8080은 공개 접속 주소입니다. DB·OAuth·PG·Gemini 비밀값은 VITE_ 변수에 넣지 않습니다. CORS와 토큰 연동은 백엔드 공통 계약을 맞춘 후 검증하며 현재 연결 완료가 아닙니다.

## Git과 AI 인계

작업 전 프로젝트 폴더에서 git status·git pull 확인, 맡은 기능 브랜치 사용. .env·.idea·build·DB 비밀번호는 공유하지 않습니다. DB 구조는 새 Flyway 파일로 공유하고 개인 더미 데이터는 자동 동기화되지 않습니다. 배포 DB는 별도입니다.

AI에는 루트 AGENTS.md를 먼저 읽게 합니다. PROJECT_CONTEXT → PROJECT_STATUS → DECISIONS → 관련 REQUIREMENTS → 실제 코드 순으로 확인하고 작업 후 상태를 갱신합니다. 한 사람이 기능의 프론트·백엔드를 모두 맡는 원칙은 유지합니다.

## 완료 점검

□ Git clone 성공, 프로젝트 폴더와 origin 확인

□ java·javac·IntelliJ Project SDK·Gradle JVM 모두17

□ Gradle8.14.4와 compileJava 성공

□ 본인 로컬 enjoy 역할·enjoy_dev DB·Owner 확인

□ psql의 enjoy 접속 성공, IntelliJ DB_PASSWORD 설정

□ V1 성공 이력과 서버8080 시작 확인

□ 재실행 시 중복 생성 없음, 비밀값 Git 제외 확인

□ 팀원 프론트 환경과 공통 API 연결은 다음 단계로 구분
