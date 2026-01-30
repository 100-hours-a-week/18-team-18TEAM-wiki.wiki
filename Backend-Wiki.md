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
| 3/23~3/26 ~ | 문서 정리 시간 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 
end_of_line | lf | 
indent_style | space | 
insert_final_newline | true | 
trim_trailing_whitespace | true | 
max_line_length | 120 | 

### 2. CheckStyle 설정
> 예시 <br>

항목 | 규칙
-- | --
클래스명 | 
변수명 및 메서드명 | 
상수명 | 
패키지명 | 
탭 사용 | 
줄 바꿈 | 
최대 라인 길이 | 
제어문 블록 {} | 
연산자 배치 | 
import 순서 | 
주석 스타일 | 

### 3. 커밋 메시지 컨벤션
> 예시 
<br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --

chore | 유지보수 관련 작업
docs | 문서 수정
feat | 기능 추가
fix | 버그 수정
refactor | 리팩토링
test | 테스트 코드 작성
deploy | 배포

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

[밑은 변경 요소가 여러 개 일 경우 작성]
changes: 
로그인
application.yml (requirements.txt, package.json)에 cors 추가
(변경 사항 명시, 설정 파일 변경은 다른 변경 사항) 

</code></pre>

### 4. 추가 규칙
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> [CARO ERD](https://www.erdcloud.com/d/WQz8csSSN3qhmBWiE)<br/>
- [테이블 정의서](https://living-edge-c5a.notion.site/CARO-2e0ee3562b5b80d6b37ece1fedf142e6)

<br />

## API
[API 설계도](https://docs.google.com/spreadsheets/d/1sQ5YQD2OJ2njCvVMVQhP2F8MNbLVkFZKdvzIqh84rAI/edit?gid=590387734#gid=590387734)

1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |