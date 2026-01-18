## 6각차트 API 개요

* **Base URL**: `/v1/hex`
* **응답 포맷**: `application/json`
* **인증 방식**: Bearer Token (JWT)

### API 서비스 전체 구조(임시)
```mermaid
sequenceDiagram
    participant FE as Frontend
    participant SB as Spring Backend
    participant FA as FastAPI (Analysis Service)
    participant GIT as GitHub API
    participant DB as Analysis Job DB

    FE->>SB: 분석 요청
    SB->>FA: POST /v1/hex/analyze

    FA->>DB: 분석 Job 생성 (PENDING)
    FA->>GIT: GitHub 데이터 수집
    GIT-->>FA: GitHub 활동 데이터

    FA->>FA: 점수 산출
    FA->>FA: LLM 해석

    FA->>DB: 분석 결과 저장 (COMPLETED)

    FE->>SB: 결과 조회 요청
    SB->>FA: GET /v1/hex/analyze/{job_id}

    FA->>DB: Job 결과 조회
    DB-->>FA: 6각차트 점수 + 해석

    FA-->>SB: 분석 결과 반환
    SB-->>FE: 응답
```
---

##  분석 작업 생성 (비동기)

```
POST /v1/hex/analyze
```

### Request Body

```json
{
  "user_id": 123,
  "github_username": "octocat",
  "capabilities": {
    "career": [
      {
        "company_name": "ABC Tech",
        "department": "플랫폼팀",
        "position": "백엔드 개발자",
        "start_date": "2021-03",
        "end_date": "2024-02"
      }
    ],
    "skills": [
      "Java",
      "Spring Boot",
      "MySQL",
      "Redis"
    ],
    "projects": [
      {
        "project_name": "커뮤니티 서비스",
        "description": "대규모 트래픽 커뮤니티 백엔드 개발",
        "start_date": "2023-01",
        "end_date": "2023-10"
      }
    ],
    "achievements": [
      {
        "title": "OO 해커톤",
        "grade": "대상",
        "organization": "OO 기관",
        "description": "AI 기반 협업 분석 서비스",
        "award_date": "2024-06-15"
      }
    ]
  },
  "reviews": {
    "text_reviews": [
      "협업이 원활하고 책임감이 강합니다.",
      "기술 설명이 명확해 함께 일하기 편했습니다."
    ],
    "badge_reviews": {
      "collaboration": 4,
      "communication": 3,
      "technical": 5,
      "documentation": 3,
      "reliability": 4,
      "preference": 4
    }
  },
  "options": {
    "use_llm": true
  }
}



```

### Request Field 설명


| Field             | Type   | Required | Description |
| ----------------- | ------ | -------- | ----------- |
| `user_id`         | Long   | O        | 내부 사용자 ID   |
| `github_username` | String | O        | GitHub 사용자명 |
| `capabilities`    | Object | O        | 개인 역량 정보    |
| `reviews`         | Object | X       | 동료 리뷰       |
| `options`         | Object | X       | 분석 옵션       |

<details>

<summary><strong style="font-size: 1.3em;">Request Body 상세 (하위 필드 전체)</strong></summary>

### `capabilities`
| Field          | Type     | Required | Description |
| -------------- | -------- | -------- | ----------- |
| `career`       | Object[] | X        | 경력 목록 |
| `skills`       | String[] | X        | 보유 스킬 (최대 10개) |
| `projects`     | Object[] | X        | 프로젝트 경험 |
| `achievements` | Object[] | X        | 수상 및 이력 |

### `capabilities.career`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `company_name` | String | O | 회사명 |
| `department` | String | X | 부서 |
| `position` | String | X | 직책 |
| `start_date` | String (YYYY-MM) | O | 근무 시작 |
| `end_date` | String (YYYY-MM) | X | 근무 종료 (재직 중이면 null) |

### `capabilities.skills`
- Type: `String[]`
- Max length: **10**

### `capabilities.projects`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `project_name` | String | O | 프로젝트명 |
| `description` | String | X | 프로젝트 설명 |
| `start_date` | String (YYYY-MM) | O | 시작 |
| `end_date` | String (YYYY-MM) | X | 종료 |

### `capabilities.achievements`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | String | O | 수상명 |
| `grade` | String | X | 등급 |
| `organization` | String | O | 수여 기관 |
| `description` | String | X | 내용 |
| `award_date` | String (YYYY-MM-DD) | O | 수상 일자 |

---
</details>




### Response (202 Accepted)

