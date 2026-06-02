# TPKI — Tri-Pattern Knowledge Index

> A knowledge indexing architecture for AI Agents.  
> Specification Version: 1.1 | License: MIT

---

## 介紹

**TPKI（Tri-Pattern Knowledge Index）** 是一套為 AI Agent 設計的知識索引架構，讓 Agent 能在 **O(1) 時間**定位任何知識節點——讀一個入口表，直接跳到目標，不需要猜測或搜尋。

TPKI 融合三個成熟模式：

| 模式 | 來源 | 貢獻 |
|------|------|------|
| **Karpathy LLM Wiki** | Andrej Karpathy — [gist.github.com/karpathy/442a6bf5...](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Raw → Wiki → Schema 三層不可變性；確定性索引先於 RAG |
| **Hermes Agent** | Nous Research — [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)（MIT）| Skills 作為 procedural memory；built-in learning loop 自我進化。借用其**漸進式索引揭露**（compact index → lazy load）、**mtime manifest 快取**、**命中遙測 sidecar** 與**寫回防護**強化列舉與自我更新（§1.6、§1.7）|
| **GBrain** | Garry Tan — [github.com/garrytan/gbrain](https://github.com/garrytan/gbrain)（MIT）| Typed edges 知識圖譜；節點間命名關係（如 `works_at`/`founded`）。借用其**確定性（zero-LLM）邊抽取**核心——目錄前綴即型別 + 純文字 slug 引用 → 邊可被 `grep` 直接正反向遍歷（§1.5、§1.7）|

---

## 一、設計原理

### 1.1 問題：傳統知識庫的搜尋成本

典型的知識庫結構：

```
project/
├── README.md
├── research/
│   ├── papers/
│   │   ├── README.md
│   │   └── *.md       ← 可能有 100+ 篇
│   └── articles/
│       ├── README.md
│       └── *.md
```

Agent 查詢「有沒有關於主題 X 的論文？」時，需要：
1. 猜測資料在哪個目錄
2. 讀取該目錄的 README
3. 在 README 裡搜尋相關內容
4. 逐一確認檔案存在

這是 **O(n) 搜尋**，隨知識庫增長性能線性惡化。

### 1.2 解法：三層 + 兩個入口

```
BRAIN.md（Agent 入口）          README.md（人類入口）
     │                                │
     ▼                                ▼
Intent → Node 查詢表           說明文字 / 背景
     │
     ▼
<dir>/INDEX.md（目錄索引）
     │
     ▼
具體檔案（論文 / 文章 / 規則 / SOP）
```

**兩個入口不重疊**：
- `BRAIN.md`：機器可讀的結構化查詢表，不含說明文字
- `README.md`：人類閱讀的說明文件，不含機器查詢邏輯

### 1.3 三層資料分類

```
Layer 3 — Schema（Agent 行為規則、操作工具）
  ↕ auto-loads / implements / indexes
Layer 2 — Wiki（LLM 編譯的持久知識）
  ↕ indexes / synthesizes / extends
Layer 1 — Raw Sources（不可變 ground truth）
```

**Layer 3** 定義 Agent 怎麼工作（規則、Skill、設定）。  
**Layer 2** 是 LLM 從原始資料中整理出的可查詢知識。  
**Layer 1** 是原始資料，LLM 只讀，永遠不修改。

**分類判斷準則（單一測試）**：問「LLM 會 author / modify 這個內容嗎？」

| 答案 | Layer | Type prefix |
|------|-------|------------|
| 否，外部來源，LLM 只讀 | Layer 1 | `raw:` |
| 是，LLM 編譯/整理出來的 | Layer 2 | `wiki:` |
| 它治理 Agent 行為（規則/工具/設定）| Layer 3 | `schema:` |

> **Canonical 原則**：分類定義以本節（§1.3）為唯一權威。`BRAIN.md` 的三層地圖與各 `INDEX.md` 的 `Type` 欄位都是從此推導——三者必須一致。若不一致，以本節判斷準則為準，同步修正另外兩處（這是分類漂移的根因防範）。

### 1.4 O(1) 查詢機制

```
步驟 1：讀 BRAIN.md 查詢表（1 次 Read）
        → Intent 匹配到 Node 類型 + 目標路徑

步驟 2：讀 <dir>/INDEX.md（1 次 Read）
        → Topic / Author / Domain 分類定位具體檔案

步驟 3：讀具體檔案（1 次 Read）
        → 完整內容
```

**最多 3 次 Read 到達任何知識節點**，不論知識庫有多少檔案。

### 1.5 Typed Edges（GBrain 模式）

每個 INDEX.md 可選擇性記錄節點間的有向邊：

| Edge 類型 | 語意 |
|-----------|------|
| `indexes` | A 為 B 的索引入口 |
| `implements` | A 落實了 B 的理論 |
| `extends` | A 在 B 基礎上擴展 |
| `inspired_by` | A 受 B 啟發設計 |
| `references` | A 引用 B 作為依據 |
| `synthesizes` | A 合成了多個 B |
| `cited-by` | A 被 B 引用 |
| `feeds` | A 的輸出供應給 B |
| `complements` | A 與 B 互補（不重疊）|

Typed Edges 讓 Agent 能做反向查詢：「什麼東西依賴 X」「X 的理論來源是哪裡」。

#### 1.5.1 Slug 命名規範（讓邊可被 grep 遍歷）

GBrain 的關鍵設計不是「把邊存起來」，而是讓邊**可被確定性工具直接抽取**——不需資料庫、不需解析器。TPKI 借此規範節點命名：

| 規則 | 說明 | 範例 |
|------|------|------|
| Path-shaped slug | 節點以 `<dir>/<kebab-name>` 命名，全小寫、單一斜線 | `papers/karpathy-llm-wiki` |
| 目錄前綴即型別 | `dir` 前綴本身就是型別提示，無需額外標註 | `papers/` `reports/` `playbooks/` |
| 邊端點寫純文字 slug | Edge 表的 From/To 寫 slug（非顯示名），使 grep 能抽取整個邊集合 | `papers/foo` → `reports/bar` |

正則驗證：`^[a-z][a-z0-9-]*/[a-z0-9][a-z0-9-]*$`。

#### 1.5.2 反向查詢與有界遍歷（純 shell，無需解析器）

因為邊端點是純文字 slug，整個 typed-edge 圖可用 `grep`/`ls` 直接遍歷——這正是 Fast Search hop-3 列舉的基礎：

```bash
# 正向邊：X 指向誰（抽出某檔案的所有外向 slug 引用）
grep -rho '[a-z][a-z0-9-]*/[a-z0-9][a-z0-9-]*' <node>.md | sort -u

# 反向邊 / backlink：誰指向 X（GBrain backlink 查詢）
grep -rl "<target-slug>" --include="INDEX.md" . | head

# 型別列舉：某型別下所有節點
ls <dir>/                                    # 直接列舉
grep -rl "<dir>/" --include="INDEX.md" .     # 跨 INDEX 列舉引用該型別的節點

# 有界遍歷（≤3 hop）：以 seen 集合防環，依 edge_type / 方向過濾
#   depth 0: <start>          → grep 抽出其外向 slug
#   depth 1: 對每個 slug 重複，已見過的 slug 跳過（cycle detection）
#   depth ≤ 3: 超出預算 → Fail Loud
```

> **設計依據**：GBrain 的 `traversePaths` 是有界深度 BFS/DFS + edge_type/方向過濾 + `seen` 防環。TPKI 將同一形狀降級為純 shell：1 個 `grep` = 1 hop，與 Fast Search 的 3-hop 預算對齊。

### 1.6 Self-Update（Hermes 模式）

每個 INDEX.md 的更新責任明確。新增知識節點時**必須**同步更新：
1. `BRAIN.md` 查詢表（新增 Intent→Node 行）
2. 對應目錄的 `INDEX.md`（新增節點條目）
3. Typed Edge Index（若有新關係）

讓知識庫隨使用而複利增長，不因「忘記更新索引」而產生孤兒節點。

**寫回防護（Hermes 模式）**：自動寫回（如 Fast Search 的 Search Hints）時遵守三條防護，避免索引腐化：

1. **陳述事實，非祈使命令**：寫「auth 設定在 `auth/INDEX.md`」（事實），不寫「永遠先查 auth」（命令）——命令式條目會在後續 session 被誤讀為指令而造成漂移。
2. **原子寫入 + 漂移守衛**：若檔案含工具無法 round-trip 的手動編輯，**拒絕覆寫**並另存 `.bak`，不靜默清除使用者的帶外修改。
3. **延後合併（curator 式）**：重複條目短期容忍，依命中遙測（§1.7.5）在低頻時段合併／裁剪，而非寫入時阻塞去重。

### 1.7 Fast-Search 友善結構（強化 hop-3 檢索與列舉）

> TPKI O(1) 命中時不需本節；但當 O(1) 未命中、退回 Fast Search（演算法見 [`tpki-fast-search-universal.md`](tpki-fast-search-universal.md)）時，以下結構約定決定 **hop-3 的檢索精度與列舉效率**。本節是 TPKI 的**結構權威**；Fast Search 文件只定義 hop 演算法，不重複定義結構。原則源自 GBrain 的 grep-able 圖譜與 Hermes Agent 的漸進式索引 + 命中遙測。

#### 1.7.1 純文字 slug 邊 → grep 即遍歷

見 §1.5.1–1.5.2。這是 hop-3 列舉（「列出所有引用 X 的節點」「X 的來源有哪些」）能在 1 個 grep 內完成的前提。沒有 slug 規範，列舉就退化成全文掃描。

#### 1.7.2 Frontmatter-first 有界讀取（控 token + 加速列舉）

跨 INDEX 列舉時，**先只讀檔頭**（TPKI 三行 header / frontmatter），不全文載入：

```bash
sed -n '1,6p' <dir>/INDEX.md          # 只取 Type / Updated / Query pattern
grep -m1 "Type:" <dir>/INDEX.md       # 只確認型別，命中即停
```

> **依據**：Hermes 冷掃描每個 SKILL.md 只讀前 ~4000 字元即足以建索引。對 `grep --include` 大樹列舉，讀檔頭把每節點成本壓到常數，避免列舉時 token 爆炸。

#### 1.7.3 交叉引用計數排序（hop-3 多候選時的 hub 排序）

hop-3 有多個候選檔案命中時，**依 backlink 數排序**——被最多其他節點引用者通常是答案 hub：

```bash
# 對每個候選 slug 數其 backlink，取最高
for s in <cand1> <cand2> <cand3>; do
  echo "$(grep -rl "$s" --include=INDEX.md . | wc -l) $s"
done | sort -rn
```

> **依據**：GBrain 的 backlink boost（`score *= 1 + 0.05·log(1+backlinks)`）與 adjacency-within-top-K（被 ≥2 個候選引用 → ×1.05）。shell 降級為單純計數排序，免向量庫。

#### 1.7.4 Floor-gate（結構訊號不得壓過詞彙命中）

排序前先設詞彙門檻：**backlink / hub 訊號只能在「已詞彙命中」的候選之間重排，不能讓零詞彙命中的 hub 節點越級**。

> **依據**：GBrain 的 floor-gate——低於相對門檻的結果跳過所有結構 boost，避免高連結度的 hub 壓過強詞彙匹配（其團隊的硬傷修復經驗）。

#### 1.7.5 命中遙測 sidecar（選用）

選用：在目錄放 `.index-usage`（或在 Search Hints 條目附命中次數），記錄各節點／Hint 的命中次數，供排序與裁剪：

```
| slug       | hits | last_used  |
| papers/foo | 7    | 2026-06-02 |
```

> **依據**：Hermes 的 `.usage.json`（`use_count` / `view_count` / `last_used_at`）。用途：高頻條目上移、長期零命中條目標記 `[DEPRECATED]`（不刪，保留歷史）。

#### 1.7.6 排除集與新鮮度

```bash
# 列舉／遍歷一律排除自動生成目錄
grep -r ... --exclude-dir={.git,node_modules,.archive,worktrees,__pycache__}

# 只在 INDEX.md 變動後重建快取（mtime manifest 概念）
find . -name "INDEX.md" -newer .index-built
```

> **依據**：Hermes 的 mtime/size manifest（只在檔案變動時重掃）+ `EXCLUDED_SKILL_DIRS`。

---

## 二、TPKI 檔案格式規格

### 2.1 BRAIN.md（全域入口）

**放置位置**：workspace / repository 根目錄

```markdown
# BRAIN.md — Agent Knowledge Lookup

> **用途**：O(1) 定位知識節點。讀本表 → 沿 → 跳到目標 → 再深入。
> **Updated**: YYYY-MM-DD

## 查詢表（Agent Intent → Node）

| Intent（問什麼）| Node 類型 | 直接跳到 | 下一跳 edge |
|----------------|----------|---------|------------|
| <自然語言問題> | `<layer>:<type>` | `<path/to/INDEX.md>` | → `<next>` |
...

## 三層節點地圖

\```
Layer 3 — Schema（Agent 行為規則）
  <file> → <target> [<count>]

Layer 2 — Wiki（LLM 編譯的持久知識）
  <dir>/INDEX.md → <target> [<count>]

Layer 1 — Raw Sources（不可變）
  <dir>/INDEX.md → <target> [<count>]
\```

## Typed Edge Index（反向查詢）

### Schema → Schema
| Edge | From | To |
|------|------|----|
...

## Self-Update 規則
新增節點時 YOU MUST 同步更新：1. 查詢表 2. INDEX.md 3. Typed Edges
```

**Node 類型命名規則**：`<layer>:<subtype>`

| Layer | 範例 subtype |
|-------|------|
| `schema:` | `schema:ops` `schema:state` `schema:config` `schema:runbook` `schema:template` |
| `wiki:` | `wiki:compiled` `wiki:generated` |
| `raw:` | `raw:indexed` `raw:auto` |
| `eval:` | `eval:run` `eval:audit` `eval:scorecard` |
| `meta:` | `meta:workspace` `meta:health` |

> **Layer 限定 5 種**：`schema` / `wiki` / `raw` / `eval` / `meta`。layer 反映「資料性質」（LLM 是否 author/modify + 是否治理行為），**不是查詢主題**。主題語意（例如某個領域名、資料類型名）放在 Intent 欄的自然語言描述，不放進 layer——避免 layer 與 Type 分類衝突。

**Directory-backed node 繼承規則（防分類漂移）**：當 BRAIN.md 查詢表的某行「直接跳到」指向一個目錄的 `INDEX.md` 時，該行的 **Node 類型字串必須等同該 INDEX.md 的 `Type` 值**（逐字相同）。非目錄節點（直接指向單一檔案或指令，如 `meta:health` → 某個健檢腳本、`meta:workspace` → 某個根層總覽檔）無對應 INDEX Type，不受此約束。

> 此規則使 §1.3 canonical 原則（BRAIN/INDEX 從 §1.3 推導、三者一致）在 BRAIN 層可機械驗證：`BRAIN node-type == 目標 INDEX Type`。

### 2.2 INDEX.md（目錄索引）

**放置位置**：每個有實質內容的目錄根層

**明確排除（不需要 INDEX.md）**：

以下三類目錄是 TPKI 範圍之外，不需要建立 INDEX.md：

1. **已有等效索引的目錄** — 目錄已有其他形式的單一入口檔（例如一個元件的定義檔、含 frontmatter 的設定檔）作為導覽起點；不需要再加 INDEX.md。
2. **葉節點內容子目錄** — `references/`、`scripts/`、`assets/` 等附屬於父節點的內容資料夾，是「內容」而非「導覽節點」；由父目錄 INDEX.md 一行帶過即可。
3. **Rolling-archive 高頻目錄** — 每日新增大量檔案的目錄（如 `<source>/<YYYY-MM>/`、`logs/`）依 §6.2 採 Rolling Archive 模式，INDEX 只記錄「如何查詢」（日期/來源格式），不為每個子目錄建 INDEX.md。

> **判斷準則**：問「Agent 會不會把這個目錄當作查詢的『中繼站』？」會 → 需要 INDEX.md；不會（它是終點內容或已有等效入口）→ 不需要。

**TPKI 標準三行 header（必要）**：

```markdown
# <dir>/INDEX.md

> **Type:** <layer>:<subtype> — <一行描述>
> **Updated**: YYYY-MM-DD
> **Query pattern**: BRAIN.md → 本表（<分類維度>）→ `<檔案格式>`
```

**Type 值對照**：

| 目錄性質 | Type 值 |
|---------|---------|
| LLM 整理的知識 | `wiki:compiled` |
| 不可變原始資料 | `raw:indexed` |
| 自動生成文件 | `wiki:generated` / `wiki:auto` |
| 評估 / 量測數據 | `eval` |
| 操作規則 / 設定 | `schema:ops` / `schema:state` / `schema:config` |
| 模板 / 快查 | `schema:template` / `schema:quick-ref` |

**內容區塊（依目錄性質選用）**：

```markdown
---

## <分類維度>（如 Domain / Author / Topic / Date）

| 欄位1 | 欄位2 | 欄位3 |
|-------|-------|-------|
| [連結文字](相對路徑) | 說明 | 查詢時機 |

---

## Typed Edges（選用）

| Edge | From | To |
|------|------|----|
...
```

### 2.3 整合狀態符號（推薦用於 wiki:article 類目錄）

| 符號 | 意義 |
|------|------|
| ✅ | 已整合到 workspace 規則 / Skill / 文件 |
| 📋 | 達標，等待整合 |
| 🔵 | 已歸檔，整合狀態待確認 |
| 🗂 | 低分或被其他資源涵蓋，跳過 |

### 2.4 目錄層級規則

```
workspace/
├── BRAIN.md             ← 全域 Agent 入口（必有）
├── README.md            ← 人類說明（與 BRAIN.md 互補，不重疊）
├── WORKSPACE-INDEX.md   ← 三層 typed-edge 完整索引（選用）
│
├── <dir>/
│   ├── INDEX.md         ← 目錄索引（必有）
│   └── <subdir>/
│       └── INDEX.md     ← 子目錄索引（有實質內容則必有）
```

**README.md + INDEX.md 並存的例外**：當某個目錄同時需要「人類說明文件」和「Agent 查詢路由」時（例如自動更新的 live dashboard），兩者可以並存，但用途必須不重疊。

---

## 三、導入步驟

### Step 1：盤點現有目錄（30 分鐘）

```bash
# 列出哪些目錄有內容但缺 INDEX.md
for dir in */; do
  count=$(find "$dir" -maxdepth 1 -type f | wc -l)
  [ $count -gt 2 ] && \
  [ ! -f "$dir/INDEX.md" ] && \
  echo "MISSING INDEX: $dir ($count files)"
done
```

### Step 2：建立 BRAIN.md（15 分鐘）

從最常用的 5 個查詢出發建立最小 BRAIN.md：

```markdown
# BRAIN.md — Agent Knowledge Lookup
> **Updated**: YYYY-MM-DD

## 查詢表

| Intent | Node 類型 | 直接跳到 |
|--------|----------|---------|
| 找相關論文 | `raw:paper` | `research/papers/INDEX.md` |
| 找彙整報告 | `wiki:generated` | `research/reports/INDEX.md` |
| 找 SOP 流程 | `schema:runbook` | `playbooks/INDEX.md` |
```

> **原則**：從 Agent 最常問的問題出發，不需要一次完整。

### Step 3：建立 INDEX.md（每個 5–15 分鐘）

從最重要的目錄開始：

```markdown
# papers/INDEX.md

> **Type:** raw:paper — N papers
> **Updated**: YYYY-MM-DD
> **Query pattern**: BRAIN.md → 本表（Domain）→ `<slug>.md`

---

## <Domain A>

| Paper | Year | Core Claim |
|-------|------|-----------|
| [<paper-slug>](<YYYY-MM-DD-slug>.md) | YYYY | <一句核心主張> |
...
```

### Step 4：加入 Typed Edges（選用，30 分鐘）

```markdown
## Typed Edges

| Edge | From | To |
|------|------|----|
| `indexes` | BRAIN.md | 全部 */INDEX.md |
| `implements` | rules/<rule>.md | research/<dir>/<source>.md |
| `cited-by` | papers/<paper>.md | reports/<report>.md |
```

### Step 5：驗證

```bash
# 驗證所有 INDEX.md 有 TPKI 三行 header
find . -name "INDEX.md" | grep -v ".git" | while read f; do
  t=$(grep -c "\*\*Type:" "$f")
  u=$(grep -c "Updated.*20" "$f")
  q=$(grep -ci "query pattern" "$f")
  total=$((t+u+q))
  [ $total -ge 3 ] && echo "✅ $f" || echo "❌ $f (missing $((3-total)) fields)"
done
```

### Step 6：設定自動化稽核（選用）

```bash
# 加入 pre-commit hook
cat >> .git/hooks/pre-commit << 'EOF'
#!/bin/bash
# 找出孤兒檔案（有內容但未在 INDEX.md 中）
orphans=0
for f in research/papers/*.md; do
  name=$(basename "$f" .md)
  [[ "$name" =~ INDEX|README ]] && continue
  grep -q "$name" research/papers/INDEX.md || { echo "ORPHAN: $f"; orphans=1; }
done
[ $orphans -eq 1 ] && echo "請更新 INDEX.md 後再 commit" && exit 1
exit 0
EOF
chmod +x .git/hooks/pre-commit
```

---

## 四、維護規則

### 4.1 日常（每次新增檔案後，2 分鐘）

```
新增檔案 → 在對應 INDEX.md 加一行條目
新增目錄 → 建立 INDEX.md + 在 BRAIN.md 加一行 Intent
```

### 4.2 月度稽核（10 分鐘）

```bash
# 1. 找缺少 Query pattern 的 INDEX.md
find . -name "INDEX.md" | grep -v ".git" | \
  xargs grep -rL "Query pattern"

# 2. 找數字偏差（以 papers/ 為例）
actual=$(ls research/papers/*.md | grep -v INDEX | wc -l | tr -d ' ')
declared=$(grep -oE '[0-9]+ papers' research/papers/INDEX.md | head -1)
echo "Actual: $actual | Declared: $declared"
```

### 4.3 版本升級觸發條件

| 觸發條件 | 需要做的事 |
|---------|-----------|
| 新增 5+ 個檔案到某目錄 | 更新 INDEX.md 的數量聲明 |
| 新增目錄 | 建立 INDEX.md + BRAIN.md 加新行 |
| 刪除目錄 | 從 BRAIN.md 移除 + 更新 Typed Edges |
| 數量偏差 > 5% | 更新對應 INDEX.md header 數字 |
| 有孤兒積累 | 補入 INDEX.md 或決定是否移除孤兒 |

---

## 五、優點

### ✅ Agent 查詢效率 O(1)

不論知識庫有多少檔案，Agent 永遠 3 步到達目標：
1. 讀 BRAIN.md → 確定目標目錄
2. 讀 INDEX.md → 確定目標檔案
3. 讀具體檔案 → 取得內容

### ✅ 人機分工清晰

```
BRAIN.md  → Agent 讀（結構化查詢）
README.md → 人類讀（說明文字）
INDEX.md  → Agent 讀（目錄路由）
具體檔案  → 兩者都讀（實際內容）
```

### ✅ 漸進式建立，不破壞現有結構

從最重要的 3 個目錄開始，逐步補齊。現有 README.md 可作為 INDEX.md 的初始素材，不需要刪除現有結構。

### ✅ Typed Edges 讓知識可遍歷

不只是「在哪裡找到 X」，還能回答「什麼東西依賴 X」「X 的理論來源」。支援更複雜的 Agent 推理。

### ✅ 圖譜可純 shell 遍歷（無需資料庫）

因節點以 path-shaped slug 命名、邊端點寫純文字 slug，整個 typed-edge 圖可用 `grep`／`ls` 正反向遍歷——backlink 反查、型別列舉、≤3 hop 路徑追蹤都不需要向量庫或圖資料庫（見 §1.5.2、§1.7）。

### ✅ 版本控制友善

純 Markdown，全程在 git 管理。diff 清晰、可 code review、可 revert，不需要同步任何外部系統。

### ✅ 工具無關

不需要向量資料庫、嵌入模型、特殊搜尋引擎。任何能讀 Markdown 的 Agent（Claude Code、Cursor、Copilot 等）都可直接使用。

---

## 六、缺點與限制

### ⚠️ 手動維護的認知負擔

每次新增檔案都需要手動更新 INDEX.md 和 BRAIN.md。團隊紀律不夠時，數字會漸漸過時，孤兒節點會積累。

**緩解**：加入 pre-commit hook 檢查孤兒；CI 驗證 TPKI header 完整性。

### ⚠️ 不適合高頻變動的目錄

每天新增 20+ 個檔案的目錄（如 RSS 訂閱、日報）不應逐一枚舉。

**緩解**：高頻目錄改用 Rolling Archive 模式——INDEX.md 只記錄「如何查詢」（日期格式、來源類型），不枚舉個別檔案。

### ⚠️ 不取代全文搜尋

TPKI 回答「這類知識在哪個目錄 → 哪個檔案」。如果問「哪裡有提到關鍵字 X」，仍需 grep 或向量搜尋。

**適用邊界**：知道查什麼類型 → 用 TPKI。不知道在哪裡 → 用搜尋。

### ⚠️ BRAIN.md 規模限制

超過 50+ 行的查詢表，每次 Agent 讀取的 token 成本上升。

**緩解**：BRAIN.md 保持「目錄級」路由（不枚舉個別檔案），細節下推到各 INDEX.md。

### ⚠️ 初始建立成本

從零開始需要 2–4 小時建立完整 BRAIN.md + 所有 INDEX.md。

**適用門檻**：知識庫有 5+ 個目錄、100+ 個檔案、且 Agent 查詢頻率高時，TPKI 才明顯划算。

---

## 七、與其他模式的比較

| 特性 | TPKI | 傳統 README | RAG（向量搜尋）|
|------|------|------------|--------------|
| 查詢複雜度 | O(1)（3 步固定）| O(n)（隨規模增長）| O(1) 但需基礎設施 |
| 工具依賴 | 無（純 Markdown）| 無 | 向量資料庫、嵌入模型 |
| 精確度 | 高（結構化路由）| 中（靠 Agent 搜尋）| 中（語意近似）|
| 初始成本 | 中（2–4 小時）| 低（隨手寫）| 高（設置 + 維護 DB）|
| 維護成本 | 中（手動更新）| 低（可不更新）| 中（需重新索引）|
| 版本控制 | 完整（git diff）| 完整 | 複雜（含二進位向量）|
| 適合場景 | 結構化知識路由 | 人類閱讀說明 | 語意搜尋、大規模模糊查詢 |
| 規模限制 | 50 個目錄以內最佳 | 無限制 | 幾乎無限制 |

---

## 八、最小可行 TPKI（MVP）

只需 3 個檔案即可開始：

**`BRAIN.md`（根目錄）**
```markdown
# BRAIN.md — Agent Knowledge Lookup
> **Updated**: YYYY-MM-DD

## 查詢表
| Intent | 直接跳到 |
|--------|---------|
| 找論文 | `research/papers/INDEX.md` |
| 找報告 | `research/reports/INDEX.md` |
```

**`research/papers/INDEX.md`**
```markdown
# papers/INDEX.md
> **Type:** raw:indexed — N papers
> **Updated**: YYYY-MM-DD
> **Query pattern**: BRAIN.md → 本表 → `<slug>.md`

| Paper | Year | Core Claim |
|-------|------|-----------|
| [paper-a](paper-a.md) | 2024 | ... |
```

**`research/reports/INDEX.md`**（同上格式）

從 MVP 開始，隨使用習慣補充 Typed Edges 和更多目錄。

---

## 九、速查卡

```
── 建立順序 ──────────────────────────────
1. BRAIN.md（根目錄，Intent→Node 查詢表）
2. 各目錄 INDEX.md（3 行 header + 內容表）
3. Typed Edges（選用，提升可遍歷性）

── INDEX.md 必要 3 行 ────────────────────
> **Type:** <layer>:<subtype> — <描述>
> **Updated**: YYYY-MM-DD
> **Query pattern**: BRAIN.md → 本表 → `<格式>`

── 查詢鏈（最多 3 步）────────────────────
BRAIN.md → <dir>/INDEX.md → 具體檔案

── 維護觸發 ──────────────────────────────
新增檔案 → 更新 INDEX.md
新增目錄 → 建立 INDEX.md + BRAIN.md 加一行
數量偏差 > 5% → 更新 header 數字

── 月度稽核指令 ──────────────────────────
find . -name "INDEX.md" | xargs grep -rL "Query pattern"
# 列出缺少 Query pattern 的 INDEX.md

── Fast-Search 友善結構（hop-3 檢索／列舉）──
slug 規範    <dir>/<kebab>，邊端點寫純文字 slug
正向邊       grep -rho '[a-z][a-z0-9-]*/[a-z0-9-]\+' <node>.md
反向邊       grep -rl "<slug>" --include=INDEX.md .
型別列舉     ls <dir>/  |  grep -rl "<dir>/" --include=INDEX.md
多候選排序   依 backlink 數：grep -rl <slug> | wc -l
讀檔頭       sed -n '1,6p' <INDEX.md>（只取 header，控 token）
排除集       --exclude-dir={.git,node_modules,.archive,worktrees}
```

---

## 附錄：v1.0 → v1.1 變更（hop-3 檢索與列舉強化）

本版以 GBrain 與 Hermes Agent 的深度解析，強化 INDEX 結構對 Fast Search hop-3 的支援：

| # | 變更 | 來源 | 效果 |
|---|------|------|------|
| 1 | §1.5.1 Slug 命名規範（path-shaped、目錄前綴即型別、邊端點純文字 slug）| GBrain | 邊可被 grep 抽取 |
| 2 | §1.5.2 反向查詢與有界遍歷（純 shell）| GBrain `traversePaths` | backlink／列舉／≤3 hop 遍歷免資料庫 |
| 3 | §1.6 寫回防護（陳述非祈使、漂移守衛、延後合併）| Hermes memory / curator | 防索引腐化 |
| 4 | §1.7.2 Frontmatter-first 有界讀取 | Hermes 4000-char 冷掃描 | 列舉成本常數化 |
| 5 | §1.7.3 交叉引用計數排序 | GBrain backlink boost / adjacency | hop-3 多候選取 hub |
| 6 | §1.7.4 Floor-gate | GBrain floor-gate | 結構訊號不壓過詞彙命中 |
| 7 | §1.7.5 命中遙測 sidecar（選用）| Hermes `.usage.json` | 排序／裁剪依據 |
| 8 | §1.7.6 排除集與新鮮度 manifest | Hermes manifest / EXCLUDED_DIRS | 列舉加速、增量重建 |

> **修正**：GBrain 本體為 vector/SQL（pgvector）後端，**非** zero-storage；TPKI 借用的是其**確定性（zero-LLM）邊抽取核心**——regex 動詞優先序 + 目錄前綴即型別 + 純文字 slug 引用可被 grep 遍歷。原研究中 gbrain 的混合檢索（RRF + 向量 + cross-encoder rerank）不在 TPKI 範圍，因 TPKI 以「無工具依賴」為硬約束。
