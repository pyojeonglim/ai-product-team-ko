# 🛡️ AI가 짠 코드도 믿고 출시하는 법 — 기획 리뷰·QA·버그 리뷰·PR까지 한 번에 (gstack 한국어판)

한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [garrytan/gstack](https://github.com/garrytan/gstack) (License: MIT) — 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

**gstack: 에이전트가 쓴 코드를 믿고 출시하세요.** 막는 버그를 잡아내는 리뷰, 파괴적인 명령을 잡는 가드, 스스로 증거를 들고 오는 PR. gstack은 같은 모델이 gstack 없이 돌 때와 공개적으로 비교 시험하고, 지는 스킬은 삭제합니다.

## 3초 훅 (빠른 요약)

- **무엇인가요?** Claude Code, Codex CLI(`$` 멘션), 다른 코딩 에이전트 안에 슬래시 명령 **역할**을 심는 스킬 팩입니다. `/office-hours`는 아이디어에 반박하고, `/review`는 diff에서 프로덕션 버그를 잡고, `/qa`는 진짜 브라우저로 테스트하고, `/gstack-ship`은 리뷰 패널·테스트·PR 생성을 한 번에 돌립니다.
- **3초 시작:** 로컬 diff가 있으면 `/review`, PR을 낼 준비가 됐으면 `/gstack-ship`을 치면 됩니다.
- **3초 설치 (Claude Code)** — 아래 `./setup`이 Core-10 스킬과 훅을 깔아 줍니다:

  ```bash
  git clone --single-branch --depth 1 https://github.com/pyojeonglim/ai-product-team-ko.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
  ```
- **한국어판 안내:** README와 루트 라우터 `SKILL.md`, 핵심 `/review` 스킬 문서를 한국어로 번역했습니다. 원문은 각각 `README.en.md`, `SKILL.en.md`에 보존했습니다. 나머지 하위 스킬·스크립트·문서는 원본 그대로이며, 자동 생성되는 스킬 본문의 토큰·명령은 원본과 동일하게 유지했습니다.

---

원문 소개: gstack은 Claude Code, Codex CLI(`$` 멘션), 다른 코딩 에이전트 안에서 슬래시 명령 역할을 제공합니다: `/office-hours`는 아이디어에 반박하고, `/review`는 diff의 프로덕션 버그를 잡고, `/qa`는 실제 브라우저로 테스트하고, `/gstack-ship`은 리뷰 패널·테스트·PR 생성을 실행합니다.

로컬 diff가 있으면 `/review`로 시작하고, PR을 열 준비가 되면 `/gstack-ship`을 실행하세요. 무료 MIT 라이선스, [Y Combinator](https://www.ycombinator.com/) 사장 겸 CEO [Garry Tan](https://x.com/garrytan)이 매일 쓰려고 만든 도구입니다.

**다음에 읽을 것:** [모든 평가, 승리와 패배](https://github.com/garrytan/gstack-evals) · [4주 팩토리 감사(PR 4,552개)](docs/research/2026-12-four-week-factory-audit.md) · [한 사람의 에이전트 크루가 14일에 PR 197개를 머지한 방법, 그리고 그 숫자가 숨기는 것](capy/README.md) · [왜 gstack인가](docs/why-gstack.md)

## 측정 결과

- **`/gstack-ship` 리뷰 패널은 심어 둔 버그의 78.9%를 잡았고, Claude Opus 5.5에서 평범한 1회 읽기는 42.2%였다(2026-11-23).** 심어 둔 버그가 있는 실제 gstack PR 30개(각 3회, 팔당 90회)에서 `/gstack-ship` 1차 리뷰 패널은 Opus 5.5에서 90개 중 71개(78.9%)를 잡았고, 평범한 리뷰 프롬프트 하나는 90개 중 38개(42.2%)였다(+36.7%p, 95% 범위 +24.6~+48.7), 비용은 실행당 $1.60 대 $0.66(약 2.4배). GPT-6.2 Sol에서는 패널이 90개 중 58개(64.4%), 평범한 1회 읽기는 46개(51.1%)(+13.3%p, 95% 범위 −2.0~+28.7, 0을 가로지름), 실행당 $1.19 대 $0.50(약 2.4배). 평범한 2회 읽기에 2차 모델 리뷰어만 더하면 Opus 5.5에서 +14.4%p(+5.9~+23.0), Sol에서 +10.0%p(+1.8~+18.2). 주의: 사전 등록 1차 시험(2026-11-22)은 패널을 평범한 2회 읽기+2차 모델 리뷰어와 비교했다(Opus 5.5 74.4%, 실행당 $1.61; Sol 62.2%, $1.41) — 어느 모델도 "더 나쁘지 않음" 기준을 넘지 못했고 패널이 그 대체를 이겼다는 증거도 없었다(바꿔 써도 돈은 안 아낀다). 심은 버그 포착률은 사전 등록된 결정적 규칙에서 나왔다; 심지 않은 추가 발견은 모델 심판이 보정 기준을 못 넘어 점수화되지 않았다. 심은 버그는 gstack PR에서 나왔고, 동결된 GitHub 가져오기 규칙이 Sol 평범 읽기 180회 중 36회를 0으로 만들었다. 별도로 2026-12-14 GPT-6.3 Astra와 Codex CLI로 보정 선택 작업 12개(실제 시도 32회) Stage-0 포화 확인에서, 평범한 Astra가 v1.111.1.0 출시 워크플로와 12/12 결과를 맞췄고 전체 워크플로는 API 비용 7.43~10.99배, 실제 시간 3.85~5.41배를 썼다(깔끔한 배달 두 층에서 증분 API 지출의 93.6~95.9%가 깔끔한 배달에서 발생; 한 모델과 더 오래된 리비전의 포화 작업에서의 타당성 중단이지 통계적 동등성 증명이 아니며, 더 새 리비전과 Claude/Gemini 모델은 거기서 시험되지 않았다). ([결과](docs/evals/ship-panel-plain-reads-results.md) · [사전 등록](docs/evals/ship-panel-plain-reads-prereg.md) · [12-14 Stage-0 중단](https://github.com/garrytan/gstack-evals/blob/6f24b9b2f5d125ad78b54bafe1bb95af14c538b9/wiki/board/2026-12-14-shipping-eff-stage0-overhead-stop.md))
- **가드는 파괴적인 명령의 98.1%를 잡았다(2026-11-21).** 에이전트가 실행한 Bash 명령 254,322개를 재생하자 v1.102.1.0의 가드가 파괴적 명령 948개 중 930개를 잡았고(95% 범위 97.0~98.8%), 무해한 명령 253,084개 중 981개에 묻거나 차단했다(0.39%). 주의: 탐색적 재생이고, 파괴적 호출의 98%는 Terminal-Bench 2 컨테이너 시스템 관리 작업에서 나왔으며, 헤드리스 실행에서는 확인 프롬프트가 경고가 되고 하드 블록만 여전히 에이전트를 멈춘다. ([재생](https://github.com/garrytan/gstack-evals/blob/main/wiki/board/2026-11-21-geva-560-destructive-guard-before-after/README.md) · [개수 검증](https://github.com/garrytan/gstack-evals/blob/main/wiki/board/2026-11-22-geva-560-destructive-guard-counts-correction/README.md))
- **보정된 `/review --army`(멀티 에이전트 전문가 모드)는 봉인된 헬드아웃 PR 30개 중 10개에서 막는 버그를 잡았고, 두 번 훑는 평범한 Claude Opus 5.5는 30개 중 0개였다(2026-12-05).** 새 봉인 gstack PR 30개(±25줄 안에서 PR별 블로킹 정밀도 ≥50%로 결정적 등급)에서 보정된 `/review --army`(`#5069`+`#5088`, 커밋 `679b8829215f`, `--no-voice`, PR당 전문가 3.67명)는 33.33%(10/30)를 기록했고 평범 Opus 2회는 0.00%(0/30)(+33.33%p, 95% 범위 +16.67~+50.00, p=0.00199; F1 31.33% 대 0.00%), 측정 API 비용은 PR당 $2.95 대 $1.17(정산 $1.26), 이전 12-03 리디자인보다 짝지은 비용 19.5% 낮음($2.92 대 $3.63, n=29). 주의: 이 실행은 12-09 `#5231`이 단독 `/review`를 린 단일 패스 인라인 기본값(기본 서브에이전트 0)으로 바꾸기 전의 `/review --army`를 측정했고, 그 새 기본값은 Opus 5.5나 Gemini 4 Neon에서 30개 PR 헬드아웃 확인을 아직 마치지 못했다; 자동 오탐 블로커는 PR당 0.63으로 늘었고(30개 중 19개 미일치, 마이크로 정밀도 36.7%) 평범은 0.03, 이전 리디자인은 0.20이었다; PR 30개 모두 `garrytan/gstack`에서 나왔고(30개 중 19개가 번들과 막는 파일 겹침, 다만 감사한 도구 호출 4,815개 중 권한 없는 파일을 로드한 것은 0이었고 겹침 0인 PR 11개는 36.36%), 일치 판정은 의미 검증이 아니라 결정적 심각도/경로/±25줄이고, `--no-voice`는 단독 `/review`의 2차 모델 실행을 다시 측정하지 않았다. ([12-05 결과](https://github.com/garrytan/gstack-evals/blob/fe84a7ba84aa23536609fe30ac16c8a4c0ba2889/wiki/board/2026-12-05-review-5088-heldout-confirmation-results/README.md) · [결과 표](https://github.com/garrytan/gstack-evals#results-at-a-glance))
- **이전 `/review` 기준선(2026-11-04; 후속 파일럿 2026-11-27):** 알려진 블로킹 버그 42개를 각각 두 번 리뷰한 경우, 이전 전체 절차는 84번 중 22번(26.2%)을 블로킹으로 표시했고 평범한 Opus 5.5는 84번 중 3번(3.6%)이었다(+22.6%p, 95% 범위 +11.0~+33.7). 주의: 42개 버그 중 41개가 gstack 가족 리뷰에서 나왔고(홈그라운드 편향), 66세션 중 42세션은 정지 훅이 막은 뒤에야 전문가를 돌렸고, 세션당 비용은 8.9배였고, 심판은 사람이 아니라 다른 모델로 교차 확인했으며, 11-27 파일럿은 전체 순서 완주 20개 중 0개를 찾았고 12-01~05 리디자인과 위 보정 전에 2차 모델 리뷰어를 건너뛰었다. ([11-04 결과](https://github.com/garrytan/gstack-evals/blob/917d212e1b5ea6d55d3c9e1d45220c5e0d3bd6b0/wiki/board/2026-11-04-geva-281-r2-after-pin-results-home-field.md) · [이전 확인 결과](https://github.com/garrytan/gstack-evals#earlier-independently-checked-results) · [11-27 파일럿](https://github.com/garrytan/gstack-evals/blob/main/wiki/board/2026-11-27-geva-590-review-models-results/README.md))

*측정 기준 시점: 2026년 12월 실행은 수동 Core-10 설치를 다시 측정했고([12-02 Opus 5.5 버그 수정 확인](https://github.com/garrytan/gstack-evals/blob/072f8f40fcb88a6980d2ec55bc278adc221a39cd/wiki/board/2026-12-02-core10-h124-bugfix-confirmation-results/README.md): 진 훅을 빼고 82/120 Core-10 대 83/120 평범; [12-12 GPT-6.3 Astra](https://github.com/garrytan/gstack-evals/blob/7bbc62e58fa9baabd2c2e45e039815c6f22d6e65/wiki/board/2026-12-12-astra63-coding-and-review-results.md): 수동 코딩 53/117 대 51/117, 활성 `/review`는 불완전하며 오탐 블로커 PR당 5.27 대 1.20) 위의 12-05 보정 `/review --army` 확인을 반영했다. 세어 본 헬드아웃 스위트에서 아직 다시 측정하지 않은 것: 12-09 린 단일 패스 인라인 `/review` 기본값(기본 서브에이전트 0, Opus 5.5나 Gemini 4 Neon에서 30개 PR 헬드아웃 확인 없음), 단독 `/review` 2차 모델 실행(12-05는 `--no-voice`), 현재 `/gstack-ship` 수렴 리뷰 라운드 로직(11-23 패널 시험과 12-14 `v1.111.1.0` Stage-0 중단은 현재 `main`보다 앞선 것).*

**지는 것은 삭제합니다.** `/investigate`는 통제된 평가에서 측정 가능한 이득이 없어 제거했고, `/cso`는 "이 저장소 보안 문제 감사해"라는 평범한 요청이 세 번 시도에서 더 많은 실제 보안 권고를 지목해 제거했습니다. 숫자와 대안은 [컷 목록](docs/cut-skills.md), 모든 평가 계획과 결과는 [gstack-evals](https://github.com/garrytan/gstack-evals)에서 보세요.

## 동작 방식

![데모 결제 앱에서 실제 /qa, /review, /gstack-ship 실행 산출물로 만든 64초 스토리보드.](docs/images/hero-loop.gif)

*실제 실행 산출물로 만든 64초 스토리보드: `/qa`가 브라우저 버그를 재현·수정하고, `/review`가 2차 모델과 배당 레이스를 표시하고, `/gstack-ship`이 검사 기록과 함께 PR을 엽니다 ([스토리보드와 원본](docs/hero/README.md)).*

![gstack 루프: /office-hours가 설계 문서를 쓰고, /autoplan이 계획을 리뷰하고, 에이전트가 만들고, /review가 막는 버그를 표시하고, /qa가 버그를 재현·수정하고, /gstack-ship이 무엇을 확인했는지 보여 주는 PR을 엽니다. Claude Code에서는 가드가 셸 명령을 확인합니다.](docs/images/gstack-loop.svg)

새 아이디어에서 시작하는 예시 세션(발췌):

```
You:    I want to build a daily briefing app for my calendar.
You:    /office-hours
Claude: I'm going to push back on the framing. What you described is a
        personal chief of staff, not a briefing app.
        [challenges your premises, writes a design doc the next skills read]
You:    /autoplan
        [CEO, design and eng reviews of the plan; asks you only taste calls]
You:    Approve plan. Build it.
You:    /review
        [AUTO-FIXED] 2 issues. [ASK] Race condition → you approve the fix.
You:    /qa https://staging.myapp.com
        [opens a real browser, reproduces a bug, fixes it, adds a test]
You:    /gstack-ship
        Tests: 42 → 51 (+9 new). PR opened with the tests and review results.
```

## 설치

**[Capy](https://capy.ai)에서:** 새 스레드를 열고 이렇게 말하세요:

```text
Install gstack from https://github.com/garrytan/gstack
```

**[Claude Code](https://docs.anthropic.com/en/docs/claude-code) 또는 Codex CLI에서:** 에이전트를 열고 이렇게 말하세요:

```text
Install gstack from https://github.com/garrytan/gstack
```

[Git](https://git-scm.com/)과 [Bun](https://bun.sh/)이 필요하고, Windows에서는 [Node.js](https://nodejs.org/)도 필요합니다(macOS에서는 선택적 [Aside](https://aside.com) 브라우저). [설치 세부](docs/install.md) · [다른 에이전트](docs/hosts.md) · [Capy 팩토리](capy/README.md) · [삭제](docs/uninstall.md).

<details>
<summary>수동 설치, 옵션, 설정이 바꾸는 것</summary>

**`Install gstack from https://github.com/garrytan/gstack`을 실행하는 AI 에이전트용:**
- **Capy:** `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git /tmp/gstack-bootstrap && bash /tmp/gstack-bootstrap/capy/bootstrap.sh` (비대화형; Drive 자동 감지, `preferences.yaml` 덮어쓰지 않고 `capy/skill/gstack/` 설치, 안전한 ask-before-merge `AGENTS.md` 로더 작성, `gstack: ok` 확인).
- **Claude Code:** `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup` (Bun이 없거나 1.3.3 미만이면 비대화형 셸에서 `--yes` 전달).
- **OpenAI Codex CLI:** `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/gstack && cd ~/gstack && ./setup --host codex` (Claude Code에 이미 설치됐으면 `~/.claude/skills/gstack/setup --host codex`), 그다음 `$review`, `$gstack-ship`, `$office-hours`처럼 `$` 멘션으로 스킬 호출.

**요구사항:** [Git](https://git-scm.com/)과 [Bun](https://bun.sh/) v1.4.2+ (Windows는 [Node.js](https://nodejs.org/) 추가). 설정은 1.3.3보다 오래된 Bun을 거부하고, `--yes`를 넘기거나 `GSTACK_INSTALL_BUN=1`을 설정하거나 대화형 프롬프트를 확인하면 없거나 1.3.3 미만일 때 체크섬 검증된 고정 빌드를 자동 설치합니다.

**Claude Code (수동 셸 또는 플러그인):**

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
```

또는 `/plugin marketplace add garrytan/gstack`과 `/plugin install gstack@gstack`으로 [Claude Code 플러그인](docs/claude-plugin.md)을 추가하고(Claude Code 2.1.275+에서는 `/plugin install gstack --marketplace garrytan/gstack`), Claude Code 안에서 `/gstack:gstack-setup`을 실행해 gstack을 클론하고 컴파일 도구를 빌드하세요.

**OpenAI Codex CLI (전체 지원):**

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/gstack && cd ~/gstack && ./setup --host codex
```

Claude Code에 이미 설치했나요? 대신 `~/.claude/skills/gstack/setup --host codex`를 실행하세요. 다른 에이전트는 [docs/hosts.md](docs/hosts.md)에 있습니다.

**Capy (소프트웨어 팩토리 — 원샷 부트스트래퍼):**

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git /tmp/gstack-bootstrap && bash /tmp/gstack-bootstrap/capy/bootstrap.sh
```

Capy Drive(`~/.capy/drive/user-*/`; 조직 Drive는 `--scope org`, 또는 `--drive <path>`)를 자동 감지하고, 기존 `preferences.yaml`을 덮어쓰지 않고 `<drive>/skills/gstack/`에 `capy/skill/gstack/`을 설치하고, 멱등 시작용 `AGENTS.md` 로더를 씁니다(기본은 안전한 ask-before-merge, `--merge-on-green`으로 자율 머지 옵트인). `install.sh`를 실행해 현재 머신에서 `gstack: ok`를 확인합니다. 전체 팩토리 안내: [capy/README.md](capy/README.md) · [crew/docs/recommended-harness.md](crew/docs/recommended-harness.md).

**`./setup`이 내 컴퓨터에 바꾸는 것:**
- **기본 연결 스킬:** Core-10 스킬(`/office-hours`, `/autoplan`, `/plan-ceo-review`, `/plan-eng-review`, `/review`, `/qa`, `/gstack-ship`, `/careful`, `/freeze`, `/unfreeze`)과 `/gstack-upgrade`를 `~/.claude/skills/`에 연결하고, `~/.claude/skills/gstack/` 안에서 로컬 도구를 컴파일합니다. 옵트인 팩은 언제든 `~/.claude/skills/gstack/setup --pack <name>` 또는 `--pack full`로 추가([팩](docs/skills.md#default-install-core-10-and-opt-in-packs)).
- **가벼운 발자국:** Core-10은 현재 세션 시작에 수동 프런트매터 약 2,207토큰을 로드합니다(`/gstack-upgrade` 포함 약 2,281토큰; 제공되는 최상위 스킬 67개 전부보다 수동 오버헤드 75% 감소; CI 확인 표는 [docs/context-bill.md](docs/context-bill.md)).
- **기본 등록 훅:** `~/.claude/settings.json`에 훅 둘을 비대화형으로 추가합니다 — 파괴적 명령 가드(Bash/PowerShell `PreToolUse`)와 세션 타임라인 정리(`Stop`, fail-open) — 그리고 터미널에서 `/plan-tune`의 AskUserQuestion 훅 셋을 대화형으로 묻습니다(비대화형 옵트인 `--plan-tune-hooks`, 건너뛰기 `--no-plan-tune-hooks`; `--team`은 `SessionStart` 자동 업데이트 훅도 추가). 선택 훅은 옵트인하지 않으면 기본 꺼짐: `--skill-contracts`(계약 스킬이 필수 출력 없이 멈추면 한 번 막는 `Stop`; `gstack-skill-contract check`는 오프라인에서도 동작), `--skill-routing`(`UserPromptSubmit`), `--ceo-review-gate`, `--autoplan-gate`. 기본 훅은 `--no-destructive-guard` 또는 `--no-timeline-stop-hook`으로 끕니다([훅 참고](docs/skill-routing-and-contracts.md)).

옵트인 `browser` 팩을 설치하면(`~/.claude/skills/gstack/setup --add-include browse`, 또는 활성 팩 목록을 정하려면 `~/.claude/skills/gstack/setup --pack browser`), 프로젝트의 `CLAUDE.md`에 브라우징 규칙을 추가하세요:

```
## gstack
Use /browse from gstack for all web browsing. Never use mcp__claude-in-chrome__* tools.
```

새 설치는 `stable`을 따릅니다. 팀 모드, 채널, 플랫폼 메모, 훅 세부는 [docs/install.md](docs/install.md), 삭제는 [docs/uninstall.md](docs/uninstall.md)에 있습니다.

</details>

## 네 개의 스킬로 시작하기

**이미 있는 diff에서 먼저 써 보세요:** 로컬 변경이 있는 브랜치를 열고 아무것도 푸시하지 않은 채 `/review`(Codex CLI에서는 `$review`)를 실행하세요. 푸시하고 PR을 열 준비가 되면 `/gstack-ship`(`$gstack-ship`)을 실행하세요. 다른 호스트의 CLI(Codex 또는 Claude Code)가 로그인되어 있고 외부 리뷰가 켜져 있으면 2차 모델 리뷰가 자동으로 돌고([개인정보](docs/privacy.md)), 아니면 단일 모델로 떨어집니다.

| 스킬 | 하는 일 |
|-------|--------------|
| `/review` | 기존 diff는 여기서 시작. CI는 통과하지만 프로덕션을 깨는 버그를 찾아 읽고, 뻔한 것은 고치고, 나머지는 묻습니다. |
| `/gstack-ship` | 테스트, 멀티 리뷰어 패널(설정되면 2차 모델 포함), 문서 확인을 돌린 뒤 무엇을 확인했는지 본문에 보여 주는 PR을 엽니다. |
| `/qa` | 사이트, API, CLI, 잡, 웹훅을 테스트합니다. 버그를 재현하고 원인을 고치고 가능하면 회귀 테스트를 더하고 재검증합니다. |
| `/office-hours` | 새 아이디어는 여기서 시작. 코드를 쓰기 전에 프레이밍에 반박하고 다른 스킬이 읽는 설계 문서를 씁니다. |

여기까지 해 보세요. 맞는지 알게 됩니다.

옵트인 [PR 영수증 푸터](docs/pr-receipt.md)(`~/.claude/skills/gstack/bin/gstack-config set pr_receipt_footer true`, 다른 호스트는 gstack 체크아웃에서 `./bin/gstack-config set pr_receipt_footer true`)를 켜면 커밋에 묶인 확인 줄이 붙습니다; 옵트인한 공개 PR은 [주간 공개 집계](docs/pr-receipt.md#public-count)에 들어갑니다.

<details>
<summary>실제 PR 검사 기록</summary>

![커밋 SHA, 테스트, 2차 모델 리뷰가 담긴 PR 4923의 출시 확인 기록.](docs/images/pr-receipt.png)

</details>

## 스프린트의 나머지

`/autoplan`, `/plan-ceo-review`, `/plan-eng-review`, `/careful`(+`/freeze`, `/unfreeze`)은 Core-10에 기본 설치됩니다. `/plan-design-review`, `/build-check`, `/land-and-deploy`, `/retro`, `/guard`는 기본 설치가 **아닙니다** — 옵트인 팩을 켜거나 아래에서 개별 추가하세요.

| 스킬 | 팩 | 하는 일 |
|-------|------|--------------|
| `/autoplan` | Core-10 (기본) | 해당하는 계획 리뷰(CEO, 디자인, 개발자 경험, 엔지니어링)를 돌리고 취향과 범위 결정을 한 번의 승인으로 모아 줍니다. |
| `/plan-ceo-review` | Core-10 (기본) | 문제를 다시 생각하고 요청 안의 더 나은 제품을 찾습니다. |
| `/plan-eng-review` | Core-10 (기본) | 코드보다 먼저 아키텍처, 데이터 흐름, 엣지 케이스, 테스트 계획을 잠급니다. |
| `/plan-design-review` | `design` (옵트인) | 디자인 차원마다 0~10으로 평가하고 거기까지 가도록 계획을 편집합니다. |
| `/build-check` | `release` (옵트인) | 저장소의 typecheck, lint, build와 변경에 필요한 테스트를 돌립니다; 초록불이 될 때까지 고치고 다시 돌리거나, 검증 못 한 이유를 말합니다. |
| `/careful` | Core-10 (기본) | 파괴적인 명령 전에 경고; Claude Code에서 기본 켜짐. `/guard`(`dev-tools`, 옵트인)는 편집 잠금을 추가. |
| `/land-and-deploy` | `release` (옵트인) | PR을 머지하고 CI와 배포를 기다린 뒤 프로덕션 건강을 확인합니다. |
| `/retro` | `ops` (옵트인) | 출시한 것, 연속 기록, 테스트 건강, [주간 다이제스트](docs/weekly/)를 다루는 주간 회고. |

이미 저장한 팩을 바꾸지 않고 옵트인 스프린트 스킬을 추가하려면:

```bash
~/.claude/skills/gstack/setup --add-include plan-design-review,build-check,land-and-deploy,retro,guard
```

또는 `--pack`으로 전체 활성 옵트인 팩 목록을 설정(저장된 `skill_packs` 대체; 위에서 `browser`도 켰으면 포함하세요):

```bash
~/.claude/skills/gstack/setup --pack design,release,ops,dev-tools   # or ~/.claude/skills/gstack/setup --pack full for every pack
```

계획 리뷰들은 아직 측정된 이득을 보여 주지 않았고, 지금까지 시험은 이득을 보일 여지를 거의 남기지 않았습니다([계획 스킬 결과](https://github.com/garrytan/gstack-evals/blob/main/docs/research-journal/notes/2026-11-08-planning-skills-and-early-review-baselines.md) · [이전 확인 결과](https://github.com/garrytan/gstack-evals#earlier-independently-checked-results)). 강제되는 사고를 위해 쓰세요.

디자인, 브라우저, iOS, 메모리, Capy 팩토리, 메인테이너 스킬은 [docs/skills.md](docs/skills.md#skills-by-tier)에 티어별로 나열되고 각각 깊이 다룹니다.

## 병렬 크루 돌리기

[Capy](https://capy.ai)에서 [`/captain`](crew/docs/captain.md)은 조율 스레드를 돌려 에이전트 스레드의 병렬 크루를 지휘하고 검증된 PR을 일괄 릴리스로 착륙시킵니다([설정](crew/docs/recommended-harness.md)). Capy 없이도 `crew/bin/gstack-crew`로 로컬 Claude Code나 Codex CLI worktree를 돌릴 수 있습니다([Capy 없는 Captain(로컬 worktree)](docs/captain-without-capy.md)).

- **감사된 4주 팩토리 점수판(2026-11-07 ~ 12-05): 조직 전체 머지 PR 4,552개, 활성 저장소 10~14개, 실제 프로덕션 리버트 5개(0.11%), 개설~머지 중앙값 1.88시간.** 리버트 커밋 8개를 모두 손으로 읽어 코호트를 나누자: Capy 연결 에이전트 PR 3,703개(81.3%)에 실제 리버트 1개(0.03%), 4주 중앙값 1.71시간(최근 주 1.42시간), 목록가 기준 귀속 지출 $147,832(PR당 중앙값 $30.68/평균 $39.92); `/gstack-ship` 실행이 기록된 Capy 연결 PR 2,629개는 실제 리버트 1개(0.04%). 주의: gstack 없는 대조군이 없는 순수 관찰 내부 팩토리 텔레메트리라 인과적 상승을 주장할 수 없고, 리버트는 앞으로 고친 버그가 아니라 롤백된 머지를 재며, 귀속 지출은 Captain 조율 스레드와 단독 평가 실행을 뺍니다([4주 팩토리 감사](docs/research/2026-12-four-week-factory-audit.md)).
- **2026년 10월 Capy 크루 측정: PR 3.0배, 이슈 수정 중앙값 2.4일.** 2026-10-15~28에 조율 스레드가 gstack 위의 에이전트 스레드 병렬 크루를 지휘하기 시작한 뒤 이 저장소는 PR 197개를 머지했고, 직전 14일(2026-10-01~14)은 65개였다; 그 기간 PR로 닫힌 이슈 52개는 중앙값 2.4일에 고쳐졌다. 주의: 두 기간 모두 에이전트가 PR을 썼으므로(이전 65개 중 57개) 이것은 에이전트 대 무에이전트가 아니라 워크플로 변경의 측정이고, PR 중앙값이 변경 줄 1,292에서 422로 줄어 PR 3배이지 코드 3배는 아니다([10월 전체 측정](capy/README.md)).

<details>
<summary>실제 18-PR 릴리스</summary>

![검증된 PR 18개가 함께 착륙한 v1.105.3.0 릴리스 노트.](docs/images/merge-train.png)

</details>

## 문제 해결

doctor를 돌리세요: `~/.claude/skills/gstack/bin/gstack-doctor` (다른 호스트는 `./setup --status`가 경로를 출력). 비용이 없고 문제마다 고치는 법을 출력합니다. 모든 gstack 메시지는 [docs/troubleshooting.md](docs/troubleshooting.md)에 설명되어 있고, 더 많은 도움은 [docs/install.md](docs/install.md#when-something-is-wrong)에 있습니다.

## 개인정보

텔레메트리는 옵트인하지 않으면 꺼져 있습니다. 업데이트 확인과 2차 모델 리뷰(본인 로그인으로 Codex나 Claude Code에 코드를 보냄)는 기본 켜져 있고, 각각 설정 하나로 끕니다([docs/privacy.md](docs/privacy.md)).

## 문서

[스킬](docs/skills.md) · [컨텍스트 비용](docs/context-bill.md) · [컷 목록](docs/cut-skills.md) · [설치](docs/install.md) · [다른 에이전트](docs/hosts.md) · [PR 영수증](docs/pr-receipt.md) · [주간 다이제스트](docs/weekly/) · [릴리스](docs/releases.md) · [지원 티어](docs/support-tiers.md) · [아키텍처](ARCHITECTURE.md) · [기여](CONTRIBUTING.md) · [체인지로그](CHANGELOG.md) · [모든 문서](docs/README.md)

---

> **채용 중.** AI 코딩 속도로 실제 제품을 출시하고 gstack을 단단하게 만들 사람을 찾습니다.
> YC에서 일하세요 — [ycombinator.com/software](https://ycombinator.com/software)
> 최고 수준의 연봉과 지분. 샌프란시스코 도그패치 지구.

## 라이선스

MIT. 영원히 무료. 가서 뭐든 만드세요.

## 원작자 및 크레딧

- **원작자**: Garry Tan ([garrytan](https://github.com/garrytan), [x.com/garrytan](https://x.com/garrytan))
- **원본 저장소**: https://github.com/garrytan/gstack (MIT)
- **번역 기준 원본 커밋**: `garrytan/gstack@9ced678` (2026-12-21)
- **한국어판**: [pyojeonglim](https://github.com/pyojeonglim) — 원본의 라이선스(MIT)와 저작권 고지를 유지한 번역·현지화판입니다. 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.
