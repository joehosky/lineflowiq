# 2. Action 類型收斂  
## LineFlowIQ Architecture Unit 02

> 本文件是整體架構清單中的第 2 單元：**Action 類型收斂**。  
> 它承接「1. LINE 入口與 Action Router」，用來定義 Rich Menu、Flex Message、Quick Reply、LIFF、文字與語音事件觸發後，後台按鈕動作應該如何被整理成穩定、可維護、可擴充的 Command Action Definition。
>
> 本文件是架構釐清文件，不是開發優先順序文件。

---

## 0. 本單元在整體架構中的位置

整體討論項目如下：

```text
0. 先定總原則
1. LINE 入口與 Action Router
2. Action 類型收斂                 ← 本文件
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

> 後台 Rich Menu、Flex、Quick Reply、LIFF 按鈕裡的「動作類型」要怎麼設計，才能讓業主好操作、讓工程底層穩定，並避免每增加一個業務場景就新增一種 actionType。

---

## 1. 核心結論

Action Type 必須少，Action Template 必須好懂，Action Config 必須完整。

```text
業主看到：這個按鈕要做什麼？
系統轉換：Action Template
底層儲存：Command Action Definition
Action Router 執行：標準 actionType + config
```

最重要的原則：

> **Action 不直接代表業務功能，而是代表平台操作意圖。**  
> 業務差異必須放在 `sessionType`、`workflowKey`、`agentMode`、`queryMode`、`payloadPatch`、`nextSurface`、`permissionPolicy` 裡。

因此不應該做：

```text
actionType = repair_request
actionType = customer_complaint
actionType = inventory_report
actionType = anti_counterfeit_scan
actionType = query_line_group
actionType = generate_report
```

而應該做：

```json
{
  "actionType": "start_session",
  "sessionType": "workflow_start_session",
  "workflowKey": "repair_request"
}
```

或：

```json
{
  "actionType": "start_session",
  "sessionType": "query_session",
  "payloadPatch": {
    "queryMode": "line_group_knowledge"
  }
}
```

---

## 2. 為什麼 Action Type 要收斂

如果每個業務場景都變成一個 actionType，系統會出現幾個問題：

- Action Router 會變成大量 if-else。
- 每新增業務案例都要改程式。
- 後台 dropdown 會越來越長。
- 業主無法理解每個動作差異。
- 權限、audit、payload、next step 難以統一。
- Temporal、Hermes、RAG、KG、Business Event 的入口會混在一起。
- 產品會從平台變成客製專案集合。

因此 Action Type 應該代表平台能力，而不是業務名稱。

---

## 3. 三層設計

### 3.1 業主操作層：Action Template

業主不要直接選底層 actionType，而是選「使用目的」。

例如：

- 顯示卡片
- 顯示快速回覆
- 開啟網頁
- 開啟 LIFF 頁面 / 表單
- 連到 AI 助理
- 回覆一段文字
- 查詢資料
- 啟動工作流
- 處理待辦 / 審批

這些是 Action Template，負責降低業主操作難度。

---

### 3.2 系統設定層：Action Form / Action Config

業主選完 Action Template 後，系統依模板顯示少量必要欄位。

例如「查詢資料」只需要：

- 按鈕文字
- 查詢來源
- 下一步畫面
- 可使用角色

例如「啟動工作流」只需要：

- 按鈕文字
- 工作流範本
- 資料填寫方式
- 可使用角色

其他進階欄位預設隱藏。

---

### 3.3 底層執行層：Command Action Definition

底層統一存成標準結構。

```json
{
  "actionKey": "richmenu_query_group",
  "actionType": "start_session",
  "label": "查詢 LINE 群資訊",
  "displayText": "查詢 LINE 群資訊",
  "config": {
    "sessionType": "query_session",
    "payloadPatch": {
      "queryMode": "line_group_knowledge"
    },
    "nextSurface": {
      "surfaceType": "quick_reply",
      "surfaceKey": "common_line_groups"
    }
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

## 4. 最終建議的底層 Action Type

建議底層 actionType 收斂為 9 種：

| Action Type | 用途 |
|---|---|
| `display_surface` | 顯示 Flex、Quick Reply、文字提示、確認卡、結果卡 |
| `open_liff` | 開啟 LineFlowIQ 內部 LIFF 頁面或 Command Center mode |
| `open_url` | 開啟外部網址 |
| `start_session` | 建立新的 Command Session |
| `update_session` | 更新目前 Command Session 的 payload 或 currentStep |
| `execute_session` | 執行目前 Command Session 對應的 handler |
| `signal_pending` | 回覆既有 Pending Interaction 或 Temporal 等待中的 workflow |
| `simple_reply` | 單純回覆文字 |
| `cancel_session` | 取消、結束或返回目前 Command Session |

> 注意：AI 助理不一定需要獨立成底層 actionType。  
> 一般可由 Action Template「AI 助理」轉成：
>
> ```json
> {
>   "actionType": "start_session",
>   "sessionType": "agent_workspace_session",
>   "agentMode": "customer_support"
> }
> ```

---

## 5. 後台給業主看的名稱

底層 actionType 不應直接暴露給一般業主。

業主看到的名稱建議是：

| 業主看到 | 底層 actionType |
|---|---|
| 顯示卡片 | `display_surface` |
| 顯示快速回覆 | `display_surface` |
| 開啟網頁 | `open_url` |
| 開啟 LIFF 頁面 / 表單 | `open_liff` |
| 連到 AI 助理 | `start_session` + `agent_workspace_session` |
| 回覆一段文字 | `simple_reply` |
| 查詢資料 | `start_session` + `query_session` |
| 啟動工作流 | `start_session` + `workflow_start_session` |
| 更新目前任務 | `update_session` |
| 確認執行 | `execute_session` |
| 回覆流程等待 | `signal_pending` |
| 取消 / 返回 | `cancel_session` |
| 進階動作 | 依管理員權限顯示底層設定 |

---

## 6. 移除或改名「觸發 Postback」

目前後台有「觸發 Postback」這個選項，但未來不建議讓業主看到這個技術詞。

原因：

- Postback 是 LINE 的事件形式，不是 LineFlowIQ 的業務動作。
- 業主不應該思考 postback data。
- 應由 Action Router 接收 LINE postback，再找出對應的 Command Action Definition。

建議改名：

```text
自訂動作
進階動作
更新任務狀態
```

其中「進階動作」只給管理員或技術顧問使用。

---

## 7. 不同 Action Type 的 UI 欄位

### 7.1 `display_surface`：顯示介面素材

對應業主名稱：

- 顯示卡片
- 顯示快速回覆
- 顯示文字提示
- 顯示確認卡
- 顯示結果卡

簡易欄位：

- 按鈕文字
- 介面類型
- 選擇素材
- 顯示文字

進階欄位：

- nextSurface
- 是否建立 session
- 可使用角色
- auditPolicy

底層範例：

```json
{
  "actionType": "display_surface",
  "nextSurface": {
    "surfaceType": "quick_reply",
    "surfaceKey": "common_line_groups"
  },
  "displayText": "請選擇常用群組"
}
```

---

### 7.2 `open_liff`：開啟 LIFF 頁面

簡易欄位：

- 按鈕文字
- LIFF 頁面
- LIFF 模式
- 是否帶入目前任務

常見模式：

- 查詢工作流資料
- 查詢 LINE 群資訊
- 查詢文件知識庫
- 啟動工作流
- 填寫表單
- 報表條件設定
- 工作流草稿設計

底層範例：

```json
{
  "actionType": "open_liff",
  "liffMode": "query_group",
  "params": {
    "sessionId": "current"
  }
}
```

---

### 7.3 `open_url`：開啟外部網址

簡易欄位：

- 按鈕文字
- 網址

底層範例：

```json
{
  "actionType": "open_url",
  "url": "https://www.ltpasolution.com/home-tw.html"
}
```

---

### 7.4 `start_session`：開始一個任務

業主不應看到 `start_session` 這個技術詞。  
建議用模板包裝：

- 查詢資料
- 啟動工作流
- AI 助理任務
- 填寫表單
- 待辦 / 審批
- 身份綁定

#### 查詢資料模板

簡易欄位：

- 按鈕文字
- 查詢來源
  - 工作流資料
  - LINE 群資訊
  - 文件知識庫
- 下一步
  - 顯示常用項目
  - 開啟 LIFF 搜尋
  - 直接詢問條件
- 可使用角色

底層範例：

```json
{
  "actionType": "start_session",
  "sessionType": "query_session",
  "payloadPatch": {
    "queryMode": "line_group_knowledge"
  },
  "nextSurface": {
    "surfaceType": "quick_reply",
    "surfaceKey": "common_line_groups"
  }
}
```

#### 啟動工作流模板

簡易欄位：

- 按鈕文字
- 工作流範本
- 資料填寫方式
  - LIFF 表單
  - 語音回報
  - Quick Reply
- 下一步畫面
- 可使用角色

底層範例：

```json
{
  "actionType": "start_session",
  "sessionType": "workflow_start_session",
  "workflowKey": "repair_report"
}
```

#### AI 助理模板

簡易欄位：

- 按鈕文字
- AI 助理
- 任務模式
  - 問答
  - 客服協助
  - 技術協助
  - 報表整理
  - 文件生成
  - 企劃發想
- 開場文字
- 可使用角色

底層範例：

```json
{
  "actionType": "start_session",
  "sessionType": "agent_workspace_session",
  "agentMode": "customer_support",
  "initialPrompt": "您好，我有問題想要請教"
}
```

---

### 7.5 `update_session`：更新目前任務

通常不給一般業主直接設定。  
適合 Quick Reply、Flex 中間步驟、LIFF submit 使用。

簡易名稱可改成：

- 選擇下一步
- 記錄使用者選擇
- 更新目前任務

簡易欄位：

- 按鈕文字
- 更新內容
- 下一步畫面

進階欄位：

- allowedSessionTypes
- payloadPatch
- nextSurface
- currentStep

底層範例：

```json
{
  "actionType": "update_session",
  "allowedSessionTypes": ["query_session"],
  "payloadPatch": {
    "timeRange": "last_7_days"
  },
  "nextSurface": {
    "surfaceType": "confirm_card",
    "surfaceKey": "confirm_group_query"
  }
}
```

---

### 7.6 `execute_session`：確認執行

通常用於確認卡上的「確認查詢」、「送出」、「開始生成」、「確認啟動」。

簡易欄位：

- 按鈕文字
- 執行中提示文字
- 完成後顯示方式
- 失敗時顯示方式

底層範例：

```json
{
  "actionType": "execute_session",
  "allowedSessionTypes": ["query_session"],
  "confirmRequired": true,
  "loadingMessage": "正在查詢資料，請稍候..."
}
```

---

### 7.7 `signal_pending`：回覆流程等待

通常不給一般業主直接使用。  
主要用於主管審批、流程補資料、Temporal pending interaction。

簡易名稱：

- 回覆待辦
- 送出審批結果
- 補充流程資料

簡易欄位：

- 按鈕文字
- 決策值
  - 同意
  - 拒絕
  - 要求修改
- 完成後回覆文字

底層範例：

```json
{
  "actionType": "signal_pending",
  "signalName": "approval_submitted",
  "payloadPatch": {
    "decision": "approve"
  }
}
```

---

### 7.8 `simple_reply`：回覆一段文字

簡易欄位：

- 按鈕文字
- 回覆訊息文字
- 是否結束目前 session

底層範例：

```json
{
  "actionType": "simple_reply",
  "displayText": "我要算八字",
  "message": "請輸入您的出生年月日與時間。"
}
```

---

### 7.9 `cancel_session`：取消 / 返回

簡易欄位：

- 按鈕文字
- 取消後顯示文字
- 返回哪個畫面

底層範例：

```json
{
  "actionType": "cancel_session",
  "reason": "user_cancelled",
  "nextSurface": {
    "surfaceType": "text_prompt",
    "surfaceKey": "session_cancelled"
  }
}
```

---

## 8. 後台 UX 原則

這是本單元最重要的產品原則：

> **業主不應該理解 Action Type。  
> 業主只需要選「這個按鈕要達成什麼目的」。**

### 8.1 一般業主只看簡易欄位

一般業主每個動作最多只看到：

1. 按鈕文字
2. 要做什麼
3. 要選哪個素材 / 表單 / AI / 工作流
4. 哪些角色可看到
5. 儲存

不應該直接看到：

- actionType
- sessionType
- payloadPatch
- nextSurface
- allowedSessionTypes
- auditPolicy
- JSON

---

### 8.2 進階欄位預設隱藏

進階設定只給系統管理員、技術顧問或內部人員使用。

進階可包含：

- sessionType
- payloadPatch
- nextSurface
- allowedSessionTypes
- permissionPolicy
- auditPolicy
- JSON Preview

---

### 8.3 使用目的優先於技術分類

後台不要先問：

```text
請選 actionType
```

而是先問：

```text
這個按鈕要做什麼？
```

例如：

- 顯示一張卡片
- 讓使用者選下一步
- 開啟表單
- 讓使用者問 AI
- 查詢資料
- 啟動某個流程

---

## 9. 不同 Surface 可用的 Action 應不同

不要每個地方都顯示所有動作。

### 9.1 Rich Menu 區域

適合：

- 顯示卡片
- 顯示快速回覆
- 開啟網址
- 開啟 LIFF 頁面
- AI 助理
- 查詢資料
- 啟動工作流
- 回覆文字

不適合：

- update_session
- execute_session
- signal_pending

因為 Rich Menu 通常是入口，不是任務中間步驟。

---

### 9.2 Flex Button

適合：

- 顯示快速回覆
- 開啟網址
- 開啟 LIFF 頁面
- AI 助理
- 查詢資料
- 啟動工作流
- 更新目前任務
- 確認執行

---

### 9.3 Quick Reply Button

適合：

- 更新目前任務
- 確認執行
- 取消 / 返回
- 回覆文字
- 回覆流程等待

例如：

```text
[最近一週] → update_session
[確認查詢] → execute_session
[取消] → cancel_session
[同意審批] → signal_pending
```

---

### 9.4 LIFF Submit Button

適合：

- update_session
- execute_session
- start_session
- signal_pending
- cancel_session

---

## 10. 範例：查詢 LINE 群資訊

業主在後台看到：

```text
動作目的：查詢資料
按鈕文字：查詢 LINE 群資訊
查詢來源：LINE 群資訊
下一步：顯示常用 LINE 群
可使用角色：業務、主管、老闆
```

底層存：

```json
{
  "actionKey": "richmenu_query_line_group",
  "actionType": "start_session",
  "label": "查詢 LINE 群資訊",
  "config": {
    "sessionType": "query_session",
    "payloadPatch": {
      "queryMode": "line_group_knowledge"
    },
    "nextSurface": {
      "surfaceType": "quick_reply",
      "surfaceKey": "common_line_groups"
    }
  },
  "permissionPolicy": {
    "roles": ["sales", "manager", "owner"]
  }
}
```

Runtime 流程：

```text
使用者點「查詢 LINE 群資訊」
  ↓
Action Router 找到 actionKey
  ↓
Command Orchestrator 建立 query_session
  ↓
payload.queryMode = line_group_knowledge
  ↓
顯示常用 LINE 群 Quick Reply
```

---

## 11. 範例：啟動維修回報工作流

業主在後台看到：

```text
動作目的：啟動工作流
按鈕文字：維修回報
工作流範本：維修回報
填寫方式：LIFF 表單
可使用角色：技術員、主管
```

底層存：

```json
{
  "actionKey": "richmenu_start_repair_report",
  "actionType": "start_session",
  "label": "維修回報",
  "config": {
    "sessionType": "workflow_start_session",
    "workflowKey": "repair_report",
    "inputMode": "liff_form",
    "nextSurface": {
      "surfaceType": "liff_page",
      "surfaceKey": "workflow_repair_report_form"
    }
  },
  "permissionPolicy": {
    "roles": ["technician", "manager"]
  }
}
```

Runtime 流程：

```text
使用者點「維修回報」
  ↓
建立 workflow_start_session
  ↓
開啟維修回報 LIFF 表單
  ↓
使用者送出
  ↓
execute_session
  ↓
Workflow Handler 呼叫 Temporal Adapter
```

---

## 12. 範例：AI 助理

業主在後台看到：

```text
動作目的：AI 助理
按鈕文字：客服助理
AI 助理：客服助理
開場文字：您好，我有問題想要請教
可使用角色：客服、主管
```

底層存：

```json
{
  "actionKey": "richmenu_customer_support_agent",
  "actionType": "start_session",
  "label": "客服助理",
  "config": {
    "sessionType": "agent_workspace_session",
    "agentMode": "customer_support",
    "agentId": "customer_support_agent",
    "initialPrompt": "您好，我有問題想要請教"
  },
  "permissionPolicy": {
    "roles": ["customer_service", "manager"]
  }
}
```

Runtime 流程：

```text
使用者點「客服助理」
  ↓
建立 agent_workspace_session
  ↓
Hermes Agent Gateway 取得 agentMode / role / allowedTools
  ↓
進入客服助理對話
```

---

## 13. 權限與角色

Action Definition 必須支援 permissionPolicy。

至少包含：

- role
- memberLevel
- department
- permissionProfileId
- visible / executable
- 是否需要審核
- 是否需要 audit

範例：

```json
{
  "permissionPolicy": {
    "roles": ["manager", "owner"],
    "memberLevels": ["manager", "admin"],
    "executable": true,
    "visible": true
  }
}
```

注意：

> UI 隱藏不是權限。  
> 即使使用者看不到某個按鈕，Action Router 與 Handler 仍必須檢查 permissionPolicy。

---

## 14. Audit 原則

所有有狀態變更的 Action 都應記錄 audit。

特別是：

- start_session
- update_session
- execute_session
- signal_pending
- cancel_session
- open_liff
- open_url

Audit 建議記錄：

- actionKey
- actionType
- userId
- lineUserId
- role
- sourceSurface
- sourceComponent
- commandSessionId
- payloadPatch
- result
- error
- timestamp

---

## 15. 與其他模組的邊界

### 對 1. LINE 入口與 Action Router

本單元定義 Action Router 執行時會讀取的 Command Action Definition。

### 對 3. Temporal Gateway / Adapter

`start_session + workflow_start_session` 後續會交給 Workflow Handler，再由 Temporal Adapter 啟動 workflow。

`signal_pending` 後續會呼叫 Temporal Signal / Update。

### 對 4. Pending Interaction

`signal_pending` 是 Pending Interaction 的主要入口動作。

### 對 5. Workflow Catalog / Template

Action Definition 不保存完整 workflow 邏輯，只保存 `workflowKey` / `workflowVersion` 參照。

### 對 7. Hermes Agent

AI 助理與 Agent Workspace 由 `start_session + agent_workspace_session + agentMode` 進入 Hermes Gateway。

### 對 8. Tool / Skill / Provider / Fallback

Action Definition 只決定進入哪個 session 與初始 scope。真正 allowedTools、fallback、provider 選擇由 Hermes / Tool Router 負責。

### 對 9. Business Event / Entity / Schema

Action 不直接投影 Business Event。真正資料寫入由 workflow、handler 或 data service 負責。

### 對 12. 權限、審核、Audit

Action Definition 要保存 permissionPolicy 與 auditPolicy，但審核流程、promotion workflow、發布治理由第 12 單元定義。

---

## 16. 待確認項目

目前大方向已定。後續可再確認的細節：

1. 是否保留「進階動作」給技術管理員使用。
2. `open_liff` 與 `open_url` 在 UI 上是否分成「開啟表單 / 開啟網頁」兩種名稱。
3. `AI 助理` 是否永遠映射成 `start_session + agent_workspace_session`，或某些單純問答可直接進 Hermes。
4. `cancel_session` 是否支援「回上一層」與「完全取消」兩種模式。
5. 每個 surface 可用 action template 的清單要不要由後台設定。
6. Action Definition 是否要做版本化與發布流程。
7. 一般業主、管理者、技術管理員的後台可見欄位差異。

---

## 17. 本單元最終結論

1. Action Type 是底層平台規格，不應直接暴露給一般業主。
2. 業主應該透過 Action Template / 使用目的設定按鈕。
3. 底層 actionType 建議收斂成 9 種。
4. 不應再讓業主看到「觸發 Postback」這種技術詞。
5. 每個 actionType 都必須有自己的 action config form。
6. 一般業主每次只看少量必要欄位。
7. 進階欄位、JSON、payloadPatch、nextSurface、sessionType 預設隱藏。
8. 不同 surface 應限制可用 action template，避免業主誤用。
9. 業務差異放在 workflowKey、agentMode、queryMode、payloadPatch、nextSurface。
10. Action Definition 是後續 Temporal、Hermes、Pending Interaction、RAG/KG、Audit 的共同入口規格。
