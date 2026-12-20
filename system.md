# System Design

`realtime_map_notice` 採用微服務架構，將高頻位置更新、事件處理與即時通知拆成不同服務，方便展示 Kubernetes 的擴展與容錯能力。

## 核心問題

這個系統的技術挑戰有兩個：

- 持續不斷的座標更新：大量使用者每秒上傳 GPS 位置。
- 瞬間的區域推播：事件發生後，需要快速找出 500 公尺內使用者並通知。
- 地圖畫面更新：使用者位置、事件 marker、通知位置需要在前端保持同步。

因此系統不適合每次都把即時座標寫入傳統關聯式資料庫。初步設計使用 Redis GEO 儲存目前位置，讓後端可以快速執行附近查詢。

即時性、地圖地點更新、容量規劃與瓶頸分析都整合在本文件中。

## 架構圖

```mermaid
flowchart LR
    App["Web App - Browser Geolocation and Map UI"] -->|"POST /locations"| Location["Location Service"]
    Location -->|"GEOADD"| RedisGeo["Redis GEO"]
    App -->|"POST /events"| Event["Event Service"]
    Event -->|"POST /moderate"| AI["AI Service - 內容審核"]
    Event -->|"GEOSEARCH 500m"| RedisGeo
    Event -->|"POST /notify user_id"| Notify["Notification Service"]
    Notify -->|"PUBLISH user channel"| RedisPubSub["Redis Pub/Sub"]
    RedisPubSub -->|"SUBSCRIBE user channel"| Notify
    Notify -->|"WebSocket"| App
```

架構分成三條主要路徑：

- 位置更新：Web App 定期把座標送到 Location Service，Location Service 更新 Redis GEO。
- 事件通知：Web App 發布事件，Event Service 查詢 500 公尺內使用者，再由 Notification Service 推播。
- 地圖更新：Web App 收到 GPS 或 WebSocket 訊息後，更新使用者 marker、事件 marker 與通知 Banner。

Redis GEO 與 Redis Pub/Sub 可以是同一個 Redis instance，但在架構圖中分開表示，方便說明不同資料結構與用途。

## 服務邊界

| 服務 | 負責 | 不負責 |
|------|------|--------|
| Web App | 地圖、定位、事件表單、通知展示 | 直接查 Redis、K8s 操作 |
| Location Service | 接收座標、更新 Redis GEO、附近查詢 | 事件建立、通知推播 |
| Event Service | 事件建立、事件查詢、通知觸發 | WebSocket 連線管理、使用者 GEO 查詢 |
| AI Service | 事件內容審核（垃圾訊息偵測） | 事件儲存、頻率限制、通知推播 |
| Notification Service | WebSocket、Redis Pub/Sub、附近 GEO 查詢、指定使用者通知 | 事件資料長期儲存 |
| Redis | 即時位置、last_seen、Pub/Sub channel | 長期報表、正式使用者資料 |

## 系統元件

Web App:

- 使用瀏覽器前端框架建立介面。
- 使用地圖元件顯示校園地圖、使用者定位與事件插旗。
- 使用 browser Geolocation API 的 `watchPosition()` 持續取得移動中的位置。
- 更新地圖上的使用者圖釘與位置，並定期上傳最新座標。
- 透過 WebSocket 接收附近事件通知。
- 需要處理定位被拒絕、API 失敗、WebSocket 斷線重連與空狀態。

Location Service:

- 接收 `POST /locations`。
- 將使用者目前座標寫入 Redis GEO。
- 是主要高併發入口，也是 HPA 自動擴展展示對象。
- 不負責長期保存歷史軌跡，主要保存「目前位置」。

Event Service:

- 接收 `POST /events`。
- 使用事件座標查詢半徑內使用者。
- 呼叫 Notification Service 發送通知。
- 是區域推播的主要商業邏輯位置。

Notification Service:

- 維護 WebSocket 連線。
- 接收指定 user_id 的通知請求。
- 使用 Redis Pub/Sub 支援多副本推播。
- 需要在未來補上心跳、重連配合與離線通知策略。

