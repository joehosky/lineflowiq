# 11. 文件知識庫 / RAG / LightRagFlow
## LineFlowIQ Architecture Unit 11

> 本文件是 LineFlowIQ 架構第 11 單元：**文件知識庫 / RAG / LightRagFlow**。  
> 它處理後台 Document Knowledge Space、文件上傳、LightRagFlow ingestion、embedding proxy、retrieval gateway，以及 Hermes Agent 如何在受控 scope 內查詢第 9 / 10 / 11 類資料。
>
> LightRagFlow 是基於 RAGFlow 的內部變形版本：保留 LineFlowIQ 需要的 RAG 能力，降低 CPU / RAM 負擔，並改用 Infinity 作為 document engine，不使用 Elasticsearch。具體 API、job 狀態與欄位仍以 LightRagFlow 實作為準。

---

## 0. 本單元一句話

**LineFlowIQ 不自己解析文件、不自己切 chunk、不自己做 embedding / BM25 / retrieval；LineFlowIQ 只提供後台文件知識庫管理、ingestion job 管理、Embedding Proxy、Knowledge Retrieval Gateway 與權限 / scope 控制，文件處理由 LightRagFlow 負責，Agent 問答由 Hermes 負責。**

整體關係：

```text
Document Knowledge Space
  ↓
LineFlowIQ 上傳檔案與建立 ingestion job
  ↓
LightRagFlow parsing / chunking / BM25 / indexing
  ↓
LightRagFlow 需要 embedding 時呼叫 LineFlowIQ Embedding Proxy
  ↓
LineFlowIQ Embedding Proxy 呼叫 OpenAI Embeddings API
  ↓
Hermes Agent 查詢時呼叫 LineFlowIQ Retrieval Tools / MCP Tools
  ↓
LineFlowIQ Gateway 檢查 Retrieval Scope 後查 LightRagFlow
```

---

## 1. 第 11 單元與第 9 / 10 單元的邊界

### 1.1 第 9 單元

第 9 是正式工作流與業務事件資料模型：

```text
Entity
Entity Schema
Business Event
Event Schema
Workflow Run Event
Entity Update Operation
```

### 1.2 第 10 單元

第 10 是 LINE 群 C Layer 記憶：

```text
LINE group chunk
C Layer entity
C Layer relation
C Layer event
event.facts
Domain Profile
KG / Timeline 查詢
```

### 1.3 第 11 單元

第 11 是文件知識庫：

```text
Document Knowledge Space
Uploaded File
Ingestion Job
LightRagFlow document processing
Embedding Proxy
Knowledge Retrieval Gateway
Document search / retrieval
```

第 11 不做：

```text
不做 Business Event
不做 Entity Schema
不做 C Layer 四元組
不做 LINE 群 KG
不做 Timeline
不解析圖片與表格結構
不自己建立向量索引
```

---

## 2. LightRagFlow 的定位

LightRagFlow 是 LineFlowIQ 使用的文件 RAG engine。

它來自 RAGFlow 的變形，但只保留 LineFlowIQ 需要的能力：

```text
document parsing
chunking
embedding request integration
BM25
vector / hybrid retrieval
chunk storage
document ingestion status
chunk count
retrieval API
```

與原始 RAGFlow 相比，本系統定位為：

```text
減少不需要的模組
降低 CPU / RAM 消耗
使用 Infinity，不使用 Elasticsearch
只服務 LineFlowIQ 文件知識庫場景
```

注意：

```text
LightRagFlow 的實際 API、狀態回傳、job id、document id、chunk 統計欄位，
需以 LineFlowIQ 內部實作為準。
```

---

## 3. 支援文件類型與解析限制

LineFlowIQ 後台 Document Knowledge Space 支援上傳：

```text
PDF
DOCX
XLSX
CSV
TXT
```

處理原則：

