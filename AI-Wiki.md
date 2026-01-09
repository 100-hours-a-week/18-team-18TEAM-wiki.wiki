# CARO AI-WIKI

- [**Repo**](https://github.com/100-hours-a-week/18-team-18TEAM-ai)

---
## 1. API 설계
[명함 생성](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAPI%5D%EB%AA%85%ED%95%A8%EC%83%9D%EC%84%B1)  
[6각 차트 리뷰](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAPI%5D6%EA%B0%81-%EC%B0%A8%ED%8A%B8-%EB%A6%AC%EB%B7%B0)  
[OCR 명함 스캔](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAPI%5D-OCR-%EB%AA%85%ED%95%A8-%EC%8A%A4%EC%BA%94)  
[자연어 검색](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAPI%5D-%EC%9E%90%EC%97%B0%EC%96%B4-%EA%B2%80%EC%83%89)  

## 2. 모델 추론 성능 최적화

## 3. 서비스 아키텍처 모듈화(임시)
```mermaid
flowchart LR

FE["프론트엔드"]

subgraph S["Spring Backend"]
  APIGW["API Gateway"]
  CARD["명함 서비스"]
  USER["사용자 서비스"]
  REVIEW["리뷰 서비스"]
  SEARCHAPI["검색 API"]
  SSE["SSE Push"]
  RDB[("RDB")]
end

subgraph A["FastAPI Orchestrator"]
  ORCH["AI Orchestrator"]
  JOBDB[("AI Job DB")]
  Q[["Queue"]]
  REDIS[("Redis Cache")]
end

S3[("S3 Storage")]
VDB[("Vector DB")]

subgraph R["RunPod Model Serving"]
  LLM["LLM (vLLM)"]
  DIFF["Diffusion"]
  VLM["VLM OCR"]
  EMB["Embedding"]
end

FE -->|요청| APIGW

APIGW -->|명함 API| CARD
APIGW -->|검색 API| SEARCHAPI
APIGW -->|상태 스트림| SSE

CARD -->|메타 저장| RDB
USER -->|조회 저장| RDB
REVIEW -->|조회 저장| RDB

FE -->|이미지 업로드| S3
CARD -->|이미지 URL 저장| RDB

APIGW -->|AI 요청| ORCH

ORCH -->|작업 생성| JOBDB
ORCH -->|큐 적재| Q
Q -->|큐 처리| ORCH
ORCH -->|캐시 저장| REDIS

ORCH -->|간단소개| LLM
ORCH -->|명함 생성| DIFF
ORCH -->|명함 OCR| VLM
ORCH -->|임베딩| EMB

ORCH -->|벡터 저장 조회| VDB
SEARCHAPI -->|벡터 검색| VDB

APIGW -->|결과 조회| ORCH
ORCH -->|상태 결과| APIGW
SSE -->|진행 알림| FE

ORCH -->|결과 업로드| S3
ORCH -->|명함 반영| CARD
ORCH -->|분석 저장| RDB