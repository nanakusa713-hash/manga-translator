# 無痕修圖 (Android)

WebView 包裝的修圖 App：放大到 64 倍、滴管、調色盤、消除筆（仿製）、還原筆，存到相簿 Pictures/無痕修圖。

也能開 PDF：選頁面修改，可存回 PDF（存到 Download/無痕修圖）。修改過的頁面會換成圖片，其他頁面保持原樣。PDF 功能使用 pdf.js 與 pdf-lib（授權檔在 app/src/main/assets/pdf/）。

推到 GitHub 後，Actions 會自動建置；到 Actions → 最新一次 Build APK → Artifacts 下載 `wuhen-editor-apk`，解壓後安裝 `app-debug.apk`。
本機建置：Android Studio 開啟此資料夾 → Build → Build APK。
