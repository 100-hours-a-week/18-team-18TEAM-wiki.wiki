# 직무분석 API 개요 (비동기)

* **Base URL**: `/v1/job`
* **응답 포맷**: `application/json`
* **인증 방식**: x

## API 서비스 전체 구조
```mermaid
sequenceDiagram
    participant FE as Frontend
    participant SB as Spring Backend
    participant FA as FastAPI (Job Analysis Service)
    participant DB as Job DB
    participant LLM as LLM Engine

    %% 직무분석 요청
    FE ->> SB: 직무분석 요청
    SB ->> FA: POST /v1/job/analyze

    %% Job 생성
    FA ->> DB: Job 생성 (status=PENDING)

    %% 분석 처리
    FA ->> LLM: 직무 요약 생성 요청
    LLM -->> FA: 요약 결과
    FA ->> DB: 결과 저장 (status=COMPLETED)

    %% 결과 조회
    FE ->> SB: 결과 조회 요청 (job_id)
    SB ->> FA: GET /v1/job/analyze/{job_id}
    FA ->> DB: Job 결과 조회
    DB -->> FA: 직무 요약 결과
    FA -->> SB: 응답 반환
    SB -->> FE: 응답
```
---

## 1) 직무분석 작업 생성 (비동기)

```
POST /v1/job/analyze
```

### Request Body

```json
{
  "user_id": 123,
  "name" : "홍길동",
  "company": "코코아",
  "department": "비즈니스셋업스쿼드",
  "position": "Backend Engineer",
  "projects": [{"name": "정산 시스템", "content": "정합성/배치 설계", "period_months": 6}],
  "awards": [{"name": "사내 해커톤 우수상", "year": 2025}],
  "options": {"enable_llm": true, "output_language": "ko", "strict_json": true}
}
```

### Request Field 설명

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `company` | String | O | 회사명 |
| `department` | String | O | 부서명 |
| `position` | String | O | 직무 타이틀 |
| `projects` | Object[] | X | 프로젝트 목록 |
| `awards` | Object[] | X | 수상 목록 |
| `options.enable_llm` | Boolean | X | LLM 사용 여부 |
| `options.output_language` | String | X | 출력 언어 (기본 `ko`) |
| `options.strict_json` | Boolean | X | JSON 강제 여부 |

---

### Response (202 Accepted)

```json
{
  "message": "job_analysis_job_created",
  "data": {
    "job_id": "job_abc123",
    "status": "PENDING"
  }
}
```

---

## 2) 직무분석 상태 조회

```
GET /v1/job/analyze/{job_id}/status
```

### Response (200 OK)

```json
{
  "message": "job_analysis_status",
  "data": {
    "job_id": "job_abc123",
    "status": "PROCESSING"
  }
}
```

---

## 3) 직무분석 결과 조회

```
GET /v1/job/analyze/{job_id}
```

### Response (200 OK)

```json
{
    "message": "ok",
    "data": {
        "introduction": "안녕하세요, 저는 카카오 AI워크플로우에서 backend Engineer로 근무하고 있는 홍길동입니다. AI 기반 워크플로우 솔루션을 통해 고객의 비즈니스 성장을 지원하는 팀입니다. 현재는 대규모 추천 시스템의 API 개선을 중심으로 업무를 진행하고 있으며, 특히 12개월간의 프로젝트 경험을 바탕으로 시스템의 성능과 안정성을 극대화하는 데 기여하고 있습니다. 또한, 사내 해커톤 대상이라는 성과를 통해 혁신적인 아이디어와 기술을 실현하는 데 대한 열정을 보여드릴 수 있습니다.",
        "search_confidence": 0.78
    }
}
```

---

## Error Responses(JSON)

| 상태 코드 | 설명 | 응답 |
| ---: | --- | --- |
| 400 | 잘못된 요청 파라미터 | `{ "message": "invalid_request", "data": null }` |
| 401 | 인증 실패 | `{ "message": "unauthorized", "data": null }` |
| 404 | Job 미존재 | `{ "message": "job_not_found", "data": null }` |
| 409 | 분석 미완료 | `{ "message": "analysis_not_completed", "data": null }` |
| 500 | 서버 내부 오류 | `{ "message": "internal_server_error", "data": null }` |

---

## 응답 필드 정의

| Field | Description |
| --- | --- |
| `job_summary.lines` | 직무 요약 두 줄 |
| `job_summary.confidence` | 결과 신뢰도(0~1) |
| `model_meta` | 사용 모델 메타 정보 |

---

## 직무분석 상태 정의

| 상태 | 설명 |
| --- | --- |
| PENDING | 분석 대기 |
| PROCESSING | 분석 진행 중 |
| COMPLETED | 분석 완료 |
| FAILED | 분석 실패 |
