---
name: start
description: 콘텐츠 댓글 분석기 — YouTube 댓글 수집부터 채널 운영 전략 + 대시보드까지
user_invocable: true
---

# 콘텐츠 댓글 분석기 /start

2-Agent 시스템으로 YouTube 댓글을 수집 → 분류 → 응답 → 전략 → 대시보드까지 순차 실행.

## 환경 변수

```
YOUTUBE_API_KEY=YOUR_YOUTUBE_API_KEY
CHANNEL_ID=YOUR_CHANNEL_ID
```

## Phase 0: 파라미터 수집

사용자에게 아래를 질문:

```
안녕하세요! 콘텐츠 댓글 분석기입니다.
🔍 Agent 1 (리뷰 분석) → 🎯 Agent 2 (전략 수립) 순서로 진행합니다.

📋 분석 설정:
1. 분석 범위: 전체 채널 / 특정 영상?
   (특정 영상이면 URL 입력)
2. 브랜드 톤: (예: 친근한 전문가 해요체)
```

- 기본값: 전체 채널, 친근한 전문가 톤
- 프로젝트 폴더: `output/{YYYYMMDD}_{주제}/`

## 🔍 Agent 1: Step 1 — 댓글 수집

Python 스크립트로 YouTube Data API v3 호출:

```python
/usr/bin/python3 -c "
from googleapiclient.discovery import build
import json, datetime, os

API_KEY = os.environ.get('YOUTUBE_API_KEY', 'YOUR_YOUTUBE_API_KEY')
CHANNEL_ID = '{channel_id}'  # 사용자 입력 또는 기본값
yt = build('youtube', 'v3', developerKey=API_KEY)

# 채널 영상 목록
ch = yt.channels().list(id=CHANNEL_ID, part='contentDetails,snippet,statistics').execute()
uploads = ch['items'][0]['contentDetails']['relatedPlaylists']['uploads']
channel_name = ch['items'][0]['snippet']['title']

# 모든 영상 수집
all_videos = []
next_token = None
while True:
    pl = yt.playlistItems().list(playlistId=uploads, part='snippet', maxResults=50, pageToken=next_token).execute()
    for item in pl['items']:
        s = item['snippet']
        all_videos.append({'video_id': s['resourceId']['videoId'], 'title': s['title'], 'published_at': s['publishedAt']})
    next_token = pl.get('nextPageToken')
    if not next_token: break

# 영상 통계
video_ids = [v['video_id'] for v in all_videos]
stats = yt.videos().list(id=','.join(video_ids[:50]), part='statistics').execute()
stat_map = {item['id']: item['statistics'] for item in stats['items']}

# 모든 댓글 수집
all_comments = []
for v in all_videos:
    try:
        comments = yt.commentThreads().list(videoId=v['video_id'], part='snippet,replies', maxResults=100, order='relevance', textFormat='plainText').execute()
        for c in comments.get('items', []):
            top = c['snippet']['topLevelComment']['snippet']
            all_comments.append({
                'id': c['id'], 'platform': 'youtube', 'video_id': v['video_id'], 'video_title': v['title'],
                'author': top['authorDisplayName'], 'author_id': top.get('authorChannelId',{}).get('value',''),
                'text': top['textDisplay'], 'likes': top.get('likeCount',0), 'reply_count': c['snippet'].get('totalReplyCount',0),
                'published_at': top['publishedAt'], 'is_reply': False, 'parent_id': None
            })
            if 'replies' in c:
                for r in c['replies']['comments']:
                    rs = r['snippet']
                    all_comments.append({
                        'id': r['id'], 'platform': 'youtube', 'video_id': v['video_id'], 'video_title': v['title'],
                        'author': rs['authorDisplayName'], 'author_id': rs.get('authorChannelId',{}).get('value',''),
                        'text': rs['textDisplay'], 'likes': rs.get('likeCount',0), 'reply_count': 0,
                        'published_at': rs['publishedAt'], 'is_reply': True, 'parent_id': rs.get('parentId','')
                    })
    except: pass

result = {
    'meta': {
        'collected_at': datetime.datetime.utcnow().isoformat()+'Z',
        'platform': 'youtube', 'channel_id': CHANNEL_ID, 'channel_name': channel_name,
        'total_videos': len(all_videos), 'total_comments': len(all_comments),
        'videos': [{'video_id': v['video_id'], 'title': v['title'], 'published_at': v['published_at'],
            'views': int(stat_map.get(v['video_id'],{}).get('viewCount',0)),
            'likes': int(stat_map.get(v['video_id'],{}).get('likeCount',0)),
            'comment_count': int(stat_map.get(v['video_id'],{}).get('commentCount',0))
        } for v in all_videos]
    },
    'comments': all_comments
}
print(json.dumps(result, ensure_ascii=False))
"
```

