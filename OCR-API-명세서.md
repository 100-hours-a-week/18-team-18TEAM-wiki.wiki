# OCR API 명세서

**Base URL:** `https://{server}/ai`

---

## 1. 동기 OCR 분석 (권장)

### `POST /ai/ocr/analyze/sync`

이미지 URL을 전달하면 즉시 결과를 반환합니다.

### Request

**Content-Type:** `multipart/form-data`

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|---------|------|:----:|--------|------|
| `image_url` | string | ✅ | - | 분석할 이미지의 URL (`http://` 또는 `https://` 로 시작) |
| `return_raw` | boolean | ❌ | `false` | `true`면 후처리 없이 원본 VLM 응답 반환 |
| `temperature` | float | ❌ | `0.0` | 모델 추론 temperature |
| `wait_for_ready` | boolean | ❌ | `true` | 모델 준비 대기 여부 |

### Response

**200 OK — 명함인 경우**
```json
{
  "message": "ok",
  "data": {
    "result": {
      "is_business_card": true,
      "name": "홍길동",
      "email": "hong@example.com",
      "company_phone": "02-1234-5678",
      "mobile_phone": "010-1234-5678"
    }
  }
}
```

**200 OK — 명함이 아닌 경우**
```json
{
  "message": "ok",
  "data": {
    "result": {
      "is_business_card": false
    }
  }
}
```

### Result 필드

| 필드 | 타입 | 설명 |
|------|------|------|
| `is_business_card` | boolean | 명함 여부 |
| `name` | string | 이름 (명함인 경우) |
| `email` | string | 이메일 (명함인 경우) |
| `company_phone` | string | 회사 전화번호, 한국 형식 (예: `02-1234-5678`) |
| `mobile_phone` | string | 휴대폰 번호, 한국 형식 (예: `010-1234-5678`) |

---

## 2. 비동기 OCR 분석

### `POST /ai/ocr/analyze`

작업을 제출하고, 나중에 결과를 폴링으로 조회합니다.

**Request** — 동기와 동일 (`multipart/form-data`)

**Response (200 OK)**
```json
{
  "task_id": "abc123",
  "status": "pending",
  "created_at": "2026-02-26T10:00:00Z",
  "poll_url": "/ai/tasks/abc123"
}
```

---

## 3. 작업 상태 조회

### `GET /ai/tasks/{task_id}`

**Response (200 OK)**
```json
{
  "task_id": "abc123",
  "task_type": "ocr",
  "status": "completed",
  "progress": null,
  "created_at": "2026-02-26T10:00:00Z",
  "started_at": "2026-02-26T10:00:01Z",
  "completed_at": "2026-02-26T10:00:03Z",
  "error": null
}
```

| `status` 값 | 설명 |
|-------------|------|
| `pending` | 대기 중 |
| `running` | 처리 중 |
| `completed` | 완료 |
| `failed` | 실패 |

---

## 4. 작업 결과 조회

### `GET /ai/tasks/{task_id}/result`

| 상태 코드 | 의미 |
|----------|------|
| `200` | 완료 — 결과 포함 |
| `202` | 아직 처리 중 |
| `404` | 작업 없음 |
| `500` | 처리 실패 |

---

## 에러 코드 (공통)

| 코드 | 설명 |
|------|------|
| `400` | `image_url` 누락, 잘못된 URL, 이미지 다운로드 실패 |
| `413` | 이미지 파일 크기 초과 |
| `500` | 서버 오류 (VLM 서버 불가용) |

---

## 사용 흐름

### 동기 (권장)

```
[이미지 URL 준비]
  → POST /ai/ocr/analyze/sync  (image_url 전달)
  → [결과 즉시 표시]
```

### 비동기

```
POST /ai/ocr/analyze  (image_url 전달)
  → task_id 저장
  → GET /ai/tasks/{task_id} 폴링 (status === "completed" 될 때까지)
  → GET /ai/tasks/{task_id}/result
```

---

> `image_url`은 외부에서 접근 가능한 공개 URL이어야 합니다.
> 이미지는 서버에서 자동으로 최적 크기로 리사이즈됩니다.
> 국내 전화번호는 자동으로 표준 형식(예: `010-1234-5678`)으로 정규화됩니다.
