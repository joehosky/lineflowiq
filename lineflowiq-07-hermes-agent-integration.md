# 7. Hermes Agent 接入方式
## LineFlowIQ Architecture Unit 07

> 本文件是 LineFlowIQ 架構第 7 單元：**Hermes Agent 接入方式**。  
> 它承接第 1～6 單元，定義 Hermes Agent 作為獨立 AI Agent Runtime 時，應如何被 LineFlowIQ 安全、可控地調用。
>
> 本文件不是開發優先順序，也不是 MVP 規劃。  
> 本文件重點是釐清：**Hermes 在 LineFlowIQ / Temporal / Business Event 架構中的角色、邊界、接入模式與待驗證方案。**

---

## 0. 本單元一句話

**Hermes 是獨立 AI Agent Runtime；LineFlowIQ 是企業入口、資料、權限與任務管理層；Temporal 是可靠工作流執行層。Hermes 沒有 workflow 主動權，但在 LineFlowIQ 指派的 AI 任務範圍內，可以主動使用 Skill、受控 Tool、文件知識庫、內部 API 與第三方 API，完成分析、摘要、報表、簡報、草稿與 structured result。**

```text
LineFlowIQ
  = 入口、身份、角色、權限、Command Session、Agent Task、資料庫、知識庫、Business Event、後台

Temporal
  = 長流程、等待、審批、retry、timeout、workflow history、pending interaction

Hermes Agent
  = 理解、抽取、摘要、推理、工具使用、報表 / 簡報 / 草稿產出
```

---

## 1. 最重要邊界：Hermes 沒有 workflow 主動權

本單元最重要的原則：

> **Hermes 不擁有 workflow 主動權。  
> 工作流主動權一定在 LineFlowIQ，長流程由 LineFlowIQ 透過 Temporal 執行。**

Hermes 可以做：

```text
理解使用者需求
抽取欄位
摘要資料
分類事件
產生草稿
產生報表
產生簡報內容
提出建議
在授權任務範圍內使用受控工具
```

Hermes 不應做：

```text
直接建立正式工作流
直接啟動 Temporal workflow
直接 Signal / Cancel workflow
直接寫入正式 Business Event final truth
直接修改企業資料庫
直接核准審批
直接改庫存 / 建立正式訂單 / 建立正式客訴單
直接繞過 LineFlowIQ 權限
```

---

## 2. Hermes 接入 LineFlowIQ 的兩種模式

Hermes 接入 LineFlowIQ 分成兩種模式。

```text
1. Workflow-invoked AI
2. Agent Task AI
```

### 2.1 模式 A：Workflow-invoked AI

Workflow-invoked AI 是由 **LineFlowIQ / Temporal 主導流程**。

Hermes 在這裡只是 workflow 中的一個 AI Activity。

```text
LineFlowIQ
  ↓
Workflow Gateway
  ↓
Temporal Workflow
  ↓
CallHermesActivity
  ↓
Hermes Agent
  ↓
structured result 回到 LineFlowIQ / Temporal
```

適合情境：

```text
缺貨回報抽取
維修描述整理
客訴內容分類
主管審批前摘要
本月報表長任務中的摘要階段
發票 OCR 後的欄位整理
LINE 群定期知識抽取中的摘要 / 分類
```

#### 範例：缺貨回報

```text
LineFlowIQ Rich Menu / 語音入口
  ↓
Command Session 收集使用者輸入
  ↓
Workflow Gateway 啟動 inventory_shortage_report workflow
  ↓
Temporal Workflow 編排流程
  ↓
CallHermesActivity：請 Hermes 從語音文字抽取品項、數量、急迫程度
  ↓
Hermes 回傳 structured result
  ↓
LineFlowIQ Activity 驗證門市、品項、權限、資料格式
  ↓
ApplyInventoryReportActivity 寫入庫存狀態
  ↓
WriteBusinessEventActivity 寫入 Business Event
  ↓
通知主管 / 顯示結果
```

分工：

```text
Hermes：理解與抽取
Temporal：流程順序、等待、timeout、retry
LineFlowIQ：權限、資料驗證、正式寫入、Business Event、報表
```

