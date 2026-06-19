# 3. Temporal Gateway / Adapter
## LineFlowIQ Architecture Unit 03

> 本文件是 LineFlowIQ 架構第 3 單元：**Temporal Gateway / Adapter**。  
> 它承接：
>
> - `0. 先定總原則`
> - `1. LINE 入口與 Action Router`
> - `2. Action 類型收斂`
>
> 本文件不是 MVP 規劃，也不是開發順序文件；它只定義 **LineFlowIQ 如何安全、穩定、可維護地接入 Temporal**。

---

## 0. 本單元一句話

**Temporal Gateway / Adapter 是 LineFlowIQ 內部所有模組進入 Temporal 的唯一門口。**

Action Router、LIFF Controller、Hermes Agent、一般 API Controller 都不應直接呼叫 Temporal SDK。所有 Temporal Start / Signal / Update / Query / Cancel 都必須透過 LineFlowIQ 自己的 Workflow Gateway，再由 Temporal Adapter 封裝 Temporal SDK。

```text
LINE / LIFF / Rich Menu / Flex / Quick Reply
  ↓
Action Router / Command Orchestrator
  ↓
Workflow Handler / Pending Interaction Handler
  ↓
Workflow Gateway                ← LineFlowIQ 應用層入口
  ↓
Temporal Adapter                ← Temporal SDK 封裝層
  ↓
Temporal SDK / Temporal Server
```

---

## 1. Temporal 在 LineFlowIQ 裡的角色

Temporal 在 LineFlowIQ 中的定位是：

```text
可靠流程執行核心 / Durable Workflow Runtime
```

它負責：

| 能力 | 說明 |
|---|---|
| 長流程 | 跨分鐘、跨小時、跨天的流程 |
| 等待 | 等使用者掃碼、填表、補資料、主管審批 |
| retry | 外部 API、LINE 發送、Hermes 呼叫、資料庫操作失敗時重試 |
| timeout | 使用者未回覆、審批逾期、流程卡住 |
| workflow history | 保留流程執行軌跡 |
| Signal / Update | 讓 LIFF submit、Quick Reply、審批結果回到流程 |
| Query | 後台或 LIFF 查詢流程目前狀態 |
| Cancel | 使用者或管理者取消流程 |

Temporal 不負責：

```text
LINE Rich Menu 顯示
Flex / Quick Reply 組裝
LIFF 頁面渲染
角色 Rich Menu 切換
Command Session UI 狀態
Hermes prompt 組合
自然語言理解
報表查詢 UI
Knowledge Graph 查詢 UI
Business Event schema 設計
```

核心分工：

```text
LineFlowIQ = 入口、身份、角色、權限、Command Session、資料、後台
Temporal   = 穩定流程、等待、審批、retry、timeout、workflow history
Hermes     = 理解、抽取、摘要、生成、工具調用
```

---

## 2. 哪些情境要進 Temporal

符合以下條件之一，就適合進 Temporal：

```text
會等待人
會等待外部系統
會跨多步驟
需要 retry / timeout
需要審批
需要保存流程歷史
需要可靠地從中斷處繼續
```

| 情境 | 是否進 Temporal | 原因 |
|---|---:|---|
| 防偽掃碼驗證 | 是 | 等待掃碼、查資料、回寫、可能異常處理 |
| 維修回報 | 是 | 可能補資料、上傳照片、通知主管、追蹤狀態 |
| 採購 / 報價審批 | 是 | 等待主管同意 / 拒絕、timeout、audit |
| 店家盤點 / 缺貨回報 | 是 | AI 抽取、結構化事件、補貨通知、後續追蹤 |
| 發票上傳 / OCR / 人工確認 | 是 | 多步驟、AI + 人工確認、可能重試 |
| 產生本月報表 / 本週摘要 | 是 | 複雜查詢、Hermes 推理、可能耗時 |
| 定期 LINE 群知識抽取 | 可進 | 若需要排程、補跑、失敗重試，適合 |
| 單次快速查詢 | 通常否 | Query Handler / Hermes / Data Service 即可 |

---

