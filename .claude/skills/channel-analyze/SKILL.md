---
name: channel-analyze
description: 디스코드/슬랙에서 유튜브 댓글 분석 요청을 처리하고 결과를 채널로 전송
user_invocable: false
---

# 채널 연동 댓글 분석기

디스코드 또는 슬랙 메시지에서 유튜브 댓글 분석 요청을 감지하여 자동 실행하고, 결과를 해당 채널로 전송합니다.

---

## 트리거 조건

아래 조건 중 하나라도 해당되면 이 스킬을 실행:

1. 디스코드/슬랙 메시지에 **YouTube URL** 포함 + 분석 관련 키워드
2. **"!분석"**, **"분석해줘"**, **"댓글 분석"**, **"댓글 분석해줘"** 등 분석 요청 키워드
3. `/channel-analyze` 직접 호출

### 트리거 키워드 목록

```
분석, 분석해줘, !분석, 댓글 분석, 댓글분석, 리뷰 분석, 채널 분석,
analyze, !analyze, comment analysis
```

### 무시 조건 (트리거하지 않음)

- 단순 인사 ("안녕", "ㅎㅎ", 이모지만)
- 분석과 무관한 일반 대화
- 이미 분석이 진행 중일 때 중복 요청

---

## 환경 변수

```
YOUTUBE_API_KEY=YOUR_YOUTUBE_API_KEY
CHANNEL_ID=YOUR_CHANNEL_ID
```

---

## 실행 흐름

### 1단계: 요청 파싱 + 즉시 응답

**소스 감지:**
- `<channel source="discord">` → Discord (chat_id, message_id 추출)
- Slack 메시지 → Slack (channel 추출)

**URL 추출:**
- 메시지에서 YouTube URL 파싱 (watch?v=, youtu.be/, shorts/)
- URL 없으면 → 기본 채널 전체 분석

**즉시 반응:**

Discord:
```
1. react(chat_id, message_id, "👀") — 접수 확인
2. reply(chat_id, "🔍 댓글 분석을 시작합니다...\n⏳ 수집 → 분류 → 전략 순서로 진행됩니다. 약 2-3분 소요됩니다.")
   → 이 메시지의 message_id를 progress_msg_id로 저장
```

Slack:
```
1. slack_send_message(channel, "🔍 댓글 분석을 시작합니다...\n⏳ 수집 → 분류 → 전략 순서로 진행됩니다. 약 2-3분 소요됩니다.")
```

---

### 2단계: 댓글 수집 (Step 1)

기존 SKILL.md의 Python 코드를 사용하여 YouTube API 호출.

```python
/usr/bin/python3 -c "
from googleapiclient.discovery import build
import json, datetime, os

API_KEY = os.environ.get('YOUTUBE_API_KEY', 'YOUR_YOUTUBE_API_KEY')
CHANNEL_ID = '{channel_id}'
yt = build('youtube', 'v3', developerKey=API_KEY)

# (기존 comment-analyzer/SKILL.md의 수집 코드와 동일)
# 채널 영상 목록 → 영상별 댓글/대댓글 수집 → JSON 출력
...
"
```

- 특정 영상 URL이 있으면 해당 영상만 수집
- 채널 전체면 모든 영상 순회
- 결과를 `output/{YYYYMMDD}_{주제}/comments_raw.json`으로 저장

**진행 업데이트:**

Discord:
```
edit_message(chat_id, progress_msg_id,
  "🔍 댓글 분석 진행 중...\n✅ Step 1: 댓글 수집 완료 — {n}개 댓글\n⏳ Step 2: 감성 분류 중...")
```

Slack:
```
slack_send_message(channel, "✅ Step 1: 댓글 수집 완료 — {n}개 댓글 (원댓글 {n} + 대댓글 {n})")
```

---

### 3단계: 감성 분류 (Step 2)

comments_raw.json의 원댓글을 5카테고리로 분류.
분류 프롬프트는 `03_분류_분석_엔진.md` 참조.
Agent 1 페르소나는 `08_에이전트_프롬프트.md` > Agent 1 참조.

**분류 기준:** POSITIVE / NEGATIVE / QUESTION / SUGGESTION / NEUTRAL
**추가 분석:** 숨은 니즈, influence_score, 키워드 Top 10, 감성 점수, 긴급 대응 목록

결과를 `analysis_report.md`로 저장.

**진행 업데이트:**

Discord:
```
edit_message(chat_id, progress_msg_id,
  "🔍 댓글 분석 진행 중...\n✅ Step 1: 수집 완료\n✅ Step 2: 감성 분류 완료 — 감성 점수 +{score}\n⏳ Step 3: 응답 초안 생성 중...")
```

---

### 4단계: 브랜드 톤 응답 초안 (Step 3)

analysis_report.md의 긴급 대응 목록 기반으로 응답 초안 생성.
응답 프롬프트는 `04_브랜드_응답_생성.md` 참조.

- 우선순위: NEGATIVE → QUESTION → SUGGESTION → POSITIVE
- 각 댓글당 추천 응답 1개 (채널 메시지용은 간결하게)
- 브랜드 톤: 친근한 전문가 해요체 (기본값)

결과를 `responses_draft.md`로 저장.

---

### 5단계: 인사이트 + 채널 전략 (Step 5-6)

Agent 2 페르소나로 전환. `08_에이전트_프롬프트.md` > Agent 2 참조.

