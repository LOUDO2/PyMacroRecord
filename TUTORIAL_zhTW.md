# 按鈕操作

若要開始錄製，只要按下紅色按鈕即可。
接著就可以移動滑鼠、點擊，以及在鍵盤上輸入，所有操作都會被錄下來。（你可以自行挑選要錄製哪些項目。）


接著，若要停止錄製，只要點一下黑色方塊就好。
若要播放錄製內容，只要點選綠色播放圖示即可。

# 儲存、載入與清除錄製檔
若要儲存錄製檔，可以按 `ctrl + s`，或點選 `File` 再點 `Save` 或 `Save as`，若尚未儲存過，就會跳出檔案總管。
接著你可以挑選喜歡的路徑來儲存錄製檔，可選擇存成 `.pmr` 副檔名（建議）或 `.json` 副檔名。

若要載入錄製檔，有兩種方式。
1. 直接開啟 `.pmr` 檔案
2. 在軟體裡按 `ctrl + l`，或點選 `File` 再點 `Load`，就會跳出檔案總管。
接著挑選想播放的錄製檔（僅限 json 與 `.pmr` 檔案）

最後，若要開始新的錄製並刪除上一筆紀錄，可以按 `ctrl + n`，或點選 `File` 再點 `New`。
這樣軟體就會回到像第一次開啟時一樣的狀態。

# 選項

### 速度
若要調整速度，前往 `Options` -> `Playback` -> `Speed`，將數值改成你想要的數字（範圍 0.1 到 10）。

小於 1 的數值會讓錄製內容播放得比較慢，大於 1 的數值則會讓錄製內容播放得比較快。


### 重複
若要調整重複次數，前往 `Options` -> `Playback` -> `Repeat`，將它設為你想要的數值，範圍從 1 到無限多次，只要勾選 `Infinite repeat?` 即可啟用無限循環。

### 間隔與持續迴圈
若要啟用，前往 `Options` -> `Playback` -> `Interval` 或 `For`，你會看到三個欄位：小時、分鐘與秒。

三個欄位都填 0 代表停用，在其中一個欄位填入大於 0 的數字就會啟用。

### 排程
若要為巨集設定排程，前往 `Options` -> `Playback` -> `Scheduled`，你會看到三個欄位：小時、分鐘與秒。

三個欄位都填 0 代表停用，在其中一個欄位填入大於 0 的數字就會啟用。

### 延遲
若要在每次重複之間加入延遲，前往 `Options` -> `Playback` -> `Delay`，即可設定以秒為單位的延遲時間。

### 搞懂播放選項
使用者設定中的「For」、「Interval」與「Repeat」會決定巨集重複播放的方式，以下為各選項的詳細說明：
- For：此設定指定巨集要重複執行的總時長（單位：秒）。舉例來說，若將「For」設為 3600，巨集就會持續重複執行一小時。
- Interval：此設定指定巨集每次重複執行之間的間隔時間（單位：秒）。舉例來說，若將「Interval」設為 600，巨集就會每 10 分鐘重複執行一次。
- Repeat：此設定指定巨集要重複執行的次數。舉例來說，若將「Repeat」設為 5，巨集就會重複執行 5 次。

若想讓播放每 24 小時執行一次，可以將「Interval」設為 86400 秒（24 小時），並將「Repeat」設為較大的數字。若不想限制總執行時間，則可將「For」設為 0。



### 選擇要錄製的內容
若要調整錄製偏好，前往 `Options` -> `Recordings`，你會看到 3 個帶有勾選框的選項。

- Mouse movement
- Mouse click
- Keyboard

若要調整，直接點一下想停用的項目即可。

### 精簡巨集檔資料
巨集是以 JSON 格式寫入的，為了讓檔案更小，預設會把所有內容壓縮成精簡格式。不過如果你喜歡自己動手寫程式或改內容，可以把這個選項關掉，這樣就能得到排版漂亮、好閱讀的檔案（但檔案體積會變大）。
若要啟用或停用，請前往 `Options` -> `Settings` -> `Compact macro data`。

### 一律匯入巨集設定

如果每次載入巨集時都希望直接匯入巨集設定，請在 `Options` -> `Settings` -> `Always import macro settings` 啟用此選項。
這樣每次載入巨集時就不會再跳出確認視窗，而是自動匯入巨集設定。

### 快速鍵

若要修改開始錄製、停止錄製、開始播放與停止播放的快速鍵，請前往 `Options` -> `Settings` -> `Hotkeys`。
畫面會跳出一個視窗並提供 4 個按鈕，點下去就能修改各自的快速鍵。

### 語言

若要切換語言，請前往 `Options` -> `Settings` -> `Language`。
接著挑選可用的語言，再重新啟動軟體即可生效。

### 最小化
若要調整最小化設定，請前往 `Options` -> `Settings` -> `Minimization`，你會看到兩個選項。


第一個是 `minimized while playing`，播放時 PyMacroRecord 會自動最小化。

第二個是 `minimized while recording`，錄製時 PyMacroRecord 會自動最小化。


PyMacroRecord 最小化時會跳出提示視窗，這樣當 PyMacroRecord 突然消失在畫面上時，你就不會搞不清楚發生什麼事。

### 播放後動作
若要設定播放結束後的事件，請前往 `Options` -> `Settings` -> `After Playback...`

畫面會跳出一個選單視窗，你可以從中挑選：
- Idle（預設）
- Quit Software
- Standby
- Log off Computer
- Turn off Computer
- Restart Computer
- Hibernate（需先啟用）

# 其他

若要查看目前軟體的版本，請前往 `Help` -> `About`，視窗中會顯示發行者、版本是否過時，以及授權條款。

若想快速下載最新版本的 PyMacroRecord，可以前往 `Help` -> `Website` 開啟網站。

若要重設設定，請前往 `Options` -> `Others` -> `Reset settings`

若要設定固定時間戳記，請前往 `Options` -> `Others` -> `Fixed timestamp`


若要停用或啟用檢查更新，請前往 `Options` -> `Others` -> `Check update`


如果遇到任何問題或想提出更新需求，歡迎前往 [issue](https://github.com/LOUDO56/PyMacroRecord/issues) 回報！