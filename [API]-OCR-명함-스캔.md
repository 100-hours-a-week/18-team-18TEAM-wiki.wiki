<details>
<summary>📌 OCR </summary>

# ocr
-----------
## 1. 모델 api 설계

사용 ocr 모델: vlm (모델은 미정)

| API Name | Endpoint | Method | Input | Output |
|--------|----------|--------|-------|--------|
| Preprocessing API | `/preprocess` | POST | Image | Image |
| OCR API | `/vlm` | POST | Image | text |

## 1-1. POST /preprocess
### Function
- 입력받은 이미지의 빛 밝기, 배경 제거 등 전처리를 수행하여 깨끗한 이미지 반환

### Input 스키마

| Field | Type | Required | Description |
|------|------|----------|-------------|
| image | string | Yes | Base64 encoded image data |

### Output 스키마

| Field | Type | Required | Description |
|------|------|----------|-------------|
| image | string | Yes | Base64 encoded image data |
| image | string | Yes | Base64 encoded preprocessed image data |

### Input Example

```json
{
  "image": "iVBORw0KGgoAAAANSUhEUgAA..."
}
```

### Output Example

```json
{
  "image": "iVBORw0KGgoAAAANSUhEUgAA...processed"
}
```

## 1-2. POST /vlm
### Function
- 이미지를 입력 받아 ocr로 텍스트 검출

### Input 스키마

| Field | Type | Required | Description |
|------|------|----------|-------------|
| image | string | Yes | Base64 encoded image data |

### Output 스키마

| Field | Type | Required | Description |
|------|------|----------|-------------|
| name | string | No | Detected person name |
| email | string | No | Detected email address |
| mobile_phone | string | No | Detected mobile phone number |
| landline_phone | string | No | Detected landline (company) phone number |

### Input Example

```json
{
  "image": "iVBORw0KGgoAAAANSUhEUgAA..."
}
```

### Output Example

```json
{
  "is_business_card": true,
  "confidence": 0.93, # true, false에 대한 신뢰도
  "name": "홍길동",
  "email": "hong@example.com",
  "mobile_phone": "010-1234-5678",
  "landline_phone": "1577-3456"
}
```

### API가 서비스 전체 구조에서 차지하는 역할과 연동 관계

Client
 → Preprocess API
 → VLM API
 → JSON Output

------------

## 2. 모델 추론 성능 최적화

--------------

## 3. 서비스 아키텍쳐 모듈과

### 3-1. 서비스 아키텍쳐 다이어그램

### 3-2. 모듈의 책임과 기능에 대한 설명


### 3-3. 모듈 간 인터페이스 설계 내용

-------------------
</details>

