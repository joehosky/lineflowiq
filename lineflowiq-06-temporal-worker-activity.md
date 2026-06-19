# 6. Temporal Worker / Activity 模組
## LineFlowIQ Architecture Unit 06

> 本文件是 LineFlowIQ 架構第 6 單元：**Temporal Worker / Activity 模組**。  
> 它定義 LineFlowIQ 的 Temporal Worker 如何實作 workflows 與 activities，以及 Activity 如何查資料庫、呼叫 Hermes、呼叫 MCP、發 LINE、寫 Business Event / Timeline / Audit。

---

## 0. 本單元一句話

**Temporal Workflow 負責流程編排；LineFlowIQ Temporal Worker 實作 Workflow code 與 Activity code；Activity 才真正執行查資料、呼叫 Hermes、呼叫 MCP、發 LINE、寫 Postgres 等副作用。**

```text
Temporal Server
  ↓ 派發 workflow / activity task
LineFlowIQ Temporal Worker
  ├─ Workflows：流程順序、等待、retry、timeout、signal
  └─ Activities：查 DB、呼叫 Hermes、發 LINE、寫資料、呼叫 MCP
```

---

## 1. Worker 實作在哪裡

建議實作在 LineFlowIQ Go 專案內，作為獨立 process：

```text
code/server/cmd/temporal-worker/
  main.go

code/server/internal/workflows/
  anti_counterfeit_scan.go
  repair_report.go
  inventory_shortage_report.go
  monthly_report.go

code/server/internal/activities/
  line_activity.go
  database_activity.go
  hermes_activity.go
  mcp_activity.go
  pending_interaction_activity.go
  workflow_progress_activity.go
  business_event_activity.go
  audit_activity.go
```

LineFlowIQ API Server 與 Temporal Worker 可以同 repo、不同 process。

```text
LineFlowIQ API Server
  - LINE webhook
  - LIFF API
  - 後台 API
  - Action Router
  - Workflow Gateway

LineFlowIQ Temporal Worker
  - Workflow code
  - Activity code
  - 呼叫 LineFlowIQ services
  - 呼叫 Hermes Agent
  - 呼叫 MCP Gateway
  - 寫 LineFlowIQ Postgres
```

---

## 2. Workflow 與 Activity 分工

### 2.1 Workflow 負責

```text
決定流程順序
等待 signal / update
設定 timer / timeout
設定 retry policy
決定錯誤分支
決定何時建立 pending interaction
決定何時呼叫 Hermes / MCP / DB activity
維持 deterministic workflow state
```

### 2.2 Activity 負責

```text
查 LineFlowIQ Postgres
呼叫 LineFlowIQ service
呼叫 Hermes Agent API
呼叫 MCP server / external API
發 LINE reply / push / flex
建立 pending interaction
寫 workflow progress
寫 workflow result
寫 Business Event
寫 Timeline / KG / Audit
```

原則：

```text
Workflow 不直接查資料庫。
Workflow 不直接呼叫 Hermes HTTP API。
Workflow 不直接呼叫 LINE API。
Workflow 不直接呼叫 MCP。
Workflow 透過 Activity 做所有副作用。
```

---

## 3. Activity 不應全部細分，也不應全部萬用

建議三層分類：

```text
A. 通用基礎 Activity
B. 可配置型 Activity
C. 業務專用 Activity
```

---

## 4. 通用基礎 Activity

跨 workflow 可重用。

```text
LineSendMessageActivity
CreatePendingInteractionActivity
UpdateWorkflowProgressActivity
WriteWorkflowResultActivity
CallHermesActivity
CallMCPToolActivity
QueryDataActivity
WriteBusinessEventActivity
WriteTimelineEventActivity
RecordAuditEventActivity
```

這些 Activity 接收受控 key / schema / policy，不接收任意未驗證資料。

---

## 5. 可配置型 Activity

### 5.1 QueryDataActivity

用於常見讀取型查詢。

不建議讓 workflow 傳 raw SQL，而是傳 `queryKey`。

```json
{
  "queryKey": "inventory.low_stock_by_store",
  "queryVersion": "v1",
  "params": {
    "storeId": "store_001",
    "days": 7
  },
  "actorContext": {
    "userId": "user_001",
    "role": "manager"
  }
}
```

Activity 內部：

```text
檢查 queryKey 是否存在
檢查 actor 權限
檢查 params schema
呼叫 LineFlowIQ Data Service / Repository
回傳標準結果
```

適合：

