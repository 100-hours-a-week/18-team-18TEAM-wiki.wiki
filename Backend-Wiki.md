# 프로젝트 이름 Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](https://github.com/100-hours-a-week/18-team-18TEAM-be)

<br />

## [ERD](https://www.erdcloud.com/d/WQz8csSSN3qhmBWiE)<br/>
## [API 설계도](https://docs.google.com/spreadsheets/d/1sQ5YQD2OJ2njCvVMVQhP2F8MNbLVkFZKdvzIqh84rAI/edit?gid=590387734#gid=590387734)
## [기술 검토 및 선정](https://west-music-49f.notion.site/CARO-BE-2e8ef42b9be1806688a1e75542d54145?source=copy_link)
## [도메인 테크스펙](https://west-music-49f.notion.site/2ebef42b9be180a98891fd2146df151a)
## [인증/인가 설계](https://west-music-49f.notion.site/2ecef42b9be18067a198ce03247e7f03)
<br />
<br />
<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 1/19~2/1| MVP 개발 |
| 2/2~2/8 | 1차 배포 및 출시 |
| 2/9~3/1 ~ | V2 개발 |
| 3/2~3/22 ~ | V3 개발 |
| 3/23~3/26 ~ | 문서 정리 |

<br />
# 컨벤션 룰

## 1. 코드 스타일 가이드

| 설정 항목 | 값 | 설명 |
|---|---|---|
| charset | utf-8 | 파일 인코딩을 UTF-8로 통일 |
| end_of_line | lf | 줄 끝 문자를 LF(Unix 방식)로 통일 |
| indent_style | space | 들여쓰기는 탭 대신 공백 사용 |
| insert_final_newline | true | 파일 마지막에 빈 줄 삽입 |
| trim_trailing_whitespace | true | 줄 끝 불필요한 공백 자동 제거 |
| max_line_length | 120 | 한 줄 최대 120자 제한 |

---

## 2. CheckStyle 설정

| 항목 | 규칙 | 설명 |
|---|---|---|
| 클래스명 | PascalCase | 각 단어의 첫 글자를 대문자로 작성 (예: `UserService`) |
| 변수명 및 메서드명 | camelCase | 첫 단어 소문자, 이후 단어 첫 글자 대문자 (예: `getUserById`) |
| 상수명 | UPPER_SNAKE_CASE | 모두 대문자, 단어 구분은 언더스코어 (예: `MAX_RETRY_COUNT`) |
| 패키지명 | 소문자 (lowercase) | 모두 소문자로만 구성 (예: `com.caro.bizkit.domain`) |
| 탭 사용 | space 4칸 | 탭 문자 대신 공백 4칸으로 들여쓰기 |
| 줄 바꿈 | 120자 초과 시 줄 바꿈 | 가독성을 위해 120자를 초과하면 줄 나눔 |
| 최대 라인 길이 | 120 | 코드 스타일 가이드와 동일하게 적용 |
| 제어문 블록 `{}` | 항상 사용 | `if`/`for`/`while` 한 줄이어도 중괄호 생략 금지 |
| 연산자 배치 | 줄 끝에 두지 않음 | 줄 바꿈 시 연산자는 다음 줄 앞에 위치 |
| import 순서 | `java` → `javax` → `org` → `com` → 프로젝트 내부 | 표준 라이브러리부터 내부 패키지 순으로 정렬 |
| 주석 스타일 | `//` 한 줄, `/** */` 블록 | 공개 API 및 복잡한 로직에는 Javadoc 블록 주석 필수 |

---

## 3. 커밋 메시지 컨벤션

### 형식

```
type: summary

changes:
- 변경 사항 1
- 변경 사항 2
```

### 타입

| 타입 | 설명 |
|---|---|
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `refactor` | 기능 변경 없는 코드 리팩토링 |
| `docs` | 문서 수정 |
| `test` | 테스트 코드 추가 및 수정 |
| `chore` | 빌드 설정, 패키지 등 기타 작업 |
| `deploy` | 배포 관련 작업 |

### 작성 규칙

- `type:` 뒤에 공백 1칸
- `summary`는 핵심만 간결하게 작성
- 마침표(`.`) 사용 금지
- 72자 이내로 작성

### 예시

```
feat: 로그인 기능 추가

changes:
- 로그인 API 구현
- JWT 발급 로직 추가
- application.yml cors 설정 추가
```

---

## 4. PR 컨벤션

### 제목(Title) 규칙

```
<type>(<scope>): <기능 완료 범위>
```

**예시**

```
feat(auth): 로그인 및 토큰 발급까지 동작
fix(search): 빈 키워드 예외 처리까지 완료
```

### 본문(Body) 템플릿

```markdown
#### 요약
- 무엇을 했는지 2~3줄 요약

#### 완료 범위 (필수)
- 어디까지 동작하는지 명확히 작성
- 남은 작업 (TODO)

#### 변경 내용
- 핵심 변경 사항 3~6개

#### 테스트/검증
- 로컬 / 스테이징 / 로그 등 검증 방법

#### 영향/주의 (선택)
- 배포, 환경변수, 마이그레이션 등 주의사항
```

### Version 규칙

```
Release: v<MAJOR>.<MINOR>.<PATCH>
```

| 구분 | 기준 | 예시 |
|---|---|---|
| MAJOR | 하위 호환이 깨지는 변경 (예: API 스펙 변경) | `v1.0.0` |
| MINOR | 기능 추가 (하위 호환 유지) | `v0.4.0` |
| PATCH | 버그 수정 / 리팩토링 | `v0.3.2` |

> **v0 운영 기준:** 큰 변경도 일단 MINOR로 처리하며, 정식 안정화 시 MAJOR 증가

**예시**

```
Release: v0.3.2  → 버그 수정
Release: v0.4.0  → 기능 추가
Release: v1.0.0  → 정식 릴리즈
```

### 추가 규칙

- PR은 하나의 목적만 가진다
- PR 제목은 커밋 메시지 규칙과 동일하게 작성
- 코드 리뷰 후 머지
<br />

## 트러블 슈팅
- [S3 이미지 주소 지정 문제](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/issues/224)
- [redirectURI mismatch 문제](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/issues/229)
- [로그인 인증 불가 문제](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/issues/249)
- [리프레시 재발행 문제](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/issues/257)
- [동일 명함 2번 수집 및 삭제 불가 문제](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/issues/320)

<br />

## ERD
> [CARO ERD](https://www.erdcloud.com/d/WQz8csSSN3qhmBWiE)<br/>
- [테이블 정의서](https://living-edge-c5a.notion.site/CARO-2e0ee3562b5b80d6b37ece1fedf142e6)

<br />

## API
[API 설계도](https://docs.google.com/spreadsheets/d/1sQ5YQD2OJ2njCvVMVQhP2F8MNbLVkFZKdvzIqh84rAI/edit?gid=590387734#gid=590387734)

