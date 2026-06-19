# LineFlowIQ 00. Architecture Master Context  
## 新對話接續用總上下文文件

> 目的：本文件用於在新的 ChatGPT 專案對話中延續 LineFlowIQ 架構討論。  
> 它不是單一模組規格，而是整體架構背景、已定案方向、已完成文件、後續討論順序與重要設計原則的總整理。  
>
> 建議在新對話中與已完成的模組文件一起上傳，例如：
>
> - `lineflowiq-01-line-entry-action-router-summary.md`
> - `lineflowiq-02-action-type-consolidation-summary.md`
> - Temporal / Hermes 相關原始文件
>
> 新對話接續時，請先讀本文件，再接續討論第 3 單元：`Temporal Gateway / Adapter`。

---

## 1. 產品名稱與定位

產品名稱：**LineFlowIQ**

過去曾使用過 Biz-Mind / biz-pipeline 等名稱，但後續所有文件、架構、Codex planning、system-blueprint、產品規劃都應統一使用 **LineFlowIQ**。

LineFlowIQ 的核心定位：

> **以 LINE 官方帳號與 LINE 群組作為中小企業的操作入口，將員工、客戶、主管、門市、業務與後台系統串起來，並把 LINE 互動、工作流、AI 助理、知識查詢與結構化事件資料整合成可查詢、可分析、可報表化的企業資料系統。**

LineFlowIQ 不是單純聊天機器人，也不是純知識庫，也不是單純 workflow engine。

它的主體價值在於：

- 讓中小企業可以從 LINE 進入系統。
- 讓不同角色看到不同 Rich Menu 與操作入口。
- 讓使用者用點選、文字、語音、LIFF 完成任務。
- 讓 AI 幫忙理解、抽取、摘要、查詢、生成。
- 讓工作流由穩定的流程引擎執行。
- 讓互動結果沉澱成 Business Event、Entity、Timeline、KG、Report。
- 讓後台可以查資料、看圖表、問 Agent、做報表。

---

## 2. 整體架構一句話

目前已定案的核心分工：

```text
LineFlowIQ 管入口與資料
Temporal 管穩定流程
Hermes Agent 管思考與語言
```

更完整地說：

```text
LineFlowIQ
  = LINE 入口、身份、角色、權限、Rich Menu / Flex / Quick Reply / LIFF、Command Session、Business Event、資料模型、報表、後台治理

Temporal
  = 長流程、等待使用者輸入、審批、重試、timeout、狀態保存、workflow history、Signal / Update / Query

Hermes Agent
  = 自然語言理解、語音文字解析、欄位抽取、摘要、回答、企劃、報表整理、文件生成、工具調用、Provider / Skill / Plugin / Memory / Context Cache
```

---

## 3. 新版核心架構原則

### 3.1 n8n 不列入新版核心

n8n 是早期構想，後續不再作為 LineFlowIQ 新版核心 runtime。

新版方向：

```text
n8n
  = 歷史方案 / 客戶自架 / 非核心整合 / 臨時 POC

Temporal
  = 新版穩定流程核心
```

後續文件不要再把 n8n 視為核心設計方案。

---

### 3.2 LineFlowIQ 不直接變成專業級 workflow engine

LineFlowIQ 目前定位為：

```text
Lightweight Flow & Analytics Layer
```

也就是：

- LINE Rich Menu 入口
- LIFF 身份綁定
- 輕量 Flow
- 語音 / 文字回報
- AI 結構化
- Business Event
- 基本通知
- 基本查詢
- 基本圖表
- Agent 查詢

不等同於完整企業級 workflow system。

企業級 Professional Workflow Layer 包含：

- 複雜審核
- 多步驟治理
- Google Workspace 深度整合
- ERP / CRM 深度整合
- 文件 / 信件 / 日曆整合
- 人工審批治理
- 多系統權限與合規

這些可作後續進階層，不是目前前兩層的主要目標。

---

### 3.3 目前主力先完成前兩層

第一層：**入門級數據入口**

- LINE Rich Menu
- LINE 官方帳號
- LINE 群組
- LIFF 身分綁定
- 輕量 Flow
- 語音 / 文字回報
- Flex / Quick Reply
- 卡片素材
- 工作流啟動入口

