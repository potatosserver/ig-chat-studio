# ig-chat-studio

在瀏覽器開啟 `index.html`，選取 Instagram 匯出後解壓縮的整個資料夾（或 `messages`／`inbox`）即可瀏覽與分析對話。選整個匯出資料夾時，照片、影片、語音與 IG 內建 GIF 會直接顯示；圖片會存進 IndexedDB 快取，之後重開頁面不用重選資料夾也能顯示，存不下（配額不足）時畫面會提示補選資料夾只補媒體、不重新解析。分享內容依網址 host 與路徑判斷類型（Reels／IG 貼文／限動／Threads／YouTube Shorts 與一般影片／TikTok 等）並標示轉發或自己貼的網址。資料只在本機瀏覽器處理，快取存在 IndexedDB。