```text
查報表資料
查 workflow run summary
查庫存狀態
查客戶資料
查 LINE 群 timeline 摘要
```

不適合：

```text
任意 SQL
任意 table scan
任意 update / delete
```

---

### 5.2 CallHermesActivity

不要為每個 prompt 建立 Activity。  
應用同一個 `CallHermesActivity`，透過 profile key 控制任務。

```json
{
  "taskType": "extract_inventory_report",
  "modelProfileKey": "fast_extract",
  "agentProfileKey": "store_inventory_agent",
  "systemPromptKey": "inventory_extract_v1",
  "toolsetProfileKey": "inventory_readonly_tools_v1",
  "outputSchemaKey": "inventory_extraction_result_v1",
  "contextRefs": {
    "tenantId": "t001",
    "storeId": "store_001",
    "workflowRunId": "wfr_001"
  },
  "input": {
    "transcript": "台中店鮮奶剩兩瓶，雞蛋沒了，明天早上要補"
  }
}
```

CallHermesActivity 只呼叫 LineFlowIQ Hermes Gateway Client：

```text
CallHermesActivity
  ↓
HermesGateway.RunTask(taskSpec)
  ↓
讀取 modelProfile / prompt / toolset / schema
  ↓
呼叫 Hermes Agent API
  ↓
回傳 structured result
```

Workflow 不直接指定實際 LLM 名稱。  
Workflow 只指定 `modelProfileKey`。

---

### 5.3 CallMCPToolActivity

當 workflow 明確知道要呼叫哪個工具時，可用 MCP Activity。

```json
{
  "mcpServerKey": "internal_erp",
  "toolKey": "get_order_by_id",
  "params": {
    "orderId": "O20260619001"
  },
  "actorContext": {
    "userId": "user_001",
    "role": "manager"
  }
}
```

適合：

```text
流程明確知道要查 ERP 訂單
流程明確知道要查 CRM 客戶
流程明確知道要查 Google Sheet
```

若需要 AI 自行判斷工具使用順序，則讓 Hermes Agent 使用受控 MCP tools。

---

## 6. 業務專用 Activity

涉及明確業務語意、狀態改變、idempotency、權限與 Business Event 投影時，建議做專用 Activity。

範例：

```text
VerifyAntiCounterfeitCodeActivity
CreateRepairTicketActivity
ApplyInventoryReportActivity
ApprovePurchaseRequestActivity
GenerateInvoiceExtractionActivity
FinalizeMonthlyReportActivity
```

### 6.1 什麼時候新增專用 Activity

| 情況 | 建議 |
|---|---|
| 只是查不同表、不同條件 | QueryDataActivity + queryKey |
| 只是 Hermes prompt 不同 | CallHermesActivity + systemPromptKey |
| 只是 Hermes tools 不同 | CallHermesActivity + toolsetProfileKey |
| 只是輸出 schema 不同 | CallHermesActivity + outputSchemaKey |
| 只是 MCP tool 不同 | CallMCPToolActivity + toolKey |
| 有業務狀態改變 | 專用 Activity |
| 會寫 Business Event | 專用 Activity 或專用 service method |
| 需要強 idempotency | 專用 Activity |
| 權限模型很特殊 | 專用 Activity |
| retry / timeout 風險不同 | 專用 Activity 或獨立 taskQueue |

簡單原則：

```text
讀取型、查詢型、生成型：可共用 Activity + config key
寫入型、狀態改變型、業務關鍵型：傾向專用 Activity
```

---

## 7. Hermes Agent 與 LineFlowIQ / Temporal 的關係

Hermes Agent 是獨立系統，可部署在同主機或其他主機。

建議關係：

```text
Temporal Workflow
  ↓
CallHermesActivity
  ↓
LineFlowIQ Hermes Gateway Client
  ↓
Hermes Agent API
```

不要讓 Workflow 直接呼叫 Hermes API。原因：

```text
Hermes 版本可能換
模型 provider 可能換
API auth 可能改
rate limit 可能加入
prompt / tool schema 需要集中管理
fallback / retry / token usage 需要集中記錄
```

---

## 8. Hermes Gateway Client

建議在 LineFlowIQ 裡建立：

```text
internal/hermesgateway/
  client.go
  task_router.go
  model_profile.go
  prompt_catalog.go
  toolset_catalog.go
  schema_catalog.go
  usage_logger.go
```

Hermes Gateway Client 負責：

