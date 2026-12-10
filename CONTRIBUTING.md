# 開發與版本發布

1. 從 main 建立功能分支，例如 feat/category-budget 或 fix/import-validation。
2. 修改後先在 localhost 測試主要流程、手機寬度、匯入匯出及 Service Worker。
3. 更新 CHANGELOG.md，必要時更新 VERSION 與 Service Worker cache name。
4. 提交 Pull Request，確認檢查完成後合併到 main。
5. 發布時建立版本標籤，例如 git tag -a v2.0.1 -m "Kino Ledger 2.0.1"。

不要提交使用者自己的 JSON／CSV 帳本備份、資料庫檔案、Token 或密碼。