## 3. 哪些情境不應進 Temporal

| 情境 | 不進 Temporal 的原因 |
|---|---|
| 單純顯示 Flex Message | LineFlowIQ Surface Runtime 即可 |
| 單純 Quick Reply 選單 | Command Session / nextSurface 即可 |
| 單純回覆文字 | `simple_reply` 即可 |
| 單純開 LIFF | `open_liff` 即可 |
| 單純開外部 URL | `open_url` 即可 |
| 一次性查資料且可立即回覆 | Query Handler / Data Service 即可 |
| 一般 Hermes Agent 對話 | 走 Hermes Gateway，不進 Temporal |
| 身份綁定輸入 binding code | Command Session 即可 |
| 使用者瀏覽後台報表 | LineFlowIQ 報表查詢，不是流程 |

判斷原則：

```text
如果 1～3 秒內可以完成、沒有等待、沒有流程歷史需求、沒有 retry / timeout 價值，
就不要進 Temporal。
```

---

## 4. Gateway 與 Adapter 的兩層設計

建議分成兩個概念：

```text
Workflow Gateway
  = LineFlowIQ 內部應用層介面，懂 workflowKey、tenant、role、catalog、run record

Temporal Adapter
  = Temporal SDK 封裝層，只處理 Start / Signal / Update / Query / Cancel
```

### 4.1 Workflow Gateway 責任

Workflow Gateway 比較懂 LineFlowIQ 的語意，負責：

```text
- 接收 workflowKey / workflowVersion
- 讀取 Workflow Catalog
- 檢查 workflow 是否 enabled / published
- 檢查權限與 input schema
- 建立 workflow_run 紀錄
- 產生 temporalWorkflowId
- 組合 tenant / channel / user / role / commandSession context
- 呼叫 Temporal Adapter
- 記錄 start / signal / update / query / cancel audit
- 將 Temporal 錯誤轉成 LineFlowIQ 可理解的錯誤碼
- 回傳 WorkflowRunRef / WorkflowState
```

### 4.2 Temporal Adapter 責任

Temporal Adapter 只負責封裝 Temporal SDK：

```text
- 初始化 Temporal client
- StartWorkflow
- SignalWorkflow
- UpdateWorkflow
- QueryWorkflow
- CancelWorkflow
- 封裝 taskQueue / workflowType / workflowId / runId
- 將 Temporal SDK error 轉成 adapter error
```

Temporal Adapter 不應知道：

```text
Rich Menu 是什麼
Flex Message 是什麼
Hermes prompt 是什麼
某個企業流程的業務規則是什麼
Business Event schema 怎麼設計
```

---

## 5. Command Session 與 Temporal Workflow 的關係

核心原則：

> **Command Session 不等於 Temporal Workflow。**

### 5.1 Command Session 管什麼

Command Session 是 LineFlowIQ 的互動狀態容器，負責：

```text
使用者從 LINE / LIFF 進來後，正在做哪件任務
目前 UI step 到哪裡
使用者選了什麼
payload 暫存了什麼
下一個 surface 是什麼
是否等待確認
是否進入 handler
```

範例：

```json
{
  "commandSessionId": "cmd_01J...",
  "sessionType": "workflow_start_session",
  "status": "active",
  "workflowKey": "monthly_report_generation",
  "currentStep": "confirm_before_start",
  "payload": {
    "period": "this_month",
    "reportType": "sales_summary"
  }
}
```

### 5.2 Temporal Workflow 管什麼

Temporal Workflow 是穩定流程狀態，負責：

```text
流程是否已啟動
目前流程走到哪個狀態
是否正在等待 pending interaction
是否正在等待主管審批
哪個 activity 失敗
是否已 retry
是否 timeout
流程最終完成或失敗
```

範例：

```json
{
  "workflowRunId": "wfr_01J...",
  "temporalWorkflowId": "lfq.t001.monthly_report_generation.wfr_01J...",
  "temporalRunId": "run_xxx",
  "workflowKey": "monthly_report_generation",
  "workflowVersion": "v1",
  "status": "processing"
}
```

### 5.3 關聯方式

常見情況是：

