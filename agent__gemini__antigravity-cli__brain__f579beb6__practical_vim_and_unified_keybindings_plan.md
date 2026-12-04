# Practical Vim 2nd Edition 통합 실습 환경 & 단축키 일원화 마스터 플랜

## Goal Description
JetBrains 5종(CLion, IntelliJ IDEA, PyCharm, DataGrip, WebStorm), VS Code, 그리고 터미널 환경의 **Vim**과 **Neovim(nvim)**까지 모든 편집기에서 **《Practical Vim, Second Edition》**의 123가지 팁과 플러그인 에뮬레이션을 완벽하게 실습할 수 있도록 설정을 일원화합니다.

또한, `~/githubs/stoneCpp/PROJECT_STRUCTURE.md`의 고도화된 스캐폴드/엔지니어링 아키텍처 패턴을 계승하여, `~/githubs/빔연습하기` 전용 실습 프로젝트를 구축합니다.

---

## Key Decisions Confirmed by User
1. **Leader Key**: `<Space>`를 주(Primary) 리더키로 설정하고, 책 원형의 `\`도 보조로 동시 지원.
2. **단축키 충돌 해결**: 보존할 개인 커스텀 키 없음 확인 → 충돌 없는 표준 일원화 레이아웃으로 전면 적용.
3. **설정 공유 대상**: JetBrains 5종 + VS Code + **CLI Vim (`~/.vimrc`)** + **Neovim (`~/.config/nvim`)** 전체 공유.
4. **전용 실습 저장소**: `~/githubs/빔연습하기`를 `stoneCpp` 아키텍처 패턴으로 신규 생성.

---

## Architecture & Integration Diagram

```mermaid
flowchart TD
    subgraph Core_Config ["Vim 핵심 공통 엔진"]
        BASE_VIM["~/practical-vim/vimrc_practical.vim<br/>(옵션, 검색, 레지스터, 이동, 통합 매핑)"]
    end

    subgraph Terminal_Editors ["터미널 편집기"]
        CLI_VIM["~/.vimrc<br/>(vim-plug + 공통 vimrc 로드)"]
        NVIM["~/.config/nvim/lua/config/keymaps.lua<br/>(LazyVim + 공통 키바인딩 동기화)"]
    end

    subgraph JetBrains_Group ["JetBrains IDEs (CLion, IDEA, PyCharm, DataGrip, WebStorm)"]
        IDEAVIM["~/.ideavimrc<br/>(IdeaVim Plugins + Action 연동)"]
    end

    subgraph VSCode_Group ["Visual Studio Code"]
        VS_SETTINGS["settings.json (VSCodeVim 연동)"]
        VS_KEYS["keybindings.json (JetBrains 단축키 패리티)"]
    end

    subgraph Practice_Project ["/githubs/빔연습하기 (stoneCpp 패턴)"]
        PROJECT_STRUCT["PROJECT_STRUCTURE.md (아키텍처 명세)"]
        GENERATOR["scripts/generate_practice.py (선언적 스캐폴드 엔진)"]
        RUNNER["scripts/practice.sh & check.sh (대화형 러너/검증기)"]
        PRACTICE_DIRS["practice/ch01_the_vim_way/ ~ ch19/"]
    end

    BASE_VIM --> CLI_VIM
    BASE_VIM --> NVIM
    BASE_VIM --> IDEAVIM
    BASE_VIM --> VS_SETTINGS
    IDEAVIM -.->|단축키 통일| VS_KEYS
    BASE_VIM -.->|실습 대상| Practice_Project
