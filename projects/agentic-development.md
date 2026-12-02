# Codex를 활용한 Personal AI 개발

[첫 화면](../README.md) · [Personal AI](personal-ai.md) · [개발 자료](../code/personal-ai/CLI_AND_SKILLS_EVIDENCE.md)

**2026년 9–10월 · Personal AI 개발, 에이전트 코딩 학습, Skills·Plugins 구성**

Personal AI를 만들면서 구현은 주로 Codex에 맡겼습니다. 처음에는 원하는 기능만 말했는데, 고치는 도중 생각지 않은 파일까지 바뀌거나 다 됐다는 보고와 실제 상태가 다른 일이 생겼습니다. 그 뒤로는 읽어야 할 원본, 고칠 파일, 건드리면 안 되는 범위, 끝났다고 볼 조건을 구체적으로 적어서 맡겼습니다. 만들어진 코드는 직접 읽고 돌려 봤고, 생각과 다르게 움직이면 원인을 찾은 뒤 다시 고치게 했습니다.

이 과정에서 자료 검색과 대화 연결, Windows 실행 환경, Wiki hook, 학업용 Skill 패키지를 다뤘습니다. 설치가 됐다고 실제로 쓸 수 있는 건 아니었습니다. 호출 경로가 틀렸거나 테스트가 실제 변경을 반영하지 못한 경우가 있어서, 코드와 로그와 원본 상태를 각각 열어 보는 습관이 생겼습니다.

## 작업 방식

```mermaid
flowchart LR
  A[사용할 일과 원본 지정] --> B[수정 파일·보존 범위 정하기]
  B --> C[Codex 구현]
  C --> D[변경 내용과 테스트 읽기]
  D --> E[실제 파일·원본 결과 확인]
  E --> F[수정 요청·통합·사용]
  F --> B
```

학업 일정 실험에서는 과제 마감만 바꾸고 기존 Task의 실행 시각, 우선순위, 상태, 메모는 그대로 둬야 했습니다. 기존 항목을 찾아 필요한 값만 바꾸고, 바꾼 뒤 다시 읽어 보게 했습니다. 몇 번 시험해 보니 쓰기 권한이 너무 넓고 마무리되지 않은 경로가 남아 있어서 자동 쓰기는 접었습니다.

## 오류와 수정

| 작업 | 막힌 지점 | 고친 방법 |
|---|---|---|
| Windows Wiki hook | JSON 파싱 오류, Unix식 Python 호출, CP949 출력 오류 | UTF-8 파일과 Windows 호출 경로를 손보고 Python UTF-8 모드를 켠 뒤 새 프로세스에서 다시 실행 |
| Wiki의 프로젝트 범위 | 다른 저장소의 실행 기록까지 모을 수 있음 | `.wiki/_index.md`가 있는 저장소에서만 로컬 수집. 표식이 없는 저장소에는 쓰지 않게 함 |
| PowerShell Runner | stderr의 진행 문구를 실행 실패로 착각 | `$LASTEXITCODE`로 종료 상태를 보고, `finally`에서 디렉터리와 오류 설정을 되돌림 |
| AI 작업자의 완료 보고 | 테스트는 통과했는데 바뀐 게 없거나 다른 대상을 고침 | 바뀐 파일과 실제 원본을 따로 열어 보고, 실패 기록은 지우지 않음 |
| 같은 내용을 반복 지시 | 새 대화나 다른 도구에서 절차를 매번 다시 설명해야 함 | 다시 쓸 절차를 Skill로 묶고, Markdown으로 직접 지시할 때와 비교 |
| 학업용 Skill | 짧은 질문에도 긴 수업 절차를 돌리거나 설명만 하고 공부를 끝난 것으로 처리 | 바로 답하기·힌트·풀이·대화식 복습을 나누고, 학생이 직접 답해야 끝난 것으로 봄 |

Windows hook은 파일을 다시 쓰고 프로세스를 다시 띄운 뒤 돌아갔습니다. 두 가지를 같이 했기 때문에 처음 파싱 오류가 BOM 때문이었는지는 모릅니다.

## 변경 기록

Skill을 찾지 못하거나 Windows에서 hook이 돌지 않는 문제를 고쳤습니다. 아래는 당시 비공개 개발 저장소의 커밋에서 고른 변경입니다. 개인 경로와 계정 정보는 뺐습니다.

