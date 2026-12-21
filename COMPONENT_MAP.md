# COMPONENT_MAP.md — launcher 不衰減知識庫

> - **Language and Encoding Standards**: All system files, code annotations, memory files (`LLM_MEMORY.md`), and handover logs for this project are uniformly encoded in **UTF-8** and **Traditional Chinese** by default.

層級: L1+L2（L1＝〈六十秒進入狀況〉＋〈專案根本法〉；L2＝〈專案環境〉；規則見 AGENTS.md §0）

## 0. 六十秒進入狀況

- **專案定位**：跨平台（Windows／Linux／macOS）Python 專案啟動器，以單一 Polyglot Batch/Bash 腳本 [run.cmd](run.cmd) 掃描上層目錄之 Python 專案與虛擬環境並互動執行。
- **建置指令**：無（純腳本工具）。
- **測試指令**：手動於 Windows（`cmd /c launcher\run.cmd`）與 Linux／macOS（`./launcher/run.cmd`）分別驗證；改動 Bash 區塊後必以 `cmd /c run.cmd < NUL` 實測 Windows 跳轉未壞。
- **程式碼慣例**：`run.cmd` 整檔維持 **LF 換行**；Bash 區塊（`:windows_start` 之前）嚴格 **ASCII-only**，禁放中文或任何非 ASCII 字元。

---

## 專案根本法（L1；僅 `[plan]` 可刪改）

<!-- LOCKED:START -->

### 最終目標

- （待 user 定案）

### 長期目標

- [ ] 第二階段：Go / Rust / PHP / Vue/React 支援（標準化檢測與啟動邏輯）
- [ ] 第三階段：Java / C++/C / Docker 支援（需更複雜的環境管理）
- [ ] 設定檔系統（`.launcher.config` 或每個專案自訂啟動方式）
- [ ] 智慧快取機制（加速已掃描的專案列表）
- [ ] 快捷鍵/快速訪問（例如 `launcher project-name` 直接跳過菜單）

### 中期目標

- [ ] 實作 HTML 靜態網站啟動（偵測 `index.html`，用系統瀏覽器打開）
- [ ] Node.js 專案支援（偵測 `package.json`，執行 `npm start` / `yarn start`）
- [ ] 統一菜單界面，支援所有已實作的專案類型

### 系統架構

- 單檔 Polyglot `run.cmd` 跨平台啟動器；結構與偵測契約見〈專案環境〉。

### 核心決策與否決

1. **維持單檔 Polyglot `run.cmd`**：跨平台不拆雙檔，支援順序為 Python → HTML → Node.js → 其他。
2. **🚨 Windows `cmd.exe` LF＋非 ASCII 跳轉崩潰** → 已收入 `CR-WIN-006`：`run.cmd` 必須為 LF（否則 Bash heredoc `::WINDOWS_BLOCK` 比對失敗）；但在 LF 檔案下，Bash 區塊一旦出現中文或非 ASCII 字元，`cmd.exe` 解析 `goto :windows_start` 會算錯位置直接把 Bash 當 Batch 執行。解法：**`:windows_start` 之前嚴守純 ASCII**，`:windows_start` 之後的 Windows 區塊不限。
3. **🚨 Windows `cmd.exe` `goto` 迴圈內禁 `call :label`** → 已收入 `CR-WIN-007`：在會被 `goto` 往回重入的區段（如 `:project_menu`）內的 `for`/`if` 區塊若呼叫 `call :子標籤`，`cmd.exe` 會報「找不到指定的批次標籤」；一律改以 inline 邏輯實作（已移除 `:add_file`／`:add_file_if_exists`）。
4. **`core.hooksPath` 屬本機設定**：新 clone 或換機後須依 `AGENTS.md` §0 自檢確認 `core.hooksPath=scripts/hooks`。

### 本專案例外條款

- （無）

### 本專案相關職人主題

- `crafts/windows-gitbash.md`
<!-- LOCKED:END -->

## 專案環境（L2；隨時更新）

### 子檔指路表

| 子檔 path | 觸發情境 |
|-|-|
| （無） | |

### 專案結構與偵測契約

```
launcher/
├── AGENTS.md / CLAUDE.md / GEMINI.md
├── LLM_MEMORY.md / COMPONENT_MAP.md / README.md / LICENSE
├── .gitattributes / scripts/hooks/{pre-commit,commit-msg}
└── run.cmd                  ← Polyglot Batch/Bash 主啟動腳本（LF 換行）
```

- **專案偵測規則**：掃描 `launcher/` 的上層目錄，僅列出同時含 `.venv/` 或 `venv/` 且至少有 1 個 `.py` 檔之資料夾。
- **入口檔自動執行**：依序 `main.py` → `mani.py` → 僅 1 個 `.py`，命中即自動執行；否則顯示選單。`app.py` **不**自動執行（`run.cmd` Bash 段 `if main.py elif mani.py`、Batch 段 `goto run_file` 同邏輯）。
- **選單排序**：`app.py` 置頂（`main.py` 存在時已自動執行、不進選單），其餘 `.py`依目錄列舉序。
- **虛擬環境路徑**：Windows `.venv\Scripts\python.exe`、Unix `.venv/bin/python`（跨平台不可共用，需各自重建）。

---
