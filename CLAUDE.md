# CLAUDE.md

**먼저 README.md를 읽어라** — 게임 목록, index.html 내부 구조, 온라인(PeerJS) 프로토콜, 마피아 상태머신이 전부 거기 문서화되어 있다.

## 핵심 규칙 (요약)

- **단일 `index.html` 유지.** 파일 분리, 번들러, 프레임워크 도입 금지. 빌드 없음 — push가 곧 배포(GitHub Pages, ~1분).
- 외부 의존성은 CDN 2개(PeerJS, qrcodejs)뿐. 추가 금지 — 오프라인 게임은 인터넷 없이 돌아가야 한다.
- 사용자 대면 문구는 전부 **한국어**. 모바일 우선(max-width 480px), 다크 네온 테마(CSS 변수 사용).
- 지목 문구는 `{target}` `{이성}` 플레이스홀더 + `(이/가)` `(와/과)` 조사 패턴 (`fixJosa`가 받침 보고 자동 선택).
- 벌칙·미션 수위는 가볍고 유쾌하게. 과음 조장 금지 (물/음료 대체 안내 유지).

## 온라인 게임 수정 시 필수 체크리스트

1. `ONLINE_GAMES`에 `{id, label, min, fn}` 등록 + 홈 온라인 그리드에 카드 추가 (`openOnline('id')`)
2. 라운드 상태 변수를 만들면 `backToRoom` / `leaveRoom` / `startOnlineGame`에서 초기화
3. **이탈 처리**: `hostVoterGone(name)`에서 해당 게임의 완료 조건 재평가 (이거 빼먹으면 라운드가 영원히 안 끝나는 버그가 난다 — 과거에 실제로 났음)
4. 라운드 중 신규 입장 차단 가드(`pendVotes || maf || onTod || onSecret`)에 새 상태 포함
5. 방장 조작 버튼은 `sendAll`/`sendTo` 호출 **후** `$('onPlayCtrl').innerHTML` 세팅 (로컬 렌더가 ctrl을 비우기 때문)
6. `picked` 메시지의 신원은 `conn._name` 기준 (게스트가 보낸 `voter` 필드 신뢰 금지)

## 검증 방법

자동화 테스트 없음. 브라우저에서 직접 확인이 유일한 검증:
- 로컬 서버: `npx http-server . -p 8643 -c-1`
- 온라인 기능은 탭 2개로 방 만들기/참가, 또는 콘솔에서 가짜 게스트 생성 (스니펫은 README의 "개발 & 테스트" 참고)
- 수정 후 콘솔 에러 0 유지
