# 명함 생성 API 개요

* **Base URL**: `/v1/card`
* **응답 포맷**: `application/json`
* **인증 방식**: Bearer Token (JWT)

## API 서비스 전체 구조
```mermaid
sequenceDiagram
    participant FE as Frontend
    participant SB as Spring Backend
    participant FA as FastAPI
    participant DB as Card Generation Job DB
    participant S3 as AWS S3
    participant Model as AI Model

    %% 명함 생성 요청
    FE ->> SB: 명함 생성 요청
    SB ->> FA: POST /v1/card/generate

    %% Job 생성
    FA ->> DB: Job 생성 (status=PROCESSING)

    %% AI 처리
    FA ->> Model: AI 레이아웃 해석 및 이미지 생성
    Model -->> FA: 생성된 명함 이미지

    %% S3 업로드 및 결과 저장
    FA ->> S3: 이미지 업로드
    S3 -->> FA: image_url
    FA ->> DB: image_url 저장 및 status=COMPLETED

    %% 결과 조회
    FE ->> SB: 결과 조회 요청 (job_id)
    SB ->> FA: GET /v1/card/generate/{job_id}
    FA ->> DB: Job 결과 조회
    DB -->> FA: image_url
    FA -->> SB: image_url 반환
    SB -->> FE: 응답
```
---

##  명함 생성 작업 생성 (비동기)

```
POST /v1/card/generate
```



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
    "text": "클래식한 느낌에 왼쪽상단에 큰원이 있고 오른쪽 아래에 정보"
  },
}
```

### Request Field

| Field       | Type   | Required | Description |
| ----------- | ------ | -------- | ----------- |
| `user_id`   | Long   | O        | 내부 사용자 ID   |
| `card_info` | Object | O        | 명함 기본 정보    |
| `style`     | Object | X        | 명함 디자인 스타일  |


<details>
<summary><strong style="font-size: 1.3em;">Request Body 상세 (하위 필드 전체)</strong></summary>

### `card_info`

| Field        | Type   | Required | Description |
| ------------ | ------ | -------- | ----------- |
| `name`       | String | O        | 이름          |
| `company`    | String | O        | 회사명         |
| `department` | String | X        | 부서          |
| `position`   | String | X        | 직책          |
| `phone`      | String | X        | 전화번호        |
| `email`      | String | X        | 이메일         |
| `address`    | String | X        | 주소          |

### `style`

| Field  | Type   | Required | Description                         |
| ------ | ------ | -------- | ----------------------------------- |
| `tag`  | String | X        | 스타일 태그 (Classic, Modern, Minimal 등) |
| `text` | String | X        | 자연어 스타일 설명                          |

> 예시:
> *“클래식한 느낌에 왼쪽 상단에 큰 원이 있고 오른쪽 아래에 정보 배치”*
---
</details>




### Response (202 Accepted)

```json
{
  "message": "card_generation_job_created",
  "data": {
    "job_id": "card_job_abc123",
    "status": "PENDING"
  }
}
```



##  명함 생성 상태 조회

```
GET /v1/card/generate/{job_id}/status
```

### Response (200 OK)

```json
{
  "message": "card_generation_status",
  "data": {
    "job_id": "card_job_abc123",
    "status": "PROCESSING"
  }
}
```



##  명함 생성 결과 조회

```
GET /v1/card/generate/{job_id}
```

### Response (200 OK)

```json
{
  "message": "card_generation_completed",
  "data": {
    "card_id": 456,
    "image_url": "https://cdn.example.com/cards/456.png",
  }
}
```

---

## Error Responses (공통)

| 상태 코드 | 설명       |
| ----: | -------- |
|   400 | 잘못된 요청   |
|   401 | 인증 실패    |
|   404 | Job 미존재  |
|   500 | 서버 내부 오류 |

---

##  명함 생성 상태 정의

| 상태         | 설명    |
| ---------- | ----- |
| PENDING    | 생성 대기 |
| PROCESSING | 생성 중  |
| COMPLETED  | 생성 완료 |
| FAILED     | 생성 실패 |

---
