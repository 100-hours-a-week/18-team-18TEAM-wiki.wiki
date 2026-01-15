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

---------------------------------

# 📊 Evaluation Metrics

본 서비스는 VLM 기반 명함 인식 파이프라인으로,  
이미지 입력에 대해 **명함 여부 판단(Classification)** 과  
**OCR 기반 정보 추출(OCR + Information Extraction)** 을 수행한다.

이에 따라 각 태스크의 특성에 맞게 평가 지표를 분리하여 설계하였다.

---

## 1. Classification Evaluation

### Evaluation Metric: Recall

Classification 단계에서는 입력 이미지가 **명함인지 아닌지**를 판단한다.  
본 태스크는 명함 이미지와 비명함 이미지 간 **데이터 불균형**이 발생할 수 있으며,  
단순 Accuracy 지표는 이러한 상황에서 모델의 실제 성능을 충분히 반영하지 못한다.

특히, 실제 서비스 환경에서는  
**명함 이미지를 명함이 아니라고 판단하는 경우(False Negative)** 가  
가장 치명적인 오류로 작용한다.  
해당 경우 후속 OCR 및 정보 추출 단계 자체가 수행될 수 없기 때문이다.

따라서 본 서비스에서는 **Recall**을 주요 평가 지표로 사용한다.

Recall은 다음을 의미한다.

> 실제 명함 이미지 중에서  
> 모델이 명함이라고 올바르게 예측한 비율

이를 통해 진짜 명함과 가짜 명함을 구분해야 하는 문제에서  
모델이 **진짜 명함을 얼마나 놓치지 않고 인식하는지**를 직접적으로 평가할 수 있다.

---

## 2. OCR & Information Extraction Evaluation

OCR 단계에서는 명함 이미지로부터 다음과 같은 **필드 단위 정보**를  
JSON 형태로 추출한다.

- `name` (이름)
- `company_tel` (회사 전화번호)
- `email` (이메일)
- `phone` (휴대폰 번호)

각 필드는 문자열(String) 형태로 출력되며,  
OCR 결과 평가는 두 단계로 분리하여 수행한다.

---

### 2.1 Field Extraction Rate

Field Extraction Rate는 모델이 **해당 필드를 아예 추출했는지 여부**를 평가하는 지표이다.

- 필드 값이 `""` 또는 `null`이 아닌 경우 → 추출 성공
- 필드 값이 비어 있는 경우 → 추출 실패

OCR 결과에서는 필드 자체를 인식하지 못해  
문자열이 전혀 생성되지 않는 경우가 발생할 수 있다.  
이러한 경우 문자열 정확도 지표를 계산할 수 없기 때문에,  
먼저 필드 추출 성공 여부를 확인하기 위해  
Field Extraction Rate를 사용한다.

---

### 2.2 Character Error Rate (CER)

CER(Character Error Rate)는  
추출된 문자열이 정답 문자열과 얼마나 일치하는지를  
**문자 단위 편집 거리(Edit Distance)** 를 기반으로 평가하는 지표이다.

CER = (Substitution + Deletion + Insertion) / Number of GT Characters


- Substitution: 문자가 다른 문자로 치환된 경우
- Deletion: 정답 문자열에는 존재하지만 예측 결과에서 누락된 문자
- Insertion: 정답 문자열에는 없으나 예측 결과에 추가된 문자
- GT Characters: 정답(Ground Truth) 문자열의 전체 문자 수

본 서비스 관점에서 사용자는  
필드가 아예 누락되는 경우도 문제로 인식하지만,  
각 필드별로 글자가 하나씩 잘못 인식된 문자열을  
직접 확인하고 수정하는 과정을  
더 번거롭고 피로하게 느낀다고 판단하였다.

특히 전화번호와 이메일과 같은 정보는  
문자 하나의 오류만으로도 잘못된 정보가 되기 때문에,  
문자 단위 정확도를 정밀하게 평가할 필요가 있다.

