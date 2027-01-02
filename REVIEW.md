# Windows 維護覆核

## 2027-01-02 建置工具

`04ae2c2aa5` 更新 gray-matter 載入的 `js-yaml`，修正 [GHSA-2xrw-5p2q-h55j](https://github.com/advisories/GHSA-2xrw-5p2q-h55j)。原本的 npm 稽核有一筆高風險公告，更新後為零。鎖檔只有該套件的版本、下載網址與完整性欄位改變，網站內容及另一份 `js-yaml` 5.x 未變更。

Windows 乾淨安裝後，18 項測試通過，包含 YAML、front matter 與命令列相容性。建置完成，13 頁的 391 條站內連結均有效。依賴檢查未要求進一步處理。