第二層：**結構化事件資料層**

- Schema
- Business Event
- Activity Event
- Entity
- Relation
- 時間 / 人 / 事 / 地 / 物
- 可查詢資料表
- 固定報表
- Agent 查詢
- 圖表分析

第三層暫時不做或後續再做：

- Professional Workflow
- 深度 Ontology
- Google Workspace
- ERP / CRM
- 複雜多系統治理

---

## 4. 整體討論順序

目前架構討論依照以下單元逐步整理：

```text
0. 先定總原則
1. LINE 入口與 Action Router
2. Action 類型收斂
3. Temporal Gateway / Adapter
4. Pending Interaction
5. Workflow Catalog / Workflow Template
6. Temporal Worker / Activity 模組
7. Hermes Agent 接入方式
8. Agent Tool / Skill / Provider / Fallback
9. Business Event / Entity / Schema 資料模型
10. LINE 群知識抽取 / Domain Profile / KG / Timeline
11. 文件知識庫 / RAG / LightRagFlow
12. 權限、審核、Audit、Promotion Workflow
13. 後台報表 / Agent Query / 圖表
```

目前已完成文件：

```text
1. LINE 入口與 Action Router
   - lineflowiq-01-line-entry-action-router-summary.html
   - lineflowiq-01-line-entry-action-router-summary.md

2. Action 類型收斂
   - lineflowiq-02-action-type-consolidation-summary.html
   - lineflowiq-02-action-type-consolidation-summary.md
```

下一個要討論：

```text
3. Temporal Gateway / Adapter
```

---

## 5. 總原則 v1

以下是目前已討論出的總原則：

1. LINE 官方帳號是企業操作入口，不只是通知通道。
2. 使用者從 LINE 進來後，所有事件都先進 LineFlowIQ Action Router。
3. LineFlowIQ 負責身份、角色、權限、場景、資料與入口控制。
4. Temporal 負責穩定流程、等待、重試、審批與長任務。
5. Hermes Agent 負責理解、抽取、摘要、查詢、回覆與工具調用，不直接保證流程穩定。
6. Rich Menu / Flex / Quick Reply 對使用者呈現業務場景，底層 action type 必須收斂。
7. LINE 訊息要先分流，不是所有內容都進 RAG / KG。
8. 所有有價值的互動，最後要沉澱成 Business Event、Entity、Timeline、Audit 或 Knowledge。
9. 前台保持 LINE 操作簡單，後台保持資料模型與流程狀態嚴謹。
10. n8n 不再是主架構，只視為歷史方案，不列入新版核心設計。
11. Agent 查詢必須先由 UI 或上下文決定 Scope，再進行工具調用；預設不做全域多來源查詢。
12. LINE 原生元件只負責低成本入口與少量選項；當選項超過原生元件承載能力時，進入 LIFF Command Center。
13. 業主不應直接理解底層 actionType，應透過 Action Template / 使用目的完成設定。

---

## 6. 已定案：1. LINE 入口與 Action Router

完整內容請看：

```text
lineflowiq-01-line-entry-action-router-summary.md
```

本節只保留接續新對話所需的核心摘要。

### 6.1 LINE 官方帳號是入口

使用者從 LINE 進來時，可能透過：

- Rich Menu
- Flex Message
- Quick Reply
- LIFF
- 文字訊息
- 語音訊息
- Postback
- Follow / Join event

LINE 是入口，不是流程引擎，也不是資料查詢引擎。

---

### 6.2 Visitor Rich Menu 與身份綁定

未綁定使用者先看到：

```text
Visitor Rich Menu
```

Visitor Rich Menu 可包含：

- 登錄
- 公司介紹
- 聯絡方式
- 客戶服務
- 官方網站

後台建立每個使用者時，系統產生一組唯一字碼 `bindingCode`。

登錄流程：

```text
未綁定 LINE user
  ↓
看到 Visitor Rich Menu
  ↓
點擊「登錄」
  ↓
建立 identity_binding_session
  ↓
使用者輸入唯一字碼
  ↓
系統驗證字碼
  ↓
找到對應內部 user
  ↓
綁定 lineUserId 與 userId
  ↓
讀取 role / memberLevel / permissionProfile
  ↓
切換成對應角色 Rich Menu
```

