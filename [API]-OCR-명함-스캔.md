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

# AI Processing Pipeline

본 문서는 사용자가 이미지를 입력했을 때  
AI 시스템 내부에서 처리되는 **단일 파이프라인 흐름**을 단계별로 표현한다.

각 단계는 **이전 단계의 출력물을 입력으로 받아 순차적으로 처리**되며,  
중간 결과는 다음 단계로 전달된다.

---

## Pipeline Flow

```mermaid 
flowchart LR

A["📷 Image Input<br/>(Frontend)"]
D["🔍 Classification<br/>Is Business Card?"]
E["📐 Text Detection<br/>(Bounding Boxes)"]
F["🔤 Text Recognition<br/>(OCR)"]
G["🧩 LLM Structuring<br/>Text → JSON"]
H["📦 Structured Output<br/>(Service Response)"]

A --> D
D -->|Valid| E
D -->|Invalid| X["❌ Drop / Reject"]

E --> F
F --> G
G --> H
```

----

# 모델 선정

정확도 기준. 서비스 입장에서 ocr은 작은 글자 하나가 틀렸을 때 사용자 입장에서 쓰고 싶지 않아할 수 있겠다는 생각을 했다. 그래서 정확도를 최우선을 생각하고 여러 상황에서 ocr 모델을 테스트 해보았다.

-----

## 💿 사용 데이터셋

