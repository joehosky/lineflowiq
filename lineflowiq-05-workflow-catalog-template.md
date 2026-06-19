# 5. Workflow Catalog / Workflow Template
## LineFlowIQ Architecture Unit 05

> 本文件是 LineFlowIQ 架構第 5 單元：**Workflow Catalog / Workflow Template**。  
> 它定義 LineFlowIQ 如何用 `workflowKey` / `workflowVersion` 管理可啟動的 workflow，並把它映射到 Temporal workflow type、task queue、input schema、delivery policy、Hermes profile 與權限規則。

---

## 0. 本單元一句話

**Workflow Catalog 是 LineFlowIQ 裡的流程目錄。Action Definition 不直接綁 Temporal workflow type，只綁 workflowKey / workflowVersion；真正要啟動哪個 Temporal workflow、用哪個 task queue、輸入 schema、delivery policy、Hermes model profile，都由 Workflow Catalog 決定。**

```text
Rich Menu / Flex / Quick Reply / LIFF Action
  ↓
Command Action Definition
  workflowKey = monthly_report_generation
  workflowVersion = v1 或空值
  ↓
Workflow Catalog
  workflowKey + workflowVersion
  ↓
Temporal workflow type / taskQueue / inputSchema / deliveryPolicy / config
```

---

## 1. 為什麼需要 Workflow Catalog

如果 Action 直接寫 Temporal workflow type，會有問題：

```text
後台業主看不懂 technical workflow type
workflow 改版會影響已發布 action
不同 tenant 可能同 workflowKey 但 config 不同
無法控管 enabled / published / deprecated
無法集中管理 input schema / permission / delivery policy
無法在不改 Action 的情況下切換 workflow version
```

因此 Action Definition 只保存：

```json
{
  "actionType": "start_session",
  "sessionType": "workflow_start_session",
  "workflowKey": "monthly_report_generation",
  "workflowVersion": "v1"
}
```

由 Workflow Catalog 映射到 Temporal。

---

## 2. Workflow Template 的三層語意

### 2.1 業主看到

```text
工作流名稱：本月報表生成
用途：產生本月業務摘要、數據表與建議
結果呈現：在 LIFF 頁面顯示，避免 LINE 推播費
可使用角色：主管、老闆
```

### 2.2 LineFlowIQ Action 綁定

```json
{
  "workflowKey": "monthly_report_generation",
  "workflowVersion": "v1"
}
```

### 2.3 Workflow Catalog 內部映射

```json
{
  "workflowKey": "monthly_report_generation",
  "workflowVersion": "v1",
  "temporalWorkflowType": "MonthlyReportWorkflow",
  "taskQueue": "lineflowiq-report",
  "inputSchemaKey": "monthly_report_input_v1",
  "deliveryPolicy": {
    "deliveryMode": "reply_then_liff_result"
  }
}
```

---

## 3. Catalog 主要欄位

```text
workflow_templates
  id
  tenant_id
  workflow_key
  workflow_version
  display_name
  description
  category
  workflow_mode
  temporal_workflow_type
  task_queue
  input_schema_key
  output_schema_key
  default_timeout_seconds
  default_delivery_policy_json
  permission_policy_json
  hermes_policy_json
  pending_policy_json
  failure_policy_json
  config_json
  enabled
  publish_status
  published_at
  deprecated_at
  created_at
  updated_at
```

---

## 4. workflowKey / workflowVersion 原則

### 4.1 workflowKey

`workflowKey` 是業務穩定識別，不應隨版本改變。

範例：

```text
anti_counterfeit_scan
repair_report
inventory_shortage_report
monthly_report_generation
approval_purchase_request
line_group_knowledge_extraction
```

### 4.2 workflowVersion

`workflowVersion` 表示 template 版本。

原則：

```text
未指定 version：使用 active published version
workflow 啟動後：workflow_run 必須固定保存實際 version
舊 run 不受新版本影響
deprecated version 可繼續支援未完成 run
```

### 4.3 Version 狀態

```text
draft
published
active
deprecated
archived
```

---

## 5. Workflow Mode

建議 Catalog 支援兩種 workflow mode。

| Mode | 說明 | 適合 |
|---|---|---|
| `coded_workflow` | 每個 workflowKey 映射到明確 Go workflow function | 高語意、高可靠、複雜流程 |
| `configured_workflow` | 多個 workflowKey 映射到 Generic Workflow，由 config 控制 | 標準化表單、通知、簡單審批 |

### 5.1 coded_workflow 範例