```text
- modelProfileKey → provider / model / endpoint
- systemPromptKey → system prompt content
- toolsetProfileKey → allowed tools / MCP servers
- outputSchemaKey → structured output schema
- tenant isolation
- auth / API key
- timeout / retry
- fallback model
- token usage log
- sensitive data filtering
```

---

## 9. Model Profile

不同任務可以使用不同 LLM / model。

Workflow 不寫死 model，而是傳：

```text
modelProfileKey
```

範例：

```json
{
  "profileKey": "fast_extract",
  "displayName": "快速欄位抽取",
  "taskLevel": "simple",
  "provider": "openrouter",
  "model": "~google/gemini-flash-latest",
  "temperature": 0.1,
  "timeoutSeconds": 20,
  "fallbackProfileKey": "standard_extract"
}
```

```json
{
  "profileKey": "advanced_reasoning",
  "displayName": "複雜推理",
  "taskLevel": "complex",
  "provider": "openrouter",
  "model": "~anthropic/claude-sonnet-latest",
  "temperature": 0.2,
  "timeoutSeconds": 90,
  "fallbackProfileKey": "standard_reasoning"
}
```

### 9.1 任務對應建議

| 任務 | modelProfileKey |
|---|---|
| 欄位抽取 | `fast_extract` |
| 簡單分類 | `fast_classify` |
| 客服回覆修飾 | `standard_reply` |
| 報表摘要 | `standard_summary` |
| 多資料來源推理 | `advanced_reasoning` |
| 工具調用型 Agent | `agentic_tool_use` |
| 高風險決策輔助 | `careful_reasoning` |
| 圖片理解 | `vision_analysis` |

---

## 10. MCP 調用策略

LineFlowIQ 支援兩種 MCP 使用模式。

### 10.1 Workflow 明確調用 MCP

```text
Temporal Workflow
  ↓
CallMCPToolActivity
  ↓
MCP Gateway / MCP Server
```

適合 deterministic 工具調用：

```text
查 ERP 訂單
查 CRM 客戶
查 Google Sheet
查內部資料庫受控查詢
```

### 10.2 Hermes Agent 使用 MCP

```text
Temporal Workflow
  ↓
CallHermesActivity
  ↓
Hermes Agent
  ↓
Hermes 使用受控 MCP tools
```

適合 AI 判斷工具使用順序：

```text
查客戶最近訂單 + 客服紀錄 + 產生摘要
```

### 10.3 安全原則

不要把 LineFlowIQ Postgres 直接開成無限制 MCP database tool。

應只暴露受控工具：

```text
search_business_events
get_workflow_run_summary
query_inventory_status
get_customer_profile
search_group_timeline
```

不暴露：

```text
raw SQL
任意 table scan
任意 update / delete
```

---

## 11. Activity Idempotency

所有會寫資料或呼叫外部系統的 Activity 必須設計 idempotency。

範例：

```text
WriteBusinessEventActivity
  idempotencyKey = workflowRunId + eventType + businessKey

LineSendMessageActivity
  idempotencyKey = workflowRunId + messagePurpose + recipient

CreatePendingInteractionActivity
  idempotencyKey = workflowRunId + pendingType + stepName
```

避免 Temporal retry 造成：

```text
重複發 LINE
重複寫 Business Event
重複建立 pending interaction
重複扣庫存
```

---

## 12. Activity Retry / Timeout

不同 Activity 需要不同 retry policy。

| Activity | Retry 建議 |
|---|---|
| QueryDataActivity | 短 retry，避免 DB 壓力 |
| CallHermesActivity | 中長 timeout，可 fallback model |
| LineSendMessageActivity | 短 retry，注意 LINE error code |
| CreatePendingInteractionActivity | 必須 idempotent，可 retry |
| WriteBusinessEventActivity | 必須 idempotent，可 retry |
| CallMCPToolActivity | 依外部系統設定 retry / timeout |

Workflow Template 可提供預設 policy，但 Activity 可覆蓋。

---

## 13. Worker Task Queue 規劃

建議依負載與風險拆 task queue：

```text
lineflowiq-default
lineflowiq-report
lineflowiq-ai
lineflowiq-integration
lineflowiq-critical
```

| Task Queue | 適合 |
|---|---|
| `lineflowiq-default` | 一般流程 |
| `lineflowiq-report` | 報表、摘要、長任務 |
| `lineflowiq-ai` | Hermes 密集任務 |
| `lineflowiq-integration` | ERP / CRM / MCP / 外部 API |
| `lineflowiq-critical` | 高優先級通知、審批、異常 |

