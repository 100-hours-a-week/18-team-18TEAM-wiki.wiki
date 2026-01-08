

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