Redis:

- 使用 GEOADD 儲存使用者目前位置。
- 使用 GEOSEARCH 查詢指定座標附近使用者。
- 使用 Pub/Sub 協助 Notification Service 多副本同步通知。
- Demo 階段可接受資料暫存在記憶體；正式產品需規劃資料持久化與備份。

Kubernetes:

- 使用 Deployment 管理每個微服務。
- 使用 Service 提供穩定內部網路入口。
- 使用 HPA 讓 Location Service 依 CPU 自動擴展。
- 使用多副本 Notification Service 展示容錯。

## API Contract

### `POST /locations`

用途：Web App 定期上傳使用者最新位置；座標由瀏覽器 Geolocation API 持續更新。

Request:

```json
{
  "user_id": "u-0001",
  "latitude": 25.0173,
  "longitude": 121.5397
}
```

正式版本建議擴充 `accuracy_meters`、`client_timestamp`、`sequence`、`source` 等欄位，用來處理定位精度、舊資料覆蓋新資料、模擬器資料與真實 GPS 資料的區分。

Response:

```json
{
  "status": "accepted",
  "user_id": "u-0001"
}
```

### `GET /locations/nearby`

用途：依指定座標查詢半徑內使用者。

Query:

```text
latitude=25.0173
longitude=121.5397
radius_meters=500
```

Response:

```json
{
  "users": ["u-0001", "u-0002"]
}
```

### `POST /events`

用途：建立事件並推播給附近使用者。

Request:

```json
{
  "user_id": "u-0001",
  "title": "Library seats",
  "message": "3F has seats near windows",
  "latitude": 25.0173,
  "longitude": 121.5397,
  "severity": "info",
  "radius_meters": 500,
  "duration_minutes": 60,
  "image_url": "https://example.com/library.jpg"
}
```

Response:

```json
{
  "event_id": "uuid",
  "nearby_user_count": 2,
  "delivered_count": 2,
  "delivered_to": ["u-0001", "u-0002"]
}
```

### `WS /ws/{user_id}`

用途：Web App 建立指定使用者的即時通知連線。

Message:

```json
{
  "event_id": "uuid",
  "title": "Urgent notice",
  "message": "Road blocked near library",
  "latitude": 25.0173,
  "longitude": 121.5397,
  "severity": "urgent",
  "distance_meters": 120.0
}
```

## Redis 資料設計

建議 key：

| Key | 類型 | 用途 |
|-----|------|------|
| `realtime_map_notice:user:locations` | GEO set | 儲存使用者目前座標 |
| `realtime_map_notice:user:last_seen:{user_id}` | String with TTL | 記錄使用者最後上傳時間 |
| `realtime_map_notice:user:{user_id}:notifications` | Pub/Sub channel | 指定使用者通知 channel |

位置資料的 TTL 策略：

- GEO set 本身沒有針對單一 member 的 TTL。
- 可用 `last_seen` 輔助判斷使用者是否仍在線。
- Event Service 查到附近使用者後，應檢查 last_seen 是否仍有效，避免通知太久沒上線的人。
- Demo 建議 last_seen TTL 設為 60 秒；正式版本可依電量、移動速度與隱私需求調整。

## 即時地圖更新需求

本專題中的「即時」是校園情境下使用者能感受到資訊接近現況，不是毫秒級金融交易。

| 項目 | 目標 |
|------|------|
| 使用者位置上傳頻率 | 每 1-3 秒一次，Demo 預設每 1 秒 |
| Web App 地圖使用者位置更新 | 收到新定位後 1 秒內更新畫面 |
| Location Service API 延遲 | 單次 `POST /locations` 目標小於 200ms |
| 附近查詢延遲 | `GEOSEARCH 500m` 目標小於 100ms |
| 緊急事件推播延遲 | 發布事件後 1-2 秒內通知附近使用者 |
| 使用者在線有效期限 | last_seen 超過 60 秒視為離線或不可靠 |

