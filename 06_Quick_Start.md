# Quick Start — 콘텐츠 댓글 분석기

`/analyze` 하나로 댓글 수집부터 채널 전략까지 안내받는 가이드.

---

## /analyze 실행

Claude Code에서:

```
/analyze
```

에이전트가 7단계를 순서대로 안내합니다:

```
Phase 0 — 채널 선택 (YouTube / Instagram / 둘 다) + 환경 확인
🔍 Agent 1:
  ① Step 1 — 댓글 수집                              ⏸ OK
  ② Step 2 — 감성 분류 + 키워드 분석                 ⏸ OK
  ③ Step 3 — 브랜드 톤 응답 초안                     ⏸ OK
  ④ Step 4 — 응답 검토 → 댓글 직접 게시 (선택)      ⏸ OK
🎯 Agent 2:
  ⑤ Step 5 — 인사이트 도출                           ⏸ OK
  ⑥ Step 6 — 채널 운영 전략                          ⏸ OK
  ⑦ Step 7 — 결과 대시보드 웹앱                      ⏸ OK
```

각 Step 완료 후 "OK" 입력하면 다음 단계로 진행.
Step 1(환경 설정)은 최초 1회만 필요 — 이후 실행 시 자동 건너뜀.

---

## 사전 준비 (Step 1에서 안내)

Step 1에서 에이전트가 직접 안내하지만, 미리 준비하면 빠릅니다:

### 필수: YouTube
- Google Cloud Console에서 YouTube Data API v3 키 발급
- 상세: `01_MCP_설정_가이드.md` 참조

### 선택: Instagram
- Meta 개발자 포털에서 앱 생성 + 토큰 발급
- Business/Creator 계정 필요
- 상세: `01_MCP_설정_가이드.md` 참조

---

## 커맨드 Quick Reference

| 상황 | 명령 | 설명 |
|------|------|------|
| 전체 (설치~대시보드) | `/analyze` | 7단계 전체 순차 실행 |
| 댓글만 수집 | `/collect` | comments_raw.json 생성 |
| 기존 데이터 분석 | `/classify` | 이미 수집된 댓글 분류 |
| 응답 생성만 | `/respond` | 분류된 댓글에 응답 초안 |
| 응답 게시 | `/reply` | 응답 검토 후 댓글 직접 게시 |
| 인사이트+전략 | `/insight` | 채널 운영 전략 리포트 |
| 대시보드 | `/dashboard` | HTML 뷰어 생성 |

---

## 출력 파일

```
output/{date}_{topic}/
├── comments_raw.json       📊 원본 댓글 데이터
├── analysis_report.md      📋 감성 분류 리포트
├── responses_draft.md      💬 응답 초안
├── channel_strategy.md     🎯 인사이트 + 채널 운영 전략
└── dashboard.html          🌐 분석 대시보드
```

---

## 다음 단계

- 상세 MCP 설정: `01_MCP_설정_가이드.md`
- 수집 전략 커스텀: `02_수집_파이프라인.md`
- 분류 엔진 이해: `03_분류_분석_엔진.md`
- 브랜드 응답 커스텀: `04_브랜드_응답_생성.md`
- 인사이트 + 전략 활용: `05_피드백_루프.md`
- 전체 구축 가이드: `AGENT_GUIDE.md`
