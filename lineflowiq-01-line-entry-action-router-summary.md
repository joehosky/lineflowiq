# 1. LINE 入口與 Action Router 總結  
## LineFlowIQ Architecture Unit 01

> 本文件是整體架構清單中的第 1 單元：**LINE 入口與 Action Router**。  
> 它承接「0. 先定總原則」，並作為後續「Action 類型收斂、Temporal Gateway、Pending Interaction、Workflow Catalog、Hermes Agent、資料模型、知識庫、權限審核、報表查詢」等模組的入口基礎。
>
> 本文件是架構釐清文件，不是開發優先順序文件。

---

## 0. 本單元在整體架構中的位置

整體討論項目如下：

```text
0. 先定總原則
1. LINE 入口與 Action Router       ← 本文件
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

本單元只回答一件事：

> 使用者從 LINE 官方帳號進來後，LineFlowIQ 如何識別身份、顯示正確入口、接收 Rich Menu / Flex / Quick Reply / LIFF / 文字 / 語音事件，並把事件轉成可控的 Command Session 或後端任務。

---

## 1. 核心定位

LineFlowIQ 的 LINE 官方帳號不是單純通知通道，也不是單純聊天機器人，而是企業使用者進入系統的第一入口。

LINE 入口包含：

- Rich Menu
- Flex Message
- Quick Reply
- LIFF
- LINE 文字訊息
- LINE 語音訊息
- Postback event
- Follow / join / member event
- 官方帳號預設選單
- 角色化 Rich Menu

本單元的核心原則：

> LINE 負責互動入口。  
> Action Router 負責把 LINE 事件轉成系統內部 action。  
> Command Orchestrator 負責建立 / 更新 Command Session、決定下一個 UI surface 或 handler。  
> 真正查詢、工作流、Agent、審批與資料寫入，交給後面的專責模組。

---

## 2. 四個關鍵名詞

### 2.1 Command Center Admin

Command Center Admin 是後台設定端。

它對應目前既有後台裡的：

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

它的定位是：

> 讓業主或管理員設定不同角色能看到哪些 Rich Menu、Flex、Quick Reply、LIFF、工作流、Agent Mode、資料範圍與 action。

---

### 2.2 Command Center Runtime

Command Center Runtime 是 LINE 使用者實際看到與操作的介面集合。

它不是單一頁面，而是一組 UI surface：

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

在一次 Command Session 中，使用者可能依序用到多個 UI surface。

例如：

```text
點 Rich Menu
→ 系統回 Flex Message
→ 使用者點 Flex 卡片
→ 系統回 Quick Reply
→ 使用者選群組
→ 使用者語音輸入查詢條件
→ 系統顯示確認卡
→ 使用者確認
→ 系統回結果卡
```

這些都屬於該次 Command Session 中用到的 Command Center Runtime 介面。

---

### 2.3 Command Session

Command Session 是一次明確任務的後端狀態容器。

它不是一個單一步驟，而是可以包含多次點擊、選擇、輸入、語音、確認與後端執行。

例如：

```text
Command Session：查某個 LINE 群最近一週房地產相關資訊

