# Tools — macOS 工具整合插件 (macOS Tool Integration Plugin)

提供 Apple 原生應用程式的 CLI 技能，統一由既有工具操作使用者資料：

| 技能 (Skill) | CLI | 用途 |
| :--- | :--- | :--- |
| `apple-calendar` | `accli` | 行事曆事件與空檔查詢 (archive) |
| `apple-email` | `email` | Apple Mail 郵件讀寫與整理 (archive) |
| `apple-notes` | `notes` | Apple Notes 筆記與資料夾管理 |
| `apple-reminders` | `remindctl` | 提醒事項與清單管理 |

`apple-reminders` 由分類層的 `skills/` 提供, `apple-calendar` 已移到 `skills/archive/`；
`apple-email` 與 `apple-notes` 分別由 `archive/macemailapp/` 與 `macnotesapp/` submodule 提供。

以及本分類其他工具的 CLI 技能：

| 技能 (Skill) | CLI | 用途 | 來源 |
| :--- | :--- | :--- | :--- |
| `autop` | `autop` | 單一入口啟動本機 LLM CLI | `autop/` |
| `img` | `img` | 圖片格式轉換、尺寸調整與影像屬性檢視 | `img/` |
| `maccontact` | `maccontact` | 查詢 macOS 通訊錄的人, 公司, 群組與彼此的關聯, 並補充資料 | `maccontact/` |
| `mdserver` | `mdserver` | 本機 Markdown 目錄預覽伺服器 | `mdserver/` |
| `pm2` | `pm2` | 常駐程序、cron 任務與日誌管理 | `pm2/` |
| `imagine` | — | 透過 proxy 產生圖片 | `proxy/` |
| `skills-cli` | `skills` | 安裝/移除各 agent 的 skill 與 subagent, 列出 session | `skills-cli/` |
| `ocr_agent` | `ocr_agent` | 視覺模型 OCR, 依 task 判讀文件影像並歸檔 | `ocr_agent/` |
| `ocr_agent-pdf` | `ocr_agent pdf` | 就地移除 PDF 開啟密碼與 qpdf 操作 | `ocr_agent/` |
| `port-usage` | `port` | 83xx/85xx 埠號分段、取號、曝光面稽核與 port 衝突排查 | `port/` |
| `vdl` | `vdl` | 用 vdl 從 YouTube, Instagram, TikTok 等平台下載 mp3 / mp4 | `vdl/` |
| `disk-analyze` | `dux` | 磁碟空間分析, 找出最大目錄與可清理項目 | `dux/` |
| `voice` | — | 在 voice 專案以 pnpm 啟動語音模型伺服器 | `voice/` |
| `ptt-research` | `ptt-agent` | 搜尋與閱讀 PTT 看板, 文章與精華區 | `ptt-agent/` |

## 專案清單 (Projects)

`tools/` 同時是 20 個獨立工具 repo 的分類容器 (git submodule)。每個專案自帶統一介面 (README.md / CLAUDE.md / AGENTS.md / README.todo / docs/)；一句話用途取自各專案 README 第一段。資料庫遷移不在這張表, 見 [docs/rdb-migration](docs/rdb-migration/README.md).

