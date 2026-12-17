# YUNNG · AI Agent & Backend

AI 에이전트와 Python 백엔드를 개발하는 홍윤지입니다. 다양한 분야의 팀 프로젝트에서 음성·이미지·문서를 다뤘습니다. 사용자가 어떤 답을 기대했는지부터 살펴보고, 결과가 달라진 지점을 데이터와 코드에서 찾아 개선합니다.

[노션 포트폴리오](https://abundant-herring-c71.notion.site/AI-Agent-RAG-ab9131570dff4de184a2881cc2cf65e3)

**Python · FastAPI · PostgreSQL · pgvector · Socket.IO · React**

## 더픽트 기업부설연구팀 · AI 개발 인턴
2026.09 – 2026.12

팀에서 제가 구현한 모듈을 가상 입력으로 실행할 수 있게 정리했습니다.

| 프로젝트 | 맡은 일 | 주요 코드 |
|---|---|---|
| [철도 시설물 관제](https://github.com/yunji6533/railway-ai-agent) | 균열·열화상 SFT 데이터 2,064행 구성, Gemma 4 E2B LoRA 파인튜닝, 부재별 RAG 챗봇과 관제 서버 연동 | [SFT 검증](https://github.com/yunji6533/railway-ai-agent/blob/main/training/briefing_sft.py) · [검색·응답](https://github.com/yunji6533/railway-ai-agent/blob/main/app/service.py) |
| [VR 공포증 노출 훈련](https://github.com/yunji6533/vret-ai-system) | 논문 5편 검토, 단계 판정 설계, STT 보정·설문 화면·질문봇 구현. Unreal 세션 연동은 팀과 공동 개발 | [단계 판정](https://github.com/yunji6533/vret-ai-system/blob/main/src/vret/domain/progression.py) · [음성 처리](https://github.com/yunji6533/vret-ai-system/blob/main/src/vret/api/voice.py) |
| [VLM 공간 분석](https://github.com/yunji6533/vlm-spatial-analysis) | 공간별 한영 어휘 생성, 누락 사물 재검색, SAM 마스크 기반 중복 판독 검사 | [마스크 비교](https://github.com/yunji6533/vlm-spatial-analysis/blob/main/image_test/attached_parts.py) · [재검색](https://github.com/yunji6533/vlm-spatial-analysis/blob/main/image_test/scene_review.py) |
| [LLM 학습 데이터 생성기](https://github.com/yunji6533/llm-dataset-builder) | 11개 업무 유형의 시나리오 생성, JSONL 학습 데이터 10,304건 구성 및 분할 검증 | [생성기](https://github.com/yunji6533/llm-dataset-builder/blob/main/generation.py) · [검증 테스트](https://github.com/yunji6533/llm-dataset-builder/blob/main/test_build_4b_dataset.py) |

## 팀 프로젝트

| 프로젝트 | 맡은 일 | 주요 코드 |
|---|---|---|
| [Moneta · 웹소설 편집 에이전트](https://github.com/haha9430/novelbright) | 4인 팀에서 Solar가 해석한 인물 편집 명령의 검증·실행과 캐릭터 저장소 구현. 설정 오류 검토 에이전트 공동 개발 및 EC2 배포 | [명령 처리](https://github.com/haha9430/novelbright/blob/525b9a551fd168f18af0d8b55800494ee8d0cf1a/app/service/characters/ingest_character.py#L137) · [구현 커밋](https://github.com/haha9430/novelbright/commit/525b9a551fd168f18af0d8b55800494ee8d0cf1a) |
| [Mediger · 당뇨 관리 앱](https://github.com/yunji6533/Mediger/tree/yunng/frontend/patient) | 환자용 혈당 기록·시간대별 추이·알림 화면 개발. API 연결은 [팀 통합 브랜치](https://github.com/yunji6533/Mediger/blob/frontend_patient_connect/frontend/patient/app/page.tsx#L72)에서 확인 가능 | [혈당 기록](https://github.com/yunji6533/Mediger/blob/yunng/frontend/patient/app/page.tsx#L408) · [추이](https://github.com/yunji6533/Mediger/blob/yunng/frontend/patient/app/page.tsx#L486) · [알림](https://github.com/yunji6533/Mediger/blob/yunng/frontend/patient/app/page.tsx#L637) |

### Moneta에서 인물 설정을 바꾸고 검토하는 과정

“지우의 직업을 기자로 바꿔 줘”라는 요청을 예로 들면, 제가 구현한 [초기 버전](https://github.com/haha9430/novelbright/blob/525b9a551fd168f18af0d8b55800494ee8d0cf1a/app/service/characters/ingest_character.py#L211)은 Solar 응답에서 작업 유형과 대상, 수정할 필드를 분리합니다. [명령 검증과 실행](https://github.com/haha9430/novelbright/blob/525b9a551fd168f18af0d8b55800494ee8d0cf1a/app/service/characters/ingest_character.py#L151) 단계에서 등록·수정·삭제만 허용하고, 수정할 인물을 찾지 못하거나 변경할 필드가 비면 저장을 중단합니다.

- **저장 처리** · [캐릭터 저장소](https://github.com/haha9430/novelbright/blob/525b9a551fd168f18af0d8b55800494ee8d0cf1a/app/common/characters/repo.py)에서 중복 ID를 검사하고 인물 간 관계를 추가·삭제합니다. [저장할 때](https://github.com/haha9430/novelbright/blob/525b9a551fd168f18af0d8b55800494ee8d0cf1a/app/common/characters/storage.py#L22)는 JSON을 임시 파일에 먼저 쓴 뒤 기존 파일을 교체합니다.
- **팀 구현** · [검토 파이프라인](https://github.com/haha9430/novelbright/blob/d0a1a6afe4a55a6b3d4e98c625f3926e31769425/app/service/story_keeper_agent/pipeline.py#L105)이 회차에서 사실을 추출해 인물 설정과 이전 줄거리에 대조합니다. [일관성 검사](https://github.com/haha9430/novelbright/blob/d0a1a6afe4a55a6b3d4e98c625f3926e31769425/app/service/story_keeper_agent/rules/check_consistency.py)에서는 뒤 문장에서 해소된 의문을 걸러내고 같은 문장에 대한 지적을 합칩니다.
