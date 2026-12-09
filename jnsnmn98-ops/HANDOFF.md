# HANDOFF

폰이나 클라우드에서 이어서 작업할 때 이 파일부터 읽는다. 작업을 마칠 때마다 갱신한다.

## 마지막 갱신
- 2026-12-09: 17번 영상 납품 검수에서 검사 결과가 나오면 화면이 옆으로 늘어나던 문제 고침(타임라인 말풍선이 숨겨진 채로 자리를 차지함 → 올렸을 때만 보이게, 긴 설명은 줄 바꿈, 끝 쪽 표시는 안쪽으로 펼침). 맥용·웹 모두, 공개 사이트 다시 배포.
- 2026-12-09: 17번 영상 납품 검수를 밝은 모드 기본으로 바꾸고 맨 위에 다크 모드 단추 추가(`public/theme.js`, 고른 모드는 브라우저에 기억, 인쇄는 늘 밝게). 맥용·웹 모두, 공개 사이트 다시 배포.
- 2026-12-09: 17번 영상 납품 검수의 바른 표기·금지어 칸을 "고객사가 준 표기·금지어 목록" 안에 접어 둠(목록이 있을 때만 펼침). 이름 표기 결과에 맞는 쪽 단추를 달아 누르면 바른 표기에 저장(맥은 프로젝트 파일, 웹은 브라우저). 웹 예시 단추가 저장한 목록을 지우던 문제 고침. 공개 사이트 다시 배포, 소개 글·첫 화면 사진·카드 17 갱신.
- 2026-12-09: 17번 영상 납품 검수에 "자동 실수 찾기·참고 의견·대사 인식" 추가. 바른 표기·금지어는 안 채워도 됨(목록에 걸리면 불합격, 알아서 찾은 오타·이름 표기·위험 표현은 주의). 첫 3초·흐름·행동 유도·자막과 대사 차이·말 빠르기는 '참고 의견'으로 따로. 대사는 맥은 faster-whisper small(uv), 웹은 브라우저 안 Whisper base + silero VAD로 받아 적고, Claude에는 사진과 글자만 보냄. 웹 서버에 `api/review.js` 추가(하루 30번·한 사람 8번은 그대로, `vdc:{날짜}:review:` 로 따로 셈). 대사 있는 새 예시 `code/web/public/sample2.mp4`(가상 헬스장, 정답 `code/samples/테스트2_정답.md`). 공개 사이트 다시 배포함. 소개 글·화면 사진 3장·새 사진 `screen-4-notes.webp`·카드 17 갱신. `lib/prompts.js`=`web/api/_prompts.js`, `lib/review.js`=`web/public/review.js` 는 똑같이 유지해야 함.
- 2026-12-09: 17번 프로젝트 "영상 납품 검수"를 저장소 첫 화면 맨 위 줄(16번 왼쪽)에 추가 (폴더 `17-영상-납품-검수/`, 카드 `assets/cards/17.webp`, 코드 `17-영상-납품-검수/code/`, 웹 체험판 코드 `code/web/`). 공개 사이트 https://video-delivery-check.vercel.app (Vercel 프로젝트 video-delivery-check, 키는 Vercel 환경 변수에만 있음). 하루 횟수는 워드·메일 도구와 같은 Upstash 저장소(mail-counter)에 `vdc:` 이름으로 셈 (2026-12-09 연결).
- 2026-12-08: 16번 워드·메일 자동화에 "촬영 일정 캘린더 초대(.ics) 함께 보내기" 추가. 코드(`16-워드-메일-자동화/code/`)와 README 갱신, 공개 사이트에도 배포함.
- 2026-12-08: 16번 프로젝트 "워드·메일 자동화"를 저장소 첫 화면 맨 위에 추가 (폴더 `16-워드-메일-자동화/`, 카드 `assets/cards/16.webp`, 코드 `16-워드-메일-자동화/code/`). 사용자 요청으로 readme.md 프로젝트 목록 맨 위에 넣음. 공개 사이트 https://word-mail-automation.vercel.app
- 날짜: 2026-11-04
- 근거: `claude-team-kit/`의 작업 기록(docs/ai-team/runs), 원본 폴더의 git 커밋 4개, 2026-11-03~04 보안 점검·복사·업로드 작업