地圖地點更新分成三種：

- 使用者目前位置更新：Geolocation API 取得座標後更新 marker，並呼叫 `POST /locations`。
- 事件標記更新：發布事件成功或收到 WebSocket 通知後新增事件 marker。
- 通知位置更新：點擊通知 Banner 時，地圖移動到事件座標。

位置資料正式版本建議擴充：

```json
{
  "user_id": "u-0001",
  "latitude": 25.0173,
  "longitude": 121.5397,
  "accuracy_meters": 15,
  "heading_degrees": 180,
  "speed_mps": 1.2,
  "client_timestamp": "2026-05-24T10:15:30Z",
  "sequence": 42,
  "source": "gps"
}
```

其中 `accuracy_meters` 用來顯示定位精度，`sequence` 用來避免舊位置覆蓋新位置，`source` 用來區分 GPS、手動選點與 simulator。

## 非功能需求

效能：

- Location Service 需承受大量短請求。
- 初期壓測目標為 500-1,000 位虛擬使用者每秒更新一次座標；進階展示可挑戰 3,000 人。
- Event Service 發布事件時，500 位附近使用者的通知延遲目標小於 2 秒。
- 不同使用量下的 resource requests/limits、HPA 與瓶頸分析也整合在本文件中。

可靠性：

- Notification Service 至少 2-3 個 replicas。
- 刪除任一 Notification Pod 後，系統仍可接受新的 WebSocket 連線。
- Redis 若失效，位置查詢與通知都會受影響，Demo 前需確認 Redis Pod 狀態。

安全與隱私：

- Demo 階段使用假 user_id，不收集真實個資。
- 正式版本需加入認證、授權與位置資料保存期限。
- 位置資料不應長期保存，除非使用者明確同意。

## 容量規劃與瓶頸

使用量以「虛擬使用者每秒上傳位置」作為主要容量指標。

| 等級 | 虛擬使用者 | 約略位置更新量 | 目標 |
|------|------------|----------------|------|
| 少量使用 | 1-100 人 | 30-100 req/s | 功能驗證、本機開發 |
| 中量使用 | 500-1,000 人 | 500-1,000 req/s | 初期 Demo 與 HPA 展示 |
| 大量使用 | 3,000+ 人 | 3,000+ req/s | 進階壓測與架構討論 |

不同服務的調整方向：

| 元件 | 壓力來源 | 調整方式 |
|------|----------|----------|
| Location Service | 高頻 `POST /locations` | HPA 增加 replicas |
| Event Service | 事件發布與通知 fan-out | 增加 replicas、批次通知、背景任務 |
| Notification Service | WebSocket 連線數與 Pub/Sub 訊息量 | 增加 replicas、心跳清理 |
| Redis | GEO 寫入、GEOSEARCH、Pub/Sub | 提高資源、分離 Redis、使用 managed Redis |
| Web App | marker 太多、頻繁 render | marker clustering、viewport filtering、throttling |

主要瓶頸：

- Location Service CPU 會隨位置更新量線性上升。
- Redis 可能成為單點瓶頸，因為 GEO 寫入、附近查詢與 Pub/Sub 都依賴它。
- Event Service 若逐一 HTTP POST 通知附近使用者，會產生 fan-out 延遲。
- Notification Service 需要處理大量 WebSocket 長連線。
- Web App 在 marker 過多時可能卡頓，需要 clustering 或只顯示目前視窗範圍內事件。

## 資料流

位置更新流程：

```text
Web App -> Location Service -> Redis GEO
```

事件推播流程：

```text
Web App -> Event Service -> Redis GEO nearby query
Event Service -> Notification Service -> Redis Pub/Sub -> WebSocket -> Web App
```

## 區域推播邏輯

1. 使用者發布事件，包含標題、內容、座標、嚴重程度與推播半徑。
2. Event Service 使用 Redis GEO 查詢事件座標 500 公尺內的使用者。
3. Event Service 對每個附近使用者呼叫 Notification Service。
4. Notification Service 將通知發布到該使用者的 Redis Pub/Sub channel。
5. 持有該使用者 WebSocket 連線的 Notification Service Pod 收到訊息並推送到 Web App。

