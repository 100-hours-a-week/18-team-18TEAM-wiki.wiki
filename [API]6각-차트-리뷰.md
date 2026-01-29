# 6각차트 API 개요 (비동기)

* **Base URL**: `/ai`
* **응답 포맷**: `application/json`
* **인증 방식**: x

## API 서비스 전체 구조

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant SB as Spring Backend
    participant FA as FastAPI
    participant Redis as Redis Streams
    participant Worker as Worker Process
    participant GIT as GitHub API
    participant LLM as LLM Engine

    %% 6각차트 분석 요청
    FE ->> SB: 6각차트 분석 요청
    SB ->> FA: POST /ai/hex/analyze

    %% Task 생성
    FA ->> Redis: Task 생성 (status=PENDING)
    FA ->> Redis: Stream에 작업 추가 (XADD)
    FA -->> SB: 202 Accepted (task_id 반환)

    %% Worker 처리
    Worker ->> Redis: 작업 수신 (XREADGROUP)
    Worker ->> Redis: 상태 업데이트 (RUNNING)
    Worker ->> GIT: GitHub 데이터 수집
    GIT -->> Worker: GitHub 활동 데이터
    Worker ->> Worker: 점수 산출
    Worker ->> LLM: LLM 해석 요청
    LLM -->> Worker: 해석 결과
    Worker ->> Redis: 결과 저장 (COMPLETED)
    Worker ->> Redis: ACK

    %% 결과 조회 (Polling)
    FE ->> SB: 상태 조회 요청
    SB ->> FA: GET /ai/tasks/{task_id}
    FA ->> Redis: Task 상태 조회
    Redis -->> FA: 상태 반환
    FA -->> SB: 응답 반환
    SB -->> FE: 응답

    %% 결과 조회
    FE ->> SB: 결과 조회 요청
    SB ->> FA: GET /ai/tasks/{task_id}/result
    FA ->> Redis: Task 결과 조회
    Redis -->> FA: 6각차트 결과
    FA -->> SB: 응답 반환
    SB -->> FE: 응답
```

---

## 1) 6각차트 분석 작업 생성 (비동기)

```
POST /ai/hex/analyze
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

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `user_id` | Integer | O | 내부 사용자 ID |
| `github_username` | String | O | GitHub 사용자명 |
| `capabilities` | Object | O | 개인 역량 정보 |
| `reviews` | Object | X | 동료 리뷰 |
| `options` | Object | X | 분석 옵션 |

#### `capabilities` 상세

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `career` | Object[] | X | 경력 목록 |
| `skills` | String[] | X | 보유 스킬 (최대 10개) |
| `projects` | Object[] | X | 프로젝트 경험 |
| `achievements` | Object[] | X | 수상 및 이력 |

#### `capabilities.career[]`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `company_name` | String | O | 회사명 |
| `department` | String | X | 부서 |
| `position` | String | X | 직책 |
| `start_date` | String | O | 근무 시작 (YYYY-MM) |
| `end_date` | String | X | 근무 종료 (재직 중이면 null) |

#### `capabilities.projects[]`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `project_name` | String | O | 프로젝트명 |
| `description` | String | X | 프로젝트 설명 |
| `start_date` | String | O | 시작 (YYYY-MM) |
| `end_date` | String | X | 종료 (YYYY-MM) |

#### `capabilities.achievements[]`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | String | O | 수상명 |
| `grade` | String | X | 등급 |
| `organization` | String | O | 수여 기관 |
| `description` | String | X | 내용 |
| `award_date` | String | O | 수상 일자 (YYYY-MM-DD) |

#### `reviews` 상세

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `text_reviews` | String[] | X | 텍스트 리뷰 목록 |
| `badge_reviews` | Object | X | 배지 리뷰 (항목별 점수) |

#### `reviews.badge_reviews`

| Field | Type | Description |
| --- | --- | --- |
| `collaboration` | Integer | 협업 능력 (0-5) |
| `communication` | Integer | 소통 능력 (0-5) |
| `technical` | Integer | 기술 역량 (0-5) |
| `documentation` | Integer | 문서화 능력 (0-5) |
| `reliability` | Integer | 신뢰도 (0-5) |
| `preference` | Integer | 재협업 선호도 (0-5) |

#### `options` 상세

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `use_llm` | Boolean | X | LLM 사용 여부 (기본 `true`) |

---

### Response (200 OK)

```json
{
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "pending",
  "created_at": "2025-01-30T12:00:00.000000",
  "poll_url": "/ai/tasks/550e8400-e29b-41d4-a716-446655440000"
}
```

### Response Field 설명

| Field | Type | Description |
| --- | --- | --- |
| `task_id` | String | 작업 고유 ID (UUID) |
| `status` | String | 작업 상태 (`pending`) |
| `created_at` | String | 작업 생성 시각 (ISO 8601) |
| `poll_url` | String | 상태 조회 URL |

---

## 2) 6각차트 분석 상태 조회

```
GET /ai/tasks/{task_id}
```

### Path Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `task_id` | String | 작업 ID |

### Response (200 OK)

```json
{
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "task_type": "hex",
  "status": "running",
  "progress": "fetching_github",
  "created_at": "2025-01-30T12:00:00.000000",
  "started_at": "2025-01-30T12:00:01.000000",
  "completed_at": null,
  "error": null
}
```

### Response Field 설명

| Field | Type | Description |
| --- | --- | --- |
| `task_id` | String | 작업 고유 ID |
| `task_type` | String | 작업 유형 (`job`, `hex`) |
| `status` | String | 작업 상태 |
| `progress` | String | 진행 단계 |
| `created_at` | String | 작업 생성 시각 |
| `started_at` | String | 작업 시작 시각 |
| `completed_at` | String | 작업 완료 시각 |
| `error` | String | 에러 메시지 (실패 시) |

