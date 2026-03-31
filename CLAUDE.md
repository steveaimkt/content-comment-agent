# CLAUDE.md — 콘텐츠 댓글 분석기 에이전트

This file provides guidance to Claude Code (claude.ai/code) when working with this agent.

## Project Overview

YouTube + Instagram 댓글을 MCP 서버로 자동 수집하고, 감성 분류를 수행하며, 브랜드 톤에 맞는 응답 초안을 생성하고, 댓글 인사이트를 기반으로 채널 운영 전략을 도출하는 **2-Agent 시스템**.

**핵심 인터페이스**: Claude Code + YouTube MCP + Instagram MCP
**상위 프로젝트**: 멀티 채널 콘텐츠 에이전트 (멀티 콘텐츠 생성기/)

---

## 2-Agent 아키텍처

```
/analyze (오케스트레이터)
│
├─ Phase 0: 환경 설정 + 채널 선택 + 파라미터 수집
│   └─ 📡 YouTube / Instagram / 둘 다
│
├─ 🔍 Agent 1: 리뷰 분석 전문 에이전트
│   ├─ Step 1: 댓글 수집 (선택 채널)  → comments_raw.json
│   ├─ Step 2: 감성 분류 + 분석       → analysis_report.md
│   ├─ Step 3: 브랜드 응답 초안       → responses_draft.md
│   └─ Step 4: 응답 검토 → 댓글 게시 (선택) → reply_log.json
│
│   ⏸ 사용자 중간 검토 → OK
│
└─ 🎯 Agent 2: 전략 수립 전문 에이전트
    ├─ Step 5: 인사이트 도출       → (심층 분석)
    ├─ Step 6: 채널 운영 전략      → channel_strategy.md
    └─ Step 7: 결과 대시보드       → dashboard.html
```

| 에이전트 | 페르소나 | 핵심 역량 |
|---------|---------|----------|
| 🔍 Agent 1 | 10년 경력 소셜 미디어 데이터 분석가 | 맥락 기반 정밀 분류, 반어법 탐지, 숨은 니즈 포착, 브랜드 톤 매칭 |
| 🎯 Agent 2 | 채널 성장 전략 컨설턴트 | 패턴→인사이트 전환, 시청자 심리 분석, 구체적 액션 플랜, KPI 설계 |

> 실제 시스템 프롬프트: `08_에이전트_프롬프트.md`

---

## 파이프라인 + 스텝별 체크리스트

### Phase 0: 환경 설정 (오케스트레이터)

| # | 작업 | 완료 기준 | 비고 |
|---|------|----------|------|
| 0-1 | YouTube MCP 연결 확인 | `get_video_details` 호출 성공 | 최초 1회 (이후 건너뛰기) |
| 0-2 | Instagram MCP 연결 확인 (선택) | 계정 정보 조회 성공 | Business/Creator 계정 필요 |
| 0-3 | 플랫폼 선택 | YouTube / Instagram / 둘 다 | 사용자 입력 |
| 0-4 | 분석 대상 URL(s) 수집 | 유효한 URL 1개 이상 | video_id / media_id 추출 |
| 0-5 | 브랜드명 + 채널 톤 확인 | 사용자 응답 완료 | brand_voice.json 생성/확인 |
| 0-6 | 프로젝트 폴더 생성 | `output/{date}_{topic}/` 존재 | 자동 생성 |

**에러 시**: `09_에러처리_엣지케이스.md` > 섹션 1 참조

---

### 🔍 Agent 1: Step 1 — 댓글 수집

| # | 작업 | 완료 기준 | 비고 |
|---|------|----------|------|
| 1-1 | YouTube MCP 호출 | `get_video_comments` 응답 수신 | sort_by=relevance, max_results=100 |
| 1-2 | (선택) Instagram MCP 호출 | `get_media_comments` 응답 수신 | |
| 1-3 | (선택) 대댓글 수집 | 답글 3개 이상 댓글의 대댓글 | `get_comment_replies` |
| 1-4 | 데이터 정규화 | 모든 댓글에 id, author, text, likes, published_at | |
| 1-5 | 중복 제거 | comment_id 기준 고유 | |
| 1-6 | `comments_raw.json` 저장 | 파일 존재 + JSON 유효 | |
| 1-7 | 수집 결과 보고 | 총 댓글 수, 대댓글 수, 정렬 방식 | |

**산출물**: `comments_raw.json`
**엣지 케이스**: 댓글 0개 → 원인 안내 + 재분석 권장 / 1~5개 → "⚠️ 소량" 경고 / 1000+ → 대량 배치 전략
**상세**: `02_수집_파이프라인.md`