| 날짜 · 원본 커밋 | 문제 | 실제 변경 |
|---|---|---|
| 9/20 · `587b6f9ff4a275598f52aa6704e851b57c56c4d5` | git의 정상 진행 문구가 stderr로 나와 Windows Runner가 멈춤 | 외부 명령을 돌리는 동안 오류 설정을 풀고 종료 코드로 판단, `finally`에서 원래 설정으로 되돌림 |
| 9/26 · `3cad0a3d4bf9813f4f5f6d1a4061da0b2d15a434` | 플러그인이 Skill 경로를 알려 주지 않음 | 플러그인 설정에 `"skills": "./skills/"` 추가 |
| 9/26 · `2427118cfec55ebcd1cb2cc2da14d86bb3207f46` | Windows에서 Python 기반 hook 호출이 잘 안 됨 | 두 lifecycle hook을 Node 스크립트로 호출하도록 변경 |

마지막 변경의 원본 발췌입니다.

```diff
- "command": "python3 ${PLUGIN_ROOT}/hooks/session_start.py"
+ "command": "node ${PLUGIN_ROOT}/hooks/session_start.mjs"
- "command": "python3 ${PLUGIN_ROOT}/hooks/subagent_stop.py"
+ "command": "node ${PLUGIN_ROOT}/hooks/subagent_stop.mjs"
```

원본 저장소는 비공개라 위 SHA로 커밋을 열어 볼 수는 없고, 고른 변경 내용만 옮겼습니다. 당시 lifecycle 플러그인과 지금의 Academic Loop는 다른 패키지입니다.

## Skills·Plugins 개발

Skill이 불리는 조건과 본문 절차를 나누고, 긴 공통 규칙은 참조 문서로 빼는 구성을 비교해 봤습니다. 외부 Skill Forge도 살펴봤지만 기존 Agent Skills의 구조와 평가 방식을 쓰기로 했습니다. 별도 평가 런타임은 설치하지 않고 쓰던 환경에서 시험했습니다.

9월에는 같은 입력과 같은 판정 기준으로 Markdown 직접 지시와 native Skill을 작게 비교해 봤습니다. Codex와 Antigravity에서 각각 돌려 봤고, 그때는 보호해야 할 파일을 건드리거나 끝나지 않았는데 끝났다고 하는 경우가 없었습니다. 어느 쪽이 더 빠르거나 낫다는 비교는 아닙니다.

그 뒤 [Academic Loop 패키지](../code/personal-ai/academic-loop/README.md)를 수업 처리, 복습, 과제, 시험의 네 Skill로 나눴습니다. 이전 자료 재사용, 원문 용어 유지, 학습 상태를 적는 기준, 도구가 없을 때 할 수 있는 일은 참조 문서에 정리했습니다. Discovery Dam에서는 조사 도구 선택과 원자료 보관은 Skill로, URL·중복·기준 버전 처리는 정해진 규칙대로 도는 스크립트로 나눴습니다.

## 관련 소스와 검사

| 자료 | 원본에서 가져온 내용 | 공개본에서 돌려 볼 수 있는 것 |
|---|---|---|
| [Academic Loop](../code/personal-ai/academic-loop/README.md) | 플러그인 설정, 네 Skill, 공통 참조와 agent 설정 | 패키지 구조와 지침 내용 |
| [Discovery Dam 코드](../code/personal-ai/discovery-dam/README.md) | URL·중복·후보·피드백 정리 원본 | 합성 후보로 만든 테스트 |
| [PowerShell 함수](../code/personal-ai/examples/README.md) | 작업 본문·완료 조건 읽기, 경로 선택, 외부 명령 실행 | 로컬 프로세스·문자열 테스트 |
| [JavaScript 판정기](../code/personal-ai/README.md) | 보고 결과·필수 조건·부작용 대조 | 합성 입력 테스트, 외부 호출 없음 |
| [Wiki 조회 기록](../evidence/personal-ai/academic-reuse.json) | 푸리에 계산의 주기·짝홀성·직교성 점검을 예전 글에서 찾아 씀 | 예전 기록을 실제로 다시 쓴 사례 |

저장소 루트에서 PowerShell 함수를 시험합니다.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\code\personal-ai\examples\test-verified-cli-helpers.ps1
```
