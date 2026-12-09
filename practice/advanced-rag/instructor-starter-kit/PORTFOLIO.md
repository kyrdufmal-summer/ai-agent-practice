# My Safety RAG Portfolio

## Chapter 01 — Basic RAG baseline

- 서비스 목적과 대상 사용자: 현장 작업자·안전관리자가 안전 문서(안전대 사용 지침)를 근거와 함께 빠르게 찾아보는 교육용 산업안전 Q&A 파일럿.
- 전체 아키텍처와 오늘 구현한 빌딩블록:
  - PDF(로컬) → pypdfium2 파싱 → 청킹 → OpenAI 임베딩(1536차원) → Supabase pgvector(개인 스키마) → Top-4 검색 → LangGraph(route → retrieve → specialist) → ChatOpenAI 답변
  - 프론트엔드 React(Vite) / 백엔드 FastAPI / 배포 Vercel(Preview는 MOCK 유지)
  - LangSmith 자동 Trace로 노드별 실행 시간·토큰 확인
- 직접 수정한 기능 및 파일:
  - `src.jsx`: 서비스 제목 개인화("나의 산업안전 AI"), 배경색 변경, 응답 아래 "검색 후보 근거"(출처·페이지) 목록 추가
  - 기존 질문 처리, `live=false` 기본값, 안전 안내 문구, 상태 줄, 원래 JSON 출력은 유지
- 데이터셋 버전 / 모델 / 임베딩 / Top-K:
  - 데이터: 공개 교육용 안전대 PDF 1개(웹용, 3페이지) → 3청크. 공통 문서 20개·개발셋은 미수령(HOLD)
  - 모델: 강사 지정 chat 모델 / 임베딩: text-embedding-3-small(1536) / Top-K: 4 / 경로: legacy `poc_match_chunks`
- 실제 측정한 지표와 한계:
  - LIVE 질의 1건: HTTP 200, mode=LIVE, route=prevention, 근거 후보 반환, 임베딩 1회·LLM 1회
  - LangSmith Trace 1건 확인: route → retrieve(약 4.8s) → prevention(약 3.7s) → LLM(약 1.75K 토큰)
  - 한계: 문서 1개·질문 1건이라 정확도(Hit@K, MRR, 정답률)는 NOT_RUN. 개발셋 수령 후 기준선 확정 필요
- 테스트/빌드 결과:
  - pytest 368 passed
  - MOCK 회귀 M01(regulation, 보류, sources=[]) / M02(prevention, 보류, sources=[]) / M03(빈·공백 질문 422) / M04(LIVE 무승인 403) 모두 통과
  - Fixture 평가 5/5, unittest 7/7 (API 호출 0회)
  - `npm run build` 성공
- Preview URL (공개 가능할 때): (Preview Ready 확인 후 기입)
- 다음 Chapter에서 개선할 점:
  - 공통 문서·개발셋으로 기준선(Hit@K, 근거 일치, 보류 적절성, 지연, 비용) 측정
  - 근거 목록을 실제 인용(원문 페이지 확인)과 연결
  - 복합 질문(점검 + 보관 등) 분해 처리
