# 12. 權限、審核、Audit
## LineFlowIQ Architecture Unit 12

> 本文件是 LineFlowIQ 架構第 12 單元：**權限、審核、Audit**。  
> 本單元不包含 Promotion Workflow，不包含 C→B Promotion，不包含讓廠商或後台使用者自行修改 / 發布 workflow。Workflow 更新牽涉程式碼、Activity、資料模型與實作邏輯，應由系統開發者維護。
>
> 第 12 單元只處理：**Permission / Scope、人工確認 / 主管審核 / Human-in-the-Loop、Audit Log、Query Session / Retrieval Scope / Tool Gateway 權限驗證、敏感資料查看與遮罩、Agent Tool 呼叫紀錄。**

---

## 0. 本單元一句話

**LineFlowIQ 的權限與審核層負責決定誰可以看什麼、查什麼、執行什麼，以及哪些 AI 抽取結果、業務操作或敏感資料查看需要人工確認或主管審核；Audit 則記錄系統上誰做了什麼。**

核心邊界：

```text
Business Event = 業務上發生了什麼
Workflow Run Event = 流程內部跑到哪裡
Audit Log = 系統上誰做了什麼
Approval / HITL = 人工確認或主管審核
Permission / Scope = 誰可以看什麼、查什麼、執行什麼
```

---

## 1. 本單元不處理 Promotion Workflow

第 12 不處理：

```text
Promotion Workflow
C→B Promotion
Workflow Template Promotion
廠商或客戶自行更新 workflow
AI 自動修改 workflow
AI 自動發布 workflow
後台自行改 Activity / Gateway / Data Model
```

原因：

```text
Workflow 更新牽涉程式碼與系統實作。
Temporal Workflow / Activity / Gateway / Schema / Tool 權限都需要開發者維護。
廠商或一般使用者不應在後台自行 promotion / publish workflow。
```

本單元只處理：

```text
使用者權限
資料可見範圍
查詢 scope
業務操作審核
人工確認
敏感資料控管
Audit Log
```

---

## 2. 權限的五層模型

LineFlowIQ 權限不應只靠 Rich Menu 或前端按鈕。

建議分五層：

```text
1. UI Surface Permission
2. Command / Workflow Permission
3. Data Scope Permission
4. Tool / Retrieval Permission
5. Field-level / Sensitive Permission
```

### 2.1 UI Surface Permission

控制：

```text
誰看得到哪些 Rich Menu
誰可以開哪些 LIFF 頁
誰可以看到哪些後台選單
誰可以看到哪些快捷入口
```

注意：

```text
UI 權限只是第一層 UX 分流，不是安全邊界。
```

---

### 2.2 Command / Workflow Permission

控制：

```text
誰可以啟動哪些 Command
誰可以啟動哪些 Workflow
誰可以提交哪種表單
誰可以取消流程
誰可以進行審核
誰可以做 Entity Update
```

例如：

```text
一般店員可回報缺貨
主管可核准補貨
客服可建立客訴草稿
管理者可建立正式客訴事件
```

---

### 2.3 Data Scope Permission

控制：

```text
可見 Entity
可見 Business Event type
可見 LINE 群 kb_id
可見 Document Knowledge Space
可見 Workflow Run
可見部門 / 區域 / 門市資料
```

這層是第 13 報表與 Agent Query 的基礎。

---

### 2.4 Tool / Retrieval Permission

控制 Hermes 能呼叫哪些 LineFlowIQ Tool。

例如：

```text
search_document_knowledge
search_line_group_memory
get_line_group_timeline
search_business_events
get_entity_business_events
```

Hermes 可以選 tool，但不能擴大 tool scope。  
Tool Gateway 必須 server-side 驗證權限。

---

### 2.5 Field-level / Sensitive Permission

控制：

```text
event_data_json 中哪些欄位可看
entity_data_json 中哪些欄位可看
C Layer sensitive chunk 是否可看
Document Knowledge source 是否可展開全文
查詢結果是否遮罩
是否允許匯出
```

---

## 3. Permission / Scope 的主要對象

建議統一管理以下 scope：

```text
entry_surface
role
department
user
line_group_kb_id
document_knowledge_space_id
entity_type
entity_id
business_event_type
workflow_key
agent_tool
sensitive_level
```

在單一企業部署中，不需要 `tenant_id`。  
若需要 namespace，可使用 `workspace_id = main`，但核心權限以公司內部角色、部門、來源範圍與工具範圍為主。

