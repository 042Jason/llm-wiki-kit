---
title: LLM Wiki 명령어 치트시트
event: 충청 지역통계 연구회 제6차 모임
updated: 2026-08-28
---

# 🧾 명령어 치트시트

한 장으로 끝내는 목록입니다. **위에서 아래로 한 번씩만** 따라 하면 세팅이 끝납니다.
기본은 **Basic(Antigravity · 무료)** 기준이고, Claude Code 차이는 맨 아래에 따로 적었습니다.

---

## 0. 한눈에

| 단계 | 명령 / 동작 | 어디에 입력 | 비고 |
|---|---|---|---|
| 옵시디언 설치 | `winget install -e --id Obsidian.Obsidian` | PowerShell | 홈페이지 막혀도 됨 |
| CLI 설치 | `irm https://antigravity.google/cli/install.ps1 \| iex` | PowerShell | 한 줄 |
| 실행 정책 오류 | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` | PowerShell(관리자) | 오류 뜰 때만 |
| 폴더에서 터미널 열기 | 탐색기 주소창에 `powershell` 입력 | 탐색기 | 가장 쉬움 |
| 보관소로 이동 · 실행 | `cd C:\obsidian\LLM-WIKI` → `agy` | PowerShell | 첫 실행 시 로그인 |
| 초기 세팅 | `prompts/setup-*.md` 전문 붙여넣기 | agy | **최초 1회** |
| 새 세션 시작 | `AGENTS.md 읽고 규칙 파악해줘` | agy | 세션마다 |
| 명령 목록 확인 | `/skills` | agy | 안 떠도 그냥 쳐도 됨 |
| 색인 — 가장 먼저 | `/index 99_Temp/<파일>` | agy | 통째로 읽지 않음 |
| 지식으로 | `/ingest <자료명> [구간]` | agy | 요지 보고 후 진행 |
| 질문 | `/query <질문>` | agy | 출처 달아 답함 |
| 검수 승인 | `/review <페이지>` | agy | 확인 후 확정 |
| 점검 | `/lint` | agy | 2주에 한 번 |

---

## 1. 설치 — PowerShell에서

### 1-1. 옵시디언

```powershell
winget install -e --id Obsidian.Obsidian
```

```
Found Obsidian [Obsidian.Obsidian] Version 1.13.7
Downloading ...  315 MB / 315 MB
Successfully verified installer hash
Successfully installed
```

먼저 확인하고 싶으면:

```powershell
winget search Obsidian
```

- `winget` 이 없으면 Microsoft Store에서 **"앱 설치 관리자"** 를 먼저 설치합니다.
- 실제 내려받기는 `github.com` 에서 이뤄집니다. 그 도메인까지 막혀 있으면
  담당 부서에 허용을 요청해야 합니다.

### 1-2. Antigravity CLI (`agy`)

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

설치 파일은 `C:\Users\<사용자명>\AppData\Local\agy\bin` 에 놓입니다.
설치가 끝나면 **PowerShell 창을 껐다 켜야** `agy` 가 인식됩니다.

스크립트 실행이 막히면 (`이 시스템에서 스크립트를 실행할 수 없습니다`):

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 1-3. 웹 클리퍼 (명령 아님 · 설정)

크롬 웹스토어 → **Obsidian Web Clipper** 추가 →
확장 아이콘 → 설정(Settings) → 기본 템플릿(Default template) →
**저장 위치(Note location) 를 `99_Temp` 로 변경**.

---

## 2. 실행 — 위치가 전부입니다

```powershell
cd C:\obsidian\LLM-WIKI
agy
```

```powershell
# 경로에 공백이 있으면 따옴표
cd "C:\obsidian\LLM WIKI"
```

**더 쉬운 방법**: 탐색기에서 보관소 폴더로 이동 → 위쪽 주소창을 클릭해 지우고
`powershell` 입력 후 Enter → 그 창에서 `agy`.

> ⚠️ 아무 데서나 `agy` 를 켜면 내 위키를 못 봅니다. **반드시 보관소 폴더 안에서** 실행하세요.

---

## 3. 초기 세팅 — 최초 1회

1. 보관소 폴더에서 `agy` 실행
2. `prompts/setup-basic-antigravity.md` 의
   `=== 여기부터 ===` ~ `=== 여기까지 ===` 사이를 **통째로** 복사해 붙여넣기
3. CLI가 **먼저 6가지를 물어봅니다.** 답하면 그때 폴더·규칙 파일·명령어를 만듭니다

확인:

```
/skills
```

명령 5개가 보이면 성공입니다. 안 보여도 `AGENTS.md` §10 「명령어 규약」이 있으면
`/index ...` 를 그냥 쳐도 동작합니다.

**세션을 새로 열 때마다** (agy는 `AGENTS.md` 자동 주입을 보장하지 않습니다):

```
AGENTS.md 읽고 규칙 파악해줘
```

---

## 4. 위키 명령어 — 세 축 + 보조 둘

원문(LLM Wiki)이 정의한 동작은 **Ingest · Query · Lint** 셋뿐입니다.
우리 환경에 맞춰 앞에 **색인(`/index`)**, 뒤에 **검수(`/review`)** 를 붙였습니다.

### `/index <파일>` — 색인 (보조 · 우리가 붙인 것)

```
/index 99_Temp/2026년_국가데이터_관리계획.pdf
```

- 목차 · 장절 구분만 읽어 `90_Source_Index/` 에 색인을 만들고 **거기서 멈춥니다.**
- 자료를 받으면 **가장 먼저** 이것부터. 통째로 읽히지 않습니다.
- 짧고 단일 주제(보도자료 · 웹 클리핑)면 건너뛰고 바로 `/ingest`.

### `/ingest <자료명> [구간]` — 넣기 (Ingest)

```
/ingest 국가데이터 관리계획 p.12-18
/ingest reference/llm-wiki-original.md
/ingest                      ← 인자 없이 치면 후보를 보여주고 물어봅니다
```

- 그 구간만 읽고 → **요지를 먼저 말로 보고** → 승인하면 `10_Knowledge/` 에 페이지 생성
- 관련 페이지 · `00_MOC/` · `index.md` · `log.md` 까지 함께 갱신
- 표는 마크다운 표로 본문에, 도식은 관계로, 차트는 수치로

### `/query <질문>` — 묻기 (Query)

```
/query 국가중요데이터 지정 절차가 어떻게 되지?
/query 시계열 단절 표기는 우리가 어떻게 하기로 했더라?
```

- `index.md` 를 먼저 보고 관련 페이지만 읽어 **출처를 달아** 답합니다
- **좋은 답은 대화창에 두지 말고 다시 페이지로 남기라고 하세요**

```
/query ... → 방금 답변 10_Knowledge 에 페이지로 남겨줘
```

### `/lint` — 다듬기 (Lint)

```
/lint
```

- 모순 · 낡은 주장 · 고아 페이지 · `status: draft` 방치 · 출처 없는 주장 ·
  자료의 공백 · **`.md` 가 아닌 산출물이 생겼는지** 를 점검
- **고치지 않고 보고만** 합니다. 2주에 한 번이면 충분합니다.

### `/review <페이지>` — 검수 (보조 · HITL)

```
/review 국가중요데이터-지정절차
/review                      ← 인자 없이 치면 draft 목록을 보여줍니다
```

사람이 확인하는 **네 가지**:

1. 숫자 · 단위가 원문과 같은가
2. 법령 · 지침이 아직 현행인가
3. 평가성 서술을 단정하지 않았는가
4. 도식의 관계(화살표 방향 · 포함 관계)가 뒤바뀌지 않았는가

확인하면 `status: draft → reviewed` 로 올라가고 `log.md` 에 기록됩니다.

---

## 5. 한 사이클 (실습용)

```
1. 자료를 99_Temp/ 에 둔다        (웹 클리퍼 또는 내부망에서 받은 문서)
2. /index 99_Temp/<파일>          목차 · 구간만 색인 → 여기서 멈춤
3. (며칠 뒤 질문이 생기면)
4. /ingest <자료명> p.12-18       그 구간만 읽어 지식 페이지로
5. /review <페이지>               사람이 확인하고 확정
```

---

## 6. 자주 막히는 것

| 증상 | 해결 |
|---|---|
| `agy` 를 못 찾음 | PowerShell 창을 껐다 켠다 |
| `스크립트를 실행할 수 없습니다` | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| 로그인이 안 됨 | 회사 PC 기본 브라우저 정책 문제일 수 있음 → 개인 계정 브라우저로 바꾼 뒤 재시도 |
| `/skills` 에 명령이 안 뜸 | `.agents/skills/` 아래 파일 확인 → `AGENTS.md` §10 확인 → `agy` 재시작 |
| 위키가 안 보임 | 보관소 폴더 밖에서 `agy` 를 켰을 가능성. `cd` 후 다시 실행 |
| `winget` 없음 | Microsoft Store → "앱 설치 관리자" 설치 |
| 옵시디언에 파일이 안 보임 | 좌측 하단 새로고침 또는 보관소 경로 재확인 |

---

## 7. Claude Code(유료)로 쓸 때 — 차이만

| | Antigravity (Basic) | Claude Code (Advanced) |
|---|---|---|
| 실행 | `agy` | `claude` |
| 규칙 파일 | `AGENTS.md` (세션마다 `읽어줘` 필요) | `CLAUDE.md` (자동 주입) |
| 명령 위치 | `.agents/skills/<이름>/SKILL.md` | `.claude/commands/<이름>.md` |
| 명령 목록 | `/skills` | `/` 만 입력 |
| 명령어 | `/index` `/ingest` `/query` `/lint` `/review` | **+ `/extract`** |

```
/extract DOC-2026-00452 p.12-18
```

원문 텍스트를 `20_Raw/<DOC-ID>.md` 에 먼저 쌓은 뒤 `/ingest` 합니다.
Basic에는 이 단계가 없습니다(원문 텍스트를 보존하지 않음).

---

## 8. 절대 하지 말 것

- 삭제 정책을 **확장자 변경 · 압축으로 우회**하기
- 통계표를 **CSV나 별도 JSON 파일로 빼기** → 산출물은 `.md` 하나, 표는 마크다운 표로
- 미공개 통계 · 개인정보 · 대외비를 `99_Temp/` 에 넣기
  (텍스트로 옮겨도 자료의 성격은 바뀌지 않습니다)
- **긴 문서를 처음부터 전부 읽히기** — `/index` 부터
- 검수 없이 위키의 숫자를 보고서에 인용하기 (공식 인용은 원본 문서관리번호로)
