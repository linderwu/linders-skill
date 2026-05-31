!---
name: problem-solver-workflow
aka: "Linder's Skill"
description: Plan agentic problem-solving workflows for complex goals, including data collection, concept modeling, cost estimation, execution planning, role assignment, review gates, and trade-off analysis. Use when the user asks to design a workflow, coordinate multiple agents, plan a complex project, compare execution frameworks, or structure a problem-solving process. Do not use for simple one-step tasks, emergencies requiring immediate mitigation, or purely creative brainstorming.
---

# Problem-Solver Workflow Planner

## 目的

這是一個方法論技能，用於規劃解決問題的 agentic 工作流架構。
當使用者提出一個複雜問題或目標時，透過結構化流程產出可執行的 agent 工作流程規劃。

---

## 何時使用 / 何時不用

### 使用時機

- 複雜問題需要多步驟解決
- 需要協調多個 agent
- 新專案需要工作流程設計
- 系統架構需要規劃
- 需要比較不同執行框架
- 高風險決策需要結構化分析

### 不使用時機

- 單步驟明確任務（改一行設定、查檔案等）
- 緊急救火（系統 down、credential 洩漏）
- 純創意發想（腦力激盪、品牌命名）
- 使用者已提供完整方案只需執行
- 需要快速回答而非 workflow 設計

---

## 模式選擇

先判斷問題規模，選擇適當模式：

| 模式 | 適用場景 | 輸出範圍 |
|------|----------|----------|
| **Lite** | 低風險、小問題、使用者要快速方案 | 一頁版：問題定義 + 推薦方案 + 3-7 步執行計畫 |
| **Standard** | 中型問題、多 agent 分工 | 完整四階段bounded輸出 + trade-off matrix |
| **Enterprise** | 高風險、跨團隊、架構決策、資安/部署 | 完整規劃 + governance + decision record + audit trail |

**模式選擇標準**：
- 任務 < 3 個依賴子任務 + 低風險 + 已知資料充足 → Lite
- 中型複雜度 + 需要 agent 分工 → Standard（預設）
- 跨團隊 / 高風險 / 需要審計 / 資安部署 → Enterprise

---

## 核心結構：六階段規劃法

### 階段 0：問題界定（Problem Framing）

**目標**：確認問題本質與成功標準

**職責**：
- 定義目標與範圍（scope / non-goals）
- 識別成功標準（成功是什麼樣子？）
- 判斷任務緊急性與風險等級
- 決定使用哪種模式（Lite / Standard / Enterprise）
- 若具高緊急性：先止血，再補完整分析

**產出**：
```markdown
## 問題界定

- 目標：
- 成功標準：
- 範圍（scope）：
- 不處理（non-goals）：
- 風險等級：low / medium / high / critical
- 任務模式：Lite / Standard / Enterprise
- 緊急性：standard / urgent / emergency
```

---

### 階段 1：資料搜集（Data Collection）

**目標**：搜集所有可能影響結果的前提條件資訊

**先做 triage**：
- 若資訊已充足 → 直接進階段 2
- 若部分缺口 → 只補最高風險缺口
- 若嚴重不足 → 完整資料搜集

**從六個來源取得資料**：

| 來源 | 說明 |
|------|------|
| **網路搜尋** | 外部資訊、產業趨勢、類似案例 |
| **資料庫/檔案** | 組織內部知識、文件、歷史資料 |
| **使用者/利害關係人詢問** | 向正確決策者確認需求、限制、偏好 |
| **Runtime/System Inspection** | 直接檢查當前系統狀態（git status、logs、service status、cron list、config validation） |
| **實驗/原型** | 用小實驗降低不確定性（smoke test、benchmark、dry run、prototype） |
| **既有決策/歷史紀錄** | 查舊決策、先前失敗、archived tasks、accepted conventions |

**產出**：
```markdown
## 資料搜集結果

### 前提條件狀態
| 條件 | 狀態 | 來源 |
|------|------|------|
| ... | 已滿足/未滿足/待確認 | ... |

### 關鍵資訊缺口
1. ...
2. ...

### 假設（未驗證）
- ...
```

