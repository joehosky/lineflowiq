# 8. Agent Tool / Skill / Provider / Fallback
## LineFlowIQ Architecture Unit 08

> 本文件是 LineFlowIQ 架構第 8 單元：**Agent Tool / Skill / Provider / Fallback**。  
> 它承接第 7 單元 Hermes Agent 接入方式，定義 Hermes 使用工具、技能、模型供應商與 fallback 時，LineFlowIQ 應如何維持權限、安全、審計與可落地性。
>
> 本文件特別注意：**不可假設第三方系統或 Hermes 原生支援尚未查證的功能。**  
> 若某功能尚未確認，需標示為「待驗證方案」或「架構假設」。

---

## 0. 本單元一句話

**Tool 是可被呼叫的受控能力；Skill 是 Hermes 完成某類任務的方法、流程與輸出規則。Hermes 不直接使用 LineFlowIQ 的 Go function、Data Service 或 Temporal Activity；若要讓 Hermes 使用 LineFlowIQ 能力，應透過 Hermes 支援的工具機制，優先考慮 MCP Server / HTTP MCP endpoint。Provider / Model / Fallback 主要交給 Hermes 原生機制，LineFlowIQ 只做 profile / task 對應與任務結果回寫。**

---

## 1. 已確認的核心邊界

### 1.1 Hermes Tool 不等於 LineFlowIQ Go Function

LineFlowIQ 是 Go 系統，Hermes Agent 有自己的工具規範與 runtime。

因此不可設計成：

```text
Hermes 直接 import LineFlowIQ Go function
Hermes 直接呼叫 LineFlowIQ Data Service 內部 method
Hermes 直接呼叫 Temporal Activity
Hermes 直接連 LineFlowIQ Postgres 任意 SQL
```

正確方式應是：

```text
Hermes Agent
  ↓ Hermes 支援的 tool protocol，例如 MCP / HTTP MCP / native tool adapter
LineFlowIQ Tool Gateway / MCP Server
  ↓
LineFlowIQ Go Service / DB / Workflow Gateway / External API
```

---

### 1.2 Hermes Skill 不等於工具實作

Hermes Skill 應視為任務策略與知識文件。

Skill 可以定義：

```text
這類任務要怎麼拆解
要先查哪些資料
可以使用哪些工具
缺資料時是否追問
結果要整理成什麼格式
哪些資料不能編造
哪些結果要標註來源
```

Skill 不應被當成：

```text
資料庫 function
Temporal Activity
Go service
業務狀態改變者
```

---

## 2. Tool 與 Skill 的正式分工

### 2.1 Tool：可執行能力

Tool 代表可以被呼叫的一個能力，例如：

```text
search_product_documents
query_product_price
call_competitor_price_api
search_business_events
search_line_group_timeline
query_inventory_status
get_customer_profile_readonly
```

Tool 的實作位置可能是：

```text
Hermes native tools
外部 MCP Server
LineFlowIQ MCP Server
第三方 API
企業 ERP / CRM / Google Sheet
LineFlowIQ Go Service
```

但對 Hermes 來說，真正可見的是：

```text
Hermes native tool
MCP tool descriptor
HTTP tool endpoint
Hermes 支援的 plugin / tool adapter
```

而不是 LineFlowIQ 內部 function。

---

### 2.2 Skill：任務策略

Skill 是 Hermes 如何完成任務的方法。

例如：

```text
competitor_price_analysis_skill
product_pitch_deck_skill
marketing_report_skill
inventory_shortage_extract_skill
line_group_summary_skill
customer_followup_summary_skill
```

以 `competitor_price_analysis_skill` 為例：

```text
目的：
  比較指定產品與競品的價格、優勢、缺口與銷售建議

可能用到的 tools：
  query_internal_product_price
  call_competitor_price_api
  search_product_documents
  search_sales_argument_library

輸出：
  價格比較表
  產品優劣勢
  銷售建議
  資料來源
  不確定性警告
```

---

## 3. 最可行的工具接入方式：MCP / HTTP MCP

目前應優先考慮：

```text
LineFlowIQ Go 實作 MCP Server
Hermes 透過 MCP 呼叫 LineFlowIQ tools
```

