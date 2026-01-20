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

## Embedding Evaluation Metrics (Service Perspective)

본 서비스는 **자연어 검색 기반 인재 탐색 기능**을 제공한다.  
사용자는 다음과 같은 질의를 입력하여 서비스를 이용한다.

- 예시:  
  - *"프론트엔드 잘 하는 사람"*  
  - *"백엔드 경험 많은 개발자"*  

서비스의 핵심 목적은  
**질의의 의미를 정확히 반영하여, 관련성이 높은 사람을 검색 결과 상위에 노출하는 것**이다.

이에 따라 임베딩 모델의 성능은  
"유사도 값의 절대적인 크기"가 아니라  
**"관련된 사람을 얼마나 잘 찾아내고, 상위에 배치하는가"**의 관점에서 평가한다.

---

## Selected Evaluation Metrics

본 서비스의 임베딩 성능 평가는  
다음 두 가지 지표를 중심으로 수행한다.

| Metric | Evaluation Question | Role |
|------|---------------------|------|
| **Spearman Correlation** | 의미적으로 관련된 항목들을 전반적으로 잘 정렬하는가? | 임베딩의 기본적인 의미 표현 능력 |
| **Recall@K** | 실제로 관련된 사람이 Top-K 검색 결과 안에 포함되는가? | 서비스 신뢰성 평가 핵심 지표 |

---

## 1. Spearman Correlation (Semantic Ordering Quality)

Spearman 상관계수는  
정답 기준 순위와 모델 예측 순위가 **얼마나 일관되게 정렬되어 있는지**를 평가한다.

이를 통해 임베딩 모델이 다음과 같은 능력을 갖추었는지를 확인할 수 있다.

- 질의 의미를 기준으로 관련 항목을 **전반적으로 올바른 순서로 정렬하는지**
- 의미적으로 유사한 사람들을 비유사한 사람들보다 **일관되게 상위에 배치하는지**

즉, Spearman은  
임베딩 모델의 **의미 표현 및 정렬 능력에 대한 기본적인 품질 지표**로 활용된다.

---

## 2. Recall@K (Retrieval Effectiveness)

Recall@K는  
**서비스 관점에서 가장 중요한 평가 지표**이다.

Recall@K는 다음 질문에 답한다.

> 사용자가 입력한 검색어에 대해  
> **실제로 관련된 사람이 Top-K 검색 결과 안에 포함되는가?**

예를 들어,
- 검색어: *"프론트엔드 잘 하는 사람"*
- 관련 인물 중 한 명이 Top-5 결과 안에 포함되었다면  
  → 해당 검색은 성공으로 판단한다.

Recall@K는 다음 이유로 서비스 신뢰성과 직결된다.

- 사용자는 모든 결과를 확인하지 않고 **상위 몇 개 결과만 확인**
- 관련된 사람이 Top-K 안에 포함될수록  
  **서비스가 “잘 찾아준다”는 신뢰를 형성**
- 검색 실패(False Negative)가 반복되면  
  서비스 품질에 대한 신뢰가 급격히 저하됨

따라서 Recall@K는  
**임베딩 모델이 실제 서비스 기능을 얼마나 잘 수행하는지**를 직접적으로 평가하는 지표이다.

---

## Evaluation Rationale Summary

본 서비스에서는 임베딩 모델의 평가를 다음과 같이 해석한다.

- **Spearman Correlation**  
  → 임베딩 모델이 의미적으로 유사한 사람들을 전반적으로 잘 정렬하는지 확인
- **Recall@K**  
  → 실제 서비스 환경에서 사용자가 기대하는 인물이 검색 결과 상위에 노출되는지 확인

이 두 지표의 조합은  
임베딩 모델의 **의미 표현 능력**과 **실제 검색 성능**을  
동시에 검증할 수 있는 평가 구조를 제공한다.

-----

# Embedding Model Selection

## 목적

본 실험의 목적은 자연어 검색 기반 서비스에서 사용할 Embedding 모델을 성능, 비용 관점에서 비교 평가하고,
서비스에 가장 적합한 모델을 선정하는 것이다.

---

## 🎯 Experiment Objective

본 실험의 핵심 목적은 다음과 같다.

> **사용자의 검색 쿼리를  
> DB에 저장된 인물 프로필과 의미적으로 가장 유사한 위치로 매핑하고,
> GPU 자원 사용량을 고려하여 서비스 비용을 최소화할 수 있는
> 임베딩 모델을 선택하는 것**

이를 위해 다음 질문에 답하고자 한다.

