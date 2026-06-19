# 9. Business Event / Entity / Schema 資料模型
## LineFlowIQ Architecture Unit 09 · Single-company Deployment Version

> 本文件是 LineFlowIQ 架構第 9 單元：**Business Event / Entity / Schema 資料模型**。  
> 本版已依目前產品定位修正為 **單一企業一套系統 / 一套部署 / 一個公司資料空間**，不再以多租戶 SaaS 為前提，因此核心資料表不再使用 `tenant_id` 作為必要欄位。
>
> 本文件重點是釐清：**Entity、Entity Type、Entity Schema、Business Event、Event Schema、Workflow Run Event、Entity Update Operation 的角色與邊界。**

---

## 0. 本單元一句話

**Entity 是企業中的對象本身；Business Event 是某個 Entity 在某個時間、某個工作流或業務操作中發生的一件業務事件；Schema 是讓 Entity 與 Event 的 JSON 資料可驗證、可顯示、可查詢、可報表的規則層。**

LineFlowIQ 定義這些資料模型的目的不是做 LINE 群 KG，也不是把 workflow log 包裝成 timeline，而是：

```text
把自然語言、LINE / LIFF 輸入、語音回報、Hermes 抽取結果與 Workflow 執行結果
  ↓
轉成正規化但可彈性擴充的 JSON 資料格式
  ↓
讓主管、老闆、員工、Agent、報表與後台查詢都能穩定使用
```

---

## 1. 單一企業部署與 namespace 原則

目前 LineFlowIQ 定位為：

```text
單一企業一套系統
一套部署
一個公司資料空間
不是多租戶 SaaS
```

因此核心 production DB 不再把 `tenant_id` 當必要欄位。

建議原則：

```text
核心業務表：
  不放 tenant_id

C Layer / 匯出匯入 artifact：
  可選 workspace_id，預設 main

LINE 群 C Layer 隔離：
  以 kb_id / line_group_id 為主
```

`workspace_id` 的用途不是多租戶，而是輕量 namespace：

```text
測試資料 / 正式資料區分
匯入 / 匯出檔案 namespace
日後同公司若需要多資料空間，可保留彈性
```

---

## 2. 本單元處理與不處理的範圍

### 2.1 本單元處理

```text
Entity
Entity Type
Entity Schema
Entity Attribute / Entity Data JSON
Business Event
Event Schema
Business Event Entity Link
Workflow Run Event
Entity Update Operation
Audit Log
Report-ready Metadata
JSON 欄位查詢與索引策略
```

### 2.2 本單元不處理

以下內容屬於第 10 單元：

```text
LINE 群訊息 Timeline
LINE 群 Knowledge Graph
LINE 群訊息主題抽取
社交對話記憶
群組 conversation KG
topic thread / topic evolution
```

工作流本身雖然有時間順序，但那叫：

```text
workflow_run_events
workflow_activity_log
audit_log
```

不是 LINE 群 Timeline，也不是 Knowledge Graph。

---

## 3. 核心概念總覽

| 概念 | 定義 | 主要用途 |
|---|---|---|
| Entity | 企業中的可識別對象本身 | 後台列表、Detail Page、事件關聯 |
| Entity Type | Entity 的類型 | 決定這個 Entity 用哪個 schema |
| Entity Schema | 這類 Entity 有哪些資料欄位 | 驗證、顯示、查詢、報表 |
| Entity Data JSON | Entity 本身的彈性資料 | 存聯絡人、地址、電話、產業等 |
| Business Event | 某個 Entity 發生的一件業務事件 | Entity 歷史、報表、主管查詢 |
| Event Schema | 這種事件會記錄哪些 JSON 欄位 | 驗證、顯示、查詢、報表 |
| Business Event Entity Link | Event 跟 Entity 的多對多關係 | 一個事件可關聯客戶、業務、產品、票單 |
| Workflow Run Event | Workflow 內部執行歷程 | Debug、audit、流程追蹤 |
| Entity Update Operation | 明確更新 Entity 主資料的操作 | 改電話、地址、聯絡人、狀態 |
| Audit Log | 操作紀錄 | 誰在何時做了什麼、是否成功 |

