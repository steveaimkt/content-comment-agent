# 콘텐츠 댓글 분석기 에이전트 — 구축 & 사용 가이드

---

## 1. 이 에이전트를 만든 이유

### 콘텐츠 운영자의 페인 포인트

- 댓글/반응 수동 확인에 매일 **30분~1시간** 소모
- 부정 댓글을 놓치면 **브랜드 이미지 훼손** 리스크
- 반응 데이터를 다음 콘텐츠 기획에 **반영하지 못함** (느낌적 느낌)
- 채널별로 **톤/길이/스타일** 맞추기 어려움
- 댓글 응답 작성에 **에너지 소모** → 결국 안 하게 됨

### 사용 전 vs 후 비교

| 작업 | 사용 전 (수동) | 사용 후 (에이전트) |
|------|---------------|-------------------|
| MCP 설정 | 문서 찾아서 직접 (1시간) | Step 1에서 안내 (10분) |
| 댓글 수집 | 플랫폼 직접 확인 (30분) | MCP 자동 수집 (1분) |
| 감성 분류 | 감으로 판단 (20분) | AI 5카테고리 자동 분류 (2분) |
| 응답 작성 | 채널당 수동 작성 (20분) | 브랜드 톤 자동 초안 + 3개 옵션 (2분) |
| 인사이트 도출 | 안 함 / 느낌으로 | 데이터 기반 채널 전략 리포트 (3분) |
| **전체 완성** | **2~3시간** | **20분** |

### 기능별 사용 예시

| 커맨드 | 사용 시나리오 |
|--------|-------------|
| `/analyze` | 처음 사용 시 설치부터 전략까지 전체 안내 |
| `/collect` | 특정 영상/게시물 댓글만 빠르게 수집 |
| `/classify` | 이미 수집된 데이터를 다시 분류 (기준 변경 시) |
| `/respond` | 긴급 부정 댓글에 빠르게 응답 초안 생성 |
| `/insight` | 채널 운영 전략 리포트만 생성 |
| `/dashboard` | 팀 공유용 분석 대시보드 HTML 생성 |

---

## 2. 에이전트 만든 과정

### Step 1: 문제 사항 정리

```
문제: 콘텐츠 게시 후 댓글 관리가 안 됨
  → 부정 댓글 방치 → 브랜드 이미지 하락
  → 질문 미답변 → 커뮤니티 이탈
  → 반응 데이터 미활용 → 콘텐츠 기획이 직감에 의존
  → 채널 운영 전략 부재 → 성장 정체
```

### Step 2: 도구 조합 설계

| 도구 | 역할 | 선택 이유 |
|------|------|----------|
| Claude Code | 분류/분석/응답/전략 생성 | 한국어 이해력, 프롬프트 기반 유연성 |
| YouTube MCP | 댓글 수집 | API 직접 연동, 정렬/필터링 지원 |
| Instagram MCP | 댓글 수집 | Graph API 기반 안정적 접근 |

**MCP 서버 선정 기준**:
1. 댓글 수집 함수 제공 여부
2. 정렬/필터링 옵션
3. 대댓글(스레드) 지원
4. 유지보수 활성도

### Step 3: 2-Agent 아키텍처 설계

```
오케스트레이터 (/analyze)
   │
   ├─ Phase 0: 환경 설정 + 파라미터 수집
   │
   ├─ 🔍 Agent 1: 리뷰 분석 전문
   │   ├─ Step 1: 수집 (MCP)  → comments_raw.json
   │   ├─ Step 2: 분류 (정밀) → analysis_report.md
   │   └─ Step 3: 응답 (톤)   → responses_draft.md
   │
   │   ⏸ 사용자 중간 검토 → OK
   │
   └─ 🎯 Agent 2: 전략 수립 전문
       ├─ Step 4: 인사이트 (심층) → "왜?" 분석
       ├─ Step 5: 전략 (실행)    → channel_strategy.md
       └─ Step 6: 대시보드       → dashboard.html
```

**왜 2-Agent인가?**
- Agent 1이 분류에만 집중 → 맥락/뉘앙스 정밀 포착 (복합 감정, 반어법)
- Agent 2가 정리된 결과를 받아 전략에만 집중 → 더 깊은 인사이트, 더 구체적 액션
- 단일 에이전트 대비: 분류 정확도 ↑, 전략 실행성 ↑, 인사이트 깊이 ↑

