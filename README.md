# F1 World｜一級方程式賽車介紹網站

純前端（HTML + CSS + JavaScript）單頁網站，介紹 F1 一級方程式賽車的歷史與大小事，內容包含：

- 成績較好的車隊與其現役車手介紹
- 2026 年賽季完整賽事日曆
- 歷屆世界車手冠軍與車隊冠軍名單（1950 - 2025）
- 2026 年最新車手 / 車隊積分排行榜

沒有任何框架或建置流程，開啟 `index.html` 即可瀏覽，也可以直接部署到 GitHub Pages。

## 檔案結構

```
.
├── index.html   # 網站本體（HTML + CSS + JS 全部寫在同一檔案）
└── README.md
```

## 本機預覽

直接用瀏覽器開啟 `index.html` 即可，不需要安裝任何套件或啟動伺服器。

## 部署到 GitHub Pages

1. 在 GitHub 建立一個新的 repository（例如 `my-f1-site`），並將 `index.html`、`README.md` 上傳或 push 上去。

   ```bash
   git init
   git add .
   git commit -m "first commit"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/<repo名稱>.git
   git push -u origin main
   ```

2. 到 repository 的 **Settings → Pages**。
3. 在 **Build and deployment** 底下，Source 選擇 **Deploy from a branch**。
4. Branch 選擇 `main`，資料夾選擇 `/ (root)`，按下 **Save**。
5. 等待約 1 分鐘，頁面會顯示發布後的網址，格式通常是：

   ```
   https://<你的帳號>.github.io/<repo名稱>/
   ```

之後每次 `git push` 更新 `index.html`，GitHub Pages 都會自動重新部署。

## 更新資料

積分榜、賽程等資料集中放在 `index.html` 內 `<script>` 區塊最上方的幾個陣列（`teams`、`calendar2026`、`driversChampions`、`constructorsChampions`、`driverStandings2026`、`teamStandings2026`），每站賽事結束後只需要更新對應陣列裡的數字即可，不需要更動任何 HTML 結構。

## 資料來源

車隊、車手與積分資料整理自 Formula 1 官方網站、RacingNews365、ESPN 等公開報導（截至 2026 年匈牙利大獎賽，第 11 / 22 站），僅供介紹與學習用途。
