---
name: AI 칸반보드<br />
about: AI 모델 기반 기능 설계 및 구현 작업 정리<br />
title: '[AI] OCR, 자연어 검색, 모델 API 설계'<br />
labels: ai, backend, model-api<br />
---

## [AI] 작업 개요
- 모델/기능: 
  -ocr 모델: easyOCR
  -embedding 모델: SentenceTransformers – all-MiniLM-L6-v2
  -vectorDB: FAISS

## Done 기준
- [ ] api 설계
- [ ] 모델 최적화

## 체크리스트
- [ ] api endpoint 목록, 기능 설정
- [ ] api 입력,출력 명세서
- [ ] api 역할, 연동 관계
- [ ] api 호출 예시, 응답
- [ ] 모델 추론 성능 최적화

## Done 기준
- [ ] OCR 모델 추론 API 엔드포인트 정의 (`POST /api/v1/ocr/predict`)
- [ ] 검색 API 엔드포인트 정의 (`POST /api/v1/search`)
- [ ] 입력/출력 JSON 스키마 명세 완료
- [ ] OCR 추론 지연시간 측정 로직 구현
- [ ] 잘못된 입력(이미지 없음, 포맷 오류)에 대한 오류 처리 설계
- [ ] 요청량 증가 시 비동기 처리 구조 검토
- [ ] 모델 추론 성능 지표
- [ ] 성능 병목 요소 원인 분석
- [ ] 최적화 기법 계획
- [ ] 최적화 적용 후 성능 지표

---

## 비고
- OCR 모델은 사진 기반 입력에서 Tesseract 대비 안정적인 결과를 보여 easyOCR로 확정
- 검색 기능은 LLM 생성 없이 임베딩 + 벡터 유사도 방식으로 구현하여 비용 및 지연시간 최소화
- 현재 트래픽 규모에서는 FAISS 로컬 사용이 적절하다고 판단(그런데 부하가 수백만이 들어온다면 FAISS 사용은 부적절)
- 현재 chromaDB랑 고민중 => FAISS는 처음부터 끝까지 설계 가능하고 자유도가 높지만, chromaDB는 이 자체에서 제공해주는 기능이 있음. FAISS의 경우 개발자가 설계를 잘 한다면 효율적이겠지만 설계를 잘 못하면 chromaDB보다 못할 수 있음.