```text
一個 Command Session 啟動一個 Temporal Workflow
```

但不是永遠如此：

| 關係 | 例子 |
|---|---|
| 1 個 Command Session，不啟動 workflow | 顯示卡片、單次查詢、Agent 問答 |
| 1 個 Command Session，啟動 1 個 workflow | 維修回報、防偽掃碼、產生報表 |
| 1 個 workflow，產生多個 pending interactions | 掃碼 → 補資料 → 主管審批 |
| 1 個 workflow，被多個不同 Command Session signal | 主管從另一個入口審批、員工補資料 |
| Command Session 已過期，但 workflow 仍存在 | 長流程審批、背景報表生成 |

因此，長任務結果頁不應依賴目前 active Command Session，而應依賴 `workflowRunToken` / `workflowRunId`。

---

## 6. StartWorkflow 封裝

LineFlowIQ 內部不應直接傳 Temporal workflow type，而應傳 `workflowKey` / `workflowVersion`。

### 6.1 介面概念

```go
type WorkflowGateway interface {
    StartWorkflow(ctx context.Context, in StartWorkflowInput) (*WorkflowRunRef, error)
}
```

### 6.2 StartWorkflowInput

```go
type StartWorkflowInput struct {
    TenantID         string
    ChannelID        string
    CommandSessionID string
    ActionKey        string

    WorkflowKey      string
    WorkflowVersion  string // 空值代表 active published version

    SourceSurface    string // rich_menu / flex / quick_reply / liff / text
    SourceComponent  string // button / area / submit / message
    SourceEventID    string

    Actor            ActorContext
    LineContext      LineContext

    Input            map[string]any
    DeliveryPolicy   DeliveryPolicy
    IdempotencyKey   string
    CorrelationID    string
}
```

### 6.3 StartWorkflow 流程

```text
1. Workflow Handler 收到 execute_session 或文字 intent
2. 呼叫 WorkflowGateway.StartWorkflow
3. Gateway 用 tenantId + workflowKey + workflowVersion 查 Workflow Catalog
4. 檢查 workflow enabled / published
5. 檢查 permissionPolicy / input schema
6. 建立 LineFlowIQ workflowRunId
7. 產生 temporalWorkflowId
8. 建立 workflow_result_token（若 deliveryMode 需要 LIFF 結果頁）
9. 寫入 workflow_runs status = starting
10. 呼叫 TemporalAdapter.StartWorkflow
11. 回寫 temporalRunId、status = running
12. 回傳 WorkflowRunRef
13. Command Orchestrator 回 LINE / LIFF 起始訊息
```

### 6.4 temporalWorkflowId 命名

建議：

```text
lfq.{tenantId}.{workflowKey}.{workflowRunId}
```

範例：

```text
lfq.t001.monthly_report_generation.wfr_01JABCDEF
```

不要直接使用 LINE userId 當 workflowId。

---

## 7. SignalWorkflow / UpdateWorkflow 封裝

Signal / Update 不應由 LIFF Controller 直接呼叫 Temporal SDK。

正確流程：

```text
LIFF submit / Quick Reply / Flex button / 審批結果
  ↓
Pending Interaction Handler
  ↓
檢查 token / identity / permission / expiry / duplicate
  ↓
寫 pending_interactions.result_json
  ↓
Workflow Gateway Signal / Update
  ↓
Temporal Adapter
```

### 7.1 SignalWorkflowInput

```go
type SignalWorkflowInput struct {
    TenantID             string
    WorkflowRunID        string
    TemporalWorkflowID   string
    TemporalRunID        string // 可選

    PendingInteractionID string
    CommandSessionID     string

    SignalName           string
    Payload              map[string]any

    Actor                ActorContext
    IdempotencyKey       string
    CorrelationID        string
}
```

### 7.2 Signal vs Update

| 操作 | 適合情境 |
|---|---|
| Signal | fire-and-forget，例如掃碼結果、上傳結果、補資料 |
| Update | 需要同步確認 workflow 是否接受，例如審批、防重複提交、關鍵表單 |

建議：