```

---

## Proposed Changes

### Component 1: 공통 Vim 코어 및 터미널 편집기 (Vim & Neovim)

#### [MODIFY] `~/practical-vim/vimrc_practical.vim`
- 모든 편집기가 참조하는 단일 진실 공급원(Single Source of Truth).
- 검색(`incsearch`, `hlsearch`, `smartcase`, `ignorecase`), 들여쓰기(2칸), 클립보드(`clipboard+=unnamed`), 스크롤 여백(`scrolloff=5`).
- 리더키: `let mapleader = " "` 및 `let maplocalleader = "\\"`
- 공통 텍스트 오브젝트 및 이동 개선: `nzz`, `Nzz`, visual 줄바꿈(`J`, `K`), visual 들여쓰기 유지(`<`, `>`).

#### [MODIFY] `~/.vimrc`
- `source ~/practical-vim/vimrc_practical.vim` 로드.
- `vim-plug`를 통해 Practical Vim 필수 플러그인 탑재:
  - `tpope/vim-surround` (Tip 85)
  - `tpope/vim-commentary` (주석 토글)
  - `tpope/vim-repeat` (. 반복 확장)
  - `tpope/vim-unimpaired` ([b, ]b, [e, ]e)
  - `peterhoeg/vim-argtextobj` (cia, daa)
  - `kana/vim-textobj-entire` (vie, dae)
  - `inkarkat/vim-ReplaceWithRegister` (griw)
  - `tommcdo/vim-exchange` (cx, Tip 95)
  - `machakann/vim-highlightedyank`
  - `preservim/nerdtree`

#### [MODIFY] `~/.config/nvim/lua/config/keymaps.lua`
- Neovim(LazyVim) 환경에 공통 단축키(`leader ff`, `leader fg`, `leader e`, `leader t`, `leader cf`, `leader cr` 등)를 매핑하여 JetBrains/VS Code와 100% 동일한 키 감각 제공.

---

### Component 2: JetBrains 제품군 (`~/.ideavimrc`)
CLion, IntelliJ IDEA, PyCharm, DataGrip, WebStorm이 공통으로 읽는 메인 설정.

#### [MODIFY] `~/.ideavimrc`
- `source ~/practical-vim/vimrc_practical.vim`
- IdeaVim 플러그인 에뮬레이션 활성화:
  - `set surround`, `set commentary`, `set argtextobj`, `set textobj-entire`
  - `set replaceWithRegister`, `set exchange`, `set unimpaired`, `set matchit`
  - `set highlightedyank`, `set multiple-cursors`, `set which-key`
- JetBrains IDE Actions 매핑:
  - 파일/검색: `<leader>ff` (GotoFile), `<leader>fg` (FindInPath), `<leader>/` (SearchEverywhere)
  - 탐색기: `<leader>e` (ActivateProjectToolWindow)
  - 터미널: `<leader>t` (ActivateTerminalToolWindow)
  - 코드: `<leader>cf` (ReformatCode), `<leader>cr` (RenameElement), `<leader>ca` (ShowIntentionActions)
  - 버퍼/탭: `<leader>bd` (CloseContent), `<leader>bn` (NextTab), `<leader>bp` (PreviousTab)
  - 분할창: `<leader>sv` (SplitVertically), `<leader>sh` (SplitHorizontally)
  - 창 이동: `<C-h>`, `<C-j>`, `<C-k>`, `<C-l>`
  - 코드 네비게이션: `gd` (GotoDeclaration), `gr` (FindUsages)

---

### Component 3: VS Code (`settings.json` 및 `keybindings.json`)

#### [MODIFY] `~/Library/Application Support/Code/User/settings.json`
- `vim.leader`: `"<space>"`
- `vim.surround`: `true`, `vim.commentary`: `true`, `vim.replaceWithRegister`: `true`, `vim.highlightedyank.enable`: `true`
- `vim.normalModeKeyBindingsNonRecursive`: JetBrains와 정확히 동일한 `<leader>...` 액션 매핑.

#### [MODIFY] `~/Library/Application Support/Code/User/keybindings.json`
- JetBrains 표준 macOS 네이티브 단축키 완벽 일치:
  - `⌥Enter` (`alt+enter`): Quick Fix (`editor.action.quickFix`)
  - `⌘⌥L` (`cmd+alt+l`): Format Document (`editor.action.formatDocument`)
  - `⇧F6` (`shift+f6`): Rename Symbol (`editor.action.rename`)
  - `⌘B` (`cmd+b`): Go to Definition (`editor.action.revealDefinition`)
  - `⌥F12` (`alt+f12`): Toggle Terminal (`workbench.action.terminal.toggleTerminal`)
  - `⌘⇧F` (`cmd+shift+f`): Find in Files (`workbench.action.findInFiles`)
  - `⌘1` (`cmd+1`): Toggle Explorer

---

### Component 4: 신규 실습 프로젝트 `~/githubs/빔연습하기` (stoneCpp 아키텍처)

`stoneCpp/PROJECT_STRUCTURE.md`의 핵심 아키텍처를 그대로 반영:
1. **선언적 메타데이터 & 생성기 분리**: `scripts/data/tips_data.py` + `scripts/generate_practice.py`
2. **자가완비형(Self-contained) 실습 단위**:
   - `practice/chXX_.../tipYY_.../`
     - `README.md`: 개념 설명, 원서 Tip 번호 & 페이지, 목표, 단계별 키 시퀀스(`A;<Esc>j.j.`), 예상 결과
     - `practice.txt` (또는 언어별 파일): 사용자가 실습을 수행할 소스
     - `expected.txt`: 정답 결과물
3. **대화형 러너 및 검증기**:
   - `scripts/practice.sh <tip_num>`: 해당 실습 항목을 CLI(vim/nvim) 또는 GUI(IDEA/VSCode)로 즉시 열어줌.
   - `scripts/check.sh <tip_num>`: 사용자의 편집 결과(`practice.txt`)와 `expected.txt`를 `diff -u`로 비교 채점.
4. **표준 문서화**:
   - `PROJECT_STRUCTURE.md`: stoneCpp를 벤치마크한 빔연습하기 아키텍처 명세서.
   - `README.md`: 전체 21개 챕터, 123개 팁 진행도 대시보드 및 원클릭 퀵스타트.
   - `PRACTICAL_VIM_MAP.md`: 모든 키맵, 레지스터, 모션, 텍스트 오브젝트 빠른 색인.

---

## Verification Plan

### Automated Tests
1. **스크립트 구문 및 JSON 유효성 검사**:
   - `python3 -m py_compile scripts/generate_practice.py`
   - `jq . settings.json`, `jq . keybindings.json` 파싱 검증
   - `vim -u ~/.vimrc -e -s -c "q"` (설정 에러 없이 정상 로드되는지 헤드리스 검증)
2. **실습 스캐폴드 생성 검증**:
   - `generate_practice.py` 실행 후 챕터별 `README.md`, `practice.*`, `expected.*` 생성 여부 확인.
   - `scripts/check.sh`가 동일 파일에 대해 PASS 판정을 내리는지 자체 테스트.

### Manual Verification
1. **터미널 Vim/Neovim**:
   - `vim` 실행 후 `<Space>w`, `<Space>q`, `cs"'`, `gcc` 동작 확인.
   - `nvim` 실행 후 동일 키 동작 확인.
2. **JetBrains (CLion / PyCharm 등)**:
   - 에디터에서 `:source ~/.ideavimrc` 실행.
   - `<Space>ff` (파일 검색), `<Space>e` (탐색기 토글), `<Space>t` (터미널), `cs"'`, `gcc` 확인.
3. **VS Code**:
   - `<Space>ff`, `<Space>e`, `<Space>t`, `⌥Enter`, `⌘⌥L`, `⇧F6` 확인.
4. **빔연습하기 프로젝트**:
   - `./scripts/practice.sh 1` 실행하여 Tip 1 실습 열기 확인.
   - `./scripts/check.sh 1` 채점 동작 확인.