```json
{
  "workflowMode": "coded_workflow",
  "workflowKey": "anti_counterfeit_scan",
  "temporalWorkflowType": "AntiCounterfeitScanWorkflow"
}
```

### 5.2 configured_workflow 範例

```json
{
  "workflowMode": "configured_workflow",
  "workflowKey": "simple_manager_approval",
  "temporalWorkflowType": "GenericApprovalWorkflow",
  "configJson": {
    "formTemplateKey": "purchase_request_form_v1",
    "approvalRole": "manager",
    "timeoutHours": 48
  }
}
```

---

## 6. Input / Output Schema

Workflow Template 必須定義 input schema，避免 Action / LIFF / Hermes 任意塞 payload。

### 6.1 inputSchemaKey

範例：

```json
{
  "inputSchemaKey": "monthly_report_input_v1",
  "required": ["period", "reportType"],
  "properties": {
    "period": {
      "type": "string",
      "enum": ["this_week", "this_month", "custom"]
    },
    "reportType": {
      "type": "string",
      "enum": ["sales_summary", "inventory_summary", "operation_summary"]
    }
  }
}
```

### 6.2 outputSchemaKey

用於 workflow result / LIFF result page / Agent query。

```json
{
  "outputSchemaKey": "monthly_report_result_v1",
  "properties": {
    "summaryMarkdown": { "type": "string" },
    "tables": { "type": "array" },
    "charts": { "type": "array" },
    "recommendations": { "type": "array" }
  }
}
```

---

## 7. Delivery Policy

Workflow Catalog 必須支援預設結果呈現策略。

```json
{
  "defaultDeliveryPolicy": {
    "deliveryMode": "reply_then_liff_result",
    "replyOnStart": true,
    "pushOnComplete": false,
    "resultSurface": "liff_workflow_result",
    "resultLinkMode": "workflow_run_token",
    "costPolicy": "avoid_push",
    "tokenPolicy": {
      "ttlMinutes": 10080,
      "bindToLineUser": true
    }
  }
}
```

### 7.1 Delivery Modes

| Mode | 說明 |
|---|---|
| `reply_only` | 簡單任務，直接用 Reply API 回覆 |
| `reply_then_liff_result` | 先回 Flex / LIFF link，結果在 LIFF 顯示 |
| `liff_result_only` | 使用者已在 LIFF，結果直接在頁面顯示 |
| `line_push_on_complete` | 完成後 Push LINE 給使用者 |

### 7.2 成本策略

```text
avoid_push
  預設避免 Push Message，結果在 LIFF 顯示

customer_pays
  客戶要求全程 LINE 通知，Push 成本由客戶承擔
```

---

## 8. Hermes Policy / Model Profile

有些 workflow 需要 Hermes 進行抽取、摘要、推理、生成。Catalog 不應寫死實際模型，而應指定 profile key。

```json
{
  "hermesPolicy": {
    "defaultAgentProfileKey": "report_agent",
    "defaultModelProfileKey": "advanced_reasoning",
    "systemPromptKey": "monthly_report_summary_v1",
    "toolsetProfileKey": "report_readonly_tools_v1",
    "outputSchemaKey": "monthly_report_result_v1"
  }
}
```

### 8.1 modelProfileKey 原則

Workflow 關心：

```text
我要做哪種 AI 任務
```

不直接關心：

```text
實際用哪個 LLM / provider / endpoint
```

建議 profile：

| 任務 | modelProfileKey |
|---|---|
| 欄位抽取 | `fast_extract` |
| 簡單分類 | `fast_classify` |
| 回覆修飾 | `standard_reply` |
| 報表摘要 | `standard_summary` |
| 多資料來源推理 | `advanced_reasoning` |
| 需要 MCP tools 的任務 | `agentic_tool_use` |

---

## 9. Pending Policy

Workflow Template 可以定義會用到哪些 pending template。

```json
{
  "pendingPolicy": {
    "templates": [
      {
        "key": "monthly_report_result_page_v1",
        "type": "workflow_result_page"
      }
    ],
    "defaultExpireMinutes": 10080
  }
}
```

審批流程範例：

```json
{
  "pendingPolicy": {
    "templates": [
      {
        "key": "purchase_approval_v1",
        "type": "approve_request",
        "assigneeRole": "manager",
        "timeoutHours": 48
      }
    ]
  }
}
```

---

## 10. Permission Policy

Workflow Template 必須保存 permission policy。

