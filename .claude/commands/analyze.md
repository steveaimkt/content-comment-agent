콘텐츠 댓글 분석기를 시작합니다. (/analyze)

아래 문서들을 순서대로 읽고 실행하세요:
1. `CLAUDE.md` — 전체 아키텍처 + 스텝별 체크리스트
2. `.claude/skills/comment-analyzer/SKILL.md` — 실행 절차 + YouTube API 코드

## 실행 순서

### Phase 0: 파라미터 수집

사용자에게 질문:
```
안녕하세요! 콘텐츠 댓글 분석기입니다.
🔍 Agent 1 (리뷰 분석) → 🎯 Agent 2 (전략 수립) 순서로 진행합니다.

📋 분석 설정:
1. 📡 연동 채널: YouTube / Instagram / 둘 다?
2. 🔗 분석 범위: 전체 채널 / 특정 영상(게시물)? (URL 입력)
3. 🎨 브랜드 톤: (예: 친근한 전문가 해요체)
```

기본값: 전체 채널 분석, 친근한 전문가 톤
출력 폴더: `output/{YYYYMMDD}_{주제}/` 자동 생성

### 🔍 Agent 1: 리뷰 분석 전문

**Step 1: 댓글 수집**
- 선택한 채널에 따라 YouTube Data API v3 또는 Instagram Graph API 호출
- SKILL.md의 Python 코드 사용
- API KEY: 환경 변수 `YOUTUBE_API_KEY` 사용
- 결과 → `comments_raw.json` 저장
- ⏸ 수집 결과 보고 → OK 대기

**Step 2: 감성 분류**
- comments_raw.json의 원댓글을 5카테고리 분류 (POSITIVE/NEGATIVE/QUESTION/SUGGESTION/NEUTRAL)
- 분류 프롬프트: `03_분류_분석_엔진.md` 참조
- Agent 페르소나: `08_에이전트_프롬프트.md` > Agent 1 참조
- 키워드 추출 + 감성 점수 + 긴급 대응 목록 + 문제 유형 클러스터링
- 결과 → `analysis_report.md` 저장
- ⏸ 분류 결과 보고 → OK 대기

**Step 3: 브랜드 톤 응답 초안**
- 응답 생성: `04_브랜드_응답_생성.md` 참조
- 우선순위: NEGATIVE → QUESTION → SUGGESTION → POSITIVE
- 결과 → `responses_draft.md` 저장 (⚠️ 검토 후 게시 경고)
- ⏸ 응답 초안 보고 → OK 대기

**Step 4: 응답 검토 → 댓글 직접 게시 (선택)**
- responses_draft.md 댓글별 표시 → 사용자 선택: [게시] / [수정] / [스킵]
- 게시: YouTube API `comments.insert()` 또는 Instagram Graph API
- 결과 → `reply_log.json` 저장
- ⚠️ 자동 게시 금지. 반드시 사용자 확인 후.
- ⏸ Agent 1 완료 보고 → OK → Agent 2 시작

### 🎯 Agent 2: 전략 수립 전문

**Step 5~6: 인사이트 + 채널 전략**
- 전략 프레임워크: `05_피드백_루프.md` 참조
- Agent 페르소나: `08_에이전트_프롬프트.md` > Agent 2 참조
- 인사이트 도출 → 콘텐츠 주제 5개 → 톤 조정 → KPI → 액션 아이템
- 결과 → `channel_strategy.md` 저장
- ⏸ 전략 보고 → OK 대기

**Step 7: 결과 대시보드**
- 대시보드 사양: `07_대시보드_웹앱.md` 참조
- 7탭: 📊요약 🎬영상별 👥시청자 🎯전략 ✅액션 📈KPI 🔧개선
- 다크 모드 단일 HTML (CSS/JS 임베딩)
- 🔧개선 탭: 문제 유형별 아코디언 (실제 댓글 + 개선안)
- 결과 → `dashboard.html` 저장 → `open` 명령으로 브라우저 열기

## 규칙
- 각 Step 완료 후 결과 요약 보고 → 사용자 "OK" 후 다음 진행
- Agent 전환 시 중간 검토 게이트
- 에러 시 `09_에러처리_엣지케이스.md` 참조

## 디스코드/슬랙 연동

분석 결과를 디스코드나 슬랙 채널로 전송하려면 `/channel-analyze`를 사용하세요.
- 디스코드/슬랙에서 "분석해줘" + YouTube URL 메시지 → 자동 트리거
- CLI에서 `/channel-analyze` 직접 호출 → 전송할 채널 선택
- 상세: `.claude/skills/channel-analyze/SKILL.md`