---

### 2.2 模式 B：Agent Task AI

Agent Task AI 是由 **LineFlowIQ 建立 Agent Task**，Hermes 在這個任務授權範圍內主動執行。

```text
員工從 Rich Menu / LIFF / 文字指令啟動
  ↓
LineFlowIQ 建立 agent_task_session
  ↓
LineFlowIQ 檢查身份、角色、權限、可用 skill、可用 tools
  ↓
LineFlowIQ 組 Hermes 任務請求
  ↓
Hermes 在授權範圍內使用 Skill / Tool / 第三方 API / 文件知識庫
  ↓
Hermes 產生分析、摘要、報表、簡報草稿
  ↓
LineFlowIQ 儲存結果、顯示、轉檔或送審
```

這種模式下 Hermes 可以比較「主動」，但主動性只存在於：

```text
LineFlowIQ 指派的一個 Agent Task 範圍內
```

這稱為：

```text
task-scoped autonomy
```

不是 system-wide autonomy。

適合情境：

```text
產生產品簡報
分析三家企業商品價格
整理行銷分析報告
根據公司文件產生提案草稿
根據產品資料產生銷售話術
根據 LINE 群與知識庫整理市場重點
根據 Business Event 產生營運分析草稿
根據文件知識庫產生教育訓練教材
```

#### 範例：產生產品簡報

使用者輸入：

```text
請幫我產生一份公司某個產品的簡報，包括特色、強處與販售價格。
```

流程：

```text
LINE / LIFF / 後台輸入需求
  ↓
LineFlowIQ Action Router / Command Orchestrator
  ↓
建立 agent_workspace_session 或 agent_task_session
  ↓
LineFlowIQ 組任務請求
  ↓
Hermes Gateway
  ↓
Hermes Agent API
  ↓
Hermes 根據 Skill 規劃資料蒐集
  ↓
Hermes 呼叫受控 Tools / Knowledge Search / Document Search / Product DB Query
  ↓
Hermes 整理成產品簡報內容
  ↓
回傳 deck outline / slide spec / markdown / structured artifact result
  ↓
LineFlowIQ 儲存結果、顯示預覽、必要時產生 PPT / PDF / HTML
```

Hermes 可以主動：

```text
先查產品基本資料
再讀產品說明文件
再查價格資料
再找銷售優勢
再整理成簡報大綱
再產生每頁 slide 內容
```

但 Hermes 不能：

```text
自行編造價格
查超出使用者權限的產品線
直接發布正式文件
直接寫正式資料庫
```

---

## 3. Hermes Gateway 是唯一出口

LineFlowIQ 不應到處直接呼叫 Hermes。

所有 Hermes 呼叫都應經過：

```text
Hermes Gateway
```

建議關係：

```text
LineFlowIQ Action Router
LineFlowIQ Query Handler
LineFlowIQ Agent Task Handler
Temporal CallHermesActivity
後台 Agent Query
        ↓
Hermes Gateway
        ↓
Hermes Agent API / Hermes Adapter
```

不建議：

```text
Action Router 直接呼叫 Hermes
LIFF Controller 直接呼叫 Hermes
Temporal Workflow 直接呼叫 Hermes
各個 Service 自己呼叫 Hermes
```

---

## 4. Hermes Gateway 的責任

Hermes Gateway 是 LineFlowIQ 內部的 AI 任務出口。

負責：

```text
1. 接收 LineFlowIQ 的 Agent Task / Workflow AI Task
2. 組裝 Hermes 任務請求
3. 注入 tenant / user / role / permissionProfile / sourceScope
4. 綁定 Hermes profile / endpoint / adapter
5. 綁定 taskType / skill / toolset / output schema
6. 控制 timeout / retry / cost / usage log
7. 呼叫 Hermes Agent API 或過渡 Adapter
8. 接收 Hermes 回傳結果
9. 回寫 agent task result / workflow result / artifact
10. 記錄 audit / usage / error
```

---

## 5. API、CLI 與 Adapter 原則

Hermes Agent 是獨立系統，可能提供 API、CLI 或其他 runtime 入口。