```text
LineFlowIQ 不解析內容
LineFlowIQ 不抽取表格結構
LineFlowIQ 不做 OCR
LineFlowIQ 不解析 PDF 圖片
LineFlowIQ 只把檔案交給 LightRagFlow
```

PDF 限制：

```text
PDF 只辨識文字
不辨識圖片
不辨識表格結構
掃描圖像 PDF 若沒有文字層，第一版不處理
```

DOCX / XLSX / CSV / TXT：

```text
直接交給 LightRagFlow
由 LightRagFlow 負責 parsing / chunking
LineFlowIQ 不預處理內容
```

---

## 4. LineFlowIQ 的責任

LineFlowIQ 負責：

```text
建立 Document Knowledge Space
管理檔案上傳
建立 document_knowledge_files
建立 document_knowledge_ingestion_jobs
把檔案送給 LightRagFlow
顯示文件處理狀態
顯示 chunk 數量
管理 ingestion job history
管理知識庫權限
管理 Retrieval Scope
提供 Knowledge Retrieval Gateway / Tool Gateway
提供 Embedding Proxy
記錄 retrieval logs / embedding usage
```

LineFlowIQ 不負責：

```text
文件內容解析
chunking
embedding 計算
BM25
vector index
hybrid ranking
LightRagFlow 內部 retrieval ranking
```

---

## 5. LightRagFlow 的責任

LightRagFlow 負責：

```text
接收 LineFlowIQ 傳來的檔案
解析文字
切 chunk
需要 embedding 時呼叫 LineFlowIQ Embedding Proxy
建立 BM25 / vector / hybrid retrieval index
保存 chunk
回傳 ingestion 狀態
回傳 chunk_count
提供 retrieval API
```

LightRagFlow 不應直接：

```text
持有 OpenAI API key
直接呼叫 OpenAI
繞過 LineFlowIQ 權限查資料
直接暴露給 Hermes 或前端任意查詢
```

---

## 6. 文件上傳與 Ingestion 流程

```text
後台建立 Document Knowledge Space
  ↓
使用者上傳 PDF / DOCX / XLSX / CSV / TXT
  ↓
LineFlowIQ 建立 document_knowledge_files
  ↓
LineFlowIQ 建立 document_knowledge_ingestion_jobs
  ↓
LineFlowIQ 將檔案送給 LightRagFlow
  ↓
LightRagFlow parsing / chunking / BM25 / indexing
  ↓
LightRagFlow 需要 embedding 時
  ↓
呼叫 LineFlowIQ Embedding Proxy
  ↓
LineFlowIQ 呼叫 OpenAI Embeddings API
  ↓
回傳 embedding 給 LightRagFlow
  ↓
LightRagFlow 完成 indexing
  ↓
LineFlowIQ polling / callback 更新 ingestion job 與 file 狀態
```

---

## 7. Document Knowledge Space

Document Knowledge Space 是後台中的文件知識庫區。

例如：

```text
公司 SOP
產品手冊
FAQ
合約範本
報價規則
客服話術
教育訓練文件
政府法規或權益文件
```

後台列表顯示：

```text
知識庫名稱
描述
文件數量
處理中數量
完成數量
失敗數量
總 chunk 數
最後更新時間
狀態
```

---

## 8. document_knowledge_files

`document_knowledge_files` 記錄上傳的原始檔案與最新狀態。

建議欄位：

```text
id
knowledge_space_id
original_filename
file_type
file_size
storage_path
light_ragflow_document_id
ingestion_status
chunk_count
last_ingestion_job_id
error_message
uploaded_by_user_id
uploaded_at
indexed_at
created_at
updated_at
```

`ingestion_status` 建議值：

```text
uploaded
submitted_to_lightragflow
processing
indexed
failed
deleted
disabled
```

---

## 9. document_knowledge_ingestion_jobs

`document_knowledge_ingestion_jobs` 是正式保留的資料表。

它記錄每一次送 LightRagFlow 處理的歷史。

