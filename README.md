# YUNNG · AI Agent & Backend

음성 설문, 이미지 판독, 점검 기록 검색을 Python 백엔드와 사용자 화면에 연결합니다.

**Python · FastAPI · PostgreSQL · pgvector · Socket.IO · React**

## 더픽트 기업부설연구소 · AI 개발 인턴
2026.09 – 2026.12

인턴으로 참여한 팀 프로젝트에서 담당한 코드를 정리했습니다. 아래 링크에서 구현과 테스트를 볼 수 있습니다.

| 프로젝트 | 맡은 일 | 주요 코드 |
|---|---|---|
| [VR 공포증 노출 훈련](https://github.com/yunji6533/vret-ai-system) | 논문 5편 검토, 단계 판정 설계, 한국어 STT 보정과 질문봇 개발, Unreal 세션 공동 연동 | [단계 판정](https://github.com/yunji6533/vret-ai-system/blob/main/src/vret/domain/progression.py) · [음성 처리](https://github.com/yunji6533/vret-ai-system/blob/main/src/vret/api/voice.py) |
| [철도 시설물 관제](https://github.com/yunji6533/railway-ai-agent) | 교량 부재별 RAG 챗봇, 균열·열화상 브리핑, 관제 서버 연동과 응답 스트리밍 | [질문 해석](https://github.com/yunji6533/railway-ai-agent/blob/main/app/question_parser.py) · [근거 검색](https://github.com/yunji6533/railway-ai-agent/blob/main/app/rag/rag_retriever.py) |
| [VLM 공간 분석](https://github.com/yunji6533/vlm-spatial-analysis) | 공간별 한영 어휘 생성, 누락 사물 재검색, SAM 마스크 기반 중복 판독 검사 | [마스크 비교](https://github.com/yunji6533/vlm-spatial-analysis/blob/main/image_test/attached_parts.py) · [재검색](https://github.com/yunji6533/vlm-spatial-analysis/blob/main/image_test/scene_review.py) |
| [LLM 학습 데이터 생성기](https://github.com/yunji6533/llm-dataset-builder) | 11개 업무 유형의 시나리오 생성, JSONL 학습 데이터 10,304건 구성 및 분할 검증 | [생성기](https://github.com/yunji6533/llm-dataset-builder/blob/main/build_4b_dataset.py) · [검증 테스트](https://github.com/yunji6533/llm-dataset-builder/blob/main/test_build_4b_dataset.py) |

## 팀 프로젝트

| 프로젝트 | 맡은 일 | 주요 코드 |
|---|---|---|
| [Moneta · 웹소설 편집 에이전트](https://github.com/haha9430/novelbright) | 캐릭터 정보를 저장하는 공통 DB와 입력 처리 구현, 원고 설정 오류 검토 에이전트 공동 개발 및 EC2 배포 | [캐릭터 저장소](https://github.com/haha9430/novelbright/tree/525b9a551fd168f18af0d8b55800494ee8d0cf1a/app/common/characters) · [구현 커밋](https://github.com/haha9430/novelbright/commit/525b9a551fd168f18af0d8b55800494ee8d0cf1a) |
| [Mediger · 당뇨 관리 앱](https://github.com/yunji6533/Mediger/tree/yunng/frontend/patient) | 환자용 혈당 기록·시간대별 추이·알림 화면 개발, 팀의 진단 보조 API 연동 | [혈당 기록](https://github.com/yunji6533/Mediger/blob/yunng/frontend/patient/app/page.tsx#L408) · [추이](https://github.com/yunji6533/Mediger/blob/yunng/frontend/patient/app/page.tsx#L486) · [알림](https://github.com/yunji6533/Mediger/blob/yunng/frontend/patient/app/page.tsx#L637) |