---

## 4. Entity / Entity Type / Entity Schema

### 4.1 Entity 是什麼

Entity 是企業世界裡可被識別、可被引用、可被查詢的對象。

例如：

```text
台積電
王小明
高雄店
iPhone 16
維修單 R-001
報價單 Q-001
南區倉庫
供應商 A
```

Entity 是後續 Business Event、報表、搜尋與 Agent 查詢的主要對象。

---

### 4.2 Entity Type 是什麼

Entity Type 定義這個 Entity 是哪一類。

常見類型：

```text
company
customer
contact_person
employee
product
store
supplier
equipment
ticket
quote
order
project
department
location
```

不同 Entity Type 會有不同 Schema。

---

### 4.3 Entity Schema 是什麼

Entity Schema 定義某一類 Entity 應有哪些欄位、欄位型別、是否必填、是否可查詢、是否可顯示在後台列表或 Detail Page。

以 `company` 為例：

```json
{
  "entity_type": "company",
  "schema_key": "company_schema_v1",
  "fields": [
    {
      "field_key": "company_name",
      "display_name": "公司名稱",
      "field_type": "text",
      "required": true,
      "is_searchable": true,
      "show_in_list": true
    },
    {
      "field_key": "contact_person",
      "display_name": "聯絡窗口",
      "field_type": "text",
      "required": false,
      "is_searchable": true,
      "show_in_detail": true
    },
    {
      "field_key": "phone",
      "display_name": "電話",
      "field_type": "phone",
      "required": false,
      "is_searchable": true,
      "show_in_detail": true
    },
    {
      "field_key": "address",
      "display_name": "地址",
      "field_type": "text",
      "required": false,
      "show_in_detail": true
    }
  ]
}
```

---

### 4.4 Entity 實例範例

```json
{
  "id": "ent_company_tsmc",
  "entity_type": "company",
  "entity_name": "台積電",
  "entity_schema_key": "company_schema_v1",
  "entity_data_json": {
    "company_name": "台積電",
    "contact_person": "王先生",
    "phone": "02-xxxx-xxxx",
    "address": "新竹市...",
    "industry": "semiconductor",
    "owner_sales_user_id": "user_001"
  }
}
```

---

## 5. Business Event 的正確定位

Business Event 是：

> **描述某個 Entity 在某個時間、某個工作流或業務操作中發生的一件業務事件。**

例如：

```text
拜訪台積電
跟進王小明
台積電詢問壽險方案
王小明預約下次保險諮詢
高雄店回報衛生紙缺貨
主管核准採購申請
產品 A 被客戶詢價
維修單 R-001 建立
```

Business Event 不是：

```text
Entity attribute 更新本身
Workflow 內部每一步 log
Hermes raw output
LINE 原始訊息
KG edge
社交訊息 timeline
```

---

## 6. Business Event 是 Entity 的業務歷史

以 `台積電` 這個 Entity 為例：

```text
Entity:
  台積電

Business Events:
  2026-06-01 業務拜訪台積電
  2026-06-03 台積電詢問產品 A 報價
  2026-06-05 台積電安排下次會議
  2026-06-10 台積電提出客訴
```

主管點進 `台積電` 時，可以看到：

```text
台積電基本資料
相關工作流
拜訪紀錄
跟進紀錄
報價紀錄
客訴紀錄
下一次約談紀錄
每筆 Business Event 的 event_data_json
```

---

## 7. Business Event 不是 Entity Attribute 更新

重要邊界：

```text
Business Event = 發生過的一件業務事件
Entity Attribute = Entity 目前的主資料狀態
```

例如：

```text
Business Event:
  2026-06-19 業務拜訪王小明，王小明對壽險有興趣，約 2026-06-25 再談

Entity Attribute:
  王小明的電話
  王小明的地址
  王小明的生日
  王小明的目前客戶等級
```