---

### 6.3 Role-based Command Center

同一家公司可能有不同角色：

- 客服
- 技術員
- 業務
- 主管
- 老闆
- 管理者

不同角色看到不同 Rich Menu，後續 Flex、Quick Reply、LIFF、Workflow、Agent、資料範圍也不同。

Rich Menu 是第一層 UX 分流，但不是唯一權限。

必須有三層保護：

```text
第一層：Rich Menu / UI 分流
第二層：Command Session 權限檢查
第三層：Tool / Data / Workflow 權限檢查
```

---

### 6.4 Command Center Admin / Runtime

#### Command Center Admin

後台設定端。

包含：

- LINE Channel 管理
- Rich Menu 圖文選單設定
- Rich Menu 區域按鈕設定
- Flex / 卡片素材管理
- Quick Reply 素材管理
- 按鈕動作類型設定
- 部署到 LINE
- 預覽
- 使用者 / 角色 / 會員等級設定
- 角色對應 Rich Menu 設定

#### Command Center Runtime

使用者在 LINE 實際看到與操作的 UI surface。

包含：

- Rich Menu
- Flex Message
- Quick Reply
- LIFF Page
- 文字提示
- 語音輸入
- 確認卡
- 結果卡
- 錯誤提示
- 重新選擇提示

---

### 6.5 Command Session / Interaction Step / Execution Run

#### Command Session

一次明確任務的後端狀態容器。

例如：

- 查某個 LINE 群最近一週房地產資訊
- 啟動維修申請
- 產生本週業務週報
- 完成主管審批
- 登錄 LINE 身份

#### Interaction Step

Command Session 中的每一步互動。

例如：

- 點 Rich Menu
- 點 Flex 卡片
- 選 Quick Reply
- LIFF Submit
- 語音輸入
- 文字輸入
- 確認查詢條件

#### Execution Run

某個 step 觸發後端實際執行。

例如：

- 呼叫 Azure AI Search
- 查 KG / Timeline
- 呼叫 Hermes 生成答案
- 呼叫 Temporal StartWorkflow
- Signal Temporal workflow
- 寫入 Business Event

---

### 6.6 Action Router

Action Router 負責把 LINE event 轉成系統內部 action。

輸入來源：

- Rich Menu postback
- Flex button postback
- Quick Reply postback
- LIFF submit
- LINE message
- LINE voice transcript
- Follow / join / member event

Action Router 負責：

1. 驗證 LINE event 與 channel。
2. 找到 lineUserId / lineGroupId。
3. 解析 user binding 狀態。
4. 取得 role / permission context。
5. 根據 postback/actionKey 找出 action definition。
6. 建立或續接 Command Session。
7. 套用 payloadPatch。
8. 決定 nextSurface 或 handler。
9. 交給 Command Orchestrator。
10. 記錄 interaction step / audit log。

Action Router 不負責：

- 實際查詢資料
- 執行 Temporal workflow 細節
- Hermes prompt 組合
- RAG / KG 查詢
- 複雜審批邏輯
- Business Event 投影

---

## 7. 已定案：2. Action 類型收斂

完整內容請看：

```text
lineflowiq-02-action-type-consolidation-summary.md
```

本節只保留接續新對話所需的核心摘要。

### 7.1 核心原則

> Action 不直接代表業務功能，而是代表平台操作意圖。  
> 業務差異必須放在 `sessionType`、`workflowKey`、`agentMode`、`queryMode`、`payloadPatch`、`nextSurface`、`permissionPolicy` 裡。

不應該做：

```text
actionType = repair_request
actionType = customer_complaint
actionType = inventory_report
actionType = anti_counterfeit_scan
actionType = query_line_group
actionType = generate_report
```

應該做：

```json
{
  "actionType": "start_session",
  "sessionType": "workflow_start_session",
  "workflowKey": "repair_request"
}
```

---

### 7.2 三層設計

```text
業主操作層：Action Template
系統設定層：Action Form / Action Config
底層執行層：Command Action Definition
```

業主不應直接選底層 actionType，而應選「使用目的」。

例如：

- 顯示卡片
- 顯示快速回覆
- 開啟網頁
- 開啟 LIFF 頁面 / 表單
- 連到 AI 助理
- 回覆一段文字
- 查詢資料
- 啟動工作流
- 處理待辦 / 審批

