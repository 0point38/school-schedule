# 學校學不到的事官網交接說明

最後檢查：2026-12-28（每週備份；本檔不放密碼／API 金鑰）
官網 https://038school.com ，GitHub repo 0point38/school-schedule（main/root，GitHub Pages，自有網域，HTTPS）
注意：038school.com 同時承載 Gmail，DNS 不可亂動，不可動 MX 與 Google 驗證 TXT。
同步方式：Claude 更新只能到 GitHub，Muse 負責把 GitHub 更新同步到 038school.com 網域主機才生效；官網同時只能一個 AI 修改，避免衝突。本地副本可能落後遠端，改站以遠端最新版為基底，推送後實開檢查（?v=數字 防快取），不要只看回報。

## 頁面
- index.html 總課表、courses.html 課程詳情、archive.html 過去開課、partners.html 合作推廣、teachers.html 講師介紹（32 位）、wish.html 許願池
- home.html 品牌首頁（獨立頁，尚未取代 index.html 課表首頁；主要加入 LINE 官方、次要報名免費講座、不直接賣課；不要「近期三場講座」區塊）
- articles.html 文章區、tools.html 工具總覽、consult.html 顧問諮詢頁（2026-12-26 上線）、ai-buying-assistant.html 2027-01-27 實體課專屬頁（不上活動通）
- privacy.html、404.html
- 導覽六頁一排，下方「📚 文章專區｜🧰 線上工具」並列，不加第七分頁

## 工具（6 個，tools.html 總覽）
can-i-afford 買得起嗎、mortgage-monthly-payment 房貸月付金、qing-an-3-calculator 新青安 3.0、grace-period-comparison 寬限期比較、move-house-dual-mortgage 換屋雙房貸、etf-compound-calculator ETF 複利
置產房貸配置不公開、留課堂。超過 10 個再加搜尋。

## 文章（截至 2026-12-28 共 16 篇）
articles/first-home-buying-guide.html、cbc-second-home-loan-2026.html、calculate-home-buying-own-funds.html、mortgage-rate-hike-2026.html、home-viewing-checklist.html、breaking-thinking-patterns.html、youth-home-loan-interest-rate-2026.html、why-bank-wont-lend-80-percent.html、first-home-offer-price-range.html、buying-home-contract.html、mortgage-loan-2027.html、ai-home-buying-assistant.html、zero-down-payment-home-buying.html、rent-or-buy-home-decision.html、mortgage-income-ratio-44-percent.html、mortgage-disbursement-queue.html
文章網址定好不改、內容可修；分類全部／房產首購／房產時事／多元學習。結尾三欄引流（LINE／電子報／官網）共用 articles/cta3.js 統一注入，不要重寫或重畫；電子報用無回放版 https://0-38-2.kit.com/3fe36c1232 。
圖文一節一圖（圖放 H2 下方、正文上方）；封面痛點吸睛、字 6–10 字與標題互補。

## SEO／追蹤
- sitemap.xml（2026-12-28 本次更新為 34 個網址：首頁＋10 頁＋6 工具＋16 文章＋consult；404 與驗證檔不列入）、robots.txt（Allow:/ 指向 sitemap）、google7fe0ee053bb45bed.html（Search Console 驗證檔勿刪）、feed.xml
- feed.xml 截至 2026-12-28 仍只有 8 篇（落後文章 16 篇），待更新
- GA4 已裝全站（含 LINE／課程／工具點擊追蹤）；Google 搜「學校學不到的事」第一頁已有官網總課表與首頁
- 上傳圖片先壓縮：WebP、寬度上限 1200px、單張目標 150KB 以下

## 課程狀態（引用前實查活動通／Notion，本節為 2026-12-28 快照）
- 2027 年 1 月共 20 檔：活動通已發布 11 堂（1/4、1/5、1/6、1/7、1/8、1/11、1/14、1/15、1/19、1/22、1/29）、草稿 2（1/13 允曦排 2026-12-28 20:00 發布、1/12 房產大解密#38 排 2026-12-29 20:00 發布）、未上活動通 6 堂（1/18、1/20、1/21、1/25、1/26、1/28）、1/27 實體課不上活動通
- 顏色規則：灰色＝已結束／教完；未到期未上活動通維持彩色（按鈕停用）；活動通草稿建好就可換藍色可點、不用再問。新增總課表同步課程詳情；課程海報做好就可先更新官網、不等上架
- 免費講座原則上無回放（明寫「本講座沒有回放，請準時參加」）、19:30–21:00；例外 2026-12-22 AI 講座回放只開放至 2027-01-09（訂閱電子報完成確認者不限期，另見電子報規則）
- 活動通只能中午或晚上發布、一天最多一堂、嚴守定好的時間不可提前；發布鈕沒有確認視窗、點了直接發布，絕不可點發布測試警告。先存草稿、圖文與文案先給 0.38 看；編輯已發布活動不寄信通知報名者；分類只勾兩個、免費講座不勾「商業」
- 活動通尾段與票券注意事項放 LINE 官方＋電子報＋官網並寫清好處（複製 12/29 小樂範本排版），相關連結放 LINE 官方；公開文案絕不可放 Meet 連結；「活動嘉賓」必須是該堂講師
- 課程資料在 index.html 內陣列，新增課程加一筆（id/date/title/teacher/cover/description/url/theme/time/free/meet）

## 規則
- 手機優先；底部左 LINE 官方 https://line.me/R/ti/p/@bmo9009b ；素材要能直接在手機看，不能只給 zip
- 講師照片圓形小頭像、不切頭；真人照片不可 AI 重繪臉；分類用大類
- 小黑貓貓軟萌 Q 版：蓬鬆黑毛、大頭大耳、粉紅內耳、琥珀大眼、粉腮紅、金項圈鈴鐺；不要黃色裝飾線條、不要海報風；叫 GPT 畫圖必附參考圖、先給 0.38 看
- 花錢、刷卡、訂閱、發信／發訊息給學生都先問 0.38；沒有允許不打擾任何人
- 帳號安全優先於量與速度：限流（429）或停權警告一出現立刻全停、不繞、不重試，立刻通知 0.38

## 帳號（不含密碼）
GitHub 0point38、活動通主辦「0.38學校學不到的事」、Notion hsinyulin 課表、LINE 官方 @bmo9009b
