# ig-chat-studio

在瀏覽器開啟 `index.html`，選取 Instagram 匯出解壓縮後的那個根資料夾即可（不用再進去選 `inbox`；選 `messages`／`inbox` 或直接選 `.zip` 檔也可以）。照片、影片、語音與 IG 內建 GIF 會直接顯示；看過的圖片會在背景存進 IndexedDB 快取，之後重開頁面也能顯示，沒存到的畫面會提示補選 ZIP／資料夾只補媒體、不重新解析。解析在 Web Worker 背景進行並顯示進度，平板上畫面不會凍結。分享內容依網址 host 與路徑判斷類型（Reels／IG 貼文／限動／Threads／YouTube Shorts 與一般影片／TikTok 等）並標示轉發或自己貼的網址。資料只在本機瀏覽器處理，快取存在 IndexedDB。