---

### 7.3 底層 9 種 Action Type

建議底層 actionType 收斂為 9 種：

| Action Type | 用途 |
|---|---|
| `display_surface` | 顯示 Flex、Quick Reply、文字提示、確認卡、結果卡 |
| `open_liff` | 開啟 LineFlowIQ 內部 LIFF 頁面或 Command Center mode |
| `open_url` | 開啟外部網址 |
| `start_session` | 建立新的 Command Session |
| `update_session` | 更新目前 Command Session 的 payload 或 currentStep |
| `execute_session` | 執行目前 Command Session 對應的 handler |
| `signal_pending` | 回覆既有 Pending Interaction 或 Temporal 等待中的 workflow |
| `simple_reply` | 單純回覆文字 |
| `cancel_session` | 取消、結束或返回目前 Command Session |

AI 助理通常不獨立成底層 actionType，而是：

```json
{
  "actionType": "start_session",
  "sessionType": "agent_workspace_session",
  "agentMode": "customer_support"
}
```

---

### 7.4 「觸發 Postback」要移除或改名

不要讓業主看到「Postback」這個 LINE 技術詞。

建議改名：

```text
自訂動作
進階動作
更新任務狀態
```

其中「進階動作」只給管理員或技術顧問使用。

---

### 7.5 後台 UX 原則

最重要原則：

> 業主不應該理解 Action Type。  
> 業主只需要選「這個按鈕要達成什麼目的」。

一般業主每個動作最多只看到：

1. 按鈕文字
2. 要做什麼
3. 要選哪個素材 / 表單 / AI / 工作流
4. 哪些角色可看到
5. 儲存

不應直接看到：

- actionType
- sessionType
- payloadPatch
- nextSurface
- allowedSessionTypes
- auditPolicy
- JSON

進階欄位只給系統管理員、技術顧問或內部人員使用。

---

### 7.6 不同 Surface 可用的 Action 不同

#### Rich Menu 區域

適合：

- 顯示卡片
- 顯示快速回覆
- 開啟網址
- 開啟 LIFF 頁面
- AI 助理
- 查詢資料
- 啟動工作流
- 回覆文字

不適合：

- update_session
- execute_session
- signal_pending

#### Flex Button

適合：

- 顯示快速回覆
- 開啟網址
- 開啟 LIFF 頁面
- AI 助理
- 查詢資料
- 啟動工作流
- 更新目前任務
- 確認執行

#### Quick Reply Button

適合：

- 更新目前任務
- 確認執行
- 取消 / 返回
- 回覆文字
- 回覆流程等待

#### LIFF Submit Button

適合：

- update_session
- execute_session
- start_session
- signal_pending
- cancel_session

---

## 8. Temporal / Hermes 既有概念

新對話若要討論第 3 單元，需要知道以下概念。

### 8.1 Temporal 在 LineFlowIQ 的定位

Temporal 不是 LINE 入口，也不是 Agent。

Temporal 負責：

- 長流程
- 等待使用者輸入
- 主管審批
- 多步驟任務
- 重試
- timeout
- 補資料
- 跨天或跨小時流程
- 流程狀態保存
- Workflow history
- Signal / Update / Query

Temporal 不應負責：

- 單純顯示 Flex
- 單純回覆文字
- 單純查一次資料
- 單純開 LIFF
- 單純 Agent 問答
- 短時間內可完成的普通查詢

---

### 8.2 Temporal Gateway / Adapter 的初步定位

第 3 單元要討論的是：

> Temporal Gateway / Adapter 是 LineFlowIQ 與 Temporal 之間的隔離層。  
> LineFlowIQ 只呼叫自己的 Workflow Gateway，不直接在 Action Router、Command Session、Hermes 或 LIFF 裡操作 Temporal SDK。

理想關係：

```text
Action Router / Command Orchestrator
        ↓
Workflow Gateway / Temporal Adapter
        ↓
Temporal Client SDK
        ↓
Temporal Workflow / Activity
```

這樣可以避免：

```text
Rich Menu 點擊直接 StartWorkflow
LIFF Submit 直接 SignalWorkflow
Hermes Agent 直接呼叫 Temporal Query
```

