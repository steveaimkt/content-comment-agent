# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**댓글 기반 채널 운영 전략 수립** 에이전트.

YouTube + Instagram 댓글을 자동 수집하고, 감성 분류 후 브랜드 톤에 맞는 응답 초안을 생성하며, 댓글 인사이트를 기반으로 채널 운영 전략을 도출하는 **2-Agent 댓글 분석 시스템**. 분석 시작 시 연동 채널(YouTube / Instagram / 둘 다)을 선택할 수 있습니다.

**왜 만들었나?**
1. 댓글 관리에 매일 1~2시간 소모 → 자동화로 20분으로 단축
2. 부정 댓글 방치 → 브랜드 이미지 훼손 방지
3. 반응 데이터를 콘텐츠 기획에 반영 못함 → 데이터 기반 채널 전략
4. 가장 중요한 건 **댓글 데이터에서 채널 성장 인사이트를 뽑아내는 것**

## /analyze — 한 마디로 시작하는 전체 파이프라인

`/analyze`를 입력하면 인사와 함께 사용 가이드가 표시되고, 단계별로 안내됩니다.
완전 초보자도 `/analyze`만 누르면 안내에 따라 댓글 분석 + 채널 전략을 만들 수 있습니다.

```
/analyze 입력
 │
 ├─ 인사 + 사용 가이드 안내
 ├─ Phase 0: 파라미터 수집
 │   ├─ 📡 채널 선택: YouTube / Instagram / 둘 다
 │   ├─ 🔗 URL 입력 (채널 또는 특정 영상/게시물)
 │   └─ 🎨 브랜드 톤 설정
 │
 └─ 2-Agent 순차 실행 (매 Step 완료 시 "OK" 후 다음 진행)
     │
     │  ━━━ 🔍 Agent 1: 리뷰 분석 전문 ━━━
     ├─ ① Step 1   댓글 수집 (YouTube API / Instagram API)  ⏸ OK
     ├─ ② Step 2   감성 분류 + 키워드 분석                 ⏸ OK
     ├─ ③ Step 3   브랜드 톤 응답 초안                     ⏸ OK
     ├─ ④ Step 4   응답 검토 → 댓글 직접 게시 (선택)      ⏸ OK
     │
     │  ━━━ 🎯 Agent 2: 전략 수립 전문 ━━━
     ├─ ⑤ Step 5   인사이트 도출 (심층 분석)               ⏸ OK
     ├─ ⑥ Step 6   채널 운영 전략                          ⏸ OK
     └─ ⑦ Step 7   결과 대시보드 (7탭 웹앱)               ⏸ OK
```

## Step별 필요 도구

### 사전 준비

| 도구 | 설치 방법 | 용도 | 필수 |
|------|----------|------|------|
| Python 3.9+ | 기본 설치 | API 호출 | ✅ |
| google-api-python-client | `pip install google-api-python-client` | YouTube Data API v3 | ✅ |
| YouTube API 키 | Google Cloud Console | YouTube 댓글 수집 | ✅ |
| Instagram Graph API 토큰 | Meta 개발자 포털 | Instagram 댓글 수집 | 선택 |
| Instagram Business 계정 | Instagram 앱 설정 | Graph API 필수 조건 | 선택 |

**설치 확인:**
```bash
/usr/bin/python3 -c "from googleapiclient.discovery import build; print('OK')"
```

### Phase 0 (환경 설정): Step 1에서 자동 안내

**채널 선택 옵션:**

| 옵션 | 필요한 것 | 설정 |
|------|----------|------|
| **YouTube** | YouTube Data API v3 키 | Google Cloud Console에서 발급 |
| **Instagram** | Graph API 토큰 + Business/Creator 계정 | Meta 개발자 포털에서 발급 |
| **둘 다** | 위 두 가지 모두 | 각각 설정 |

- YouTube API 키: Google Cloud Console → YouTube Data API v3 사용 설정 → API 키 생성
- Instagram 토큰: Meta 개발자 포털 → 앱 생성 → Instagram Graph API → 토큰 발급
- 상세 설정: `콘텐츠 댓글 분석기/01_MCP_설정_가이드.md` 참조

### Step 1~3 (Agent 1): 추가 설치 불필요
- Claude Code + YouTube/Instagram API Python 스크립트로 댓글 수집
- 선택한 채널에 따라 YouTube API 또는 Instagram Graph API 호출
- Claude Code로 감성 분류 + 응답 생성

### Step 4~6 (Agent 2): 추가 설치 불필요
- Claude Code로 인사이트 도출 + 전략 수립
- HTML 대시보드 자동 생성 → 브라우저 열기

## 슬래시 커맨드

| 커맨드 | 역할 | 초보자 추천 |
|--------|------|-----------|
| `/analyze` | **전체 파이프라인** (Step 1~6) | ★ 이것만 알면 됨 |
| `/collect` | 댓글 수집만 (Step 1) | |
| `/classify` | 분류/분석만 (Step 2) | |
| `/respond` | 응답 초안만 (Step 3) | |
| `/insight` | 인사이트 + 전략 (Step 4~5) | |
| `/dashboard` | 대시보드 HTML (Step 6) | |

