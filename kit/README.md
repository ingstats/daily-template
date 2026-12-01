# 하나캐피탈 팀 데일리 키트 (AX추진TFT) — v0.2.0

교육생이 Claude 데스크톱 앱에 카드 1·2를 차례로 붙여넣으면, Claude가 이 키트의 안내 파일(skills/)을 따라
팀 맞춤 뉴스 사이트(GitHub Pages)와 평일 08:00 카카오톡 '나와의 채팅' 배포까지 만듭니다. AX Daily Report(axdaily.site)를 일반화했습니다.

| 폴더 | 내용 |
|---|---|
| skills/ | 안내 파일 8종 — daily-start(전체 진행), daily-design, daily-github, daily-kakao, daily-market, daily-run, daily-schedule, daily-extend(시연) |
| scripts/ | build.py(발행 검사), kakao.py(카톡 문구), bundle.py(사이트 반영 묶음) |
| apps-script/ | Code.gs(카톡 발송), Site.gs(GitHub 반영), Market.gs(지표 수집) — Apps Script 템플릿 프로젝트와 같은 코드 |
| schema/ | 발행물 규격 v2 |

- 템플릿 저장소: https://github.com/ingstats/daily-template
  교육생 사이트는 이 템플릿으로 만들고, 매일 아침 예약 작업은 교육생 사이트 저장소에 복사된 이 키트를 읽습니다.
- Apps Script 템플릿 프로젝트 「팀 데일리 발송기 템플릿」: https://script.google.com/home/projects/1Hcc2MEaSurKAO7meQQ1wMAIyVKgvRZpU5Sr7sYBpFoXoMdou_mSvWIfO/edit
- 교육 자료(카드 1·2, 교육 가이드): AXile Crew 게시판 https://my-own-data.com/hana_axile/board/5
- 키트를 고치면 이 저장소와 게시판 교육 자료를 같은 버전으로 맞춥니다. 이미 만든 교육생 저장소에는 자동으로 반영되지 않습니다.

평일 흐름: 06:20 Apps Script 지표 수집·커밋 → 07:10 Claude 예약 작업(작성·검사·Gmail 초안) → 즉시 Apps Script 사이트 반영 → 08:00 Apps Script 카톡 발송 → 08:05 Claude 결과 확인.