建議架構：

```text
Hermes Agent
  ↓ MCP tool call
LineFlowIQ MCP Server（Go）
  ↓
LineFlowIQ Tool Gateway
  ↓
ProductService / InventoryService / BusinessEventService / DocumentSearchService / External API
```

範例：

```text
Hermes Agent
  ↓ MCP tool: query_product_price
LineFlowIQ MCP Server
  ↓
Tool Gateway 權限檢查
  ↓
ProductService / PriceRepository
  ↓
回傳 schema result
  ↓
Hermes 整理分析
```

---

## 4. LineFlowIQ Tool Registry

LineFlowIQ 應該維護自己的工具目錄。

這不是 Hermes 原生工具表，而是 LineFlowIQ 的安全與治理表。

```text
tool_registry
  id
  tenant_id
  tool_key
  display_name
  description
  tool_type
  risk_level
  exposure_mode
  mcp_server_key
  mcp_tool_name
  permission_required
  input_schema_key
  output_schema_key
  enabled
  created_at
  updated_at
```

### tool_type

```text
readonly_query
draft_generator
external_api
workflow_request
state_changing
admin_only
```

### exposure_mode

```text
hermes_mcp
lineflowiq_internal_only
workflow_only
admin_only
disabled
```

---

## 5. Tool 安全分級：LineFlowIQ 的分類，不是假設 Hermes 原生支援

工具分級是 LineFlowIQ 內部安全設計，不代表 Hermes 原生有這套分級。

### 5.1 Level 1：Read-only Tool

只讀資料，不改狀態。

例如：

```text
search_product_documents
query_product_price
search_business_events
search_line_group_timeline
search_document_knowledge
query_inventory_status
get_customer_profile_readonly
call_competitor_price_api
```

可在權限與 scope 限制下，透過 MCP 暴露給 Hermes。

適合：

```text
價格分析
產品簡報
行銷報告
文件摘要
LINE 群重點整理
客戶狀態摘要
```

---

### 5.2 Level 2：Draft / Proposal Tool

可以產生草稿，但不能直接正式寫入。

例如：

```text
create_complaint_draft
create_repair_ticket_draft
create_purchase_request_draft
create_report_draft
create_product_deck_draft
prepare_inventory_adjustment_draft
```

Hermes 可以：

```text
抽取欄位
整理內容
產生草稿
產生建議
產生報表 / 簡報初稿
```

正式送出仍需：

```text
LineFlowIQ 顯示確認卡 / LIFF 預覽
使用者確認
LineFlowIQ / Temporal 執行正式流程
```

---

### 5.3 Level 3：Write / State-changing Tool

會改變企業狀態，不應直接暴露給 Hermes。

例如：

```text
正式建立客訴單
正式建立維修單
修改庫存
核准採購
建立訂單
刪除資料
寫入 Business Event final truth
取消 workflow
直接 Signal workflow
直接改客戶資料
```

這類只能由：

```text
LineFlowIQ Action / LIFF / 後台
  ↓
Workflow Gateway
  ↓
Temporal Workflow
  ↓
Activity / Service
```

Hermes 最多只能提出建議或產生草稿。

---

## 6. Hermes 直接連第三方 API vs 透過 LineFlowIQ Tool Gateway

### 6.1 Hermes 直接連第三方 API / MCP

如果是：

```text
Hermes
  ↓
第三方 API / 外部 MCP
```

LineFlowIQ 很難做細緻權限控制。

LineFlowIQ 最多能控制：

```text
這個 Hermes profile 是否設定該工具
這個 Hermes profile 是否有該 API key
這個 MCP config 是否 include / exclude 某些工具
```

這是粗粒度工具可見性控制，不等於細緻資料權限控制。

---

### 6.2 Hermes 透過 LineFlowIQ MCP Server / Tool Gateway

如果是：

```text
Hermes
  ↓ MCP
LineFlowIQ MCP Server / Tool Gateway
  ↓
第三方 API / 公司資料庫 / 文件知識庫
```

LineFlowIQ 就能在每次 tool call 檢查：

```text
tenantId
userId
role
permissionProfile
sourceScope
allowed tool
allowed document collection
allowed product line
rate limit
audit log
```

