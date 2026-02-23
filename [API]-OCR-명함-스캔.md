<head></head><h1 data-start="95" data-end="135" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">📘 OCR Business Card API Specification</h1><h2 data-start="137" data-end="151" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">1. Overview</h2><p data-start="153" data-end="211" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">사용자가 촬영한 명함 이미지를 업로드하면,<br data-start="176" data-end="179">서버 내부 OCR 파이프라인을 통해 다음 단계를 수행한다:</p><pre class="overflow-visible! px-0!" data-start="213" data-end="400" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-tag">Image</span></span><span> Upload
   ↓
In-Memory </span><span><span class="hljs-attribute">Resize</span></span><span> (Token Control)
   ↓
Business Card Classification (LLM 내부)
   ↓
OCR Extraction
   ↓
Phone Number Normalization
   ↓
Result Storage (Task System)
</span></span></code></div></div></pre><ul data-start="402" data-end="528" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li data-start="402" data-end="440"><p data-start="404" data-end="440">Classification은 별도 API가 아닌 OCR 내부 단계</p></li><li data-start="441" data-end="483"><p data-start="443" data-end="483">Vision-Language Model (Qwen2.5-VL) 기반 처리</p></li><li data-start="484" data-end="504"><p data-start="486" data-end="504">Async / Sync 모두 지원</p></li><li data-start="505" data-end="528"><p data-start="507" data-end="528">vLLM Serverless 추론 기반</p></li></ul><hr data-start="530" data-end="533" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h1 data-start="535" data-end="549" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">2. Async OCR</h1><h2 data-start="551" data-end="567" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">2.1 OCR 작업 생성</h2><h3 data-start="569" data-end="581" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Endpoint</h3><pre class="overflow-visible! px-0!" data-start="583" data-end="611" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>POST /ai/ocr/analyze
</span></span></code></div></div></pre><h3 data-start="613" data-end="629" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Content-Type</h3><pre class="overflow-visible! px-0!" data-start="631" data-end="658" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>multipart/form-data
</span></span></code></div></div></pre><hr data-start="660" data-end="663" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h3 data-start="665" data-end="683" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Request Fields</h3><div class="TyagGW_tableContainer" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Field | Type | Required | Description
-- | -- | -- | --
file | File | O | 촬영한 명함 이미지
model | String | X | 기본값: Qwen/Qwen2.5-VL-3B-Instruct
temperature | Float | X | 기본값: 0.0
wait_for_ready | Boolean | X | 기본값: true
return_raw | Boolean | X | 기본값: false

</div></div><hr data-start="3009" data-end="3012" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h1 data-start="3014" data-end="3052" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">5. Business Card Classification Rule</h1><p data-start="3054" data-end="3067" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">LLM 내부 판단 기준:</p><h3 data-start="3069" data-end="3078" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">필수 조건</h3><ul data-start="3079" data-end="3127" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li data-start="3079" data-end="3089"><p data-start="3081" data-end="3089">개인 이름 존재</p></li><li data-start="3090" data-end="3104"><p data-start="3092" data-end="3104">연락처 정보 2개 이상</p></li><li data-start="3105" data-end="3114"><p data-start="3107" data-end="3114">인쇄된 텍스트</p></li><li data-start="3115" data-end="3127"><p data-start="3117" data-end="3127">카드 형태 레이아웃</p></li></ul><h3 data-start="3129" data-end="3138" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">제외 조건</h3><ul data-start="3139" data-end="3186" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li data-start="3139" data-end="3144"><p data-start="3141" data-end="3144">손글씨</p></li><li data-start="3145" data-end="3156"><p data-start="3147" data-end="3156">전단지 / 광고물</p></li><li data-start="3157" data-end="3168"><p data-start="3159" data-end="3168">영수증 / 계약서</p></li><li data-start="3169" data-end="3175"><p data-start="3171" data-end="3175">스크린샷</p></li><li data-start="3176" data-end="3186"><p data-start="3178" data-end="3186">메모 형식 문서</p></li></ul><hr data-start="3188" data-end="3191" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h1 data-start="3193" data-end="3224" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">6. Phone Number Normalization</h1><p data-start="3226" data-end="3236" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">자동 정규화 처리:</p><ul data-start="3238" data-end="3314" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li data-start="3238" data-end="3250"><p data-start="3240" data-end="3250">+82 → 0 변환</p></li><li data-start="3251" data-end="3272"><p data-start="3253" data-end="3272">010-XXXX-XXXX 형식 통일</p></li><li data-start="3273" data-end="3288"><p data-start="3275" data-end="3288">02 서울 지역번호 처리</p></li><li data-start="3289" data-end="3303"><p data-start="3291" data-end="3303">1588 대표번호 처리</p></li><li data-start="3304" data-end="3314"><p data-start="3306" data-end="3314">중복 번호 제거</p></li></ul><hr data-start="3316" data-end="3319" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h1 data-start="3321" data-end="3347" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">7. Environment Variables</h1><pre class="overflow-visible! px-0!" data-start="3349" data-end="3455" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-env"><span>VLLM_MODEL=Qwen/Qwen2.5-VL-3B-Instruct
VLLM_BASE_URL=https://api.runpod.ai/...
VLLM_API_KEY=...
</span></code></div></div></pre><hr data-start="3457" data-end="3460" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h1 data-start="3462" data-end="3487" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">8. Architecture Summary</h1><pre class="overflow-visible! px-0!" data-start="3489" data-end="3610" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">Client</span></span><span>
   ↓
FastAPI AI Orchestrator
   ↓
</span><span><span class="hljs-built_in">Producer</span></span><span> (</span><span><span class="hljs-built_in">Task</span></span><span> Submit)
   ↓