Step 1：使用者點 Rich Menu
Step 2：系統回 Flex Message
Step 3：使用者點「LINE 群資訊」
Step 4：系統回 Quick Reply，列出常用群組
Step 5：使用者選某個群組
Step 6：使用者語音說「查最近一週房地產相關資訊」
Step 7：系統解析 groupId、timeRange、topic
Step 8：使用者確認
Step 9：系統執行查詢
Step 10：回傳結果
```

Command Session 應保存：

- sessionType
- currentStep
- status
- user identity
- role / memberLevel / permissionProfile
- payload
- sourceScope
- allowedTools
- nextSurface
- audit context
- expiresAt

---

### 2.4 Command Orchestrator

Command Orchestrator 是協調層。

它負責：

- 根據 LINE event 找出 action definition
- 解析使用者身份與角色
- 建立或續接 Command Session
- 更新 payloadPatch
- 決定下一個 UI surface
- 決定是否進入 session handler
- 決定是否呼叫 Temporal / Hermes / Query / RAG / KG
- 寫入 interaction step 與 audit log

一句話：

> Command Center 是 UI。  
> Command Session 是 State。  
> Command Orchestrator 是 Coordinator。

---

## 3. 使用者身份綁定流程

### 3.1 為什麼需要身份綁定

同一家公司內會有不同角色：

- 客服
- 技術員
- 業務
- 主管
- 老闆
- 管理者

不同角色應看到不同 Rich Menu，能使用不同 workflow、Agent、資料查詢與報表。

因此使用者一開始必須從 LINE userId 綁定到 LineFlowIQ 的內部 user。

---

### 3.2 Visitor Rich Menu

未綁定的 LINE 使用者先看到訪客 / 預設 Rich Menu。

預設 Rich Menu 可能包含：

- 登錄
- 公司介紹
- 聯絡方式
- 客戶服務
- 官方網站

其中「登錄」是身份綁定入口。

---

### 3.3 Binding Code 流程

後台建立每個使用者時，系統產生一組唯一字碼。

流程：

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

範例 identity binding session：

```json
{
  "sessionType": "identity_binding_session",
  "status": "waiting_for_code",
  "lineUserId": "Uxxxxxxxx",
  "currentStep": "input_binding_code"
}
```

綁定成功後：

```json
{
  "sessionType": "identity_binding_session",
  "status": "completed",
  "lineUserId": "Uxxxxxxxx",
  "boundUserId": "user_001",
  "role": "technician",
  "memberLevel": "staff",
  "permissionProfileId": "perm_technician_v1",
  "richMenuProfileId": "richmenu_technician_v1"
}
```

---

### 3.4 安全檢查預留

即使初期只用唯一字碼，也建議資料模型預留：

- binding code 是否已使用
- binding code 是否過期
- 輸入錯誤次數
- 鎖定時間
- 是否允許重新綁定
- 是否限制一個 user 只能綁一個 LINE 帳號
- 管理員重置 binding code
- 綁定 / 解除綁定 audit log

---

## 4. Role-based Command Center

### 4.1 Rich Menu 是第一層角色分流

不同角色看到不同 Rich Menu：

```text
客服 Rich Menu
  - 客訴建立
  - 客戶查詢
  - FAQ
  - 今日待處理
  - 客服助理

技術員 Rich Menu
  - 維修派工
  - 回報進度
  - 查設備資料
  - 上傳照片
  - 技術助理

主管 Rich Menu
  - 待審批
  - 今日異常
  - 團隊進度
  - 報表查詢
  - 指派任務

老闆 Rich Menu
  - 營運總覽
  - 本週報表
  - 異常提醒
  - 部門狀態
  - 問 Agent
```

Rich Menu 不只是 UI，它是第一層任務入口切分。

---

### 4.2 Rich Menu 不是唯一權限

不能只靠 Rich Menu 隱藏功能，因為使用者可能透過：

- 舊 Flex 按鈕
- 被轉傳的 LIFF URL
- Quick Reply postback
- 文字指令
- 語音指令

繞過 UI。

因此必須有三層保護：

```text
第一層：Rich Menu / UI 分流
第二層：Command Session 權限檢查
第三層：Tool / Data / Workflow 權限檢查
```

---

### 4.3 Command Session 必須保存角色上下文

建議共用外殼包含：

```json
{
  "commandSessionId": "cmd_123",
  "companyId": "company_001",
  "lineUserId": "line_user_xxx",
  "userId": "user_001",
  "role": "technician",
  "memberLevel": "staff",
  "department": "field_service",
  "permissionProfileId": "perm_technician_v1",
  "richMenuProfileId": "richmenu_technician_v1",
  "sessionType": "workflow_start_session",
  "status": "active"
}
```

---

## 5. Command Center Admin 如何整合既有後台

目前既有後台的功能可以升級為 Command Center Admin。

對應關係：

| 既有功能 | 新架構定位 |
|---|---|
| 頻道管理 | LINE Channel / Bot 入口設定 |
| 圖文選單設定 | Rich Menu Surface 管理 |
| Rich Menu 區塊按鈕設定 | Entry Action 設定 |
| 卡片素材管理 | Flex Message Surface 管理 |
| Quick Reply 管理 | Quick Reply Surface 管理 |
| 按鈕動作類型 | Command Action Definition |
| 部署到 LINE | Publish / Deploy |
| 預覽 | Runtime Surface Preview |
| 會員 / 使用者管理 | Identity / Role / Binding Code 管理 |
| 角色 / 會員等級 | Permission Profile / Rich Menu Profile 管理 |

---

## 6. Command Surface

Rich Menu、Flex Message、Quick Reply、LIFF 都可以統一看成 Command Surface。

```text
Command Surface
  ├─ rich_menu
  ├─ flex_message
  ├─ quick_reply
  ├─ liff_page
  ├─ text_prompt
  ├─ confirm_card
  └─ result_card