保留它的原因：

```text
支援重試
保留錯誤歷程
追蹤處理耗時
支援批次上傳
對應 LightRagFlow job id
記錄 chunk 統計
保留失敗原因
支援 reindex
```

建議欄位：

```text
id
knowledge_space_id
file_id
light_ragflow_job_id
light_ragflow_document_id
job_type
status
stage
attempt_count
chunk_count
error_code
error_message
request_payload_json
result_json
started_at
completed_at
created_at
updated_at
```

`job_type` 建議值：

```text
upload_index
reindex
delete_index
refresh_metadata
```

`status` 建議值：

```text
pending
submitted
processing
indexed
failed
cancelled
```

`stage` 建議值：

```text
uploading
parsing
chunking
embedding
indexing
completed
```

注意：

```text
若 LightRagFlow 無法回傳細階段，stage 可先使用粗略值。
不要假設 LightRagFlow 一定有完整 stage API。
```

---

## 10. Embedding Proxy

### 10.1 定位

LightRagFlow 不直接呼叫 OpenAI Embeddings API。  
Embedding request 應走：

```text
LightRagFlow
  ↓
LineFlowIQ Embedding Proxy
  ↓
OpenAI Embeddings API
```

### 10.2 Embedding Proxy 責任

```text
OpenAI API key 管理
provider / model 設定
request logging
token / usage 記錄
rate limit
retry policy
error handling
cost tracking
embedding model 切換
```

### 10.3 建議資料表：embedding_proxy_requests

```text
id
source_system
request_type
model
input_count
input_token_count
status
error_code
error_message
duration_ms
usage_json
created_at
```

`source_system` 第一版主要是：

```text
lightragflow
```

未來若 Hermes 或其他模組也需要 embedding，可以同樣走 proxy，但第 11 第一版只聚焦 LightRagFlow ingestion / retrieval 所需 embedding。

---

## 11. Agent 查詢必須經 Hermes

先前曾簡化成「文件查詢不經 Hermes」，這需要修正。

正式定案：

```text
只要是 Agent 問答，就經 Hermes。
Hermes 負責理解問題、決定查詢策略、呼叫工具、整合答案。
Hermes 不直接查 DB / LightRagFlow / C Layer graph。
Hermes 只能透過 LineFlowIQ 受控 Retrieval Tools / MCP Tools 查資料。
```

使用者查文件知識庫時：

```text
使用者發問
  ↓
LineFlowIQ 建立 Query Session / Retrieval Scope
  ↓
LineFlowIQ 呼叫 Hermes，附 allowed tools 與 allowed scope
  ↓
Hermes 呼叫 search_document_knowledge tool
  ↓
LineFlowIQ Knowledge Retrieval Gateway 檢查 scope
  ↓
呼叫 LightRagFlow Retrieval API
  ↓
回傳 chunks / source refs / scores 給 Hermes
  ↓
Hermes 組合回答
```

---

## 12. Retrieval Scope 與 Query Session

第 9 / 10 / 11 都可能被查詢：

```text
第 9：Business Event / Entity
第 10：LINE 群 C Layer memory / timeline / facts
第 11：Document Knowledge
```

因此 LineFlowIQ 需要在每次 Agent 查詢前建立 Retrieval Scope。

### 12.1 Query Session

```text
query_sessions
  id
  user_id
  entry_surface
  query_text
  query_mode
  status
  created_at
  completed_at
```

### 12.2 Retrieval Scope