如果真的要改 Entity attribute，應該走明確的：

```text
Entity Update Operation
```

---

## 8. Event Schema

Event Schema 定義某種 Business Event 會記錄哪些 JSON 欄位。

它要管理：

```text
欄位 key
欄位顯示名稱
欄位型別
是否必填
是否可搜尋
是否可篩選
是否可排序
是否可聚合
是否顯示在列表
是否顯示在 detail
是否可由 Hermes 抽取
是否需使用者確認
```

Event Schema 的目的：

```text
讓 event_data_json 不是亂塞 JSON
讓不同行業可彈性擴充
讓後台表格、報表、Agent 查詢知道怎麼讀
```

---

## 9. 客戶拜訪事件範例

```json
{
  "event_type": "customer_visit_logged",
  "event_schema_key": "customer_visit_v1",
  "display_name": "客戶拜訪紀錄",
  "primary_entity_type": "customer",
  "fields": [
    {
      "field_key": "visit_method",
      "display_name": "拜訪方式",
      "field_type": "enum",
      "required": true,
      "options": ["face_to_face", "phone", "line", "video"],
      "is_filterable": true,
      "show_in_list": true
    },
    {
      "field_key": "interest_products",
      "display_name": "有興趣產品",
      "field_type": "array",
      "items": "entity_ref:product",
      "required": false,
      "is_filterable": true,
      "show_in_detail": true
    },
    {
      "field_key": "visit_summary",
      "display_name": "拜訪摘要",
      "field_type": "text",
      "required": true,
      "is_searchable": true,
      "show_in_detail": true
    },
    {
      "field_key": "next_followup_date",
      "display_name": "下次跟進日期",
      "field_type": "date",
      "required": false,
      "is_filterable": true,
      "is_sortable": true,
      "show_in_list": true
    }
  ]
}
```

實際 Business Event：

```json
{
  "id": "bev_001",
  "event_type": "customer_visit_logged",
  "event_schema_key": "customer_visit_v1",
  "event_time": "2026-06-19T10:30:00+08:00",
  "primary_entity_id": "ent_customer_wang",
  "primary_entity_type": "customer",
  "workflow_run_id": "wfr_001",
  "actor_user_id": "user_sales_001",
  "event_data_json": {
    "visit_method": "face_to_face",
    "interest_products": ["ent_product_life_insurance"],
    "visit_summary": "客戶對壽險有興趣，希望下週再談細節。",
    "next_followup_date": "2026-06-25",
    "customer_temperature": "warm"
  },
  "status": "confirmed"
}
```

---

## 10. Business Event Entity Link

一個 Business Event 通常會關聯多個 Entity。

例如「業務拜訪台積電」：

```text
主要 Entity:
  台積電

相關 Entity:
  業務員王小明
  聯絡窗口陳經理
  產品 A
  報價單 Q-001
```

因此需要：

```text
business_event_entity_links
```

範例：

```json
[
  {
    "business_event_id": "bev_001",
    "entity_id": "ent_company_tsmc",
    "entity_type": "company",
    "relation_role": "primary_subject"
  },
  {
    "business_event_id": "bev_001",
    "entity_id": "ent_employee_sales_001",
    "entity_type": "employee",
    "relation_role": "actor"
  },
  {
    "business_event_id": "bev_001",
    "entity_id": "ent_product_a",
    "entity_type": "product",
    "relation_role": "product"
  }
]
```

---

## 11. Workflow Run Event 與 Business Event 的區別

Workflow Run Event 是流程內部歷程：

```text
workflow_started
photo_requested
photo_uploaded
hermes_extracted
manager_approved
workflow_completed
activity_failed
retry_scheduled
```

Business Event 是業務上有意義、可以掛到 Entity 上的事件：

```text
customer_visit_logged
insurance_interest_recorded
shortage_reported
repair_case_created
quote_requested
complaint_created
followup_scheduled
purchase_approved
```