```

每個 surface 應可設定：

- surfaceKey
- surfaceType
- displayName
- roleVisibility
- memberLevelVisibility
- permissionPolicy
- contentDefinition
- actionBindings
- enabled
- version
- publishStatus

---

## 7. Action Router 的責任

Action Router 是 LINE 入口與後端任務的轉接層。

輸入來源：

- Rich Menu postback
- Flex button postback
- Quick Reply postback
- LIFF submit
- LINE message
- LINE voice transcript
- Follow / join / member event

Action Router 負責：

1. 驗證 LINE event 與 channel
2. 找到 lineUserId / lineGroupId
3. 解析 user binding 狀態
4. 取得 role / permission context
5. 根據 postback/actionKey 找出 action definition
6. 建立或續接 Command Session
7. 套用 payloadPatch
8. 決定 nextSurface 或 handler
9. 交給 Command Orchestrator
10. 記錄 interaction step / audit log

Action Router 不負責：

- 實際查詢資料
- 執行 Temporal workflow 細節
- Hermes prompt 組合
- RAG / KG 查詢
- 複雜審批邏輯
- Business Event 投影

---

## 8. Command Action Definition

每個 Rich Menu area、Flex button、Quick Reply item、LIFF submit button 都應對應一個 Command Action Definition。

建議欄位：

```json
{
  "actionKey": "query_group_info",
  "actionType": "start_command_session",
  "sessionType": "query_session",
  "payloadPatch": {
    "queryMode": "line_group_knowledge"
  },
  "nextSurface": {
    "surfaceType": "quick_reply",
    "surfaceKey": "common_line_groups"
  },
  "permissionPolicy": {
    "roles": ["sales", "manager", "owner"]
  },
  "auditPolicy": {
    "logLevel": "standard"
  }
}
```

---

## 9. 建議 Action Type 收斂方向

Action Type 不應隨業務案例無限制膨脹。

建議保留少數底層類型：

| Action Type | 用途 |
|---|---|
| `display_surface` | 顯示 Flex / Quick Reply / Text / Result Card |
| `open_liff` | 開啟 LIFF Command Center 指定 mode |
| `start_command_session` | 建立新的 Command Session |
| `continue_command_session` | 更新目前 Command Session |
| `start_workflow_session` | 建立 workflow_start_session，後續交給 Temporal |
| `open_agent_session` | 建立 agent_workspace_session 或 Hermes 對話 |
| `signal_pending_interaction` | 回覆既有 Temporal pending interaction |
| `bind_identity` | 登錄 / 綁定 LINE user |
| `simple_reply` | 單純回覆文字 |
| `external_url` | 開啟外部網址 |

業務差異不放在 actionType，而放在：

- sessionType
- workflowKey
- agentMode
- queryMode
- payloadPatch
- nextSurface
- permissionPolicy

---

## 10. Command Session、Interaction Step、Execution Run

### 10.1 Command Session

一次使用者任務。

範例：

- 查某個 LINE 群最近一週房地產資訊
- 啟動維修申請
- 產生本週業務週報
- 完成主管審批
- 登錄 LINE 身份

### 10.2 Interaction Step

Command Session 中的每一步互動。

範例：

- 點 Rich Menu
- 點 Flex 卡片
- 選 Quick Reply
- LIFF Submit
- 語音輸入
- 文字輸入
- 確認查詢條件
- 點擊取消

### 10.3 Execution Run

某個 step 觸發後端實際執行。

範例：

- 呼叫 Azure AI Search
- 查 KG / Timeline
- 呼叫 Hermes 生成答案
- 呼叫 Temporal StartWorkflow
- Signal Temporal workflow
- 寫入 Business Event
- 產生報表草稿

---

## 11. 範例流程一：身份綁定

```text
1. 未綁定使用者看到 Visitor Rich Menu
2. 使用者點「登錄」
3. Action Router 找到 bind_identity action
4. 建立 identity_binding_session
5. 系統提示輸入字碼
6. 使用者輸入 binding code
7. Action Router 續接 identity_binding_session
8. Identity Service 驗證 code
9. 綁定 lineUserId → userId
10. 取得 role / memberLevel / permissionProfile
11. LINE Rich Menu 切換為角色選單
12. 回傳登錄成功訊息
```

---

## 12. 範例流程二：查 LINE 群資訊

```text
1. 使用者點 Rich Menu：查詢資料
2. 建立 query_session
3. 顯示 Flex：工作流資料 / LINE 群資訊 / 文件知識庫
4. 使用者選 LINE 群資訊
5. payloadPatch：queryMode = line_group_knowledge
6. 顯示 Quick Reply：最近群組 / 常用群組 / 搜尋更多
7. 使用者選某個群組
8. payloadPatch：groupId = xxx
9. 使用者語音說：查最近一週房地產相關資訊
10. Hermes Router 或輕量 NLU 解析 timeRange / topic
11. 顯示確認卡
12. 使用者確認
13. Query Handler 執行 Azure / Timeline / KG 查詢
14. Hermes 組合答案
15. 回傳結果卡
16. 寫入 query log / audit log
```

---

## 13. 範例流程三：啟動工作流

```text
1. 使用者點技術員 Rich Menu：維修回報
2. 建立 workflow_start_session
3. 顯示 LIFF 表單或語音提示
4. 使用者輸入維修內容 / 上傳照片
5. Hermes 可協助抽取欄位
6. 顯示確認卡
7. 使用者確認
8. Workflow Handler 讀取 workflowKey
9. Temporal Adapter StartWorkflow
10. 建立 pending interaction 或 task
11. 回 LINE：流程已啟動
12. 後續由 Temporal 控制流程狀態
```

---

## 14. 與後續模組的邊界

### 對 2. Action 類型收斂

本單元提出 Action Type 收斂方向，但詳細 action schema、版本化、相容策略應在第 2 單元展開。

### 對 3. Temporal Gateway / Adapter

本單元只決定什麼情況會觸發 workflow_start_session 或 signal_pending_interaction。Temporal SDK、StartWorkflow、SignalWorkflow、QueryWorkflow 封裝屬於第 3 單元。

### 對 4. Pending Interaction

本單元只接收 LINE / LIFF event。如何找到 pending task、如何 signal workflow，屬第 4 單元。

### 對 5. Workflow Catalog / Template

本單元只透過 workflowKey 指向流程。流程模板、版本、輸入 schema 屬第 5 單元。

### 對 7. Hermes Agent

本單元只定義何時進 open_agent_session 或需 NLU/語音解析。Hermes system prompt、agent mode、tool planning 屬第 7 單元。

### 對 8. Tool / Skill / Provider / Fallback

本單元只提供 role、sessionType、sourceScope、allowedTools 基礎。工具調度與 fallback 屬第 8 單元。

### 對 9. Business Event / Entity / Schema

本單元不直接投影 Business Event。由 workflow 或資料服務在後續模組處理。

### 對 10 / 11. KG / RAG

本單元只將查詢範圍切到 line_group_knowledge 或 document_knowledge。實際 KG/RAG 查詢屬第 10、11 單元。

### 對 12. 權限 / Audit

本單元會做入口權限檢查與 audit log，但審核、promotion workflow、正式發布策略屬第 12 單元。

### 對 13. 報表 / Agent Query / 圖表

本單元只負責入口與 session。報表查詢、圖表生成、Agent query DSL 屬第 13 單元。

---

## 15. 本單元的最終結論

1. LINE 官方帳號是企業入口，不只是通知通道。
2. 未綁定使用者先看到 Visitor Rich Menu。
3. 使用者透過 binding code 綁定 LINE userId 與內部 user。
4. 綁定後根據 role / memberLevel / permissionProfile 切換 Rich Menu。
5. Rich Menu、Flex、Quick Reply、LIFF、文字、語音都是 Command Center Runtime 的 UI surface。
6. 後台既有素材管理可升級為 Command Center Admin。
7. Action Router 負責將 LINE event 轉成 Command Action。
8. Command Orchestrator 負責建立 / 更新 Command Session，決定 nextSurface 或 handler。
9. 一次 Command Session 可以包含多個 Interaction Step 與 Execution Run。
10. Rich Menu 是第一層 UX 分流，但不能作為唯一權限保護。
11. Action Type 必須收斂，業務差異放在 workflowKey、agentMode、queryMode、payloadPatch、nextSurface。
12. 本單元只負責入口、身份、角色、互動與任務分流，不直接負責 Temporal、Hermes、KG/RAG、Business Event 的內部實作。
