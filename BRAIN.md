# BRAIN.md — Agent Knowledge Lookup

> **用途**：O(1) 定位知識節點。讀本表 → 沿 edge → 跳到目標 INDEX → 再深入具體檔案。
> **Updated**: 2026-06-02

## 查詢表（Agent Intent → Node）

| Intent（問什麼）| Node 類型 | 直接跳到 | 下一跳 edge |
|----------------|----------|---------|------------|
| 找原始論文 / 不可變資料 | `raw:indexed` | `research/papers/INDEX.md` | → `<slug>.md` |
| 找 LLM 彙整的報告 | `wiki:generated` | `research/reports/INDEX.md` | → `<slug>.md` |
| 找 SOP / 操作流程 | `schema:runbook` | `playbooks/INDEX.md` | → `<slug>.md` |

> Directory-backed node 繼承規則（SPEC §2.1）：上表每行的「Node 類型」逐字等同目標 `INDEX.md` 的 `Type` 值。

## 三層節點地圖

```
Layer 3 — Schema（Agent 行為規則 / 操作工具）
  playbooks/INDEX.md → schema:runbook [0]

Layer 2 — Wiki（LLM 編譯的持久知識）
  research/reports/INDEX.md → wiki:generated [0]

Layer 1 — Raw Sources（不可變 ground truth）
  research/papers/INDEX.md → raw:indexed [0]
```

## Typed Edge Index（反向查詢）

### Wiki → Raw
| Edge | From | To |
|------|------|----|
| `cited-by` | `research/papers/<paper>.md` | `research/reports/<report>.md` |

### Schema → Raw
| Edge | From | To |
|------|------|----|
| `references` | `playbooks/<sop>.md` | `research/papers/<paper>.md` |

### Meta
| Edge | From | To |
|------|------|----|
| `indexes` | `BRAIN.md` | 全部 `*/INDEX.md` |

## Self-Update 規則

新增節點時 YOU MUST 同步更新：
1. 本查詢表（新增 Intent→Node 行）
2. 對應目錄的 `INDEX.md`（新增節點條目 + header 數量）
3. Typed Edge Index（若有新關係）