---

## 4. 角色與權限設定

常見角色：

```text
system_admin
business_owner
department_manager
staff
customer_service
sales
viewer
auditor
```

範例：

```text
customer_service
  可查 FAQ / 產品手冊
  可建立客訴草稿
  不可查所有 LINE 群
  不可看高敏感個資

department_manager
  可查所屬部門 LINE 群
  可看部門 Business Events
  可核准指定 workflow
  可查看部門報表

business_owner
  可查更廣範圍資料
  可看管理報表
  可看 audit summary
```

---

## 5. Query Session / Retrieval Scope

所有 Agent Query 都應先建立 Query Session 與 Retrieval Scope。

```text
使用者提問
  ↓
LineFlowIQ 根據 user / role / UI / selected source 建立 scope
  ↓
LineFlowIQ 呼叫 Hermes，附 allowed tools 與 allowed scope
  ↓
Hermes 在 allowed tools 內選工具
  ↓
Tool Gateway server-side 驗證 scope
  ↓
查資料
```

### 5.1 query_sessions

```text
id
user_id
entry_surface
query_text
query_mode
status
created_at
completed_at
```

### 5.2 query_retrieval_scopes

```text
id
query_session_id
allowed_sources_json
allowed_tools_json
time_range_json
max_results
scope_token_hash
expires_at
created_at
```

---

## 6. Tool Gateway 權限驗證

Tool Gateway 每次被 Hermes 呼叫時都要檢查：

```text
scope token 是否有效
tool_name 是否在 allowed_tools
source_type 是否允許
kb_id 是否允許
document_knowledge_space_id 是否允許
entity_type / event_type 是否允許
time_range 是否超界
max_results 是否超界
是否涉及 sensitive data
是否需要 approval
```

重點：

```text
Prompt 裡告訴 Hermes 不能查，不是安全邊界。
Server-side Tool Gateway 驗證才是安全邊界。
```

---

## 7. 人工確認 / 主管審核 / Human-in-the-Loop

Human-in-the-Loop，簡稱 HITL，意思是：

```text
AI 或系統先整理、判斷、產生草稿
  ↓
但正式寫入資料、核准、送出、建立事件、修改 Entity 前
  ↓
需要人確認或主管審核
```

在 LineFlowIQ 中，它可以是：

```text
員工確認
主管核准
管理者覆核
高敏感資料查看確認
草稿送出前確認
Entity Update 前確認
Business Event 寫入前確認
```

---

## 8. 需要審核的場景

建議需要人工確認或主管審核的場景：

```text
Hermes 抽取 structured result 後要寫正式 Business Event
AI 產生草稿要送出
Entity Update Operation
敏感資料大量查詢
高敏感文件查看
工作流關鍵節點核准
對外通知或寄信
狀態改變或資料刪除
```

不一定需要審核的場景：

```text
純查詢 FAQ
查看自己有權限的報表
查詢低敏感文件摘要
單純查看自己負責的 Entity Detail
```

---

## 9. Approval Request 資料模型

建議資料表：

```text
approval_requests
approval_steps
approval_actions
```

### 9.1 approval_requests

```text
id
request_type
target_type
target_id
workflow_run_id
command_session_id
requested_by_user_id
current_approver_user_id
status
priority
summary
payload_json
created_at
updated_at
completed_at
```

`request_type`：

```text
business_event_confirm
entity_update_confirm
sensitive_access_review
workflow_step_approval
agent_draft_publish
external_action_confirm
```

`status`：

```text
pending
approved
rejected
cancelled
expired
```

---

### 9.2 approval_steps

```text
id
approval_request_id
step_order
approver_user_id
approver_role
status
due_at
created_at
completed_at
```

---

### 9.3 approval_actions

```text
id
approval_request_id
approval_step_id
actor_user_id
action
comment
payload_json
created_at
```

`action`：

```text
approve
reject
request_changes
cancel
expire
```

---

## 10. 審核流程範例

### 10.1 缺貨回報

```text
員工語音回報缺貨
  ↓
Hermes 抽取品項、門市、數量、急迫度
  ↓
LineFlowIQ 顯示確認頁
  ↓
員工確認
  ↓
必要時主管核准
  ↓
Workflow 繼續
  ↓
寫 Business Event
```

### 10.2 Entity Update

