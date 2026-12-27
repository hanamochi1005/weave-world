# WEAVE WORLD 公開瀏覽網站（B）

這是 WEAVE WORLD 的公開瀏覽網站，只能瀏覽，不能編輯。
網址：https://yukineko10522-hash.github.io/weave-world/

- 本倉庫只有瀏覽程式 `index.html` 與公開資料 `public-data.json`。
- `public-data.json` 只包含在編輯網站（A）勾選公開並按下「發布到 B」的分類；
  未公開分類、個人資料、主頁詩句、圖片圖庫、調色工坊都不在這個檔案裡。
- B 沒有登入、權杖、保存或發布功能，也不連接私人資料倉庫。
- 菜單不顯示「圖片圖庫」「調色工坊」；偏好設定不顯示「個人資料」「主頁詩句」「資料管理」。

## 更新版本方式

新版 HTML 由利斯用 build 腳本重新產生 B 的 `index.html` 替換上傳；
`public-data.json` 只由 A 的「發布到 B」更新，換程式版本不會覆蓋公開資料。
