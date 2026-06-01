# TPKI — Tri-Pattern Knowledge Index

> A knowledge indexing architecture that lets AI agents locate any node in **O(1)** — read one entry table, jump straight to the target.  
> License: MIT · Full spec: [`TPKI-SPEC.md`](TPKI-SPEC.md)

---

## 介紹

當一個知識庫成長到上百個檔案、散落在數十個目錄時，AI Agent 每次查詢都要「猜目錄 → 讀 README → 搜尋 → 確認檔案」，這是 **O(n)** 的搜尋，效率隨規模線性惡化。

**TPKI（Tri-Pattern Knowledge Index）** 解決這個問題：讓 Agent 永遠用**最多 3 次讀取**找到任何知識節點。

```
BRAIN.md（入口查詢表）→ <dir>/INDEX.md（目錄索引）→ 具體檔案
```

不需要向量資料庫、不需要嵌入模型、不需要特殊搜尋引擎——純 Markdown，納入 git 管理，任何能讀 Markdown 的 AI Agent（Claude Code、Cursor、Copilot 等）都能直接使用。

### 三個來源模式

TPKI 融合三個已公開的成熟模式，各取其核心：

| 模式 | 來源 | 取用的核心 |
|------|------|-----------|
| **LLM Wiki** | Andrej Karpathy — [gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Raw → Wiki → Schema 三層分類；確定性索引優先於 RAG |
| **Hermes Agent** | Nous Research — [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)（MIT）| Skills 作為 procedural memory；built-in learning loop 自我進化 |
| **GBrain** | Garry Tan — [github.com/garrytan/gbrain](https://github.com/garrytan/gbrain)（MIT）| Typed edges 知識圖譜；節點間命名關係，zero-LLM 建圖 |

> **致謝**：TPKI 是這三個模式在「Agent 知識索引」場景的整合應用，不是原創演算法。所有功勞歸於上述三位作者；TPKI 只是把它們的洞見組裝成一套可落地的目錄規格。

---

## 核心設計（三句話版）

1. **兩個入口不重疊**：`BRAIN.md` 給 Agent 讀（結構化查詢表），`README.md` 給人類讀（說明文字）。
2. **三層資料分類**：Schema（治理 Agent 行為）→ Wiki（LLM 編譯的知識）→ Raw（不可變原始資料）。判斷準則是單一問題：「LLM 會 author/modify 這個內容嗎？」
3. **Typed edges 可遍歷**：每個節點記錄與其他節點的命名關係（`implements`/`indexes`/`cited-by`...），讓 Agent 能做反向查詢。

---

## 優點

### ✅ 查詢效率 O(1)
不論知識庫有多少檔案，Agent 永遠 3 步到達目標。查詢成本不隨規模增長。

### ✅ 人機分工清晰
`BRAIN.md`（Agent）/ `README.md`（人類）/ `INDEX.md`（Agent 路由）/ 具體檔案（兩者），各司其職，維護責任明確。

### ✅ 工具無關
純 Markdown，零外部依賴。不綁定任何向量資料庫或 AI 平台，換工具不需重建索引。

### ✅ 版本控制友善
所有索引都是文字檔，全程在 git 管理。diff 清晰、可 code review、可 revert，不需同步外部系統。

### ✅ 漸進式建立
從最重要的 3 個目錄開始，逐步補齊。現有 README 可作為 INDEX 的初始素材，是加法不是重寫。

### ✅ 可機械驗證
「BRAIN node 類型 == 目標 INDEX 的 Type」「每個連結都指向真實檔案」都能用一行 bash 驗證，可加進 CI。

### ✅ 知識圖譜可遍歷
Typed edges 讓 Agent 不只回答「X 在哪」，還能回答「什麼依賴 X」「X 的理論來源」。

---

## 缺點與限制

### ⚠️ 手動維護的認知負擔
每次新增檔案都要手動更新 INDEX.md 與 BRAIN.md。團隊紀律不足時，數字會過時、孤兒節點會積累。
→ **緩解**：pre-commit hook 檢查孤兒；CI 驗證 header 完整性與 node 一致性。

### ⚠️ 不適合高頻變動目錄
每天新增數十個檔案的目錄（RSS 訂閱、日報）不該逐一枚舉。
→ **緩解**：改用 Rolling Archive 模式——INDEX 只記錄「如何查詢」（日期/來源格式），不列個別檔案。

### ⚠️ 不取代全文搜尋
TPKI 回答「這類知識在哪個目錄 → 哪個檔案」。問「哪裡提到關鍵字 X」仍需 grep 或向量搜尋。
→ **適用邊界**：知道查什麼**類型** → 用 TPKI；不知道在哪 → 用搜尋。兩者互補。

### ⚠️ BRAIN.md 規模上限
查詢表超過 50 行後，每次讀取的 token 成本上升。
→ **緩解**：BRAIN.md 保持「目錄級」路由（不枚舉個別檔案），細節下推到各 INDEX.md。

### ⚠️ 初始建立成本
從零開始需 2–4 小時建立完整 BRAIN.md + 所有 INDEX.md。
→ **適用門檻**：知識庫有 5+ 目錄、100+ 檔案、且 Agent 查詢頻繁時才明顯划算。小型知識庫（< 5 目錄）可能不值得。

### ⚠️ 分類漂移風險
同一節點可能在三處（SPEC 定義 / BRAIN 層級 / INDEX Type）被分類成不同層。
→ **緩解**：宣告單一 canonical 來源（分類定義），BRAIN 與 INDEX 從它推導；加「directory-backed node 繼承 INDEX Type」規則使其可機械驗證。

---

## 與其他方案比較

| 特性 | TPKI | 傳統 README | RAG（向量搜尋）|
|------|------|------------|--------------|
| 查詢複雜度 | O(1)（3 步固定）| O(n)（隨規模增長）| O(1) 但需基礎設施 |
| 工具依賴 | 無（純 Markdown）| 無 | 向量資料庫 + 嵌入模型 |
| 精確度 | 高（結構化路由）| 中（靠 Agent 搜尋）| 中（語意近似）|
| 初始成本 | 中（2–4 小時）| 低 | 高（設置 + 維護 DB）|
| 維護成本 | 中（手動更新）| 低（可不更新）| 中（需重新索引）|
| 版本控制 | 完整（git diff）| 完整 | 複雜（含二進位向量）|
| 適合場景 | 結構化知識路由 | 人類閱讀說明 | 語意搜尋、大規模模糊查詢 |

---

## 30 秒上手

只需 3 個檔案即可開始：

**`BRAIN.md`（根目錄）**
```markdown
# BRAIN.md — Agent Knowledge Lookup
> **Updated**: YYYY-MM-DD

## 查詢表
| Intent | Node 類型 | 直接跳到 |
|--------|----------|---------|
| 找論文 | `raw:paper` | `research/papers/INDEX.md` |
| 找報告 | `wiki:generated` | `research/reports/INDEX.md` |
```

**`research/papers/INDEX.md`**
```markdown
# papers/INDEX.md
> **Type:** raw:paper — N papers
> **Updated**: YYYY-MM-DD
> **Query pattern**: BRAIN.md → 本表 → `<slug>.md`

| Paper | Year | Core Claim |
|-------|------|-----------|
| [paper-a](paper-a.md) | 2024 | ... |
```

**`research/reports/INDEX.md`**（同格式）

完整規格、導入 6 步驟、維護規則 → [`TPKI-SPEC.md`](TPKI-SPEC.md)

---

## License

MIT。你可以自由採用、修改命名慣例、只用部分模式、用於商業專案。若公開分享你的 TPKI 實作，請標注來源。