```text
一般非關鍵提交：Signal
重要提交 / 防重複 / 需要同步驗證：Update
```

---

## 8. QueryWorkflow 封裝

Query 有兩種用途：

```text
後台查 workflow 狀態
LIFF 查 workflow result page 狀態
```

前台不應直接看到 Temporal 原始狀態，Gateway 應轉成 LineFlowIQ 可呈現的 `WorkflowState`。

### 8.1 QueryWorkflowInput

```go
type QueryWorkflowInput struct {
    TenantID           string
    WorkflowRunID      string
    TemporalWorkflowID string
    QueryName          string
    Actor              ActorContext
}
```

### 8.2 WorkflowState 範例

```json
{
  "workflowRunId": "wfr_01J...",
  "workflowKey": "monthly_report_generation",
  "workflowVersion": "v1",
  "status": "processing",
  "currentStage": "正在呼叫 Hermes 產生摘要",
  "startedAt": "2026-06-19T10:00:00+08:00",
  "lastUpdatedAt": "2026-06-19T10:03:00+08:00",
  "progress": {
    "percent": 60,
    "message": "正在整理業務資料"
  },
  "summary": {
    "title": "本月業務報表"
  }
}
```

---

## 9. CancelWorkflow 封裝

取消不應暴露 Temporal technical wording 給業主。業主看到的是：

```text
取消任務
撤回申請
結束流程
作廢此單
```

### 9.1 CancelWorkflowInput

```go
type CancelWorkflowInput struct {
    TenantID           string
    WorkflowRunID      string
    TemporalWorkflowID string

    ReasonCode         string
    ReasonText         string

    Actor              ActorContext
    Source             string // line / liff / admin
}
```

### 9.2 操作語意

| LineFlowIQ 操作 | Temporal 操作 |
|---|---|
| 使用者取消未送出任務 | 取消 Command Session 即可 |
| 使用者撤回已啟動流程 | RequestCancelWorkflow |
| 管理者強制中止異常流程 | TerminateWorkflow，高權限 + audit |
| pending interaction 過期 | workflow timer timeout 或 timeout branch |
| 已完成流程 | 不可取消，只能建立反向補償流程或標記作廢 |

---

## 10. workflowKey / workflowVersion 映射 Temporal workflow type

Action Definition 不保存完整 workflow 邏輯，也不保存 Temporal workflow type。

三層關係：

```text
業主看到：
  工作流範本名稱，例如「本月報表生成」

Action Definition 儲存：
  workflowKey = monthly_report_generation
  workflowVersion = v1 或空值

Workflow Catalog 儲存：
  workflowKey + workflowVersion
  → temporalWorkflowType
  → taskQueue
  → inputSchema
  → defaultTimeout
  → deliveryPolicy
  → configJson
```

範例：

```json
{
  "tenantId": "t001",
  "workflowKey": "monthly_report_generation",
  "workflowVersion": "v1",
  "displayName": "本月報表生成",
  "temporalWorkflowType": "MonthlyReportWorkflow",
  "taskQueue": "lineflowiq-default",
  "inputSchemaKey": "monthly_report_input_v1",
  "defaultTimeoutSeconds": 1800,
  "enabled": true,
  "published": true,
  "deliveryPolicy": {
    "deliveryMode": "reply_then_liff_result",
    "pushOnComplete": false
  }
}
```

版本原則：

```text
workflowVersion 空值：使用目前 active published version
workflow 啟動後：必須把實際 workflowVersion 固定寫入 workflow_run
workflow template 改版後：不影響已啟動 workflow run
舊版本 workflow 還有 run 未完成：worker 必須保留對應 workflow type 或相容 handler
```

---

## 11. Temporal 執行結果如何回寫 LineFlowIQ

結果與狀態不能只存在 Temporal history。LineFlowIQ Postgres 必須保存產品可查詢的狀態與結果。

### 11.1 Temporal DB vs LineFlowIQ Postgres

```text
Temporal DB
  = execution truth
  = workflow history、activity retry、signal、timer、timeout

LineFlowIQ Postgres
  = product / business / reporting truth
  = 後台、LIFF、LINE、報表、Agent 查詢需要看的資料
```

