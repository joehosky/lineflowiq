# 10. LINE 群知識抽取 / Domain Profile / KG / Timeline
## LineFlowIQ Architecture Unit 10

> 本文件是 LineFlowIQ 架構第 10 單元：**LINE 群知識抽取 / Domain Profile / KG / Timeline**。  
> 它承接第 9 單元，但兩者定位不同：第 9 是正式工作流與業務事件資料模型；第 10 是 LINE 群、文件、圖片解析與歷史對話形成的 **C Layer source-backed 營運記憶**。
>
> 本文件只討論 C Layer。  
> 不討論 B Layer 細節，不討論 C Layer 可提升為 B Layer，也不設計 C→B promotion。

---

## 0. 本單元一句話

**LineFlowIQ C Layer 不建立全公司 mega graph，而是以每個 LINE 群為單位建立獨立 kb_id / graph；每個群用 Domain Profile 定義要收集什麼、忽略什麼、如何抽取 entity / relation / event / facts，並以批次方式維護 source-backed、time-aware 的群組營運記憶。**

簡化流程：

```text
LINE 群訊息 / 文件 / 圖片解析
  ↓
依該群 Domain Profile 過濾噪音與抽取重點
  ↓
產出 C Layer 四元組：chunk / entity / relation / event
  ↓
event 可選擇性帶 facts
  ↓
一群一 kb_id，一群一 graph
  ↓
查詢端做 source-backed 問答、timeline summary、dossier、graph exploration
```

---

## 1. 第 10 單元與第 9 單元的邊界

第 9 單元處理：

```text
正式工作流資料
正式 Entity / Entity Schema
Business Event / Event Schema
Entity Detail Page
後台報表資料
Workflow Run Event
Entity Update Operation
```

第 10 單元處理：

```text
LINE 群訊息
群組歷史對話
文件 / 圖片 / 附件解析
source-backed chunk
C Layer entity / relation / event
Domain Profile
群組 KG
群組 timeline 查詢
source-backed Agent 問答
```

重要邊界：

```text
C Layer entity 不是正式 Entity master。
C Layer event 不是 Business Event。
C Layer relation 不是正式 Entity Relation。
C Layer KG 不是工作流資料模型。
C Layer timeline 是查詢端呈現，不是工作流歷程。
```

---

## 2. C Layer 的定位

C Layer 是：

> **source-backed 營運記憶。**

它回答的問題是：

```text
公司紀錄裡有沒有出現過？
在哪個 LINE 群或文件出現？
來源是什麼？
當時誰說的？
時間是什麼？
相關的人、公司、產品、案件、文件、價格、狀態有哪些？
```

C Layer 不負責回答：

```text
這是不是正式主檔？
這是不是工作流要操作的對象？
要不要建立 B Layer master entity？
要不要直接寫正式 Business Event？
```

---

## 3. 不建立全公司 Mega Graph

早期做法可能會想把所有 LINE 群合成一個大 graph，但第 10 單元定案為：

```text
每個 LINE 群 = 一個 kb_id
每個 LINE 群 = 一張獨立 graph
跨群不自動合併 entity
跨群不自動合併 relation
```

原因：

```text
不同 LINE 群語境不同
同名 entity 可能代表不同脈絡
全公司大 graph 容易被閒聊與錯誤關係污染
查詢時容易混入不相關群組資料
source-backed 解釋會變困難
```

設計：

```text
workspace/main
  ├── line_group_A → kb_id_A → graph_A
  ├── line_group_B → kb_id_B → graph_B
  └── line_group_C → kb_id_C → graph_C
```

跨群查詢應由查詢端處理：

```text
使用者選擇多個群
  ↓
Agent 分別查詢多個 kb_id
  ↓
各自取得 source-backed 結果
  ↓
LLM 在回答階段做彙整
```

---

## 4. Domain Profile

### 4.1 Domain Profile 是什麼

Domain Profile 是每個 LINE 群的 C Layer 抽取策略與查詢語境。

它定義：

```text
這個群主要討論什麼
哪些內容要保留
哪些內容要濾掉
要抽哪些 entity type
要抽哪些 relation type
要抽哪些 event type
要抽哪些 fact fields
哪些內容要標 sensitive
查詢時適合哪些回答模式
```

Domain Profile 不屬於 B Layer workflow schema，也不產生 B Layer master entity。

---

### 4.2 Domain Profile 範例：房地產群

