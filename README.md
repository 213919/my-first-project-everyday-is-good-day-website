# 日日好日商務中心 — 官方網站

桃園中壢／青埔　公司借址登記・年租獨立辦公室
網址：https://edgd2619.com（GitHub Pages）

> 這個 repo 只放日日好日商務中心的官網。
> 塔羅森林（1493）、日富一日（GRT）等其他品牌的專案放在各自的 GitHub 組織，不放這裡。

## 資料夾結構

```
/
├── 網站主頁面（根目錄，網址不可搬動）
│   index.html            首頁
│   about.html            關於我們
│   services.html         服務項目
│   address-registration.html  借址登記
│   office.html           年租獨立辦公室
│   space.html            空間介紹
│   qingpu.html           青埔館
│   tour.html             3D 環景導覽
│   faq.html              常見問題
│   news.html             最新消息（文章列表）
│   contact.html / thanks.html / privacy-policy.html / 404.html
│
├── 部落格文章（根目錄，檔名以編號開頭）
│   01–17、24–28、31-*.html   借址登記・創業知識
│   18–22-*.html              中壢／青埔在地美食
│
├── images/               網站圖片（tour/ 為環景照片）
├── music/                環景導覽背景音樂
├── 最新消息-1/            舊網址轉址頁（保留，避免舊連結 404）
│
├── tools/                自動化腳本（不是網頁）
│   seo-healthcheck.py    SEO 健檢，每月 1、15 日自動執行
│   indexnow-ping.py      推送後自動通知搜尋引擎
│
├── dev/                  內部參考頁（沒有對外連結）
│   color-preview.html    色票預覽
│   seo-guide.html        SEO 提升指南
│
├── .github/workflows/    GitHub Actions 自動化設定
└── 網站設定檔（根目錄）
    style.css  sitemap.xml  robots.txt  llms.txt  CNAME
    551e921a….txt         IndexNow 驗證金鑰（必須留在根目錄）
```

## 為什麼頁面都放在根目錄

網址就是檔案路徑。頁面和文章已被 Google 收錄，搬進資料夾會讓網址改變、
排名歸零、舊連結失效，所以頁面一律留在根目錄，只把非網頁的東西分到資料夾。

## 手動執行腳本

在 repo 根目錄執行：

```
python3 tools/seo-healthcheck.py
python3 tools/indexnow-ping.py changed   # 或 all
```