因此建議：

> **凡是需要 tenant / user / role / scope / audit 控制的工具，都應讓 Hermes 透過 LineFlowIQ MCP Server / Tool Gateway 呼叫，而不是讓 Hermes 直接連第三方 API。**

---

## 7. MCP Tool Context 傳遞

這部分是待驗證與設計重點。

Hermes 呼叫 MCP tool 時，LineFlowIQ MCP Server 需要知道：

```text
tenantId
userId
role
permissionProfile
agentTaskId
sourceScope
```

可行方案需由 Codex / Claude Code 驗證 Hermes / MCP 實際支援。

### 7.1 方案 A：透過 MCP auth headers / HTTP headers

適合 remote HTTP MCP。

```text
Hermes MCP client
  ↓ headers
LineFlowIQ MCP Server
```

待驗證：

```text
Hermes MCP config 是否支援每個 request 帶動態 headers
是否只能設定固定 headers
```

### 7.2 方案 B：透過 tool input schema 帶 context token

Hermes tool call 時，input 裡帶一個短期 token。

```json
{
  "contextToken": "actx_xxxxx",
  "productId": "p001"
}
```

LineFlowIQ MCP Server 用 token 換取：

```text
tenant / user / permission / sourceScope
```

待驗證：

```text
Hermes 是否能穩定把 contextToken 放入每次 tool call
Skill / prompt 是否可可靠約束
```

### 7.3 方案 C：為不同 Hermes profile 配不同 MCP server endpoint

例如：

```text
company_001_sales_agent → /mcp/company_001/sales
company_001_marketing_agent → /mcp/company_001/marketing
```

優點：

```text
部署簡單
工具可見性清楚
```

缺點：

```text
user-level 權限較粗
profile 數量可能增加
```

---

## 8. Skill 分層與演進

Skill 可分層：

```text
Company Skill
Department Skill
Personal Skill
```

但第一版不做複雜的後台 promotion workflow。

### 8.1 Company Skill

由 LineFlowIQ 服務方 / 技術管理者維護。

例如：

```text
product_pitch_deck_skill
competitor_price_analysis_skill
company_report_skill
customer_support_summary_skill
```

### 8.2 Department Skill

由 LineFlowIQ 服務方 / 技術管理者依部門需求整理。

例如：

```text
marketing_campaign_report_skill
sales_followup_summary_skill
repair_case_analysis_skill
store_inventory_analysis_skill
```

### 8.3 Personal Skill

個人使用者自己的工作偏好、格式、模板、常用分析方式。

例如：

```text
my_weekly_report_style
my_product_analysis_template
my_customer_followup_format
```

### 8.4 演進方式

不做自動 promotion workflow。

實際做法：

```text
員工使用個人 skill
覺得好用或主管提出需求
LineFlowIQ 服務方 / 技術管理者人工整理
升級成 Department Skill 或 Company Skill
```

原則：

```text
Personal Skill 可以改變做事方式
Personal Skill 不能擴大資料權限
Personal Skill 不能讓使用者取得原本沒有的 tools
```

---

## 9. Provider / Model / Fallback

Provider / Model / Fallback 主要交給 Hermes 原生機制處理。

LineFlowIQ 不重做完整 model router。

LineFlowIQ 可保存：

```text
Hermes profile key
Hermes endpoint
task type
agent mode
使用的 skill 類型
任務成本估算
usage log
```

不建議 LineFlowIQ 第一版負責：

```text
自己決定每次 request 要用哪個 LLM
自己實作多 provider fallback
自己管理 Hermes 內部 credential pool
自己覆蓋 Hermes 原生 fallback
```

但可在 LineFlowIQ 後台設定：

```text
某公司使用哪個 Hermes profile
某部門使用哪個 Hermes profile
某任務類型對應哪個 Hermes profile
```

待驗證：

```text
Hermes 是否支援 per-request 指定 model / provider / fallback profile
Hermes API 是否可回傳實際使用的 provider / model / fallback path
Hermes usage log 是否可外部取得
```

---

## 10. Agent Task Result 必須回寫 LineFlowIQ

Hermes 任務結果不能只存在 Hermes 裡。