## 2-Agent 아키텍처

```
댓글 데이터 (YouTube / Instagram / 둘 다)
 │
 │  /analyze 한 마디로 전체 분석
 │
 ├─ Phase 0: 채널 선택 (YouTube / Instagram / 둘 다)
 │
 ├─ 🔍 Agent 1: 리뷰 분석 전문
 │   ├─ 댓글 수집 (선택 채널) → comments_raw.json
 │   ├─ 감성 분류 (5카테고리) → analysis_report.md
 │   └─ 브랜드 톤 응답 → responses_draft.md
 │
 └─ 🎯 Agent 2: 전략 수립 전문
     ├─ 인사이트 도출 (심층 "왜?" 분석)
     ├─ 채널 운영 전략 → channel_strategy.md
     └─ 결과 대시보드 → dashboard.html (7탭)
```

## 사용 전 vs 후 비교

| 작업 | 사용 전 (수동) | 사용 후 (에이전트) |
|------|---------------|-------------------|
| 댓글 수집 | 플랫폼 직접 확인 (30분) | YouTube API 자동 (1분) |
| 감성 분류 | 감으로 판단 (20분) | AI 5카테고리 정밀 분류 (2분) |
| 응답 작성 | 채널당 수동 (20분) | 브랜드 톤 자동 초안 (2분) |
| 인사이트 | 안 함 / 느낌으로 | 데이터 기반 심층 분석 (3분) |
| 채널 전략 | 없음 | KPI + 액션 아이템 (3분) |
| 대시보드 | 없음 | 7탭 웹앱 자동 생성 (1분) |
| **전체** | **2~3시간** | **약 20분** |

## 운영 규칙

1. **한 Step씩 실행** — 여러 Step을 한 번에 실행하지 않음
2. **완료 파일 검토** — 에이전트가 파일을 열어 내용/품질 확인
3. **사용자 컨펌 필수** — "OK" 받은 후에만 다음 Step 진행
4. **Agent 전환 시 중간 검토** — Agent 1 완료 후 사용자 확인
5. **응답 초안 검토 필수** — 사용자 검토 전 게시 금지
6. **자체 수정** — 문제 발견 시 최대 3회 자체 수정 → 초과 시 보고

## Architecture

```
사용자
 └─ /analyze (Claude Code)
     │
     ├─ Phase 0: 파라미터 수집 + 채널 선택 + 환경 확인
     │   └─ 📡 YouTube / Instagram / 둘 다
     │
     ├─ 🔍 Agent 1: 리뷰 분석 전문
     │   ├─ Step 1: YouTube API / Instagram API → 댓글 수집
     │   │   └─ comments_raw.json
     │   ├─ Step 2: 감성 분류 + 키워드 + 문제 유형 클러스터링
     │   │   └─ analysis_report.md
     │   └─ Step 3: 브랜드 톤 응답 초안
     │       └─ responses_draft.md
     │
     │   ⏸ 사용자 중간 검토
     │
     └─ 🎯 Agent 2: 전략 수립 전문
         ├─ Step 4~5: 인사이트 + 채널 전략
         │   └─ channel_strategy.md
         └─ Step 6: 결과 대시보드
             └─ dashboard.html (7탭: 요약·영상별·시청자·전략·액션·KPI·개선)
```

## 멀티 콘텐츠 생성기와의 연동 (피드백 루프)

```
멀티 콘텐츠 생성기 /start → 영상 제작 → /spread → 게시
                                                      ↓
                                            (1~2주 댓글 축적)
                                                      ↓
댓글 분석기 /analyze → 수집 → 분류 → 응답 → 전략 → 대시보드
                                                      ↓
                                          channel_strategy.md
                                                      ↓
                                   다음 멀티 콘텐츠 생성기 /start 시 참고
```

## 에이전트 위치

| 핵심 파일 | 경로 |
|----------|------|
| `/analyze` 커맨드 | `.claude/commands/analyze.md` |
| 실행 스킬 | `.claude/skills/comment-analyzer/SKILL.md` |
| 전체 아키텍처 | `콘텐츠 댓글 분석기/CLAUDE.md` |
| 분류 프롬프트 | `콘텐츠 댓글 분석기/03_분류_분석_엔진.md` |
| 에이전트 프롬프트 | `콘텐츠 댓글 분석기/08_에이전트_프롬프트.md` |
| 에러 처리 | `콘텐츠 댓글 분석기/09_에러처리_엣지케이스.md` |
| 대시보드 사양 | `콘텐츠 댓글 분석기/07_대시보드_웹앱.md` |
| 실전 샘플 | `콘텐츠 댓글 분석기/output/20260327_마케팅트루먼쇼_실전/` |
