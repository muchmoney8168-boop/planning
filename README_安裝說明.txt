讀書計畫 PWA｜iPhone 安裝說明

這是一個可安裝到 iPhone 主畫面的 PWA 網頁 App，支援：
- 待辦事項依科目／類別分類
- 任務預估時間與類別顏色
- 每日早上、中午、晚上排程
- 28 天日曆（2026/12/21～2027/1/17）
- 任務完成勾選、每日與各科完成率
- 調整同一時段任務順序、移回待辦
- 自動保存到本機、匯出／匯入 JSON 備份
- Service Worker 快取，首次成功載入後可離線開啟

重要：PWA 必須透過 HTTPS 網址提供服務，不能只把 ZIP 解壓縮後直接在 iPhone「檔案」App 點 index.html 就完成安裝。

部署方式（免費方案之一：GitHub Pages）：
1. 在電腦或手機瀏覽器登入 GitHub，建立一個新的 Public repository。
2. 將 ZIP 解壓縮，把 index.html、manifest.webmanifest、sw.js、icon-192.png、icon-512.png 上傳到 repository 根目錄。
3. 到 repository 的 Settings → Pages。
4. 在 Build and deployment 選 Deploy from a branch；Branch 選 main、資料夾選 /(root)，按 Save。
5. 等待 GitHub Pages 部署完成，取得 https://你的帳號.github.io/專案名稱/ 網址。
6. 用 iPhone 的 Safari 開啟該網址，等待頁面完整載入。
7. 點 Safari「分享」→「加入主畫面」→ 開啟「以網頁 App 方式打開」（若有顯示）→「加入」。
8. 從主畫面點擊「讀書計畫」圖示即可使用。

離線注意事項：
- 第一次必須在有網路時開啟部署網址，讓 Service Worker 完成快取。
- 之後可離線開啟已安裝的 App。
- 任務資料保存在該 App 網站的本機儲存空間，不會自動同步到其他裝置。
- 清除 Safari 網站資料、移除網站資料或更換裝置可能造成資料遺失；請定期到「進度總覽」匯出備份 JSON。
- 若更新程式版本，重新連網開啟一次以取得更新。

日期目前固定為 2026/12/21 至 2027/1/17。
