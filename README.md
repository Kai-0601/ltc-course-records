<h1 align="center">長照課程紀錄與評鑑資料系統</h1>

<p align="center">
  <strong>填一次表單，課程紀錄、統計與 PDF 自動完成</strong><br>
  巷弄長照站課程紀錄的內部管理工具
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Google-Apps%20Script-4285f4?logo=google&logoColor=white" alt="Google Apps Script">
  <img src="https://img.shields.io/badge/網站-GitHub%20Pages-222222?logo=github" alt="GitHub Pages">
  <img src="https://img.shields.io/badge/用途-內部使用-d29922" alt="內部使用">
</p>

<p align="center">
  <a href="https://kai-0601.github.io/ltc-course-records/"><strong>🌐 系統介紹</strong></a>
  ·
  <a href="https://kai-0601.github.io/ltc-course-records/privacy.html"><strong>🔒 隱私權政策</strong></a>
</p>

> [!NOTE]
> 這個儲存庫只放系統的**介紹頁與隱私權政策**，供 Google 登入授權審查使用；不包含自動化程式碼，也沒有任何課程紀錄或個人資料。

## ✨ 系統做什麼

```text
據點人員填寫 Google 表單
        │
        ▼
Google Apps Script 自動處理
        ├──► 寫入私人 Google 試算表，更新年度統計
        ├──► 產生課程紀錄 PDF，存入私人雲端硬碟
        └──► PDF 完成後，把上傳的照片移至垃圾桶
```

## 🔒 資料與隱私

- 系統只供維護者與經授權的管理者使用，不公開分享紀錄或 PDF。
- 表單不蒐集填寫者的電子郵件地址，系統也不寄送電子郵件。
- Google 資料不出售、不提供給第三方，也不用於廣告或訓練人工智慧模型。

完整說明以[隱私權政策](https://kai-0601.github.io/ltc-course-records/privacy.html)為準。

## 📂 檔案

| 檔案 | 內容 |
| --- | --- |
| [`index.html`](index.html) | 系統介紹頁 |
| [`privacy.html`](privacy.html) | 隱私權政策 |

兩頁都是單一 HTML 檔，不需要建置，直接用瀏覽器開啟即可預覽。
