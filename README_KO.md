# After Effects MCP Custom

Adobe After Effects를 Codex 같은 MCP 클라이언트에서 조회·제어하기 위한 로컬 MCP 서버입니다. Node.js MCP 서버와 After Effects ScriptUI 패널이 `Documents/ae-mcp-bridge` 폴더의 JSON 파일을 통해 명령과 결과를 주고받습니다.

이 문서는 Windows의 After Effects 2026 + Codex Desktop 조합을 중심으로 설치부터 검증, 문제 해결, 업데이트, 제거까지 한 번에 정리합니다. macOS와 다른 MCP 클라이언트용 경로도 함께 설명합니다.

## 현재 커스텀 내용

- 기반 소스: [Dakkshin/after-effects-mcp](https://github.com/Dakkshin/after-effects-mcp) `main`, 기준 커밋 `88d5fbf`
- After Effects 2021~2026 자동 탐색 및 Windows/macOS 패널 설치 지원
- Codex Desktop/CLI/IDE가 공유하는 STDIO MCP 설정 예시 추가
- 원저자 PC 경로가 들어 있던 `.mcp.json`을 `build/index.js` 상대 경로로 수정
- Windows After Effects 2026 설치, 패널 활성화, Codex 등록, 검증 및 제거 절차 문서화
- MCP 서버와 ExtendScript 기능 소스 자체는 위 upstream 기준과 동일

## 동작 구조

```text
Codex 또는 MCP 클라이언트
        │ STDIO
        ▼
Node.js MCP 서버 (build/index.js)
        │ ae_command.json / ae_mcp_result.json
        ▼
~/Documents/ae-mcp-bridge
        ▲ 주기적으로 명령 확인
        │
After Effects ScriptUI 패널 (mcp-bridge-auto.jsx)
        │
        ▼
After Effects 프로젝트와 레이어
```

Codex는 필요할 때 Node.js 서버를 자동으로 시작합니다. Codex에 등록한 경우 별도 터미널에서 `npm start`를 계속 실행할 필요는 없습니다. After Effects에서는 브리지 패널을 열고 `Auto-run commands`를 켜 두어야 합니다.

## 주요 기능

- 프로젝트 정보와 컴포지션 목록 조회
- 컴포지션 생성 및 설정 변경
- 텍스트, 도형, 솔리드, 카메라, 널 레이어 생성
- 레이어 속성 일괄 변경, 복제, 삭제, 2D/3D, 블렌드 모드, 트랙 매트 설정
- 키프레임과 표현식 설정
- 마스크 생성 및 변경
- 효과와 사전 정의 효과 템플릿 적용
- `aftereffects://compositions` MCP 리소스와 공통 작업 프롬프트 제공

> 일부 명령은 현재 프로젝트를 실제로 변경합니다. 중요한 `.aep` 파일은 먼저 복사본을 만들고, 처음에는 조회 명령인 `listCompositions`, `getProjectInfo`, `getLayerInfo`로 연결을 확인하세요.

## 요구 사항

- Adobe After Effects 2021~2026
- Node.js 18 이상, Node.js 22 권장
- npm과 Git
- Windows에서 패널을 자동 설치할 때 관리자 권한
- After Effects의 `Allow Scripts to Write Files and Access Network` 권한

2026-07-16에 다음 환경에서 확인했습니다.

| 항목 | 확인 버전 |
|---|---|
| Adobe After Effects | 2026, 26.3 |
| Node.js | 22.22.3 |
| npm | 10.9.8 |
| MCP 클라이언트 | Codex Desktop |

## 1. 저장소 설치와 빌드

PowerShell, 명령 프롬프트 또는 터미널에서 실행합니다.

```bash
git clone https://github.com/yohaey/aftereffect_mcp_custom.git
cd aftereffect_mcp_custom
npm ci
npm run build
```

`npm run build`가 완료되면 다음 파일이 생겨야 합니다.

```text
build/index.js
build/scripts/mcp-bridge-auto.jsx
```

개발 중 의존성을 갱신하려는 경우에는 `npm install`을 사용할 수 있습니다. 그대로 재현할 때는 잠금 파일을 따르는 `npm ci`를 권장합니다.

## 2. After Effects 브리지 패널 설치

### 자동 설치

```bash
npm run install-bridge
```

설치 스크립트는 2026부터 2021까지 순서대로 설치된 After Effects를 찾고, 가장 최신 버전의 `ScriptUI Panels` 폴더에 `mcp-bridge-auto.jsx`를 복사합니다.

Windows에서는 UAC 관리자 승인 창이 열릴 수 있습니다. 설치 후 After Effects가 이미 실행 중이었다면 완전히 종료했다가 다시 실행하세요.

### Windows 수동 설치

자동 설치가 권한 오류로 실패하면 관리자 PowerShell에서 저장소 루트를 현재 폴더로 연 뒤 실행합니다.

```powershell
$source = (Resolve-Path '.\build\scripts\mcp-bridge-auto.jsx').Path
$target = 'C:\Program Files\Adobe\Adobe After Effects 2026\Support Files\Scripts\ScriptUI Panels\mcp-bridge-auto.jsx'
Copy-Item -LiteralPath $source -Destination $target -Force
```

After Effects 버전이 다르면 대상 경로의 연도만 바꾸세요.

### macOS 수동 설치

```bash
sudo cp build/scripts/mcp-bridge-auto.jsx \
  "/Applications/Adobe After Effects 2026/Scripts/ScriptUI Panels/mcp-bridge-auto.jsx"
```

After Effects 버전이 다르면 애플리케이션 폴더 이름의 연도를 바꾸세요.

## 3. After Effects 설정

1. After Effects를 실행합니다.
2. Windows에서는 `Edit > Preferences > Scripting & Expressions`, macOS에서는 `After Effects > Settings > Scripting & Expressions`를 엽니다.
3. `Allow Scripts to Write Files and Access Network`를 켭니다.
4. 설정을 적용하고 After Effects를 다시 시작합니다.
5. `Window > mcp-bridge-auto.jsx`를 엽니다.
6. 패널의 `Auto-run commands`를 켭니다.

패널이 명령을 처음 처리하면 사용자 문서 폴더에 다음 파일이 만들어집니다.

```text
~/Documents/ae-mcp-bridge/ae_command.json
~/Documents/ae-mcp-bridge/ae_mcp_result.json
```

## 4. Codex에 MCP 서버 등록

Codex Desktop, Codex CLI, Codex IDE 확장은 같은 `config.toml` MCP 설정을 공유합니다. 공식 설명은 [OpenAI Codex MCP 문서](https://learn.chatgpt.com/docs/extend/mcp)에서 확인할 수 있습니다.

### 방법 A: Codex Desktop 설정 화면

1. Codex Desktop의 `Settings > MCP servers`를 엽니다.
2. `Add server`를 선택합니다.
3. 이름은 `AfterEffectsMCP`, 유형은 `STDIO`로 설정합니다.
4. 명령에 Node.js 실행 파일, 인수에 이 저장소의 `build/index.js` 절대 경로를 넣습니다.
5. 저장한 뒤 Codex를 재시작합니다.

Windows 기본 Node.js 설치 예시는 다음과 같습니다.

```text
Command: C:\Program Files\nodejs\node.exe
Args:    C:\absolute\path\to\aftereffect_mcp_custom\build\index.js
```

### 방법 B: `config.toml` 직접 편집

사용자 전역 설정은 Windows의 `%USERPROFILE%\.codex\config.toml`, macOS/Linux의 `~/.codex/config.toml`에 있습니다. 기존 파일을 백업한 다음 아래 블록을 한 번만 추가합니다.

Windows:

```toml
[mcp_servers.AfterEffectsMCP]
command = 'C:\Program Files\nodejs\node.exe'
args = ['C:\absolute\path\to\aftereffect_mcp_custom\build\index.js']
startup_timeout_sec = 120
```

macOS:

```toml
[mcp_servers.AfterEffectsMCP]
command = '/absolute/path/to/node'
args = ['/absolute/path/to/aftereffect_mcp_custom/build/index.js']
startup_timeout_sec = 120
```

`command`와 `args`에는 예시 문구가 아니라 현재 PC의 실제 절대 경로를 넣어야 합니다. Node.js 경로는 Windows에서 `Get-Command node`, macOS에서 `which node`로 확인할 수 있습니다.

프로젝트별 `.codex/config.toml`에도 같은 설정을 넣을 수 있지만, Codex가 신뢰한 저장소에서만 로드됩니다. 여러 프로젝트에서 After Effects를 사용할 경우에는 사용자 전역 설정이 편리합니다.

### 다른 `.mcp.json` 호환 클라이언트

저장소 루트의 `.mcp.json`은 `build/index.js` 상대 경로를 사용합니다. 클라이언트가 저장소 루트를 작업 디렉터리로 삼는 경우 그대로 사용할 수 있습니다. 작업 디렉터리가 다르면 해당 클라이언트 설정에서 `build/index.js`를 절대 경로로 바꾸세요.

## 5. 연결 검증

### 빌드와 패널 파일 확인

Windows PowerShell:

```powershell
Test-Path '.\build\index.js'
Test-Path '.\build\scripts\mcp-bridge-auto.jsx'
node --check '.\build\index.js'
```

After Effects 2026 설치본과 빌드 파일이 같은지 확인하려면 다음 명령을 사용합니다.

```powershell
Get-FileHash -Algorithm SHA256 '.\build\scripts\mcp-bridge-auto.jsx', 'C:\Program Files\Adobe\Adobe After Effects 2026\Support Files\Scripts\ScriptUI Panels\mcp-bridge-auto.jsx'
```

두 해시가 같아야 합니다.

### Codex와 After Effects 왕복 확인

1. After Effects에서 브리지 패널과 `Auto-run commands`를 켭니다.
2. Codex를 재시작한 뒤 MCP 서버 목록에서 `AfterEffectsMCP`를 확인합니다. CLI에서는 `codex mcp list`, TUI에서는 `/mcp`를 사용할 수 있습니다.
3. `get-help` 도구를 호출합니다.
4. `run-script`를 다음 입력으로 호출합니다.

```json
{
  "script": "listCompositions",
  "parameters": {}
}
```

5. 잠시 후 `get-results`를 호출합니다.
6. 컴포지션 배열이 반환되고 `ae_command.json`의 `status`가 `completed`이면 왕복 통신이 된 것입니다.

Windows에서 파일을 직접 확인할 수도 있습니다.

```powershell
Get-Content -Raw -Encoding UTF8 "$HOME\Documents\ae-mcp-bridge\ae_command.json"
Get-Content -Raw -Encoding UTF8 "$HOME\Documents\ae-mcp-bridge\ae_mcp_result.json"
```

## MCP 도구와 명령

서버가 직접 노출하는 주요 도구는 다음과 같습니다.

- `run-script`, `get-results`, `get-help`
- `create-composition`
- `setLayerKeyframe`, `setLayerExpression`
- `apply-effect`, `apply-effect-template`
- `mcp_aftereffects_applyEffect`, `mcp_aftereffects_applyEffectTemplate`
- `mcp_aftereffects_get_effects_help`
- `test-animation`, `run-bridge-test`

`run-script`가 허용하는 브리지 명령에는 다음 항목이 포함됩니다.

- 조회: `listCompositions`, `getProjectInfo`, `getLayerInfo`
- 생성: `createComposition`, `createTextLayer`, `createShapeLayer`, `createSolidLayer`, `createCamera`
- 변경: `setLayerProperties`, `batchSetLayerProperties`, `setCompositionProperties`
- 애니메이션: `setLayerKeyframe`, `setLayerExpression`
- 효과: `applyEffect`, `applyEffectTemplate`
- 레이어/마스크: `duplicateLayer`, `deleteLayer`, `setLayerMask`
- 진단: `bridgeTestEffects`, `test-animation`

## 문제 해결

| 증상 | 확인할 내용 |
|---|---|
| Codex에 서버가 보이지 않음 | `config.toml` 테이블 중복과 절대 경로를 확인하고 Codex를 완전히 재시작합니다. |
| 명령은 대기열에 들어가지만 결과가 안 나옴 | After Effects의 패널이 열려 있는지, `Auto-run commands`가 켜졌는지, 스크립트 파일 쓰기 권한이 켜졌는지 확인합니다. |
| `get-results`가 오래된 결과를 반환함 | 패널 로그와 `ae_mcp_result.json` 수정 시간을 확인한 뒤 조회 명령을 다시 실행합니다. |
| `Window` 메뉴에 패널이 없음 | 설치 대상 폴더와 파일명을 확인하고 After Effects를 완전히 재시작합니다. |
| `npm run install-bridge`가 권한 오류로 실패함 | 관리자 권한으로 다시 실행하거나 위의 수동 복사 절차를 사용합니다. |
| Node 서버가 시작되지 않음 | `node --check build/index.js`를 실행하고 Codex 설정의 Node.js 및 빌드 파일 경로를 확인합니다. |
| 통신 JSON이 서로 다른 폴더에 생김 | OS의 문서 폴더가 OneDrive 등으로 리디렉션됐는지 확인합니다. Node 서버와 AE 패널이 같은 `ae-mcp-bridge` 폴더를 사용해야 합니다. |
| 효과 이름 오류 | `mcp_aftereffects_get_effects_help`로 After Effects 내부 `matchName`을 확인합니다. |

## 업데이트

```bash
git pull --ff-only origin main
npm ci
npm run build
npm run install-bridge
```

After Effects가 실행 중이었다면 재시작합니다. `config.toml`의 저장소 위치가 바뀌지 않았다면 Codex 설정은 다시 만들 필요가 없습니다.

upstream 변경을 직접 비교하려면 다음 원본 저장소를 참고하세요.

```text
https://github.com/Dakkshin/after-effects-mcp
```

## 제거

1. Codex의 `config.toml`에서 `[mcp_servers.AfterEffectsMCP]` 블록을 제거하거나 `enabled = false`를 추가합니다.
2. After Effects의 `ScriptUI Panels` 폴더에서 `mcp-bridge-auto.jsx`를 제거합니다.
3. 필요하면 `~/Documents/ae-mcp-bridge` 폴더의 명령/결과 JSON을 제거합니다.
4. Codex와 After Effects를 재시작합니다.
5. 저장소 폴더는 더 이상 필요하지 않을 때 별도로 삭제합니다.

## 프로젝트 구조

```text
src/index.ts                         Node.js MCP 서버
src/scripts/mcp-bridge-auto.jsx     After Effects 자동 실행 패널
src/scripts/*.jsx                   개별 ExtendScript 기능
install-bridge.js                   AE 버전 탐색 및 패널 설치
build/                              npm run build 생성물, Git 제외
.mcp.json                           프로젝트 기반 MCP 설정 예시
README.md                            upstream 영문 안내
README_KO.md                         이 한국어 통합 가이드
```

## 라이선스와 출처

원본 프로젝트와 이 저장소는 MIT 라이선스를 따릅니다. 자세한 내용은 [LICENSE](LICENSE)를 확인하세요. 원본 구현의 출처는 [Dakkshin/after-effects-mcp](https://github.com/Dakkshin/after-effects-mcp)입니다.