---

### 🔍 Agent 1: Step 2 — 감성 분류 + 심층 분석

| # | 작업 | 완료 기준 | 비고 |
|---|------|----------|------|
| 2-1 | 배치 분할 | 10개씩 묶기 완료 | 1000+ 시 20개 배치 |
| 2-2 | 배치별 분류 실행 | 모든 배치 JSON 응답 수신 | 5카테고리 + confidence + key_phrase |
| 2-3 | 복합 감정 처리 | primary + secondary 분리 | "좋은데 길어요" → NEG + POS |
| 2-4 | 숨은 니즈(hidden_need) 탐지 | 최소 1개 이상 발견 | 암시적 요구사항 |
| 2-5 | 영향력 점수 계산 | 모든 댓글에 influence_score | likes + (reply_count × 3) |
| 2-6 | 우선순위 태깅 | URGENT / HIGH / MEDIUM / LOW / SKIP | 자동 계산 |
| 2-7 | 키워드 추출 | 전체 Top 10 + 카테고리별 Top 5 | |
| 2-8 | 감성 점수 산출 | POSITIVE% - NEGATIVE% (NPS 스타일) | +30 이상: 매우 양호 |
| 2-9 | 긴급 대응 목록 생성 | URGENT + HIGH 목록 | |
| 2-10 | 시간대별 트렌드 분석 | 게시 직후 / 1~3일 / 1~2주 | |
| 2-11 | 수동 검토 목록 | confidence < 0.5 댓글 별도 나열 | |
| 2-12 | `analysis_report.md` 저장 | 파일 존재 + 모든 섹션 포함 | |
| 2-13 | 미분류 댓글 0개 확인 | 카테고리 비율 합 = 100% | |

**산출물**: `analysis_report.md`
**상세**: `03_분류_분석_엔진.md` (배치 프롬프트 전문 포함)

---

### 🔍 Agent 1: Step 3 — 브랜드 톤 응답 초안

| # | 작업 | 완료 기준 | 비고 |
|---|------|----------|------|
| 3-1 | brand_voice.json 로드 | 파일 읽기 성공 | 없으면 기본값 생성 |
| 3-2 | 우선순위순 응답 대상 선정 | URGENT → HIGH → MEDIUM → LOW | SKIP 제외 |
| 3-3 | 각 댓글 3옵션 생성 | 추천 + 대안 A (캐주얼) + 대안 B (전문적) | |
| 3-4 | 금기어 검증 | donts 리스트 대조 → 0건 | 위반 시 자동 재생성 |
| 3-5 | 톤 일관성 검증 | 채널별 tone 설정 매칭 | |
| 3-6 | 구체성 검증 | 댓글의 구체적 포인트 언급 여부 | |
| 3-7 | 후속 행동 포함 | 다음 콘텐츠 예고 / 링크 안내 | |
| 3-8 | `responses_draft.md` 저장 | 파일 존재 + "⚠️ 검토 후 게시" 경고 | |
| 3-9 | URGENT 100% 커버 확인 | 긴급 댓글 전체 응답 존재 | |

**산출물**: `responses_draft.md`
**상세**: `04_브랜드_응답_생성.md`

---

### 🔍 Agent 1: Step 4 — 응답 검토 + 댓글 게시 (선택)

| # | 작업 | 완료 기준 | 비고 |
|---|------|----------|------|
| 4-1 | responses_draft.md 응답 초안 표시 | 사용자에게 댓글별 응답 보여줌 | |
| 4-2 | 댓글별 사용자 선택 | [게시] / [수정 후 게시] / [스킵] | 자동 게시 금지 |
| 4-3 | 게시 실행 | YouTube API `comments.insert()` 또는 Instagram Graph API | 선택한 채널에 맞춰 |
| 4-4 | 수정 게시 | 사용자 수정 텍스트 → API로 게시 | |
| 4-5 | `reply_log.json` 저장 | 게시/수정/스킵 결과 로그 | |
| 4-6 | 게시 결과 보고 | 게시 N건, 수정 N건, 스킵 N건 | |

**산출물**: `reply_log.json`
**규칙**: ⚠️ 자동 게시 절대 금지. 반드시 사용자가 댓글별로 확인 후 게시.

**⏸ Agent 1 완료 → 사용자 중간 검토 → OK → Agent 2 시작**

---

### 🎯 Agent 2: Step 5 — 인사이트 도출

