# 4. Pending Interaction
## LineFlowIQ Architecture Unit 04

> 本文件是 LineFlowIQ 架構第 4 單元：**Pending Interaction**。  
> 它承接第 3 單元 Temporal Gateway / Adapter，定義「當 workflow 需要等待使用者、主管、客戶或 LIFF 頁面回覆時，LineFlowIQ 如何建立、驗證、呈現、提交與 signal workflow」。

---

## 0. 本單元一句話

**Pending Interaction 是 LineFlowIQ 管理 human-in-the-loop 的通用能力。Temporal Workflow 負責等待，LineFlowIQ 負責 LINE / LIFF 入口、身份、權限、token、表單、結果頁與提交驗證。**

```text
Temporal Workflow
  ↓
CreatePendingInteractionActivity
  ↓
LineFlowIQ 建立 pending_interaction
  ↓
LINE / LIFF 顯示給使用者
  ↓
使用者提交 / 審批 / 補資料 / 查看結果
  ↓
LineFlowIQ 驗證 token + identity + permission
  ↓
Workflow Gateway Signal / Update
  ↓
Temporal Workflow 繼續
```

---

## 1. Pending Interaction 解決什麼問題

Temporal 可以等待 signal，但它不應該自己處理 LINE UI、LIFF 表單、身份驗證與權限。

Pending Interaction 補上這層：

| 問題 | Pending Interaction 負責 |
|---|---|
| 使用者要掃 QR code | 建立 scan_qr pending，產生 LIFF link |
| 使用者要填表 | 建立 fill_form pending，渲染表單 |
| 使用者要上傳照片 / 檔案 | 建立 upload_file pending，處理上傳 |
| 主管要審批 | 建立 approve_request pending，檢查角色 |
| workflow 要等待結果頁 | 建立 workflow_result_page，顯示進度與結果 |
| 提交可能重複 | 檢查 duplicate / idempotency |
| 表單可能過期 | 檢查 expires_at |
| Flex link 被轉傳 | 檢查 token + lineUserId + role |

---

## 2. Pending Interaction 與 Command Session 的關係

Pending Interaction 不等於 Command Session。

```text
Command Session
  = 使用者目前在 LINE / LIFF 的互動狀態

Pending Interaction
  = workflow 等待某個人或頁面回覆的一個待辦單位

Temporal Workflow
  = 真正長流程狀態
```

可能關係：

| 關係 | 例子 |
|---|---|
| Command Session 建立後啟動 workflow | 使用者從 Rich Menu 啟動維修回報 |
| Workflow 建立 Pending Interaction | 等使用者補照片 |
| Pending Interaction 由新的 Command Session 回覆 | 主管從另一個 LINE 卡片審批 |
| Command Session 已過期，Pending 還有效 | 主管隔天才審批 |
| Workflow 完成後，Pending 變 completed / expired | 結果已寫入 workflow_result |

因此 Pending Interaction 必須能獨立存在，不依賴目前 active Command Session。

---

## 3. Pending Interaction 類型

### 3.1 輸入型

| 類型 | 說明 |
|---|---|
| `scan_qr` | 掃 QR code / 防偽碼 / 票券 |
| `upload_file` | 上傳發票、附件、報表 |
| `take_photo` | 拍照回報、維修照片、商品照片 |
| `fill_form` | LIFF 表單填寫 |
| `enter_text` | 文字補資料 |
| `voice_report` | 語音回報後轉文字抽取 |
| `share_location` | 分享定位 |
| `choose_option` | 選項選擇 |
| `confirm_action` | 確認送出 / 確認執行 |

### 3.2 審批型

| 類型 | 說明 |
|---|---|
| `approve_request` | 主管同意 / 拒絕 |
| `review_result` | 人工複核 AI 結果 |
| `request_revision` | 要求修改 / 補資料 |

### 3.3 結果頁型

| 類型 | 說明 |
|---|---|
| `workflow_result_page` | 顯示長任務進度與結果 |
| `report_result_page` | 顯示報表生成結果 |
| `agent_result_page` | 顯示複雜 Hermes 任務結果 |

結果頁型 pending 不一定等待使用者輸入，而是提供 workflow run 的安全查看入口。

---

## 4. Pending Interaction 狀態機

建議狀態：

```text
created
waiting
opened
submitted
processing
completed
expired
cancelled
failed
revoked
```

### 狀態說明

| 狀態 | 說明 |
|---|---|
| `created` | 已建立，但尚未發送或展示 |
| `waiting` | 等待使用者打開或提交 |
| `opened` | 使用者已打開 LIFF / 點擊連結 |
| `submitted` | 使用者已提交 |
| `processing` | LineFlowIQ 正在驗證 / signal workflow |
| `completed` | workflow 接受並處理完成 |
| `expired` | 超過 expires_at |
| `cancelled` | 使用者或系統取消 |
| `failed` | 提交或 signal 失敗 |
| `revoked` | token 被撤銷，例如權限異常 |

