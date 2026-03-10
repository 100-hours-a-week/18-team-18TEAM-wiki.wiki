# 명함 생성 API 명세

- **Base URL**: `/ai`
- **응답 포맷**: `application/json`
- **인증 방식**: `Authorization` 헤더 (Bearer Token, optional)

## API 서비스 전체 구조

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant SB as Spring Backend
    participant FA as FastAPI
    participant Redis as Redis (Task Store)
    participant Worker as Card Worker
    participant VLLM as VLLMClient
    participant ComfyUI as ComfyUIClient (RunPod SDXL)

    FE ->> SB: 명함 생성 요청
    SB ->> FA: POST /ai/card/generate
    FA ->> Redis: Task 생성 (status=pending)
    FA -->> SB: task_id + poll_url 반환 (202)

    Worker ->> Redis: status=running, progress=planning_layout
    Worker ->> VLLM: style.text → SDXL 프롬프트 + layout_hint
    VLLM -->> Worker: sdxl_prompt, layout_hint
    Worker ->> ComfyUI: SDXL 배경 이미지 생성
    ComfyUI -->> Worker: background image (base64)
    Worker ->> VLLM: 배경 이미지 분석 → CardLayoutPlan
    Worker ->> Worker: 텍스트 오버레이 렌더링 (PIL/numpy)
    Worker ->> Redis: status=running, progress=rendering_text
    Worker ->> Worker: 로컬 저장 → /ai/cards/{task_id}.png
    Worker ->> Redis: status=completed, result 저장

    SB ->> FA: GET /ai/tasks/{task_id}
    FA ->> Redis: 상태 조회
    FA -->> SB: TaskStatusResponse

    SB ->> FA: GET /ai/tasks/{task_id}/result
    FA ->> Redis: 결과 조회
    FA -->> SB: image_data_url + image_url
