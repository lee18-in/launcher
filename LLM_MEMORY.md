# LLM_MEMORY.md — 工作記憶(agent 讀寫;規則見 AGENTS.md,勿在此重複)

> - **Language and Encoding Standards**: All system files, code annotations, memory files (`LLM_MEMORY.md`), and handover logs for this project are uniformly encoded in **UTF-8** and **Traditional Chinese** by default.

層級: L3 工作記憶（規則見 AGENTS.md）

## A. 目前狀態(每次交接必更新)

- 目前階段: plan（user 2026-12-21 一次授權切 plan 遷移 v22，完成後切回 build；前 build）
- 最後更新: 2026-12-21 09:55 / 當時階段: plan
- 交接基準 commit: 78ac838 [build] 依 user 裁示 1A 修正入口檔自動執行文件以符合 run.cmd
- 進行中任務: 修復 Windows 批次檔相容性，支援多語言啟動
- 阻塞點: Python 虛擬環境跨平台檢查還沒做（待審已於 2026-12-03 15:05 審結）。
## B. 規劃(規劃階段 [plan] 專屬區;狀態: 草稿 | 已定案)

### B1. 架構決策(已定案後鎖定,建置/維運階段不得改)

| # | 決策 | 理由 | 狀態 |
|---|------|------|------|
| 1 | 維持 Polyglot Batch/Bash 單檔 `run.cmd` | 跨平台無需複製或切換，用戶體驗最簡單 | 已定案 |
| 2 | LF 換行 + Bash 區塊 ASCII-only | Windows cmd.exe parser bug 規避（見 README ⚠️） | 已定案 |
| 3 | 多語言支援分階段推進（Python → HTML → Node.js → 其他） | 複雜度遞增，先驗證再擴展 | 已定案 |

### B2. 短期目標(本週)

- [ ] 完成 Python 虛擬環境跨平台檢查（預檢現有.venv是否與當前OS相容）
- [ ] 驗證 run.cmd 在 Windows/Linux/macOS 上的 polyglot 執行正確性
- [ ] 若遇到新的 polyglot bug，補充到 README 〈已知踩過的坑〉

<!-- 中／長期目標屬 L1，見同 dir COMPONENT_MAP.md〈專案根本法〉 -->

## C. 交接日誌(只追加,不刪改;最新在最上,每筆一個小節)

### 2026-12-21 09:55 [plan] Claude Code (Opus 5.5) 雲端

- 完成了什麼: user 12-21 授權 v22 遷移；依 D42 整份覆蓋 Online v21→v22（舊版留存 Git hash `3c0e58a`）；補配套 0 檔；守原交接基準。
- 驗證方式: ①③ finalize 已驗；②完成（原§2 已定案決策與不可破壞地雷→L1 核心決策；§1 結構偵測契約→L2；六十秒留首）；④完成（已核§2 地雷1～4：2 Windows cmd LF＋非ASCII、3 goto 內禁 call 標 #職人候選；4…）；AGENTS.md 與 bundled v22 逐 byte 一致（16,234 B）。
- 下一個 agent 該做什麼: 本次改動需要審閱：`git diff 78ac838..HEAD` 核對 Online v22 條文一致且 A 區進行中任務未改寫。等待 new session（或 `/clear` 清空 context，建議換模型）審閱。
- 地雷警告: 禁自審；未經 user 明示不 push；配套警告 無；hooksPath 保留。

### 2026-12-17 11:04 [build] Claude Code (Opus 5.5)

- 完成了什麼: 自母倉 `Andy_AI_AGENT_WorkFlow` 同步模板 6 雙 hook 至 `hook-rev: 1`（D52 五檢：日誌時間、鎖定區保護、md 相對連結、韓文、已刪字串殘留；缺 perl 自動略過）；`AGENTS.md` 未變（仍 v21）。經 `workflow_upgrade.py --apply`。
- 驗證方式: 本倉 hook 與母倉 `cmp` byte 一致；母倉 `run_tests.py` 5/5 PASS（hooks 87）。使用者已審閱結案（母倉 user 2026-12-17 11:03「我看過 直接部屬」）。
- 下一個 agent 該做什麼: 無。若 D52 誤擋：修內容或改走 `[plan]`，禁 `--no-verify`；誤報回報母倉（D52 步驟⑤試行 2 週統計）。
- 地雷警告: 新 hook 依賴 perl（macOS/Git for Windows 內建）。