```json
{
  "message": "analysis_job_created",
  "data": {
    "job_id": "job_abc123",
    "status": "PENDING"
  }
}
```

### Error Responses(JSON)

| 상태 코드 | 설명          | 응답                                                                   |
| ----: | ----------- | -------------------------------------------------------------------- |
|   400 | 잘못된 요청 파라미터 | { \"message\": \"invalid_request\", \"data\": null }     |
|   401 | 인증 실패       | { \"message\": \"unauthorized\", \"data\": null }      |
|   500 | 서버 내부 오류    | { \"message\": \"internal_server_error\", \"data\": null } |


### Status 값 정의

| 상태         | 설명      |
| ---------- | ------- |
| PENDING    | 분석 대기   |
| PROCESSING | 분석 진행 중 |
| COMPLETED  | 분석 완료   |
| FAILED     | 분석 실패   |



## 6각차트 분석 상태 조회

###  분석 진행 상태 확인


```
GET /v1/hex/analyze/{job_id}/status
```

### Response (200 OK)

```json
{
  "message": "analysis_status",
  "data": {
    "job_id": "job_abc123",
    "status": "PROCESSING"
  }
}
```


### Error Responses

| 상태 코드 | 설명          |
| ----: | ----------- |
|   404 | 존재하지 않는 Job |
|   500 | 서버 내부 오류    |

---
### Status 값 정의

| 상태         | 설명      |
| ---------- | ------- |
| PENDING    | 분석 대기   |
| PROCESSING | 분석 진행 중 |
| COMPLETED  | 분석 완료   |
| FAILED     | 분석 실패   |


## 6각차트 분석 결과 조회

### 분석 완료 결과 조회

```
GET /v1/hex/analyze/{job_id}
```

### Response (200 OK)

```json
{
  "message": "analysis_completed",
  "data": {
    "radar_chart": {
      "collaboration": 82,
      "communication": 75,
      "technical": 88,
      "documentation": 80,
      "reliability": 85,
      "preference": 78
    },
    "confidence_level": "HIGH",
    "analysis_summary": {
      "collaboration": "깃허브 데이터를 분석한 결과, 다수의 레포지토리에서 다른 개발자와 함께 작업한 이력이 확인됩니다.\nPR 기반 개발 비중이 높고, 공동 작업 레포지토리에서 지속적인 커밋 참여가 이루어졌습니다.\n\n사용자 이력에서는 팀 프로젝트 경험이 반복적으로 나타나며,\n리뷰 데이터에서도 \"함께 일하기 편하다\", \"역할 분담이 명확하다\"는 평가가 다수 확인되었습니다.\n이를 종합해 협업 능력은 상위 수준으로 평가되었습니다.",
      "communication": "깃허브 상에서 이슈, PR 코멘트 활동이 꾸준히 관측되었으나... ~ ...수준으로 평가되었습니다.",
      "technical": "깃허브 레포지토리 분석 결과... ~ ...기술 역량은 매우 높은 수준으로 산출되었습니다.",
      "documentation": "깃허브 내 README... ~ ...평가되었습니다.",
      "reliability": "깃허브 활동을... ~  ...높은 수준으로 산출되었습니다.",
      "preference": "사용자 리뷰 및 반응...~ ...안정적인 중상 수준으로 평가되었습니다."
    }
  }
}

```

### Error Responses(JSON)

| 상태 코드 | 설명       | 응답                                                                    |
| ----: | -------- | --------------------------------------------------------------------- |
|   409 | 분석 미완료   | { \"message\": \"analysis_not_completed\", \"data\": null } |
|   404 | Job 미존재  | { \"message\": \"job_not_found\", \"data\": null }          |
|   500 | 서버 내부 오류 | { \"message\": \"internal_server_error\", \"data\": null }  |



##  6각차트 점수 항목 정의

| 항목            | 설명        |
| ------------- | --------- |
| collaboration | 협업 능력     |
| communication | 소통 능력     |
| technical     | 기술 역량     |
| documentation | 문서화 능력    |
| reliability   | 신뢰도       |
| preference    | 선호도(재협업  선호도) |

* 점수 범위: **0 ~ 100**
* 모든 점수는 **AI 분석 기반 참고 지표**



## Confidence Level 정의

| Level    | 기준                    |
| -------- | --------------------- |
| HIGH     | Git + 리뷰 + 프로필 데이터 충분 |
| MEDIUM   | Git + 프로필 기반          |
| LOW      | 리뷰 위주 데이터             |
| VERY_LOW | 데이터 부족                |

