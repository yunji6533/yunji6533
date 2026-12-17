# YUNNG · AI Agent & Backend

음성 설문과 철도 관제 챗봇을 개발하며 모델의 답변을 검증하고 실제 서비스에 연결했습니다. [노션 포트폴리오](https://abundant-herring-c71.notion.site/AI-Agent-RAG-ab9131570dff4de184a2881cc2cf65e3)

**Python · FastAPI · PostgreSQL · pgvector · Socket.IO · React**

## 더픽트 기업부설연구소 · AI 개발 인턴
2026.09 – 2026.12

팀에서 제가 구현한 모듈을 가상 입력으로 실행할 수 있게 정리했습니다.

- **음성 설문** · 한국어 24문장의 점수 표현 판정에서 정답 18개 → 24개
- **철도 파인튜닝** · 균열 학습 데이터의 직전 대비 변화량 불일치 396건 → 0건 (버전별 768행 검사)
- **공간 분석** · 사진 10장에서 기준 사물 일치 35/50을 유지하며 장당 평균 46.4초 → 35.9초

| 프로젝트 | 맡은 일 | 주요 코드 |
|---|---|---|
| [VR 공포증 노출 훈련](https://github.com/yunji6533/vret-ai-system) | 논문 5편 검토, 단계 판정 설계, 한국어 STT 보정과 질문봇 개발, Unreal 세션 공동 연동 | [단계 판정](https://github.com/yunji6533/vret-ai-system/blob/main/src/vret/domain/progression.py) · [음성 처리](https://github.com/yunji6533/vret-ai-system/blob/main/src/vret/api/voice.py) |
| [철도 시설물 관제](https://github.com/yunji6533/railway-ai-agent) | 균열·열화상 SFT 데이터 2,064행 구성, Gemma 4 E2B LoRA 파인튜닝, 부재별 RAG 챗봇과 관제 서버 연동 | [SFT 예시](https://github.com/yunji6533/railway-ai-agent/blob/main/training/briefing_sft.py) · [검색·응답](https://github.com/yunji6533/railway-ai-agent/blob/main/app/service.py) |
| [VLM 공간 분석](https://github.com/yunji6533/vlm-spatial-analysis) | 공간별 한영 어휘 생성, 누락 사물 재검색, SAM 마스크 기반 중복 판독 검사 | [마스크 비교](https://github.com/yunji6533/vlm-spatial-analysis/blob/main/image_test/attached_parts.py) · [재검색](https://github.com/yunji6533/vlm-spatial-analysis/blob/main/image_test/scene_review.py) |
| [LLM 학습 데이터 생성기](https://github.com/yunji6533/llm-dataset-builder) | 11개 업무 유형의 시나리오 생성, JSONL 학습 데이터 10,304건 구성 및 분할 검증 | [생성기](https://github.com/yunji6533/llm-dataset-builder/blob/main/generation.py) · [검증 테스트](https://github.com/yunji6533/llm-dataset-builder/blob/main/test_build_4b_dataset.py) |

## 팀 프로젝트

| 프로젝트 | 맡은 일 | 주요 코드 |
|---|---|---|
| [Moneta · 웹소설 편집 에이전트](https://github.com/haha9430/novelbright) | 캐릭터 정보를 저장하는 공통 DB와 입력 처리 구현, 원고 설정 오류 검토 에이전트 공동 개발 및 EC2 배포 | [캐릭터 저장소](https://github.com/haha9430/novelbright/tree/525b9a551fd168f18af0d8b55800494ee8d0cf1a/app/common/characters) · [구현 커밋](https://github.com/haha9430/novelbright/commit/525b9a551fd168f18af0d8b55800494ee8d0cf1a) |
| [Mediger · 당뇨 관리 앱](https://github.com/yunji6533/Mediger/tree/yunng/frontend/patient) | 환자용 혈당 기록·시간대별 추이·알림 화면 개발. API 연결은 [팀 통합 브랜치](https://github.com/yunji6533/Mediger/blob/frontend_patient_connect/frontend/patient/app/page.tsx#L72)에서 확인 가능 | [혈당 기록](https://github.com/yunji6533/Mediger/blob/yunng/frontend/patient/app/page.tsx#L408) · [추이](https://github.com/yunji6533/Mediger/blob/yunng/frontend/patient/app/page.tsx#L486) · [알림](https://github.com/yunji6533/Mediger/blob/yunng/frontend/patient/app/page.tsx#L637) |