이에 따라 각 필드별 문자열 정확도를 평가하기 위해  
CER을 사용한다.

---

## 3. Evaluation Summary

| Task | Evaluation Metric |
|------|------------------|
| Classification (명함 여부 판단) | Recall |
| OCR 필드 추출 여부 | Field Extraction Rate |
| OCR 문자열 정확도 | Character Error Rate (CER) |

본 평가 구조는  
서비스 환경에서의 실사용 신뢰성과  
정량적인 성능 비교를 동시에 만족하도록 설계되었다.

# System Architecture Overview

본 문서는 **Digital Business Card & Talent Analysis Service**의 전체 시스템 아키텍처를 설명한다.  
서비스는 **Spring Backend + FastAPI AI Orchestrator + GPU Model Serving** 구조로 구성되며,  
비동기 AI 작업 처리와 실시간 상태 전달을 핵심 설계 목표로 한다.

---

## Architecture Flow Diagram

```mermaid
flowchart LR

FE["Frontend"]

subgraph SB["Spring Backend"]
  APIGW["API Gateway"]
  CARD["Card Service"]
  USER["User Service"]
  REVIEW["Review Service"]
  SEARCHAPI["Search API"]
  SSE["SSE Push"]
  RDB[("RDB")]
end

subgraph FA["FastAPI AI Orchestrator"]
  ORCH["AI Orchestrator"]
  JOBDB[("AI Job DB")]
  Q[["Queue"]]
  REDIS[("Redis Cache")]

  subgraph HEX["Hex Modules"]
    GHC["GitHub Collector"]
    CALC["Metric Calculator"]
    HEXPROMPT["Hex Prompt Builder"]
  end
end

S3[("S3 Storage")]
VDB[("Vector DB")]
GIT["GitHub API"]

subgraph RP["RunPod Model Serving"]
  LLM["LLM (vLLM)"]
  DIFF["Diffusion"]
  VLM["VLM OCR"]
  EMB["Embedding"]
end

%% Client entry
FE -->|요청| APIGW
APIGW -->|상태 스트림| SSE
SSE -->|진행 알림| FE

%% Domain services
APIGW -->|명함 API| CARD
APIGW -->|사용자 API| USER
APIGW -->|리뷰 API| REVIEW
APIGW -->|검색 API| SEARCHAPI

CARD -->|저장| RDB
USER -->|저장| RDB
REVIEW -->|저장| RDB

%% Upload images
FE -->|이미지 업로드| S3
CARD -->|이미지 URL 저장| RDB

%% Spring -> FastAPI
APIGW -->|AI 요청| ORCH
APIGW -->|결과 조회| ORCH
ORCH -->|상태 결과| APIGW

%% Async job core
ORCH -->|작업 생성| JOBDB
ORCH -->|큐 적재| Q
Q -->|큐 처리| ORCH
ORCH -->|캐시 저장| REDIS

%% 1) 명함 생성
ORCH -->|배경 생성| DIFF
ORCH -->|텍스트 생성| LLM
ORCH -->|결과 업로드| S3
ORCH -->|명함 반영| CARD

%% 2) 명함 OCR
ORCH -->|명함 OCR| VLM
ORCH -->|OCR 반영| CARD

%% 3) 6각 차트 분석
ORCH -->|깃 수집| GHC
GHC -->|API 호출| GIT
GHC -->|원천 데이터| ORCH
ORCH -->|점수 계산| CALC
CALC -->|scores| ORCH
ORCH -->|프롬프트 구성| HEXPROMPT
HEXPROMPT -->|해석 생성| LLM
ORCH -->|분석 저장| RDB

%% 4) 자연어 검색
ORCH -->|임베딩| EMB
ORCH -->|벡터 저장/조회| VDB
SEARCHAPI -->|벡터 검색| VDB

%% 5) 간단 소개
ORCH -->|요약 생성| LLM
ORCH -->|소개 저장| RDB