---

### 8.3 Temporal Gateway / Adapter 要處理的問題

第 3 單元應討論：

1. Temporal 在 LineFlowIQ 裡的角色是什麼？
2. 哪些情境要進 Temporal？
3. 哪些情境不應進 Temporal？
4. Temporal Gateway / Adapter 要負責什麼？
5. Command Session 跟 Temporal Workflow 怎麼關聯？
6. Start / Signal / Query / Cancel / Retry 要怎麼包裝？
7. workflowKey / workflowVersion 如何映射到 Temporal workflow type？
8. Workflow 執行結果如何回寫 LineFlowIQ？
9. Temporal error / timeout 如何回到 LINE / LIFF？
10. Temporal workflowId / runId / commandSessionId 如何關聯？

---

### 8.4 Command Session 與 Temporal Workflow 的關係

Command Session 不等於 Temporal Workflow。

```text
Command Session
  - LINE / LIFF 操作狀態
  - 使用者互動上下文
  - UI flow state
  - 短期或中期 session

Temporal Workflow
  - 穩定流程狀態
  - 長時間等待
  - retry / timeout
  - approval
  - pending interaction
  - workflow history
```

可能關聯方式：

```json
{
  "commandSessionId": "cmd_123",
  "sessionType": "workflow_start_session",
  "temporalWorkflowId": "tenant001-repair_request-20260619-0001",
  "temporalRunId": "run_xxx"
}
```

---

### 8.5 Temporal 觸發點

從第 1、2 單元來看，Temporal 主要從以下動作進入：

```text
start_session + workflow_start_session
  → Workflow Handler
  → Temporal Gateway / Adapter
  → StartWorkflow

signal_pending
  → Pending Interaction Handler
  → Temporal Gateway / Adapter
  → SignalWorkflow / UpdateWorkflow

task_session / approval
  → Task Handler
  → Temporal Gateway / Adapter
  → Signal / Query / Cancel
```

---

### 8.6 Hermes 與 Temporal 的分工

Hermes 負責：

- 理解自然語言
- 語音轉文字後的欄位抽取
- 資料摘要
- 問答
- 企劃
- 報表整理
- 文件生成
- 工作流草稿設計
- 工具調用建議

Temporal 負責：

- 流程狀態
- 長流程等待
- 審批
- 補資料
- retry / timeout
- workflow history
- signal / update / query

原則：

> Hermes 可以幫忙理解與建議，但不直接保證流程穩定。  
> Temporal 保證流程穩定，但不負責自然語言理解。  
> LineFlowIQ 負責把兩者串起來，並保存資料與權限上下文。

---

## 9. 知識與資料分流概念

LineFlowIQ 查詢時，不應預設讓 Agent 同時查所有資料。

目前分成三大來源：

```text
B. 工作流資料
   - Business Event
   - Entity Query
   - Workflow data
   - 固定報表

C. LINE 群資訊
   - Group Timeline
   - KG
   - Group Summary
   - Domain Profile

D. 文件知識庫
   - SOP
   - FAQ
   - 產品手冊
   - 合約範本
   - RAG / Document Search
```

Query Session 要先由 UI 或上下文確定 `queryMode`：

```json
{
  "sessionType": "query_session",
  "queryMode": "line_group_knowledge",
  "sourceScope": {
    "type": "line_group",
    "groupId": "repair_dispatch_group"
  },
  "allowedTools": [
    "group_timeline_search",
    "group_summary"
  ],
  "forbiddenTools": [
    "workflow_event_search",
    "document_rag_search"
  ]
}
```

---

## 10. 店家盤點 / 缺貨回報場景

後續架構應保留這個重要應用模板。

場景重點：

- 透過 LINE Rich Menu 啟動盤點或缺貨回報 Flow。
- 店員可用文字或語音一次回報多個品項。
- 不需要一筆一筆手動記錄。
- 系統用 STT 與 AI 抽取：
  - 品項
  - 剩餘量
  - 缺貨 / 低庫存狀態
  - 急迫程度
  - 門市
  - 補貨需求
- 轉成結構化資料與 Business Event。
- 後續可觸發：
  - 補貨
  - 採購
  - 主管通知
  - 報表分析
  - Agent 查詢