```

---

## 엔드포인트 목록

| Method | Path | 설명 |
|--------|------|------|
| `POST` | `/ai/card/generate` | 비동기 명함 생성 작업 제출 |
| `POST` | `/ai/card/generate/sync` | 동기 명함 생성 (즉시 결과 반환) |
| `GET` | `/ai/tasks/{task_id}` | 작업 상태 조회 (폴링용) |
| `GET` | `/ai/tasks/{task_id}/result` | 작업 결과 조회 |
| `GET` | `/ai/cards/{filename}` | 생성된 명함 이미지 서빙 (개발용) |

---

## 1. 비동기 명함 생성 작업 제출

```
POST /ai/card/generate
```

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | X | Bearer Token |
| `X-Request-Id` | X | 요청 추적 ID |

### Request Body

```json
{
  "user_id": 123,
  "card_info": {
    "name": "홍길동",
    "company": "ABC Tech",
    "department": "플랫폼팀",
    "position": "백엔드 개발자",
    "phone": "010-1234-5678",
    "email": "hong@abctech.com",
    "address": "서울특별시 강남구"
  },
  "style": {
    "tag": "Classic",
    "text": "클래식한 느낌에 왼쪽 상단에 큰 원이 있고 오른쪽 아래에 정보 배치"
  }
}
```

### Request Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | Integer | **O** | 내부 사용자 ID |
| `card_info` | Object | **O** | 명함 기본 정보 |
| `style` | Object | X | 명함 디자인 스타일 (기본값 적용) |

#### `card_info`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | String | **O** | 이름 |
| `company` | String | **O** | 회사명 |
| `department` | String | X | 부서 |
| `position` | String | X | 직책 |
| `phone` | String | X | 전화번호 |
| `email` | String | X | 이메일 |
| `address` | String | X | 주소 |

#### `style`

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `tag` | Enum | X | `Classic` | 스타일 태그 |
| `text` | String | X | `null` | 자연어 스타일 설명 |

#### `style.tag` 가능한 값

| 값 | 설명 |
|----|------|
| `Classic` | 클래식 |
| `Geometric` | 기하학적 |
| `Vintage` | 빈티지 |
| `Vivid` | 선명한 |
| `Luxurious` | 고급스러운 |
| `Textured` | 텍스처 |

### Response (202 Accepted)

```json
{
  "task_id": "a1b2c3d4-e5f6-...",
  "status": "pending",
  "created_at": "2026-03-10T12:00:00.000Z",
  "poll_url": "/ai/tasks/a1b2c3d4-e5f6-..."
}
```

| Field | Type | Description |
|-------|------|-------------|
| `task_id` | String | 작업 ID (UUID) |
| `status` | Enum | 초기 상태 (`pending`) |
| `created_at` | DateTime | 작업 생성 시각 (ISO 8601) |
| `poll_url` | String | 상태 폴링 URL |

---

## 2. 동기 명함 생성

```
POST /ai/card/generate/sync
```

Request Body 및 Headers는 비동기 방식과 동일.

### Response (200 OK)

```json
{
  "message": "ok",
  "data": {
    "image_data_url": "data:image/png;base64,iVBORw0...",
    "image_url": "/ai/cards/a1b2c3d4-e5f6-....png",
    "width": 1104,
    "height": 624,
    "style_tag": "Classic"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `image_data_url` | String | Base64 Data URL (`data:image/png;base64,...`) |
| `image_url` | String | 서버 이미지 경로 (`/ai/cards/{uuid}.png`) |
| `width` | Integer | 이미지 너비 (px), 항상 `1104` |
| `height` | Integer | 이미지 높이 (px), 항상 `624` |
| `style_tag` | String | 적용된 스타일 태그 |

### Error Responses

| 상태 코드 | 설명 |
|-----------|------|
| 500 | 카드 생성 실패 |
| 504 | ComfyUI/RunPod 타임아웃 |

---

## 3. 작업 상태 조회 (폴링)

```
GET /ai/tasks/{task_id}
```

### Response (200 OK)

```json
{
  "task_id": "a1b2c3d4-e5f6-...",
  "task_type": "card",
  "status": "running",
  "progress": "planning_layout",
  "created_at": "2026-03-10T12:00:00.000Z",
  "started_at": "2026-03-10T12:00:01.000Z",
  "completed_at": null,
  "error": null
}
```

| Field | Type | Description |
|-------|------|-------------|
| `task_id` | String | 작업 ID |
| `task_type` | String | `"card"` |
| `status` | Enum | 작업 상태 |
| `progress` | String\|null | 진행 단계 (`planning_layout` → `rendering_text`) |
| `created_at` | DateTime | 생성 시각 |
| `started_at` | DateTime\|null | 시작 시각 |
| `completed_at` | DateTime\|null | 완료 시각 |
| `error` | String\|null | 실패 시 오류 메시지 |

### Error Responses

| 상태 코드 | 설명 |
|-----------|------|
| 404 | Task 미존재 |

---

## 4. 작업 결과 조회

```
GET /ai/tasks/{task_id}/result
```

### Response (200 OK) — 완료 시

```json
{
  "message": "ok",
  "data": {
    "image_data_url": "data:image/png;base64,iVBORw0...",
    "image_url": "/ai/cards/a1b2c3d4-e5f6-....png",
    "width": 1104,
    "height": 624,
    "style_tag": "Classic"
  }
}
```

### 미완료 시 (202)

작업이 아직 진행 중이면 202를 반환합니다. 재폴링이 필요합니다.

**pending 상태:**
```json
{ "message": "Task pending", "status": "pending" }
```

**running 상태:**
```json
{ "message": "Task running", "status": "running", "progress": "rendering_text" }
```

### Error Responses

| 상태 코드 | 설명 |
|-----------|------|
| 202 | 아직 pending 또는 running (재폴링 필요) |
| 404 | Task 미존재 |
| 500 | 작업 실패 (`error` 필드에 메시지 포함) |

---

## 5. 명함 이미지 서빙 (개발/테스트용)

```
GET /ai/cards/{filename}
```

생성된 PNG 파일을 직접 서빙합니다.
프로덕션에서는 Spring 서버가 이미지를 S3에 업로드하여 사용합니다.

| 상태 코드 | 설명 |
|-----------|------|
| 200 | `image/png` 반환 |
| 404 | 파일 미존재 |

---

## 작업 상태 정의

| 상태 | 설명 |
|------|------|
| `pending` | 생성 대기 (큐 진입) |
| `running` | 생성 중 |
| `completed` | 생성 완료 |
| `failed` | 생성 실패 |

## Progress 단계 (`status=running` 시)

| 값 | 설명 |
|----|------|
| `planning_layout` | VLM 스타일 분석 + SDXL 배경 이미지 생성 중 |
| `rendering_text` | 배경 분석 후 텍스트 오버레이 렌더링 중 |

---

## 공통 Error Responses

| 상태 코드 | 설명 |
|-----------|------|
| 400 | 잘못된 요청 (필수 필드 누락 등) |
| 404 | 리소스 미존재 |
| 500 | 서버 내부 오류 |
| 504 | 외부 AI 모델 타임아웃 |

---
