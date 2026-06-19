# 13. 後台報表 / Agent Query / 圖表分析
## LineFlowIQ Architecture Unit 13

> 本文件是 LineFlowIQ 架構第 13 單元：**後台報表 / Agent Query / 圖表分析**。  
> 第 13 單元是 LineFlowIQ 的資料呈現與查詢層，不是新的資料來源。它把第 9、10、11、12 的資料，用後台固定報表、Dashboard、Agent Query、表格與圖表呈現出來。
>
> 第 13 單元必須依賴第 12 的權限、審核、Audit 與 Retrieval Scope；所有報表與 Agent 查詢都必須套用使用者可見範圍。

---

## 0. 本單元一句話

**第 13 單元負責把正式業務資料、LINE 群 C Layer 記憶、文件知識庫與 Audit / Query logs，透過固定報表、Dashboard、Agent Query、圖表與表格呈現；圖表數據必須來自 LineFlowIQ 可追蹤查詢結果，不得由 AI 憑空生成。**

資料來源：

```text
第 9：Business Event / Entity / Workflow
第 10：LINE 群 C Layer event / facts / timeline
第 11：Document Knowledge / LightRagFlow / Retrieval Logs
第 12：Permission / Approval / Audit / Query Scope
  ↓
第 13：後台報表 / Agent Query / 圖表分析
```

---

## 1. 第 13 的核心定位

第 13 是資料使用層。

它處理：

```text
固定報表
Dashboard
後台表格
圖表分析
Agent Query
查詢結果摘要
Source-backed 回答
查詢紀錄
圖表 drill-down
異常提醒
```

它不應該：

```text
直接繞過權限查資料庫
讓 Hermes 任意查全部資料
讓 AI 自己編數字
把 C Layer memory 當正式業務資料
把文件知識庫當結構化 Business Event
```

---

## 2. 報表來源分層

### 2.1 第 9：正式業務資料

來源：

```text
Business Events
Entities
Business Event Entity Links
Workflow Runs
Workflow Run Events
Entity Update Operations
```

適合報表：

```text
本月客戶拜訪數
各業務跟進次數
各產品詢價次數
各門市缺貨回報次數
各客戶最近互動紀錄
各工作流完成率
各工作流平均處理時間
主管審核通過 / 駁回比例
```

這是最適合做固定報表與正式圖表的來源。

---

### 2.2 第 10：LINE 群 C Layer 記憶

來源：

```text
C Layer chunks
C Layer entities
C Layer relations
C Layer events
event.facts
Domain Profile
```

適合：

```text
某 LINE 群最近討論了哪些主題
某物件價格變化 timeline
某案件最近進度
某產品在群裡被提到哪些問題
某三個群近期重點摘要
```

注意：

```text
第 10 是 source-backed memory，不是正式 Business Event。
回答與報表需標示「來源紀錄顯示」或「依 LINE 群訊息整理」。
```

---

### 2.3 第 11：文件知識庫 / LightRagFlow

來源：

```text
Document Knowledge Spaces
Document Knowledge Files
Ingestion Jobs
LightRagFlow chunks / source refs
Embedding Proxy Requests
Retrieval Logs
```

適合：

```text
查 SOP
查產品手冊
查合約範本
查客服話術
查某文件中的規則
文件知識庫使用量
文件 ingestion 狀態
各知識庫 chunk 數
失敗文件列表
```

---

### 2.4 第 12：Audit / Query / Tool Logs

來源：

```text
audit_logs
approval_requests
approval_actions
query_sessions
query_tool_calls
query_source_refs
knowledge_retrieval_logs
security_events
```

適合：

```text
誰查詢最多
誰看過敏感資料
Agent 查詢使用量
Hermes tool calls 次數
LightRagFlow retrieval 次數
Embedding Proxy 用量
審核通過 / 駁回紀錄
權限異常嘗試
```

---

## 3. 固定報表與 Agent Dynamic Query

第 13 分成兩種主要查詢模式：

```text
Fixed Reports
Agent Dynamic Query
```

