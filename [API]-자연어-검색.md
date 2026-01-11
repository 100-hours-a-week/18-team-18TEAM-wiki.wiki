# Embedding API Specification

본 API는 자연어 텍스트를 embedding 벡터로 변환하기 위한 내부 API이다.

- 입력된 `query`는 내부적으로 embedding 처리된다.
- 생성된 embedding은 Vector DB 검색에 사용된다.
- Response에는 embedding 결과가 아닌,
  query와 의미적으로 가장 유사한 문서(사람) 목록이 반환된다.
- `score`는 query embedding과 document embedding 간의 유사도를 의미한다.

## query, documents embedding(비동기)

```
POST /v1/embedding
```

### Request Body

### - Document Embedding
```json
{
  {
  "purpose": "document",
  "id": "user_123",
  "text": "홍길동, ABC Tech 백엔드 개발자, 이메일 hong@abctech.com",
  "metadata": {
    "user_id": 123,
    "type": "user_profile"
  }
}
}
```

### - Query Embedding
```json
{
  "purpose": "query",
  "query": "프론트엔드 잘 하는 사람 찾아줘",
  "top_k": 2,
  "filter": {
    "type": "user_profile"
  }
}
```

### Request Field

* Request Field 공통

| Field   | Type   | Required | Description                         |
| ------- | ------ | -------- | ----------------------------------- |
| purpose | String | O        | embedding 목적 (`document` / `query`) |

* purpose = document

| Field    | Type   | Required | Description          |
| -------- | ------ | -------- | -------------------- |
| id       | String | O        | Vector DB에 저장될 고유 ID |
| text     | String | O        | embedding 대상 문서 텍스트  |
| metadata | Object | X        | Vector DB 필터링용 메타데이터 |

* purpose = query

| Field  | Type    | Required | Description               |
| ------ | ------- | -------- | ------------------------- |
| query  | String  | O        | 사용자 검색 질의                 |
| top_k  | Integer | X        | 반환할 검색 결과 개수 (default: 2) |
| filter | Object  | X        | metadata 기반 검색 필터         |


### Response (200 ok)

### Document embedding success
```json
{
  "success": true
}
```
### Query Embedding success
```json
{
  "query": "프론트엔드 잘 하는 사람 찾아줘",
  "result_count": 1,
  "data": [
    {
      "id": "user_123",
      "score": 0.93,
      "document": "홍길동, ABC Tech 백엔드 개발자",
      "metadata": {
        "user_id": 123,
        "type": "user_profile"
      }
    }
  ]
}
```

### Response Fields (Query)

| Field | Description |
| --- | --- |
| query | 검색에 사용된 원본 질의 |
| result_count | 검색 결과 개수 |
| data | 검색 결과 목록 |
| data.id | Vector DB 문서 ID |
| data.score | embedding 유사도 점수 |
| data.document | 검색된 문서/사용자 설명 |
| data.metadata | 문서의 메타데이터 |

------

# Vector DB API Specification

본 API는 embedding 된 데이터를 Vector DB에 저장하고,
쿼리 embedding을 기반으로 유사도 검색을 수행하기 위한 내부 API이다.

- 본 API는 사용자 화면에 직접 노출되지 않는다.
- embedding 벡터는 사전에 생성되어 전달된다.
- Vector DB는 의미 기반 검색을 위한 파생 데이터 저장소이다.

-----------

### vector 저장 endpoint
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
---------

### Vector 유사도 검색 endpoint

POST /v1/vector/search


### Request (200 OK)

```json
{
  "query_embedding": [0.021, -0.301, 0.812, ...],
  "top_k": 2,
  "filter": {
  "type": "user_profile"
  }
}
```

### Request Fields
| Field           | Type         | Required | Description             |
| --------------- | ------------ | -------- | ----------------------- |
| query_embedding | Array<Float> | O        | 검색에 사용될 쿼리 embedding 벡터 |
| top_k           | Integer      | X        | 반환할 결과 개수 (default: 5)  |
| filter          | Object       | X        | metadata 기반 검색 필터       |


### Response (200 OK)

```json
{
  "result_count": 2,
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

-----------

### Vector 데이터 삭제

Vector DB에 저장된 기존 벡터 데이터를 삭제한다.

- 본 API는 내부 서비스 전용 API이다.
- Vector DB에서 특정 벡터 레코드를 제거할 때 사용된다.
- 주로 사용자 탈퇴, 이력 삭제, 데이터 정합성 유지 목적으로 호출된다.

---

### Endpoint

DELETE /v1/vector/documents

### Request Body

```json
{
  "id": "user_123"
}
```

### Request Field

| Field | Type   | Required | Description             |
| ----- | ------ | -------- | ----------------------- |
| id    | String | O        | 삭제할 Vector DB 문서의 고유 ID |

### Response (200 Ok)

{
  "success": true
}

------------

## Error Responses (공통)

| 상태 코드 | 설명       |
| ----: | -------- |
|   400 | 잘못된 요청   |
|   401 | 인증 실패    |
|   404 | Job 미존재  |
|   500 | 서버 내부 오류 |

---
