# Spec-Driven Development（SDD，規格驅動開發）整理

> 一句話：**人負責寫清楚「要什麼」（Spec），AI 負責產出「怎麼做」（Plan → Tasks → Code → Test）。**
> Spec 是唯一真相來源（Single Source of Truth），程式碼是 Spec 的「編譯產物」。

本文件與工具無關：不管用 Claude Code、GitHub Copilot、Cursor、Kiro 或自建 Pipeline（像 helloWeb），流程原理都相同。

---

## 1. 為什麼需要 SDD？——開發方法的演進脈絡

| 年代 / 方法 | 驅動核心 | 誰寫程式 | 主要痛點 |
|---|---|---|---|
| Waterfall（瀑布式） | 厚重需求文件（SRS） | 人 | 文件寫完就過期，變更成本高 |
| Agile / Scrum | User Story + 迭代 | 人 | Story 太短，細節散落在口頭溝通 |
| TDD（測試驅動） | 測試案例 | 人 | 測試只描述行為，不描述意圖與架構 |
| BDD（行為驅動） | Given / When / Then 情境 | 人 | 最接近 SDD，但仍需人實作 |
| DDD（領域驅動） | 領域模型 / 通用語言 | 人 | 重建模，不處理實作自動化 |
| IDD（Issue 驅動，helloWeb 現況） | GitHub Issue / 留言 | AI | Issue 粒度小，缺整體規格約束 |
| Vibe Coding | 即興 Prompt 對話 | AI | 結果不可重現、無文件、越改越亂 |
| **SDD（規格驅動）** | **結構化 Spec** | **AI** | 需要練習「寫好 Spec」的能力 |

關鍵轉變：**以前文件是給人看的、會過期；SDD 的文件是給 AI 執行的、必須保持最新**，因為程式碼是從它產生的。
BDD 的 Given/When/Then、TDD 的「先定義驗收」、DDD 的「通用語言」在 SDD 裡都被吸收進 Spec。

---

## 2. SDD 的三種成熟度

| 層級 | 說明 | Spec 生命週期 |
|---|---|---|
| **Spec-first** | 開發前先寫 Spec，AI 照做；做完 Spec 可能就不再維護 | 一次性 |
| **Spec-anchored** | Spec 與程式碼一起演進，每次變更先改 Spec 再改 Code | 長期維護 |
| **Spec-as-source** | 人只改 Spec，程式碼完全由 AI 生成，人不直接碰 Code | Spec 即原始碼 |

helloWeb 目前介於 **Spec-anchored** 與 **Spec-as-source** 之間：
`resolver_agent.py` 同時讀 `spec.md` 與 `index.html`，可用 `<spec_replace>` / `<code_replace>` 同步修改兩者。

---

## 3. 標準 SDD 流程（四階段 + 驗證迴圈）

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ 0. 原則      │   │ 1. Specify   │   │ 2. Plan      │   │ 3. Tasks     │
│ Constitution │ → │ 要什麼/為什麼│ → │ 技術怎麼做   │ → │ 拆成小任務   │
│ (一次設定)   │   │ (人主導)     │   │ (AI 提案,人審)│   │ (AI 拆,人審) │
└──────────────┘   └──────────────┘   └──────────────┘   └──────┬───────┘
                                                                 ↓
                         ┌───────────────────────────────────────────────┐
                         │ 4. Implement → Test → Review（AI 執行，可循環）│
                         │    失敗 → 回頭修 Spec 或 Plan，不直接手改 Code │
                         └───────────────────────────────────────────────┘
