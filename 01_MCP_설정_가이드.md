# MCP 서버 설정 가이드

YouTube와 Instagram 댓글을 Claude Code에서 직접 수집·분석하기 위한 MCP 서버 설치 및 설정 가이드.

---

## 1. YouTube MCP 서버

### 1-1. 추천: dannySubsense/youtube-mcp-server

> GitHub: github.com/dannySubsense/youtube-mcp-server

**특징**:
- 14+ 함수 제공 (댓글, 영상, 채널, 재생목록)
- 댓글 정렬 옵션: `relevance` (관련순) / `time` (최신순)
- 대댓글 수집 지원
- YouTube Data API v3 기반

**설치**:

```bash
# npx로 직접 실행 (설치 불필요)
npx -y @dannysubsense/youtube-mcp-server
```

**claude_desktop_config.json 설정**:

```json
{
  "mcpServers": {
    "youtube": {
      "command": "npx",
      "args": ["-y", "@dannysubsense/youtube-mcp-server"],
      "env": {
        "YOUTUBE_API_KEY": "YOUR_YOUTUBE_API_KEY"
      }
    }
  }
}
```

**주요 함수**:

| 함수 | 파라미터 | 용도 |
|------|---------|------|
| `get_video_comments` | video_id, sort_by, max_results | 영상 댓글 수집 |
| `get_comment_replies` | comment_id | 대댓글 수집 |
| `get_video_details` | video_id | 영상 메타데이터 (제목, 조회수 등) |
| `get_channel_info` | channel_id | 채널 정보 |
| `search_videos` | query, max_results | 영상 검색 |

**API 할당량 참고**:
- 일일 기본 할당량: 10,000 유닛
- 댓글 조회: 요청당 1유닛 (최대 100개 댓글 반환)
- 대량 수집 시 페이지네이션 필요

### 1-2. 대안: kirbah/mcp-youtube

> GitHub: github.com/kirbah/mcp-youtube

**언제 사용?**: 대량 댓글 분석 시 토큰 비용을 절감하고 싶을 때

- 토큰 최적화로 LLM 비용 절감
- 세밀한 댓글 수집 제어 (깊이, 개수 등)
- 감성 분석용 구조화된 데이터 출력

```json
{
  "mcpServers": {
    "youtube-efficient": {
      "command": "npx",
      "args": ["-y", "@kirbah/mcp-youtube"],
      "env": {
        "YOUTUBE_API_KEY": "YOUR_YOUTUBE_API_KEY"
      }
    }
  }
}
```

### 1-3. 대안: labeveryday/youtube-mcp-server-enhanced

> GitHub: github.com/labeveryday/youtube-mcp-server-enhanced

**언제 사용?**: 대댓글(스레드) 분석이 핵심일 때

- 스레드 댓글 + 답글 지원
- 참여도 메트릭 추적

---

## 2. Instagram MCP 서버

### 사전 요구사항

Instagram MCP를 사용하려면 아래 조건이 **모두** 필요합니다:

1. **Instagram Professional 계정** (Business 또는 Creator)
2. **Facebook 페이지 연결** (Instagram 계정 ↔ Facebook 페이지)
3. **Meta 개발자 앱** (developer.facebook.com에서 생성)
4. **Instagram Graph API 액세스 토큰** 발급

### 2-1. 추천: Bob-lance/instagram-engagement-mcp

> GitHub: github.com/Bob-lance/instagram-engagement-mcp

**특징**:
- 댓글 감성 분석 특화
- 참여도 추적 및 인구통계 인사이트
- 댓글 테마/주제 추출

```json
{
  "mcpServers": {
    "instagram": {
      "command": "npx",
      "args": ["-y", "instagram-engagement-mcp"],
      "env": {
        "INSTAGRAM_ACCESS_TOKEN": "YOUR_ACCESS_TOKEN",
        "INSTAGRAM_BUSINESS_ACCOUNT_ID": "YOUR_BUSINESS_ACCOUNT_ID"
      }
    }
  }
}
```

### 2-2. 대안: jlbadano/ig-mcp

> GitHub: github.com/jlbadano/ig-mcp

**언제 사용?**: 안정적인 프로덕션 환경이 필요할 때

- 프로덕션 레디 Graph API 통합
- 게시물, 댓글, DM, 스토리, 해시태그, 릴스, 분석 접근

### 2-3. 대안: anand-kamble/mcp-instagram

> GitHub: github.com/anand-kamble/mcp-instagram

**언제 사용?**: 댓글 외 좋아요/팔로우 등 전체 참여 관리가 필요할 때

---

## 3. 멀티플랫폼 (확장)

### Apify MCP Server

> GitHub: github.com/apify/apify-mcp-server

- Instagram + YouTube + 기타 플랫폼 스크래핑
- API 접근 없이도 공개 데이터 수집 가능
- 대량 데이터 수집에 적합

### tayler-id/social-media-mcp

> GitHub: github.com/tayler-id/social-media-mcp

- 크로스 플랫폼 소셜 미디어 관리
- 통합 인터페이스

---

## 4. API 키 발급 가이드

### YouTube Data API v3

1. [Google Cloud Console](https://console.cloud.google.com/) 접속
2. 프로젝트 생성 또는 선택
3. **API 및 서비스 > 라이브러리** → "YouTube Data API v3" 검색 → 사용 설정
4. **API 및 서비스 > 사용자 인증 정보** → API 키 생성
5. (선택) API 키 제한: YouTube Data API v3만 허용

### Instagram Graph API

1. [Meta 개발자 포털](https://developers.facebook.com/) 접속
2. 앱 생성 (비즈니스 유형)
3. Instagram Graph API 제품 추가
4. Instagram Business 계정 연결
5. 액세스 토큰 발급:
   - **단기 토큰**: Graph API Explorer에서 발급 (1시간)
   - **장기 토큰**: 단기 토큰으로 교환 (60일)
   - **영구 토큰**: 페이지 토큰으로 교환 (만료 없음)

---

## 5. 통합 설정 (YouTube + Instagram)

`claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "youtube": {
      "command": "npx",
      "args": ["-y", "@dannysubsense/youtube-mcp-server"],
      "env": {
        "YOUTUBE_API_KEY": "YOUR_YOUTUBE_API_KEY"
      }
    },
    "instagram": {
      "command": "npx",
      "args": ["-y", "instagram-engagement-mcp"],
      "env": {
        "INSTAGRAM_ACCESS_TOKEN": "YOUR_INSTAGRAM_TOKEN",
        "INSTAGRAM_BUSINESS_ACCOUNT_ID": "YOUR_ACCOUNT_ID"
      }
    }
  }
}
```

---

## 6. 설정 검증 체크리스트

| # | 검증 항목 | 확인 방법 |
|---|----------|----------|
| 1 | YouTube API 키 유효 | MCP 서버 실행 → `get_video_details` 호출 |
| 2 | YouTube 댓글 수집 | `get_video_comments` 호출 → JSON 반환 |
| 3 | Instagram 토큰 유효 | MCP 서버 실행 → 계정 정보 조회 |
| 4 | Instagram 댓글 수집 | `get_media_comments` 호출 → JSON 반환 |
| 5 | API 할당량 확인 | Google Cloud Console → 할당량 대시보드 |