- 콘텐츠 성과 역분석 + 시청자 세그먼트 + 니즈 맵
- 다음 콘텐츠 주제 5개 + 톤 조정 + KPI + 액션 아이템

결과를 `channel_strategy.md`로 저장.

---

### 6단계: 대시보드 생성 (Step 7)

`07_대시보드_웹앱.md` 사양대로 단일 HTML 대시보드 생성.
결과를 `dashboard.html`로 저장.

---

### 7단계: 결과 전송 (핵심!)

분석 완료 후 결과를 **채널 메시지 형식**으로 포맷하여 전송.

> Discord은 2000자, Slack은 4000자 제한이 있으므로 **여러 메시지로 분할** 전송.

#### 메시지 1: 분석 요약 (Discord reply / Slack send_message)

```
📊 댓글 분석 완료!

📌 채널: {channel_name}
📌 분석 대상: {영상 수}개 영상 / {댓글 수}개 댓글
📌 분석 일시: {날짜}

━━━━━━━━━━━━━━━━━━━━
🎯 감성 점수: +{score} ({평가})
━━━━━━━━━━━━━━━━━━━━
✅ 긍정: {n}개 ({p}%)
❌ 부정: {n}개 ({p}%)
❓ 질문: {n}개 ({p}%)
💡 제안: {n}개 ({p}%)
➖ 중립: {n}개 ({p}%)

🔑 Top 키워드: {키워드1}, {키워드2}, {키워드3}, {키워드4}, {키워드5}
```

#### 메시지 2: 긴급 대응 + 주요 인사이트

```
🚨 긴급 대응 필요 ({n}건)
━━━━━━━━━━━━━━━━━━━━
{긴급 댓글 1: 원문 요약 + 추천 응답}
{긴급 댓글 2: 원문 요약 + 추천 응답}

💡 핵심 인사이트
━━━━━━━━━━━━━━━━━━━━
• 강화 포인트: {가장 반응 좋은 요소}
• 개선 포인트: {가장 반응 나쁜 요소}
• 시청자 니즈 1위: {가장 많이 요청된 것}
```

#### 메시지 3: 채널 전략 요약

```
🎯 채널 운영 전략
━━━━━━━━━━━━━━━━━━━━
📝 다음 콘텐츠 제안:
1. {주제1} — {근거}
2. {주제2} — {근거}
3. {주제3} — {근거}

⚡ 즉시 실행 액션:
• {액션1}
• {액션2}
• {액션3}

📈 KPI 목표:
• 감성 점수: +{현재} → +{목표}
• 응답률: {현재}% → {목표}%

📁 상세 결과: output/{date}_{topic}/
🌐 대시보드: dashboard.html (로컬에서 열기)
```

---

## 플랫폼별 전송 방법

### Discord

```
# 메시지 1: 분석 요약 (새 메시지 — push 알림 발생)
reply(chat_id, message1_text)

# 메시지 2: 긴급 대응 + 인사이트
reply(chat_id, message2_text)

# 메시지 3: 채널 전략
reply(chat_id, message3_text)
```

- `edit_message`는 알림이 안 가므로 진행 업데이트에만 사용
- 최종 결과는 반드시 `reply`로 새 메시지 전송 (push 알림)
- 모더레이션 채널이면 `send_draft`로 관리자 검토 후 전송

### Slack

```
# 메시지 1: 분석 요약
slack_send_message(channel, message1_text)

# 메시지 2: 긴급 대응 + 인사이트
slack_send_message(channel, message2_text)

# 메시지 3: 채널 전략
slack_send_message(channel, message3_text)
```

---

## 모더레이션 모드 (Discord)

모더레이션 채널에서 분석 요청이 오면:

1. 관리자(adminUserId)의 요청 → 직접 실행 + 결과 reply
2. 일반 사용자의 요청 → react(👀) + send_draft로 관리자에게 "분석 요청이 들어왔습니다. 실행할까요?" 전송
3. 관리자 승인 후 실행 → 결과를 해당 채널에 reply

---

## 에러 처리

| 에러 | 대응 |
|------|------|
| YouTube API 실패 | react(❌) + "API 연결 실패. 잠시 후 다시 시도해주세요." 전송 |
| 댓글 0개 | "해당 영상에 댓글이 없습니다." 전송 |
| 댓글 1~5개 | "⚠️ 댓글이 소량({n}개)입니다. 제한적 분석을 진행합니다." 경고 후 진행 |
| URL 파싱 실패 | "YouTube URL을 인식할 수 없습니다. 올바른 URL을 입력해주세요." 전송 |
| 분류 실패 | 3회 재시도 → 실패 시 "분류 중 오류 발생" 전송 |

상세: `09_에러처리_엣지케이스.md`

---

## 참조 문서

| 문서 | 용도 |
|------|------|
| `CLAUDE.md` | 전체 아키텍처 + 체크리스트 |
| `.claude/skills/comment-analyzer/SKILL.md` | 기존 분석 스킬 (Python 코드) |
| `03_분류_분석_엔진.md` | 배치 분류 프롬프트 |
| `04_브랜드_응답_생성.md` | 응답 생성 프롬프트 |
| `05_피드백_루프.md` | 전략 수립 프레임워크 |
| `07_대시보드_웹앱.md` | 대시보드 HTML 사양 |
| `08_에이전트_프롬프트.md` | Agent 1/2 시스템 프롬프트 |
