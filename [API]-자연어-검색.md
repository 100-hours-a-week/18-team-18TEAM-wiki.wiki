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

-----# Embedding Model Selection

> 본 문서는 검색 서비스에서 사용할 임베딩 모델을 선택하기 위해 수행한  
> 실험 과정과 결과, 그리고 E5-large 모델을 채택하게 된 근거를 정리한다.

---

## 📌 Overview

- **목표**: 사용자 검색 쿼리를 DB 인물 정보와 의미적으로 가장 잘 매칭하는 임베딩 모델 선정
- **비교 대상**: MiniLM, BGE-base, E5-large
- **평가 기준**: Recall@K, Spearman Correlation
- **최종 선택 모델**: **E5-large**

---

## 🎯 Experiment Objective

본 실험의 핵심 목적은 다음과 같다.

> **사용자의 검색 쿼리를  
> DB에 저장된 인물 프로필과 의미적으로 정합한 위치로 매핑하는  
> 임베딩 모델을 선택하는 것**

이를 위해 다음 질문에 답하고자 한다.

- 쿼리가 **관련 인물 근처로 정확히 매핑되는가?**
- 검색 결과 상위에 **정답 인물이 포함되는가?**

본 실험은 **VectorDB, 인덱싱, 서버 성능 요소를 제외**하고  
**임베딩 모델 자체의 표현 능력만을 평가**한다.

---

## 🧪 Experimental Setup

### Dataset

- 인물 프로필 수: **20명**
- 각 인물은 다음 정보를 포함:
  - 직책
  - 경력사항
  - 프로젝트 경험

### Queries

- 직책 기반 쿼리
- 역할·프로젝트 중심 자연어 쿼리
- 실제 서비스 검색 상황을 가정한 비정형 문장

---

## 📐 Evaluation Metrics

### Recall@K

- **정의**: 정답 인물이 상위 K개 검색 결과에 포함되는 비율
- **의미**: 검색 시스템 관점에서 *정답을 놓치지 않는 능력*
- **중요도**: ⭐⭐⭐⭐⭐ (Primary Metric)

### Spearman Correlation

- **정의**: 정답 후보들 간의 순위 정렬 일관성
- **의미**: 임베딩 공간 내 의미적 정렬 품질
- **중요도**: ⭐⭐ (Secondary Metric)

---

## 🧠 Compared Models

| Model | Description |
|------|-------------|
| MiniLM | 경량 문장 임베딩 모델 |
| BGE-base | 검색(Retrieval) 특화 임베딩 모델 |
| **E5-large** | Query–Document 검색을 목표로 학습된 대형 임베딩 모델 |

---

## 📊 Experimental Results

### Performance Comparison

| Model | Recall@1 | Recall@3 | Spearman |
|------|----------|----------|----------|
| MiniLM | 0.0758 | 0.1997 | **0.2702** |
| BGE-base | 0.1114 | 0.2213 | 0.0627 |
| **E5-large** | **0.1158** | **0.2407** | 0.1117 |

---

## 🔍 Result Analysis

### Recall Perspective (Search Success)

- **E5-large**는 Recall@1, Recall@3 모두에서 가장 높은 성능을 기록
- 사용자 쿼리를 **관련 인물 근처로 안정적으로 매핑**하는 능력이 가장 우수함
- 검색 서비스에서 중요한 *정답 누락 방지* 측면에서 최적의 모델

### Ranking Perspective (Spearman)

- MiniLM은 정렬 일관성은 우수하나 검색 성공률이 낮음
- E5-large는 정렬 품질은 중간 수준이나, 검색 성능을 우선시하는 서비스 요구사항에 부합

---

## 🧩 Service-Oriented Decision

본 서비스의 요구사항은 다음과 같다.

- 검색 쿼리를 **의미적으로 정확히 해석**
- 관련 인물을 **상위 검색 결과에 안정적으로 포함**
- 일부 정렬 오차보다 **검색 누락 방지가 더 중요**

이에 따라 다음과 같은 결론에 도달하였다.

> **E5-large는 Query–Document 검색을 목표로 학습된 모델로,  
> Recall@K 기준 가장 우수한 성능을 보였으며  
> 본 서비스의 검색 시나리오에 가장 적합한 임베딩 모델로 판단된다.**

---

## ✅ Conclusion

- 본 실험은 임베딩 모델의 **쿼리–문서 매핑 능력**을 평가하는 것을 목표로 수행되었다.
- 실험 결과, **E5-large**가 검색 성공률 측면에서 가장 우수한 성능을 보였다.
- 따라서 본 서비스의 기본 임베딩 모델로 **E5-large를 채택한다**.

---

## 🚀 Next Steps

- E5-large 기반 VectorDB 연동
- Top-k 검색 후 Re-ranking 전략 검토
- 문서 텍스트 구성 개선을 통한 정렬 품질(Spearman) 향상 실험