## 프로젝트 목적
Claude Code 메인 대화를 총괄로 두고 업무팀 11개와 검수자 11개(서브에이전트)가 일하는 "AI 팀 키트"를 만들고, 그 팀으로 실제 결과물을 만든다. 결과물은 로지텍 입점 제안서다. 성수동 팝업스토어 입점 MD와 온라인 기획전 MD에게 보여 줄 웹 제안서와 슬라이드 덱을 만든다.

## 한 일 (날짜순)
| 날짜 | 작업 ID | 한 일 |
|---|---|---|
| 10/29 | R-01 | 팀 키트 문서와 실행 방법을 읽기 전용으로 조사 |
| 10/29 | R-02 | 조사에서 찾은 설정 문서 불일치 수정 |
| 10/29 | R-03 | 로지텍 입점 제안서 첫 시안 v0.1 (logitech.com/ko-kr 자료 기반) |
| 10/29 | R-04 | 외부 몰 구매자 리뷰 조사로 퍼소나·여정 보강 |
| 10/29 | R-05 | 제안서 v0.2 (Codex로 작업) |
| 10/29 | R-06 | UI 개선 v0.3 (모션, 그래프, 반응형) |
| 10/29 | R-07 | Best Buy 리뷰 24건 추가 조사, v0.4 |
| 10/29 | R-08 | 애플 홈페이지 참고 UI 개편, "한눈에" 섹션 |
| 10/29 | R-09 | 히어로·카테고리 클릭 이동, 카테고리 목록, v0.7 (제품 24개, 리뷰 118건) |
| 10/30 | R-10 | 슬라이드 덱 v1.1 10장 (Paperlogy 폰트) |
| 10/30 | R-11 | 최종 덱 deck-final.html v3.0 (ORBIT 컨셉 15장). 개발 도중 사용자가 중단 |
| 10/31 | - | 서브에이전트 정의 묶음(subagent-definitions.zip) |
| 11/01 | - | 입점 제안 덱 스킬(brand-entry-proposal-deck) |
| 11/03 | - | daejeon_01 Fork를 내려받고 공개 전 보안 점검 (비밀번호·키·연락처 없음) |
| 11/04 | - | daejeon_01에 CLAUDE.md, .gitignore를 만들고 이 폴더에 claude-team-kit 복사 (개인 사진 1장과 .git 제외) |
| 11/04 | - | 복사본에서 배틀로얄 게임(battle-royale 폴더, 작업 기록 R-12) 삭제. 원본 폴더에는 남아 있음 |
| 11/04 | - | 민감정보 재검사 후 첫 커밋, 내 Fork에 업로드 |
| 11/04 | - | 카드뉴스 3개 @trend.zip.kr_ 업로드: 롤 26.22 협곡(DfT3TSWmGsk), 발로란트 13.09(DfT3hQeGOvd), 배그 44.1(DfT3uYhmONF). `game` 템플릿, 공식 이미지. 배그는 KRAFTON 이미지 위험 감수 결정(사용자). 아직 커밋 안 함 |
| 12/04 | - | 첫 화면 `readme.md`를 포트폴리오로 바꿈(원본 안내문은 맨 아래 접기 안에 그대로). 루트에 `assets/`(배너·카드)와 프로젝트 폴더 10개(01~10) 추가. 사용자 확인 전이라 아직 커밋 안 함 |
| 12/07 | - | 11번 프로젝트 추가: `11-존슨빌-브랏-광고/`(41초 광고 영상 v14, 장면 3장, 움직이는 미리보기, 소개 README), 카드 `assets/cards/11.webp`, 단추 `assets/btn/video.webp`, 배너를 '11개'로 다시 만듦, `readme.md`에 11번 카드. 카드·배너는 12/04에 쓴 build.cjs·banner.cjs를 고쳐 같은 모양으로 만듦 |
| 12/07 | - | 12~14번 추가: 2025년 유튜브 모션그래픽 3편(WISE STORE 앱 광고 7v-jHQIdMHA, 청년도전지원사업 rbkrOSu-d04, 소방 시민안전 공모전 _DnkUpwv-oU, 모두 일부 공개). 폴더마다 유튜브 썸네일과 소개 README, 카드 12~14, 단추 `assets/btn/yt.webp`, 배너를 '11개 + 영상 3편'으로 다시 만듦. 원본 영상 파일은 없어 유튜브 링크만 |
| 12/07 | - | 15번 추가: 종이의 집 오프닝(방송CG 타이틀오프닝, -HqFn5ehohw, 50초, 일부 공개). 썸네일 위쪽 검은 띠 10px을 잘라 씀. 배너를 '11개 + 영상 4편'으로, 카드 아래 '개인 작업 · 넷플릭스와 무관' |
| 12/07 | - | 순서와 번호를 새로 매김(사용자 요청 '영상 맨 위, 게임 맨 밑'): 영상 01~05(존슨빌·WISE STORE·청년도전·소방·종이의 집) → 06~12(작업실·한끗·에이전트 팀·메디큐브·스너글·ORBIT·블로그 카드뉴스) → 게임 13~15(SCRAPSHOT·퇴마무쌍·등불지기). 폴더 이름도 바꿈(git mv), 카드 15장 다시 그림, 배너 분류 줄 고침. 위 기록의 폴더 번호는 바꾸기 전 번호 |
| 12/07 | - | 12번 블로그·카드뉴스 카드 그림을 라네즈·샤넬 N°5·로지텍 표지 3장으로 바꿈(예전 b급밈 표지 뺌). 11번 ORBIT을 새 웹 제안서 주소(Netlify, ?channel=popup#slide-1)로 바꾸고 카드·소개 글·장면 5장을 새 화면으로 다시 캡처, 단추를 '열기'로 |
| 12/07 | - | 14번 퇴마무쌍 카드·소개 글 화면 4장을 최신판(~/Desktop/서바이벌, 12/07)으로 다시 캡처(빈 저장으로 연 화면). 소개 글의 만든 때 ~12-07, 업적 164→262 |

## 현재 진행 상태
### 끝난 것
- AI 팀 키트: 에이전트 22개, 정책 문서, 기록 템플릿
- 로지텍 웹 제안서 v0.7 (`proposal/index.html`)
- 슬라이드 덱 v1.1 (`proposal/deck.html`). 단 2차 QA와 최종 감사는 하지 않았다
- 입점 제안 덱 스킬
- daejeon_01로 복사, 공개 전 보안 점검, 내 Fork에 업로드

### 하는 중
- 최종 덱 `proposal/deck-final.html`: 요청 11개를 반영한 코드가 있지만 개발이 중단된 시점의 저장본이다. 개발 결과 보고, 검수, QA, 최종 감사를 거치지 않았다

### 아직 안 한 것
- 제안 대상 운영사·몰 확정
- 외부 전달 전 법무 확인
- 사내 매출·VOC 자료 반영 (자료 없음)

## 다음에 할 일 (우선순위)
1. `deck-final.html` 화면 확인 → 개발 검수·QA → 수정 → 최종 감사
2. 제안 대상 운영사·몰 확정
3. 외부 전달 전 법무 확인
4. 작업을 마칠 때마다 민감정보 검사 → 커밋 → 내 Fork에 push (사용자 승인 후)
5. `deck.html` v1.1의 2차 QA·최종 감사를 할지, 최종본을 deck-final로 정리할지 결정

## 지켜야 할 규칙
### 저장소 규칙 (daejeon_01/CLAUDE.md)
- 이 저장소는 Public이라서 누구나 볼 수 있다.
- 비밀번호, API 키, 토큰, .env, 개인정보, 고객 자료는 어떤 파일에도 쓰거나 커밋하지 않는다.
- 작업은 `jnsnmn98-ops/` 안에서만 한다.
- 커밋과 push 전에 민감정보가 없는지 먼저 검사해서 보고한다.
- 작업을 마치면 이 HANDOFF.md를 갱신한다.

### 말투와 형식 (claude-team-kit/CLAUDE.md)
- 모르는 것은 미확인이라고 쓴다. 사실, 추론, 제안, 가정, 미확인, 상충을 구분한다.
- 출처, 수치, 인용, 실행 로그를 지어내지 않는다. 하지 않은 확인을 했다고 쓰지 않는다.
- 작업마다 `docs/ai-team/runs/<작업ID>/`에 브리프, 근거, 검수, 결정 기록을 남긴다. 템플릿은 `docs/ai-team/templates/`에 있다.
- 최종 보고는 완료한 내용 / 실제 검증과 근거 / 미확인·미검증 / 남은 문제 / 필요한 결정 / 결과물 순서로 쓴다.
- 제안서 폰트는 Paperlogy. 우주 테마, 그라데이션, 장 전환 모션 등 사용자 지정 사항은 `.claude/skills/brand-entry-proposal-deck/references/logitech-project.md`에 있다.

### 건드리면 안 되는 파일
- `daejeon_01/readme.md` (원본 저장소의 안내문)
- daejeon_01 안의 다른 사람 폴더
- `proposal/deck-v2.0.html` (사용자가 준 베이스, 수정 금지로 보존)
- 원본 작업 폴더 `~/Desktop/claude-team-kit` (복사본에서만 작업)
- `dotonbori_deer.jpg`는 올리지 않는다 (.gitignore에 있음)

## 파일별 역할
| 위치 | 역할 |
|---|---|
| `HANDOFF.md` | 이 인수인계 문서 |
| `README.md` | 프로젝트 짧은 소개 |
| `claude-team-kit/CLAUDE.md` | AI 팀 공통 지침 (사실성 원칙, 운영 순서) |
| `claude-team-kit/README.md` | 팀 키트 설치와 사용 방법 |
| `claude-team-kit/VERIFICATION.md` | 에이전트 정의 22개 점검 결과 |
| `claude-team-kit/CONTINUE-PROMPT.txt`, `README-CONTINUE.txt`, `WINDOWS-START.txt` | 다른 컴퓨터에서 제안서 작업을 이어갈 때의 안내 (예전 버전 기준) |
| `claude-team-kit/.claude/agents/` | 업무팀 11개 + 검수자 11개 정의 |
| `claude-team-kit/.claude/skills/brand-entry-proposal-deck/` | 입점 제안 덱 스킬과 로지텍 프로젝트 현황 |
| `claude-team-kit/.claude/launch.json` | 원본 컴퓨터 전용 미리보기 서버 설정 |
| `claude-team-kit/docs/ai-team/*.md` | 조직표, 근거·검수 정책, 작업 흐름 |
| `claude-team-kit/docs/ai-team/templates/` | 작업 기록 양식 6개 |
| `claude-team-kit/docs/ai-team/runs/` | 작업 기록 R-01 ~ R-11 |
| `claude-team-kit/proposal/index.html` | 웹 제안서 v0.7 |
| `claude-team-kit/proposal/deck.html` | 슬라이드 덱 v1.1 |
| `claude-team-kit/proposal/deck-v2.0.html` | 사용자가 준 덱 베이스 (보존) |
| `claude-team-kit/proposal/deck-final.html` | 최종 덱 v3.0 (검수 전) |
| `claude-team-kit/proposal/catalog.json`, `reviews.json` | 제품 카탈로그와 리뷰 원자료 |
| `claude-team-kit/*.zip`, `*.skill` | 덱 v1.1 묶음, 에이전트 정의 묶음, 스킬 묶음 |
