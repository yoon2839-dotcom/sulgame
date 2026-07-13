# 짠! 술게임 아케이드 🍻

한국 술자리 게임 모음 웹앱. **단일 `index.html` 파일**로 동작하며 빌드 과정이 없다.

- **라이브**: GitHub Pages — `https://<owner>.github.io/sulgame/` (저장소 Settings → Pages에서 확인)
- **배포**: `main` 브랜치에 push하면 GitHub Pages가 ~1분 내 자동 반영
- **스택**: 순수 HTML/CSS/JS (프레임워크 없음) + CDN 라이브러리 2개 (PeerJS, qrcodejs)

## 구성: 게임 22종

### 📱 폰 하나로 같이하기 (13종) — 오프라인, 폰 1대를 돌려가며/같이 보며 플레이
| 게임 | 함수 진입점 | 비고 |
|---|---|---|
| 복불복 룰렛 | `openRoulette` | canvas 스핀, 참가자 2명+ 필요 |
| 벌칙 뽑기 | `openPenalty` | 카드 덱 |
| 업다운 | `openUpdown` | 1~50 숫자 맞추기 |
| 폭탄 돌리기 | `openBomb` | 랜덤 타이머 + 최소 들기 잠금 |
| 라이어 게임 | `openLiar` | 꾹 눌러 확인(hold-card), 3명+ |
| 진실게임 | `openTruth` | 질문 카드 |
| 진실 or 도전 | `openTod` | 맵기 3단계, 참가자/성별 지목 미션 |
| 초성 게임 | `openChoseong` | 랜덤 초성 2글자 |
| 손병호 게임 | `openSonbyeongho` | 맵기 3단계 + 손가락 현황판(참가자 등록 시) |
| 왕게임 | `openKing` | 비밀 번호 배정 |
| 스피드 퀴즈 | `openSpeed` | 이마 폰 + 타이머 |
| 이미지 게임 | `openImage` | "~할 것 같은 사람" 동시 지목 |
| 꽝 뽑기 | `openKkang` | 카드 뒤집기 복불복 |

### 🌐 각자 폰으로 접속 (9종) — PeerJS P2P 온라인, 방 코드/QR 입장
| 게임 | id | 최소 인원 | 방식 |
|---|---|---|---|
| 라이어 게임 | `liar` | 3 | 각자 폰에 제시어, 1명만 라이어 |
| 왕게임 | `king` | 3 | 각자 폰에 비밀 번호 |
| 지목 투표 | `vote` | 3 | 익명 투표 → 자동 집계 |
| 게임오브데스 | `god` | 3 | ☝️(1칸)/✌️(2칸) 비밀 지목 → 전원 폰 동시 릴레이 애니메이션 |
| 밸런스 투표 | `balance` | 2 | A/B 몰래 투표, 소수파 마시기 |
| 몰래 미션 | `mission` | 2 | 전원 다른 비밀 미션 배포 |
| 진실 or 도전 | `tod` | 2 | 차례제, 본인 폰에서 진실/도전×맵기 선택 → 카드 전원 공개, 이성 지목 |
| 나만 몰라 | `secret` | 3 | 뽑은 사람이 질문 카드를 누군가에게 전달 → **받은 사람만 내용을 못 봄** (전원 구경) → 🍺 마시고 공개 or 😎 패스 → **받은 사람이 다음 카드를 뽑는 체인 룰**. 2단계 pick(`secretTarget`→`secretChoice`) |
| 마피아 | `mafia` | 4 | 밤(마피아/의사/경찰 비밀 지목) ↔ 낮(처형 투표), 승리 판정 자동 |

## index.html 내부 구조

한 파일이지만 주석 배너(`/* ===== ... ===== */`, `<!-- ==== ... ==== -->`)로 구획돼 있다. 순서:

1. `<head>`: PeerJS + qrcodejs CDN, 전체 CSS (CSS 변수 `--neon`, `--card` 등 다크 네온 테마)
2. `<body>`: 화면당 `<section class="screen" id="...">` — `go(id)`로 전환 (`.active` 토글)
3. `<script>`:
   - **데이터 상수**: `PENALTIES`, `LIAR_WORDS`, `BALANCE_QS`, `TRUTH_QS`, `TOD_QS`(truth/dare × mild/medium/spicy), `SON_QS`, `KING_CMDS`, `SPEED_WORDS`, `IMAGE_QS`, `MISSIONS`, `CHOSEONG_SET`
   - **공통 유틸**: `$`(getElementById), `rand`, `vibrate`, `go`, `makeDeck`(셔플 덱 — 소진 전까지 무중복), `beep`(WebAudio 효과음), `attachHold`(꾹 눌러 보기)
   - **참가자**(오프라인용): `players` 배열 `{name, gender}` — localStorage `sulgame_players` 저장. 룰렛/라이어/왕게임/손병호/진실or도전에서 사용
   - **조사 처리**: `fixJosa` — 템플릿에 `(이/가)` `(와/과)` `(을/를)` `(은/는)` 쓰면 앞 글자 받침 보고 자동 선택. 지목 미션 문구는 `{target}` `{이성}` 플레이스홀더 사용
   - **오프라인 게임 로직들** (게임별 블록)
   - **온라인 방 (PeerJS)** — 아래 별도 설명
   - **초기화**: `renderPlayers()` + `?join=` URL 파라미터 처리(QR 입장)

## 온라인 아키텍처 (중요)

**스타 토폴로지, 방장(호스트) 권위 모델.** 방장 Peer id = `zzan-sulgame-v1-` + 4자리 코드. 게스트는 `new Peer()` 후 방장에 connect. 서버 없음 — PeerJS 공용 클라우드가 시그널링만 담당.