---

## 14. Workflow 範例：本月報表生成

```text
MonthlyReportWorkflow
  ↓
UpdateWorkflowProgressActivity("started")
  ↓
QueryDataActivity(queryKey = sales.monthly_summary)
  ↓
QueryDataActivity(queryKey = inventory.monthly_shortage)
  ↓
CallHermesActivity(
    taskType = monthly_report_summary,
    modelProfileKey = advanced_reasoning,
    systemPromptKey = monthly_report_summary_v1
  )
  ↓
WriteWorkflowResultActivity
  ↓
UpdateWorkflowProgressActivity("completed")
```

若 deliveryMode = `reply_then_liff_result`：

```text
不呼叫 LinePushMessageActivity
結果由 LIFF /w/result?t=token 查詢
```

若 deliveryMode = `line_push_on_complete`：

```text
LinePushMessageActivity 發完成通知
```

---

## 15. Workflow 範例：店家缺貨回報

```text
InventoryShortageReportWorkflow
  ↓
CallHermesActivity(
    taskType = extract_inventory_report,
    modelProfileKey = fast_extract
  )
  ↓
ValidateExtractedItemsActivity
  ↓
ApplyInventoryReportActivity
  ↓
WriteBusinessEventActivity
  ↓
NotifyManagerActivity 或 LineSendMessageActivity
  ↓
UpdateWorkflowProgressActivity("completed")
```

分工：

```text
Hermes：抽取品項、數量、急迫程度
LineFlowIQ Activity：驗證品項、門市、權限、寫入 business_events
Temporal Workflow：決定流程順序與錯誤分支
```

---

## 16. Workflow 範例：多次 human-in-the-loop

```text
RepairReportWorkflow
  ↓
CreatePendingInteractionActivity(type = fill_form)
  ↓
Wait for RepairFormSubmitted signal
  ↓
CreatePendingInteractionActivity(type = take_photo)
  ↓
Wait for PhotoSubmitted signal
  ↓
CreatePendingInteractionActivity(type = approve_request)
  ↓
Wait for ApprovalSubmitted update
  ↓
CreateRepairTicketActivity
  ↓
WriteBusinessEventActivity
  ↓
LineSendMessageActivity
```

---

## 17. Activity 回寫 LineFlowIQ Postgres

Workflow progress 與 result 必須寫入 LineFlowIQ Postgres。

Activity：

```text
UpdateWorkflowProgressActivity
WriteWorkflowResultActivity
WriteBusinessEventActivity
WriteTimelineEventActivity
RecordAuditEventActivity
```

這些資料供：

```text
LIFF result page
後台查詢
報表
Agent query
audit
reconciler
```

---

## 18. Worker 與 LineFlowIQ Service 的關係

Activity 不一定直接寫 repository，也可以呼叫內部 service。

建議：

```text
Activity
  ↓
Application Service
  ↓
Repository / External Client
```

例如：

```text
ApplyInventoryReportActivity
  ↓
InventoryService.ApplyReport()
  ↓
BusinessEventRepository.Insert()
  ↓
InventoryProjectionRepository.Update()
```

這樣 API Server 與 Worker 可重用同一組 domain service。

---

## 19. 本單元最終結論

1. Temporal Worker 實作在 LineFlowIQ Go 專案內，作為獨立 process。
2. Workflow code 負責流程順序、等待、retry、timeout、signal。
3. Activity code 負責查資料庫、呼叫 Hermes、呼叫 MCP、發 LINE、寫 Postgres。
4. Workflow 不直接呼叫 Hermes API / LINE API / DB / MCP。
5. Activity 不應每個 prompt / query 都細分，也不應全部做成萬用。
6. 讀取型、查詢型、生成型適合通用 Activity + config key。
7. 寫入型、狀態改變型、業務關鍵型適合專用 Activity。
8. CallHermesActivity 必須透過 LineFlowIQ Hermes Gateway Client。
9. Hermes model / provider / prompt / tool schema 應透過 profile key 管理，不寫死在 workflow。
10. MCP 可以由 Workflow 明確調用，也可以由 Hermes Agent 透過受控 tools 調用。
11. 所有有副作用 Activity 必須 idempotent，避免 retry 造成重複寫入或重複發送。
12. Workflow progress / result / business event / audit 必須回寫 LineFlowIQ Postgres。
13. 長任務結果可由 LIFF result page 顯示，不一定要 LINE Push。
