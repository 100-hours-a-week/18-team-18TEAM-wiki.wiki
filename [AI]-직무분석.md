# 직무요약 API 개요

* **Base URL**: `/v1/job`
* **응답 포맷**: `application/json`
* **인증 방식**: Bearer Token (JWT)

## 1) 직무요약 요청

```
POST /v1/job/analyze
```

### Request Body

```json
{
  "target": {"user_id": "u_2001"},
  "profile": {
    "company": "코코아",
    "team": "비즈니스셋업스쿼드",
    "role_title": "Backend Engineer",
    "role_description": "신규 비즈니스 도메인 백엔드 설계와 운영",
    "projects": [{"name": "정산 시스템", "summary": "정합성/배치 설계", "period_months": 6}],
    "awards": [{"title": "사내 해커톤 우수상", "year": 2025}]
  },
  "reviews": [{"badges": ["신뢰높음"], "text": "장애 대응이 빠르고 커뮤니케이션이 좋음"}],
  "options": {"enable_llm": true, "output_language": "ko", "strict_json": true}
}
```

### Request Field 설명

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `target.user_id` | String | O | 내부 사용자 ID |
| `profile.company` | String | X | 회사명 |
| `profile.team` | String | X | 팀명 |
| `profile.role_title` | String | X | 직무 타이틀 |
| `profile.role_description` | String | X | 직무 설명 |
| `profile.projects` | Object[] | X | 프로젝트 목록 |
| `profile.awards` | Object[] | X | 수상 목록 |
| `reviews` | Object[] | X | 리뷰 목록 |
| `options.enable_llm` | Boolean | X | LLM 사용 여부 |
| `options.output_language` | String | X | 출력 언어 (기본 `ko`) |
| `options.strict_json` | Boolean | X | JSON 강제 여부 |

---

## 2) 직무요약 응답

### Response (200 OK)

```json
{
  "message": "ok",
  "data": {
    "user_id": "u_2001",
    "job_summary": {
      "lines": [
        "신규 사업 도메인의 백엔드 설계·운영 안정화를 맡는 역할",
        "정합성/배치 설계와 장애 대응 역량이 핵심입니다."
      ],
      "confidence": 0.72
    },
    "model_meta": {"llm_used": true, "prompt_version": "job_v1"}
  }
}
```

---

## Error Responses(JSON)

| 상태 코드 | 설명 | 응답 |
| ---: | --- | --- |
| 400 | 잘못된 요청 파라미터 | `{ "message": "invalid_request", "data": null }` |
| 401 | 인증 실패 | `{ "message": "unauthorized", "data": null }` |
| 500 | 서버 내부 오류 | `{ "message": "internal_server_error", "data": null }` |

---

## 응답 필드 정의

| Field | Description |
| --- | --- |
| `job_summary.lines` | 직무 요약 두 줄 |
| `job_summary.confidence` | 결과 신뢰도(0~1) |
| `model_meta` | 사용 모델 메타 정보 |