결과를 `comments_raw.json`으로 저장.

**완료 리포트:**
```
✅ Step 1 Complete — 댓글 수집
   📋 채널: {channel_name}
   📋 영상: {n}개 / 댓글: {n}개 (원댓글 {n} + 대댓글 {n})
   📁 파일: comments_raw.json
▶ Next: Step 2 — 감성 분류
```

⏸ 사용자 "OK" 대기

## 🔍 Agent 1: Step 2 — 감성 분류

comments_raw.json을 읽고 원댓글을 5카테고리로 분류.
상세 분류 프롬프트는 `03_분류_분석_엔진.md` 참조.
상세 에이전트 페르소나는 `08_에이전트_프롬프트.md` 참조.

**분류 기준:**
- POSITIVE: 칭찬, 감사, 만족
- NEGATIVE: 불만, 비판, 개선 요청
- QUESTION: 질문, 정보 요청
- SUGGESTION: 아이디어, 주제 추천
- NEUTRAL: 단순 반응, 이모지

**추가 분석:**
- 숨은 니즈(hidden_need) 탐지
- influence_score = likes + (reply_count × 3)
- 키워드 Top 10 + 카테고리별 Top 5
- 감성 점수 = POSITIVE% - NEGATIVE%
- 긴급 대응 목록 (URGENT/HIGH)
- 문제 유형별 클러스터링 (메일배포, 비용혼란, 설치장벽 등)

결과를 `analysis_report.md`로 저장.

**완료 리포트:**
```
✅ Step 2 Complete — 감성 분류
   📋 POSITIVE: {n}개 ({p}%) / NEGATIVE: {n}개 ({p}%) / QUESTION: {n}개 ({p}%)
   📋 감성 점수: +{score} ({평가})
   📋 긴급 대응: {n}건
   📁 파일: analysis_report.md
▶ Next: Step 3 — 브랜드 톤 응답 초안
```

⏸ 사용자 "OK" 대기

## 🔍 Agent 1: Step 3 — 브랜드 톤 응답 초안

analysis_report.md의 긴급 대응 목록 기반으로 응답 초안 생성.
상세 프롬프트는 `04_브랜드_응답_생성.md` 참조.

**응답 규칙:**
- 우선순위: NEGATIVE → QUESTION → SUGGESTION → POSITIVE
- 각 댓글당 추천 응답 1개 (간결)
- 브랜드 톤: 사용자 지정 (기본: 친근한 전문가 해요체)
- 금기어 검증 (경쟁사 언급, 방어적 태도 금지)
- ⚠️ "검토 후 게시" 경고 필수

결과를 `responses_draft.md`로 저장.

**완료 리포트:**
```
✅ Agent 1 완료 — 리뷰 분석
   📁 comments_raw.json / analysis_report.md / responses_draft.md
   ⏸ 분석 결과를 검토해주세요. OK 입력 시 Agent 2가 이어받습니다.
```

⏸ 사용자 "OK" 대기 (Agent 전환)

## 🎯 Agent 2: Step 4 — 인사이트 도출

analysis_report.md를 기반으로 심층 분석.
상세 프롬프트는 `08_에이전트_프롬프트.md` > Agent 2 참조.