| # | 작업 | 완료 기준 | 비고 |
|---|------|----------|------|
| 5-1 | Agent 1 산출물 로드 | analysis_report.md + comments_raw.json 읽기 | |
| 5-2 | 콘텐츠 성과 역분석 | 강화 포인트 + 개선 포인트 도출 | "왜 이 반응?" |
| 5-3 | 시청자 세그먼트 도출 | 3~5개 세그먼트 (초보/전문가/의사결정자 등) | |
| 5-4 | 시청자 니즈 맵 | QUESTION + SUGGESTION 종합 우선순위 | 👍 합산 기준 |
| 5-5 | 경쟁 포지셔닝 분석 | 언급된 경쟁 도구/채널 + 차별화 포인트 | 없으면 생략 |
| 5-6 | 감성 드라이버 분석 | 긍정/부정의 근본 원인 (가치 수준) | |
| 5-7 | FAQ → 콘텐츠 주제 후보 | Top 5 질문 → 주제 변환 | |

**산출물**: channel_strategy.md 인사이트 섹션

---

### 🎯 Agent 2: Step 6 — 채널 운영 전략

| # | 작업 | 완료 기준 | 비고 |
|---|------|----------|------|
| 6-1 | 다음 콘텐츠 주제 5개 | 각 주제에 데이터 근거 + 제목 초안 + 예상 반응 | |
| 6-2 | 시리즈 기획안 | 에피소드 구성 + 게시 스케줄 | 해당 시 |
| 6-3 | 콘텐츠 포맷 최적화 | 영상 길이, 인트로 구조, 섹션 비중 (before→after) | |
| 6-4 | 채널별 톤 조정 | 구체적 조정안 (표현 레벨) | YouTube vs Instagram |
| 6-5 | 게시 타이밍/빈도 | 최적 게시 요일+시간 + 권고 빈도 | 댓글 활성 시간대 기반 |
| 6-6 | 커뮤니티 참여 전략 | 응답 SOP + 고정 댓글 + 참여 유도 | |
| 6-7 | KPI 설정 | 현재→목표 수치 + 측정 방법 + 기한 (최소 5개) | |
| 6-8 | 액션 아이템 | 단기(즉시) / 중기(1개월) / 장기(분기) | 우선순위 태깅 |
| 6-9 | 다음 측정 시기 | 재분석 일정 + 목적 | |
| 6-10 | `channel_strategy.md` 저장 | 파일 존재 + 모든 섹션 포함 | |

**산출물**: `channel_strategy.md`
**상세**: `05_피드백_루프.md`

---

### 🎯 Agent 2: Step 7 — 결과 대시보드

| # | 작업 | 완료 기준 | 비고 |
|---|------|----------|------|
| 7-1 | 전체 산출물 읽기 | JSON + MD 4개 파일 로드 | |
| 7-2 | 📊 요약 탭 | 감성 점수, 카테고리 비율 바, 키워드 클라우드, 긴급 목록 | |
| 7-3 | 💬 댓글 탭 | 원본 댓글 리스트 + 카테고리 필터 + 좋아요순 정렬 | |
| 7-4 | 📋 분류 탭 | 5카테고리 그룹핑 + 카테고리별 키워드 | |
| 7-5 | ✍️ 응답 탭 | 우선순위별 응답 초안 + 📋 복사 버튼 | |
| 7-6 | 🎯 전략 탭 | 주제 제안, 톤 조정, 게시 전략, 액션 아이템 | |
| 7-7 | 📈 KPI 탭 | KPI 진행률 바 + 다음 측정 시기 | |
| 7-8 | 기술 사양 준수 | 다크 모드, Noto Sans KR, 반응형 640px | |
| 7-9 | 외부 의존성 없음 | 오프라인 동작 확인 | CSS/JS 임베딩 |
| 7-10 | `dashboard.html` 저장 | 파일 존재 | |
| 7-11 | 브라우저 자동 열기 | 생성 후 기본 브라우저에서 열림 | |

**산출물**: `dashboard.html`
**상세**: `07_대시보드_웹앱.md`

---

## 슬래시 커맨드

| 커맨드 | 역할 | Agent |
|--------|------|-------|
| `/analyze` | 전체 파이프라인 (Phase 0 ~ Step 7) | 오케스트레이터 |
| `/channel-analyze` | 디스코드/슬랙 연동 분석 (자동 실행 + 채널 전송) | 오케스트레이터 |
| `/collect` | 댓글 수집만 (Step 1) | Agent 1 |
| `/classify` | 분류/분석만 (Step 2) | Agent 1 |
| `/respond` | 응답 초안 생성 (Step 3) | Agent 1 |
| `/reply` | 응답 검토 + 댓글 게시 (Step 4) | Agent 1 |
| `/insight` | 인사이트 + 채널 전략 (Step 5~6) | Agent 2 |
| `/dashboard` | 대시보드 HTML 생성 (Step 7) | Agent 2 |

