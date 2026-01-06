# ocr
-----------
## 1. 모델 api 설계

사용 ocr 모델: gpt vision
 
ocr 구조: gpt vision - text normalization - llm(with vllm) -> json 형태의 데이터 출력

| API Name | Endpoint | Method | Input | Output |
|--------|----------|--------|-------|--------|
| Vision OCR API | `/vision` | POST | Image | OCR Text |
| Text Normalize API | `/norm` | POST | OCR Text | Normalized Text |
| LLM API | `/text` | POST | Normalized Text | Structured JSON |

## 1-1. POST /vision
### Function
- 이미지 입력을 받아 OCR 수행
- GPT Vision 모델로 이미지 내 텍스트 추출
- OCR 원본 텍스트 결과 반환

## 1-2. POST /norm
### Function
- OCR 결과 텍스트 정규화
- 불필요한 노이즈 제거
- 공백 및 줄바꿈 정리
- 이메일, 전화번호 패턴 추출
- LLM 처리에 적합한 텍스트 생성

## 1-3. POST /text
### Function
- 정제된 텍스트 기반 의미 추출
- vLLM 기반 LLM 추론 수행
- 이름, 이메일, 전화번호 JSON 구조화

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

## 1-2. POST /vector
### Function
- 임베딩 벡터를 입력으로 수신
- Vector DB에 저장된 벡터들과 유사도 비교 수행
- 가장 유사한 문서 또는 데이터 반환

