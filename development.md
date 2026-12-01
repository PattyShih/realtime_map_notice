# Development and Deployment Guide

本文件提供開發者從 GitHub Clone 完成專案後，如何在本機執行、測試，以及部署到雲端或 Kubernetes 的完整流程。

本專案包含：

- Vue 3 + Vite Web App
- Location Service
- Event Service
- Notification Service
- AI Service
- Redis GEO
- Docker Compose
- Kubernetes manifests
- Render Blueprint
- Vercel 前端部署

---

## 1. 安裝工具與取得程式碼

先安裝 Git，才能從 GitHub Clone：

- [Git for Windows](https://git-scm.com/download/win)
- [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)（本機使用 Docker Compose 必要）

若要啟動前端，安裝 [Node.js LTS](https://nodejs.org/en/download)（內含 npm）。目前 Vite 8 需求為 Node.js `20.19+` 或 `22.12+`；建議安裝符合需求的 LTS 版本。

若要執行 Python 測試、壓測模擬器，或不使用 Docker 直接執行後端，安裝 [Python for Windows](https://www.python.org/downloads/windows/)（3.12 或更新版本；安裝時勾選 **Add python.exe to PATH**）。

可選工具：

- [Visual Studio Code](https://code.visualstudio.com/Download)
- [kubectl 安裝說明](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/) 和 [minikube 安裝說明](https://minikube.sigs.k8s.io/docs/start/)（只在 Kubernetes 開發時需要）

安裝並啟動 Docker Desktop 後，確認 Docker Compose 可執行：

```powershell
git --version
docker --version
docker compose version
```

從 GitHub Clone：

```powershell
git clone https://github.com/PattyShih/realtime_map_notice.git
cd realtime_map_notice
```

確認目前分支：

```powershell
git status
git branch --show-current
```

建議開發使用 `dev` 分支，雲端正式部署使用已合併的穩定分支。

---

## 2. 開發工具需求

### 本機開發

- Windows 10/11
- Docker Desktop，並啟用 WSL 2
- Git
- Node.js 20.19+ 或 22.12+（啟動前端需要）
- Python 3.12+（執行測試、壓測或直接啟動 Python 服務需要）

確認安裝：

```powershell
git --version
docker --version
docker compose version
python --version
node --version
npm --version
```

### 雲端部署

- GitHub 帳號
- Render 帳號
- Vercel 帳號
- 可選：Google OAuth 2.0 Client ID
- 可選：Gemini 或 OpenAI 相容 API Key
- 可選：VAPID 金鑰

### Kubernetes

若要部署到 Kubernetes，額外需要：

- Docker Desktop Kubernetes、minikube 或其他 Kubernetes cluster
- `kubectl`
- metrics-server

---

## 3. 本機環境設定

### 建立後端環境變數

```powershell
Copy-Item .env.example .env
```

本機快速開發可先使用預設值：

```env
MODERATION_PROVIDER=keyword
ANALYSIS_PROVIDER=keyword
AI_PROVIDER=openai
EVENT_RATE_LIMIT_PER_MINUTE=3
EVENT_MIN_INTERVAL_SECONDS=30
EVENT_DUPLICATE_WINDOW_SECONDS=300
EVENT_MAX_ACTIVE_PER_USER=5
```

`.env.example` 也包含 Gemini、OpenAI、JWT、Google Login 與 Web Push 相關設定。

> 不設定 AI API Key 時使用本地 Keyword 模式，不需要向外部 AI 平台付費或連線。

### 建立前端環境變數

```powershell
cd web-app
Copy-Item .env.example .env.local
cd ..
```

本機使用預設 Port 時通常不需要填服務位址。Web App 會自動連到：

| 服務 | 本機位址 |
|---|---|
| Location | `http://localhost:8001` |
| Event | `http://localhost:8002` |
| AI | `http://localhost:8004` |
| Notification HTTP | `http://localhost:8003` |
| Notification WebSocket | `ws://localhost:8003` |

需要 Google Login 時，在兩邊設定相同的 Client ID：

```env
# .env
GOOGLE_CLIENT_ID=你的-Google-Client-ID
JWT_SECRET=至少32字元的隨機字串
INTERNAL_API_KEY=你的內部金鑰
```

```env
# web-app/.env.local
VITE_GOOGLE_CLIENT_ID=與後端相同的-Google-Client-ID
```

正式環境不可使用 `.env.example` 中的預設 JWT Secret 或內部金鑰。

---

## 4. 本機 Docker 部署

這是 clone 後最簡單、也最建議使用的本機啟動方式。

啟動全部服務：

```powershell
docker compose up --build
```

背景啟動：

```powershell
docker compose up --build -d
```

Docker Compose 啟動：

- Redis
- Location Service
- Event Service
- Notification Service
- AI Service

主要服務位址：

| 元件 | 位址 |
|---|---|
| Location Service | `http://localhost:8001` |
| Event Service | `http://localhost:8002` |
| Notification Service | `http://localhost:8003` |
| AI Service | `http://localhost:8004` |
| Redis | `localhost:6379` |

Swagger 文件：

- `http://localhost:8001/docs`
- `http://localhost:8002/docs`
- `http://localhost:8003/docs`
- `http://localhost:8004/docs`

健康檢查：

```powershell
Invoke-RestMethod http://localhost:8001/healthz
Invoke-RestMethod http://localhost:8002/healthz
Invoke-RestMethod http://localhost:8003/healthz
Invoke-RestMethod http://localhost:8004/healthz
```

查看與除錯：

```powershell
docker compose ps
docker compose logs -f
docker compose logs -f event-service
docker compose logs -f notification-service
docker compose logs -f ai-service
```

停止：

```powershell
docker compose down
```

刪除 Redis 資料並重新啟動：

```powershell
docker compose down -v
docker compose up --build
```

若只重建或啟動特定服務：

```powershell
docker compose up --build -d ai-service
docker compose up --build -d event-service
docker compose up --build -d notification-service
```

---

## 5. 啟動本機前端

開第二個終端機：

```powershell
cd web-app
npm install
npm run dev
```

瀏覽：

```text
http://localhost:5173
```

前端需要瀏覽器允許定位權限。拒絕定位、定位逾時或無 GPS 訊號時，應使用預設座標繼續載入地圖。

建置正式靜態檔：

```powershell
npm run build
npm run preview
```

前端正式部署或修改 API 位址時，可在 `web-app/.env.local` 設定：

```env
VITE_LOCATION_SERVICE_URL=http://localhost:8001
VITE_EVENT_SERVICE_URL=http://localhost:8002
VITE_NOTIFICATION_SERVICE_URL=http://localhost:8003
VITE_NOTIFICATION_WS_URL=ws://localhost:8003
VITE_AI_SERVICE_URL=http://localhost:8004
VITE_GOOGLE_CLIENT_ID=你的-Google-Client-ID
```

修改後端 CORS：

```env
CORS_ALLOW_ORIGINS=http://localhost:5173,http://localhost:3000
```

若前端使用其他 Port 或正式網域，必須把實際來源加入 `CORS_ALLOW_ORIGINS`。

---

## 6. 本機 API 測試

更新位置：

```powershell
Invoke-RestMethod `
  -Method Post `
  -Uri http://localhost:8001/locations `
  -ContentType application/json `
  -Body '{"user_id":"u-0001","latitude":25.036230,"longitude":121.434509}'
```

查詢附近使用者：

```powershell
Invoke-RestMethod "http://localhost:8001/locations/nearby?latitude=25.036230&longitude=121.434509&radius_meters=500"
```

查詢線上人數：

```powershell
Invoke-RestMethod http://localhost:8001/locations/online
```

查詢座標地標：

```powershell
Invoke-RestMethod "http://localhost:8001/locations/resolve?latitude=25.036230&longitude=121.434509"
```

使用內部模擬金鑰建立事件：

```powershell
Invoke-RestMethod `
  -Method Post `
  -Uri http://localhost:8002/events `
  -ContentType application/json `
  -Headers @{ "X-Internal-Key" = "dev-internal-key" } `
  -Body '{"user_id":"u-0001","title":"Library seats","message":"3F has seats near windows","latitude":25.036230,"longitude":121.434509,"severity":"info","radius_meters":500,"duration_minutes":10}'
```

若在 `.env` 修改了 `INTERNAL_API_KEY`，PowerShell Header 必須使用相同值。

查詢事件：

```powershell
Invoke-RestMethod "http://localhost:8002/events?latitude=25.036230&longitude=121.434509&radius=500"
```

連線 WebSocket：

```text
ws://localhost:8003/ws/u-0001
```

建立事件後，若連線使用者位於事件範圍內且具有有效的 `last_seen`，系統應透過 Redis Pub/Sub 與 WebSocket 發送通知。

---

## 7. 啟用 Google Login 與 JWT

事件發布、編輯與刪除需要 Google OAuth 2.0 驗證。

Google Cloud Console 設定：

1. 建立專案。
2. 設定 OAuth 同意畫面。
3. 建立 **Web Application** 類型的 OAuth Client ID。
4. 在已授權 JavaScript 來源加入：
   - `http://localhost:5173`
   - 正式 Vercel 網址

前端：

```env
VITE_GOOGLE_CLIENT_ID=123456789-xxxx.apps.googleusercontent.com
```

後端：

```env
GOOGLE_CLIENT_ID=123456789-xxxx.apps.googleusercontent.com
JWT_SECRET=至少32字元的隨機字串
```

前後端的 `GOOGLE_CLIENT_ID` 必須完全相同。後端會以 JWT 中的 `user_id` 為準，不接受 Request Body 中任意提供的他人帳號。

產生 JWT Secret：

```powershell
python -c "import secrets; print(secrets.token_hex(32))"
```

---

## 8. 啟用 AI 審核

### Keyword 模式

不需要 API Key：

```env
MODERATION_PROVIDER=keyword
ANALYSIS_PROVIDER=keyword
```

### Gemini 模式

```env
AI_PROVIDER=gemini
MODERATION_PROVIDER=llm
ANALYSIS_PROVIDER=llm
GEMINI_API_KEY=你的-Gemini-Key
GEMINI_MODEL=gemini-3.5-flash-lite
LLM_TIMEOUT_SECONDS=30
AI_ANALYSIS_TIMEOUT_SECONDS=35
```

可設定多組 Key：

```env
GEMINI_API_KEYS=key-1,key-2,key-3
```

### OpenAI 相容模式

```env
AI_PROVIDER=openai
MODERATION_PROVIDER=llm
ANALYSIS_PROVIDER=llm
OPENAI_API_KEY=你的-API-Key
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o-mini
LLM_TIMEOUT_SECONDS=30
AI_ANALYSIS_TIMEOUT_SECONDS=35
```

驗證：

```powershell
Invoke-RestMethod http://localhost:8004/healthz
Invoke-RestMethod http://localhost:8004/healthz/llm
docker compose logs ai-service
docker compose logs event-service
```

修改後重建：

```powershell
docker compose up --build -d ai-service event-service
```

---

## 9. 啟用 Web Push

產生 VAPID Key：

```powershell
npx --yes web-push generate-vapid-keys
```

填入後端：

```env
VAPID_PUBLIC_KEY=公開金鑰
VAPID_PRIVATE_KEY=私密金鑰
VAPID_SUBJECT=mailto:admin@example.com
```

前端：

```env
VITE_VAPID_PUBLIC_KEY=與後端相同的公開金鑰
```

重建通知服務：

```powershell
docker compose up --build -d notification-service
```

> Web Push 橫跨 HTTPS、Service Worker 和瀏覽器推播服務。正式部署應使用 HTTPS；未設定 VAPID 時不影響 WebSocket，即時推播仍可運作。

---

## 10. 自動化測試

建議使用虛擬環境安裝測試依賴。Python 不用於 Docker Compose 啟動後端，但測試與 simulator 會使用：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend/unified-service/requirements.txt
python -m pip install pytest pytest-asyncio fakeredis
python -m pip install -r simulator/requirements.txt
```

執行全部測試：

```powershell
pytest tests/ -q
```

執行特定範圍：

```powershell
pytest tests/unit/ -q
pytest tests/integration/ -q
pytest tests/integration/test_location_service.py -q
pytest tests/integration/test_event_service.py -q
pytest tests/integration/test_notification_service.py -q
pytest tests/integration/test_ai_service.py -q
```

測試不需要啟動實體微服務，Integration Test 使用 fake Redis 或 mock HTTP client。

完整測試規劃請參考 [docs/test-plan.md](./docs/test-plan.md)。

---

## 11. 壓測

安裝壓測相依套件：

```powershell
python -m pip install -r simulator/requirements.txt
```

建議由小到大：

```powershell
python simulator/simulate_users.py --users 100 --target http://localhost:8001 --interval 1
python simulator/simulate_users.py --users 300 --target http://localhost:8001 --interval 1
python simulator/simulate_users.py --users 500 --target http://localhost:8001 --interval 1
python simulator/simulate_users.py --users 1000 --target http://localhost:8001 --interval 1
python simulator/simulate_users.py --users 3000 --target http://localhost:8001 --interval 1
```

觀察：

```powershell
docker compose logs -f location-service
docker compose ps
```

---

## 12. 部署到雲端：Render + Vercel

雲端部署將前端放在 Vercel，後端放在 Render，使用 HTTPS 以支援定位、WebSocket、PWA 與 Web Push。

### 12.1 Push 到 GitHub

```powershell
git add .
git commit -m "Prepare deployment"
git push origin dev
```

正式發布前應確認：

- 沒有提交 `.env` 或 API Key
- 沒有提交 `node_modules`
- 前端已完成 `npm run build`
- 後端測試已完成

### 12.2 部署 Render Unified Backend

目前根目錄的 [render.yaml](./render.yaml) 定義：

- 一個 Unified API Service
- 一個 Redis Service
- Starter plan Unified Service
- Free plan Redis

部署步驟：

1. 登入 Render。
2. 選擇 **New +** → **Blueprint**。
3. 連接 GitHub 中的 `realtime_map_notice` repository。
4. 選擇要部署的分支。
5. Render 讀取 `render.yaml`。
6. 在同步環境變數欄位填入：
   - `GOOGLE_CLIENT_ID`
   - `GEMINI_API_KEY`（目前 Blueprint 預設啟用 Gemini LLM 審核與分析，因此需要有效金鑰；若不使用 LLM，需先將 Render 的 provider 設定改為 `keyword`）
   - `VAPID_PUBLIC_KEY`
   - `VAPID_PRIVATE_KEY`
   - `CORS_ALLOW_ORIGINS`
7. 按 **Apply**。

Unified Service 的對外路徑：

| 功能 | Unified API Path |
|---|---|
| 健康檢查 | `/healthz` |
| Location | `/loc/...` |
| Event | `/event/...` |
| Notification | `/notify/...` |
| AI | `/ai/...` |

部署完成後測試：

```text
https://你的-unified-api.onrender.com/healthz
```

Render/Vercel 的完整雲端操作、OAuth、Web Push 與已記錄的舊部署網址請參考 [DEPLOY.md](./DEPLOY.md)。目前 repo 的 `render.yaml` 使用 Unified API；舊網址不代表已確認目前仍在線。

### 12.3 部署 Vercel 前端

1. 登入 Vercel。
2. 選擇 **Add New** → **Project**。
3. Import GitHub repository。
4. 設定：
   - Root Directory：`web-app`
   - Framework Preset：Vite
   - Build Command：`npm run build`
   - Output Directory：`dist`

設定 Environment Variables：

```env
VITE_LOCATION_SERVICE_URL=https://你的-unified-api.onrender.com/loc
VITE_EVENT_SERVICE_URL=https://你的-unified-api.onrender.com/event
VITE_AI_SERVICE_URL=https://你的-unified-api.onrender.com/ai
VITE_NOTIFICATION_SERVICE_URL=https://你的-unified-api.onrender.com/notify
VITE_NOTIFICATION_WS_URL=wss://你的-unified-api.onrender.com/notify
VITE_GOOGLE_CLIENT_ID=你的-Google-Client-ID
VITE_VAPID_PUBLIC_KEY=你的-VAPID-Public-Key
```

注意：

- WebSocket base URL 設為 `wss://你的-unified-api.onrender.com/notify`；前端會再附加 `/ws/{user_id}`。
- Notification HTTP base URL 設為 `https://你的-unified-api.onrender.com/notify`；前端會再附加 `/push/...` 路徑。
- 正式部署後取得 Vercel 網址，例如 `https://你的專案.vercel.app`。

### 12.4 更新 Render CORS

回到 Render Unified Service → Environment，設定：

```env
CORS_ALLOW_ORIGINS=https://你的專案.vercel.app
```

如果要支援 Vercel Preview Deployment，可加入：

```env
CORS_ALLOW_ORIGINS=https://你的專案.vercel.app,https://你的-preview.vercel.app
```

存檔後讓 Render 重新部署。

### 12.5 驗證雲端部署

依序驗證：

1. 開啟 Unified `/healthz`。
2. 開啟 Vercel 前端。
3. 瀏覽器允許定位。
4. 確認地圖、線上人數與事件可載入。
5. 使用 Google Login 測試事件發布。
6. 開啟 WebSocket，確認建立事件後能收到通知。
7. 若啟用 AI，檢查 `/ai/healthz/llm` 或對應 health endpoint。

部署方案與費用：

- 目前 `render.yaml` 配置 Unified API 為 Render Starter、Redis 為 Free；費用與方案限制可能調整，部署前請以 Render Dashboard 顯示為準。
- `DEPLOY.md` 記錄的四個舊 Render 網址不代表目前 Blueprint 會建立四個獨立服務，也不代表它們仍在線。

### 12.6 更新雲端版本

Render 與 Vercel 通常可由 GitHub 自動偵測變更。

```powershell
git add .
git commit -m "Update implementation"
git push origin dev
```

合併到正式分支後，兩個平台可在 Dashboard 中觀察重新部署結果。

---

## 13. 部署到 Kubernetes

### 13.1 建置本機 Docker Image

```powershell
docker build -t realtime-map-notice/location-service:latest -f backend/location-service/Dockerfile .
docker build -t realtime-map-notice/event-service:latest -f backend/event-service/Dockerfile .
docker build -t realtime-map-notice/notification-service:latest -f backend/notification-service/Dockerfile .
docker build -t realtime-map-notice/ai-service:latest -f backend/ai-service/Dockerfile .
```

若使用 minikube：

```powershell
minikube image load realtime-map-notice/location-service:latest
minikube image load realtime-map-notice/event-service:latest
minikube image load realtime-map-notice/notification-service:latest
minikube image load realtime-map-notice/ai-service:latest
```

確認 Kubernetes context：

```powershell
kubectl config current-context
kubectl get nodes
```

### 13.2 部署

```powershell
kubectl apply -f k8s/
kubectl -n realtime-map-notice get pods
```

等待 Ready：

```powershell
kubectl -n realtime-map-notice wait --for=condition=Ready pod --all --timeout=180s
kubectl -n realtime-map-notice get svc
```

使用 Port Forward：

```powershell
kubectl -n realtime-map-notice port-forward svc/location-service 8001:8000
kubectl -n realtime-map-notice port-forward svc/event-service 8002:8000
kubectl -n realtime-map-notice port-forward svc/notification-service 8003:8000
kubectl -n realtime-map-notice port-forward svc/ai-service 8004:8000
```

健康檢查：

```powershell
Invoke-RestMethod http://localhost:8001/healthz
Invoke-RestMethod http://localhost:8002/healthz
Invoke-RestMethod http://localhost:8003/healthz
Invoke-RestMethod http://localhost:8004/healthz
```

詳細部署與 Port Forward 說明請參考 [k8s/README.md](./k8s/README.md)。

### 13.3 HPA

確認 metrics-server：

```powershell
kubectl top nodes
kubectl top pods -n realtime-map-notice
```

觀察自動擴展：

```powershell
kubectl -n realtime-map-notice get hpa -w
kubectl -n realtime-map-notice get pods -w
```

若 HPA 顯示 `<unknown>`，通常表示：

- metrics-server 尚未安裝或尚未收集數據
- Pod 沒有設定 CPU requests
- cluster 沒有可供 HPA 使用的資源指標

### 13.4 Pod 容錯 Demo

刪除一個 Notification Pod：

```powershell
$pod = kubectl -n realtime-map-notice get pod -l app=notification-service -o jsonpath="{.items[0].metadata.name}"
kubectl -n realtime-map-notice delete pod $pod
kubectl -n realtime-map-notice get pods -w
```

預期結果：

- 被刪除的 Pod 進入 `Terminating`
- ReplicaSet 建立新 Pod
- 新 Pod 從 `Pending` 變為 `Running`
- Service 經由穩定 DNS 名稱繼續提供連線

刪除 Kubernetes 資源：

```powershell
kubectl delete -f k8s/
```

---

## 14. 部署前檢查清單

### 本機

- Docker Desktop 正在執行
- Redis、四個後端服務與前端皆可開啟
- `.env` 與 `.env.local` 未提交到 Git
- CORS 包含 `http://localhost:5173`
- 至少完成一次地圖定位、建立事件與 WebSocket 接收

### 雲端

- Render Unified Service 已回傳 `{"status":"ok"}`
- Redis 已連線
- Vercel 環境變數指向正確 Unified API 位址
- Render CORS 包含 Vercel 網址
- Google Client ID 前後端一致
- PWA 使用 HTTPS
- Web Push 已設定正確 VAPID 金鑰
- 部署 Demo 前已先熱機 Render Service

### Kubernetes

- 所有 Pod 為 `Running` 或 `Ready`
- metrics-server 正常
- HPA 有有效 CPU 指標
- Port Forward 或 Ingress 可連到四個服務
- 已準備壓測與 Pod 刪除截圖