---

## 디스코드/슬랙 연동

댓글 분석 결과를 디스코드나 슬랙 채널로 자동 전송할 수 있다.

### 트리거 방식

| 방식 | 설명 |
|------|------|
| **디스코드/슬랙 메시지** | 채널에서 "분석해줘" + YouTube URL → 자동 트리거 |
| **CLI 직접 호출** | `/channel-analyze` → 전송할 채널 선택 → 분석 실행 |

### /analyze vs /channel-analyze 차이

| 항목 | `/analyze` | `/channel-analyze` |
|------|-----------|-------------------|
| 실행 방식 | Step별 OK 확인 후 진행 | 자동 실행 (중간 확인 없음) |
| 결과 출력 | 파일 저장 + 터미널 리포트 | 파일 저장 + **채널 메시지 전송** |
| 진행 상황 | 터미널에서 확인 | 채널에서 실시간 업데이트 |
| 응답 게시 | Step 4에서 댓글별 선택 | 응답 초안을 채널에 전송 (직접 게시 안 함) |
| 대시보드 | 로컬 브라우저 열기 | 채널에 경로 안내 |

### 채널 메시지 구조 (3개 메시지로 분할 전송)

1. **분석 요약**: 감성 점수 + 카테고리 비율 + Top 키워드
2. **긴급 대응 + 인사이트**: 긴급 댓글 + 강화/개선 포인트
3. **채널 전략**: 콘텐츠 제안 + 액션 아이템 + KPI

### 트리거 키워드

```
분석, 분석해줘, !분석, 댓글 분석, 댓글분석, 리뷰 분석, 채널 분석,
analyze, !analyze, comment analysis
```

### 모더레이션 (디스코드)

- 관리자 요청 → 즉시 실행 + 결과 reply
- 일반 사용자 요청 → send_draft로 관리자 검토 후 실행

> 상세: `.claude/skills/channel-analyze/SKILL.md`

---

## 출력 파일 구조

```
output/{date}_{topic}/
├── brand_voice.json        🔧 브랜드 보이스 설정
├── comments_raw.json       📊 원본 댓글 + 분류 결과
├── analysis_report.md      📋 감성 분류 리포트
├── responses_draft.md      💬 응답 초안 (브랜드 톤)
├── reply_log.json          📤 댓글 게시 결과 로그 (Step 4)
├── channel_strategy.md     🎯 인사이트 + 채널 운영 전략
└── dashboard.html          🌐 결과 대시보드 (7탭)
```

---

## MCP 서버 설정

### YouTube MCP (필수)

**추천: dannySubsense/youtube-mcp-server** (14+ 함수, 댓글 정렬)

```json
{
  "mcpServers": {
    "youtube": {
      "command": "npx",
      "args": ["-y", "@dannysubsense/youtube-mcp-server"],
      "env": { "YOUTUBE_API_KEY": "YOUR_API_KEY" }
    }
  }
}
```

### Instagram MCP (선택)

**추천: Bob-lance/instagram-engagement-mcp** (감성 분석 특화, Business/Creator 계정 필요)

```json
{
  "mcpServers": {
    "instagram": {
      "command": "npx",
      "args": ["-y", "instagram-engagement-mcp"],
      "env": {
        "INSTAGRAM_ACCESS_TOKEN": "YOUR_TOKEN",
        "INSTAGRAM_BUSINESS_ACCOUNT_ID": "YOUR_ACCOUNT_ID"
      }
    }
  }
}
```

> 상세 설정 + 대안 서버 + API 키 발급: `01_MCP_설정_가이드.md`

---

## 프로젝트 문서 구조

