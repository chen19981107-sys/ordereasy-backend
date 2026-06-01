# OrderEasy Backend API

Express.js 服務器，提供 OrderEasy 應用的 API 端點。

## 部署到 Render

1. 在 GitHub 上創建新倉庫 `ordereasy-backend`
2. 推送此代碼到倉庫
3. 在 Render 儀表板上連接此倉庫
4. Render 會自動使用 `render.yaml` 進行部署

## API 端點

- `POST /api/trpc/admin.login` - 管理員登入
- `POST /api/trpc/shop.login` - 店家登入
- `GET /api/health` - 健康檢查

## 環境變量

- `NODE_ENV` - 運行環境（production/development）
- `PORT` - 服務器端口（默認 3000）
- `DATABASE_URL` - 數據庫連接字符串

## 本地開發

```bash
npm install
npm run dev
```

## 構建

```bash
npm run build
```

## 啟動

```bash
npm start
```
