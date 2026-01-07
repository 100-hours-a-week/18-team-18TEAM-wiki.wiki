# ocr
-----------
## 1. 모델 api 설계

사용 ocr 모델: gpt vision
 
ocr 구조: data preprocessing - gpt vision - text normalization - llm(with vllm) -> json 형태의 데이터 출력

| API Name | Endpoint | Method | Input | Output |
|--------|----------|--------|-------|--------|
| data preprocessing | `/preprocess` | POST | Image | Image |
| Vision OCR API | `/vision` | POST | Image | OCR Text |
| Text Normalize API | `/norm` | POST | OCR Text | Normalized Text |
| LLM API | `/text` | POST | Normalized Text | Structured JSON |

## POST /preprocess
### Function
- 이미지를 입력받아 OCR 모델로 넘기기 전에 전처리 수행
- 배경과 이미지 분리, 이미지 노이즈 제거
- 전처리 수행 결과 이미지 반환

### Input 스키마
| Field | Type | Required | Description |
|------|------|----------|-------------|
| image | string | Yes | Base64 encoded image data |

### Output 스키마
| Field | Type | Required | Description |
|------|------|----------|-------------|
| image | string | Yes | Base64 encoded image data |
| preprocess_steps | array | No | List of applied preprocessing steps |

### Input Example
```json
{
  "image": "iVBORw0KGgoAAAANSUhEUgAA..."
}
```

### Output Example
```json
{
  "image": "iVBORw0KGgoAAAANSUhEUgAA...processed",
  "preprocess_steps": [
    {
      "name": "grayscale",
      "enabled": true
    },
    {
      "name": "noise_reduction",
      "enabled": true
    },
    {
      "name": "binarization",
      "enabled": true
    },
    {
      "name": "resize",
      "enabled": false
    }
  ]
}
```

## POST /vision
### Function
- 전처리를 수행한 이미지 입력을 받아 OCR 수행
- GPT Vision 모델로 이미지 내 텍스트 추출
- OCR 원본 텍스트 결과 반환

### Input 스키마
| Field | Type | Required | Description |
|------|------|----------|-------------|
| image | string | Yes | Base64 encoded processed image data |

### Output 스키마
| Field | Type | Required | Description |
|------|------|----------|-------------|
| image | string | Yes | Base64 encoded image data |
| raw_text | string | Yes | OCR extracted raw text |
| blocks | array | No | OCR text blocks |

### Input Example

```json
{
  "image": "iVBORw0KGgoAAAANSUhEUgAA...processed"
}
```

### Output Example

```json
{
  "raw_text": "홍길동\nhong@example.com\n010-1234-5678\n1577-3456",
  "blocks": [
    {
      "type": "name",
      "content": "홍길동"
    },
    {
      "type": "email",
      "content": "hong@example.com"
    },
    {
      "type": "phone",
      "content": "010-1234-5678"
    },
    {
      "type": "office_num",
      "content": "1577-3456"
    }
  ]
}
```

## POST /norm (out)
### Function
- OCR 결과 텍스트 정규화
- 불필요한 노이즈 제거 (우리 서비스에서 추출하는 내용은 이름, 이메일, 휴대전화, 회사전화인데 이 이외의 내용이 들어오면 제거,, llm단위에서 충분히 가능할,,듯요)
- 공백 및 줄바꿈 정리
- 이메일, 전화번호 패턴 추출
- LLM 처리에 적합한 텍스트 생성

### Input 스키마
| Field | Type | Required | Description |
|------|------|----------|-------------|
| raw_text | string | Yes | OCR extracted raw text |
| norm_text | string | Yes | Normalize text |

### Output 스키마

| Field | Type | Required | Description |
|------|------|----------|-------------|
| raw_text | string | Yes | OCR extracted raw text |
| norm_text | string | Yes | Normalize text |
| metadata | array[string] | No | Normalize text blocks |

### Input Example

```json
{
  "raw_text": "홍길동\nhong@example.com\n010-1234-5678\n1577-3456"
}
```

### Output Example

```json
  {
  "normalized_text": "홍길동\nhong@example.com\n010-1234-5678\n1577-3456",
  "metadata": {
    "emails": ["hong@example.com"],
        "phones": [
      {
        "number": "010-1234-5678",
        "type": "mobile"
      },
      {
        "number": "1577-3456",
        "type": "company"
      }
    ]
  }
}
```

## POST /text
### Function
- 정제된 텍스트 기반 의미 추출
- vLLM 기반 LLM 추론 수행
- 이름, 이메일, 전화번호 JSON 구조화

### Input 스키마

| Field | Type | Required | Description |
|------|------|----------|-------------|
| norm_text | string | Yes | Normalize text |

### Output 스키마

| Field | Type | Required | Description |
|------|------|----------|-------------|
| Structured JSON | string | Yes | Normalize text |

### Input Example

```json
{
  "text": "홍길동\nhong@example.com\n010-1234-5678\n1577-3456"
}
```

### Output Example

```json
{
  "name": "홍길동",
  "email": "hong@example.com",
  "phone": "010-1234-5678"
  "office_num" : "1577-3456"
}
```

------------

## 2. 모델 추론 성능 최적화

--------------

## 3. 서비스 아키텍쳐 모듈과

### 3-1. 서비스 아키텍쳐 다이어그램

### 3-2. 모듈의 책임과 기능에 대한 설명


### 3-3. 모듈 간 인터페이스 설계 내용

-------------------

# 자연어 검색
-----------

## 1. 모델 api 설계

embedding 모델: SentenceTransformers – all-MiniLM-L6-v2

vectorDB: FAISS 라이브러리 사용 

자연어 검색 구조: 텍스트 입력 - embedding - vectorDB - 출력

| API Name | Endpoint | Method | Input | Output |
|--------|----------|--------|-------|--------|
| Embedding API | `/embedding` | POST | Text | Vector |
| Vector Search API | `/vector` | POST | Vector | Search Result |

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
  "search": "프론트엔드 잘 하는 사람"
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
| embedded_text | integer | Yes | OCR extracted raw text |

### Output 스키마 

| Field | Type | Required | Description |
|------|------|----------|-------------|
| results | array | Yes | Similarity search results |

### Input Example

```json
{
  "embedding": [
    0.0213,
    -0.1145,
    0.3391,
    0.0087,
    -0.5521
  ],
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
      "text": "프론트엔드 개발 경험이 풍부한 지원자"
    },
    {
      "id": "doc_014",
      "score": 0.87,
      "text": "React와 TypeScript 기반 웹 서비스 개발자"
    },
    {
      "id": "doc_032",
      "score": 0.81,
      "text": "UI/UX 개선 경험이 있는 프론트엔드 엔지니어"
    }
  ]
}
```