LineFlowIQ 應保存：

```text
agent_tasks
agent_task_results
agent_task_artifacts
agent_task_tool_calls
```

### 10.1 agent_tasks

```text
id
tenant_id
user_id
command_session_id
workflow_run_id
task_type
task_mode
hermes_profile
skill_key
status
input_summary
source_scope_json
created_at
completed_at
failed_at
```

### 10.2 agent_task_results

```text
id
tenant_id
agent_task_id
result_type
summary_text
result_json
result_markdown
result_html
source_refs_json
warnings_json
created_at
```

### 10.3 agent_task_artifacts

例如：

```text
簡報
報表
提案書
產品說明
行銷分析
客服話術
教育訓練教材
```

欄位：

```text
id
tenant_id
agent_task_id
artifact_type
title
status
file_ref
preview_html
artifact_json
created_at
```

### 10.4 agent_task_tool_calls

```text
id
tenant_id
agent_task_id
tool_name
tool_source
status
input_summary
output_summary
duration_ms
error_code
created_at
```

---

## 11. Agent Task Result 不等於 Business Event

Hermes 產出的結果預設是：

```text
Agent Task Result
Draft
Artifact
Suggestion
Report Draft
```

不是正式：

```text
Business Event
Entity
Timeline
Knowledge
```

若要成為正式資料，必須由 LineFlowIQ 後續執行：

```text
驗證
確認
審核
投影
資料清洗
schema mapping
```

---

## 12. Audit 與 Usage

LineFlowIQ 應至少記錄：

```text
誰觸發任務
任務類型
Hermes profile
使用的 skill
使用過的 tools summary
資料來源 summary
輸出 artifact
是否產生外部 API call
是否產生可下載文件
任務成功 / 失敗
成本 / token usage（若 Hermes 可回傳）
```

若 Hermes 無法提供細部 tool trace，LineFlowIQ 至少要記錄：

```text
LineFlowIQ MCP Server 被呼叫過哪些 tools
外部 API adapter 被呼叫過哪些 API
agent_task 的輸入摘要與結果摘要
```

---

## 13. 與第 7 單元的關係

第 7 單元定義 Hermes 如何接入 LineFlowIQ：

```text
Workflow-invoked AI
Agent Task AI
Hermes Gateway
SOUL / USER / MEMORY / Skill 綁定方案
```

第 8 單元則定義：

```text
Hermes 如何使用工具
Skill 與 Tool 如何分工
Provider / Model / Fallback 誰負責
工具權限如何控管
Hermes 結果如何回寫 LineFlowIQ
```

---

## 14. 本單元最終結論

1. Hermes Tool 不等於 LineFlowIQ Go function。
2. Hermes 不能直接使用 LineFlowIQ Data Service / Temporal Activity。
3. 若要讓 Hermes 使用 LineFlowIQ 能力，優先透過 MCP Server / HTTP MCP endpoint。
4. Tool 是可執行能力；Skill 是 Hermes 使用工具完成任務的方法與規則。
5. LineFlowIQ 應維護 Tool Registry，並定義風險等級、權限與 exposure mode。
6. Tool 安全分級是 LineFlowIQ 的安全分類，不是假設 Hermes 原生支援。
7. 需要細緻 tenant / user / role / scope / audit 控制的工具，必須經過 LineFlowIQ MCP Server / Tool Gateway。
8. 若 Hermes 直接連第三方 API，LineFlowIQ 只能做粗粒度工具配置，無法保證細緻權限。
9. Skill 可分為 Company / Department / Personal，但升級由 LineFlowIQ 服務方人工維護，不做第一版後台 promotion workflow。
10. Provider / Model / Fallback 主要交給 Hermes 原生機制，LineFlowIQ 不重做 model router。
11. Hermes 任務結果必須回寫 LineFlowIQ，成為 Agent Task Result / Artifact / Draft。
12. Hermes 結果不直接等於 Business Event，需由 LineFlowIQ 驗證、確認、審核或投影後才可進入正式資料層。
13. 所有涉及 Hermes 未確認支援的功能，例如 per-request toolset、dynamic profile、dynamic skill loading、per-request model fallback，都應標示為待驗證方案。