LineFlowIQ 原則：

```text
正式 runtime：優先走 Hermes Agent API
開發 / 除錯 / 批次：可使用 Hermes CLI
```

若初期 Hermes 只有 CLI 功能較完整，可以做：

```text
LineFlowIQ
  ↓
Hermes Gateway
  ↓
HermesCLIAdapter
  ↓
Hermes CLI
```

但此方案應標註為：

```text
Local Dev / PoC / Debug / Batch / 待驗證過渡方案
```

正式架構仍應朝向：

```text
LineFlowIQ
  ↓
Hermes Gateway
  ↓
HermesAPIAdapter / HermesHTTPAdapter
  ↓
Hermes Agent API
```

重點：

> **不管底層走 API、CLI、HTTP Adapter 或其他方式，LineFlowIQ 上層只認 Hermes Gateway。Action Router、LIFF Controller、Temporal Activity 不直接 shell out，也不直接呼叫 Hermes SDK / CLI。**

---

## 6. SOUL / USER / MEMORY / Skill 綁定方式：保留多方案

此部分需特別標示：

> **待 Codex / Claude Code 檢查 Hermes 實際原始碼與 API 能力後，再決定最終方案。**

目前不假設 Hermes 一定支援每次 API call 動態切換 SOUL.md / USER.md / MEMORY.md / Skill / Toolset。

文件保留以下方案。

---

### 6.1 方案 A：每個員工一個 Hermes Profile

```text
company_001_user_001
company_001_user_002
company_001_user_003
```

每個員工 profile 內有：

```text
SOUL.md
USER.md
MEMORY.md
skills/
sessions/
state database
```

優點：

```text
最貼近「每個人有獨立 Agent 人格、記憶、技能演進」的想法
個人記憶與個人 skill 最自然
```

風險 / 待驗證：

```text
profile 數量增加後的管理成本
Hermes profile 啟動與切換成本
公司共用 SOUL / skills 如何同步或掛載
是否適合多企業 / 多使用者部署
```

---

### 6.2 方案 B：企業 / 部門 / 角色 Profile + LineFlowIQ 管個人層

例如：

```text
company_001_sales_agent
company_001_marketing_agent
company_001_manager_agent
```

Hermes profile 管：

```text
企業 SOUL.md
部門共用 skills
角色共用工具設定
公司共用政策
```

LineFlowIQ 管：

```text
每個員工 USER.MD
每個員工 MEMORY.MD
每個員工 personal skills
每個員工 allowedTools / sourceScope
```

LineFlowIQ 呼叫 Hermes 時，把必要的個人上下文整理成 task context 傳入。

優點：

```text
多使用者維運較穩
權限比較容易由 LineFlowIQ 控制
profile 數量較少
```

風險 / 待驗證：

```text
比較不像 Hermes 原生 memory
LineFlowIQ 需自己做個人 context assembly
個人 skill 與 Hermes skill loader 如何整合需驗證
```

---

### 6.3 方案 C：per-request workspace / context binding

這是理想方案。

LineFlowIQ 每次任務傳入：

```text
companyWorkspaceRef
userWorkspaceRef
soulRef
userRef
memoryRef
skillKeys
toolsetProfileKey
```

Hermes 根據這次 request 動態載入：

```text
SOUL.md
USER.md
MEMORY.md
company skills
department skills
personal skills
toolset profile
```

優點：

```text
企業共用一致性
個人化演進
任務級 skill 綁定
任務級 toolset 限制
```

狀態：

```text
待驗證方案
```

需要 Codex / Claude Code 檢查：

```text
Hermes API 是否支援 per-request workspace/context binding
Hermes skill loader 是否能依 request 動態載入 skill
Hermes memory / session 是否支援此類動態切換
```

---

### 6.4 方案 D：CLI Adapter 過渡方案

若 Hermes 早期只有 CLI 功能比較完整，可先做：

```text
LineFlowIQ
  ↓
Hermes Gateway
  ↓
HermesCLIAdapter
  ↓
Hermes CLI
```

用途：

```text
Local Dev
PoC
Debug
Batch
Migration
```

