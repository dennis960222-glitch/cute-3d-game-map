# 星星小鎮｜可愛日系 3D 導覽地圖

## 檔案
- `index.html`：完整網站（HTML、CSS、JavaScript 與 Three.js 3D 場景）

## 本機預覽
建議使用 VS Code 的 Live Server，或任何本機 HTTP 靜態伺服器開啟。直接雙擊 HTML 在部分瀏覽器也可能可以載入，但建議使用 HTTP。

## 發布到 GitHub Pages
1. 在 GitHub 建立一個新的 Public repository。
2. 將 `index.html` 和 `README.md` 上傳到 repository 最外層（不要只放在另一層資料夾）。
3. 開啟 repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 選擇 **Deploy from a branch**。
5. Branch 選 `main`，資料夾選 `/(root)`，按 **Save**。
6. 等待部署完成，使用 GitHub Pages 顯示的 `https://...` 網址開啟。

## 操作方式
- 滑鼠拖曳：旋轉地圖視角
- 滾輪：縮放
- 左側景點清單：選取景點
- 「前往這裡」：移動視角並顯示虛線導覽路線
- 點擊建築物：查看景點介紹
- 右下角按鈕：重設視角、放大、縮小

## 注意
網站使用 Three.js 的 jsDelivr CDN 載入 3D 引擎，因此第一次開啟需要網路連線。若校園網路封鎖 CDN，請改用其他可連線的網路。