```text
客服想更新客戶電話
  ↓
系統檢查 Entity Schema 與權限
  ↓
若屬敏感欄位或重要主資料
  ↓
建立 approval_request
  ↓
主管核准
  ↓
執行 Entity Update Operation
  ↓
寫 Audit Log
```

---

## 11. Audit Log 的定位

Audit Log 是：

```text
系統上誰做了什麼操作
```

它不是 Business Event，也不是 Workflow Run Event。

三者差異：

| 類型 | 記錄什麼 | 用途 |
|---|---|---|
| Business Event | 業務上發生的一件事 | Entity 歷史、報表、業務分析 |
| Workflow Run Event | 流程內部執行到哪裡 | Debug、流程追蹤、營運監控 |
| Audit Log | 誰做了什麼系統操作 | 稽核、安全、責任追蹤 |

---

## 12. Audit Log 要記錄哪些事

建議記錄：

```text
登入 / 登出
查詢資料
查看敏感資料
匯出資料
建立 / 修改 / 刪除 Entity
建立 Business Event
核准 / 駁回 approval request
啟動 / 取消 workflow
Hermes tool call
Tool Gateway retrieval
LightRagFlow retrieval
Embedding Proxy request
文件上傳 / 刪除
權限拒絕事件
```

---

## 13. audit_logs 資料模型

```text
audit_logs
  id
  actor_user_id
  action_type
  target_type
  target_id
  source_type
  source_id
  entry_surface
  ip_address
  user_agent
  status
  risk_level
  payload_json
  created_at
```

`action_type`：

```text
login
query
view_sensitive
export
create_entity
update_entity
create_business_event
approve
reject
start_workflow
cancel_workflow
tool_call
retrieval
upload_document
delete_document
permission_denied
```

---

## 14. 敏感資料遮罩

敏感資料來源：

```text
Entity Schema field is_sensitive
Event Schema field is_sensitive
C Layer chunk.sensitive
Document Knowledge source sensitivity
Approval / Audit risk level
```

查詢端處理：

```text
無主詞查詢 → 要求 уточ明
有主詞且有權限 → 摘要或遮罩
高敏感資料 → review_required
大量查詢 / 匯出 → 禁止或需主管審核
```

---

## 15. 權限拒絕與安全事件

當使用者或 Hermes tool call 嘗試越權：

```text
查未授權 LINE 群
查未授權 Document Knowledge Space
查未授權 Business Event type
要求匯出高敏感資料
要求查所有名片 / 個資
超出 max_results
超出 time_range
```

系統應：

```text
拒絕查詢
回覆權限不足或需要 уточ明
寫 audit_logs
必要時寫 security event
```

建議資料表：

```text
security_events
  id
  actor_user_id
  event_type
  severity
  source_type
  source_id
  details_json
  created_at
```

---

## 16. 與第 9 / 10 / 11 / 13 的關係

### 第 9

正式 Entity / Business Event 的可見性由第 12 決定。

### 第 10

LINE 群 C Layer 的 kb_id scope、sensitive chunk 遮罩、timeline query 權限由第 12 決定。

### 第 11

Document Knowledge Space 的查詢權限、LightRagFlow retrieval 權限、embedding proxy audit 由第 12 決定。

### 第 13

報表、Agent Query、圖表分析都必須套第 12 的 Permission / Scope / Audit。

---

## 17. 本單元最終結論

1. 第 12 不包含 Promotion Workflow。
2. Workflow 更新由系統開發者維護，不開放廠商或後台使用者自行 promotion / publish。
3. 權限分為 UI、Command / Workflow、Data Scope、Tool / Retrieval、Field-level / Sensitive 五層。
4. Rich Menu / LIFF 只是 UX 分流，不是安全邊界。
5. Tool Gateway 的 server-side 權限檢查才是 Agent 查詢安全邊界。
6. 所有 Agent Query 都應建立 Query Session 與 Retrieval Scope。
7. Hermes 可在 allowed tools 內選工具，但不能擴大 scope。
8. 人工確認 / 主管審核 / HITL 用於正式寫入、敏感操作與關鍵節點。
9. Audit Log 記錄系統上誰做了什麼。
10. Business Event、Workflow Run Event、Audit Log 必須分開。
11. 敏感資料需支援遮罩、漸進揭露、review_required 與禁止 bulk export。
12. 第 13 的報表與圖表必須套用第 12 的權限與 audit 規則。
