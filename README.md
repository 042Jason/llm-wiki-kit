# LLM Wiki 실습 키트

> 내 머릿속 업무 노하우를 데이터로 만드는 법 — 옵시디언으로 시작하는 LLM Wiki
> 충청 지역통계 연구회 제6차 모임 (2026. 8. 28.) 실습 자료

자료를 받을 때마다 LLM이 읽고 정리해 **마크다운 위키로 쌓아 두는** 방식입니다.
매번 다시 읽히지 않고, 읽은 결과가 파일로 남습니다.

---

## 30초 요약

```
자료를 받는다  →  /index 로 목차만 색인  →  (질문이 생기면) /ingest 로 그 구간만 지식으로
                                                              →  /query 로 묻고  →  /lint 로 다듬는다
```

- 위키를 쓰는 건 **LLM**, 사람은 **무엇을 넣을지 고르고 결과를 검수**합니다
- 산출물은 전부 `.md` 한 형식입니다 (표도 마크다운 표로)
- 무료 계정(Antigravity)으로 끝까지 실습할 수 있습니다

---

## 빠른 시작

### 1. 이 저장소 받기

```powershell
cd C:\obsidian
git clone https://github.com/042Jason/llm-wiki-kit.git
```

`git` 이 없으면:

```powershell
winget install -e --id Git.Git
```

git을 쓰기 어려우면 이 페이지 위쪽 **Code → Download ZIP** 으로 받아 압축을 풀어도 됩니다.
(압축 파일은 풀고 나면 지우세요 — 사내 PC에서는 어차피 종료 시 삭제 대상입니다.)

> ⚠️ **이 폴더를 그대로 보관소로 쓰지 마세요.** 업무 자료가 git에 올라갈 수 있습니다.
> 보관소는 따로 만들고(`C:\obsidian\LLM-WIKI`), 여기서 필요한 파일만 복사해 넣으세요.

### 2. 옵시디언 설치

```powershell
winget install -e --id Obsidian.Obsidian
```

홈페이지(`obsidian.md`)가 보안 프로그램에 막혀 있어도 `winget` 으로는 설치됩니다.
실행 → **새 보관소 만들기** → 이름 `LLM-WIKI`, 위치 `C:\obsidian` (한글·공백 없는 경로).

### 3. Antigravity CLI 설치

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

설치 후 **PowerShell 창을 껐다 켜야** `agy` 가 인식됩니다.

### 4. 보관소 뼈대 복사

`vault-template/` 안의 내용을 방금 만든 보관소(`C:\obsidian\LLM-WIKI`)에 복사합니다.

### 5. 초기 세팅 — 한 번만

```powershell
cd C:\obsidian\LLM-WIKI
agy
```

[`prompts/setup-basic-antigravity.md`](prompts/setup-basic-antigravity.md) 의
`=== 여기부터 ===` ~ `=== 여기까지 ===` 사이를 **통째로 복사해 붙여 넣습니다.**

CLI가 **먼저 6가지를 물어봅니다.** 답하면 그때 폴더 · 규칙 파일 · 명령어를 만듭니다.

```
/skills
```

명령어가 보이면 성공입니다.

### 6. 첫 실습

```
/ingest reference/llm-wiki-original.md
```

---

## 저장소 구성

```
llm-wiki-kit/
├─ README.md                              지금 보는 문서
├─ prompts/
│  ├─ setup-basic-antigravity.md          ★ 무료 · Antigravity 로 시작할 때
│  └─ setup-advanced-claudecode.md        ★ 유료 · Claude Code 로 시작할 때
├─ docs/
│  ├─ cheatsheet.md                       설치부터 명령어까지 한 장 요약
│  └─ security-notes.md                   보안 PC 환경에서의 전제와 금지 사항
├─ vault-template/                        보관소에 복사해 넣을 뼈대
│  ├─ AGENTS.md                           완성형 운영 규칙 (참고용)
│  ├─ index.md                            자료 처리 현황
│  ├─ log.md                              시간순 작업 기록
│  └─ 00_MOC · 10_Knowledge · 20_Raw · 90_Source_Index · 99_Temp
└─ reference/
   └─ llm-wiki-original.md                이 방식의 출처가 된 원문(영문)
```

---

## Basic / Advanced 중 하나를 고르세요

| | **Basic** | **Advanced** |
|---|---|---|
| 도구 | Antigravity (무료 계정) | Claude Code (유료) |
| 원문 텍스트 보존 | ✕ | ○ (텍스트만) |
| 흐름 | 원본 → Knowledge | 원본 → Text Raw → Knowledge |
| 재생성 | 원본을 다시 넣어야 함 | Raw에서 다시 만들 수 있음 |
| 명령어 | `/index` `/ingest` `/query` `/lint` `/review` | **+ `/extract`** |
| 프롬프트 | `prompts/setup-basic-antigravity.md` | `prompts/setup-advanced-claudecode.md` |

**Basic 으로 시작하세요.** 폴더 구조가 같아서 나중에 Advanced로 올릴 때
보관소를 갈아엎지 않습니다. Basic은 `20_Raw/` 를 비워 둘 뿐입니다.

차이는 모델 성능이 아니라 **원문 재현성**입니다.

---

## 명령어

| 명령 | 하는 일 |
|---|---|
| `/index <파일>` | 목차 · 구간만 색인하고 멈춤. **자료를 받으면 가장 먼저** |
| `/ingest <자료명> [구간]` | 그 구간만 읽어 지식 페이지 생성 (Ingest) |
| `/query <질문>` | 위키에 묻고 출처를 달아 답함 (Query) |
| `/lint` | 모순 · 고아 페이지 · 방치된 자료 점검. 2주에 한 번 (Lint) |
| `/review <페이지>` | 사람이 확인하고 확정 (HITL) |
| `/extract <DOC-ID> [구간]` | 텍스트 Raw로 추출 — **Advanced 전용** |

원문이 정의한 동작은 **Ingest · Query · Lint** 셋뿐입니다.
`/index` 와 `/review` 는 긴 문서와 공공기관 업무에 맞춰 앞뒤로 붙인 보조장치입니다.

자세한 내용은 [`docs/cheatsheet.md`](docs/cheatsheet.md) 를 보세요.

---

## 시작 전에 확인할 것

이 키트는 **종료 시 특정 확장자를 삭제하는 보안 프로그램**이 있는 PC를 전제로 설계했습니다.
설계는 그 정책을 **우회하지 않고 그대로 둔 채** 성립하도록 만들었습니다.

1. 삭제 대상 확장자 목록을 정보보안 담당 부서에 확인했는가
2. 추출한 텍스트를 남겨도 되는 범위를 확인했는가
3. `github.com` · `antigravity.google` · 크롬 웹스토어가 열리는가

자세한 내용은 [`docs/security-notes.md`](docs/security-notes.md) 를 보세요.

> 환경이 다르면 `docs/security-notes.md` 와 프롬프트의 **PART B-1** 을 본인 환경에 맞게 고쳐 쓰세요.

---

## 출처

이 방식은 공개된 **LLM Wiki** 패턴에서 출발했습니다.
원문은 [`reference/llm-wiki-original.md`](reference/llm-wiki-original.md) 에 그대로 실려 있습니다.
원문 스스로 "당신의 LLM 에이전트에 그대로 복사해 붙여 넣도록 설계되었다"고 밝히고 있어
요약하지 않고 전문을 유지했습니다.

이 저장소의 나머지 문서(프롬프트 · 치트시트 · 규칙 파일)는 그 패턴을
**보안 PC · 긴 한글 문서 · 공공기관 업무** 환경에 맞춰 다시 쓴 것입니다.