不建議作為正式 runtime 長期方案。

---

## 7. Hermes 任務請求：概念性 contract

為避免 LineFlowIQ 只是丟 prompt 給 Hermes，建議建立概念性任務請求。

注意：

> 此 contract 是否能完全對應 Hermes API，需視 Hermes 實際 API 能力驗證。若 Hermes API 不支援所有欄位，LineFlowIQ 可在 Hermes Gateway 轉換成 Hermes 可接受的 prompt / message / profile / CLI command。

概念欄位：

```json
{
  "taskType": "generate_product_pitch_deck",
  "tenantId": "company_001",
  "source": "agent_workspace_session",
  "actor": {
    "userId": "user_sales_001",
    "role": "sales",
    "permissionProfileId": "perm_sales_v1"
  },
  "hermesProfileKey": "company_001_sales_agent",
  "skillKey": "product_pitch_deck_skill",
  "outputSchemaKey": "deck_spec_v1",
  "sourceScope": {
    "productId": "product_001",
    "allowedDocumentCollections": ["product_docs", "sales_enablement_docs"],
    "allowedDataScopes": ["product.read", "price.read"]
  },
  "input": {
    "request": "請幫我產生這個產品的簡報，包括特色、強處、販售價格",
    "targetAudience": "潛在客戶",
    "deckLength": "8-10 slides"
  }
}
```

---

## 8. Hermes 任務結果：回到 LineFlowIQ

Hermes 回傳結果後，必須回到 LineFlowIQ。

Hermes 結果可能是：

```text
structured result
summary
draft
report
deck spec
artifact spec
tool calls summary
warnings
source refs
usage log
```

LineFlowIQ 再決定：

```text
顯示給使用者
儲存為 agent_task_result
儲存為 artifact
轉成 PPT / PDF / HTML
進入送審
寫入 workflow_result
必要時投影成 Business Event / Entity / Knowledge
```

Hermes 輸出預設不是正式業務資料。

```text
HermesTaskResult
  ↓
LineFlowIQ Agent Task Result / Artifact / Draft
  ↓
必要時才再轉成 Business Event / Entity / Timeline / Knowledge
```

---

## 9. 與第 3～6 單元的關係

### 對 Temporal Gateway / Adapter

Hermes 不直接呼叫 Temporal SDK。  
若 Agent Task 需要啟動 workflow，應回到 LineFlowIQ Workflow Gateway。

### 對 Pending Interaction

Hermes 產出需要使用者確認時，LineFlowIQ 可建立 Pending Interaction 或 LIFF 確認頁。

### 對 Workflow Catalog

有些 workflow 會透過 `hermesPolicy` 指定 Hermes profile / task type / output schema。

### 對 Temporal Worker / Activity

Workflow-invoked AI 由 `CallHermesActivity` 進入 Hermes Gateway。  
Activity 不直接呼叫 Hermes CLI，也不直接讀 Hermes 本地資料夾。

---

## 10. 本單元最終結論

1. Hermes 是獨立 AI Agent Runtime。
2. Hermes 沒有 workflow 主動權。
3. Hermes 接入 LineFlowIQ 分為 Workflow-invoked AI 與 Agent Task AI。
4. Workflow-invoked AI 由 LineFlowIQ / Temporal 主導，Hermes 是流程中的 AI Activity。
5. Agent Task AI 由 LineFlowIQ 建立任務，Hermes 在任務授權範圍內主動規劃、查資料、用工具、產出報表 / 簡報 / 草稿。
6. 所有 Hermes 呼叫都應經過 Hermes Gateway。
7. 正式 runtime 優先使用 Hermes Agent API；CLI 僅作為開發、除錯、PoC、batch 或過渡 adapter。
8. SOUL / USER / MEMORY / Skill 綁定方式不先寫死，保留多方案並標示待驗證。
9. Hermes 任務結果必須回寫 LineFlowIQ，成為 Agent Task Result / Artifact / Draft。
10. Hermes 輸出預設不是正式 Business Event，需由 LineFlowIQ 驗證、確認、審核或投影後才成為正式資料。
