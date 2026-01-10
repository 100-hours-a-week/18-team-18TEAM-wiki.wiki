# Vector DB API Specification

본 API는 embedding 된 데이터를 Vector DB에 저장하고,
쿼리 embedding을 기반으로 유사도 검색을 수행하기 위한 내부 API이다.

- 본 API는 사용자 화면에 직접 노출되지 않는다.
- embedding 벡터는 사전에 생성되어 전달된다.
- Vector DB는 의미 기반 검색을 위한 파생 데이터 저장소이다.

### vector 저장 api 
```
POST /v1/vector/documents
```



### Request Body

```json
{
  "id": "user_123",
  "embedding": [0.0123, -0.334, 0.8721, ...],
  "document": "홍길동, ABC Tech 백엔드 개발자, hong@abctech.com",
  "metadata": {
    "user_id": 123,
    "type": "user_profile"
  }
}
```

### Request Field

| Field     | Type         | Required | Description          |
| --------- | ------------ | -------- | -------------------- |
| id        | String       | O        | Vector DB 문서의 고유 식별자 |
| embedding | Array<Float> | O        | 사전에 생성된 embedding 벡터 |
| document  | String       | O        | 사람이 읽을 수 있는 원문 텍스트   |
| metadata  | Object       | X        | 필터링 및 관리용 메타데이터      |


### Response (200 ok)

```json
{
  "success": true
}
```

### Vector 유사도 검색 Endpoint

POST /v1/vector/search


### Request (200 OK)

```json
{
  "query_embedding": [0.021, -0.301, 0.812, ...],
  "top_k": 5,
  "filter": {
    "type": "user_profile",
    "user_id": 123
  }
}
```

### Request Fields
| Field           | Type         | Required | Description             |
| --------------- | ------------ | -------- | ----------------------- |
| query_embedding | Array<Float> | O        | 검색에 사용될 쿼리 embedding 벡터 |
| top_k           | Integer      | X        | 반환할 결과 개수 (default: 5)  |
| filter          | Object       | X        | metadata 기반 검색 필터       |



##  명함 생성 결과 조회

```
GET /v1/card/generate/{job_id}
```

### Response (200 OK)

```json
{
  "result_count": 5,
  "data": [
    {
      "id": "user_123",
      "score": 0.93,
      "document": "홍길동, ABC Tech 백엔드 개발자",
      "metadata": {
        "user_id": 123,
        "type": "user_profile"
      }
    },
    {
      "id": "user_456",
      "score": 0.89,
      "document": "김철수, XYZ Corp 프론트엔드 개발자",
      "metadata": {
        "user_id": 123,
        "type": "user_profile"
      }
    }
  ]
}
```
### Response Field
| Field         | Description                  |
| ------------- | ---------------------------- |
| result_count  | 검색 결과 개수                     |
| data.id       | Vector DB 문서 ID              |
| data.score    | 유사도 점수 (cosine similarity 등) |
| data.document | 검색된 원문 텍스트                   |
| data.metadata | 문서의 메타데이터                    |