**Stop conditions（停止條件）**：
- 已取得必要資訊
- 剩餘未知不影響第一步行動
- 已列出高風險假設
- 若缺口會影響安全/成本/外部行動，停止並詢問使用者

---

### 階段 2：核心觀念理解（Core Concept Understanding）

**目標**：理解執行目標、影響結果的核心原理、執行框架種類

**職責**：
- 分析問題本質與約束
- 識別可行執行框架類型（parallel / sequential / hierarchical / hybrid）
- 評估每個框架的適用條件
- 若成本估算顯示推薦框架不可行，回到本階段重新選框架

**產出**：
```markdown
## 核心觀念與框架選擇

### 問題本質分析
- ...

### 可行框架類型
1. **框架 A**：適用條件..., 優勢..., 劣勢...
2. **框架 B**：...

### 框架選擇建議
推薦：[框架名稱]
理由：...
```

---

### 階段 3：成本估算（Cost Estimation）

**目標**：估算執行架構所需的時間成本與資源

**估算維度**：

| 成本類型 | 說明 |
|----------|------|
| **時間成本** | 樂觀/標準/悲觀估算 |
| **Token 成本** | 預期 LLM 消耗 |
| **Agent 數量** | 所需 agent 數與分工 |
| **Tool/API 成本** | 第三方服務費用 |
| **協調成本** | agent 間溝通 overhead |
| **等待/阻塞成本** | 依賴關係造成的等待 |
| **Human review 成本** | 需要人類參與的環節 |
| **外部副作用成本** | GitHub push、Discord 訊息、config 改動 |
| **資安風險成本** | credential 暴露、資料洩漏風險 |
| **Rollback 成本** | 出錯時恢復代價 |

**產出**：
```markdown
## 成本估算

### 各框架成本比較
| 框架 | 時間 | Token | Agents | 其他成本 | 總評 |
|------|------|-------|--------|----------|------|
| A    | ...  | ...   | ...    | ...      | ...  |
| B    | ...  | ...   | ...    | ...      | ...  |

### 成本效益結論
推薦框架：[名稱]，理由：...
```

---

### 階段 4：執行細節規劃（Execution Detail Planning）

**目標**：為每個執行框架產出詳細的執行步驟

**職責**：
- 規劃每個框架的具體執行步驟
- 定義 agent 之間的訊息傳遞與依賴關係
- 制定 checkpoint 與審核點
- 產出可直接交給 agent 執行的指令

**根據模式決定輸出範圍**：
- **Lite**：只對推薦方案產出 execution plan
- **Standard**：對 2 個候選方案產出比較級 plan
- **Enterprise**：對所有 viable 方案產出完整 plan + rollback

**產出**：
```markdown
## 執行細節規劃

### 推薦框架：[名稱]

#### 執行步驟
1. ...
2. ...

#### Agent Task Cards
| Task | Owner | Goal | Steps | Output | Acceptance | Dependencies | Risk | Escalation |
|------|-------|------|-------|--------|------------|--------------|------|------------|
| ...  | ...   | ...  | ...   | ...    | ...         | ...          | ...  | ...        |

#### Checkpoints & Review Gates
- [ ] checkpoint 1：時機、驗證方式
- [ ] checkpoint 2：...

#### Side Effects（外部副作用）
- local file changes: ...
- external messages: ...
- network writes: ...
- destructive actions: ...
- credentials required: ...
- approval needed: ...

#### Rollback Plan
若 [情境] 發生，則 [行動]
```

**Stop conditions**：
- 有可直接執行的 task cards
- 每個 task 有 owner、acceptance criteria、rollback
- checkpoint 足以驗證进展
- 高風險步驟已有 human approval 路徑

---

### 階段 5：驗證與學習（Validation & Learning）

**目標**：檢查是否真的解決問題，並更新組織記憶