---

### 3.1 Fixed Reports 固定報表

固定報表是系統預先定義好的。

例如：

```text
本月客戶拜訪統計
缺貨回報排行
維修案件處理時間
業務跟進漏斗
文件知識庫狀態
LINE 群近期重點
Agent 使用量
審核紀錄
```

特性：

```text
查詢 SQL / query plan 固定
資料來源固定
欄位固定
權限規則固定
圖表型態固定
速度快
結果穩定
適合後台 Dashboard
```

---

### 3.2 Agent Dynamic Query 動態查詢

使用者用自然語言問：

```text
這個月哪個業務跟進最多？
A 物件這三個月價格怎麼變？
最近三個 LINE 群有什麼重要進度？
哪些客戶對壽險有興趣但還沒約下一次？
哪個知識庫最近查詢最多？
```

流程：

```text
使用者提問
  ↓
LineFlowIQ 建立 Query Session
  ↓
LineFlowIQ 建立 Retrieval Scope
  ↓
Hermes 判斷要用哪些 allowed tools
  ↓
Tool Gateway 查第 9 / 10 / 11 / 12 資料
  ↓
Hermes 整理答案
  ↓
必要時回傳 table / chart spec / source refs
```

重點：

```text
Hermes 可以理解問題與整理答案
但不能自己擴大查詢範圍
也不能憑空產生數據
```

---

## 4. 圖表資料不可由 AI 憑空生成

圖表的數據必須來自 LineFlowIQ 的查詢結果。

可作為圖表資料來源：

```text
Business Event aggregation
Entity aggregation
Workflow duration aggregation
C Layer event / facts aggregation
Document Knowledge ingestion stats
Retrieval logs
Audit logs
Approval stats
```

Hermes 可以做：

```text
解釋圖表
摘要趨勢
比較差異
指出異常
建議下一步查詢
```

Hermes 不應做：

```text
自己猜數字
自己補缺失資料
沒有來源就畫圖
把 source-backed memory 當正式統計
```

正確流程：

```text
Chart Request
  ↓
LineFlowIQ Report Query / Aggregation
  ↓
Chart Dataset
  ↓
Chart Renderer
  ↓
Hermes optional explanation
```

---

## 5. 報表 Catalog

建議建立 report catalog：

```text
report_definitions
report_runs
report_widgets
report_query_logs
```

---

### 5.1 report_definitions

定義固定報表。

```text
id
report_key
display_name
description
source_layer
query_type
query_config_json
default_filters_json
required_permissions_json
default_chart_type
enabled
created_at
updated_at
```

`source_layer`：

```text
business_event
entity
workflow
line_group_c_layer
document_knowledge
audit
mixed
```

---

### 5.2 report_runs

記錄報表每次執行。

```text
id
report_definition_id
run_by_user_id
filters_json
result_summary_json
status
duration_ms
created_at
completed_at
```

---

### 5.3 report_widgets

定義報表中的表格、圖表或統計卡片。

```text
id
report_definition_id
widget_key
widget_type
title
description
data_mapping_json
chart_config_json
display_order
enabled
```

`widget_type`：

```text
table
bar_chart
line_chart
pie_chart
stat_card
timeline
source_list
```

---

### 5.4 report_query_logs

```text
id
report_definition_id
report_run_id
run_by_user_id
query_summary
status
duration_ms
created_at
```

---

## 6. Dashboard 設定

第 13 正式保留 Dashboard 設定。

```text
dashboard_definitions
dashboard_widgets
```

---

### 6.1 dashboard_definitions

```text
id
dashboard_key
display_name
description
required_permissions_json
enabled
created_at
updated_at
```

例如：

```text
manager_overview
business_owner_overview
document_knowledge_health
line_group_memory_overview
agent_usage_dashboard
```

---

### 6.2 dashboard_widgets

```text
id
dashboard_definition_id
report_definition_id
widget_key
layout_json
display_order
enabled
```

Dashboard 是多個 report widget 的組合。

---