```text
query_retrieval_scopes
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

範例：客服只查文件知識庫

```json
{
  "query_session_id": "qs_001",
  "user_id": "user_support_001",
  "entry_surface": "line",
  "allowed_sources": [
    {
      "source_type": "document_knowledge",
      "space_ids": ["faq", "product_manual"],
      "permissions": ["search", "read_source_summary"]
    }
  ],
  "allowed_tools": ["search_document_knowledge"],
  "max_results": 8
}
```

範例：主管查三個 LINE 群與專案文件

```json
{
  "query_session_id": "qs_002",
  "user_id": "manager_001",
  "entry_surface": "liff",
  "allowed_sources": [
    {
      "source_type": "line_group_c_layer",
      "kb_ids": ["grp_sales_a", "grp_real_estate_b", "grp_project_c"],
      "permissions": ["search", "timeline", "summary"]
    },
    {
      "source_type": "document_knowledge",
      "space_ids": ["project_docs"],
      "permissions": ["search"]
    }
  ],
  "allowed_tools": [
    "search_line_group_memory",
    "get_line_group_timeline",
    "search_document_knowledge"
  ],
  "time_range": {
    "from": "2026-06-01",
    "to": "2026-06-19"
  },
  "max_results": 12
}
```

---

## 13. Hermes 如何知道要查哪一層

Hermes 不應自行擴權。  
LineFlowIQ 先決定 scope，再讓 Hermes 在 allowed tools 中選擇工具。

### 13.1 UI / Rich Menu / LIFF 先限定查詢模式

例如：

```text
查文件知識庫
查 LINE 群資訊
查客戶事件
```

LineFlowIQ 直接設定：

```json
{
  "query_mode": "document_knowledge",
  "allowed_tools": ["search_document_knowledge"]
}
```

### 13.2 使用者在 UI 選擇來源

例如主管勾選：

```text
LINE 群 A
LINE 群 B
LINE 群 C
```

LineFlowIQ 建立 scope：

```json
{
  "source_type": "line_group_c_layer",
  "kb_ids": ["grp_a", "grp_b", "grp_c"]
}
```

### 13.3 Hermes 在 allowed scope 內自行選工具

若使用者問：

```text
這個案子最近有什麼進度？
```

Hermes 可以在已授權工具中選：

```text
search_line_group_memory
get_line_group_timeline
search_document_knowledge
search_business_events
```

但 tool gateway 仍會在 server side 檢查 scope。

---

## 14. Knowledge Retrieval Gateway / Tool Gateway

Hermes 不直接打 LightRagFlow。  
它呼叫 LineFlowIQ 暴露的 Retrieval Tools。

第 11 相關工具：

```text
search_document_knowledge
get_document_chunks
get_document_source
list_document_knowledge_spaces
```

第 10 相關工具：

```text
search_line_group_memory
get_line_group_timeline
get_entity_timeline_in_group
search_line_group_facts
summarize_line_group_progress
```

第 9 相關工具：

```text
search_business_events
get_entity_profile
get_entity_business_events
search_event_by_schema_fields
```

Tool Gateway 負責：

```text
驗證 scope token
檢查 user permission
檢查 allowed_tools
檢查 allowed_sources
檢查 kb_id / knowledge_space_id / event_type 是否被授權
呼叫對應資料來源
回傳 source-backed results
記錄 query_tool_calls
```

---

## 15. MCP 或 Hermes Tool Adapter

理想形式：

```text
Hermes
  ↓ MCP
LineFlowIQ Retrieval MCP Server
  ↓
Knowledge Retrieval Gateway
  ↓
LightRagFlow / C Layer / Business Event DB
```

但這裡要保留驗證點：

```text
Hermes 是否原生支援 MCP client / MCP tool call，
需以 Hermes 實作或文件確認。
```

若 Hermes 暫時不支援 MCP，第一版可用：

```text
Hermes
  ↓ Hermes Tool API / HTTP Tool Adapter
