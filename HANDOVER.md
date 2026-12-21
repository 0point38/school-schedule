# 學校學不到的事官網交接說明
最後檢查：2026-12-21（每週備份；本檔不放密碼／API 金鑰）
官網 https://038school.com ，GitHub repo 0point38/school-schedule（main/root，GitHub Pages，自有網域，HTTPS）
注意：038school.com 同時承載 Gmail，DNS 不可亂動，不可動 MX 與 Google 驗證 TXT。
## 頁面
- index.html 總課表、courses.html 課程詳情、archive.html 過去開課、partners.html 合作推廣、teachers.html 講師介紹（32 位）、wish.html 許願池
- home.html 品牌首頁（獨立頁，尚未取代 index.html 課表首頁；目標主要加入 LINE 官方、次要報名免費講座、不直接賣課）
- articles.html 文章區、tools.html 工具總覽、ai-buying-assistant.html 2027-01-27 實體課專屬頁
- privacy.html、404.html
- 導覽：六頁一排，下方「📚 文章專區｜🧰 線上工具」並列，不加第七分頁
## 工具（6 個，tools.html 總覽）
can-i-afford 買得起嗎、mortgage-monthly-payment 房貸月付金、qing-an-3-calculator 新青安 3.0、grace-period-comparison 寬限期比較、move-house-dual-mortgage 換屋雙房貸、etf-compound-calculator ETF 複利
置產房貸配置不公開、留課堂。
## 文章（截至 2026-12-21 線上 sitemap 8 篇）
articles/first-home-buying-guide.html、cbc-second-home-loan-2026.html、calculate-home-buying-own-funds.html、mortgage-rate-hike-2026.html、home-viewing-checklist.html、breaking-thinking-patterns.html、youth-home-loan-interest-rate-2026.html、why-bank-wont-lend-80-percent.html
文章網址定好不改、內容可修；卡片只顯示上架日期。
## SEO／追蹤
- sitemap.xml、robots.txt、google7fe0ee053bb45bed.html（Search Console 驗證檔勿刪）、feed.xml
- 2026-12-21 線上 sitemap 實查 23 個網址，缺 home.html、privacy.html（待補，404 與驗證檔不列入）
- GA4 已裝全站（含 LINE／課程／工具點擊追蹤）
- 上傳圖片先壓縮：WebP、寬度上限 1200px、單張目標 150KB 以下
## 課程狀態（引用前實查活動通／Notion）
- 已上活動通的課「課程資訊」藍色可點、未上灰色不可點，新課上架換連結；新增總課表同步課程詳情
- 免費講座原則上無回放、19:30–21:00；例外 2026-12-22 AI 講座有 2 週回放
- 活動通介紹與票券說明不放外部連結（2026-12-20 定版）；公開文案不放 Meet 連結
- 課程資料在 index.html 內陣列，新增課程加一筆（id/date/title/teacher/cover/description/url/theme/time/free/meet）
## 規則
- 手機優先；底部左 LINE 官方 https://line.me/R/ti/p/@bmo9009b
- 更新後用 ?v=數字 防快取實際打開檢查，不要只看回報；本地副本可能落後遠端，改站以遠端最新版為基底
- 講師照片 *-384.jpg 圓形頭像、不切頭；真人照片不可 AI 重繪臉；分類用大類
- 小黑貓貓軟萌 Q 版：蓬鬆黑毛、大琥珀眼、粉腮紅、金項圈鈴鐺；不要黃色裝飾線條；叫 GPT 畫圖必附參考圖
## 帳號（不含密碼）
GitHub 0point38、活動通主辦「0.38學校學不到的事」、Notion hsinyulin 課表、LINE 官方 @bmo9009b