### 2026-12-03 15:05 [build] Claude Code

- 完成了什麼: new session（`/clear` 後）審〈阻塞點〉`9be0628..78ac838`**通過**：11-23 補建 `COMPONENT_MAP.md`（Polyglot、LF、`:windows_start` 前純 ASCII、`goto` 迴圈禁 `call :label`）與 12-03 依 1A 改文件皆合 `run.cmd`——自動執行僅 `main.py`→`mani.py`→單檔，`app.py` 只置頂（Bash 102–126、Batch 192–216 行）；`README.md` 無殘留「app.py 自動」；`AGENTS.md`／`pre-commit` 與母倉一致。覆寫交接基準。
- 驗證方式: `git diff 9be0628..HEAD`；`grep -n 'app.py\|mani.py'`；`file run.cmd`＝ASCII、CR 0、`:windows_start` 前非 ASCII 0；`cmp` 母倉。未實跑 `run.cmd`。
- 下一個 agent 該做什麼: B2 第 1 項 Python 虛擬環境跨平台檢查（預檢 `.venv` 與當前 OS 相容）。
- 地雷警告: 無。

### 2026-12-03 14:52 [build] Claude Code

- 完成了什麼: 依 user 裁示 1A 改文件照 `run.cmd` 實寫：`COMPONENT_MAP.md` 入口檔改「`main.py`→`mani.py`→單檔 自動執行，`app.py` 只置頂不自動」＋選單排序；`README.md` 功能特性、選單範例、優先級與自動執行段同步。`run.cmd` 未動。
- 驗證方式: `grep -n 'app.py\|mani.py'` 對照 `run.cmd` Bash 117–120、Batch 209–216 行。未實跑 `run.cmd`。
- 下一個 agent 該做什麼: 本次改動需要審閱：`git diff 9be0628..HEAD -- COMPONENT_MAP.md README.md` 核文件與 `run.cmd` 行為一致、無殘留「app.py 自動」敘述（修正者即本 session，禁自審）。 等待 new session（或 /clear 清空 context，建議換模型）審閱。
- 地雷警告: 無。

### 2026-12-03 14:44 [build] Claude Code

- 完成了什麼: new session 審〈阻塞點〉`9be0628..f06eec4`（補建 `COMPONENT_MAP.md`）**不通過**：Polyglot 契約、LF、`:windows_start` 前純 ASCII、`goto` 迴圈禁 `call :label` 皆正確；但〈入口檔優先級〉寫 `main.py > app.py > mani.py` 且自動執行，`run.cmd` 實際只自動跑 `main.py`→`mani.py`，`app.py` 僅排選單第 2（Bash 117–120、Batch 209–216 行）；`README.md` 17、110–118 行同錯。依 §2.1 不自修，守原基準。
- 驗證方式: `file run.cmd`＝ASCII、CR 數 0；`grep -n` 對照入口邏輯。
- 下一個 agent 該做什麼: 等 user 裁示：A 改文件照實寫，或 B 改 `run.cmd` 讓 `app.py` 也自動執行；修後交 new session 審。
- 地雷警告: 本 session 設 `core.hooksPath=scripts/hooks`（原空）並 `chmod +x`。

### 2026-11-30 15:37 [build] Claude Code (Opus 5.5)

- 完成了什麼: user 選 `2A` 簽結 A 類（純 Online 升版、`pre-commit` 同步、升版日誌清理），記**使用者已審閱結案**，自〈阻塞點〉移除對應 2 項；B／C 類未簽結，守原交接基準（僅改本檔免審）。
- 驗證方式: 全倉 35 份 `AGENTS.md` 與 8 份 `pre-commit` 和母倉 `cmp` 一致；未跑 test（未動 code）。
- 下一個 agent 該做什麼: 由 new session 審閱〈阻塞點〉所列待審項。
- 地雷警告: 無。