```

| 階段 | 產出檔 | 內容重點 | 人的角色 |
|---|---|---|---|
| 0. Constitution | `constitution.md` / `CLAUDE.md` | 不可違反的原則：技術棧、安全規則、Git 流程、測試標準 | 一次寫好，偶爾修訂 |
| 1. Specify | `spec.md` / `requirements.md` | 使用者情境、功能需求、驗收條件、非功能需求、**不做什麼** | **主筆** |
| 2. Plan | `plan.md` / `design.md` | 架構、資料模型、API、檔案結構、技術取捨 | 審核 |
| 3. Tasks | `tasks.md` | 可獨立驗證的小任務清單，含相依順序 | 審核 |
| 4. Implement | 程式碼 + 測試 | 逐 task 實作、跑測試、通過才進下一個 | 驗收 |

**黃金規則**：發現 bug 或需求變更時，**先改 Spec，再讓 AI 重新產生**，而不是直接手改程式碼——否則 Spec 與 Code 會脫鉤，退化回 Vibe Coding。

---

## 4. 主流 SDD 工具 / 方法對照

| 工具 / 方法 | 來源 | 核心檔案 | 指令 / 流程 | 適合情境 |
|---|---|---|---|---|
| **GitHub Spec Kit** | GitHub 開源 CLI（`specify`） | `constitution.md`、`spec.md`、`plan.md`、`tasks.md` | `/speckit.constitution` → `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → `/speckit.implement` | 跨 AI 工具（Claude Code、Copilot、Cursor、Gemini CLI…），新功能開發 |
| **Kiro** | AWS 推出的 AI IDE | `.kiro/specs/<功能>/requirements.md`、`design.md`、`tasks.md`；`.kiro/steering/*.md` | 需求用 **EARS 語法**（`WHEN… THE SYSTEM SHALL…`）→ 設計 → 任務 → 逐條執行；Hooks 自動化 | 想要 IDE 內建、引導式的 SDD 體驗 |
| **OpenSpec** | 開源 CLI | `openspec/specs/`（現行規格）、`openspec/changes/`（變更提案） | proposal → apply → archive，以「變更差異（delta）」管理 Spec | 既有專案（brownfield）的持續迭代 |
| **BMAD Method** | 開源方法論 | PRD、Architecture、Story 檔 | 多角色 Agent：Analyst → PM → Architect → Scrum Master → Dev → QA | 大型專案、模擬完整團隊分工 |
| **Claude Code 原生** | Anthropic | `CLAUDE.md`（原則）＋自訂 `spec.md` | Plan Mode 先產計畫 → 核准 → 實作；可用自訂 slash command / Skill 封裝流程 | 輕量、彈性最高 |
| **helloWeb Pipeline（自建）** | 本 repo | `spec.md`、`pipeline.config.json`、`CLAUDE.md` | 留言/Issue → PR → classify → resolver（讀 spec 改 code）→ qa（對照 spec 驗證）→ merge | 示範「Spec + CI 自動化」全自動閉環 |

> 共通點：都把「原則 / 規格 / 計畫 / 任務」拆成**不同檔案、不同階段**，讓 AI 每次只專注一層，並讓人在每層之間有審核關卡。

---

## 5. 一份好 Spec 的模板

```markdown
# <功能名稱> — Spec v.001（YYYY-MM-DD）

## 1. 背景與目標（Why）
- 要解決什麼問題？給誰用？成功的定義是什麼？

## 2. 範圍
- In scope：……
- Out of scope（明確不做）：……        ← AI 最容易「多做」，一定要寫

## 3. 使用者情境（User Stories）
- 身為 <角色>，我想要 <動作>，以便 <價值>

## 4. 功能需求（可驗證、可編號）
- FR-1：WHEN 使用者按下送出 THE SYSTEM SHALL 在 2 秒內顯示 PR 連結
- FR-2：……

## 5. 驗收條件（Acceptance Criteria）
- Given <前置狀態> When <動作> Then <預期結果>

## 6. 非功能需求
- 效能 / 安全（例：一律 textContent 防 XSS）/ 相容性 / 無障礙

## 7. 介面約束
- DOM id、API 路徑、檔名、資料格式（AI 與測試都依賴這些「錨點」）

## 8. 待決事項（Open Questions）
- 尚未決定的事列在這，不要讓 AI 自己猜
```

