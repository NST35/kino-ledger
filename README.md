# 木日手帳 Kino Ledger

一款日式手帳風格的個人收支管理 PWA。介面採奶油米色、可可棕、抹茶綠與菊黃色系，支援桌面與手機瀏覽器。

- **目前版本：** 2.0.0
- **部署方式：** GitHub Pages + GitHub Actions
- **執行方式：** 純 HTML、CSS、JavaScript；不需要建置工具、付費 API 或外部資料庫
- **資料保存：** 使用瀏覽器 IndexedDB，資料留在使用者裝置與目前網站來源

## 功能

- 財務總覽：月份切換、收入、支出、結餘、存款進度與最近交易。
- 帳本管理：新增、編輯、刪除、關鍵字搜尋、類別與日期篩選。
- 獨立快速記帳頁：支出／收入切換、金額、項目、類別及日期。
- 財務分析：近六個月收支長條圖、收入與支出分類圖、支出類別月變化。
- 存款目標：自訂目標金額、期初存款與起算日期，按月結餘累計。
- 類別管理：新增、重新命名、刪除收入與支出類別。
- 備份還原：完整 JSON、交易 CSV 匯出；JSON／CSV 匯入預覽及合併。
- 定期備份提醒：可設定提醒間隔；提醒於開啟應用程式時檢查。
- PWA：可安裝到手機或桌面，首次連線快取後支援離線開啟。

## 專案來源

網站原始檔與 PWA 靜態資產隨版本封裝於 `SOURCE-ARCHIVE-v2.0.0.zip`。更新版本時，請以新版本封裝檔取代它，並同步更新 Git 提交、CHANGELOG 與 Service Worker 快取名稱。

## 本機預覽

下載並解壓縮來源封裝後，在解壓縮目錄執行：

```bash
python -m http.server 8080
```

接著瀏覽 `http://localhost:8080`。

## GitHub Pages 公開部署

此 repository 使用 `.github/workflows/pages.yml`。第一次部署前，請開啟 **Settings → Pages**，將 **Build and deployment → Source** 設為 **GitHub Actions**。之後每次推送到 `main`，GitHub Actions 就會解壓縮來源封裝並自動發布。

預期網站網址：<https://nst35.github.io/kino-ledger/>

## Git 版本管理

- `main`：可部署的穩定版本。
- 功能或修正先在分支進行，完成後合併回 `main`。
- 發布版本使用標籤，例如 `v2.0.0`、`v2.0.1`、`v2.1.0`。
- 版本異動記錄見 [CHANGELOG.md](CHANGELOG.md)。

## 隱私與公開部署注意事項

GitHub Pages 是公開網站；公開 repository 中的程式碼、圖示與文件都可被任何人檢視。**不要將自己的帳本 JSON 備份、CSV 匯出檔、個人資料或任何密碼／Token 加入 repository。** `.gitignore` 已排除常見備份匯出位置與檔名，但提交前仍請檢查變更清單。

應用程式的交易資料以 IndexedDB 儲存在使用者目前的瀏覽器與網站來源，不會因為部署至 GitHub Pages 就自動上傳到 GitHub，也不會自動跨裝置同步。相同瀏覽器設定檔與網站來源共用同一份本機帳本。清除網站資料可能刪除帳本，請定期匯出完整 JSON 並自行安全保存。

## 技術與授權

本專案不依賴第三方 JavaScript CDN、付費素材、付費 API 或伺服器資料庫。此 repository 未附加開源授權；公開可瀏覽不等於授權他人複製、修改或散布。若要明確授權，請由專案擁有者選擇並加入 LICENSE。