## 7. 後台 Dashboard 建議分區

### 7.1 業務總覽

```text
今日 / 本週 / 本月 Business Events
待處理 workflow
待審核事項
重要客戶最近互動
缺貨 / 維修 / 客訴等事件趨勢
```

### 7.2 Entity 分析

```text
客戶列表
產品列表
門市列表
員工列表
每個 Entity 的事件歷史
Entity 相關報表
```

### 7.3 LINE 群記憶分析

```text
每個 LINE 群近期重點
某群最近 7 天事件 timeline
重要 entity 被提及次數
價格 / 狀態 / 進度變化
敏感訊息摘要
```

### 7.4 文件知識庫狀態

```text
知識庫列表
文件處理狀態
chunk 數
失敗 ingestion jobs
查詢命中率
常查文件
```

### 7.5 Agent / Audit 分析

```text
Agent 查詢次數
工具呼叫次數
查無次數
敏感查詢次數
使用者查詢排行
權限拒絕紀錄
審核紀錄
```

---

## 8. Agent Query 的查詢模式

建議 query mode：

```text
business_event_query
entity_query
line_group_memory_query
document_knowledge_query
audit_query
cross_source_summary
chart_query
```

---

### 8.1 business_event_query

查第 9。

例如：

```text
台積電最近有哪些拜訪紀錄？
這個月哪個業務跟進最多？
有哪些客戶對壽險有興趣？
```

---

### 8.2 line_group_memory_query

查第 10。

例如：

```text
A 物件價格怎麼變？
這三個 LINE 群最近有什麼進度？
某案件最近一週發生什麼？
```

---

### 8.3 document_knowledge_query

查第 11。

例如：

```text
公司 SOP 怎麼寫？
產品 A 的故障排除方式是什麼？
合約範本裡付款條件是什麼？
```

---

### 8.4 cross_source_summary

跨資料來源，但仍受 scope 限制。

例如：

```text
這個客戶的正式拜訪紀錄，以及 LINE 群裡最近提到他的內容，幫我整理。
```

可能查：

```text
第 9 Business Events
第 10 LINE group C Layer
第 11 Document Knowledge
```

只有使用者有權限時才查。

---

## 9. Agent Query 資料表

沿用第 11 與第 12 已定義：

```text
query_sessions
query_retrieval_scopes
query_tool_calls
query_source_refs
knowledge_retrieval_logs
```

第 13 補充：

```text
agent_answer_logs
chart_generation_logs
```

---

### 9.1 agent_answer_logs

```text
id
query_session_id
answer_type
answer_markdown
answer_summary
source_refs_json
warnings_json
created_at
```

`answer_type`：

```text
text_answer
table_answer
chart_answer
mixed_answer
clarification_request
no_evidence
```

---

### 9.2 chart_generation_logs

```text
id
query_session_id
report_run_id
chart_type
dataset_hash
chart_config_json
generated_by
created_at
```

`generated_by`：

```text
fixed_report
agent_query
dashboard
```

---

## 10. Source-backed Answer

Agent 回答必須分清楚來源類型。

範例：

```text
正式業務資料顯示：
  2026-06-01 有一筆 customer_visit_logged。

LINE 群來源紀錄顯示：
  2026-06-05 群組中有人提到價格變動。

文件知識庫顯示：
  SOP 文件中規定處理流程為...
```

不能混成：

```text
系統確定這件事是...
```

尤其第 10 是 source-backed memory，不是正式業務事實。

---

## 11. 圖表與表格輸出格式

Agent 或固定報表可以回傳：

```text
text_answer
table_answer
chart_answer
mixed_answer
timeline_answer
source_list
```

圖表資料應包含：

```text
chart_type
title
description
dataset
x_field
y_fields
series
source_layer
source_refs
warnings
```

但 source refs 不一定每個圖表點都顯示在畫面上，可在 drill-down 或明細中提供。

---

## 12. Drill-down 設計

固定報表與圖表應支援 drill-down。

例如：

