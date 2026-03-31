디스코드/슬랙 채널에서 유튜브 댓글 분석을 실행합니다. (/channel-analyze)

아래 문서들을 읽고 실행하세요:
1. `.claude/skills/channel-analyze/SKILL.md` — 채널 연동 분석 스킬 (실행 흐름 + 메시지 포맷)
2. `CLAUDE.md` — 전체 아키텍처 + 스텝별 체크리스트
3. `.claude/skills/comment-analyzer/SKILL.md` — 기존 분석 스킬 (Python 코드)

## 실행 모드

### 모드 A: 디스코드/슬랙 메시지로 트리거된 경우
- 메시지에서 YouTube URL 추출 (없으면 기본 채널 전체 분석)
- 중간 확인(OK) 없이 Step 1~7 자동 실행
- 결과를 3개 메시지로 분할하여 채널에 전송
- 진행 상황은 edit_message로 업데이트

### 모드 B: CLI에서 직접 호출한 경우 (/channel-analyze)
- 사용자에게 질문:
  ```
  📡 채널 연동 댓글 분석기입니다.
  분석 결과를 어디로 보낼까요?

  1. Discord (채널 ID 입력)
  2. Slack (채널명 입력)
  3. 둘 다
  ```
- 분석 대상 URL 또는 기본 채널 확인
- 분석 실행 후 선택한 채널로 결과 전송

## 메시지 포맷

결과는 3개 메시지로 분할 전송 (Discord 2000자 / Slack 4000자 제한):
1. **분석 요약**: 감성 점수 + 카테고리 비율 + 키워드
2. **긴급 대응 + 인사이트**: 긴급 댓글 + 강화/개선 포인트
3. **채널 전략**: 콘텐츠 제안 + 액션 아이템 + KPI

상세 포맷은 `.claude/skills/channel-analyze/SKILL.md` > 7단계: 결과 전송 참조.

## 규칙
- 채널 트리거 시 중간 OK 대기 없이 자동 실행
- 진행 상황을 edit_message로 실시간 업데이트
- 최종 결과는 반드시 새 메시지(reply/send_message)로 전송 (push 알림)
- 모더레이션 채널은 send_draft로 관리자 검토 후 전송
- 에러 시 채널에 에러 메시지 전송 + react(❌)
- 파일 산출물은 기존과 동일하게 output/ 폴더에 저장