## 反垃圾訊息機制（Event Service）

針對「使用者不斷洗訊息」的行為式過濾，實作在 `backend/shared/antispam.py`，於 `POST /events` 入口執行，全部以 Redis 計數達成，不需外部 AI 服務。

四道檢查（依序執行）：

| 檢查 | 預設值 | 拒絕時回應 |
|------|--------|-----------|
| 重複內容偵測（title+message 雜湊，時間窗內只能出現一次） | 300 秒 | 409 Conflict |
| 同一使用者兩則事件最小間隔 | 30 秒 | 429 |
| 同一使用者每分鐘頻率上限 | 3 則 | 429 |
| 同一使用者同時存在的事件數上限（ZSET，score 為事件過期時間） | 5 則 | 429 |

設計重點：

- 事件必須帶 `user_id`（`EventCreate` 必填），所有頻率管制以它為依據；`title` 上限 100 字、`message` 上限 1000 字。
- 管制 key 皆帶 TTL 自動過期；活躍事件清單以事件本身的 Redis TTL 對齊，不需手動清理。
- Redis 故障時 fail-open（放行並記 log），過濾器不會成為服務中斷點。
- 各項上限可用環境變數調整：`EVENT_RATE_LIMIT_PER_MINUTE`、`EVENT_MIN_INTERVAL_SECONDS`、`EVENT_DUPLICATE_WINDOW_SECONDS`、`EVENT_MAX_ACTIVE_PER_USER`；設為 0 表示停用該規則。
- 前端發布失敗時會顯示後端回傳的具體原因（重複/太快/超量）。
- 內容語意的垃圾訊息（廣告、辱罵等「每則內容都不同」的情境）由 **AI Service** 處理（見下一節）。

### AI Service（內容審核）

獨立的第四個微服務（`backend/ai-service/`，port 8004），Event Service 在寫入事件前呼叫 `POST /moderate` 判斷內容是否為垃圾訊息；判定為垃圾時以 422 拒絕發布。

AI provider 由環境變數 `AI_PROVIDER` 切換：

| Provider | 說明 |
|----------|------|
| `openai` | OpenAI 相容 API，使用 `OPENAI_API_KEY`、`OPENAI_BASE_URL`、`OPENAI_MODEL` |
| `gemini` | Google Gemini API，使用 `GEMINI_API_KEY` 或逗號分隔的 `GEMINI_API_KEYS`、`GEMINI_BASE_URL`、`GEMINI_MODEL` |

內容審核 provider 由環境變數 `MODERATION_PROVIDER` 切換：

| Provider | 說明 | 適用場景 |
|----------|------|---------|
| `off` | 一律放行 | 停用審核 |
| `keyword`（預設） | 本機關鍵字比對，不需要 API key | Demo、離線環境 |
| `llm` | 使用 `AI_PROVIDER` 指定的模型做語意判斷 | 正式語意審核 |

設計重點：

- 與 antispam 分工：antispam 擋「行為」（洗頻、重複貼文），AI Service 擋「內容」（廣告、詐騙、辱罵）。
- 事件發布審核採 fail-closed：AI 服務不可用、逾時或回傳無效結果時，不寫入 Redis、不推播，回傳 503 要求稍後重試。
- AI 服務內部的 LLM 審核仍可依 provider 設定使用關鍵字 fallback；但事件服務只接受完整的 `evaluate-event` 結果後才發布。
- 審核發生在 antispam 之後、寫入 Redis 之前，被拒絕的事件不留任何儲存痕跡。
- LLM 輸出要求嚴格 JSON（`response_format: json_object`），並對 markdown code fence 做容錯解析。
- 事件分析另外由 `ANALYSIS_PROVIDER` 控制，可使用關鍵字分析或 LLM 分析；LLM 無法使用時會回落到關鍵字分析。
- Gemini 預設模型為 `gemini-3.5-flash-lite`，LLM 呼叫逾時預設為 30 秒（`LLM_TIMEOUT_SECONDS`）。事件服務等待分析的預設逾時為 35 秒（`AI_ANALYSIS_TIMEOUT_SECONDS`），需大於 LLM 逾時，讓 AI 服務有機會回傳關鍵字 fallback。
- 可在 `GEMINI_API_KEYS` 放置多把以逗號分隔的 key；遇到 403/429 配額類錯誤時會自動換下一把重試，所有 key 都失敗才回落到關鍵字分析。