```json
{
  "workspace_id": "main",
  "kb_id": "grp_real_estate_a",
  "line_group_id": "line_group_xxx",
  "domain_profile_key": "real_estate_profile_v1",
  "domain_type": "real_estate",
  "scope_description": "房地產物件、價格、地點、坪數、車位、進度與文件討論",
  "collect_entity_types": [
    "property",
    "building",
    "land",
    "place",
    "company",
    "person",
    "document"
  ],
  "collect_relation_types": [
    "direct_relation",
    "mentioned_together",
    "topic_membership"
  ],
  "collect_event_types": [
    "property_introduced",
    "price_mentioned",
    "price_changed",
    "parking_condition_changed",
    "status_updated",
    "document_shared",
    "meeting_scheduled"
  ],
  "collect_fact_fields": [
    "property_name",
    "location",
    "price",
    "area_size",
    "property_type",
    "parking",
    "status",
    "contact_person",
    "document_ref"
  ],
  "noise_filter": [
    "greeting",
    "thanks_only",
    "pure_acknowledgement",
    "off_topic_chat"
  ],
  "sensitive_rules": [
    "price",
    "contract",
    "personal_contact",
    "commercial_terms"
  ]
}
```

---

## 5. Source Layer：LINE 群訊息、文件、圖片解析

C Layer 來源包含：

```text
LINE 群文字訊息
LINE 群語音轉文字
圖片 OCR / 圖片解析
PDF / Office 文件解析
名片
報價 / 合約討論
案件進度
會議討論
產品問題與解法
附件解析文字
```

低價值內容預設濾掉：

```text
問候
寒暄
單純附和
純感謝
無上下文閒聊
與 Domain Profile 無關的聊天
```

保留內容：

```text
名片
文件
產品
公司
人
案子
土地
會議
報價
問題
解法
進度
決策
附件解析
價格 / 狀態 / 條件變化
```

---

## 6. C Layer 四元組

C Layer 抽取成品維持四種陣列：

```text
chunk
entity
relation
event
```

不新增第五種 artifact。  
`facts` 若需要，放在 `event.facts` optional 欄位。

整體形狀：

```json
{
  "workspace_id": "main",
  "kb_id": "grp_real_estate_a",
  "line_group_id": "line_group_xxx",
  "domain_profile_key": "real_estate_profile_v1",
  "chunks": [],
  "entities": [],
  "relations": [],
  "events": []
}
```

---

## 7. chunk：原始來源與檢索底料

chunk 是原始訊息或解析內容，是所有 C Layer 資料的 provenance 根。

必要欄位：

```text
source_id
occurred_at
speaker
kind
content
sensitive
```

範例：

```json
{
  "source_id": "msg_20260618_001",
  "occurred_at": "2026-06-18 09:12:00",
  "speaker": "王先生",
  "kind": "line_text",
  "content": "A 物件現在 800 萬，含一個車位。",
  "sensitive": true
}
```

規則：

```text
chunk 要保留原文或解析文字
source_id 不可空
occurred_at 是後續 timeline 的基礎
sensitive 是布林 true / false
去重依 stable source identity，不只依文字
```

---

## 8. entity：source-backed node

entity 是來源中提到的人、公司、產品、物件、文件、地點、案件等。

必要欄位：

```text
entity_name
entity_type
aliases
description
source_ids
```

範例：

```json
{
  "entity_name": "A 物件",
  "entity_type": "property",
  "aliases": ["A案", "A房子"],
  "description": "來源紀錄中多次提到的房地產物件。",
  "source_ids": ["msg_20260618_001"]
}
```

規則：

```text
entity 必須 source-backed
entity 不是正式 master entity
entity description 不主張真實世界事實，只描述來源紀錄
同群內可 dedup
跨群不自動合併
```

---

## 9. relation：source-backed edge

relation 是 entity 之間有來源支撐的關係。

必要欄位：

```text
src
tgt
relation_type
description
weight
source_ids
```

relation_type 建議：

```text
direct_relation
mentioned_together
topic_membership
```

重要規則：

```text
不可把單純共現當成 direct_relation
每條 relation 必須 source-backed
src / tgt 必須能解析回現存 entity
relation 不是正式業務 Entity Relation
```

範例：

```json
{
  "src": "A 物件",
  "tgt": "王先生",
  "relation_type": "direct_relation",
  "description": "來源紀錄顯示王先生被提及為 A 物件相關聯絡人。",
  "weight": 0.8,
  "source_ids": ["msg_20260618_001"]
}
```

---

