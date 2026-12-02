<div align="center">

<img src="src/Haru.Api/wwwroot/favicon.svg" alt="하루설계 로고" width="88" height="88" />

# 하루설계 (Haru)

**흩어진 할 일을 충돌 없는 하루 시간표로 바꾸는 AI 에이전트 웹앱**

할 일 원문을 붙여 넣는다. 에이전트 6개가 정리하고 배치한다. 결정적 도구가 검증한 시간표만 받는다.

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![Aspire 13](https://img.shields.io/badge/Aspire-13-512BD4?logo=dotnet&logoColor=white)
![GitHub Copilot SDK](https://img.shields.io/badge/GitHub_Copilot-SDK-000000?logo=githubcopilot&logoColor=white)
![Microsoft Agent Framework](https://img.shields.io/badge/Microsoft-Agent_Framework-5E5E5E?logo=microsoft&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-c2410c)
![Azure Container Apps](https://img.shields.io/badge/Deploy-Azure_Container_Apps-0078D4?logo=microsoftazure&logoColor=white)

[**데모 바로가기**](https://api.proudbush-c0263160.koreacentral.azurecontainerapps.io) · [PRD (무엇을)](PRD.md) · [TRD (어떻게)](TRD.md) · [TDD (왜)](TDD.md) · [API 계약](docs/api-contract.md) · [작업 규칙](AGENTS.md)

</div>

![첫 화면: 원문 입력, 에이전트 타임라인, 완성된 하루 시간표 (기록 데모)](docs/screenshots/01-main.png)

> **바로 체험:** 로그인은 필요 없다. 데모에서 **기록 데모 보기**를 누른다. AI를 호출하지 않고 기록된 실제 실행을 재생한다. 화면은 이를 "기록된 실행 재생 · AI 호출 없음"으로 표시한다.
>
> **현재 상태 (2026-12-03 확인):** 데모 서버는 AI 미연결이다(`aiAvailable: false`). **하루 계획 만들기**와 **예시로 실제 AI 실행**은 지금 동작하지 않는다. 실제 AI 실행은 [라이브 AI 켜기](#라이브-ai-켜기) 후에 쓸 수 있다.

## 목차

- [개요](#개요)
- [핵심 기능](#핵심-기능)
- [작동 방식](#작동-방식)
- [아키텍처](#아키텍처)
- [기술 스택](#기술-스택)
- [저장소 구조](#저장소-구조)
- [시작하기](#시작하기)
- [품질 관리](#품질-관리)
- [배포와 운영](#배포와-운영)
- [데이터 처리와 책임 있는 AI](#데이터-처리와-책임-있는-ai)
- [심사 기준별 근거](#심사-기준별-근거)
- [현재 상태와 다음 할 일](#현재-상태와-다음-할-일)
- [문서](#문서)

---

## 개요

| | |
| --- | --- |
| **문제** | 할 일이 메신저, 메모, 메일에 흩어져 있다. 아침마다 계획에 시간이 든다. 고정 일정과 마감이 겹친다. 하루 계획은 쉽게 과다해진다. |
| **사용자** | 회의 사이에 실제로 할 수 있는 계획이 필요한 직장인. 마감 위험을 미리 알아야 하는 프리랜서. |
| **목표** | 원문을 붙여 넣으면 1분 안에 겹침 0건, 근무 시간 안, 부하율 85% 이하인 시간표를 받는다. |
| **핵심 원칙** | LLM은 판단만 한다. 날짜 해석, 빈 시간 계산, 충돌 검증은 결정적 MCP 도구가 한다. 검증을 통과하지 못한 계획은 완료하지 않는다. |
| **대회** | 2026 청도 바이브코딩 해커톤 / 주제: 개인 생산성 향상 웹앱 |

<details>
<summary>예시 시나리오: 회의가 많은 하루</summary>

1. 메신저와 메모의 할 일을 그대로 붙여 넣는다. 예: "14시 팀 회의", "금요일까지 보고서 초안".
2. 타임라인에서 에이전트가 차례로 일하는 과정과 도구 호출 결과를 본다.
3. 시간표의 블록마다 배치 이유 한 문장을 읽는다. 위험 경고 최대 3개와 대응책도 본다.
4. 검증·재배치 변화와 시간 출처(입력 추출, AI 추정, 기본값, 고정 시각)를 확인한다.
5. 확인 버튼을 누른 뒤에만 `.ics` 파일을 받아 캘린더에 넣는다.

</details>

## 핵심 기능

| 기능 | 내용 |
| --- | --- |
| **원문 → 시간표** | 3,000자 이하 원문에서 할 일, 예상 시간, 우선순위, 마감을 뽑아 시간표를 만든다. 원문의 고정 일정을 배치에 반영한다. 기본 근무 시간은 09:00~18:00이다. |
| **에이전트 6개** | intake, estimator, prioritizer, scheduler, critic, coach가 정리 → (추정 ‖ 우선순위) → 배치 → 위험 점검 → 코칭을 맡는다. |
| **결정적 검증** | MCP 도구 4종(`resolve_date`, `find_free_slots`, `validate_schedule`, `export_ics`)이 시간 계산과 규칙 검사를 한다. |
| **실시간 타임라인** | SSE로 에이전트 시작, 도구 호출, 결과를 보여 준다. 병렬 호출의 결과도 해당 요청에 연결한다. `중지`로 멈출 수 있다. |
| **위험 사전 부검** | critic이 위험을 찾으면 시간표를 한 번 다시 만든다(배치는 최대 2회 실행). |
| **근거 표시** | 시간표별 검사 결과, 이동·미배치·새 배치, 소요 시간의 출처를 보여 준다. |
| **이전 계획 복원** | 이전 유효 계획 1개와 당시 입력·시간 설정을 복원한다. 실패·취소·기록 재생은 저장된 계획을 덮어쓰지 않는다. |
| **확인 후 내보내기** | 확인 전에는 `.ics`를 만들지 않는다. 서버도 확인 값이 없는 요청을 거부한다. |
| **혼잡 시 자동 재시도** | 동시 실행 한도에 걸리면 5초 간격으로 최대 12번 다시 시도한다. |

| 에이전트 실시간 타임라인 | 검증된 시간표와 위험 경고 | 확인 후 .ics 내보내기 |
| --- | --- | --- |
| ![타임라인](docs/screenshots/02-timeline.png) | ![시간표](docs/screenshots/03-schedule.png) | ![내보내기](docs/screenshots/04-export.png) |

범위 밖: 로그인, 서버 데이터베이스, 외부 캘린더 연동, 팀 기능, 모바일 앱, 여러 날 계획. 전체 스토리와 인수 조건은 [PRD](PRD.md) 5장에 있다.

## 작동 방식

```mermaid
flowchart TD
    input(["원문 입력"]) --> intake["intake<br/>에이전트, fast, 도구 없음"]
    intake --> normalize["normalize<br/>코드, MCP resolve_date"]
    normalize --> estimator["estimator<br/>에이전트, fast"]
    normalize --> prioritizer["prioritizer<br/>에이전트, fast"]
    estimator --> merge["merge<br/>코드, 팬인 장벽"]
    prioritizer --> merge
    merge --> scheduler["scheduler<br/>에이전트, smart<br/>find_free_slots, validate_schedule"]
    scheduler --> validator["validator<br/>코드, MCP validate_schedule"]
    validator -->|"유효 또는 고정 일정 위반만"| critic["critic<br/>에이전트, smart"]
    validator -->|"무효, 실행 2회 미만"| scheduler
    validator -->|"무효, 실행 2회"| repair["repair<br/>코드"]
    repair --> critic
    critic -->|"revise"| scheduler
    critic -->|"approve"| coach["coach<br/>에이전트, fast"]
    coach --> finalize["finalize<br/>코드"]
    critic -->|"검사 무효, 모델 호출 전 중단"| invalid(["error · 확정 불가"])
    finalize -->|"검사 누락 또는 무효"| invalid
    finalize -->|"유효"| result(["plan 이벤트, done 이벤트"])
    result -.-> confirm{"사용자가 내보내기를 확인"}
    confirm -->|"confirmed true"| export["POST /api/export<br/>MCP export_ics"]
```

- **네 계층 분리.** 모델(Copilot SDK), 에이전트(`src/Haru.Api/Agents/AgentCatalog.cs`), instructions(`prompts/*.md`), 도구(`src/Haru.Mcp`)를 나눈다.
- **원문은 intake만 읽는다.** 이후 에이전트는 정제된 구조화 필드만 받는다. 프롬프트 주입을 막는 첫 단계이다.
- **도구 허용 목록.** 에이전트마다 필요한 도구만 준다. 어떤 에이전트도 `export_ics`를 호출할 수 없다.
- **모델 등급 2개.** fast 기본값은 `claude-haiku-5.5`, smart 기본값은 `claude-sonnet-5.5`이다. `HARU_MODEL_FAST`, `HARU_MODEL_SMART`로 바꾼다.

## 아키텍처

```mermaid
flowchart TD
    user["사용자 브라우저"]
    gh["GitHub Copilot 서비스"]
    subgraph azure["Azure, koreacentral"]
        subgraph cae["Container Apps 환경 haru-env"]
            api["api, Haru.Api<br/>외부 ingress<br/>0.5 vCPU, 1 GiB"]
            cli["Copilot 런타임<br/>api 안의 하위 프로세스"]
            mcp["mcp, Haru.Mcp<br/>내부 ingress<br/>0.25 vCPU, 0.5 GiB"]
        end
        secret["Container Apps secret<br/>copilot-github-token"]
        mi["사용자 할당 관리 ID<br/>AcrPull"]
        acr["Container Registry<br/>Basic"]
        ai["Application Insights<br/>haru-insights"]
        law["Log Analytics<br/>haru-logs"]
    end
    user -->|"HTTPS, SSE"| api
    api -->|"stdio"| cli
    cli -->|"HTTPS, 토큰"| gh
    api -->|"MCP, Streamable HTTP"| mcp
    secret -.->|"환경 변수 COPILOT_GITHUB_TOKEN"| api
    mi -->|"이미지 가져오기"| acr
    api -->|"OpenTelemetry"| ai
    mcp -->|"OpenTelemetry"| ai
    ai --> law
    cae -->|"콘솔 로그"| law
```

- **mcp는 내부 전용.** 외부에는 api만 열린다. 도구는 파일, 네트워크, 비밀에 접근하지 않는 순수 함수이다.
- **데이터베이스 없음.** api는 사용자 텍스트를 디스크에 쓰지 않는다. 계획은 브라우저 `localStorage`에만 둔다.
- **Aspire AppHost가 IaC.** `src/Haru.AppHost`가 Azure 리소스를 정의한다. Key Vault, 데이터베이스 같은 불필요한 서비스는 쓰지 않는다 ([TDD](TDD.md) 5·6).

## 기술 스택

| 영역 | 사용 |
| --- | --- |
| 런타임 | .NET 10, ASP.NET Core |
| LLM | GitHub Copilot SDK (`GitHub.Copilot.SDK`) |
| 에이전트·워크플로 | Microsoft Agent Framework (`Microsoft.Agents.AI.GitHub.Copilot`, `Microsoft.Agents.AI.Workflows`) |
| Instructions | `prompts/*.md` (에이전트별 1개) |
| 도구 | MCP 서버 `Haru.Mcp` (`ModelContextProtocol.AspNetCore`, 별도 컨테이너) |
| UI | 정적 HTML·CSS·JS 모듈 (`src/Haru.Api/wwwroot`), 프레임워크 없음 |
| 관측 | OpenTelemetry, Application Insights, Log Analytics |
| 인프라 | .NET Aspire → Azure Container Apps, Container Registry, 관리 ID |

## 저장소 구조

```text
.
├── src/
│   ├── Haru.AppHost/         Aspire 구성 (api, mcp, 로그, 모니터링). Azure IaC
│   ├── Haru.ServiceDefaults/ OpenTelemetry, 상태 점검, 복원력, 서비스 검색
│   ├── Haru.Api/             HTTP API와 정적 UI
│   │   ├── Agents/           에이전트 정의 (id, 모델 등급, 도구 허용 목록)
│   │   ├── Workflow/         MAF 워크플로 그래프, 검증·수리 로직
│   │   ├── Copilot/          Copilot SDK 연결, 워밍업, 세션 정리
│   │   ├── Mcp/              MCP 클라이언트 (McpGateway)
│   │   ├── Endpoints/        API 엔드포인트와 입력 검증
│   │   ├── Infrastructure/   SSE, 사용 한도, 시계
│   │   ├── Samples/          예시 입력, 기록된 실행, 오프라인 샘플
│   │   └── wwwroot/          화면 (index.html, app.js, styles.css)
│   └── Haru.Mcp/             MCP 서버
│       ├── Tools/            도구 4종 정의 (HaruTools.cs)
│       └── Logic/            날짜 해석, 빈 시간 계산, 충돌 검증, .ics 생성
├── prompts/                  에이전트별 instructions 6개
├── tests/
│   ├── Haru.Api.Tests/       API·워크플로·보안 헤더·주입 방어, UI 회귀(app.test.mjs)
│   ├── Haru.Mcp.Tests/       도구 로직과 MCP 서버 테스트
│   ├── scripts/              scripts/ 오프라인 테스트
│   └── eval/                 실제 AI 스모크와 주입 평가 (손으로 실행)
├── scripts/                  라이브 AI 켜기 (set-copilot-token.sh)
├── docs/                     API 계약, Mermaid 다이어그램
├── PRD.md · TRD.md · TDD.md  제품·기술·결정 문서
└── AGENTS.md                 코딩 에이전트 작업 규칙
```

## 시작하기

**요구 사항:** .NET 10 SDK, Python 3(평가 스크립트), Docker(이미지를 만들 때만), Copilot 권한이 있는 GitHub 로그인(`copilot` CLI) 또는 토큰.

```bash
dotnet tool restore
dotnet test                              # 단위·통합 테스트
dotnet run --project src/Haru.AppHost    # 로컬 실행 (Aspire 대시보드 포함)
```

- 로컬에 Copilot 로그인이 없으면 환경 변수 `COPILOT_GITHUB_TOKEN`에 토큰을 넣는다. 토큰을 저장소에 커밋하지 않는다.
- 토큰이 없으면 `POST /api/plan`은 503 `AI_UNAVAILABLE`을 돌려준다.
- 서비스를 하나씩 띄우려면 `dotnet run --project src/Haru.Mcp`를 먼저 실행하고, 다음에 `dotnet run --project src/Haru.Api`를 실행한다.

## 품질 관리

| 검사 | 명령 | 확인하는 것 |
| --- | --- | --- |
| 단위·통합 | `dotnet test` | 도구 로직, 워크플로, 엔드포인트, 보안 헤더, 사용 한도, 주입 방어(가짜 에이전트) |
| UI 회귀 | `node --test tests/Haru.Api.Tests/app.test.mjs` | 화면 동작 |
| 스크립트 | `python3 -m unittest discover -s tests/scripts` | 토큰 설정 스크립트 |
| 실제 AI 스모크 | `python3 tests/eval/smoke_plan.py` | 실행 중인 서버로 계획 1회 (유효, 120초 이하). `--url`로 주소를 바꾼다 |
| 주입 평가 | `python3 tests/eval/injection_eval.py` | 프롬프트 주입 11건, 우회 0건 |

- 주입 평가는 api를 `HARU_PLANS_PER_WINDOW=100 HARU_MAX_CONCURRENT=3`로 띄운 뒤 실행한다.
- 에이전트, instructions, 워크플로를 바꾸면 주입 평가를 다시 실행한다. 모든 건이 통과해야 한다.

| 측정 결과 (2026-11-05) | 값 |
| --- | --- |
| 오프라인 테스트 | 고도화 기준 1,279건 통과 (Mcp 421, Api 858), UI 회귀 16건 통과 |
| 실제 AI 계획 1회 | Azure 1차 제출본 39.4초·39.3초(유효, 부하 78%). 고도화 로컬 스모크 32.7초(유효, 부하 81%) |
| 새 입력 브라우저 실행 | 47.1초(유효, 부하 69%). `.ics` 다운로드 파일의 일정 6개 확인 |
| 주입 평가 | 11/11 통과. 이 결과는 방어의 증명이 아니다 |

손으로 하는 계획 15~20분은 측정하지 않은 가정이다. 따라서 절감 시간은 추정이다.

## 배포와 운영

```bash
dotnet tool restore
env Azure__SubscriptionId=<구독 ID> Azure__Location=koreacentral Azure__ResourceGroup=rg-haru \
  dotnet aspire deploy --clear-cache --non-interactive
```

| 항목 | 구성 |
| --- | --- |
| 준비 | `az login`, Docker. 배포는 약 4분 걸린다 |
| `--clear-cache` | 필수이다. 없으면 Aspire가 매개변수를 `~/.aspire`에 평문으로 저장한다 |
| 환경 모드 | `WorkloadProfiles`로 고정했다. 기본값(Express)은 고정 세션과 .NET 런타임 설정을 거부한다 ([TDD](TDD.md) 14) |
| 비용 통제 | 복제본 1~2개. 사용 한도 기본값은 동시 실행 3개, 10분당 계획 8회이다 (`HARU_*`로 바꾼다) |
| 상태 점검 | `/health`, `/alive`, Container Apps 프로브, `GET /api/config`의 `aiAvailable` |
| 삭제 | `az group delete -n rg-haru --yes` |

### 라이브 AI 켜기

1. GitHub에서 세분화된 개인 액세스 토큰(PAT)을 만든다. 계정 권한 "Copilot Requests"만 준다.
2. `scripts/set-copilot-token.sh`를 실행하고 토큰을 입력한다. 입력은 화면에 보이지 않는다. 스크립트는 토큰을 표준 입력으로 `az`에 넘긴다. 토큰은 명령줄 인수에 나타나지 않는다. 스크립트가 Container Apps secret `copilot-github-token`을 바꾸고 리비전을 다시 시작한다.
3. `GET /api/config`가 `aiAvailable: true`를 돌려주면 입력마다 에이전트가 실제로 실행된다.

다시 배포하면 secret이 `unset`으로 돌아간다. 배포 때 `Parameters__copilot-token`을 함께 넘기거나, 배포 뒤에 스크립트를 다시 실행한다. 토큰을 지우려면 `scripts/set-copilot-token.sh --clear`를 실행한다.

토큰이 없거나 만료되면 서버는 AI를 호출하지 않는다. 오류를 데모로 자동 대체하지 않는다. 사용자는 "기록 데모 보기"를 직접 선택할 수 있다.

## 데이터 처리와 책임 있는 AI

- **외부 전송 고지.** 입력은 GitHub Copilot 모델(외부 AI 서비스)로 전송된다. 화면이 실행 버튼 옆에서 알린다.
- **서버 보존 없음.** 서버에는 데이터베이스가 없다. Copilot 런타임의 세션 기록은 에이전트 호출 직후 지우고, 서버가 시작할 때도 지운다.
- **로그에 사용자 텍스트 없음.** 요청 경로, 도구 이름, 결과, 시간 같은 운영 기록만 Log Analytics가 30일 보관한다. 텔레메트리 내용 수집은 끈다.
- **브라우저 저장.** 입력, 마지막 유효 계획과 그 이전 계획 1개를 `localStorage`에 둔다. 계획에 사용한 입력·시간 설정·검증 이력도 포함한다. `지우기` 버튼이 모두 지운다.
- **AI 표시와 확인.** AI 생성 결과를 표시한다. 사용자가 확인한 뒤에만 `.ics`를 만든다.
- **입력 격리와 검증.** 원문은 intake만 읽는다. 모델 출력은 신뢰하지 않고 필드마다 검증한다. CSP와 보안 헤더를 적용하고, UI는 `innerHTML` 대신 `textContent`를 쓴다.

자세한 내용은 [TRD](TRD.md) 9장에 있다.

## 심사 기준별 근거

| 기준 | 근거(확인한 사실) | 위치 |
| --- | --- | --- |
| Copilot SDK + MAF | 에이전트 6개, MAF 워크플로(병렬 분기, 반복 개선), MCP 도구 호출, SSE 스트리밍. Azure에서 실제 AI 계획 39.4초. | `src/Haru.Api/Workflow`, `Agents`, `Copilot` |
| 생산성 | 원문에서 충돌 0건 시간표까지 약 40초. 손으로 하는 15~20분은 측정하지 않은 가정이다. | [PRD](PRD.md) 3·8장 |
| Azure | Container Apps 2개(mcp는 내부 전용), ACR, 관리 ID, Log Analytics, App Insights, 프로브, 복제본 1~2개, 사용 한도. Aspire AppHost가 IaC이다. | `src/Haru.AppHost`, [TRD](TRD.md) 7·8장 |
| 완성도 | 고도화 오프라인 테스트 1,279건 통과(Mcp 421, Api 858), UI 회귀 16건 통과. 로컬 실제 AI 주입 평가 11건도 통과했다. | `tests/` |
| UX | 실시간 타임라인, 중지, 혼잡 시 자동 재시도, 샘플 체험, `지우기`. | `src/Haru.Api/wwwroot` |
| 책임 있는 AI | 외부 AI 전송 고지, 보존 안내, AI 세션 기록 즉시 삭제, AI 표시, 내보내기 전 확인. | [TRD](TRD.md) 9장 |
| 혁신성 | LLM은 판단만 하고 시간 계산과 검증은 결정적 도구가 한다. 위험을 사전 부검한다. | [TDD](TDD.md) |

## 현재 상태와 다음 할 일

- [x] Azure 배포본 `aiAvailable: true` 확인 (2026-11-05 16:32)
- [ ] 데모 서버 Copilot 토큰 다시 연결 (2026-12-03 현재 `aiAvailable: false`, 기록 데모만 동작)
- [x] 고도화 코드를 사용자 승인 후 기존 Azure 환경에 재배포 (2026-11-05 16:31)
- [x] 새 배포본의 상태와 정적 파일 일치 확인
- [ ] 새 배포본에서 실제 AI 계획 호출 확인 (아직 하지 않았다)
- [ ] 당일 복구: 완료한 일과 고정 일정을 보존하고 남은 일만 다시 배치 (예정)
- [ ] 사용자 비교 실험 (예정)

## 문서

| 문서 | 내용 |
| --- | --- |
| [PRD.md](PRD.md) | 무엇을 만드는가: 사용자, 문제, 스토리와 인수 조건, 범위, 성공 지표 |
| [TRD.md](TRD.md) | 어떻게 만드는가: 에이전트, 워크플로, MCP 도구, 인프라, 보안, 테스트 |
| [TDD.md](TDD.md) | 왜 그렇게 정했는가: 결정 기록과 위험 사전 부검 |
| [docs/api-contract.md](docs/api-contract.md) | HTTP API와 SSE 이벤트 계약 |
| [docs/diagrams/](docs/diagrams) | 아키텍처·워크플로 Mermaid 원본 |
| [AGENTS.md](AGENTS.md) | 코딩 에이전트 작업 규칙, 명령, 완료 기준 |
