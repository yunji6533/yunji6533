# YUNNG · AI & Backend Developer

사진에서 사물이 빠지고, 대화 중에 조회 범위가 바뀌고, 음성 설문에 엉뚱한 점수가 들어가는 문제를 다뤘습니다. **모델이 받은 입력과 최종 결과 사이에서 어느 단계가 틀렸는지** 추적하고, 같은 문제를 다시 확인할 수 있는 테스트를 만듭니다.

**Python · FastAPI · PostgreSQL · pgvector · Socket.IO · TypeScript**

## 대표 프로젝트

각 저장소에서 담당 업무, 설계 이유, 실행 결과와 테스트를 볼 수 있습니다. 공개 코드는 합성 데이터로 독립적으로 재구성했습니다. Python 표준 라이브러리만으로 실행할 수 있습니다.

| 프로젝트 | 제가 맡은 일 | 예제에서 확인하기 |
|---|---|---|
| [01　공간 분석](https://github.com/yunji6533/scene-review-demo) | 한영 어휘 생성, 누락 사물 재검색, VLM 판독 검증 | [같은 컵을 두 번 세지 않고 조명 찾기](https://github.com/yunji6533/scene-review-demo/blob/main/replay.py) |
| [02　철도 관제](https://github.com/yunji6533/rail-briefing-demo) | 브리핑 카드와 관측 이력·지침 검색, 후속 질문 처리 | [“그중 균열만”에서 기간과 출처 유지하기](https://github.com/yunji6533/rail-briefing-demo/blob/main/dialogue.py) |
| [03　학습 데이터 생성](https://github.com/yunji6533/agent-dataset-demo) | 근거 유무에 따른 대화 생성과 데이터 분할 검증 | [평가 세트에 섞인 질문 검출하기](https://github.com/yunji6533/agent-dataset-demo/blob/main/audit.py) |
| [04　음성 설문](https://github.com/yunji6533/stt-survey-demo) | STT 응답과 문항 연결, 점수 검증, 재질문과 복구 | [맞장구·정정 발화·재전송 처리하기](https://github.com/yunji6533/stt-survey-demo/blob/main/session.py) |

## 한 장의 사진을 끝까지 추적하기

[![컵의 중복 박스를 합치고 빠진 조명을 다시 찾는 합성 장면](https://raw.githubusercontent.com/yunji6533/scene-review-demo/main/scene.svg)](https://github.com/yunji6533/scene-review-demo)

주방 사진에서 후드가 빠졌을 때 어휘 목록에는 이미 후드가 있었습니다. 검출기가 영역을 찾지 못한 경우와 판독 이후 부품으로 분류돼 제외된 경우를 나눠 살펴봤습니다. 팀의 검출 서버와 SAM 마스크를 활용해 검색 후보를 좁히고 판독 결과를 비교했습니다.

원 프로젝트에서 사진 8장의 **분당 최종 판독량은 37.3건에서 45.3건으로 늘었고, 장당 평균 시간은 19.7초에서 21.7초로 늘었습니다.** 추가 검색의 비용과 판독량을 함께 비교했습니다. 전체 정답 박스가 없어 정확도에 대한 판단은 보류했습니다. [실험 조건과 한계 읽기 →](https://github.com/yunji6533/scene-review-demo#실제-프로젝트에서-확인한-것)

## 다른 작업

[Mediger · 환자용 웹 화면](https://github.com/yunji6533/Mediger/tree/yunng/frontend/patient)에서 혈당 기록 입력, 시간대별 그래프, 알림 화면을 구현했습니다. [작업 이력](https://github.com/yunji6533/Mediger/commits/yunng/frontend/patient/app/page.tsx)에서 담당 코드를 확인할 수 있습니다.

강원대학교 컴퓨터공학 전공 · KNU 언리얼엔진 부트캠프 · Upstage 생성형 AI 부트캠프 · AWS AI 부트캠프