- 방장이 모든 상태를 소유: `roomMembers`(이름 배열, 방장이 [0]), `roomGenders`(이름→'m'/'f'/null), `pendVotes`, `maf`, `onTod`, `onSecret`
- **방장도 자기 화면은 `guestOnData()` 경로로 받는다** — `sendTo(name, obj)`가 자기 자신이면 로컬 디스패치, `sendAll` = broadcast + 로컬

### 메시지 프로토콜
| t | 방향 | 내용 |
|---|---|---|
| `join` | 게스트→방장 | `{name, gender}` 입장 요청 |
| `joined` | 방장→게스트 | 확정된 이름/코드 |
| `busy` | 방장→게스트 | 라운드 진행 중 입장 거절 |
| `members` | 방장→전원 | `{list, genders}` 명단 동기화 |
| `card` | 방장→개인 | 비밀 카드 (hold-card로 표시) |
| `pick` | 방장→개인 | 선택 요청 `{id, q, options, title}` — options는 문자열 또는 `{v, label}` |
| `picked` | 게스트→방장 | `{id, voter, pick}` — **방장은 voter 무시하고 `conn._name` 사용 (위조 방지)** |
| `result` / `wait` | 방장→전원/개인 | 결과(효과음O) / 대기(무음) 화면 |
| `godRun` | 방장→전원 | `{steps:[{name,nums}], n}` 릴레이 애니메이션 데이터 |
| `quitRound` | 게스트→방장 | ← 버튼으로 라운드 포기 |
| `lobby` | 방장→전원 | 전원 로비 복귀 |

### 투표 파이프라인 & 이탈 처리 (버그 나기 쉬운 부분)
- `startPick(id, q, options, voters, title)` → `pendVotes = {id, votes, voters}` → 전원 응답 시 `maybeFinishPick()`이 id별 집계 (`vote`/`balance`/`god`/`tod`)
- `hostVoterGone(name)` — 접속 끊김(`hostDrop`)과 라운드 포기(`quitRound`) 공통 처리:
  - `pendVotes.voters`에서 제거 후 완료 조건 재평가 (남은 사람만으로 집계)
  - tod: `onTod.order`에서 제거, 고르던 사람이면 다음 차례로, 2명 미만이면 라운드 종료
  - 마피아: `maf.alive` 갱신 + 밤 필요 액션(`maf.needed`) 재계산 + 승리 판정
- **라운드 중 신규 입장은 차단** (`pendVotes || maf || onTod` 가드 → busy)
- 게임오브데스 체인은 `Object.keys(votes)`(실제 투표자)만으로 구성 — live `roomMembers` 쓰면 안 됨

### 마피아 상태머신
`maf = {roles, alive, acts, execVotes, needed, round}` — 역할: mafia 1, doctor 1, police(5명+), 나머지 citizen. 밤(`mafNight` → kill/save/check 수집 → `mafMorning`) ↔ 낮(`mafVoteStart` → `mafExecute`) 반복, `mafWinCheck`가 종료 판정.

## 개발 & 테스트

```bash
# 로컬 서버 (아무 정적 서버나 됨)
npx http-server . -p 8643 -c-1
```

- **온라인 기능 혼자 테스트**: 브라우저 탭 2개로 같은 주소 열고 방 만들기/참가. 또는 콘솔에서 가짜 게스트 생성:
  ```js
  const p = new Peer();
  p.on('open', () => {
    const c = p.connect(PEER_PREFIX + roomCode, { reliable: true });
    c.on('open', () => c.send({ t: 'join', name: '테스트', gender: 'f' }));
    c.on('data', d => console.log('recv', d));
    // 응답: c.send({ t: 'picked', id: '...', voter: '테스트', pick: '...' })
  });
  ```
- 자동화 테스트/빌드/린트 없음. 수정 후 브라우저에서 직접 확인이 유일한 검증 수단
- 모바일 우선 (max-width 480px), 콘솔 에러 0 유지

## 작업 규칙 (Claude Code에게)

1. **단일 파일 유지** — 파일 분리/번들러/프레임워크 도입 금지. 사용자는 이 파일 하나를 카톡으로 공유하기도 함
2. **CDN 외 외부 의존성 추가 금지** — 오프라인 게임은 인터넷 없이 돌아가야 함
3. 새 온라인 게임 추가 시 체크리스트:
   - `ONLINE_GAMES`에 `{id, label, min, fn}` 등록 (홈 카드 순서와 맞추기)
   - 홈 온라인 그리드에 카드 추가 (`openOnline('id')`)
   - 라운드 상태를 쓰면 `backToRoom`/`leaveRoom`/`startOnlineGame`에서 초기화
   - **이탈 처리**: `hostVoterGone`에서 해당 게임의 완료 조건 재평가 필수
   - 방장 조작 버튼은 `sendAll`/`sendTo` 호출 **후** `$('onPlayCtrl').innerHTML`로 세팅 (로컬 렌더가 ctrl을 비우므로)
4. 사용자 대면 문구는 전부 한국어, 지목 문구는 `{target}`/`{이성}` + `(이/가)` 조사 패턴 사용
5. 벌칙/미션 수위: 가볍고 유쾌하게. 과음 조장 문구 금지 (물/음료 대체 안내 유지)
6. 배포 = `git push` (main). Pages 반영 ~1분

## 알려진 제약
- PeerJS 공용 브로커 사용 — 드물게 느리거나 실패 가능. TURN 서버 없어서 매우 제한적인 NAT에서는 연결 안 될 수 있음 (해결: LTE 전환)
- 방장이 나가면 방 소멸 (게스트에게 알림 후 홈으로)
- 라운드 진행 중 입장 불가 (의도된 설계)