**설계 원칙**:
- **역할 분리**: 분석 전문가 ↔ 전략 컨설턴트 (각자 전문 영역에 집중)
- **파일 기반 인터페이스**: Agent 1 산출물 = Agent 2 입력 (명확한 핸드오프)
- 각 Step이 **독립 실행 가능** (부분 재실행 지원)
- 모든 중간 결과물 **파일로 저장** (추적/검증 가능)
- 사용자 **컨펌 게이트** (Agent 전환 시 중간 검토)

### Step 4: 에이전트별 페르소나 설계

| 에이전트 | 페르소나 | 핵심 역량 |
|---------|---------|----------|
| 🔍 Agent 1 | 10년 경력 소셜 미디어 데이터 분석가 | 맥락 분류, 숨은 니즈 탐지, 톤 매칭 |
| 🎯 Agent 2 | 채널 성장 전략 컨설턴트 | 패턴→인사이트, 시청자 심리, KPI 설계 |

### Step 5: 반복 개선

```
v1: 단일 에이전트 (수집 + 분류)
v2: + 브랜드 톤 응답 생성
v3: + 인사이트 + 채널 전략
v4: → 2-Agent 분리 (분석 전문 + 전략 전문) ← 현재
v5: + 멀티 콘텐츠 생성기 연동 (피드백 루프)
```

---

## 3. 에이전트 사용 방법 — /analyze 시연

### Phase 1: 파라미터 수집

```
사용자: /analyze

에이전트: 안녕하세요! 콘텐츠 댓글 분석기입니다.
  2개 전문 에이전트가 순차 협업하여 댓글 분석부터 채널 전략까지 안내합니다.

  🔍 Agent 1 (리뷰 분석 전문): 수집 → 분류 → 응답
  🎯 Agent 2 (전략 수립 전문): 인사이트 → 전략 → 대시보드

📋 분석 설정
1. 플랫폼을 선택해주세요:
   - YouTube
   - Instagram
   - 둘 다

2. 분석 대상 URL(s)을 입력해주세요:
   (여러 개인 경우 줄바꿈으로 구분)

3. 브랜드명과 채널 톤을 알려주세요:
   (예: "안티그래비티 / 친근한 전문가 톤")

사용자: YouTube
         https://youtube.com/watch?v=XXXXX
         안티그래비티 / 친근한 전문가 톤
```

### Step 1: 환경 설정

```
에이전트: 🔧 Step 1 — 환경 설정

YouTube MCP 서버 설정 상태를 확인합니다...

✅ YouTube MCP 서버: 연결 확인 완료
  - get_video_details 테스트: 성공
  - 영상 "영상 제목" 확인

📝 brand_voice.json을 생성합니다:
  - 브랜드: 안티그래비티
  - 톤: 친근한 전문가 해요체
  - 기본 DO/DON'T 적용

✅ Step 1 Complete — 환경 설정
   📋 설정 결과:
   - YouTube MCP: 연결 ✅
   - brand_voice.json: 생성 ✅

▶ Next: Step 2 — 댓글 수집
  Ready to proceed?

사용자: OK
```

### Step 2: 댓글 수집

```
에이전트: 📊 Step 2 — 댓글 수집 중...

YouTube MCP → get_video_comments 호출
  - video_id: XXXXX
  - sort_by: relevance
  - max_results: 100

✅ Step 2 Complete — 댓글 수집
   📋 수집 결과:
   - 총 댓글: 150개 (대댓글 45개 포함)
   - 정렬: 관련순
   - 파일: output/20260327_주제/comments_raw.json

▶ Next: Step 3 — 감성 분류
  Ready to proceed?

사용자: OK
```

### Step 3: 감성 분류

```
에이전트: 📋 Step 3 — 감성 분류 + 키워드 분석 중...

150개 댓글 → 15 배치 × 10개씩 분류

✅ Step 3 Complete — 감성 분류
   📋 분류 결과:
   - POSITIVE: 75개 (50%)
   - NEGATIVE: 15개 (10%)
   - QUESTION: 30개 (20%)
   - SUGGESTION: 12개 (8%)
   - NEUTRAL: 18개 (12%)
   - 감성 점수: +40 (양호)
   - 긴급 대응: 2개
   - Top 키워드: 도움, 설명, 예시, 구매, 다음
   - 파일: analysis_report.md

▶ Next: Step 4 — 브랜드 톤 응답 초안
  Ready to proceed?

사용자: OK
```

### Step 4: 브랜드 톤 응답 생성