## 10. event：time-aware timeline 摘要

event 是把來源濃縮成一件帶時間的摘要事件。

必要欄位：

```text
occurred_at
summary
source_id
entities
```

範例：

```json
{
  "occurred_at": "2026-06-18 09:12:00",
  "summary": "來源紀錄提到 A 物件售價調整為 800 萬，並附贈車位。",
  "source_id": "msg_20260618_001",
  "entities": ["A 物件"]
}
```

規則：

```text
event 是 C Layer timeline 摘要
event 不是 Business Event
event 必須 source-backed
event.entities 必須能解析回現存 entity
event 可用於查詢端 timeline summary
```

---

## 11. event.facts：可選的 time-aware facts

### 11.1 為什麼需要 facts

只靠 `event.summary` 可以做 timeline，但對「價格、狀態、條件、進度」這種會變動的資訊，查詢端如果要穩定比較變化，最好有更結構化的 facts。

例如：

```text
三個月前 A 物件售價 1000 萬
今天 A 物件售價 800 萬，附車位
```

若只靠一般 RAG，可能會打亂時間順序。  
若有 `event.facts`，查詢端可以依 `occurred_at` 排序，再依 `field_key` 比對。

---

### 11.2 facts 放在 event 裡

不新增第五種 artifact。

```text
event.facts = optional
只針對 Domain Profile 的 collect_fact_fields 抽取
facts 必須 source-backed
facts 不是 B Layer schema
facts 不等於 Business Event
```

範例：

```json
{
  "occurred_at": "2026-06-18 09:12:00",
  "summary": "A 物件售價調整為 800 萬，並附贈車位。",
  "source_id": "msg_20260618_001",
  "entities": ["A 物件"],
  "facts": [
    {
      "entity": "A 物件",
      "field_key": "price",
      "value": 800,
      "unit": "萬",
      "value_type": "number",
      "source_id": "msg_20260618_001"
    },
    {
      "entity": "A 物件",
      "field_key": "parking",
      "value": "included",
      "value_type": "enum",
      "source_id": "msg_20260618_001"
    }
  ]
}
```

---

## 12. KG 與 Timeline 的分工

### 12.1 KG 適合表示較穩定的關係

例如房地產群：

```text
A 物件 → 位於 → 台中市
A 物件 → 類型 → 透天
A 物件 → 相關文件 → 出售說明 PDF
A 物件 → 聯絡窗口 → 王先生
```

### 12.2 Timeline 適合表示會變動的資訊

```text
2026-03-10：A 物件售價 1000 萬
2026-04-02：A 物件有人詢問
2026-05-18：A 物件價格可談
2026-06-18：A 物件售價 800 萬，附車位
```

定案：

```text
KG 負責 entity / relation。
Timeline 負責 occurred_at 排序的 source-backed event / facts。
價格、狀態、進度、條件變化不應只做成靜態 graph edge。
```

---

## 13. 更新策略：每日批次增量更新

C Layer 不需要每則 LINE 訊息即時更新 graph。

預設：

```text
每日凌晨批次更新
每群獨立更新
增量 append
群內 dedup
必要時局部 re-point
QA Gate 後再匯入 / 更新查詢索引
```

流程：

```text
昨天已抽取的 graph
  ↓
今日新增 LINE messages / files / image parse
  ↓
依 Domain Profile 抽新增 chunks / entities / relations / events
  ↓
同群內 dedup
  ↓
修正 relation.src/tgt 與 event.entities
  ↓
QA Gate
  ↓
更新該群 kb_id
```

不做：

```text
每則訊息即時改 graph
每天重建全公司大 graph
跨群 entity 自動合併
未 QA 就更新查詢資料
```

---

## 14. 查詢端行為

抽取端只產 C Layer 四元組。  
以下是查詢端行為：

```text
timeline summary
dossier
graph exploration
Agent source-backed Q&A
多群查詢彙整
敏感資訊遮罩
漸進揭露
查無回覆
```

例如查詢：

```text
A 物件這幾個月有什麼變化？
```

查詢端應該：

```text
找到 A 物件 entity
  ↓
查該 entity 相關 events / facts / chunks
  ↓
依 occurred_at ASC 排序
  ↓
抽出 price / status / parking 等欄位變化
  ↓
輸出時間順序與來源摘要
```

回答方式：

