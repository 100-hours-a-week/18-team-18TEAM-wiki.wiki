# CARO AI-WIKI

- **Repo**: (링크)

---
## 1. API 설계
[명함 생성](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAPI%5D%EB%AA%85%ED%95%A8%EC%83%9D%EC%84%B1)  
[6각 차트 리뷰](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAPI%5D6%EA%B0%81-%EC%B0%A8%ED%8A%B8-%EB%A6%AC%EB%B7%B0)  
[OCR 명함 스캔](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAPI%5D-OCR-%EB%AA%85%ED%95%A8-%EC%8A%A4%EC%BA%94)  
[자연어 검색](url)  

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

<details>
<summary>📌 자연어 </summary>

# 자연어 검색
-----------

## 1. 모델 api 설계

embedding 모델: SentenceTransformers – all-MiniLM-L6-v2

vectorDB: FAISS 라이브러리 사용 

자연어 검색 구조: 텍스트 입력 - embedding - vectorDB - 출력

| API Name | Endpoint | Method | Input | Output |
|--------|----------|--------|-------|--------|
| Embedding API | `/embedding` | POST | Text | Vector |
| Vector Search API | `/vector/search` | POST | Vector | Search Result |
| Vector Upsert API | `/vector/upsert` | POST | Vector + Metadata | Status |
| Vector Delete API | `/vector/delete` | DELETE | Document ID | Status |

## 1-1. POST /embedding
### Function
- 자연어 텍스트 입력을 수신
- 임베딩 모델에 전달하여 벡터 생성
- 생성된 임베딩 벡터 반환

### Input 스키마

| Field | Type | Required | Description |
|------|------|----------|-------------|
| raw_text | string | Yes | OCR extracted raw text |

### Output 스키마

| Field | Type | Required | Description |
|------|------|----------|-------------|
| embedding | array[number] | Yes | Embedding vector representation of input text |

### Input Example

```json
{
  "raw_text": "프론트엔드 잘 하는 사람"
}
```

### Output Example

```json
{
  "embedding": [
    0.0213,
    -0.1145,
    0.3391,
    0.0087,
    -0.5521
  ]
}
```

## 1-2. POST /vector
### Function
- 임베딩 벡터를 입력으로 수신
- Vector DB에 저장된 벡터들과 유사도 비교 수행
- 가장 유사한 문서 또는 데이터 반환

### Input 스키마

| Field | Type | Required | Description |
|------|------|----------|-------------|
| embedding | array[number] | Yes | Query embedding vector |
| top_k | integer | No | Number of search results (default: 5) | # top-5에 드는 후보를 선정하겠다.

### Output 스키마 

| Field | Type | Description |
|------|------|-------------|
| id | string | Vector document ID |
| score | number | Similarity score |
| text | string | Original stored text |
| metadata | object | Associated metadata |

### Input Example

```json
{
  "embedding": [0.0213, -0.1145, 0.3391, 0.0087],
  "top_k": 3
}
```

### Output Example

```json
{
  "results": [
    {
      "id": "doc_001",
      "score": 0.92,
      "text": "프론트엔드 개발 경험이 풍부한 지원자",
      "metadata": {
        "source": "resume"
      }
    }
  ]
}
```
</details>