LineFlowIQ Retrieval Tool Gateway
```

不管協定是 MCP 還是 HTTP Tool Adapter，邊界不變：

```text
Hermes 選工具與組答案
LineFlowIQ 控 scope 與執行工具
資料來源藏在 Gateway 後方
```

---

## 16. Retrieval Logs

建議保留：

```text
query_tool_calls
query_source_refs
knowledge_retrieval_logs
```

### query_tool_calls

```text
id
query_session_id
tool_name
source_type
source_ids_json
status
input_summary
output_summary
duration_ms
created_at
```

### query_source_refs

```text
id
query_session_id
source_type
source_id
source_ref_json
created_at
```

### knowledge_retrieval_logs

```text
id
query_session_id
knowledge_space_id
query_text
result_count
top_score
duration_ms
status
created_at
```

用途：

```text
追蹤誰問了什麼
Hermes 查了哪些資料來源
用了哪些 tool
回了哪些 source
是否有越權嘗試
是否查到敏感資料
```

---

## 17. 第 11 建議資料表總覽

```text
document_knowledge_spaces
document_knowledge_files
document_knowledge_ingestion_jobs
embedding_proxy_requests
query_sessions
query_retrieval_scopes
query_tool_calls
query_source_refs
knowledge_retrieval_logs
```

---

## 18. 後台畫面

### 18.1 Knowledge Space List

```text
知識庫名稱
描述
文件數
處理中數
成功數
失敗數
總 chunk 數
最後更新時間
狀態
```

### 18.2 File List

```text
檔名
檔案格式
檔案大小
目前狀態
chunk 數
最後一次 ingestion job 狀態
錯誤訊息
上傳時間
完成時間
```

### 18.3 File Detail

```text
檔案基本資料
LightRagFlow document id
目前 ingestion status
chunk count
最近一次錯誤
ingestion history
```

### 18.4 Ingestion Job History

```text
第 1 次處理：failed，原因是格式錯誤
第 2 次處理：indexed，產生 128 chunks
第 3 次 reindex：processing
```

---

## 19. 權限原則

雖然不是多租戶系統，但仍有公司內部權限。

權限可依：

```text
user role
department
entry surface
knowledge space
LINE group kb_id
Business Event type
source sensitivity
query mode
```

原則：

```text
客服可能只查 FAQ / 產品手冊
主管可能查指定 LINE 群與專案文件
老闆可查更廣範圍
Hermes 只能在 LineFlowIQ 給定 scope 內查
Tool Gateway 做 server-side permission check
```

---

## 20. 本單元最終結論

1. 第 11 是文件知識庫與 RAG 整合層。
2. LineFlowIQ 不自己解析文件、不自己 chunk、不自己 embedding、不自己 BM25。
3. 文件解析、chunking、BM25、indexing、retrieval 由 LightRagFlow 處理。
4. LightRagFlow 是 RAGFlow 的內部變形版本，使用 Infinity，不使用 Elasticsearch。
5. 後台支援 Document Knowledge Space。
6. 支援上傳 PDF / DOCX / XLSX / CSV / TXT。
7. PDF 第一版只辨識文字，不辨識圖片與表格結構。
8. LineFlowIQ 保留 `document_knowledge_ingestion_jobs`，追蹤每次文件處理歷史。
9. LightRagFlow 不直接呼叫 OpenAI，embedding 走 LineFlowIQ Embedding Proxy。
10. 只要是 Agent 問答，就經 Hermes。
11. Hermes 不直接查 LightRagFlow、DB 或 C Layer graph。
12. Hermes 透過 LineFlowIQ Retrieval Tools / MCP Tools 查資料。
13. LineFlowIQ 先建立 Query Session 與 Retrieval Scope。
14. Hermes 可以在 allowed tools 內選工具，但不能擴大 scope。
15. Tool Gateway 必須 server-side 驗證 allowed_sources、allowed_tools、kb_id、knowledge_space_id、event_type。
16. 第 9 / 10 / 11 的查詢能力統一掛在 Retrieval Tool Gateway 後方。
17. Retrieval logs 要記錄工具呼叫、來源引用、耗時與結果數。
18. MCP 是理想協定，但 Hermes 是否支援 MCP client 需另行驗證；若尚未支援，可先走 HTTP Tool Adapter。
