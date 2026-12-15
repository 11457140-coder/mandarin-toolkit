# 華語教學百寶箱 Mandarin Teaching Toolkit

8 個獨立 HTML 工具，首頁為 index.html；不使用姓名、學號或 API 金鑰。所有工具均為前端 HTML/CSS/JavaScript，因此不必部署 Python 或 Streamlit。

## 本機使用
解壓縮後雙擊 index.html；請勿移除或更名 style.css、common.js。瀏覽器語音與剪貼簿功能可能受環境限制。

## GitHub Pages 部署
1. 登入 https://github.com/ ，New repository，名稱如 `mandarin-toolkit`，Public。
2. 將本資料夾內所有檔案上傳至 repository 根目錄（不要再包一層資料夾），Commit changes。
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save。
4. 部署成功後在 Pages 頁面點 Visit site。一般網址格式為 https://<GitHub帳號>.github.io/mandarin-toolkit/ （實際依帳號及 repo 名稱）。
5. 開啟首頁，逐一測試八張工具卡；提交實際首頁網址給老師。

官方文件：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 測試建議
- 01、02：修改示範內容，生成並複製提示詞。
- 03：修改圖示和生詞，下載 SVG；AI 圖片與影片需另用外部平台。
- 04：修改兩份詞表，核對交集與涵蓋率；官方分級需至國教院查詢。
- 05：列印 A、B 及教師答案，實際讓兩人互問。
- 06：播放六個字音並回答聽辨題；語音品質及可用性取決於裝置。
- 07：輸入短文與目標詞，確認答案與挖空位置。
- 08：輸入漢字、選擇格數，列印。

## 限制
無伺服器、無生成式 AI API、無自動 TBCL 分級、無發音評分。圖卡為 SVG 圖示模板，外部 AI 提示詞需由使用者自行貼上。