### 2026-11-27 21:45 [build] Antigravity (Gemini 4 Hydrogen)

- 完成了什麼: 依 `1A` 從母倉(`36e5a6a`)同步修復 macOS Bash 3.2.57 相容之 `scripts/hooks/pre-commit`（抽 `is_exempt_const_file()`），依 §0 下壓 `14:50` 待審入〈阻塞點〉並守原基準 `9be0628`。為何改：修 macOS `/bin/sh` 語法錯。
- 驗證方式: `cmp -s` 與母倉 `pre-commit` 一致(6,143 B)；`/bin/sh -n` 過；`hooksPath=scripts/hooks`；`<16KB`/`<10KB`/`<=1200B`。
- 下一個 agent 該做什麼: 本次改動需要審閱：`git diff 473ded5..HEAD -- scripts/hooks/pre-commit` 核與母倉一致並併審〈阻塞點〉。等待 new session（或 `/clear` 清空 context）審閱。
- 地雷警告: 依 1A 帶待審推遠端(D42，push≠審結)；禁自審。

### 2026-11-27 14:50 [build] Antigravity (Gemini 4 Neon)

- 完成了什麼: 依 user「開工 做完再推」將本倉全部工作流同步至 Online v19（D45 純憲法同步免寫記憶）並更新 `scripts/hooks/pre-commit`；依 user 指示清理 v10～v18 純升版洗版日誌與假下壓（保留全部實質專案紀錄與待審）。
- 驗證方式: `AGENTS.md`（13,590 B/95L）與 `scripts/hooks/pre-commit` 與母倉逐 byte 一致；`workflow_scan` v19 clean、`check_hooks` OK、記憶檔全合規。
- 下一個 agent 該做什麼: 本次改動需要審閱：核對 `scripts/hooks/pre-commit` 與記憶清理未傷任何專案待審（日後純同步憲法不再觸碰記憶檔）。等待 new session 審閱。
- 地雷警告: 依 user 明示驗證後推送（D42，push≠審結）；禁自審。

### 2026-11-23 17:00 [build] 使用工具: Antigravity

- 完成了什麼: 依使用者 2A 補建 `COMPONENT_MAP.md`（遷移舊 E 區、B1 決策及 `README.md` 兩項 Windows `cmd.exe` 硬地雷：LF+非 ASCII 跳轉崩潰、`goto` 迴圈禁 `call :label`），啟用本機 `core.hooksPath=scripts/hooks` 並覆蓋基準 `9be0628`；未改腳本。為何改：補齊 v13 三檔。
- 驗證方式: `git config --get core.hooksPath`=`scripts/hooks`；對讀 `README.md` 與 `LLM_MEMORY.md`；`python3` 驗本筆 `<1200 B`、C 區 `<10 KB`、`COMPONENT_MAP <16 KB`。
- 下一個 agent 該做什麼: 本次改動需要審閱：核對 `COMPONENT_MAP.md` 完整收錄 Polyglot 契約與兩項 `cmd.exe` 地雷。等待 `new session` 審閱。
- 地雷警告: 接手自檢原 `core.hooksPath` 空，已設 `scripts/hooks` 並 `chmod +x`；僅本地提交未 `push`。

## D. 已封存結論(自〈交接日誌〉搬入,唯讀)

- 2026-07-05～11-18 19:39（均已簽結，契約與 `cmd.exe` 地雷已收錄 `COMPONENT_MAP.md`）：導入 Playbook v2（搬出 README 規劃、裝 Git Hook）→v9（`e9d936b`，補 `.gitattributes` LF、啟用 `core.hooksPath`、遷移交接基準）→v10→v11（`8155628`）→v12（`22ec5bb`）→v13（`21fa02a`，11-18 19:39 使用者簽結）。

## E. 專案技術脈絡

（已於 2026-11-23 依 AGENTS.md §5 移入 [COMPONENT_MAP.md](COMPONENT_MAP.md)）