```json
{
  "permissionPolicy": {
    "visibleRoles": ["manager", "owner"],
    "executableRoles": ["manager", "owner"],
    "dataScopes": ["own_department", "all_company"],
    "requiresAudit": true
  }
}
```

注意：

```text
Rich Menu 隱藏不是權限。
Action Router / Workflow Gateway / Activity / Data Service 都必須檢查權限。
```

---

## 11. Failure Policy

Workflow Template 可定義失敗策略：

```json
{
  "failurePolicy": {
    "notifyUser": false,
    "notifyManager": true,
    "showInLiff": true,
    "retryUserMessage": "資料來源暫時無法存取，請稍後重試。",
    "maxBusinessRetries": 2
  }
}
```

用於：

```text
Hermes timeout
外部 API 失敗
資料查詢失敗
使用者未提交
審批逾期
workflow timeout
```

---

## 12. Task Queue Policy

不同 workflow 可指定不同 task queue。

```json
{
  "taskQueue": "lineflowiq-report"
}
```

建議分類：

| taskQueue | 適合 |
|---|---|
| `lineflowiq-default` | 一般流程 |
| `lineflowiq-report` | 報表生成、複雜查詢 |
| `lineflowiq-ai` | Hermes / AI 密集任務 |
| `lineflowiq-integration` | 外部 API / ERP / CRM |
| `lineflowiq-critical` | 高優先級審批 / 警示 |

---

## 13. Action Definition 與 Workflow Catalog 關係

Action Definition 只參照 workflowKey。

```json
{
  "actionKey": "richmenu_monthly_report",
  "actionType": "start_session",
  "label": "產生本月報表",
  "config": {
    "sessionType": "workflow_start_session",
    "workflowKey": "monthly_report_generation",
    "workflowVersion": "v1",
    "inputMode": "text_or_liff",
    "deliveryModeOverride": "reply_then_liff_result"
  },
  "permissionPolicy": {
    "roles": ["manager", "owner"]
  }
}
```

Workflow Gateway 啟動時才查 Catalog。

---

## 14. Template 發布與相容性

### 14.1 發布流程

```text
draft
  ↓
validate schema / config / permission / taskQueue
  ↓
published
  ↓
active
```

### 14.2 改版原則

```text
小改文案 / description：可同版本更新
修改 input schema：新版本
修改 output schema：新版本
修改 Temporal workflow type：新版本
修改 permission：視風險，可新版本或 immediate policy update
修改 delivery policy：可新版本，或允許 override
```

### 14.3 已啟動 run 不受影響

workflow_run 必須保存啟動當下的：

```text
workflow_key
workflow_version
temporal_workflow_type
task_queue
input_json
delivery_policy_json
config_snapshot_json
```

避免 template 後續變更影響已啟動流程。

---

## 15. Workflow Runs 與 Template 關係

```text
workflow_templates
  ↓ 1:N
workflow_runs
```

workflow_runs 建議保存 template snapshot：

```text
workflow_run
  workflow_key
  workflow_version
  template_id
  template_snapshot_json
  delivery_policy_json
  input_json
  result_json
```

這樣後台回溯時可以知道當時到底用哪個版本與設定。

---

## 16. 建議後台 UI 呈現

業主不應看到 Temporal workflow type。

業主看到：

```text
工作流名稱
用途說明
可使用角色
啟動方式
資料填寫方式
結果呈現方式
是否需要主管審批
是否完成後推送 LINE
```

技術管理員才看到：

```text
workflowKey
workflowVersion
temporalWorkflowType
taskQueue
inputSchemaKey
outputSchemaKey
configJson
```

---

## 17. 本單元最終結論

1. Workflow Catalog 是 LineFlowIQ 的流程目錄，不是 Temporal 的 UI。
2. Action Definition 只保存 workflowKey / workflowVersion，不保存 Temporal workflow type。
3. Workflow Gateway 透過 Catalog 映射到 Temporal workflow type / taskQueue / input schema。
4. workflow 啟動後必須固定 workflowVersion 與 config snapshot。
5. Workflow Template 必須支援 input schema、output schema、permission policy、delivery policy、failure policy。
6. 複雜 Hermes 任務不應在 workflow 內寫死模型，而應透過 modelProfileKey / agentProfileKey / promptKey 管理。
7. 長任務應支援 `reply_then_liff_result` 與 workflow result token。
8. 客戶若要求完成後回 LINE，可切換 `line_push_on_complete`，並承擔 Push Message 成本。
9. Template 改版不能影響已啟動 workflow run。
10. 業主看工作流用途與設定，技術管理員才看 key / version / task queue / schema。
