##  명함 생성 작업 생성 (비동기)

```
POST /api/v1/ocr/business-card
```


### Request Body

```json
{
  "user_id": 123,
  "image": "file"
}
```

### Request Field

| Field     | Type | Required | Description   |
| --------- | ---- | -------- | ------------- |
| `user_id` | Long | O        | 내부 사용자 ID     |
| `image`   | File | O        | 촬영한 명함 이미지 파일 |


<details> <summary><strong style="font-size: 1.3em;">Request Body 상세</strong></summary>

| 항목    | 설명                      |
| ----- | ----------------------- |
| 형식    | jpeg, png 등 이미지 파일      |
| 전송 방식 | `multipart/form-data`   |
| 저장 여부 | 서버 디스크 저장 없이 메모리 스트림 처리 |


</details>


### Response (202 Accepted)

```json
{
  "message": "card_ocr_job_created",
  "data": {
    "job_id": "ocr_job_abc123",
    "status": "PENDING"
  }
}


```

### 명함 ocr 인식 상태 조회
GET /v1/card/ocr/{job_id}/status

### Response 

```json
{
  "message": "card_ocr_status",
  "data": {
    "job_id": "ocr_job_abc123",
    "status": "PROCESSING"
  }
}

```

---

##  명함 ocr 인식 결과 조회
GET /v1/card/ocr/{job_id}

## Response (200, OK, 성공)

```json
{
  "message": "card_ocr_completed",
  "data": {
    "original_image_url": "https://cdn.example.com/ocr/cards/abc123.jpg",
    "name": "홍길동",
    "email": "hong@abctech.com",
    "mobile_phone": "010-1234-5678",
    "company_phone": "02-1234-5678"
  }
}
```

---