```text
本月缺貨回報排行
  ↓ 點某個產品
該產品相關 Business Events
  ↓ 點某筆事件
Business Event Detail
  ↓ 查看來源 workflow / actor / event_data_json
```

LINE 群 C Layer：

```text
A 物件價格變化圖
  ↓ 點 2026-06-18
查看該次 event / facts
  ↓ 查看 source chunk
  ↓ 查看原始 LINE 訊息或解析來源
```

Document Knowledge：

```text
文件查詢結果
  ↓ 點來源
查看 chunk
  ↓ 查看原始文件與頁碼 / 段落位置
```

---

## 13. 權限與遮罩

所有報表與 Agent Query 都必須套第 12 的權限。

控制：

```text
可見 Entity
可見 Business Event type
可查 LINE 群 kb_id
可查 Document Knowledge Space
可看敏感欄位
可用 Agent tools
可匯出資料
```

敏感資料處理：

```text
無主詞查詢 → 要求 уточ明
敏感資料 → 摘要或遮罩
高敏感資料 → review_required
大量匯出 → 不允許或需審核
```

---

## 14. 固定報表示例

### 14.1 業務拜訪統計

來源：

```text
business_events
business_event_entity_links
entities
```

指標：

```text
本月拜訪數
各業務拜訪數
各客戶互動次數
下次跟進日期
客戶溫度分布
```

---

### 14.2 缺貨回報排行

來源：

```text
business_events.event_type = shortage_reported
event_data_json
store entity
product entity
```

指標：

```text
缺貨次數
高急迫度次數
門市排行
產品排行
平均補貨處理時間
```

---

### 14.3 LINE 群物件變化

來源：

```text
C Layer events
event.facts
chunks
```

指標：

```text
價格變化
狀態變化
車位條件變化
最近一次來源紀錄
相關 source chunks
```

---

### 14.4 文件知識庫健康狀態

來源：

```text
document_knowledge_spaces
document_knowledge_files
document_knowledge_ingestion_jobs
knowledge_retrieval_logs
```

指標：

```text
文件數
chunk 數
失敗 ingestion jobs
最近更新時間
查詢次數
常用文件
```

---

### 14.5 Agent 使用量與 Audit

來源：

```text
query_sessions
query_tool_calls
query_source_refs
audit_logs
security_events
```

指標：

```text
查詢次數
工具呼叫次數
查無次數
敏感查詢次數
權限拒絕次數
平均查詢耗時
```

---

## 15. 異常與提醒

第 13 可支援基本異常提醒，但資料仍來自查詢層。

例如：

```text
某產品缺貨次數異常增加
某 LINE 群價格變動頻繁
文件 ingestion 連續失敗
某使用者敏感查詢次數異常
某 workflow 平均處理時間過長
```

提醒產生方式：

```text
固定規則
報表閾值
Agent 協助解釋
```

第一版不需要做複雜 anomaly detection。

---

## 16. 本單元最終結論

1. 第 13 是資料呈現與查詢層。
2. 它使用第 9、10、11、12 的資料，不新增主要 source of truth。
3. 固定報表由 report_definitions / report_runs / report_widgets 管理。
4. Dashboard 由 dashboard_definitions / dashboard_widgets 管理。
5. 第 13 正式保留 Dashboard 設定。
6. Agent Query 由 Hermes 理解問題與整理答案。
7. 所有資料查詢必須透過 LineFlowIQ Retrieval Tool Gateway。
8. 每次 Agent Query 必須套 Query Session / Retrieval Scope / Permission。
9. Hermes 不能擴大查詢 scope。
10. 圖表資料不能由 AI 憑空生成。
11. 圖表數據必須來自可追蹤查詢結果。
12. 第 10 的 C Layer 報表需標示 source-backed memory，不是正式業務事實。
13. Source-backed Answer 必須分清正式資料、LINE 群來源紀錄、文件知識庫來源。
14. 報表與圖表應支援 drill-down 到來源。
15. 權限、遮罩、敏感資料與 Audit 由第 12 控制。
