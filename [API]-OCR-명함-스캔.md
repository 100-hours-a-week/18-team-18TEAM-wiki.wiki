##  ocr 생성 (비동기)


사용자가 촬영한 이미지를 업로드하면  
서버 내부 파이프라인을 통해 **전처리 → 명함 분류 → OCR**을 수행한다.

- 명함 분류(classification)는 **preprocess 이후 내부 단계**로 수행된다.
- classification은 별도의 API로 분리되지 않으며, OCR 파이프라인에 포함된다.

---

### Request Body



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

### image (multipart/form-data)

| 항목 | 설명 |
| ---- | ---- |
| 전송 방식 | `multipart/form-data` |
| 데이터 형태 | 이미지 파일의 **바이너리 데이터** |
| 파일 경로 전송 여부 | ❌ 파일 경로는 전송되지 않음 |
| Base64 인코딩 | ❌ 사용하지 않음 |
| 지원 포맷 | jpeg, png 등 |
| 처리 방식 | 서버 디스크 저장 없이 **메모리 스트림 처리** |

=> 전송 방식에 대한 공부
“사용자가 촬영한 명함 이미지를
파일로 저장하지 않고,
바이너리 스트림 형태로 FastAPI 서버에 전달한다.”

multipart/form-data는 이미지와 같은 바이너리 데이터를
원본 손실 없이 전송하기 위한 HTTP 요청 형식으로,
Base64 인코딩 없이 파일을 그대로 전달할 수 있어
OCR과 같은 대용량 이미지 처리에 적합하다.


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


---

##  명함 ocr 인식 결과 조회
GET /v1/card/ocr/{job_id}

## Response (200, OK, 성공)

```json
{
  "message": "card_ocr_completed",
  "data": {
    "classification": {
      "is_business_card": true,
      "confidence": 0.94
    },
    "original_image_url": "https://cdn.example.com/ocr/cards/abc123.jpg",
    "name": "홍길동",
    "email": "hong@abctech.com",
    "mobile_phone": "010-1234-5678",
    "company_phone": "02-1234-5678"
  }
}
```

### Response (200 OK, 실패 – 명함 아님)

```json

{
  "message": "card_ocr_failed",
  "error_code": "NOT_BUSINESS_CARD",
  "data": {
    "classification": {
      "is_business_card": false,
      "confidence": 0.88
    }
  }
}

```

---

## 명함 OCR 작업 상태 정의

| 상태 | 설명 |
| --- | --- |
| PENDING | OCR 작업이 생성되어 처리 대기 중인 상태 |
| PROCESSING | OCR 작업이 진행 중인 상태 |
| COMPLETED | OCR 작업이 정상적으로 완료된 상태 |
| FAILED | OCR 작업이 실패한 상태 |