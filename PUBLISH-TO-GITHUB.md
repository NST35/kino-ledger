# GitHub Pages 部署

本 repository 使用 GitHub Actions 發布靜態網站。初次部署請依序完成：

1. 將本專案的 `SOURCE-ARCHIVE-v2.0.0.zip` 上傳到 repository 根目錄（不要解壓縮），並直接提交到 `main`。
2. 開啟 **Settings → Pages**，將 **Build and deployment → Source** 設為 **GitHub Actions**。
3. 開啟 **Actions → Deploy Kino Ledger to GitHub Pages**，確認部署工作流程完成。
4. 網站網址為 <https://nst35.github.io/kino-ledger/>。

之後更新版本時，請以新版網站封裝取代根目錄的來源 ZIP，並更新 workflow 中對應的 ZIP 檔名；推送到 `main` 即會自動部署。

注意：若尚未在 Settings → Pages 啟用 GitHub Actions 作為來源，`configure-pages` 步驟會回報 Pages site Not Found，部署不會開始。
