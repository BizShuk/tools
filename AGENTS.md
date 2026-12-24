# tools/ — 技術脈絡 (Technical Context)

本檔記錄本分類的目錄結構、submodule 機制與慣例。技能清單與安裝方式由
[README.md](README.md) 單一擁有，本檔不重複。

## 目錄結構 (Directory Layout)

```tree
tools/
├── README.md                     # 插件說明與技能清單
├── AGENTS.md                     # 本檔
├── .gitmodules                   # submodule 的 path / url / branch
├── .gitignore                    # submodule 建置產物忽略清單
├── .claude-plugin/               # marketplace.json (唯一 manifest, 無 plugin.json)
├── docs/rdb-migration/           # 開源資料庫遷移工具選擇表, 不是 submodule
├── skills/                       # 分類層自有技能 (1 個) 與 skills/archive/
├── .agents/agents/               # project-tools agent 定義 (由 agent-spec 產生)
├── .claude -> .agents            # symlink, 不是獨立目錄
├── archive/                      # 已封存專案: macemailapp (submodule) 與兩個未追蹤的獨立 repo
└── <19 個 submodule 目錄>        # 各自獨立的 repo, 見 .gitmodules
```

## Submodule 機制 (Submodule Mechanics)

本分類 repo 的 `origin` 是 `BizShuk/tools`。20 個專案以 git submodule 掛載
(頂層 19 個加 `archive/macemailapp`)，全部已初始化。


取得單一專案：

```bash
git submodule update --init <name>
```

一次取得全部：

```bash
git submodule update --init --recursive
```

### 命名注意 (Naming Caveat)

`.gitmodules` 有一組 name 與 path 不一致的 entry：

| submodule name | path | url |
| --- | --- | --- |
| `skills` | `skills-cli` | `github.com/BizShuk/skills.git` |

因此 `git submodule update --init skills-cli` 與 `git submodule update --init skills`
`都可能`被接受（前者比對 path，後者比對 name），但 `skills` 這個字在本分類還同時指
`tools/skills/` 這個`非 submodule`的技能目錄。討論時請一律用 `skills-cli` 指該
submodule，用 `skills/` 指分類層技能目錄。

## 分類層慣例 (Category Conventions)

- 每個專案`自帶完整的 unified interface`；分類層`不放程式碼`。
- 分類層文件只做導覽（`README.md`）與結構說明（本檔）。專案清單、技能表與安裝方式
  由 `README.md` 擁有，本檔一行指過去，不複製。
- 新增工具：建立獨立 repo → `git submodule add` → 在 `README.md` 補一列 →
  若要暴露成技能，於 `.claude-plugin/marketplace.json` 的 `plugins` 陣列
  補一個 github source 條目即可；`不要`同時寫進 `tools` 的 `skills`。
- submodule 內的變更`在該 submodule 內 commit 與 push`；分類層只記錄 gitlink。
- 分類層不對 submodule 做跨 repo 的批次建置；各專案的指令見各自 `package.json`。

## 分類層自身檔案 (Category-Level Files)

### `.claude-plugin/marketplace.json`

本分類`只有這一份 manifest`，`沒有 plugin.json`。它把 repo 自身宣告成 marketplace
（`name: bizshuk-tools`），`plugins` 陣列有`兩類`條目，`職責不重疊`：

- `tools`（`source: "./"`）—— 本 repo 自身。它的 `skills` 只有 `./skills` 一條，
  `僅負責分類層自有技能`。
- `github source` 條目 —— 每個帶技能的 submodule `各自是一個 plugin`，
  由它自己的 repo 提供技能。

`submodule 技能不在 tools.skills 裡`。既然該 submodule 已被定址成獨立 plugin，
再列一次 `./<submodule>/skills/<skill>` 就是同一個技能的第二份宣告，
`會重複偵測`（實測從 10 個膨脹成 17 個）。一個技能只由一處擁有。

規則是`凡 submodule 內有 SKILL.md, 就在 plugins 陣列補一個 github source 條目`。
技能與 plugin 的對照由 `README.md` 擁有，本檔不複製。

`imagine` 在 `proxy` 內`不在慣例位置`（埋在 `plugins/proxy-imagegen/skills/` 底下），
而 `proxy` repo 根目錄只有 `marketplace.json`、沒有宣告該路徑的 `plugin.json`；
loader 預設只掃 `skills/<name>/SKILL.md`，因此 `imagine` 可能不會被載入 (推論, 未實測)。

`取得來源的後果：`submodule 技能`一律從各自 repo 的遠端取得`，不讀本機工作目錄。
因此`submodule 內尚未 push 的技能改動不會生效`，要先在該 submodule push。
好處是安裝端`不需要 submodule`——marketplace 安裝只做 plain clone，本機路徑本來就會落空。

### `skills/`

分類層自有技能只剩 `apple-reminders` 一個。`apple-calendar` 已移到
`skills/archive/apple-calendar/`，多一層目錄，不在 loader 預設掃描路徑內；
`cleaning-vscode-forks` 已不存在。
`apple-email` 與 `apple-notes` `不在此目錄`——它們分別由 `archive/macemailapp/skills/`
與 `macnotesapp/skills/` 提供。

### `.agents/` 與 `.claude`

`.claude` 是指向 `.agents` 的 symlink。
`.agents/agents/project-tools.md` 是本分類的 agent 定義，由 `agent-spec` 的
`scripts/generate.py` 產生，修改請改來源 JSON 後重跑。

### `.gitignore`

忽略 `**/node_modules/` 等建置產物，避免干擾分類層的 `git status`。
新增 submodule 且該專案會產生建置產物時，需在此補上對應路徑。

## 開發指南 (Development Guide)

分類層無建置、無測試、無部署。各專案的指令見各自的 `CLAUDE.md` 與 `package.json`。

## 待整理事項 (Housekeeping)

- submodule `skills` 的 name 與 path（`skills-cli`）不一致。
- `archive/claude-mod-demo/`、`archive/sample_npm_package/` 是未追蹤的獨立 repo。