- 쿼리가 **관련 인물 근처로 정확히 매핑되는가?**
- 검색 결과 상위에 **정답 인물이 포함되는가?**
- GPU 자원 사용량 관점에서 다른 모델 대비 **비용 효율적인가**

본 실험은 **VectorDB, 인덱싱, 서버 성능 요소를 제외**하고  
**임베딩 모델 자체의 표현 능력만을 평가**한다.

---

## 🧪 Experimental Setup

### Dataset

- 인물 프로필 수: **20명**
- 각 인물은 다음 정보를 포함:
  - 이름
  - 직책
  - 경력사항
  - 프로젝트 경험

### Queries

- 전체 쿼리 수: **25개**
- 직책 기반 쿼리
- 역할·프로젝트 중심 자연어 쿼리
- 실제 서비스 검색 상황을 가정한 비정형 문장

---

## 📐 Evaluation Metrics

### Recall@K

- **정의**: 정답 인물이 상위 K개 검색 결과에 포함되는 비율
- **의미**: 검색 시스템 관점에서 *정답을 놓치지 않는 능력*
- **중요도**: ⭐⭐⭐⭐⭐ (Primary Metric)

---

## 🧠 Compared Models

| Model | Description |
|------|-------------|
| **MiniLM** | 경량 문장 임베딩 모델 |
| **BGE-base** | 검색(Retrieval) 특화 임베딩 모델 |
| **E5-large** | Query–Document 검색을 목표로 학습된 대형 임베딩 모델 |
| **GTE-large** | 다양한 텍스트 검색 시나리오를 포괄하도록 학습된 범용 고성능 임베딩 모델 |

-----

항목 | 내용
-- | --
Query 데이터 | 더미 Query 20개
Database 데이터 | 더미 문서 25개
평가 방식 | Query ↔ Database Embedding 후 유사도 검색 (recall@5, recall@7)
실험 환경 | NVIDIA A100 (GPU), CPU 단독 실험 병행

------

## 📊 지표 설명(표 해석 가이드)

| 지표 | 설명 |
| --- | --- |
| **DB Embed (s)** | Vector DB에 저장된 데이터(DB)의 각 항목을 임베딩하는 데 소요된 총 시간(초). 즉, DB에 존재하는 모든 문서를 벡터로 변환하여 Vector DB에 저장하는 과정에 걸린 시간을 의미한다. |
| **Query Embed (avg, s)** | 총 20개의 검색 쿼리를 임베딩하는 데 소요된 시간의 평균값(초). 각 쿼리를 벡터로 변환하는 데 걸리는 평균 처리 시간을 나타낸다. |
| **DB GPU Peak (MB)** | DB의 내용을 임베딩하여 Vector DB에 저장하는 과정에서 GPU VRAM이 가장 많이 사용된 최대 사용량(MB). DB 임베딩 단계에서의 최대 GPU 메모리 요구량을 의미한다. |
| **Query GPU Peak (MB)** | 검색 쿼리를 임베딩하는 과정에서 GPU VRAM이 가장 많이 사용된 최대 사용량(MB). 쿼리 임베딩 단계에서의 최대 GPU 메모리 사용량을 나타낸다. |
| **Recall@K** | 각 쿼리에 대해 상위 K개의 검색 결과 중 정답 문서가 포함되어 있는 비율. 검색 성능을 평가하기 위한 대표적인 지표이다. |


---

## 💻 측정 결과

| Model     | DB Embed (s) | Query Embed (avg, s) | DB GPU Peak (MB) | Query GPU Peak (MB) | Recall@5 | Recall@7 |
| --------- | ------------ | -------------------- | ---------------- | ------------------- | -------- | -------- |
| MiniLM    | 0.0158       | 0.0066               | 6,198.7          | 6,141.6             | 0.358    | 0.445    |
| BGE-base  | 0.0577       | 0.0109               | 6,675.1          | 6,563.3             | 0.293    | 0.396    |
| E5-large  | 0.1723       | 0.0197               | 7,572.5          | 7,422.0             | 0.347    | 0.491    |
| GTE-large | 0.1722       | 0.0201               | 1,442.6          | 1,292.0             | 0.413    | 0.523    |

- BGE-base는 고려하지 않기로 했다. 이유는 다른 모델보다 db gpu peak 사용량과 query gpu peak 사용량이 많다. 그리고 recall 값이 가장 안 좋게 나왔다. 일단 탈락시켰다. 그렇다면 나머지 모델은 어떻게 선택해야 할까..?
- 일단 기본적으로 올라가는 Vram 사용량을 따져보기로 했다.

## 💻 모델별 기본 GPU VRAM 사용량

