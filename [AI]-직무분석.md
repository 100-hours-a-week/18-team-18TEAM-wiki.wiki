# 직무분석 API 개요 (비동기)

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
    participant LLM as LLM Engine

    %% 직무분석 요청
    FE ->> SB: 직무분석 요청
    SB ->> FA: POST /ai/job/analyze

    %% Task 생성
    FA ->> Redis: Task 생성 (status=PENDING)
    FA ->> Redis: Stream에 작업 추가 (XADD)
    FA -->> SB: 200 OK (task_id 반환)

    %% Worker 처리
    Worker ->> Redis: 작업 수신 (XREADGROUP)
    Worker ->> Redis: 상태 업데이트 (RUNNING)
    Worker ->> LLM: 직무 요약 생성 요청
    LLM -->> Worker: 요약 결과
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
    Redis -->> FA: 직무 요약 결과
    FA -->> SB: 응답 반환
    SB -->> FE: 응답
```

---

## 1) 직무분석 작업 생성 (비동기)

```
POST /ai/job/analyze
```

### Request Body

```json
{
  "user_id": 123,
  "name": "홍길동",
  "company": "카카오",
  "department": "AI워크플로우",
  "position": "Backend Engineer",
  "projects": [
    {"name": "정산 시스템", "content": "정합성/배치 설계", "period_months": 6}
  ],
  "awards": [
    {"name": "사내 해커톤 우수상", "year": 2025}
  ],
  "options": {
    "enable_llm": true,
    "output_language": "ko",
    "strict_json": true
  }
}
```

### Request Field 설명

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `user_id` | Integer | O | 사용자 ID |
| `name` | String | O | 사용자 이름 |
| `company` | String | O | 회사명 |
| `department` | String | O | 부서명 |
| `position` | String | O | 직무 타이틀 |
| `projects` | Object[] | X | 프로젝트 목록 |
| `projects[].name` | String | O | 프로젝트명 |
| `projects[].content` | String | X | 프로젝트 내용 |
| `projects[].period_months` | Integer | X | 프로젝트 기간(월) |
| `awards` | Object[] | X | 수상 목록 |
| `awards[].name` | String | O | 수상명 |
| `awards[].year` | Integer | X | 수상 연도 |
| `options.enable_llm` | Boolean | X | LLM 사용 여부 (기본 `true`) |
| `options.output_language` | String | X | 출력 언어 (기본 `ko`) |
| `options.strict_json` | Boolean | X | JSON 강제 여부 (기본 `true`) |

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

## 2) 직무분석 상태 조회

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
  "task_type": "job",
  "status": "running",
  "progress": "calling_llm",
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
| `building_search_query` | 검색 쿼리 생성 중 |
| `searching_web` | 웹 검색 중 |
| `calculating_confidence` | 신뢰도 계산 중 |
| `calling_llm` | LLM 호출 중 |
| `done` | 완료 |

---

## 3) 직무분석 결과 조회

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
    "introduction": "안녕하세요, 저는 카카오 AI워크플로우에서 Backend Engineer로 근무하고 있는 홍길동입니다. AI 기반 워크플로우 솔루션을 통해 고객의 비즈니스 성장을 지원하는 팀입니다. 현재는 대규모 추천 시스템의 API 개선을 중심으로 업무를 진행하고 있으며, 특히 12개월간의 프로젝트 경험을 바탕으로 시스템의 성능과 안정성을 극대화하는 데 기여하고 있습니다.",
    "search_confidence": 0.78
  }
}
```

### Response (202 Accepted) - 진행 중

```json
{
  "detail": {
    "message": "Task running",
    "status": "running",
    "progress": "calling_llm"
  }
}
```

### Response (500 Internal Server Error) - 실패 시

```json
{
  "detail": {
    "message": "Task failed",
    "error": "LLM timeout"
  }
}
```

---

## 4) 직무분석 동기 호출 (기존 호환)

> 즉시 응답이 필요한 경우 사용. 요청 시간이 길어질 수 있음.

```
POST /ai/job/analyze/sync
```

### Request Body

비동기 API와 동일

### Response (200 OK)

```json
{
  "message": "ok",
  "data": {
    "introduction": "안녕하세요, 저는 카카오 AI워크플로우에서 Backend Engineer로 근무하고 있는 홍길동입니다...",
    "search_confidence": 0.78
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

## 응답 필드 정의

| Field | Description |
| --- | --- |
| `introduction` | 생성된 자기소개 문단 |
| `search_confidence` | 검색 결과 기반 신뢰도 (0~1) |

---

## 참고사항

- 작업 결과는 Redis에 **1시간** 동안 보관됩니다
- Worker가 실행 중이어야 비동기 작업이 처리됩니다
- 동기 API(`/sync`)는 타임아웃 위험이 있으므로 비동기 API 권장