```
에이전트: 💬 Step 4 — 브랜드 톤 응답 생성 중...

brand_voice.json 로드 → 우선순위순 25개 댓글 응답 생성

✅ Step 4 Complete — 응답 초안
   📋 생성 결과:
   - URGENT: 2개 (100% 커버)
   - HIGH: 8개
   - MEDIUM: 5개
   - LOW: 10개
   - 금기어 검증: PASS ✅
   - 파일: responses_draft.md

⚠️ 응답 초안을 검토해주세요.
   responses_draft.md를 열어서 확인하실 수 있습니다.

✅ Agent 1 (리뷰 분석 전문) 완료!
   분석 결과를 검토해주세요.
   OK 입력 시 Agent 2 (전략 수립 전문)가 이어받습니다.

사용자: OK
```

### Agent 2 전환 → Step 4~5: 인사이트 + 전략

```
에이전트: 🎯 Agent 2 (전략 수립 전문) 시작

Agent 1의 분석 결과를 기반으로 심층 인사이트를 도출합니다...

🎯 Step 4 — 인사이트 도출 (심층 분석)

"왜 이런 반응이 나왔는가?" 분석 중...
  - 콘텐츠 성과 역분석
  - 시청자 세그먼트 도출
  - 경쟁 포지셔닝 분석
  - 감성 드라이버 분석

🎯 Step 5 — 채널 운영 전략 수립 중...

analysis_report.md 분석 → 패턴/트렌드 추출 → 전략 수립

✅ Step 5 Complete — 채널 운영 전략
   📋 핵심 인사이트:
   - 가장 반응 좋은 포인트: 실전 예시 (35회 언급)
   - 가장 반응 나쁜 포인트: 영상 길이 (12회)
   - 시청자 니즈 1위: 실전 활용 사례

   📋 채널 운영 전략:
   - 다음 콘텐츠 주제 5개 제안
   - 톤 조정: 예시 비중 20% → 35% 확대
   - 게시 전략: 화요일 19:00 (YouTube)
   - KPI: 감성 점수 +40 → +50 목표

   📋 파일: channel_strategy.md

▶ Next: Step 6 — 결과 대시보드
  Ready to proceed?

사용자: OK
```

### Step 6: 결과 대시보드

```
에이전트: 🌐 Step 6 — 결과 대시보드 생성 중...

전체 분석 결과를 단일 HTML 대시보드로 통합

✅ Step 6 Complete — 대시보드
   📋 대시보드 구성:
   - 📊 요약: 감성 점수 +40, 카테고리 비율, 긴급 2건
   - 💬 댓글: 150개 (필터/정렬 가능)
   - 📋 분류: 5카테고리 그룹핑
   - ✍️ 응답: 25개 초안 (복사 버튼)
   - 🎯 전략: 주제 5개, 톤 조정, 액션 아이템
   - 📈 KPI: 감성 +40→+50, 응답률 0→80%

   🌐 브라우저에서 열기: dashboard.html

✅ /analyze 전체 완료!
   📁 출력 폴더: output/20260327_주제/
   - comments_raw.json     📊 원본 댓글
   - analysis_report.md    📋 감성 분류
   - responses_draft.md    💬 응답 초안
   - channel_strategy.md   🎯 채널 운영 전략
   - dashboard.html        🌐 결과 대시보드 (웹앱)
```

---

## 4. 다른 업무에 적용하는 방법

이 에이전트의 파이프라인(설정 → 수집 → 분류 → 응답 → 전략)은 다른 업무에도 적용 가능:

| 적용 분야 | 수집 소스 | 분류 | 응답 | 전략 |
|----------|----------|------|------|------|
| **이커머스 리뷰** | 쿠팡/네이버 리뷰 | 만족/불만/문의 | CS 답변 초안 | 상품 개선 전략 |
| **앱 스토어 리뷰** | App Store/Play Store | 버그/기능요청/칭찬 | 개발팀 대응 초안 | 로드맵 우선순위 |
| **고객 CS** | 이메일/채팅 로그 | 문의/불만/칭찬 | 템플릿 기반 답변 | 서비스 개선 전략 |
| **커뮤니티 관리** | 디스코드/슬랙 | 질문/피드백/버그 | FAQ 자동 응답 | 커뮤니티 성장 전략 |

---

## 5. 실습

### 실습 1: YouTube 댓글 수집 + 분류

```
목표: /analyze로 Step 1~3까지 실행하여 댓글 수집 + 분류 체험

1. /analyze 실행
2. 플랫폼: YouTube, URL: 본인 영상 (또는 예시 영상)
3. Step 1 (환경 설정) → OK
4. Step 2 (댓글 수집) → comments_raw.json 확인 → OK
5. Step 3 (감성 분류) → analysis_report.md 확인
6. 감성 점수, 카테고리 비율, 긴급 대응 목록 검토
```

### 실습 2: 브랜드 톤 응답 생성