| 專案 (Project) | 一句話用途 (Purpose) | 主要技術 (Tech) | 型態 (Type) |
| :--- | :--- | :--- | :--- |
| `auth` | agentsdk 家族的 LLM provider 認證模組 | Go | submodule |
| `autop` | 單一入口啟動已設定的本機 LLM CLI (claude / codex / grok 等) | Go (cobra) | submodule |
| `dux` | 高效能單次磁碟空間分析器 | Go (gosdk) | submodule |
| `img` | webp / jpg / png 互轉、尺寸調整與只讀檔頭的影像屬性報告 | Go (gosdk) | submodule |
| `maccontact` | 抓取 macOS 通訊錄, 建立人, 公司, 群組與聯絡方式的關聯並查詢 | Go (cobra) + Objective-C | submodule |
| `macemailapp` | Apple Mail.app 的 CLI 與 Python 函式庫 (`email`), 已封存於 `archive/` | Python | submodule (archive) |
| `macnotesapp` | Apple Notes 的 ID-first CLI 與函式庫 (`notes`, RhetTbull fork) | Python | submodule |
| `mdserver` | 本機 Markdown 目錄預覽伺服器 | Go | submodule |
| `ocr_agent` | 視覺模型判讀文件影像並歸檔, 另含就地移除對帳單 PDF 開啟密碼的 `pdf` 子命令 | Go (gosdk) + Python | submodule |
| `os-bench` | 跑 CPU / memory / disk / network benchmark, 產出主機效能報告作為服務評估基準 | Go (gosdk) | submodule |
| `pm2` | Go 實作的 PM2 風格 process manager (自動重啟、cron、TUI) | Go | submodule |
| `port` | 檢查連接埠狀態、監聽進程並匯出監控指標的 CLI | Go | submodule |
| `ptt-agent` | PTT BBS 的 CLI + MCP agent, 由單執行緒 `pttd` daemon 連線 | Go | submodule |
| `proxy` | 通用 LLM API 轉譯代理 (CLI 客戶端 ↔ 多家上游 provider) | Go | submodule |
| `sandbox` | 手動建立 process sandbox 的操作文件集 (`srt` wrapper 與 Claude Code sandbox) | Docs | submodule |
| `sessiond` | 跨 agent session 摘要 ingestor (由 Claude Code / Codex lifecycle hook 觸發) | Go | submodule |
| `skills-cli` | Go 重寫的 `skills add [path]` 命令列工具 (submodule name 為 `skills`) | Go | submodule |
| `vdl` | 多平台 (Instagram/YouTube/TikTok 等) 影片/音訊下載 CLI，具品質分級與 TUI | Go | submodule |
| `voice` | Apple MLX 上的 Qwen3-ASR 終端機語音轉錄 demo | Go + Python (MLX) | submodule |

專案間無 build-time 相依 (`auth` 為 agentsdk 家族的模組, 由 `ai/agentSDK` 端消費); 每個 submodule 以
`git submodule update --init <name>` 取得。

`vdl` 安裝: `go install github.com/bizshuk/vdl@latest` (另需 `brew install yt-dlp ffmpeg`).

## 安裝與使用 (Installation and Usage)

此 repo 自身即一個 marketplace（`bizshuk-tools`），內含單一 plugin `tools`：

```bash
/plugin marketplace add bizshuk/tools
/plugin install tools@bizshuk-tools
```

也可由其他 marketplace 以 github source 引用：

```json
{
  "name": "tools",
  "source": { "source": "github", "repo": "bizshuk/tools" }
}
```

分類層技能（`apple-reminders`）由
`skills/` 提供。submodule 提供的技能（`autop`、`img`、`apple-email`、
`apple-notes`、`maccontact`、`mdserver`、`pm2`、`imagine`、`skills-cli`、`ocr_agent`、`ocr_agent-pdf`、`vdl`、`disk-analyze`、`voice`）則`各自是一個獨立 plugin`，
在 `plugins` 陣列以 github source 指向該 submodule 的 repo，
`不`重複列進 `tools` 的 `skills`。安裝時只做 plain clone、不會取 submodule，
所以這些技能`一律從各自 repo 的遠端取得`——submodule 內尚未 push 的改動不會生效。

本 repo `不使用 plugin.json`，`marketplace.json` 是唯一的 manifest。
凡 submodule 內出現新的 `SKILL.md`，在 `plugins` 陣列補一個 github source 條目即可。
`hooks`／`agents`／`output-styles` 由 plugin loader 自動發現，不在 manifest 列舉。
各技能只在對應 Apple 應用操作或使用者明確要求時觸發；實際 CLI 的權限
與安全守衛以各自 `SKILL.md` 為準。

repo 結構、submodule 機制與分類層慣例見 [AGENTS.md](AGENTS.md)。
