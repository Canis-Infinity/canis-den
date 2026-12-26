# Canis Den

## 本機開發

```bash
npm install
Copy-Item .env.example .env.local
npm run dev
```

網站預設開啟於 [http://localhost:7342](http://localhost:7342)。

## 環境變數

`.env.local` 僅供本機開發使用，不應提交至版本控制。正式環境請在部署平台或執行服務的環境變數設定中提供：

- `NEXT_PUBLIC_SITE_URL`：正式網站公開網址，用於 canonical、Sitemap 與結構化資料。
- `INTERNAL_API_BASE_URL`：Next.js container 連 backend 的內部位址，Docker 預設為 `http://host.docker.internal:7344`。

瀏覽器固定呼叫同源 `/api/*`，不接受環境變數改成 `localhost` 或其他主機。

聯絡通知由 backend 呼叫 Resend Email API；`RESEND_API_KEY`、`CONTACT_FROM_EMAIL`、`CONTACT_TO_EMAIL` 應設定在 backend，不需要放進 canis-den 的正式環境。

正式伺服器不需要 `.env.local` 或 `.env.production`。`docker-compose.yml` 已包含正式站台網址、backend 內部預設位址及自動建置設定。

## 正式部署

若 server 有 Docker Compose：

```bash
docker compose up -d --build --force-recreate
```

網站會由 `link_canis_world` container 監聽 `7342` 連接埠。瀏覽器呼叫同源 `/api/*`，再由 Next.js container 代理到 backend 的 `7344` API。

後續更新程式時：

```bash
git pull
docker compose up -d --build --force-recreate
```

建置時從目前原始碼產生 standalone 映像，主機的 `.next` 不會掛載至容器。

如需改用其他 backend 位址，可先設定 `INTERNAL_API_BASE_URL`，再重新執行相同的 Compose 指令。

若 server 上仍有舊的 PM2 服務，切換前請先停止：

```bash
pm2 stop link_canis_world
pm2 delete link_canis_world
pm2 save
```

變數範例請參考 [.env.example](./.env.example)，不要把正式金鑰寫入該檔案。

## 驗證

```bash
npm run lint
npx tsc --noEmit
npm run build
```

## 操作通知

使用 [shadcn Base UI Toast](https://ui.shadcn.com/docs/components/base/toast)。單次提示使用 `toast.add`，非同步操作使用 `toast.promise` 在同一則通知中呈現進度和結果。失敗時 Promise 仍會拒絕，呼叫端須處理失敗並保留可重試的狀態。

## 正式映像維護

使用 Docker BuildKit 與 Node.js 24 多階段建置。開發與更新相依套件沿用 npm，只提交 package-lock.json。Docker 以固定摘要的 Bun 1.5.0 讀取 npm 鎖檔，使用 --frozen-lockfile 與 --ignore-scripts 安裝，不執行相依套件的安裝腳本。專案建置腳本由 Node.js 執行。正式容器不包含 Bun。更新程式後執行 `docker compose up -d --build`。更新基底時核對 Dockerfile 的版本及 SHA-256，執行 `docker compose build --pull --no-cache` 再執行 `docker compose up -d`，確保 Alpine 安全更新重新套用。正式映像不含 npm，請在有 npm 的建置環境執行 `npm audit`。

映像只帶入 Next.js standalone 伺服器和靜態資源，以非 root 帳號執行。部署後驗證首頁與靜態資源。