```
콘텐츠 댓글 분석기/
│
├── CLAUDE.md                      # 메인 가이드 (본 문서) — 구조 + 체크리스트
│
├── 핵심 가이드
│   ├── AGENT_GUIDE.md             # 구축 & 사용 가이드 (시연 흐름)
│   ├── 06_Quick_Start.md          # 빠른 시작 (/analyze 한 줄)
│   └── 강의_스크립트_구성안.md      # 강의 시연 (~25분)
│
├── Step별 상세
│   ├── 01_MCP_설정_가이드.md       # Phase 0: MCP 설치 + API 키
│   ├── 02_수집_파이프라인.md        # Step 1: 수집 워크플로우 + 스키마
│   ├── 03_분류_분석_엔진.md        # Step 2: 정밀 분류 프롬프트 + 배치
│   ├── 04_브랜드_응답_생성.md       # Step 3: brand_voice + 응답 생성
│   ├── 05_피드백_루프.md           # Step 4~5: 인사이트 + 전략 + 피드백 루프
│   └── 07_대시보드_웹앱.md         # Step 6: HTML 사양 + 디자인 시스템
│
├── 시스템
│   ├── 08_에이전트_프롬프트.md      # Agent 1/2 시스템 프롬프트 전문
│   └── 09_에러처리_엣지케이스.md    # 에러 처리 + 엣지 케이스 대응
│
└── output/                        # 실행 결과
    └── 20260327_AI자동화실전가이드/  # 테스트 샘플 (6개 파일)

.claude/
├── commands/
│   ├── analyze.md                 # /analyze 커맨드 (CLI 대화형)
│   └── channel-analyze.md         # /channel-analyze 커맨드 (디스코드/슬랙 연동)
└── skills/
    ├── comment-analyzer/SKILL.md  # 기존 분석 스킬 (Python 코드)
    └── channel-analyze/SKILL.md   # 디스코드/슬랙 연동 스킬
```

---

## 운영 규칙

1. **한 Step씩 실행** — 사용자 "OK" 없이 다음 진행 금지
2. **Agent 전환 시 중간 검토** — Agent 1 완료 후 사용자 확인 필수
3. **완료 파일 검토** — 에이전트가 직접 파일 열어 품질 확인
4. **응답 초안 검토 필수** — 사용자 검토 전 게시 절대 금지
5. **브랜드 가이드라인 준수** — 금기어 미포함 자체 검증
6. **에러 시 최대 3회 재시도** — 초과 시 사용자에게 보고 (상세: `09_에러처리_엣지케이스.md`)
7. **Phase 0은 최초 1회만** — MCP 설정 완료 후 이후 건너뛰기

---

## 사용 전 vs 후

| 작업 | 사용 전 (수동) | 사용 후 (에이전트) |
|------|---------------|-------------------|
| MCP 설정 | 문서 찾아서 직접 (1시간) | Phase 0에서 안내 (10분) |
| 댓글 수집 | 플랫폼 직접 확인 (30분) | MCP 자동 수집 (1분) |
| 감성 분류 | 감으로 판단 (20분) | 정밀 분류 + 숨은 니즈 (2분) |
| 응답 작성 | 채널당 수동 (20분) | 브랜드 톤 3옵션 자동 (2분) |
| 인사이트 | 안 함 | 심층 분석 + 시청자 심리 (3분) |
| 채널 전략 | 느낌으로 | KPI + 액션 아이템 + 로드맵 (3분) |
| **전체** | **2~3시간** | **20분** |

---

## Conventions

- 모든 인터페이스와 프롬프트는 **한국어**
- 댓글 원본은 언어 무관 수집, 분석 리포트는 한국어
- 응답 초안은 대상 플랫폼 언어에 맞춤
- 응답 우선순위: NEGATIVE → QUESTION → SUGGESTION → POSITIVE → NEUTRAL
- 감성 분류: 5카테고리 (POSITIVE / NEGATIVE / QUESTION / SUGGESTION / NEUTRAL)
- 카테고리 색상: 긍정 `#4ade80` / 부정 `#f87171` / 질문 `#60a5fa` / 제안 `#facc15` / 중립 `#94a3b8`

---

## 실행 결과 샘플

`output/20260327_AI자동화실전가이드/` — 전체 파이프라인 테스트 결과 (42개 댓글, 감성 +26.2).
새 프로젝트 시작 시 이 샘플의 형식과 품질을 기준으로 삼는다.

| 파일 | 품질 기준 |
|------|----------|
| comments_raw.json | 필수 필드 완전, 중복 0, classification 포함 |
| analysis_report.md | 모든 댓글 분류, 비율 합 100%, 긴급 목록, 키워드 Top 10 |
| responses_draft.md | URGENT 100% 커버, 3옵션, 금기어 0건, "⚠️ 검토" 경고 |
| channel_strategy.md | 인사이트 + 주제 5개 + KPI + 액션 아이템 |
| dashboard.html | 6탭, 필터, 복사 버튼, 오프라인 동작, 모바일 깨지지 않음 |