![KakaoTalk_Photo_2026-01-15-14-28-40 010](https://github.com/user-attachments/assets/ada919fe-c3fb-4a1c-97c8-3360c48e603d)

-> iPhone 17을 이용해서 촬영

------

### 1️⃣ iPhone 17 (4284 × 5712) – 정상적인 이미지

**Inference Time**

| Model          | Inference Time (s) |
| -------------- | -----------------: |
| Qwen-2.5-VL-7B |             10.049 |
| Qwen-2.5-VL-3B |             10.077 |
| Qwen-3-VL-2B   |            539.377 |

**Field-wise Error Rate**

| Field        |     7B | 3B | 2B |
| ------------ | -----: | -: | -: |
| Name         |      0 |  0 |  0 |
| Email        |      0 |  0 |  0 |
| Cell Phone   | 0.1818 |  0 |  0 |
| Office Phone | 0.1538 |  0 |  0 |

**7B 모델 출력 결과 해석**


7B 모델의 전화번호 인식 결과를 살펴보면,
다음과 같은 출력 형태를 확인할 수 있다.

"company_phone": "02-880-1715",
"mobile_phone": "010-5613-5620"


반면, 실제 명함에 기재된 원본 전화번호 형식은 다음과 같다.

"company_phone": "02 880 1715",
"mobile_phone": "010 5613 5620"

**결과 분석**


7B 모델은 전화번호에 포함된 숫자 자체를 잘못 인식하지는 않았으나,
출력 과정에서 구분 기호(-)를 모델이 임의로 생성하여
전화번호 형식을 재구성한 것으로 확인되었다.

즉, 이는 OCR 인식 오류가 아닌 출력 포맷 차이에 따른 결과이며,
숫자 시퀀스의 의미적 정보는 정확하게 보존되고 있다.

-------

### 2️⃣ iPhone 17 (4284 × 5712) – 흔들린 이미지

![shake](https://github.com/user-attachments/assets/b266b132-3d33-48e5-8d7a-e0d88a8ef811)

**Inference Time**

| Model          | Inference Time (s) |
| -------------- | -----------------: |
| Qwen-2.5-VL-7B |             10.025 |
| Qwen-2.5-VL-3B |             10.144 |
| Qwen-3-VL-2B   |            540.401 |


**Field-wise Error Rate**

| Field        |     7B |     3B |     2B |
| ------------ | -----: | -----: | -----: |
| Name         |      0 |      1 |      0 |
| Email        |  0.125 | 0.4583 | 0.0417 |
| Cell Phone   | 0.2727 | 0.8182 |      0 |
| Office Phone | 0.3846 | 0.6154 |      0 |

-> 7B의 결과가 가장 좋게 나왔다.

------

### 3️⃣ iPhone 17 (1713 × 1285) – 해상도 낮은 이미지

![degraded_scale_0 3](https://github.com/user-attachments/assets/749dbfa3-7988-42f1-b2bc-cdbbbf0db231)


**Inference Time**

| Model          | Inference Time (s) |
| -------------- | -----------------: |
| Qwen-2.5-VL-7B |              9.946 |
| Qwen-2.5-VL-3B |             10.074 |
| Qwen-3-VL-2B   |            542.070 |


**Field-wise Error Rate**

| Field        | 7B | 3B |     2B |
| ------------ | -: | -: | -----: |
| Name         |  0 |  0 |      0 |
| Email        |  0 |  0 | 0.0417 |
| Cell Phone   |  0 |  0 |      0 |
| Office Phone |  0 |  0 |      0 |

------

### 4️⃣ iPhone 17 (1142 × 856) – 해상도 낮은 이미지

![degraded_scale_0 2](https://github.com/user-attachments/assets/c9b2005f-1640-48a8-933e-051bc236d69e)


**Inference Time**

| Model          | Inference Time (s) |
| -------------- | -----------------: |
| Qwen-2.5-VL-7B |              9.962 |
| Qwen-2.5-VL-3B |             10.298 |
| Qwen-3-VL-2B   |            538.398 |


**Field-wise Error Rate**

| Field        | 7B | 3B |     2B |
| ------------ | -: | -: | -----: |
| Name         |  0 |  0 |      0 |
| Email        |  0 |  0 | 0.0417 |
| Cell Phone   |  0 |  0 |      0 |
| Office Phone |  0 |  0 |      0 |


--------

### 5️⃣ iPhone 17 (571 × 428) – 해상도 낮은 이미지

![degraded_scale_0 1](https://github.com/user-attachments/assets/45c93f89-ea31-4362-86e9-958c42474a59)


**Inference Time**

| Model          | Inference Time (s) |
| -------------- | -----------------: |
| Qwen-2.5-VL-7B |              8.600 |
| Qwen-2.5-VL-3B |              9.886 |
| Qwen-3-VL-2B   |             12.366 |

**Field-wise Error Rate**

| Field        |    7B |     3B |     2B |
| ------------ | ----: | -----: | -----: |
| Name         | 0.333 |      1 |      1 |
| Email        |     1 | 0.7917 | 0.7917 |
| Cell Phone   |     1 | 1.0909 | 1.0909 |
| Office Phone |     1 | 0.6923 | 0.6923 |

-> 세 모델에 대해서 이 수치가 가장 의미 없다고 생각했다. 이유는 모델이 글자 인식을 원본가 아주 다르게 해 ocr 사용의 의미가 없어지기 때문에 571 × 428 해상도는 ocr이 의미가 없어진다고 생각한다.

-----

**최종 모델 선정: Qwen-2.5-VL-3B**

실험 결과를 종합적으로 분석한 결과,
본 서비스에서는 Qwen-2.5-VL-3B 모델을 최종 OCR 모델로 선택하였다.

우선, 3B 모델은 단일 추론 기준으로는 7B 모델 대비 다소 느린 경향을 보였으나,
vLLM을 inference backend로 사용함으로써 요청 batching과 GPU 메모리 관리 측면에서
추론 속도와 메모리 효율을 유의미하게 개선할 수 있음을 확인하였다.

또한 3B 모델은 7B 모델 대비 기본 VRAM 사용량과 추론 시 Peak VRAM 사용량이 더 낮아,
GPU 단위 과금 환경(RunPod)에서 동일한 GPU 사양으로 더 많은 요청을 처리할 수 있는 여지를 가진다.
이는 곧 장기적인 서비스 운영 비용 절감으로 이어질 수 있다.

정확도 측면에서는,
3B 모델이 7B 모델 대비 일부 케이스에서 성능 저하를 보이기는 하나,
전체 OCR 결과를 기준으로 보았을 때 정확도가 월등하게 떨어진다고 판단할 수준은 아니며,
명함 OCR 서비스의 요구 수준을 충분히 만족한다고 판단하였다.