```text
A 物件變化紀錄：

1. 2026-03-10
   來源紀錄提到售價為 1000 萬。

2. 2026-06-18
   來源紀錄提到售價調整為 800 萬，並新增附贈車位。

目前依最近一次來源紀錄，A 物件最新提到的條件是 800 萬 + 車位。
```

---

## 15. sensitive 與查詢端遮罩

C Layer 抽取時只做：

```text
chunk.sensitive = true / false
```

敏感內容包括：

```text
報價
商務條件
經銷關係
名片聯絡資訊
個資
醫療 / 照護紀錄
合約
帳號 / 金流
```

查詢端再依 `sensitive` 做：

```text
無主詞先 clarify
有主詞只摘要
不 bulk reveal
不 export-all
高敏感內容 review_required
```

---

## 16. QA Gate

灌庫或更新查詢索引前，必須檢查：

```text
chunk 有非空 source_id
chunk 五欄齊全
sensitive 是布林
entity.source_ids 回指現存 chunk
relation.source_ids 回指現存 chunk
event.source_id 回指現存 chunk
relation.src / relation.tgt 可解析回現存 entity
event.entities 可解析回現存 entity
dedup 後沒有 dangling
沒有虛構來源
查無不可用 inference 補答案
```

Stop-line：

```text
缺 source_id
dangling entity / relation / event
跨群自動合併
sensitive 漏標
大量來源被壓成不可回查摘要
未 QA 就灌庫
需要改 production code 才能導入新群
```

---

## 17. Obsidian / LLM Wiki 概念參考

Obsidian 的概念啟發：

```text
notes
wikilinks
backlinks
graph view
local knowledge base
```

對 LineFlowIQ 的啟發：

```text
C Layer 可以像一個 source-backed、群組級的營運記憶 vault。
但 LineFlowIQ 不依賴人工手動筆記，而是由 LINE 群來源自動抽取、保留 provenance、可查來源、可審核。
```

LLM Wiki 的概念啟發：

```text
把來源資料整理成持久、互相連結、可被 Agent 查詢與沿連結閱讀的知識結構。
```

對 LineFlowIQ 的啟發：

```text
C Layer 不只是 chunk search。
它可以往 source-backed LLM Wiki 方向演進：
  chunk = 原始來源
  entity = wiki node 候選
  relation = link / edge
  event = time-aware source-backed summary
  query side = search / read / follow links / timeline / dossier
```

但第 10 單元定案仍是：

```text
抽取 artifact 只有 chunk / entity / relation / event。
Obsidian / LLM Wiki 是概念參考，不等於第一版要做完整 wiki 系統。
```

---

## 18. 本單元不做的事

第 10 單元不做：

```text
不建立全公司 mega graph
不跨群自動合併 entity
不把 C Layer entity 當正式 master entity
不把 C Layer event 當 Business Event
不做 C→B promotion
不即時每則訊息更新 graph
不把 timeline / dossier 做成抽取 artifact
不把閒聊全部抽進 graph
不把沒有來源的推論寫入 C Layer
```

---

## 19. 本單元最終結論

1. C Layer 是 source-backed 營運記憶。
2. 第 10 單元只處理 LINE 群、文件、圖片解析與歷史對話記憶。
3. 每個 LINE 群一個 kb_id，一張獨立 graph。
4. 跨群不自動合併 entity。
5. Domain Profile 是每群的抽取策略與查詢語境。
6. Domain Profile 定義 collect_entity_types、collect_relation_types、collect_event_types、collect_fact_fields、noise_filter、sensitive_rules。
7. C Layer 抽取 artifact 維持 chunk / entity / relation / event 四元組。
8. chunk 是 source provenance 根。
9. entity 是 source-backed node，不是正式 master entity。
10. relation 是 source-backed edge，不可把共現硬說成 direct_relation。
11. event 是 time-aware timeline 摘要，不是 Business Event。
12. `event.facts` 是 optional，用於結構化保存 Domain Profile 指定的可變事實。
13. KG 負責 entity / relation；Timeline 負責 time-aware event / facts。
14. 價格、狀態、條件、進度變化不能覆蓋，只能依 source-backed occurred_at 保留歷史。
15. 預設每日批次增量更新，不做每則訊息即時更新。
16. timeline / dossier / graph exploration / Agent 問答都是查詢端行為。
17. sensitive 由 chunk 布林標記，遮罩與漸進揭露由查詢端處理。
18. QA Gate 必須檢查 source_id、dangling、dedup、sensitive、無虛構。
19. Obsidian / LLM Wiki 只作為概念參考，不改變 C Layer 四元組契約。