| Model         | Base VRAM Usage (MiB) | Total VRAM (MiB) |
| ------------- | --------------------: | ---------------: |
| **MiniLM**    |                 3,897 |           40,960 |
| **BGE-base**  |                 4,263 |           40,960 |
| **E5-large**  |                 5,535 |           40,960 |
| **GTE-large** |                 6,827 |           40,960 |

## 💻 모델 선택에 대한 추가 고려 (서비스 관점)

서비스 환경을 기준으로 GPU 자원 사용량을 재검토한 결과,
모델 선택에 대한 판단 기준을 일부 수정하였다.

본 실험에서 측정된 결과에 따르면,
가장 큰 Embedding 연산 시 Peak VRAM 사용량은 약 1.4GB 수준이며,
모델을 GPU 메모리에 로드했을 때의 기본 VRAM 사용량(Base VRAM) 또한
모두 GB 단위가 아닌 수 GB 미만 수준으로 확인되었다.

이러한 조건에서는 RunPod와 같은 GPU 단위 과금 환경에서
경량 모델과 대형 모델 모두 동일한 최소 GPU 사양으로 충분히 수용 가능하며,
VRAM 사용량의 차이가 즉각적인 비용 차이로 이어지지 않는다고 판단하였다.

따라서 본 서비스 단계에서는
GPU 자원 사용량보다는 검색 정확도(Recall) 를
임베딩 모델 선택의 가장 중요한 기준으로 두는 것이 합리적이라고 판단하였다.


-----

# VectorDB 선정

------

## VectorDB 성능 비교 및 최종 선택

본 실험에서는 Qdrant, Weaviate v4, ChromaDB를 대상으로  
쿼리 지연 시간, 대량 벡터 적재(Indexing) 성능, 메모리 사용 특성을 비교하였다.

---

### 🔹 Query Latency 비교

| VectorDB | Avg Query Latency |
|---------|------------------|
| Qdrant | 0.0202s |
| Weaviate v4 | 0.0127s |

- Weaviate는 단일 쿼리 기준 평균 응답 시간에서 Qdrant보다 더 빠른 결과를 보였다.
- 다만, 쿼리 성능만으로 VectorDB를 선택하기에는 서비스 요구사항을 충분히 반영하기 어렵다.

---

### 🔹 ChromaDB 관찰 사항

ChromaDB는 로컬 라이브러리 기반으로 간단히 사용할 수 있다는 장점이 있으나,  
대량 벡터 삽입 시 내부적으로 허용된 **최대 batch 크기 제한**이 존재하였다.

- 대규모 데이터 적재 시 batch 분할 로직이 필수적
- 데이터 규모가 커질수록 관리 복잡도 증가
- 서버형 VectorDB 대비 확장성 측면에서 제약 확인

이에 따라 ChromaDB는 본 서비스의 장기적인 운영 환경에는 적합하지 않다고 판단하였다.

---

### 🔹 Qdrant 리소스 사용 및 인덱싱 성능

**Docker 컨테이너 상태**

| Container ID | Name     | CPU Usage | Memory Usage / Limit | Memory % | Net I/O            | Block I/O           | PIDs |
|-------------|----------|-----------|----------------------|----------|--------------------|---------------------|------|
| 36af187d9d60 | qdrant   | 0.34%     | 214.5MiB / 7.653GiB  | 2.74%    | 8.79kB / 4.45kB    | 4.1kB / 156kB       | 53   |


----

### 🔹 Weaviate 리소스 사용 및 인덱싱 성능

**Docker 컨테이너 상태**

| Container ID | Name     | CPU Usage | Memory Usage / Limit | Memory % | Net I/O            | Block I/O           | PIDs |
|-------------|----------|-----------|----------------------|----------|--------------------|---------------------|------|
| e5bb4a1936a1 | weaviate | 0.27%     | 45.59MiB / 7.653GiB  | 0.58%    | 7.23kB / 3.41kB    | 0B / 201kB          | 15   |


### 비교 & 결정

운영 측면에서 Weaviate는 메모리 사용량이 비교적 낮아 효율적으로 보이나,  
대량 벡터 인덱싱 시 처리 시간이 길어짐에 따라 동일 작업을 수행하기 위해 더 많은 GPU 사용 시간과 운영 비용이 발생할 수 있다.  
반면 Qdrant는 상대적으로 메모리 사용량은 높지만, 인덱싱 속도가 빠르고 검색에 특화된 구조를 갖추고 있어  
지속적인 데이터 추가와 빈번한 검색 요청이 발생하는 서비스 환경에서 전체적인 비용 효율과 운영 안정성이 더 높다고 판단하였다.