---

## 5. Pending Interaction 建立流程

以維修回報要求補照片為例：

```text
Temporal Workflow
  ↓
CreatePendingInteractionActivity(type = take_photo)
  ↓
LineFlowIQ 建立 pending_interaction
  ↓
產生 pending token
  ↓
產生 LIFF URL：/p/:token
  ↓
LineSendMessageActivity 發 LINE Flex
  ↓
Workflow 等待 PhotoSubmitted signal / update
```

CreatePendingInteractionActivity input：

```json
{
  "tenantId": "t001",
  "workflowRunId": "wfr_01J...",
  "temporalWorkflowId": "lfq.t001.repair_report.wfr_01J...",
  "type": "take_photo",
  "templateKey": "repair_photo_upload_v1",
  "assignee": {
    "lineUserId": "Uxxx",
    "userId": "user_001",
    "role": "technician"
  },
  "expiresAt": "2026-06-20T18:00:00+08:00",
  "context": {
    "repairTicketId": "rt_001"
  }
}
```

---

## 6. LIFF Route 設計

建議保留兩類 route：

```text
/p/:token
  Pending Interaction input page
  例如掃碼、填表、上傳、審批

/w/result?t=:token
  Workflow Result Page
  例如報表進度、AI 結果、長任務結果
```

也可以統一用 `/p/:token`，把 `workflow_result_page` 當 pending renderer 的一種。  
但若未來報表結果頁會很常用，建議獨立 `/w/result`，語意更清楚。

---

## 7. Token 安全設計

不要把 `workflowRunId`、`pendingInteractionId` 直接放在 URL。

建議：

```text
https://liff.line.me/{liffId}/p/{pendingToken}
https://liff.line.me/{liffId}/w/result?t={workflowResultToken}
```

token 原則：

```text
不可猜測
只存 hash
可設定 expires_at
可綁定 lineUserId / userId / role
可撤銷
可限制使用次數
可記錄 opened / submitted / last_used_at
```

### token 不是權限本身

Token 只是定位 pending / workflow run 的入口。真正權限必須重新驗證：

```text
LIFF identity
LineFlowIQ user binding
tenant
role
permissionProfile
workflow permission
pending assignee
```

---

## 8. 提交流程

```text
LIFF /p/:token submit
  ↓
LineFlowIQ Pending Interaction API
  ↓
驗證 token hash
  ↓
驗證 tenant / channel / lineUserId / userId / role
  ↓
檢查 pending status 是否 waiting / opened
  ↓
檢查 expires_at
  ↓
檢查 duplicate / idempotencyKey
  ↓
驗證 payload schema
  ↓
寫 pending_interactions.result_json
  ↓
狀態改為 submitted / processing
  ↓
Workflow Gateway Signal 或 Update
  ↓
Temporal Workflow 繼續
  ↓
LineFlowIQ 回傳提交成功 / 已接收 / 錯誤
```

---

## 9. Signal vs Update 在 Pending 裡的使用

| 場景 | 建議 |
|---|---|
| 掃碼結果 | Signal 或 Update，若要同步驗證是否接受用 Update |
| 一般表單 | Signal 可先用；正式防重複可用 Update |
| 主管審批 | Update 較佳，需同步知道是否接受 |
| 上傳檔案 | 先上傳入庫，再 Signal |
| 補資料 | Signal |
| 高價值交易確認 | Update |
| workflow_result_page | 不需要 Signal，只查狀態 |

---

## 10. 多次 Human-in-the-loop

一個 workflow 可以多次建立 pending interaction。

範例：維修流程

```text
1. 員工送出維修回報
2. Workflow 建立 Pending A：補充照片
3. 技術員在 LIFF 上傳照片
4. Signal / Update 回 Workflow
5. Workflow 建立 Pending B：主管審批
6. 主管從 LINE Flex 點同意 / 拒絕
7. Signal / Update 回 Workflow
8. Workflow 建立 Pending C：技術員填處理結果
9. 技術員送出結果
10. Workflow 完成
```

每一個 pending 都有自己的：

```text
token
assignee
expires_at
status
result_json
submitted_at
completed_at
```

因此多次 human-in-the-loop 可以被清楚追蹤。

---

## 11. LIFF Result Page 與長任務

對於產生本週摘要、本月報表、複雜 Hermes 任務，LineFlowIQ 不應依賴 LINE reply token 等結果，也不一定要 Push Message。

流程：

```text
使用者輸入：產生本月報表
  ↓
LineFlowIQ 判斷 intent
  ↓
StartWorkflow
  ↓
建立 workflow_result_token
  ↓
Reply API 回 Flex：
    「本月報表已開始產生」
    [查看報表進度]
  ↓
使用者可以繼續問其他問題
  ↓
Temporal Workflow 背景執行
  ↓
Activity 寫 workflow_progress / workflow_result
  ↓
使用者稍後點 Flex button
  ↓
LIFF /w/result?t=wrft_xxxxx
  ↓
看到 processing / completed / failed / timed_out
```