```
목표: Step 4에서 브랜드 톤 맞춤 응답 초안 체험

1. (실습 1 이어서) OK로 Step 4 진행
2. responses_draft.md에서 추천 응답 vs 대안 비교
3. 톤/길이/이모지 사용 적절성 평가
4. brand_voice.json을 수정하여 톤 변화 확인
```

### 실습 3: 인사이트 + 채널 전략

```
목표: Step 5에서 데이터 기반 채널 운영 전략 도출 체험

1. (실습 2 이어서) OK로 Step 5 진행
2. channel_strategy.md 확인:
   - 다음 콘텐츠 주제 제안이 설득력 있는가?
   - 톤 조정 권고가 합리적인가?
   - KPI 목표가 달성 가능한가?
3. 제안된 주제로 멀티 콘텐츠 생성기 /start 연동 체험
```

---

## 6. 오늘 배운 내용 최종 정리

```
핵심 개념:
  MCP 서버로 SNS 댓글을 자동 수집하고,
  AI가 감성 분류 + 브랜드 톤 응답 초안을 생성하며,
  댓글 인사이트를 기반으로 채널 운영 전략을 수립하는 에이전트

2-Agent 아키텍처:
  🔍 Agent 1 (리뷰 분석 전문): 데이터 정밀 분석에 집중
  🎯 Agent 2 (전략 수립 전문): 실행 가능한 전략 수립에 집중

6단계 파이프라인 (/analyze):
  Phase 0: 환경 설정 — MCP 연결 + brand_voice.json (오케스트레이터)
  🔍 ① 댓글 수집 → ② 감성 분류 (정밀) → ③ 응답 초안 (Agent 1)
  🎯 ④ 인사이트 (심층) → ⑤ 채널 전략 → ⑥ 대시보드 (Agent 2)

지원 플랫폼:
  YouTube (MCP) + Instagram (MCP)

핵심 차별점:
  - /analyze 하나로 설치부터 전략까지 원스톱
  - 브랜드 보이스 일관성 (brand_voice.json)
  - 우선순위 기반 응답 (긴급 → 질문 → 제안 → 긍정)
  - 데이터 기반 채널 운영 전략 (KPI + 액션 아이템)
  - 멀티 콘텐츠 생성기 연동 (피드백 루프)
```

---

## 참고: MCP 서버 GitHub 리포지토리

### YouTube
| 서버 | 링크 | 특징 |
|------|------|------|
| dannySubsense/youtube-mcp-server (추천) | github.com/dannySubsense/youtube-mcp-server | 14+ 함수, 댓글 정렬 |
| kirbah/mcp-youtube | github.com/kirbah/mcp-youtube | 토큰 효율적 |
| labeveryday/youtube-mcp-server-enhanced | github.com/labeveryday/youtube-mcp-server-enhanced | 스레드 댓글 |
| coyaSONG/youtube-mcp-server | github.com/coyaSONG/youtube-mcp-server | 간단한 수집 |

### Instagram
| 서버 | 링크 | 특징 |
|------|------|------|
| Bob-lance/instagram-engagement-mcp (추천) | github.com/Bob-lance/instagram-engagement-mcp | 감성 분석 특화 |
| jlbadano/ig-mcp | github.com/jlbadano/ig-mcp | 프로덕션 레디 |
| anand-kamble/mcp-instagram | github.com/anand-kamble/mcp-instagram | 전체 참여 관리 |

### 멀티플랫폼
| 서버 | 링크 | 특징 |
|------|------|------|
| apify/apify-mcp-server | github.com/apify/apify-mcp-server | 멀티소스 스크래핑 |
| tayler-id/social-media-mcp | github.com/tayler-id/social-media-mcp | 크로스 플랫폼 관리 |

### 감성 분석/댓글 분석 참고 리포
| 리포 | 링크 | 특징 |
|------|------|------|
| Social-Media-Comment-Sentiment-Analysis | github.com/schrodingerkitkat/Social-Media-Comment-Sentiment-Analysis | NLP 감성+감정+주제 |
| Youtube-Comments-Sentiment-Analysis | github.com/TarunSingh2002/Youtube-Comments-Sentiment-Analysis | 딥러닝 6감정 분류 |
| youtube-comment-analyzer | github.com/prasath1196/youtube-comment-analyzer | GPT 기반 분석+웹앱 |
| feature_based_sentiment_analysis | github.com/fblascogarma/feature_based_sentiment_analysis | 주제별 감성 분석 |
| getfider/fider | github.com/getfider/fider | 오픈소스 피드백 플랫폼 |