一個 Workflow Run 可以產生：

```text
多個 workflow_run_events
零個、一個或多個 business_events
```

---

## 12. Entity Update Operation

Business Event 不是用來改 Entity attribute 的。

但實務上仍然會有主資料更新：

```text
更新公司電話
新增聯絡窗口
修改客戶地址
更改客戶等級
新增產品售價
修改門市負責人
```

這類應該走明確的 Entity Update Operation。

流程：

```text
Workflow / Service / Admin
  ↓
Validate Entity Schema
  ↓
Update entities.entity_data_json
  ↓
Write Audit Log
  ↓
必要時寫 Business Event：entity_profile_updated
```

注意：

```text
Entity Update = 改主資料
Business Event = 留業務歷史
Audit Log = 留操作紀錄
```

---

## 13. Business Event 產生路徑

### 13.1 Workflow-backed Business Event Path

```text
LINE / LIFF / Voice / Text
  ↓
Command Session
  ↓
Workflow Gateway StartWorkflow
  ↓
Temporal Workflow
  ↓
Activity：必要時呼叫 Hermes 抽取 structured result
  ↓
Activity：LineFlowIQ 驗證 entity / schema / permission
  ↓
Activity：必要時建立 Pending Interaction
  ↓
使用者補資料 / 拍照 / 確認 / 主管審批
  ↓
Workflow Gateway Signal / Update
  ↓
Temporal Workflow 繼續
  ↓
Activity：必要時再次呼叫 Hermes 分析 / 摘要 / 比對
  ↓
Activity：業務 Service 執行
  ↓
WriteBusinessEventActivity
  ↓
Business Event
```

### 13.2 Service-backed Event Path

簡單、不需要等待、不需要審批、不需要長流程的事件，可以不進 Temporal。

```text
LINE / LIFF / Admin
  ↓
Command Session / Controller
  ↓
LineFlowIQ Service
  ↓
Validate Entity / Event Schema / Permission
  ↓
WriteBusinessEvent
```

---

## 14. 後台 Entity Detail Page

後台可以先選 Entity Type：

```text
客戶
公司
產品
門市
員工
設備
供應商
票單
```

點進某個 Entity，例如 `台積電`：

```text
基本資料
聯絡窗口
電話
地址
負責業務
相關產品
相關報價
相關客訴
相關維修
相關跟進紀錄
相關 Business Events
相關 Workflow Runs
```

這些資料不應每次重新從自然語言抽取，而應從：

```text
entities
entity_schemas
business_events
event_schemas
business_event_entity_links
workflow_runs
```

查出來。

---

## 15. JSON 儲存與查詢原則

不同企業、不同部門、不同工作流的資料結構不一樣。

因此不建議：

```text
每種行業都開硬表
每種事件都開一張 table
每次新增事件欄位都改 DB schema
```

建議：

```text
共通欄位用資料表欄位
差異欄位用 entity_data_json / event_data_json
JSON 內容由 schema 管理
```

Business Event 共通欄位建議：

```text
id
event_type
event_schema_key
event_time
primary_entity_id
primary_entity_type
workflow_run_id
command_session_id
agent_task_id
actor_user_id
status
event_data_json
source_type
source_id
created_at
updated_at
```

Entity 共通欄位建議：

```text
id
entity_type
entity_schema_key
entity_name
display_name
status
entity_data_json
created_at
updated_at
```

---

## 16. Schema Field Metadata

Schema field metadata 建議包含：

```text
field_key
display_name
field_type
required
default_value
options
relation_entity_type
display_order
show_in_list
show_in_detail
is_searchable
is_filterable
is_sortable
is_aggregatable
is_sensitive
visible_roles
masking_policy
```

這樣後台可以依 schema 自動產生：

```text
列表欄位
Detail Page 欄位
查詢條件
篩選器
排序欄位
報表維度
Agent 可查詢欄位
```

---

## 17. 建議資料表