可查詢問題：

- 哪些品項最常缺貨？
- 哪些門市缺貨最多？
- 本週需要補貨清單？
- 哪些缺貨事件尚未處理？

這個場景應整合進未來 Workflow Catalog、Business Event Schema、Report / Agent Query 設計中。

---

## 11. 與舊專案功能的關係

使用者目前有舊專案：

```text
D:\projects\biz-mind\code
```

未來新 LineFlowIQ 可參考其中功能與設計，但不要沿用舊產品名稱。

可參考功能：

- LINE Channel 管理
- Webhook URL / QR Code / Bot Basic ID
- Push Message 狀態
- Rich Menu 圖文選單設定
- 版型選擇
- 區域按鈕動作綁定
- Flex Message / 卡片素材管理
- 多張輪播卡片
- Quick Reply 快速回覆素材管理
- Quick Reply 按鈕動作設定

這些應升級為：

```text
Command Center Admin
```

也就是：

- 管理 LINE Channel
- 管理 Rich Menu Surface
- 管理 Flex Surface
- 管理 Quick Reply Surface
- 管理按鈕 Action
- 綁定 Command Session Type
- 綁定 Workflow Key
- 綁定 Agent Mode
- 綁定 LIFF Mode
- 發布到 LINE

---

## 12. 新對話建議開場

若在 LineFlowIQ 專案中開新對話，建議貼上：

```text
我們繼續 LineFlowIQ 架構討論。

目前已完成：
0. 先定總原則
1. LINE 入口與 Action Router
2. Action 類型收斂

我已上傳：
- lineflowiq-00-architecture-master-context.md
- lineflowiq-01-line-entry-action-router-summary.md
- lineflowiq-02-action-type-consolidation-summary.md
- Temporal / Hermes 相關原始文件

請接著討論：
3. Temporal Gateway / Adapter

請不要重新推翻前面已定案內容，只針對第 3 單元做架構釐清。
先提出你的想法，再和我逐步討論。
```

---

## 13. 下一步：3. Temporal Gateway / Adapter

下一個單元要討論的初始問題：

### 13.1 Temporal 的角色

Temporal 在 LineFlowIQ 中應只負責流程穩定性，不負責 LINE UI、不負責 Agent 語意理解、不負責報表查詢。

### 13.2 Gateway / Adapter 的角色

Temporal Gateway / Adapter 是隔離層：

```text
LineFlowIQ Workflow Handler
  ↓
Temporal Gateway / Adapter
  ↓
Temporal SDK
  ↓
Temporal Workflow / Activity
```

### 13.3 要先確認的邊界

需要討論：

- 哪些 Command Session 會進 Temporal？
- workflow_start_session 怎麼轉 StartWorkflow？
- task_session / pending_interaction 怎麼轉 SignalWorkflow？
- Command Session 與 Temporal WorkflowId / RunId 怎麼關聯？
- Workflow Catalog 的 workflowKey 怎麼映射到 Temporal workflow type？
- Temporal 執行結果怎麼回寫 Business Event？
- Temporal timeout / failure 怎麼通知 LINE 使用者？
- Hermes 在 workflow 中扮演 Activity 還是外部工具？
- Temporal Worker / Activity 模組要到第 6 單元再細談，這一單元先討論 Gateway / Adapter 邊界。

---

## 14. 請後續對話遵守的規則

1. 請使用繁體中文。
2. 請以 LineFlowIQ 為產品名稱，不再使用 Biz-Mind 或 biz-pipeline 作為新版名稱。
3. 請不要把 n8n 放回新版核心架構。
4. 請不要急著談 MVP 或開發順序，除非使用者明確要求。
5. 目前是逐單元釐清架構邊界。
6. 每個單元討論完成後，應產出：
   - HTML 呈現版：讓使用者快速理解該單元做什麼。
   - Markdown 完整資訊版：供後續整合與 Codex / Claude Code 參考。
7. 請避免讓後台 UI 對業主過於複雜。
8. 請清楚區分：
   - 業主看到的操作語言
   - 系統內部 actionType
   - Command Session 狀態
   - Temporal workflow 狀態
   - Hermes Agent 推理任務
   - Business Event / Entity / Knowledge 資料層