### Progress 단계

| Progress | Description |
| --- | --- |
| `fetching_github` | GitHub 데이터 수집 중 |
| `calculating_scores` | 점수 산출 중 |
| `calling_llm` | LLM 해석 요청 중 |
| `done` | 완료 |

---

## 3) 6각차트 분석 결과 조회

```
GET /ai/tasks/{task_id}/result
```

### Path Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `task_id` | String | 작업 ID |

### Response (200 OK) - 완료 시

```json
{
  "message": "ok",
  "data": {
    "radar_chart": {
      "collaboration": 82,
      "communication": 75,
      "technical": 88,
      "documentation": 80,
      "reliability": 85,
      "preference": 78
    },
    "confidence_level": "high",
    "analysis_summary": {
      "collaboration": "깃허브 데이터를 분석한 결과, 다수의 레포지토리에서 다른 개발자와 함께 작업한 이력이 확인됩니다. PR 기반 개발 비중이 높고, 공동 작업 레포지토리에서 지속적인 커밋 참여가 이루어졌습니다. 사용자 이력에서는 팀 프로젝트 경험이 반복적으로 나타나며, 리뷰 데이터에서도 \"함께 일하기 편하다\", \"역할 분담이 명확하다\"는 평가가 다수 확인되었습니다. 이를 종합해 협업 능력은 상위 수준으로 평가되었습니다.",
      "communication": "깃허브 상에서 이슈, PR 코멘트 활동이 꾸준히 관측되었습니다...",
      "technical": "깃허브 레포지토리 분석 결과, 기술 역량은 매우 높은 수준으로 산출되었습니다.",
      "documentation": "깃허브 내 README 작성 및 문서화 수준이 양호합니다.",
      "reliability": "깃허브 활동을 기반으로 신뢰도가 높은 수준으로 산출되었습니다.",
      "preference": "사용자 리뷰 및 반응을 종합하여 안정적인 중상 수준으로 평가되었습니다."
    }
  }
}
```

### Response (202 Accepted) - 진행 중

```json
{
  "detail": {
    "message": "Task running",
    "status": "running",
    "progress": "fetching_github"
  }
}
```

### Response (500 Internal Server Error) - 실패 시

```json
{
  "detail": {
    "message": "Task failed",
    "error": "GitHub API rate limit exceeded"
  }
}
```

---

## 4) 6각차트 분석 동기 호출 (기존 호환)

> 즉시 응답이 필요한 경우 사용. 요청 시간이 길어질 수 있음.

```
POST /ai/hex/analyze/sync
```

### Request Body

비동기 API와 동일

### Response (200 OK)

```json
{
  "message": "ok",
  "data": {
    "radar_chart": {
      "collaboration": 82,
      "communication": 75,
      "technical": 88,
      "documentation": 80,
      "reliability": 85,
      "preference": 78
    },
    "confidence_level": "high",
    "analysis_summary": {
      "collaboration": "깃허브 데이터를 분석한 결과...",
      "communication": "깃허브 상에서 이슈, PR 코멘트 활동이...",
      "technical": "깃허브 레포지토리 분석 결과...",
      "documentation": "깃허브 내 README 작성 및...",
      "reliability": "깃허브 활동을 기반으로...",
      "preference": "사용자 리뷰 및 반응을 종합하여..."
    }
  }
}
```

---

## Error Responses

| 상태 코드 | 상황 | 응답 |
| ---: | --- | --- |
| 400 | 잘못된 요청 파라미터 | `{ "detail": "Validation error" }` |
| 404 | Task 미존재 | `{ "detail": "Task not found" }` |
| 202 | 분석 진행 중 | `{ "detail": { "message": "Task running", "status": "running" } }` |
| 500 | 분석 실패 | `{ "detail": { "message": "Task failed", "error": "..." } }` |

---

## 작업 상태 정의

| 상태 | 설명 |
| --- | --- |
| `pending` | 작업 대기 중 (큐에 추가됨) |
| `running` | 작업 처리 중 |
| `completed` | 작업 완료 |
| `failed` | 작업 실패 |

---

## Polling 권장 방식

```javascript
async function pollTaskResult(taskId, interval = 2000, maxAttempts = 30) {
  for (let i = 0; i < maxAttempts; i++) {
    const response = await fetch(`/ai/tasks/${taskId}`);
    const data = await response.json();

    if (data.status === 'completed') {
      return await fetch(`/ai/tasks/${taskId}/result`).then(r => r.json());
    }

    if (data.status === 'failed') {
      throw new Error(data.error);
    }

    await new Promise(resolve => setTimeout(resolve, interval));
  }

  throw new Error('Polling timeout');
}
```

---

## 6각차트 점수 항목 정의

| 항목 | 설명 |
| --- | --- |
| `collaboration` | 협업 능력 |
| `communication` | 소통 능력 |
| `technical` | 기술 역량 |
| `documentation` | 문서화 능력 |
| `reliability` | 신뢰도 |
| `preference` | 재협업 선호도 |

* 점수 범위: **0 ~ 100**
* 모든 점수는 **AI 분석 기반 참고 지표**

---

## Confidence Level 정의

| Level | 기준 |
| --- | --- |
| `high` | Git + 리뷰 + 프로필 데이터 충분 |
| `medium` | Git + 프로필 기반 |
| `low` | 리뷰 위주 데이터 |
| `very_low` | 데이터 부족 |

---

## 참고사항

- 작업 결과는 Redis에 **1시간** 동안 보관됩니다
- Worker가 실행 중이어야 비동기 작업이 처리됩니다
- 동기 API(`/sync`)는 타임아웃 위험이 있으므로 비동기 API 권장