### 17.1 entity_types

```text
id
entity_type_key
display_name
description
default_schema_key
enabled
created_at
updated_at
```

### 17.2 entity_schemas

```text
id
entity_type_key
schema_key
schema_version
display_name
fields_json
enabled
published
created_at
updated_at
```

### 17.3 entities

```text
id
entity_type
entity_schema_key
entity_name
display_name
status
entity_data_json
created_by_user_id
created_at
updated_at
```

### 17.4 business_event_types

```text
id
event_type_key
display_name
description
default_schema_key
enabled
created_at
updated_at
```

### 17.5 event_schemas

```text
id
event_type_key
schema_key
schema_version
display_name
primary_entity_type
fields_json
enabled
published
created_at
updated_at
```

### 17.6 business_events

```text
id
event_type
event_schema_key
event_time
primary_entity_id
primary_entity_type
workflow_run_id
command_session_id
agent_task_id
actor_user_id
status
event_data_json
source_type
source_id
created_at
updated_at
```

### 17.7 business_event_entity_links

```text
id
business_event_id
entity_id
entity_type
relation_role
created_at
```

### 17.8 workflow_run_events

```text
id
workflow_run_id
event_type
event_time
activity_name
actor_user_id
payload_json
status
error_code
created_at
```

### 17.9 entity_update_operations

```text
id
entity_id
entity_type
operation_type
before_json
after_json
changed_fields_json
actor_user_id
workflow_run_id
business_event_id
created_at
```

### 17.10 audit_logs

```text
id
actor_user_id
action_type
target_type
target_id
source_type
source_id
payload_json
created_at
```

---

## 18. 權限與資料範圍

雖然不做多租戶，但仍需要公司內部權限。

建議每筆 Entity / Business Event 可保留或推導：

```text
owning_department_id
owner_user_id
visibility_scope
permission_tags
source_scope
```

Agent 或後台查詢時，要判斷：

```text
這個 user 是否能看該 entity
是否能看該 event
是否能看 event_data_json 中的敏感欄位
是否能看來源 workflow / agent task / LINE 訊息
```

---

## 19. 與第 10 C Layer 的邊界

第 10 的 C Layer 會有自己的：

```text
kb_id
line_group_id
chunk
entity
relation
event
event.facts
```

但第 10 的 C Layer entity / event 不是第 9 的正式 Entity / Business Event。

若某筆 LINE 群來源真的要成為正式業務資料，應由使用者或工作流明確建立正式 Entity / Business Event，而不是自動從 C Layer 升級。

---

## 20. 本單元最終結論

1. LineFlowIQ 目前是單一企業部署，不是多租戶 SaaS。
2. 核心 production DB 不再使用 `tenant_id` 作為必要欄位。
3. 若 artifact 需要 namespace，可選用 `workspace_id = main`。
4. Entity 是企業中的對象本身。
5. Entity Type 定義對象類型。
6. Entity Schema 定義該類 Entity 的 JSON 欄位、顯示、查詢與報表規則。
7. Business Event 是描述某個 Entity 在某個時間、某個工作流或業務操作中發生的一件業務事件。
8. Business Event 是 Entity 的業務歷史，不是 Entity Attribute 更新。
9. Event Schema 定義某種 Business Event 的 JSON 欄位、驗證、顯示、查詢與報表規則。
10. Business Event 可透過 `business_event_entity_links` 關聯多個 Entity。
11. Workflow Run Event 是流程內部歷程，不等於 Business Event。
12. Entity Update Operation 是明確改主資料的操作。
13. 複雜流程應先進 Workflow，再由 Workflow 中的 Activity 呼叫 Hermes、等待 Pending、驗證資料、最後寫 Business Event。
14. 簡單單步事件可走 Service-backed Event Path。
15. 不同行業、不同事件的差異欄位存 JSON，但 JSON 必須受 Schema 管理。
16. LINE 群 Timeline / KG 不屬於第 9 單元，應在第 10 單元處理。