## Kubernetes 展示點

Auto-scaling:

- 使用 Python 腳本先模擬 500-1,000 位使用者，進階展示再提高到 3,000 位。
- 大量請求打到 Location Service。
- HPA 偵測 CPU 使用率上升後，將 Pod 從 1 個擴展到最多 5 個。

Fault tolerance:

- Notification Service 設定多副本。
- Demo 時手動刪除其中一個 Pod。
- Kubernetes 會自動重建 Pod。
- Service 會持續把流量導向健康 Pod。

Observability:

- 使用 `kubectl get pods -w` 觀察 Pod 狀態。
- 使用 `kubectl get hpa -w` 觀察自動擴展。
- 使用服務健康檢查 `/healthz` 判斷容器是否正常。

資源調整：

- 少量使用時以功能正確與低成本為主。
- 中量使用時調整 Location Service HPA，支援 500-1,000 人初期壓測。
- 大量使用時需要檢查 Redis、Event Service fan-out 與 Notification Service WebSocket 連線數是否成為瓶頸。

Demo 時可說明的技術點：

1. 傳統論壇需要使用者自己刷新與搜尋，這個系統會根據目前座標主動通知。
2. Redis GEO 適合高頻位置更新與附近查詢。
3. WebSocket 讓緊急事件可以由伺服器主動推播，不必等使用者刷新。
4. Kubernetes HPA 可針對高壓的 Location Service 做水平擴展。
5. 微服務讓不同服務依照自己的壓力來源獨立調整資源。

## 已確認的改善項目

### CORS

三個後端服務已加入 `fastapi.middleware.cors.CORSMiddleware`。前端開發伺服器（如 Vite port 5173）與後端（port 8001-8003）不同 origin，因此需要透過 `CORS_ALLOW_ORIGINS` 設定允許來源。預設允許：

```text
http://localhost:5173,http://localhost:3000
```

正式部署時應改成正式網域，不建議長期使用 `*`。

### WebSocket 心跳

Notification Service 目前沒有 ping/pong 機制。當使用者因為網路問題斷線時，服務端不會發現，導致 ghost connection 持續佔用資源。需補上 WebSocket 心跳：

- 伺服器定時發送 ping frame。
- 客戶端回覆 pong。
- 逾時未回應則主動關閉連線並清理 pubsub subscription。

### Event Service 同步通知瓶頸

目前 Event Service 對每個附近使用者發送一次 HTTP POST 給 Notification Service。若半徑內有 500 位使用者，Event Service 需要發送 500 次 HTTP 請求，且是序列執行（透過 `async for`），可能導致事件發布延遲數秒。

考量方向：

- 改用 `asyncio.gather` 批次發送，而不是逐個 await。
- 或讓 Event Service 直接發布 Redis Pub/Sub，跳過 HTTP 層，減少中間跳數。

### Event Service 多副本冪等性

Kubernetes 中 event-service 設為 2 個 replica。當多個副本同時收到同一事件時，目前沒有冪等機制，可能導致同一通知重複發送。Event Service 需要實作事件去重，或在通知流程中加入請求 ID 比對。

## 初步限制

- 尚未設計正式使用者帳號與權限。
- 即時位置目前只保留短期用途，不作長期軌跡分析。
- WebSocket 推播為初步架構，正式產品需要補上斷線重連、訊息確認與離線通知。
- 500 公尺為預設 Demo 半徑，未來可依事件類型調整。