### Quick Reply 注意

Quick Reply 適合短期引導，不適合作為長期入口；長任務應以 Flex button / LIFF URI 作為主要入口。

---

## 12. Pending Interaction 與 LINE Push 成本

LineFlowIQ 應支援不同 delivery strategy：

| 模式 | 說明 |
|---|---|
| `reply_only` | 簡單任務，直接用 Reply API 回覆 |
| `reply_then_liff_result` | 用 Reply API 回 LIFF 結果頁連結，不 Push |
| `liff_result_only` | 使用者已在 LIFF，結果全程在頁面顯示 |
| `line_push_on_complete` | 完成後 Push LINE，由客戶承擔訊息成本 |

對複雜 Hermes / 報表任務，預設建議：

```text
reply_then_liff_result
pushOnComplete = false
costPolicy = avoid_push
```

---

## 13. Pending Interaction Template

Pending 不應每次硬寫 UI。建議有 template。

```text
pending_interaction_templates
  id
  tenant_id
  key
  type
  name
  renderer
  prompt_text
  input_schema_key
  output_schema_key
  permission_policy_json
  default_expire_minutes
  config_json
  enabled
  created_at
  updated_at
```

範例：

```json
{
  "key": "monthly_report_result_page_v1",
  "type": "workflow_result_page",
  "renderer": "liff_workflow_result",
  "defaultExpireMinutes": 10080,
  "config": {
    "showProgress": true,
    "showTimeline": true,
    "allowRefresh": true,
    "allowExport": false
  }
}
```

---

## 14. Pending Interaction 資料表

```text
pending_interactions
  id
  tenant_id
  template_id
  workflow_run_id
  temporal_workflow_id
  temporal_run_id
  command_session_id
  channel_id
  line_user_id
  group_id
  actor_user_id
  assignee_user_id
  assignee_role
  type
  status
  token_hash
  context_json
  result_json
  error_json
  expires_at
  opened_at
  submitted_at
  completed_at
  failed_at
  cancelled_at
  created_at
  updated_at
```

建議補事件表：

```text
pending_interaction_events
  id
  tenant_id
  pending_interaction_id
  workflow_run_id
  event_type
  actor_user_id
  payload_json
  error_code
  error_message
  created_at
```

---

## 15. API 概念

### 15.1 LIFF 取得 pending

```http
GET /api/liff/pending/:token
```

回傳：

```json
{
  "pendingInteractionId": "pi_01J...",
  "type": "fill_form",
  "status": "waiting",
  "title": "補充維修資料",
  "renderer": "repair_form",
  "schema": {},
  "context": {}
}
```

### 15.2 LIFF 提交 pending

```http
POST /api/liff/pending/:token/submit
```

body：

```json
{
  "idempotencyKey": "submit_01J...",
  "payload": {
    "description": "冷氣不冷",
    "photos": ["file_001"]
  }
}
```

### 15.3 LIFF 查 workflow result

```http
GET /api/liff/workflow-result?t=wrft_xxxxx
```

回傳：

```json
{
  "workflowRunId": "wfr_01J...",
  "status": "processing",
  "currentStage": "正在產生摘要",
  "progress": {
    "percent": 60,
    "message": "正在呼叫 Hermes"
  },
  "result": null
}
```

---

## 16. 後台可查詢能力

後台應可查：

```text
某個 workflow run 產生過哪些 pending interactions
哪些 pending 已逾期
哪些主管審批尚未處理
某個使用者待辦清單
某個流程卡在哪個 pending
pending 提交 payload / result / error
pending token 是否被使用 / revoked
```

這些資料後續也可提供 Agent Query / 報表。

---

## 17. 本單元最終結論

1. Pending Interaction 是 LineFlowIQ 管理 human-in-the-loop 的通用能力。
2. Temporal Workflow 負責等待，LineFlowIQ 負責 LINE / LIFF / token / identity / permission / submit。
3. Pending Interaction 不等於 Command Session，也不等於 Temporal Workflow。
4. 一個 workflow 可以建立多個 pending interaction，支援多次 human-in-the-loop。
5. LIFF submit 必須先經 LineFlowIQ 驗證，再 Signal / Update Temporal。
6. `workflow_result_page` 是 Pending Interaction 的延伸型態，用於長任務結果展示。
7. 長任務應支援 workflow result token，讓使用者稍後點 Flex card 回 LIFF 看同一個 workflow。
8. Quick Reply 不適合作為長期入口；Flex button / LIFF URI 才是長任務查看進度的主要入口。
9. Token 不是權限本身，仍必須驗證 LIFF identity、LineFlowIQ user、role、permissionProfile。
10. Pending Interaction 的狀態、結果、事件必須寫入 LineFlowIQ Postgres，供後台、報表與 Agent 查詢。
