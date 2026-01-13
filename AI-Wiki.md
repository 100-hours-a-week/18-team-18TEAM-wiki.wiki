# CARO AI-WIKI

- [**Repo**](https://github.com/100-hours-a-week/18-team-18TEAM-ai)

---
## 1. API 설계
[명함 생성](./wiki/%5BAPI%5D%EB%AA%85%ED%95%A8%EC%83%9D%EC%84%B1)  
[6각 차트 리뷰](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAPI%5D6%EA%B0%81-%EC%B0%A8%ED%8A%B8-%EB%A6%AC%EB%B7%B0)  
[OCR 명함 스캔](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAPI%5D-OCR-%EB%AA%85%ED%95%A8-%EC%8A%A4%EC%BA%94)  
[자연어 검색](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAPI%5D-%EC%9E%90%EC%97%B0%EC%96%B4-%EA%B2%80%EC%83%89)  

## 2. 모델 추론 성능 최적화
[LLM](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/LLM)
[VLM]()

## 3. 서비스 아키텍처 모듈화(임시)
[각 모듈의 책임과 기능에 대한 설명](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAI%5D-%EA%B0%81-%EB%AA%A8%EB%93%88%EC%9D%98-%EC%B1%85%EC%9E%84%EA%B3%BC-%EA%B8%B0%EB%8A%A5%EC%97%90-%EB%8C%80%ED%95%9C-%EC%84%A4%EB%AA%85)  
[모듈화로 기대되는 효과와 장점 & 팀의 서비스 시나리오에 부합한 근거](https://github.com/100-hours-a-week/18-team-18TEAM-wiki/wiki/%5BAI%5D-%EB%AA%A8%EB%93%88%ED%99%94%EB%A1%9C-%EA%B8%B0%EB%8C%80%EB%90%98%EB%8A%94-%ED%9A%A8%EA%B3%BC%EC%99%80-%EC%9E%A5%EC%A0%90-%EA%B7%B8%EB%A6%AC%EA%B3%A0-%ED%8C%80%EC%9D%98-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4%EC%97%90-%EC%99%9C-%EB%B6%80%ED%95%A9%ED%95%9C-%EA%B7%BC%EA%B1%B0)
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
  LLM["LLM vLLM"]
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

%% 1) 명함 생성: Diffusion + LLM
ORCH -->|명함 생성 배경| DIFF
ORCH -->|명함 생성 렌더링 텍스트| LLM
ORCH -->|소개 문구 생성| LLM
ORCH -->|결과 업로드| S3
ORCH -->|명함 반영| CARD

%% 2) 명함 인식 OCR: VLM
ORCH -->|명함 OCR| VLM
ORCH -->|OCR 반영| CARD

%% 3) 6각차트 분석: GitHub 수집 + 계산 + LLM 해석
ORCH -->|깃 수집| GHC
GHC -->|API 호출| GIT
GHC -->|원천 데이터| ORCH
ORCH -->|점수 계산| CALC
CALC -->|scores evidence| ORCH
ORCH -->|리뷰 사용| REVIEW
ORCH -->|사용자 사용| USER
ORCH -->|프롬프트 구성| HEXPROMPT
HEXPROMPT -->|해석 생성| LLM
ORCH -->|분석 저장| RDB

%% 4) 자연어 검색: Embedding + Vector DB
ORCH -->|임베딩| EMB
ORCH -->|벡터 저장 조회| VDB
SEARCHAPI -->|벡터 검색| VDB

%% 5) 간단 소개: LLM
ORCH -->|간단소개| LLM
ORCH -->|소개 저장| RDB```