**분석 항목:**
- 콘텐츠 성과 역분석 (강화/개선 포인트)
- 시청자 세그먼트 도출 (3~5개)
- 시청자 니즈 맵 (QUESTION + SUGGESTION 종합)
- 댓글 기반 문제 유형 클러스터링 + 건수 집계
- 감성 드라이버 분석

⏸ (Step 5와 연속 실행, 별도 대기 없음)

## 🎯 Agent 2: Step 5 — 채널 운영 전략

인사이트를 실행 가능한 전략으로 전환.
상세는 `05_피드백_루프.md` 참조.

**산출물 구조 (channel_strategy.md):**
1. 핵심 인사이트 (강화/개선 포인트 + 시청자 니즈 맵)
2. 다음 콘텐츠 주제 5개 (제목 초안 + 데이터 근거)
3. 톤 조정 권고 (before → after)
4. 게시 전략 (시간/빈도/믹스)
5. 커뮤니티 참여 전략
6. KPI + 액션 아이템 (즉시/단기/중기/장기)
7. 다음 측정 시기

결과를 `channel_strategy.md`로 저장.

**완료 리포트:**
```
✅ Step 5 Complete — 채널 운영 전략
   📋 핵심 인사이트: {1줄 요약}
   📋 다음 콘텐츠 주제 {n}개 / 액션 아이템 {n}개
   📁 파일: channel_strategy.md
▶ Next: Step 6 — 대시보드
```

⏸ 사용자 "OK" 대기

## 🎯 Agent 2: Step 6 — 결과 대시보드

전체 결과를 단일 HTML 대시보드로 통합.
상세 사양은 `07_대시보드_웹앱.md` 참조.

**대시보드 탭 구성:**
- 📊 요약 (감성 점수, 카테고리 바, 키워드, 긴급 목록)
- 🎬 영상별 (영상별 조회/좋아요/댓글/반응)
- 👥 시청자 (세그먼트별 비율 + 특징)
- 🎯 전략 (주제 제안, 톤 조정, 게시 전략)
- ✅ 액션 (즉시/단기/중기/장기 액션 아이템)
- 📈 KPI (진행률 바 + 다음 측정)
- 🔧 개선 (문제 유형별 아코디언 — 실제 댓글 + 개선안)

**기술 사양:**
- 단일 HTML (CSS/JS 임베딩, 외부 의존성 없음)
- 다크 모드 (#0a0a0f / #13131f / #6366f1)
- Noto Sans KR, 반응형 640px
- 카테고리 색상: 긍정#4ade80 부정#f87171 질문#60a5fa 제안#facc15 중립#94a3b8

`dashboard.html` 저장 후 브라우저 자동 열기.

**최종 완료 리포트:**
```
✅ /start 전체 완료!
   📁 output/{date}_{topic}/
   ├── comments_raw.json      📊 원본 댓글
   ├── analysis_report.md     📋 감성 분류
   ├── responses_draft.md     💬 응답 초안
   ├── channel_strategy.md    🎯 채널 전략
   └── dashboard.html         🌐 대시보드 (7탭)
```

## 에러 처리

상세: `09_에러처리_엣지케이스.md`

- API 실패 → 3회 재시도 → 사용자 보고
- 댓글 0개 → "재분석 권장" 안내 후 종료
- 댓글 1~5개 → "⚠️ 소량" 경고 후 진행
- JSON 파싱 실패 → 재시도 → 수동 분류 권고

## 참조 문서

| 문서 | 용도 |
|------|------|
| `CLAUDE.md` | 전체 아키텍처 + 체크리스트 |
| `03_분류_분석_엔진.md` | 배치 분류 프롬프트 |
| `04_브랜드_응답_생성.md` | 응답 생성 프롬프트 |
| `05_피드백_루프.md` | 전략 수립 프레임워크 |
| `07_대시보드_웹앱.md` | 대시보드 HTML 사양 |
| `08_에이전트_프롬프트.md` | Agent 1/2 시스템 프롬프트 |
| `09_에러처리_엣지케이스.md` | 에러 처리 가이드 |