即使使用同一台 PostgreSQL server，也建議不同 database 或 schema。

### 11.2 三種回寫方式

#### A. Gateway 回寫 lifecycle

Gateway 記錄：

```text
starting
running
signal_sent
query_requested
cancel_requested
start_failed
signal_failed
cancel_failed
```

#### B. Activity 回寫業務結果

Workflow 內部透過 Activity 寫：

```text
UpdateWorkflowProgressActivity
WriteWorkflowResultActivity
WriteBusinessEventActivity
WriteTimelineEventActivity
RecordAuditEventActivity
```

#### C. Reconciler 補償同步

避免 Temporal 已完成但 LineFlowIQ DB 狀態沒更新：

```text
WorkflowRunReconciler
  ↓
查 running / stale workflow runs
  ↓
Query Temporal
  ↓
修正 LineFlowIQ workflow run status
```

---

## 12. Failure / Timeout 如何回 LINE / LIFF

### 12.1 StartWorkflow 同步失敗

例如：

```text
workflowKey 不存在
workflow disabled
使用者無權限
Temporal server 暫時不可用
input schema 不合法
```

處理：

```text
Workflow Gateway 回標準錯誤
  ↓
Workflow Handler / Command Orchestrator
  ↓
回 LINE 或 LIFF 錯誤提示
```

使用者文案：

```text
目前無法啟動此流程，請稍後再試或聯絡管理員。
```

### 12.2 Signal / Update 同步失敗

例如：

```text
pending interaction 已過期
workflow 已完成
workflow 不存在
重複提交
payload 不合法
```

LIFF 文案：

```text
此表單已逾期或已提交，請回 LINE 重新開始。
```

### 12.3 Workflow 非同步失敗

由 workflow failure branch 處理：

```text
Workflow catch / failure branch
  ↓
UpdateWorkflowRunStatusActivity(status = failed)
  ↓
RecordAuditEventActivity
  ↓
依 failurePolicy 決定是否通知 LINE / 管理者 / 只顯示於 LIFF
```

### 12.4 Timeout

| Timeout 類型 | 處理 |
|---|---|
| Pending Interaction 過期 | 更新 pending_interaction = expired，workflow 走 timeout branch |
| 整個 workflow timeout | 更新 workflow_run = timed_out，通知使用者或管理者 |
| LIFF result page timeout | 結果頁顯示已逾期或需要重新啟動 |

---

## 13. Response Delivery Strategy

LineFlowIQ 必須支援不同結果呈現方式，避免所有長任務都依賴 LINE Push Message。

### 13.1 Delivery Modes

| Mode | 說明 | 適合情境 |
|---|---|---|
| `reply_only` | webhook 當下用 Reply API 回覆 | 簡單任務 |
| `reply_then_liff_result` | Reply 回 Flex / LIFF 連結，結果在 LIFF 看 | 複雜 Hermes 任務、報表生成 |
| `liff_result_only` | 使用者已在 LIFF，結果全程在 LIFF 看 | LIFF 內啟動任務 |
| `line_push_on_complete` | 背景完成後 Push LINE | 客戶願意支付 push 成本 |

### 13.2 DeliveryPolicy 範例

```json
{
  "deliveryMode": "reply_then_liff_result",
  "startTiming": "before_liff_open",
  "replyOnStart": true,
  "pushOnComplete": false,
  "resultSurface": "liff_workflow_result",
  "resultLinkMode": "workflow_run_token",
  "costPolicy": "avoid_push",
  "tokenPolicy": {
    "ttlMinutes": 10080,
    "bindToLineUser": true,
    "allowRefresh": true
  }
}
```

---

## 14. Workflow Result Token / LIFF Result Page

長任務從 LINE 文字啟動後，可以立即回 Flex card，讓使用者稍後再點進 LIFF 看進度。

### 14.1 不建議直接帶 workflowRunId

不要：

```text
https://liff.line.me/{liffId}/workflow/result?workflowRunId=wfr_123
```

建議：