**職責**：
- 驗證成功標準是否滿足
- 收集失敗點與假設錯誤
- 記錄可重用的 lesson
- 更新 memory / docs / skill（如需要）
- 決定是否需要下一輪規劃

**產出**：
```markdown
## 驗證與學習

### 成功標準驗證
- [ ] 標準 1：滿足/未滿足
- [ ] 標準 2：...

### 失敗點記錄
- ...

### 可重用 lesson
- ...

### 建議更新
- 更新 memory：...
- 更新 skill：...
- 其他：...
```

---

## 最終輸出格式

```markdown
# [問題名稱] 工作流架構規劃

## 1. Problem Definition
## 2. Success Criteria
## 3. Scope / Non-goals
## 4. Assumptions（假設）
## 5. Mode（Lite/Standard/Enterprise）
## 6. Data Collection Summary
## 7. Core Concepts / Candidate Frameworks
## 8. Trade-off Matrix
## 9. Cost Estimate
## 10. Recommended Workflow
## 11. Agent Roles & Ownership
## 12. Execution Plan
## 13. Checkpoints & Review Gates
## 14. Side Effects Declaration
## 15. Risks / Rollback / Escalation
## 16. Open Questions（待確認事項）
## 17. Decision Record（決策理由）

---

## Final Self-Check

- [ ] 問題與成功標準清楚
- [ ] 不確定性已標記
- [ ] 有推薦方案，不只是列選項
- [ ] 每個 agent task 可直接執行
- [ ] 有 validation gate
- [ ] 有 rollback / fallback
- [ ] 有 escalation path
- [ ] 沒有要求不必要的使用者輸入
- [ ] Side effects 已宣告
- [ ] 高風險動作已獲 approval
```

---

## 使用流程

```
[問題輸入]
     ↓
階段 0：問題界定 → 選擇模式（Lite/Standard/Enterprise）
     ↓
階段 1：資料搜集（視需要 loop 回補）
     ↓
階段 2：核心觀念理解 ↔ 階段 3（成本估算可回退重新選框架）
     ↓
階段 4：執行細節規劃
     ↓
階段 5：驗證與學習（產出後）
     ↓
[最終工作流架構產出]
```

---

## 與 Task Queue 的整合

當規劃需要實際執行時：
- 為每個 agent task card 建立對應 task
- 指派給適合的 agent
- 設定 checkpoint 審核任務

---

## 衝突解決原則

當不同來源資訊衝突時，優先順序：
1. 最新使用者/owner 指示
2. Live system/tool evidence
3. Repo/config/docs
4. Shared memory / previous reports
5. Web search

---

## Skill 改進機制

此 skill 本身由外部三角色持續審視：

| 角色 | 審視重點 |
|------|----------|
| **Executor（執行者）** | Skill 是否實用、產出是否足夠具體 |
| **Critic（批判者）** | Skill 的漏洞、邊界條件、不適用的情況 |
| **Trade-off Analyst（權衡者）** | Skill 的取捨是否合理、是否需要多版本 |

---

## Examples and Templates

- For a complete walkthrough, read `examples/problem-solving-walkthrough.md`.
- For role-based collaboration, use:
  - `examples/executor-prompt-template.md`
  - `examples/critic-prompt-template.md`
  - `examples/tradeoff-prompt-template.md`

---

## 更新歷史

- v1.0 (2026-05-31)：初始版本
- v1.1 (2026-05-31)：整合 Charizard 與 Rowlet 審視建議
  - 新增 YAML frontmatter
  - 新增 Stage 0（問題界定）與 Stage 5（驗證學習）
  - 新增 Lite/Standard/Enterprise 模式選擇
  - 新增 When not to use 章節
  - 擴充資料來源（Runtime inspection、實驗、歷史紀錄）
  - 擴充成本估算維度
  - 加入 stop conditions
  - 擴充最終輸出格式（decision record、scope、assumptions）
  - 加入 side effects 宣告
  - 加入 final self-check
  - 加入 conflict resolution 原則

---

*此技能用於結構化規劃 agentic 工作流，確保全面考慮、嚴格審查、理性決策。*