寫 Spec 的要點：

1. **寫「什麼」與「為什麼」，少寫「怎麼做」**——技術細節留給 Plan 階段。
2. **每條需求都要可驗證**——能轉成測試的才是好需求（helloWeb 的 `id="clock"`、`maxlength="200"` 就是好例子）。
3. **明列 Out of scope**——抑制 AI 過度發揮。
4. **加版本號與日期**——Spec 是會演進的程式碼，要能追蹤（helloWeb `spec.md` 用 `v.003`）。
5. **不確定就寫成 Open Question**——讓 AI 反問，而不是亂猜。
6. **小批次**——一份 Spec 對應一個可在一個 PR 內完成的功能。

---

## 6. helloWeb 如何對應 SDD

| SDD 概念 | helloWeb 實作 |
|---|---|
| Constitution（原則） | `CLAUDE.md`：Git 流程、四大防護機制、禁止寫死機密 |
| Spec | `spec.md`（v.003） |
| Spec 與實作的綁定設定 | `pipeline.config.json`：`spec_file` / `implementation_target` / `test_target` / `run_command` |
| Plan + Implement | `scripts/resolver_agent.py`：讀 spec + code，輸出 `<spec_replace>` / `<code_replace>` |
| Verify | `scripts/qa_agent.py`：對照 spec 檢查 DOM id/class 與必要元素 |
| 觸發入口 | 網頁留言（`comment-*` branch）、GitHub Issue（`issue-driven-pipeline.yml`） |
| Review 關卡 | PR + CI 狀態，自動合併僅限 `comment-*` |

**要把 helloWeb 從 IDD 升級成完整 SDD，可考慮：**

1. 在 Issue 模板加入第 5 節的 Spec 欄位（目標 / 範圍 / 驗收條件），讓 Issue 本身就是一份迷你 Spec。
2. resolver 先產出 Plan 註解到 PR，人核准後再實作（加一道審核關卡）。
3. 讓 qa_agent 依 Spec 的「驗收條件」逐條回報通過/失敗，而非整體判斷。
4. 新增 `test_index.py`（`pipeline.config.json` 已預留 `test_target`），把驗收條件轉為自動化測試。

> 以上屬於 `scripts/` 與 workflow 的功能性改動，依 `CLAUDE.md` 規範需走 feature branch → PR → merge。

---

## 7. 常見陷阱

| 陷阱 | 症狀 | 對策 |
|---|---|---|
| Spec 太模糊 | AI 每次產出不同結果 | 需求編號化、可驗證化、補驗收條件 |
| Spec 太細（寫成虛擬碼） | 失去 SDD 的價值，等於手寫 | Spec 寫行為，實作細節放 Plan |
| 直接手改 Code | Spec 與 Code 脫鉤 | 先改 Spec 再重生；或修完同步回寫 Spec |
| 一次塞太多功能 | AI 上下文爆掉、PR 難審 | 一份 Spec 一個 PR，小批次部署 |
| 跳過 Plan / Tasks 審核 | 架構走歪才發現 | 在 Plan 階段就審核技術選型 |
| 沒有測試 | 「AI 說完成了」但其實沒有 | 驗收條件 → 自動化測試 → CI 把關 |

---

## 8. 一頁速查

```
1. 寫原則（一次）     CLAUDE.md / constitution.md
2. 寫 Spec（人主筆）  目標、範圍、Out of scope、可驗證需求、驗收條件
3. AI 出 Plan         人審：架構、檔案、技術取捨
4. AI 拆 Tasks        人審：粒度小、可獨立驗證
5. AI 實作 + 測試     CI 自動跑，失敗回第 2/3 步修，不手改 Code
6. PR → Review → Merge → 自動部署（helloWeb：約 60–90 秒上線）
```