```text
https://liff.line.me/{liffId}/w/result?t=wrft_xxxxx
```

`wrft_xxxxx` 是 workflow result token，不是真實 workflowRunId。

### 14.2 Token 驗證流程

```text
1. 使用者點 Flex button
2. 開啟 LIFF /w/result?t=wrft_xxxxx
3. LIFF init 取得 LINE user context
4. 呼叫 LineFlowIQ API
5. LineFlowIQ 驗證 token hash
6. 驗證 tenant / lineUserId / userId / role / permission
7. 查 workflow_run + workflow_result
8. 回傳 processing / completed / failed / timed_out
```

### 14.3 中途問其他問題不影響

因為 LIFF result page 不是靠目前 active Command Session，而是靠：

```text
workflowResultToken → workflowRunId → workflow status / result
```

因此使用者 10 分鐘後點同一張 Flex card，仍可回到同一個 workflow 的結果頁。

---

## 15. 建議資料表

### 15.1 workflow_runs

```text
id
 tenant_id
 template_id
 workflow_key
 workflow_version
 command_session_id
 temporal_workflow_id
 temporal_run_id
 channel_id
 line_user_id
 line_group_id
 actor_user_id
 status
 current_stage
 progress_json
 input_json
 summary_json
 result_json
 delivery_policy_json
 started_at
 last_signaled_at
 completed_at
 failed_at
 cancelled_at
 failed_reason
 created_at
 updated_at
```

### 15.2 workflow_run_events

```text
id
 tenant_id
 workflow_run_id
 event_type
 event_source
 command_session_id
 pending_interaction_id
 actor_user_id
 payload_json
 error_code
 error_message
 created_at
```

### 15.3 workflow_result_tokens

```text
id
 tenant_id
 workflow_run_id
 token_hash
 token_type
 line_user_id
 actor_user_id
 permission_scope_json
 expires_at
 revoked_at
 used_count
 last_used_at
 created_at
```

### 15.4 workflow_results

```text
id
 tenant_id
 workflow_run_id
 result_type
 status
 title
 summary_text
 result_json
 result_markdown
 result_html
 created_at
 updated_at
```

---

## 16. 建議 package 邊界

```text
internal/workflowgateway/
  service.go
  types.go
  errors.go

internal/temporaladapter/
  client.go
  starter.go
  signaler.go
  updater.go
  query.go
  cancel.go
  errors.go

internal/workflowcatalog/
  service.go
  repository.go

internal/workflowrun/
  repository.go
  events.go
  result_token.go

internal/pendinginteraction/
  handler.go
  service.go
```

禁止依賴方向：

```text
linewebhook  → Temporal SDK
LIFF         → Temporal SDK
Hermes       → Temporal SDK
ActionRouter → Temporal SDK
Controller   → Temporal SDK
```

---

## 17. 本單元最終結論

1. Temporal 是可靠流程核心，只處理長流程、等待、retry、timeout、審批與 workflow history。
2. Temporal 不處理 LINE UI、不處理 Rich Menu、不處理 Hermes 推理、不處理報表 UI。
3. Workflow 可以查資料庫、呼叫 Hermes、呼叫 MCP，但必須透過 Activity。
4. Action Router、LIFF Controller、Hermes Agent 不得直接呼叫 Temporal SDK。
5. LineFlowIQ 內部只能透過 Workflow Gateway 呼叫 Temporal。
6. Workflow Gateway 使用 workflowKey / workflowVersion，不暴露 Temporal workflow type 給 Action Definition。
7. Workflow Catalog 負責映射 Temporal workflow type / taskQueue / input schema / delivery policy。
8. Command Session 不等於 Temporal Workflow；Command Session 管互動狀態，Temporal Workflow 管流程狀態。
9. Workflow 結果必須回寫 LineFlowIQ Postgres，不能只存在 Temporal history。
10. 長任務支援 LIFF Result Page 與 Workflow Result Token，讓使用者稍後點 Flex card 看同一個 workflow 的進度與結果。
11. 客戶若希望完成後全程在 LINE 收結果，可用 LINE Push Mode，並由客戶承擔推播訊息成本。