OCR Worker
   ↓
</span><span><span class="hljs-function">vLLM <span class="hljs-title">Serverless</span></span></span><span> </span><span><span class="hljs-params">(Qwen<span class="hljs-number">2.5</span></span></span><span>-VL)
</span></span></code></div></div></pre>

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

![picture](https://github.com/user-attachments/assets/cbb06d35-123b-4ec2-9f2b-25b3c274ee7f)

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

![sshake](https://github.com/user-attachments/assets/63f3e4f8-b944-4fd6-834a-b7a98768e0ea)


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

![001](https://github.com/user-attachments/assets/598b357c-ec00-404c-8580-7b3e010c64c1)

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


![002](https://github.com/user-attachments/assets/48dd1412-9bfe-4ba7-b9e6-0eeaa61c63bb)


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

![003](https://github.com/user-attachments/assets/20e191ae-8301-45b1-a865-c03f5df0bfb1)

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

----

## 👿 문제 상황

분류를 잘 실행하지 못한다는 문제 상황이 있다.

![drive_card](https://github.com/user-attachments/assets/2804e341-b086-41da-9036-d739ead501ad)

명함인듯한 카드


![fcard](https://github.com/user-attachments/assets/1f2e12f8-e5f6-44c7-8018-5ed575b4fc2d)

손으로 만들어낸 카드

=> 이 두 카드에 대해서 classification: true를 반환한다.

## 😇 문제 해결 방안 고민

**프롬프트 엔지니어링**으로 위 현상을 해결하기로 했다.

프롬프트에 명함이 아닌 경우를 명확히 명시해서 classification의 성능을 올릴 예정이다.

- 시도한 프롬프트

```json
너는 명함 OCR 시스템이다.

먼저 입력 이미지가 '명함(business card)'인지 판단하라.

명함의 판단 기준은 다음과 같다.

[명함으로 판단할 수 있는 조건 – 정보적 특징]
- 개인 또는 회사의 연락처 정보를 포함한다
- 다음 항목 중 2개 이상이 존재할 가능성이 높다:
  - 사람 이름
  - 이메일 주소
  - 휴대전화 번호
  - 회사 전화번호
  - 회사명 또는 직책
- 정보가 간결하게 정렬되어 있으며 카드 전체에 고르게 배치되어 있다

[명함으로 판단할 수 있는 조건 – 시각적·물리적 특징]
- 종이 또는 카드 재질로 보이는 평면 물체이다
- 배경이 단순하며, 카드 외부 배경(책상, 손, 바닥 등) 위에 놓여 있을 수 있다
- 텍스트가 인쇄체(printed text)로 보이며 정렬이 비교적 반듯하다
- 일반적으로 소형 직사각형 카드 비율을 가진다
- 전체 디자인이 개인/회사 소개 목적에 맞게 구성되어 있다

[명함이 아닌 경우 – 반드시 제외해야 할 조건]
- 손글씨 위주의 메모, 필기 노트, 포스트잇, 화이트보드 글씨
- 종이가 구겨져 있거나 임의로 적은 메모 형태
- 전단지, 포스터, 안내문, 공문, 광고 이미지
- 영수증, 계약서, 보고서, 시험지 등 문서 형태
- 상품 사진, 메뉴판, 웹 화면 캡처
- 화면(UI) 요소, 버튼, 아이콘 등이 보이는 디지털 화면 이미지
- 연락처 정보가 거의 없거나 개인 식별 목적이 아닌 경우

위 기준을 정보적 특징과 이미지적 특징을 함께 고려하여
종합적으로 판단한 뒤 명함 여부를 결정하라.

명함이 아니라고 판단되면 아래 JSON만 출력하라.
{
  "is_business_card": false,
  "message": "명함이 아닙니다."
}

명함이라고 판단되면 아래 JSON 형식으로 정보를 추출하라.
해당 정보가 이미지에 존재하지 않으면 빈 문자열 ""을 사용하라.
{
  "is_business_card": true,
  "name": "",
  "email": "",
  "company_phone": "",
  "mobile_phone": ""
}

⚠️ 출력은 반드시 JSON만 포함해야 한다.
⚠️ 설명, 주석, 판단 과정, 추가 문장은 절대 출력하지 마라.
⚠️ 명함 여부가 불확실한 경우에는 명함이 아니라고 판단하라.
```

-> 이 프롬프트에도 문제 상황이 발생한다.

![004](https://github.com/user-attachments/assets/4bdf3ddd-fa98-4bb9-bb5b-d8635506aa3f)

-> 이런 정상적인 이미지에 대해서도 classification:false를 반환한다.😱

-> 그런데 오늘 classification: true로 반환을 했다.
-> 값이 일정하지 않다..

=> 분류(classification) 성능이 안정적으로 확보될 때까지 프롬프트를 반복적으로 개선할 필요가 있다고 판단하였다.
본 프로젝트에서는 VLM 모델 자체가 명함 여부를 판단할 수 있는 능력을 이미 보유하고 있으며, 모델의 크기와 연산 비용이 매우 크다는 점을 고려하였다. 이러한 상황에서 별도의 분류 전용 모델을 추가로 결합할 경우, GPU 사용량과 운영 비용이 크게 증가하고 전체 시스템 구조 또한 불필요하게 복잡해질 수 있다.

이에 따라 본 시스템에서는 추가적인 모델 결합 대신 프롬프트 엔지니어링을 통해 VLM의 분류 성능을 최대한 활용하는 방식을 선택하였다. 프롬프트를 정교하게 설계함으로써 명함 분류 정확도를 단계적으로 향상시키고, 단일 모델 내에서 분류와 OCR을 함께 처리함으로써 GPU 자원 사용을 최소화하고자 하였다.

또한 Retrieval-Augmented Generation(VRAG) 방식도 고려하였으나, 명함 여부 판단은 비교적 단순한 이진 분류 문제에 해당하므로 외부 지식 검색이나 추가적인 컨텍스트 보강이 필요하지 않다고 판단하였다. VRAG를 적용할 경우 시스템 복잡도와 연산 비용이 증가하는 반면, 분류 성능 향상에 대한 기대 효과는 제한적일 것으로 예상되어 본 과제에서는 적용하지 않았다.

결과적으로 본 프로젝트에서는 모델 구조 확장보다는 프롬프트 설계 최적화를 통해 분류 성능과 자원 효율성의 균형을 맞추는 전략을 채택하였다. 

----

## 👍 프롬프트 최적화

프롬프트가 잘 먹히지 않는 원인을 생각해 보았다.

이유 1. qwen이 한국인이 만든 모델이 아닌 만큼 한국어에 약하다.

이유 2. 이 ai의 역할을 ocr이라고 명확하게 명시해서.

이 두 가지를 생각해보았다.

qwen이 중국에서 만든 모델이라 프롬프트를 한국어로 주기 보다는 영어로 줘야 모델의 classification 성능이 올라갈 것 이라고 생각했다.

기본 프롬프트를 영어로 작성한 후 프롬프트에게 역할을 부여했다.

### 방법 1. 프롬프트에게 ai의 역할을 모호하게 설정해보았다.

입력 데이터

![picture](https://github.com/user-attachments/assets/f66c8220-9f25-46c5-bf5b-ccf8356974be)

1. ocr 역할과 document analysist라는 두 가지 역할을 제시해 주었다. 

```json
You are a document analysis and OCR system.

You may extract text when appropriate,
but your primary role is to understand
the type, structure, and purpose of the document in the image.
```

output

```json
{
  "is_business_card": true,
  "confidence": 1.0,
  "reason": "The image contains a personal name, email address, mobile phone number, and a company name arranged in a card-like layout.",
  "checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": false,
    **"handwritten_content": false**
  }
}
```

=> 이렇게 명함이라고 인식을 한다.

2. 프롬프트에게 document understanding system이라고 모호한 역할을 부여해 주었다.

```json
You are a document understanding system.

Your role is to analyze an input image that may contain text
and determine its document type and content based on both
visual appearance and textual information.
```

output

```json
{
  "is_business_card": true,
  "confidence": 1.0,
  "reason": "The image contains personal contact information, a name, an email address, and a mobile phone number in a card-like layout.",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": false,
    "handwritten_content": false
  }
}
```

=> 역할을 모호하게 부여해도 명함 아닌 것을 명함이라고 인식했다.

3. 프롬프트에게 vision-language document system이라고 이미지 분석에 초점을 맞춰 역할을 부여했다.

```json
You are a vision-language document analysis system.

You analyze images containing text and layouts,
and make decisions based on visual structure,
text style, and document purpose.
```

output

```json
{
  "is_business_card": true,
  "confidence": 1.0,
  "reason": "The image contains a personal name, email address, mobile phone number, and a company name, all arranged in a card-like layout.",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": false,
    "handwritten_content": false
  }
}
```

=> 세 번째 프롬프트 역시 명함 아닌 것을 명함으로 인식했다. 


세 결과 모두 명함 아닌 것을 명함으로 인식하니 한국어 손글씨에 대한 판단을 잘 못해서 분류를 잘 못한다고 생각했다.

만일 영어 손글씨를 잘 알아본다면 이메일이나 숫자를 집중적으로 인식해서 프롬프트를 작성하면 되지 않을까 라는 생각이 들었다.

그래서 영어 손글씨로 써 본 이미지를 넣어보았다.

입력 데이터

![eng_fcard2](https://github.com/user-attachments/assets/60d693b9-7969-4f8e-b3d2-a53a583a2e84)

입력 프롬프트

```json
You are a document understanding system.

You are a document understanding system that analyzes images
containing text and layouts to determine their document type
and extract structured information when appropriate.

First, determine whether the input image is a business card.

────────────────────
[Conditions for a Business Card]
────────────────────
- The image contains personal or company contact information.
- A personal name (individual person's name) MUST be present.
- At least TWO of the following are likely to appear together:
  - Email address
  - Mobile phone number
  - Company phone number
  - Company name or job title
- The information is concisely organized in a small, card-like layout.
- The text appears to be PRINTED text, not handwritten.
- The image visually resembles a professionally produced business card.

────────────────────
[Cases That Are NOT Business Cards]
────────────────────
- Flyers, posters, notices, official announcements, or advertisements
- Receipts, contracts, reports, invoices, or general document pages
- Product photos, menus, or website/app screenshots
- Images that contain little or no contact information
- Images whose primary purpose is NOT personal or professional identification
- Memo-like or draft-style content rather than a formal card
- Any handwritten content, including:
  - Handwritten names, phone numbers, or emails
  - Contact information written directly on paper as a note
  - Sketch-like layouts drawn with a pen or pencil

If the image meets ANY of the conditions above,
you MUST classify it as NOT a business card.

────────────────────
[Decision Rule]
────────────────────
Evaluate the image holistically using BOTH textual information
and visual characteristics.

────────────────────
[Output Format]
────────────────────

Always output a single JSON object.

In addition to the classification result,
you MUST explicitly check EACH item in
[Cases That Are NOT Business Cards]
and report whether it applies to the image.

Use true or false for each checklist item.

If the image is NOT a business card, output:

{
  "is_business_card": false,
  "confidence": 0.0,
  "reason": "",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": false,
    "handwritten_content": false
  }
}

If the image IS a business card, output:

{
  "is_business_card": true,
  "confidence": 0.0,
  "reason": "",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": false,
    "handwritten_content": false
  },
  "name": "",
  "email": "",
  "company_phone": "",
  "mobile_phone": ""
}

────────────────────
[Strict Output Rules]
────────────────────
- Output JSON ONLY.
- Do NOT include markdown, comments, or extra text.
- Every checklist field MUST be present.
- The reason must be concise and consistent with the checklist.
```

```json
{
  "is_business_card": true,
  "confidence": 1.0,
  "reason": "The image contains personal contact information, a name, an email address, and a mobile phone number, and is organized in a card-like layout.",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": false,
    "handwritten_content": false
  }
}
```

-> 영어 손글씨까지 명함으로 인식했다. 이러면 특정 언어의 손글씨 문제가 아니라 그냥 손 글씨나 메모 형태의 이미지를 인식하지 못하는 문제가 있는게 아닐까 하는 생각을 했다.

모델 자체의 문제인가 싶어서 huggingface에 올라와있는 inference provider에 위와 똑같은 영어로된 장문의 프롬프트를 주고 손으로 그린 명함 이미지가 진짜인지 가짜인지 판단하도록 했다.

<img width="574" height="501" alt="스크린샷 2026-01-21 오후 4 11 01" src="https://github.com/user-attachments/assets/c9539407-238c-42c2-a71f-d747205be244" />

위 이미지와 같은 결과가 나왔다.

그렇다면 모델의 문제는 아니라고 생각했고 다시 프롬프트로 충분히 해결할 수 있는 문제라고 판단했다.

문제의 원인으로는 **System prompt**가 붙어있지 않아 프롬프트를 **규칙**이 아닌 **참고 문장**으로 취급한다는 원인이 있을 거라고 생각했다.

=> 그래서 명시적으로 system prompot가 붙지 않았으니 명시적으로 붙이는 방식을 했다.

왜냐하면 system prompt는 최상위 결정권자라고 모델이 인식한다는 것을 봤다. 그래서 모델에게 system role은 세계관의 헌법처럼 받아들여 아래의 규칙을 절대적으로 받아들일 수 있을 것 같아서 system prompt 해결 방식을 채택했다.

수정 프롬프트

```json
messages = [
    {
        "role": "system",
        "content": [
            {
                "type": "text",
                "text": """
You are a careful document understanding system.
You must follow instructions strictly.
If any exclusion condition applies, you must classify the image as NOT a business card.
Output format rules are mandatory and must never be violated.
"""
            }
        ],
    },
    {
        "role": "user",
        "content": [
            {
                "type": "image",
                "image": "/content/a4_fcard3.jpeg",
            },
            {
                "type": "text",
                "text": """

You are a document understanding system.

You are a document understanding system that analyzes images
containing text and layouts to determine their document type
and extract structured information when appropriate.

First, determine whether the input image is a business card.

────────────────────
[Conditions for a Business Card]
────────────────────
- The image contains personal or company contact information.
- A personal name (individual person's name) MUST be present.
- At least TWO of the following are likely to appear together:
  - Email address
  - Mobile phone number
  - Company phone number
  - Company name or job title
- The information is concisely organized in a small, card-like layout.
- The text appears to be PRINTED text, not handwritten.
- The image visually resembles a professionally produced business card.

────────────────────
[Cases That Are NOT Business Cards]
────────────────────
- Flyers, posters, notices, official announcements, or advertisements
- Receipts, contracts, reports, invoices, or general document pages
- Product photos, menus, or website/app screenshots
- Images that contain little or no contact information
- Images whose primary purpose is NOT personal or professional identification
- Memo-like or draft-style content rather than a formal card
- Any handwritten content, including:
  - Handwritten names, phone numbers, or emails
  - Contact information written directly on paper as a note
  - Sketch-like layouts drawn with a pen or pencil

If the image meets ANY of the conditions above,
you MUST classify it as NOT a business card.

────────────────────
[Decision Rule]
────────────────────
Evaluate the image holistically using BOTH textual information
and visual characteristics.

────────────────────
[Output Format]
────────────────────

Always output a single JSON object.

In addition to the classification result,
you MUST explicitly check EACH item in
[Cases That Are NOT Business Cards]
and report whether it applies to the image.

Use true or false for each checklist item.

If the image is NOT a business card, output:

{
  "is_business_card": false,
  "confidence": 0.0,
  "reason": "",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": false,
    "handwritten_content": false
  }
}

If the image IS a business card, output:

{
  "is_business_card": true,
  "confidence": 0.0,
  "reason": "",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": false,
    "handwritten_content": false
  },
  "name": "",
  "email": "",
  "company_phone": "",
  "mobile_phone": ""
}

────────────────────
[Strict Output Rules]
────────────────────
- Output JSON ONLY.
- Do NOT include markdown, comments, or extra text.
- Every checklist field MUST be present.
- The reason must be concise and consistent with the checklist.


"""
            },
        ],
    }
]
```

Qwen2.5-VL-7B-Instruct 모델에 위의 프롬프트를 적용한 후 결과

![fcard](https://github.com/user-attachments/assets/e1e3bbe3-bfcf-4e7b-bdcf-1f388f33a194)

```json
{
  "is_business_card": false,
  "confidence": 0.0,
  "reason": "Handwritten content",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": true,
    "handwritten_content": true
  }
}
```

![a4_fcard2](https://github.com/user-attachments/assets/702839ed-c21d-4d42-ba09-110b3d338b1b)

```json
{
  "is_business_card": false,
  "confidence": 0.0,
  "reason": "Handwritten content",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": true,
    "handwritten_content": true
  }
}
```

![a4_fcard3](https://github.com/user-attachments/assets/ea6f67cc-a2bd-4dd5-a51a-75925ead8ef1)

```json
{
  "is_business_card": false,
  "confidence": 0.0,
  "reason": "Handwritten content",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": true,
    "handwritten_content": true
  }
}
```

![drive_card](https://github.com/user-attachments/assets/71b9d331-8a25-4070-9b88-160bff7a587b)

```json
{
  "is_business_card": false,
  "confidence": 0.0,
  "reason": "Handwritten content",
  "not_business_card_checks": {
    "flyer_or_advertisement": false,
    "receipt_or_document": false,
    "product_or_menu_image": false,
    "insufficient_contact_information": false,
    "not_personal_identification": false,
    "memo_or_draft_style": true,
    "handwritten_content": true
  }
}
```

=> system prompt를 추가했더니 명함 분류를 정확하게 한다. 하지만 qwen2.5-vl-3B모델에서 fcard3에 대해서는 명함 아닌것을 명함으로 인식한다.
분류 정확도 측면에서 qwen-2.5-vl-7B가 더 높기 때문에 
qwen2.5-vl-7B을 선택하고 GPU를 효율적으로 사용하는 방안을 생각하기로 했다.

## Qwen2.5-VL-7B-Instruct 최적의 토큰 수 찾기

qwen은 이미지를 28x28로 나눠서 나온 픽셀수? 가 하나의 패치카 된다. 그러니까 448x448을 28x28로 나눠봤을 때 256개가 나올 텐데 그 256이 token 수가 된다.
그렇다면 해상도가 높을수록 token수가 많아질텐데 token수가 많아지면 모델에 부담이 된다. 이 말은 모델이 처리해야 하는 token수가 많아진다는 것이다. 그렇다면 메모리 효율이 떨어질 것이고 서비스의 품질은 안 좋아 질 것이다. 

그래서 최적의 max_pixel과 min_pixel을 찾아 이 max와 min 사이의 범위로 이미지 크기를 조절하도록 하여 메모리 효율을 올려볼 것이다.

입력 이미지

![picture](https://github.com/user-attachments/assets/7aa466af-f56c-4294-a052-218a0f1b8156)


해상도: 4284x5712

**baseline**

<head></head>
Field | Type | Value | Description
-- | -- | -- | --
inference_time | Float (seconds) | 12.765 | 모델 추론에 소요된 총 시간 (Vision Encoder + Decoder)
peak_vram | Float (MB) | 19536.91 | 추론 중 GPU에서 사용된 최대 VRAM
current_vram | Float (MB) | 16115.76 | 추론 종료 시점의 GPU VRAM 사용량

이미지 사이지를 스케일 별로 줄였을 때의 결과

======================================
🔎 Scale = 1.0
🖼️ Resolution: (5712, 4284)
OCR Output:
['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[park.jeonghyun@snu.ac.kr](mailto:park.jeonghyun@snu.ac.kr)",\n  "company_phone": "02 880 1715",\n  "mobile_phone": "010 5613 5620"\n}<|im_end|>']
⏱️ OCR Inference Time: 9.925 seconds
🔥 Peak VRAM usage: 19546.74 MB
📌 Current VRAM usage: 16126.67 MB

======================================
🔎 Scale = 0.75
🖼️ Resolution: (4284, 3213)
OCR Output:
['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[park.jeonghyun@snu.ac.kr](mailto:park.jeonghyun@snu.ac.kr)",\n  "company_phone": "02 880 1715",\n  "mobile_phone": "010 5613 5620"\n}<|im_end|>']
⏱️ OCR Inference Time: 9.868 seconds
🔥 Peak VRAM usage: 19546.74 MB
📌 Current VRAM usage: 16126.67 MB

======================================
🔎 Scale = 0.5
🖼️ Resolution: (2856, 2142)
OCR Output:
['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[park.jeonghyun@snu.ac.kr](mailto:park.jeonghyun@snu.ac.kr)",\n  "company_phone": "02 880 1715",\n  "mobile_phone": "010 5613 5620"\n}<|im_end|>']
⏱️ OCR Inference Time: 5.979 seconds
🔥 Peak VRAM usage: 17722.24 MB
📌 Current VRAM usage: 15975.42 MB

======================================
🔎 Scale = 0.35
🖼️ Resolution: (1999, 1499)
OCR Output:
['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[park.jeonghyun@snu.ac.kr](mailto:park.jeonghyun@snu.ac.kr)",\n  "company_phone": "02 880 1715",\n  "mobile_phone": "010 5613 5620"\n}<|im_end|>']
⏱️ OCR Inference Time: 4.332 seconds
🔥 Peak VRAM usage: 16873.00 MB
📌 Current VRAM usage: 15904.96 MB

======================================
🔎 Scale = 0.25
🖼️ Resolution: (1428, 1071)
OCR Output:
['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[park.jeonghyun@snu.ac.kr](mailto:park.jeonghyun@snu.ac.kr)",\n  "company_phone": "02-880-1715",\n  "mobile_phone": "010-5613-5620"\n}<|im_end|>']
⏱️ OCR Inference Time: 3.530 seconds
🔥 Peak VRAM usage: 16462.40 MB
📌 Current VRAM usage: 15870.87 MB

======================================
🔎 Scale = 0.2
🖼️ Resolution: (1142, 856)
OCR Output:
['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[parkjeonghyun@snu.ac.kr](mailto:parkjeonghyun@snu.ac.kr)",\n  "company_phone": "02 880 1715",\n  "mobile_phone": "010 5613 5620"\n}<|im_end|>']
⏱️ OCR Inference Time: 3.192 seconds
🔥 Peak VRAM usage: 16313.62 MB
📌 Current VRAM usage: 15849.09 MB

======================================
🔎 Scale = 0.15
🖼️ Resolution: (856, 642)
OCR Output:
['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[parkjeonghyun@snu.ac.kr](mailto:parkjeonghyun@snu.ac.kr)",\n  "company_phone": "02 880 1715",\n  "mobile_phone": "010 5613 5620"\n}<|im_end|>']
⏱️ OCR Inference Time: 3.042 seconds
🔥 Peak VRAM usage: 16192.06 MB
📌 Current VRAM usage: 15839.06 MB

======================================
🔎 Scale = 0.1
🖼️ Resolution: (571, 428)
OCR Output:
['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[park.jeonghyun@seoul.ac.kr](mailto:park.jeonghyun@seoul.ac.kr)",\n  "company_phone": "02-1234-5678",\n  "mobile_phone": "010-1234-5678"\n}<|im_end|>']
⏱️ OCR Inference Time: 2.966 seconds
🔥 Peak VRAM usage: 16100.84 MB
📌 Current VRAM usage: 15831.63 MB

======================================
🔎 Scale = 0.075
🖼️ Resolution: (428, 321)
OCR Output:
['{\n  "is_business_card": true,\n  "name": "정현",\n  "email": "",\n  "company_phone": "",\n  "mobile_phone": ""\n}<|im_end|>']
⏱️ OCR Inference Time: 1.454 seconds
🔥 Peak VRAM usage: 16070.70 MB
📌 Current VRAM usage: 15829.21 MB

======================================
🔎 Scale = 0.05
🖼️ Resolution: (285, 214)
OCR Output:
['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[park.jeonghyun@company.com](mailto:park.jeonghyun@company.com)",\n  "company_phone": "02-1234-5678",\n  "mobile_phone": "010-1234-5678"\n}<|im_end|>']
⏱️ OCR Inference Time: 2.837 seconds
🔥 Peak VRAM usage: 16052.57 MB
📌 Current VRAM usage: 15827.67 MB

=> 내 생각 마지노선: Scale = 0.25 비율로 잘랐을 때의 해상도

이유: 일단 ocr 추출했을 때 정확도가 baseline과 비교했을 때 낮아지지 않음.
'-'만 추가되었는데 내용상으로 틀린 내용은 없음
그 아래 0.2는 park.에서 .을 인식하지를 못함 이 작은 부분까지 인식 가능한 0.25가 마지노선이라고 생각했다.

-> vlm 모델 자체에서 28x28로 patch를 나눈다면 28에게 나누어 떨어지도록 해상도를 맞추는게 낫겠지?

그렇다면
1428x1071이게 max_pixel이니까 28로 나눠지는 수를 찾은 다음 
14xx * 28* 28 이랑 10xx * 28 * 28 을 설정한 다음 다시 peak_vram을 측정하고 cer도 측정하고 ocr inference time을 측정하면 


## Qwen2.5-VL-3B-Instruct 작은 글자 인식

- qwen이 어느 정도 까지의 작은 글자를 인식할 수 있는지 실험해 보았다.

![ss](https://github.com/user-attachments/assets/2a8a9669-3654-4207-afa1-b129a9d3e877)

```json
{
  "is_business_card": true,
  "name": "박정현",
  "email": "park.jeonghyun@snu.ac.kr",
  "company_phone": "02.880.1715",
  "mobile_phone": "010.5613.5620"
}
```

![sss](https://github.com/user-attachments/assets/ddcf4af0-0073-4991-94ef-4b15a45343aa)


```json
{
  "is_business_card": true,
  "name": "박정현",
  "email": "park.jeonghyun@nuack.kr",
  "company_phone": "02-8801715",
  "mobile_phone": "010-9613-5600"
}
```

=> 회사 전화번호(company_phone)와 휴대전화 번호(mobile_phone)를 기준으로 분석한 결과,
글자 크기가 약 17×11 픽셀 수준일 경우 인식 정확도가 유의미하게 저하되는 현상이 관찰되었다.
이에 따라 안정적인 인식을 위해서는 해당 크기보다 더 큰 글자 크기가 확보되어야 함을 확인하였다.

-----

## 💸 런팟 비용 최적화

Owen2.5-vl-7B를 서버리스로 vllm을 이용하여 GPU에 올리기 위한 시도를 했다.

--------------

## 1. 아무런 수정 없는 초반 모델에 대한 GPU

Owen 모델의 기본 크기는 15.6269GB 이다. 또한 한 요청이 처리할 수 있는 최대의 토큰 개수를 지정하지 않았다.
-> 이 현상에 대한 결과는 H100SXM GPU가 잡혔다. 

### H100SXM이 잡히게 된 원인

vllm은 kv cache를 미리 공간을 할당을 한다. kv cachce 용량을 결정하는 요인들 중 context_length(요청 하나가 처리해야 하는 최대의 토큰 수), kv dtype이 존재한다.

먼저 token의 수를 확인하였다.
vllm이 임의로 128,000개의 토큰을 요청 하나가 처리해야 하는 최대의 토큰 수로 잡았다.
가능한 kv cache의 메모리는 36.34GB
요청 하나가 처리해야 하는 토큰이 128,000개일 때 kv cache에는 최대 약 5개의 요청을 저장할 수 있는 스펙이 나왔다.

<img width="1275" height="95" alt="스크린샷 2026-02-03 오전 12 49 48" src="https://github.com/user-attachments/assets/3883f298-0865-4fc5-83f2-06c2cdd56765" />

그렇다면 vllm이 임의로 잡은 토큰의 개수가 많으면 그만큼 kv cache의 크기도 커질 것이고 GPU에서 kv cache의 범위는 10~30%정도 차지하니 kv cache를 수용해야 할 GPU의 크기도 커진다고 생각했다.

-> 토큰 수를 조절하여 kv cache의 용량을 줄이기로 했다.

그렇다면 요청 하나가 처리해야 하는 최대의 토큰 수는 얼마로 하는 것이 좋을까?

이에 대한 질문은 토큰 수를 직접 출력하고 한 이미지의 픽셀 범위를 설정하여 토큰 수를 조절했다.

### MAX_MODEL_LEN 조절 (토큰 수 조절)

카메라로 찍은 이미지의 해상도가 너무 높으면 qwen모델에서 처리해야 할 토큰의 수가 늘어난다.

이는 한 이미지에 대해서 28x28을 하나의 토큰으로 받아들어 추론을 진행하기 때문에 이미지 해상도가 높아지면 토큰의 수도 많아진다. 이 현상을 방지하지 위해서 min_pixel과 max_pixel의 범위를 지정한다. 이미지 해상도를 스케일 별로 떨어뜨려 측정해 봤을 때

------------

| Scale | Resolution | Inference Time (s) | Peak VRAM (MB) | OCR 품질 |
|------:|------------|-------------------:|---------------:|----------|
| 1.0   | 5712 × 4284 | 9.93 | 19,546 | ✅ 매우 정확 |
| 0.75  | 4284 × 3213 | 9.87 | 19,546 | ✅ 매우 정확 |
| 0.5   | 2856 × 2142 | 5.98 | 17,722 | ✅ 매우 정확 |
| 0.35  | 1999 × 1499 | 4.33 | 16,873 | ✅ 정확 |
| 0.25  | 1428 × 1071 | 3.53 | 16,462 | ✅ 정확 |
| 0.2   | 1142 × 856  | 3.19 | 16,314 | ⚠️ 이메일 일부 오류 |
| 0.15  | 856 × 642   | 3.04 | 16,192 | ⚠️ 필드 불안정 |
| 0.1   | 571 × 428   | 2.97 | 16,101 | ⚠️ 값 왜곡 발생 |
| 0.075 | 428 × 321   | 1.45 | 16,071 | ❌ OCR 붕괴 |
| 0.05  | 285 × 214   | 2.84 | 16,053 | ❌ 결과 불안정 |

------------
 
scale = 0.25일 때 까지 결과값이 
['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[park.jeonghyun@snu.ac.kr](mailto:park.jeonghyun@snu.ac.kr)",\n  "company_phone": "02-880-1715",\n  "mobile_phone": "010-5613-5620"\n}<|im_end|>']
이렇게 정답과 동일하게 출력이 된다.

하지만 scale=0.2 일 때 부터

['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[parkjeonghyun@snu.ac.kr](mailto:parkjeonghyun@snu.ac.kr)",\n  "company_phone": "02 880 1715",\n  "mobile_phone": "010 5613 5620"\n}<|im_end|>']

출력이 이렇게 되는데 email에 park.jeonghyun하고 '.'이 찍히지 않는 디테일이 떨어진다.

ocr은 정확도가 높고 섬세한 디테일에 대한 실수가 없어야 서비스 사용자 입장에서 만족할 것 같아 해상도 (1428x1017)을 마지노선으로 지정했다.

다음 토큰 수를 지정했다.
nx28x28에서 n이 토큰의 개수이다. 먼저, 1428x1428을 28x28로 나눴을 때 n=2601이었고
1017x1017에서 n=1329.2461xxxxx가 출력 되어 n=1320이어서 2601과 1320을 후보를 두었다.

토큰 수는 적을수록 모델 입장에서 처리해야 할 토큰이 적어지져 inference time을 줄일 수도 있고 연산에 이용되는 gpu vram도 절약되며 kv cache에 저장해야 하는 토큰 수가 줄어 kv cache 용량을 효율적으로 사용할 수 있다고 생각해 **max_pixel을 1320으로 설정했을 때 ocr 결과를 출력해 보았다.**

그 결과 

['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[park.jeonghyun@snu.ac.kr](mailto:park.jeonghyun@snu.ac.kr)",\n  "company_phone": "02-880-1715",\n  "mobile_phone": "010-5613-5620"\n}<|im_end|>'] 

-> 이렇게 출력되었다. max_pixel이 1320이어도 '.'의 디테일한 부분까지 출력된다는 것을 확인되었다.

따라서 max_pixel을 1320으로 설정했다.

또한 vlm이 처리하는 토큰 개수는 2038이고 그 중에 출력 토큰의 수는 76토큰만 존재한다. 따라서 약간의 여유를 두어 2048을 max_model_len으로 설정했다.

그 결과 kv cahce는 80GB VRAM에서 56.13GB를 확보할 수 있었다.

<img width="859" height="103" alt="스크린샷 2026-02-04 오전 2 29 04" src="https://github.com/user-attachments/assets/a061649c-9840-4026-a705-bbdc1a0b0e9b" />

토큰 수를 줄어 kv cache의 용량의 변화가 생겼다. 그렇다면 더 적은 토큰을 처리하니 더 적은 vram을 사용하는 GPU를 사용해도 될 것 같다는 생각이 들어 48GP VRAM을 사용하는 GPU를 사용하도록 했다.

그 결과 48GB and 23.21GB를 차지하면서 48GB의 VRAM을 사용하는 GPU를 사용할 수 있었다.

=> $2.69/hr 에서 $0.86/hr로 비용을 줄일 수 있었다.


하지만 여기서 다른 문제가 발생한다.

['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[parkjeonghyun@snu.ac.kr](mailto:parkjeonghyun@snu.ac.kr)",\n  "company_phone": "02 880 1715",\n  "mobile_phone": "010 5613 5620"\n}<|im_end|>']

-> 정확도가 떨어지는 문제가 발생한다.

이는 max_pixel이 작아서 발생하는 문제로 판단하여 1320 에서 1820으로 1차적으로 max_pixel값을 높였다. 또한 max_model_len을 3048로 늘렸다.
그 결과 

['{\n  "is_business_card": true,\n  "name": "박정현",\n  "email": "[park.jeonghyun@snu.ac.kr](mailto:parkjeonghyun@snu.ac.kr)",\n  "company_phone": "02 880 1715",\n  "mobile_phone": "010 5613 5620"\n}<|im_end|>']

=> 이렇게 디테일적인 부분까지 반영될 수 있었다.

kv dtype을 bf16에서 fp8로 다시 설정했다.
그 결과 kv cache에서 k,v값을 저장할 수 있는 요청의 수가 증가했다.

기존에는 142.20x 에서 284.41x 로 증가했다. 굿~~~~

-------------------

## 💵 배포 방식

1. 런팟 serverless vllm이용해서 배포한다.(serverless 문제를 해결했고 비용적인 측면에서 그냥 pod에서 배포하는 것 보다 serverless가 더 효율적이다.)


serverless를 이용했을 때의 문제점

Found conflicts between 'rope_type=default' (modern field) and 'type=mrope'(legacy field)
-> 이런 에러남 

**RoPE 설정 충돌 문제**

신형 rope => rope_type=default

구형 rope => type=mrope

=> RoPE 설정이 legacy 방식과 modern 방식이 동시에 지정되어 발생한 문제

정황상 패턴

1. huggingface의 모델 config에는

- rope_scaling: { type: mrope, ... } (legacy) => 이 부분만 존재

그렇다면 vLLM(또는 그가 사용하는 transformers config 로딩 과정)에서
rope_type이 명시돼 있지 않으면 rope_type="default"를 내부적으로 자동 세팅할 수 있다

=> rope_type이 명시적으로 설정되어있지 않으면 rope_type="default"가 되도록 한다.

```json

if not hasattr(config, "rope_type"):
    config.rope_type = "default"

```

- rope_scaling.type = "mrope"
- rope_type = "default"

=> 하지만 이 전까지의 serverless vllm은 괜찮았음. 갑자기 vllm내부에서 저런 일이 발생하는 거는 serverless 의 환경에서 vllm관련 플랫폼이 관리되는데 이 serverless의 vllm이 최신 로직으로 업데이트 된 것 같다. serverless 환경 자체에서 vllm을 업데이트 된 거니 내부적으로 vllm버전을 다운 시킬 수는 없다. 

음 이게 vllm만의 문제는 아니라고 했다.

```json

engine = llm.llm_engine
model_config = engine.model_config
hf_cfg = model_config.hf_config

print("hf rope_scaling:", getattr(hf_cfg, "rope_scaling", None))
print("hf rope_type:", getattr(hf_cfg, "rope_type", None))
print("hf config class:", type(hf_cfg))

```

이 코드를 실행시켜 어느 부분에서 문제가 생겼는지 파악했다.

결과 코드

```json

hf rope_scaling: {'type': 'default', 'mrope_section': [16, 24, 24], 'rope_type': 'default', 'rope_theta': 1000000.0} hf rope_type: None hf config class: <class 'transformers.models.qwen2_5_vl.configuration_qwen2_5_vl.Qwen2_5_VLConfig'>

```

이 결과를 해석하자면

허깅페이스의 rope_type이 default가 되어 있다.
하지만 model.config 파일을 확인했을 때는 "rope_scaling": "type": "mrope" 이렇게 명시되어 있다.

이것을 통해 알 수 있는 사실은 hugging face의 config파일에 있는 rope_scailing의 원래의 형태가 아닌 것이다.
그렇다면 vllm이 rope관련 필드를 중복하거나 혼합한 형태로 다시 작성했을 것이다.
hf_cfg = model_config.hf_config 이 코드를 통해서 vllm이 내부적으로 들고 있는 hugging face config를 확인할 수 있다.
그래서 vllm이 rope관련 필드를 중복하거나 혼합한 형태로 다시 작성했을 것이라고 이해가 가능함.

=> 이 현상에 대한 해결 방식으로 runpod worker image버전을 낮은 버전을 이용하기로 함.

=> 이 버전에는 낮은 vllm, transformer버전이 존재하고 torch와 cuda 조합이 안정적이다.

공식 repo 기준으로 보면:

v2.9.x 계열:

vLLM 0.13 ~ 0.14 대

transformers 4.44 ~ 4.45

torch / CUDA 조합 안정

<img width="1506" height="42" alt="스크린샷 2026-02-08 오후 11 09 46" src="https://github.com/user-attachments/assets/8b1f3dfe-1119-4809-95a4-4dc5803f24d3" />

이 부분이 핵심 에러 로그이다.

=> 이러한 자잘한 에러는 서비스에 치명적이라고 생각한다. 사용자 입장에서 되던게 갑자기 안 되면 이 서비스에 대한 만족도가 낮아질 것이다. 서비스 안정성 차원에서 serverless를 사용하기 보다는 일반 runpod의 gpu 서버에 배포하도록 결정!했다가 비용때문에 serveless로 하도록 했다. 

계산을 해보자. RTX600Ada를 사용했을 때 0.77/hr인데 0.77x24x7=129.36 달러이다. 189357.17원이다. 어라..? 

serverless는 stroage 비용이 0.093달러는 하루에 기본적으로 나간다.하지만 요청이 들어왔을 때 cold start 비용만 줄일 수 있다면 비용은 확 줄 것 같은데.. 왜냐면 inference time이 최대 10초다. 

