# Dreamcloud

一台掌心大的小裝置，我們還在慢慢把它做好。  
A pocket-size device. We are still building it.

**基於 / Based on** [Waveshare ESP32-S3-Touch-AMOLED-1.75C](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-1.75C)

Dreamcloud 跑在微雪這塊 1.75 吋圓形 AMOLED 開發板上。板子是 Waveshare 的；Dreamcloud 是我們在上面做的隨身介面。  
Dreamcloud runs on Waveshare's 1.75-inch round AMOLED board. The board is theirs. Dreamcloud is the pocket interface we are building on it.

**官網 / Website：** [https://dreamcloud.ccwu.cc/](https://dreamcloud.ccwu.cc/)  
**討論區 / Forum：** [https://dreamcloud.ccwu.cc/forum/](https://dreamcloud.ccwu.cc/forum/)

[中文](#中文) · [English](#english)

它還在開發中。這個儲存庫目前先放專案介紹、實機畫面和 App 圖示，**韌體原始碼不放上**。  
Still in development. This repository holds the introduction, device screenshots, and app icons. **Firmware source is not published.**

**離線公開測試韌體 / Offline public test firmware：** [alpha202612310936](https://github.com/chihochangai-hash/dreamcloud-ai-portable-esp32/releases/tag/alpha202612310936)

這一版只提供燒錄用的 bin，沒有原始碼。它是離線公開測試版：需要配套主機（Windows、Android 或路由器 Host）的 App 和相關功能已移除，裝置可以不連主機試用。這個頁面的介紹和截圖是完整開發中的產品；測試韌體是縮減過的離線版。  
This release is flashable binaries only. Source code is not included. It is an offline public test: apps that need a companion host, and the features tied to that host, are removed, so the device can be tried without a host. The introduction and screenshots on this page describe the full product still in development. The test firmware is a reduced offline build.

已移除：AI 夥伴、AI 遙控、單字學習、對講機、即時通，龍寵的語音對話、Host 記憶與備份，設定裡的 Host、DDNS 與子網，以及數字書寫、注音教學的語音朗讀。龍寵照顧、飛行、對戰、計步、小遊戲和裝置上的工具仍可使用。Wi-Fi 只留下對時，以及龍寵、炸彈人、橋上跑者的區網對戰。  
Removed: AI Companion, AI Remote, Vocabulary, Walkie Talkie, Messenger, dragon voice chat, host memory and backup, Host / DDNS / subnet settings, and spoken readout in Number Writing and Zhuyin Practice. Pet care, flight, duel, step counting, games, and on-device tools remain. Wi-Fi stays for clock sync and for local Dragon, Bomber, and Bridge matches.

整包 [`dreamcloud-alpha202612310936-full.bin`](https://github.com/chihochangai-hash/dreamcloud-ai-portable-esp32/releases/download/alpha202612310936/dreamcloud-alpha202612310936-full.bin) 從 `0x0` 寫入，適合空白板；會清掉 Wi-Fi、設定和龍的存檔。已有目前分割表的裝置可只把 [`dreamcloud-alpha202612310936-app.bin`](https://github.com/chihochangai-hash/dreamcloud-ai-portable-esp32/releases/download/alpha202612310936/dreamcloud-alpha202612310936-app.bin) 寫到 `0x10000`，存檔會留著。板子是 Waveshare ESP32-S3-Touch-AMOLED-1.75C，32 MB flash。  
`dreamcloud-alpha202612310936-full.bin` is written at `0x0` for a blank board and clears Wi-Fi, settings, and the dragon save. A board that already has the current partition table can take `dreamcloud-alpha202612310936-app.bin` at `0x10000` and keep that save. Board: Waveshare ESP32-S3-Touch-AMOLED-1.75C, 32 MB flash.

<p>
  <img src="docs/screenshots/launcher.png" width="220" alt="Launcher: AI Companion, AI Remote, vocabulary, and the pet dragon. The outer ring is today's step count.">
  <img src="docs/screenshots/dragon.png" width="220" alt="Pet dragon home: a young dragon with life, hunger, mood, and stamina.">
  <img src="docs/screenshots/walker.png" width="220" alt="Walking: a 7-day step chart.">
  <img src="docs/screenshots/walkie.png" width="220" alt="Walkie-talkie: waiting for a nearby device.">
</p>

## 中文

Dreamcloud 有一塊不到兩吋的圓形 AMOLED 螢幕，內建麥克風和喇叭。裡面住著一隻會長大的小龍；想問問題，或把待辦交給電腦上的 AI 助理，按住說話就好。

每天的更新、接下來的計畫，還有意見回饋，都放在[官網](https://dreamcloud.ccwu.cc/)。

### 官網

每一區都有自己的頁面，挑有興趣的看就好。

| | 頁面 | 內容 |
| --- | --- | --- |
| 01 | [龍寵](https://dreamcloud.ccwu.cc/dragon/) | 從龍蛋養到滅世龍，還有體感飛行和對戰 |
| 02 | [AI 夥伴與 AI 遙控](https://dreamcloud.ccwu.cc/ai/) | 跟 AI 說話；把一句話變成交給電腦上 AI 助理的任務 |
| 03 | [計步與健走](https://dreamcloud.ccwu.cc/steps/) | 今日步數圓環、7 天曲線、每天的行走分析 |
| 04 | [遊戲](https://dreamcloud.ccwu.cc/games/) | 小精靈、橋上跑者、炸彈人、猜拳、井字；鍵盤或手機能當手把 |
| 05 | [其他 App](https://dreamcloud.ccwu.cc/apps/) | 即時通、對講機、單字學習、數字書寫、注音教學、注音輸入、家長模式和日常工具 |
| 06 | [更新與開發進度](https://dreamcloud.ccwu.cc/updates/) | 每天改了什麼、接下來做什麼、常見問題 |
| 07 | [討論區](https://dreamcloud.ccwu.cc/forum/) | 回報 Bug、問問題、改善建議、許願 |

不到兩吋圓形 AMOLED ・ 麥克風與喇叭 ・ Wi‑Fi ・ 體感與計步 ・ 繁中、注音、English ・ 家長模式

### 裡面有什麼

#### 龍寵

每天照顧牠一下，牠就會慢慢長大。餵食、睡覺、長按抱抱；生命、飽食、心情、體力會跟著變化。六個階段是龍蛋、幼龍、成長龍、青年龍、成年龍、滅世龍。每隻有自己的個性、等級和進化階段。

傾斜裝置可以飛過天空和森林關卡。也可以和 NPC 飛龍對決；待在主畫面時，收得到朋友的對戰邀請。

孵化之後可以跟龍說話。在主畫面按住說話，牠會聽完再用語音回你。龍還是蛋，或正在飛行、對戰時，先不能對話。想專心聊天，可以打開 AI 夥伴這個 App。

[到官網看龍寵 →](https://dreamcloud.ccwu.cc/dragon/)

<p>
  <img src="docs/screenshots/dragon.png" width="220" alt="龍寵主畫面：幼龍與今日步數">
  <img src="docs/screenshots/dragon-setup.png" width="220" alt="替龍取名字">
  <img src="docs/screenshots/flight-sky.png" width="220" alt="體感關：天空">
  <img src="docs/screenshots/flight-forest.png" width="220" alt="體感關：森林">
  <img src="docs/screenshots/duel.png" width="220" alt="飛龍對戰">
</p>

龍寵開發實機，4 倍速

https://github.com/user-attachments/assets/afa90ef8-8004-4baf-8fd3-2d48d4a76f06

#### AI 夥伴與 AI 遙控

AI 夥伴陪你聊天：按住說話，角色會聆聽、思考，再用語音回你。可以連接你選的主流 AI 服務，聲音有台灣口音、美式英文和英式英文。網路語音不能用時，會自動換成備用聲音。

AI 遙控把一句話變成交給電腦上 AI 助理的任務。選助理、用語音或注音輸入、確認送出。等待時會有光環轉動；完成後可以讀回覆，或聽語音摘要。只列出電腦上裝好的助理。預設需要配對碼，自己家的網路可以關掉。離開畫面後，回覆會用訊息泡泡通知。

跟龍說話、AI 夥伴和 AI 遙控都需要網路和配套主機，AI 對話還需要你自己的 AI 帳號。配套主機可以是 Windows 電腦端程式、Android 端程式，或放在家中路由器上常駐的路由器主機；用路由器主機時，不必另外開電腦或手機。龍寵照顧、飛行、對戰、小遊戲和工具則直接在裝置上就能用。

[到官網看 AI →](https://dreamcloud.ccwu.cc/ai/)

<img src="docs/screenshots/ai-remote.png" width="280" alt="AI 遙控：確認文字後送出">

#### 計步與健走

戴手腕或放口袋都能計。感測器偶爾漏抓時，會改用備用算法補上。啟動器外圈有今日步數圓環，導覽列也會顯示步數。計步和每日目標可以分開設定。行走時間只算連續走路。

健走 App 有最近 7 天的步數長條圖。點一天可以看步數、連續行走時間、估計距離、目標達成率，以及每小時分布。距離是估計值。

[到官網看計步 →](https://dreamcloud.ccwu.cc/steps/)

<p>
  <img src="docs/screenshots/walker.png" width="220" alt="健走：7 天步數">
  <img src="docs/screenshots/settings-steps.png" width="220" alt="設定：每日步數目標與配戴方式">
</p>

#### 遊戲

小精靈的嘴巴朝移動方向開合，傾斜或滑動都能操控，可以提前輸入下一個轉彎。每局開始有倒數，迷宮是橘金色霓虹，背景音樂是原創的。

橋上跑者可以自己玩，也能邀請附近另一支裝置一起過橋。有章節、上下層平台和檢查點，進度會留到下次。

另外還有炸彈人、猜拳、井字。猜拳和井字可以找附近的朋友對戰，也可以選「對戰電腦」一個人玩。電腦鍵盤或 Android 手機可以當手把，炸彈人、龍之對決、龍之地圖、小精靈都接得上。

[到官網看遊戲 →](https://dreamcloud.ccwu.cc/games/)

<p>
  <img src="docs/screenshots/pacman.png" width="220" alt="小精靈：第 1 關">
  <img src="docs/screenshots/bridge.png" width="220" alt="橋上跑者：單人開始或雙人合作">
  <img src="docs/screenshots/bomber.png" width="220" alt="炸彈人：放置炸彈炸開磚牆">
  <img src="docs/screenshots/rps.png" width="220" alt="猜拳：選擇出招">
  <img src="docs/screenshots/tictactoe.png" width="220" alt="井字遊戲">
</p>

#### 其他 App

- **即時通：** 按住說話傳訊。可以接 LINE、Telegram、Discord、Slack、WhatsApp、企業微信或 FB Messenger，在電腦端或 Android 端選。
- **對講機：** 選附近的好友，按住說話，也能傳文字。連在同一台路由器上的裝置會優先直接傳送；不在同一個網路時，可以由路由器轉送。同一台路由器上的裝置就算用不同的 PIN，也能在同一個對講房間互相傳語音和文字。
- **單字學習：** 文字和注音一起看，按住說話跟著念。
- **數字書寫：** 從 1 寫到 100，沿著虛線和箭頭描。可以聽中英文發音；語音沒連上時一樣能寫。
- **注音教學：** 37 個注音符號，一筆一筆沿著虛線描，也可以聽發音。
- **注音輸入：** 左右分區，按鍵比較大；數字另外一頁。
- **家長模式：** 密碼保護。可以設定哪些 App 要顯示、能用多久、上課時間表。
- **時鐘與計算機：** 鬧鐘、碼表、計時；簡易計算和工程計算。
- **設定：** Wi‑Fi、亮度、音量、裝置名稱、自動校時、語言。開機會自動連回記住的網路。按住電源鍵約 1 秒開機；畫面卡住時長按約 6 秒可以強制關機。
- **充電顯示電量：** 關機狀態下插上 USB 充電時，畫面會顯示電量百分比。5 秒沒有觸碰就熄滅，輕按電源鍵或再碰一下螢幕會重新顯示；插著 USB 時按住電源鍵約 1 秒再放開，就能進入正常系統。

Windows 電腦端程式是一個檔案，雙擊就能用，第一次開啟會帶你完成設定。Android 端也能串接通訊平台、選英文語音、當遊戲手把。兩邊都會顯示裝置目前的韌體版本。

[到官網看其他 App →](https://dreamcloud.ccwu.cc/apps/)

<p>
  <img src="docs/screenshots/walkie.png" width="220" alt="對講機：等待附近的裝置上線">
  <img src="docs/screenshots/messenger.png" width="220" alt="即時通：已連線，按住說話">
  <img src="docs/screenshots/vocabulary.png" width="220" alt="單字學習：文字和注音">
  <img src="docs/screenshots/clock.png" width="220" alt="時鐘：鬧鐘、碼表、計時">
</p>
<p>
  <img src="docs/screenshots/number-write-3.png" width="220" alt="數字書寫：描寫數字 3，有清除與發音">
  <img src="docs/screenshots/number-write-4.png" width="220" alt="數字書寫：數字 4 的筆順引導">
  <img src="docs/screenshots/zhuyin-tutor.png" width="220" alt="注音教學：練習寫 ㄆ，第 1 筆引導">
  <img src="docs/screenshots/zhuyin-tutor-wrong.png" width="220" alt="注音教學：筆畫不符，按清除重寫">
</p>
<p>
  <img src="docs/screenshots/dragon-shadow.png" width="220" alt="龍寵主畫面：幼龍與地面陰影">
  <img src="docs/screenshots/bridge-round2.png" width="220" alt="過橋大冒險：第二輪">
</p>
<p>
  <img src="docs/screenshots/pet-land-quartz.png" width="160" alt="龍寵主畫面場景：石英峰">
  <img src="docs/screenshots/pet-land-lumina.png" width="160" alt="龍寵主畫面場景：流光河">
  <img src="docs/screenshots/pet-land-purple.png" width="160" alt="龍寵主畫面場景：紫晶峽">
  <img src="docs/screenshots/pet-land-ice.png" width="160" alt="龍寵主畫面場景：冰瀑">
</p>
<p>
  <img src="docs/screenshots/zhuyin-left.png" width="220" alt="注音輸入：左鍵盤">
  <img src="docs/screenshots/zhuyin-right.png" width="220" alt="注音輸入：右鍵盤">
  <img src="docs/screenshots/zhuyin-numbers.png" width="220" alt="注音輸入：數字面板">
  <img src="docs/screenshots/parent.png" width="220" alt="家長模式：App 顯示與使用時間">
</p>
<p>
  <img src="docs/screenshots/calculator-simple.png" width="220" alt="簡易計算機">
  <img src="docs/screenshots/calculator.png" width="220" alt="工程計算機">
  <img src="docs/screenshots/settings.png" width="220" alt="設定：顯示、聲音、連線">
</p>

### 硬體

Dreamcloud 基於微雪的 [Waveshare ESP32-S3-Touch-AMOLED-1.75C](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-1.75C)。圓形螢幕、觸控、喇叭、麥克風、Wi‑Fi 和六軸感測都來自這塊板子。板子的公開說明、原理圖和原廠範例在微雪文件與 [waveshareteam/ESP32-S3-Touch-AMOLED-1.75C](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75C)。

| | |
| --- | --- |
| 開發板 | Waveshare ESP32-S3-Touch-AMOLED-1.75C |
| 主控 | ESP32-S3R8，最高 240 MHz |
| 螢幕 | 1.75 吋 466×466 AMOLED，CO5300，QSPI |
| 觸控 | CST9217 電容觸控 |
| 聲音 | 板載麥克風與喇叭 |
| 無線 | 2.4 GHz Wi‑Fi、Bluetooth 5 LE |
| 體感 | QMI8658 六軸感測（加速度計與陀螺儀） |
| 儲存 | 32 MB Flash、8 MB PSRAM |
| 介面 | USB Type-C，外殼可放電池 |

### App 圖示

<a id="app-icons"></a>

<p>
  <img src="docs/icons/ai-companion.png" width="72" alt="AI 夥伴">
  <img src="docs/icons/ai-remote.png" width="72" alt="AI 遙控">
  <img src="docs/icons/vocabulary.png" width="72" alt="單字學習">
  <img src="docs/icons/number-writing.png" width="72" alt="數字書寫">
  <img src="docs/icons/zhuyin-tutor.png" width="72" alt="注音教學">
  <img src="docs/icons/dragon.png" width="72" alt="電子龍寵">
  <img src="docs/icons/walkie.png" width="72" alt="對講機">
  <img src="docs/icons/messenger.png" width="72" alt="即時通">
  <img src="docs/icons/bridge.png" width="72" alt="橋上跑者">
  <img src="docs/icons/pacman.png" width="72" alt="小精靈">
</p>
<p>
  <img src="docs/icons/bomber.png" width="72" alt="炸彈人">
  <img src="docs/icons/rps.png" width="72" alt="猜拳">
  <img src="docs/icons/tictactoe.png" width="72" alt="井字遊戲">
  <img src="docs/icons/clock.png" width="72" alt="時鐘">
  <img src="docs/icons/calculator.png" width="72" alt="計算機">
  <img src="docs/icons/parent.png" width="72" alt="家長模式">
  <img src="docs/icons/settings.png" width="72" alt="設定">
</p>

上排：AI 夥伴、AI 遙控、單字學習、數字書寫、注音教學、電子龍寵、對講機、即時通、橋上跑者、小精靈。  
下排：炸彈人、猜拳、井字遊戲、時鐘、計算機、家長模式、設定。

### 最近的進度

完整日誌在官網的[更新與開發進度](https://dreamcloud.ccwu.cc/updates/)，討論區也有每天的紀錄。

- **1/1（開發中・將於後續版本推出）**
  - **龍域冒險（Dragon ARPG）雙人闖關與交易**：新增單人冒險／雙人闖關大廳，支援兩支手錶配對共闖同一地城，道具先吃到歸誰，畫面顯示同伴不同毛色龍寵、血量與連線訊號，倒下後清房半血復活。雙人模式新增「道具交易」與道具庫數量顯示：發起交易須對方同意，雙方於視窗中挑選道具與數量（支援單向贈送），雙方都按下確認才成交，斷線自動取消。
  - **龍域冒險與橋上跑者像素奇幻新介面**：全面換上圓角金框按鈕、三態動作圖示（爪擊／火球／衝刺）、六色元素圖騰與半重疊屬性銘牌、卷軸選單徽章、與主畫面毛色同步的三視角小龍像素精靈，並新增「右手操控 UI／左手操控 UI」切換；橋上跑者大廳、暫停、結算、道具庫與羊皮紙操作說明同步翻新。
  - **新增元素道具、寶箱彩虹道具與恢復藥**：新增六色屬性轉換藥水（烈焰、潮汐、森毒、雷鳴、幽暗、霜冰）與屬性相剋循環、五大功能道具（疾風羽毛、石英護盾、吸星磁石、龍炎爆彈、尋寶羅盤）以及偽裝成岩塊的隱藏寶箱；地城寶箱新增限定掉落「彩虹道具」（約 1/50 機率，沿用飛行地圖火球外框配中央七彩彩虹，返回主畫面可替龍寵變換毛色）與「恢復藥」（戰敗時消耗 1 瓶免除衰弱、立即再戰）。
  - **橋上跑者六大章節、道具裝備與道具庫**：章節擴充至 6 關（新增第三章「幽霧長橋」與新敵「霧靈」、第五章「燼火斷橋」與新敵「赤紅火史萊姆」，第四章「古鐘塔」加入「暗影劍兵」）；收錄 4 種拾取道具（火星、生命之心、藍色燈火、飛刀組）與三階可解鎖切換裝備（守燈短刀、蒼嵐星銀裝、烈陽炎龍裝），全數於新增的「道具庫」中一覽。
  - **時鐘錶盤模式與體驗優化**：時鐘 App 與設定頁新增數位／指針錶盤切換；龍寵主畫面頂部狀態文字加上高對比半透明膠囊，明亮場景更清晰；統一沙漏載入動畫，優化天空雲朵、樹林與龍寵對決繪製效能，修正龍域冒險開啟選單與道具庫凍結問題，並完成全系統英文介面校正。

<p>
  <img src="docs/screenshots/arpg-hud-20270101.jpg" width="210" alt="龍域冒險新 HUD：元素圖騰銘牌、卷軸選單與三視角龍寵">
  <img src="docs/screenshots/arpg-coop-lobby-20270101.png" width="210" alt="龍域冒險大廳：單人冒險與雙人闖關">
  <img src="docs/screenshots/arpg-coop-hud-20270101.jpg" width="210" alt="雙人闖關 HUD：同伴龍寵、血量牌與連線訊號格">
  <img src="docs/screenshots/arpg-hand-menu-20270101.jpg" width="210" alt="龍域冒險暫停選單與左右手操控 UI 切換">
</p>
<p>
  <img src="docs/screenshots/arpg-trade-req-20270101.jpg" width="210" alt="雙人交易請求：同意或拒絕">
  <img src="docs/screenshots/arpg-trade-win-20270101.jpg" width="210" alt="雙人交易視窗：雙方道具列表與確認狀態">
  <img src="docs/screenshots/arpg-trade-qty-20270101.png" width="210" alt="交易數量選擇器">
  <img src="docs/screenshots/arpg-library-20270101.jpg" width="210" alt="龍域冒險道具庫與持有數量徽章">
</p>
<p>
  <img src="docs/screenshots/arpg-chest-drops-20270101.png" width="420" alt="龍域冒險寶箱限定稀有掉落：彩虹道具（約 1/50・主畫面變色）與恢復藥（戰敗免衰弱）">
  <img src="docs/screenshots/arpg-items-20270101.png" width="420" alt="龍域冒險新增道具圖示：六色屬性轉換藥水、五大功能道具與隱藏寶箱">
</p>
<p>
  <img src="docs/screenshots/arpg-elem-badges-20270101.png" width="420" alt="六色元素圖騰徽章與銘牌：火、水、木、雷、暗、冰">
  <img src="docs/screenshots/bridge-chapters-20270101.png" width="420" alt="橋上跑者六大章節場景（新增第三章幽霧長橋、第五章燼火斷橋）">
</p>
<p>
  <img src="docs/screenshots/bridge-items-20270101.png" width="420" alt="橋上跑者道具與三階裝備一覽">
  <img src="docs/screenshots/bridge-fantasy-20270101.png" width="200" alt="橋上跑者像素奇幻新介面">
  <img src="docs/screenshots/clock-analog-20270101.png" width="200" alt="時鐘 App 新增指針錶盤模式">
  <img src="docs/screenshots/pet-capsule-20270101.png" width="200" alt="龍寵主畫面頂部高對比狀態膠囊">
</p>

<sub>開發中畫面，實際以正式版為準。</sub>

- **12/31** 橋上跑者擴充至 6 關（新增「幽霧之橋」與「餘燼裂橋」），加入霧靈、暗影劍兵、赤紅火史萊姆 3 種新敵人與三階裝備外觀切換系統，並優化介面與畫面重繪。炸彈人新增「踢炸彈」、「穿透炸彈」、「遙控引爆」3 種道具，單人模式升級為多關卡闖關與困難模式，新增 3 種地圖主題、對稱傳送門、詛咒傳染與後期驟死縮圈（背景音樂同步加速至 1.2 倍）。龍域冒險（Dragon ARPG）地圖擴充為 6 大生態區（翠草林地、碧水池畔、亂石岩谷、幽暗洞窟、古龍廢墟、石英聖殿）與多樣地形（水域、草叢、岩石、洞穴、斷牆），加入 8 種元素小怪；寶箱新增機率掉落彩虹道具與恢復藥（戰敗免衰弱），並於龍域冒險與橋上跑者新增道具庫。
- **12/30** 龍寵換上多關節連動的新版動作繪製，畫面流暢度提升約一倍；支援語音與手勢觸發十多種互動動作（噴火、揮手、搖尾巴、害羞、跳舞、伸懶腰、鞠躬等）。新增首次開機語言選擇畫面；優化陰影與轉身效能、統一單字學習注音格式，並讓路由器主機對講機回應更即時。
- **12/29** 龍寵死亡畫面現在會保持與主機連線，可直接從主機還原救回龍寵；手動匯出死龍或新蛋不再覆蓋既有的活龍最新備份。修正還原後彩虹可能歸零、主機備份處理、手錶記憶同步與紀念日誤判，並改善多支裝置共用 PIN 時的顯示、防重複與獨立備份還原。
- **12/28** 新增龍寵記憶系統，記憶直接保存在手錶裡，更換電腦、手機或路由器主機也能延續。每隻龍寵會依日常互動養成不同個性與羈絆等級，並記住習慣、共同回憶、筆記與日記；記憶滿載時改在背景摘要。電腦、手機與路由器主機新增連線後自動備份與手動還原（不包含語音原話）。
- **12/27** 橋上跑者第一輪通關後可自由選擇「月光模式」或「挑戰夜晚」，解鎖後在暫停或遊戲結束選單中隨時切換燭光與月光模式。
- **12/21** 透過路由器主機使用對講機時，對方裝置播放的語音音量提高約三成，更容易聽清楚。
- **12/20** 離線測試版開放試用，不用搭配主機即可在裝置上體驗主要功能；待機與關機充電更省電、減少發熱。路由器主機新增 LINE 語音傳送支援，家中網路下連線更直接，並修正龍寵彩虹道具可能沿用舊紀錄的問題。
- **12/17** 橋上夜巡換上 8-bit 復古畫面、簡化操控並新增尖刺與彈簧機關。龍寵在日常狀態好時會自己噴火，連點兩下也更容易觸發；主機新增可選的 AI 服務，並修正孵蛋進度、彩虹數量與主畫面翻頁偶發異常。
- **12/13** 畫面更新速度提升，觸控反應更快。修正數字書寫與注音手寫時，圓弧筆畫可能被記成直線的問題。
- **12/7** 新增路由器主機，不用開電腦或手機也能使用 AI 功能。對講機在同一台路由器上的裝置可以互相傳話，不同網路時由路由器轉送。官網新增更新裝置程式頁面。
- **12/4** 井字與猜拳新增「對戰電腦」，可以一個人玩。關機狀態下充電時會顯示電量。上方狀態列改成往下拉一段才出現，比較不會誤觸。
- **11/26** 修正猜拳與井字開啟時可能當機的問題。龍寵在死掉前會先保存當時的狀態作為備份。
- **11/19** 修正對講機、即時通、單字學習偶爾顯示「資源不足」、無法開啟的問題。
- **11/13** 開機更快，觸控更靈敏。Android TV 新增「AI 伴侶」語音對話畫面。
- **10/28** 即時通換成信封圖示。新增數字書寫和注音教學。
- **10/26** 官網換上新的實機畫面。遊戲頁補上橋上跑者，計步頁換上新版健走與步數目標。
- **10/25** 橋上跑者可以邀請附近另一支裝置雙人合作。
- **10/21** Gemini、ChatGPT、Claude 可以直接在電腦端程式裡對話。健走多了每小時步數分布。
- **10/19** 按住電源鍵約 1 秒開機；長按約 6 秒可以強制關機。
- **10/16** 健走上線。Windows 電腦端程式收成一個檔案就能用。
- **10/13** 即時通可以在電腦端選擇要接哪一個通訊平台。

### 早期更新紀錄（2026/5/10–10/11）

Dreamcloud 專案從 2026/5/10 開始。以下是早期開發期間（2026/5/10 至 10/11）的每日重點，包含裝置、Windows 主機與 Android 主機的更新，與上方「最近的進度」分開列出。完整日誌在官網的[更新與開發進度](https://dreamcloud.ccwu.cc/updates/)「早期更新紀錄」。

<details>
<summary>展開早期更新紀錄（共 57 天）</summary>

- **10/11** AI 遙控回覆辨識改善
- **10/10** 介面顯示修正
- **10/9** 龍寵雲朵場景
- **10/5** AI 回覆不附來源連結
- **10/3** 電腦端更新裝置程式
- **10/2** 龍寵記憶
- **9/21** AI 遙控回覆更可靠
- **9/20** 龍寵進度備份、關機 App
- **9/19** 龍蛋孵化、龍寵命名
- **9/14** 觸控更靈敏、龍寵遊戲更順暢
- **9/13** 遊戲對戰顯示優化
- **9/12** 系統設定分類整理
- **9/11** 主機介面語言切換
- **9/10** 龍寵語音、龍寵選單圖示
- **9/9** 介面語言切換、開機動畫、新 App 圖示
- **9/8** AI 遙控、注音語音輸入
- **9/2** AI 回覆逐段顯示
- **9/1** 電腦端介面改版、對講機按住說話
- **8/31** 電腦端開機自動啟動、對講機歷史紀錄
- **8/28** Windows 電腦端程式
- **8/26** 龍寵動作更自然
- **8/11** 單字學習畫面優化
- **8/5** 注音顯示調整
- **8/2** 家長模式、AI 回覆顯示注音
- **8/1** 遊戲背景音樂、龍寵小動畫
- **7/30** 對講機裝置篩選
- **7/29** 工程計算機、對講機更穩定
- **7/28** 對講機登場
- **7/26** 注音輸入、家長模式
- **7/25** 炸彈人遊戲
- **7/23** 單字學習、彩色字型
- **7/22** Android 主機登場
- **7/19** 猜拳、龍寵火球
- **7/18** 井字遊戲、龍寵對決
- **7/17** 井字遊戲、龍之地圖
- **7/16** LINE 訊息顯示裝置名稱
- **7/11** 龍蛋互動
- **7/10** 龍寵進度存檔
- **7/6** 龍寵 App 成形
- **7/5** 龍寵成長與探索
- **6/28** 像素龍寵物
- **6/11** 像素風電子寵物
- **6/4** 可選擇不同 AI 服務
- **6/3** 關閉 App 更穩定
- **5/31** 時鐘 App
- **5/29** 寵物對戰雛形
- **5/27** LINE 操作更穩定、時鐘雛形
- **5/26** LINE 語音傳訊
- **5/23** 電子寵物登場
- **5/22** 音量確認提示音
- **5/21** 防止螢幕烙印
- **5/19** AI 表情更穩定、Wi-Fi 圖示顏色修正
- **5/17** AI 夥伴更穩定
- **5/15** 按住說話更穩定
- **5/14** AI 夥伴畫面置中、對話更穩
- **5/13** AI 回覆逐句串流
- **5/10** AI 語音夥伴起步

</details>

### 常見問題

**沒有網路還能用嗎？**  
養龍、飛行、對戰、小遊戲和工具都可以。跟龍說話和 AI 功能要連網，也要有配套主機：電腦端程式、Android 端程式，或路由器主機。

**適合小朋友用嗎？**  
可以。家長模式有密碼保護，能決定顯示哪些 App、設定上課時段，介面也有注音。

**計步一定要戴在手上嗎？**  
不用，放口袋也可以，在設定裡選就好。

**電腦端要裝什麼？**  
一個 Windows 程式檔，雙擊就能用。AI 功能和鍵盤手把會用到它；即時通和手把也可以改用 Android 端程式。AI 功能也可以改用放在家中路由器上的路由器主機，不必另外開電腦。

**網站上的畫面是實機嗎？**  
都是實機截圖。目前還在開發，正式版可能會有些不同。

### 說給我們聽

不管是壞掉的地方、看不懂的地方，還是希望它會做的事，都很歡迎留言。不用註冊，訪客也能發文。

- [回報 Bug](https://dreamcloud.ccwu.cc/forum/?c=bug)
- [問問題](https://dreamcloud.ccwu.cc/forum/?c=question)
- [改善建議](https://dreamcloud.ccwu.cc/forum/?c=improvement)
- [許願](https://dreamcloud.ccwu.cc/forum/?c=feature)

[到討論區留言 →](https://dreamcloud.ccwu.cc/forum/)

### 圖片與著作權

本頁所有截圖、圖示與介面設計皆為 © 2026 Dreamcloud 團隊所有，保留所有權利，未以開放授權釋出。未經同意，請勿重製、轉載、改作，也不得用於 AI／機器學習訓練或生成仿作。圖片內含識別用數位標記。詳見 [COPYRIGHT.md](COPYRIGHT.md)。

## English

Dreamcloud has a round AMOLED screen under two inches, with a microphone and a speaker. A little dragon lives on it and grows when you look after it. Hold the button and talk to ask a question, or to hand a task to an AI assistant on your computer.

Development updates and feedback are on the website: [dreamcloud.ccwu.cc](https://dreamcloud.ccwu.cc/).

### Website

Each area has its own page.

| | Page | What it covers |
| --- | --- | --- |
| 01 | [Dragon](https://dreamcloud.ccwu.cc/dragon/) | Raise it from an egg to a world-ending dragon (滅世龍). Tilt-to-fly stages and duels |
| 02 | [AI Companion and AI Remote](https://dreamcloud.ccwu.cc/ai/) | Talk with an AI, or turn one sentence into a task for an assistant on your computer |
| 03 | [Steps and walking](https://dreamcloud.ccwu.cc/steps/) | Today's step ring, a 7-day chart, and a breakdown of each day |
| 04 | [Games](https://dreamcloud.ccwu.cc/games/) | Pac-Man-style maze (小精靈), Bridge Runner, Bomber, rock-paper-scissors, and tic-tac-toe. A keyboard or phone can be the controller |
| 05 | [Other apps](https://dreamcloud.ccwu.cc/apps/) | Messenger, walkie-talkie, vocabulary, number writing, Zhuyin practice, Zhuyin input, parent mode, and daily tools |
| 06 | [Updates](https://dreamcloud.ccwu.cc/updates/) | What changed, what is next, and common questions |
| 07 | [Forum](https://dreamcloud.ccwu.cc/forum/) | Bugs, questions, improvements, and wishes |

Round AMOLED under two inches · microphone and speaker · Wi‑Fi · motion and step counting · Traditional Chinese, Zhuyin, and English · parent mode

### What is inside

#### Dragon

Feed it, let it sleep, or hold to hug it. Life, hunger, mood, and stamina change with that care. The six stages are egg, baby, juvenile, youth, adult, and world-ending dragon. Each dragon has its own personality, level, and evolution stage.

Tilt the device to fly through sky and forest stages. You can also duel an NPC dragon. While the home screen is open, a friend's duel invite can still arrive.

After it hatches, you can talk to the dragon. Hold to speak on its home screen, and it answers by voice. It cannot talk while it is still an egg, or during a flight stage or a duel. For longer chats, open the AI Companion app.

[Dragon on the website →](https://dreamcloud.ccwu.cc/dragon/)

<p>
  <img src="docs/screenshots/dragon.png" width="180" alt="Pet dragon home">
  <img src="docs/screenshots/dragon-setup.png" width="180" alt="Name the dragon">
  <img src="docs/screenshots/flight-sky.png" width="180" alt="Sky stage">
  <img src="docs/screenshots/flight-forest.png" width="180" alt="Forest stage">
  <img src="docs/screenshots/duel.png" width="180" alt="Dragon duel">
</p>

Dragon on-device playtest, 4× speed

https://github.com/user-attachments/assets/afa90ef8-8004-4baf-8fd3-2d48d4a76f06

#### AI Companion and AI Remote

The companion listens while you hold to talk, then answers by voice. It connects to a mainstream AI service you choose. Voices include a Taiwanese accent, American English, and British English. If the online voice is unavailable, a backup voice takes over.

AI Remote turns one sentence into a task for an AI assistant on your computer. Pick the assistant, dictate or type with Zhuyin, then confirm. A spinning ring shows it is working. When it finishes, you can read the reply or hear a short spoken summary. Only assistants installed on that computer are listed. A pairing code is on by default, and you can turn it off on your home network. If you leave the screen, the reply comes back as a message bubble.

Talking with the dragon, AI Companion, and AI Remote need a network and a companion host, and AI chat also needs your own AI account. The host can be the Windows companion, the Android app, or a router host that stays on at home, so no computer or phone has to be running. Dragon care, flights, duels, games, and tools work on the device alone.

[AI on the website →](https://dreamcloud.ccwu.cc/ai/)

#### Steps and walking

Count steps on a wrist or in a pocket. If the sensor misses some steps, a backup method fills them in. The launcher draws today's steps as a ring, and the navigation bar shows the count too. The step counter and the daily goal are separate settings. Walking time counts continuous walking only.

The walking app shows the last seven days as bars. Tap a day for steps, continuous walking time, estimated distance, goal progress, and the hourly spread. Distance is an estimate.

[Steps on the website →](https://dreamcloud.ccwu.cc/steps/)

<p>
  <img src="docs/screenshots/walker.png" width="180" alt="Walking: seven-day steps">
  <img src="docs/screenshots/settings-steps.png" width="180" alt="Step goal and where the device is worn">
</p>

#### Games

In the Pac-Man-style maze game (小精靈), the mouth opens toward the way it moves. Tilt or swipe to steer, and you can queue the next turn. Each round starts with a countdown. The maze is orange-gold neon, and the music is original.

Bridge Runner can be played alone, or with a nearby second device. It has chapters, upper and lower paths, and checkpoints. Progress is still there the next time you open it.

Bomber, rock-paper-scissors, and tic-tac-toe are there too. Rock-paper-scissors and tic-tac-toe can be played against a nearby friend, or alone against the computer with "Play AI". A computer keyboard or an Android phone can be the controller for Bomber, dragon duel, the dragon map, and the maze game.

[Games on the website →](https://dreamcloud.ccwu.cc/games/)

<p>
  <img src="docs/screenshots/pacman.png" width="180" alt="Maze game, stage 1">
  <img src="docs/screenshots/bridge.png" width="180" alt="Bridge Runner: solo or co-op">
  <img src="docs/screenshots/bomber.png" width="180" alt="Bomber: place a bomb and break the brick walls">
  <img src="docs/screenshots/rps.png" width="180" alt="Rock-paper-scissors">
  <img src="docs/screenshots/tictactoe.png" width="180" alt="Tic-tac-toe">
</p>

#### Other apps

- **Messenger:** hold to talk. On the computer or Android app, connect LINE, Telegram, Discord, Slack, WhatsApp, WeCom, or Facebook Messenger.
- **Walkie-talkie:** pick a nearby friend, hold to talk, or send text. Devices on the same router send to each other directly first; when they are not on the same network, the router relays. Devices on the same router can talk in one walkie-talkie room even if they use different PINs.
- **Vocabulary:** see the word with Zhuyin, then hold and say it.
- **Number writing:** trace 1 through 100 along the dotted strokes and arrows. It can speak the number in Chinese and English. Writing still works when the voice is offline.
- **Zhuyin practice:** trace all 37 Zhuyin symbols, one stroke at a time, and hear each one.
- **Zhuyin keyboard:** split into left and right halves so the keys are larger, with a separate number pad.
- **Parent mode:** a password gate for which apps appear, how long they can be used, and a class schedule.
- **Clock and calculator:** alarm, stopwatch, and timer; a simple calculator and a scientific one.
- **Settings:** Wi‑Fi, brightness, volume, device name, clock sync, and language. Boot reconnects to a remembered network. Hold the power key for about one second to turn on. If the screen sticks, hold it for about six seconds to force power off.
- **Charging battery display:** when USB charging is plugged in while the device is off, the screen shows the battery percentage. It turns off after 5 seconds without a touch, and a short press of the power key or another touch brings it back. While USB is connected, hold the power key for about one second and release it to enter the normal system.

The Windows companion is one file. Double-click it, and the first launch walks through setup. The Android app can connect chat services, choose an English voice, and act as a game controller. Both show the firmware version on the device.

[Other apps on the website →](https://dreamcloud.ccwu.cc/apps/)

<p>
  <img src="docs/screenshots/walkie.png" width="180" alt="Walkie-talkie">
  <img src="docs/screenshots/messenger.png" width="180" alt="Messenger, connected">
  <img src="docs/screenshots/vocabulary.png" width="180" alt="Vocabulary with Zhuyin">
  <img src="docs/screenshots/clock.png" width="180" alt="Clock: alarm, stopwatch, timer">
</p>
<p>
  <img src="docs/screenshots/number-write-3.png" width="180" alt="Number writing: tracing 3, with Clear and Speak">
  <img src="docs/screenshots/number-write-4.png" width="180" alt="Number writing: stroke guide for 4">
  <img src="docs/screenshots/zhuyin-tutor.png" width="180" alt="Zhuyin practice: tracing ㄆ, first-stroke guide">
  <img src="docs/screenshots/zhuyin-tutor-wrong.png" width="180" alt="Zhuyin practice: stroke mismatch, tap Clear to rewrite">
</p>
<p>
  <img src="docs/screenshots/dragon-shadow.png" width="180" alt="Dragon pet home with ground shadow">
  <img src="docs/screenshots/bridge-round2.png" width="180" alt="Bridge Adventure: round two">
</p>
<p>
  <img src="docs/screenshots/pet-land-quartz.png" width="140" alt="Dragon pet home background: Quartz Peaks">
  <img src="docs/screenshots/pet-land-lumina.png" width="140" alt="Dragon pet home background: Lumina River">
  <img src="docs/screenshots/pet-land-purple.png" width="140" alt="Dragon pet home background: Purple Canyons">
  <img src="docs/screenshots/pet-land-ice.png" width="140" alt="Dragon pet home background: Ice Falls">
</p>
<p>
  <img src="docs/screenshots/zhuyin-left.png" width="180" alt="Zhuyin keyboard, left half">
  <img src="docs/screenshots/zhuyin-right.png" width="180" alt="Zhuyin keyboard, right half">
  <img src="docs/screenshots/zhuyin-numbers.png" width="180" alt="Zhuyin number pad">
  <img src="docs/screenshots/parent.png" width="180" alt="Parent mode">
</p>
<p>
  <img src="docs/screenshots/calculator-simple.png" width="180" alt="Simple calculator">
  <img src="docs/screenshots/calculator.png" width="180" alt="Scientific calculator">
  <img src="docs/screenshots/settings.png" width="180" alt="Settings">
</p>

### Hardware

Dreamcloud is based on the Waveshare [ESP32-S3-Touch-AMOLED-1.75C](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-1.75C). The round display, touch, speaker, microphone, Wi‑Fi, and six-axis sensor come from that board. Waveshare's documentation, schematic, and factory examples are on their docs site and in [waveshareteam/ESP32-S3-Touch-AMOLED-1.75C](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75C).

| | |
| --- | --- |
| Board | Waveshare ESP32-S3-Touch-AMOLED-1.75C |
| MCU | ESP32-S3R8, up to 240 MHz |
| Display | 1.75-inch 466×466 AMOLED, CO5300, QSPI |
| Touch | CST9217 capacitive controller |
| Audio | Onboard microphone and speaker |
| Wireless | 2.4 GHz Wi‑Fi, Bluetooth 5 LE |
| Motion | QMI8658 six-axis IMU (accelerometer and gyroscope) |
| Memory | 32 MB flash, 8 MB PSRAM |
| Connector | USB Type-C. The case has room for a battery |

### App icons

Top row: AI Companion, AI Remote, vocabulary, number writing, Zhuyin practice, pet dragon, walkie-talkie, messenger, Bridge Runner, maze game.  
Bottom row: Bomber, rock-paper-scissors, tic-tac-toe, clock, calculator, parent mode, settings.

The icons are in the [picture row above](#app-icons).

### Recent progress

The full log is on the [updates page](https://dreamcloud.ccwu.cc/updates/). The forum has the day-by-day notes.

- **Jan 1 (In development · Upcoming)**
  - **Dragon ARPG Two-Player Co-op & Trading**: added a Solo Adventure / Co-op Raid lobby to pair two watches into the same dungeon with first-to-pick-up item ownership, distinct partner dragon colors, partner HP & signal bars, and room-clear revives. Added co-op item trading (request → agree → dual-offer window with quantities or one-way gifts; both sides must confirm, auto-cancelled on disconnect) and item-library quantity badges.
  - **Pixel-Fantasy UI Refresh (ARPG & Bridge)**: redesigned Dragon ARPG with rounded bordered buttons, 3-state action icon (claw/fireball/dash), 6-element totems with overlapping plaques, scroll menu badge, 3-view dragon sprites matching your pet's color, and a Right-hand / Left-hand UI toggle; restyled Bridge Runner's lobby, pause, game-over, item library, parchment controls and HUD badges to match.
  - **New Elemental Potions, Chest Rainbow & Recovery Potion**: added 6 elemental conversion potions (Fire, Water, Wood, Thunder, Dark, Ice), 5 utility items (Gale Feather, Quartz Shield, Star Magnet, Dragonfire Bomb, Treasure Compass), disguised hidden chests, plus rare chest-only **Rainbow** drops (~1/50, using the flight-map fireball badge frame with a rainbow center, used on the pet home screen to recolor your dragon) and **Recovery Potions** (spend 1 on defeat to avoid weakness).
  - **Bridge Runner 6 Chapters, Items & 3-Tier Gear**: expanded to 6 chapters (adding Ch.3 Phantom Mist Span with Mist Wisps and Ch.5 Ember Rift Bridge with Ember Slimes, plus Shadow Lancers in Ch.4 Bell Tower), with 4 pickup items (Gold Spark, Heart, Blue Flame, Throwing Knives) and 3 switchable gear tiers (Short Blade, Tempest Silver, Solar Dragon) cataloged in the new Item Library.
  - **Analog Clock Face & Polish**: added a persistent Digital / Analog watch face switch in Clock and Settings; added a high-contrast status capsule on the pet home screen for bright scenes; unified hourglass loading animation, improved sky-cloud/forest/Duel rendering performance, fixed ARPG menu/library freezes, and audited English UI text.

<p>
  <img src="docs/screenshots/arpg-hud-20270101.jpg" width="210" alt="Dragon ARPG pixel-fantasy HUD">
  <img src="docs/screenshots/arpg-coop-lobby-20270101.png" width="210" alt="Dragon ARPG Solo / Co-op lobby">
  <img src="docs/screenshots/arpg-coop-hud-20270101.jpg" width="210" alt="Dragon ARPG co-op HUD with partner HP and signal bars">
  <img src="docs/screenshots/arpg-hand-menu-20270101.jpg" width="210" alt="Dragon ARPG pause menu with Right/Left-hand UI toggle">
</p>
<p>
  <img src="docs/screenshots/arpg-trade-req-20270101.jpg" width="210" alt="Co-op trade request dialog">
  <img src="docs/screenshots/arpg-trade-win-20270101.jpg" width="210" alt="Co-op dual-offer trade window">
  <img src="docs/screenshots/arpg-trade-qty-20270101.png" width="210" alt="Trade quantity picker">
  <img src="docs/screenshots/arpg-library-20270101.jpg" width="210" alt="ARPG Item Library with quantity badges">
</p>
<p>
  <img src="docs/screenshots/arpg-chest-drops-20270101.png" width="420" alt="Dragon ARPG rare chest drops: Rainbow and Recovery Potion">
  <img src="docs/screenshots/arpg-items-20270101.png" width="420" alt="Dragon ARPG 6 elemental potions, 5 utility items and hidden chests">
</p>
<p>
  <img src="docs/screenshots/arpg-elem-badges-20270101.png" width="420" alt="6 element totem medallions and plaques">
  <img src="docs/screenshots/bridge-chapters-20270101.png" width="420" alt="Bridge Runner 6 chapters overview">
</p>
<p>
  <img src="docs/screenshots/bridge-items-20270101.png" width="420" alt="Bridge Runner items and 3-tier gear">
  <img src="docs/screenshots/bridge-fantasy-20270101.png" width="200" alt="Bridge Runner pixel-fantasy lobby UI">
  <img src="docs/screenshots/clock-analog-20270101.png" width="200" alt="Clock app Analog watch face mode">
  <img src="docs/screenshots/pet-capsule-20270101.png" width="200" alt="Pet home screen high-contrast top status capsule">
</p>

<sub>In-development preview; final version may differ.</sub>

- **Dec 31** Expanded Bridge Runner from 4 to 6 chapters (adding Phantom Mist Span and Ember Rift Bridge), introduced 3 new enemy types (Mist Wisp, Shadow Lancer, and Ember Slime) plus a 3-tier unlockable gear appearance system, and optimized HUD/screen redraws. Added Kick, Pierce, and Remote Detonate power-ups to Bomber, upgraded solo play into a multi-stage progression with Hard Mode, and added 3 map themes, symmetric warp pads, curse passing, and late-match Sudden Death shrinking rings (with 1.2x BGM tempo boost). Expanded Dragon ARPG to 6 biomes with varied terrain (ponds, grass, rocks, caves, ruins) and 8 elemental monsters, added chest Rainbow drops and Recovery Potions, and added Item Libraries to both ARPG and Bridge.
- **Dec 30** Upgraded the dragon to articulated multi-part motion with roughly double the animation smoothness, plus over a dozen interactive actions triggered by voice or swipe gestures (fire breath, waving, tail wag, shy blush, dancing, stretching, bowing, and more). Added a first-boot language picker, improved shadow and mirror rendering efficiency, unified Zhuyin formatting for vocabulary lookup, and made router-host walkie-talkie responses more immediate.
- **Dec 29** The dragon death screen now stays connected so you can restore your dragon from the host, and manually exporting a dead dragon or fresh egg no longer overwrites the latest live-dragon backup. Fixed rainbow counts resetting on restore, host backup handling, memory sync and anniversary detection, and improved display isolation and per-watch backup restores when multiple watches share a PIN on the router host.
- **Dec 28** Added the Dragon Memory system, stored right on the watch so it carries across computer, phone, and router hosts. Each dragon grows its own personality and bond level from daily play, steps, and chats, remembering habits, milestones, notes, and a diary, with background summarization when full. Computer, phone, and router hosts now auto-backup the dragon on connect and support manual restore (excluding spoken quotes for privacy).
- **Dec 27** After clearing round 1 of Bridge Runner, players can now choose between Moonlight mode and Night mode instead of being locked in, and toggle between Candlelight and Moonlight anytime from the Pause or Game Over menu.
- **Dec 21** Walkie-talkie playback volume through the router host is about 30% louder, making voice messages easier to hear.
- **Dec 20** Released the offline test build for standalone device tryouts without a companion host, with lower standby power draw and cooler off-state charging. The router host gained LINE voice sending and more direct home-network connections, and fixed an issue where dragon rainbow items could carry over from old saves.
- **Dec 17** Bridge Runner got an 8-bit retro look, simpler controls, and spike/spring obstacles. The dragon now breathes fire on its own when happy and responds more easily to double-taps. Added an extra AI service option on hosts, and fixed occasional issues with egg progress, rainbow counts, and home-screen paging.
- **Dec 13** Faster screen updates and quicker touch response. Fixed curved strokes in number writing and Zhuyin handwriting sometimes being recorded as straight lines.
- **Dec 7** Added the router host, so AI features work without a computer or phone running. Walkie-talkie devices on the same router can talk to each other, and the router relays when they are on different networks. A device update page was added to the website.
- **Dec 4** Tic-tac-toe and rock-paper-scissors added "Play AI" for solo play. The battery level shows while charging from the off state. The top status bar now needs a longer downward swipe, so it opens less often by accident.
- **Nov 26** Fixed rock-paper-scissors and tic-tac-toe sometimes crashing when opened. The dragon now saves its state right before it dies, as a backup.
- **Nov 19** Fixed walkie-talkie, messenger, and vocabulary sometimes failing to open with a low-resource message.
- **Nov 13** Faster startup and more responsive touch. Added an "AI Companion" voice chat screen for Android TV.
- **Oct 28** Messenger uses the envelope icon. Number writing and Zhuyin practice were added.
- **Oct 26** New device screenshots on the website, including Bridge Runner and the walking goals.
- **Oct 25** Bridge Runner can invite a nearby device for co-op.
- **Oct 21** Gemini, ChatGPT, and Claude can talk inside the computer app. Walking gained an hourly step chart.
- **Oct 19** Hold the power key for about one second to turn on. Hold for about six seconds to force power off.
- **Oct 16** The walking app arrived. The Windows companion became a single file.
- **Oct 13** Messenger can choose which chat service to connect, from the computer app.

### Early update history (May 10 – Oct 11, 2026)

The Dreamcloud project started on May 10, 2026. These are the daily highlights from the early development period (May 10 to Oct 11, 2026), including updates to the device, the Windows host and the Android host, listed separately from "Recent progress" above. The full log is in the "Early update history" section of the [updates page](https://dreamcloud.ccwu.cc/updates/).

<details>
<summary>Show early update history (57 days)</summary>

- **Oct 11** Better recognition of AI Remote replies
- **Oct 10** Interface display fixes
- **Oct 9** Dragon cloud scene
- **Oct 5** AI replies no longer include source links
- **Oct 3** Device updates from the computer app
- **Oct 2** Dragon memory
- **Sep 21** More reliable AI Remote replies
- **Sep 20** Dragon progress backup, power-off app
- **Sep 19** Dragon egg hatching, dragon naming
- **Sep 14** More responsive touch, smoother dragon games
- **Sep 13** Game match display improvements
- **Sep 12** System settings grouped into categories
- **Sep 11** Host interface language switching
- **Sep 10** Dragon voice, dragon menu icon
- **Sep 9** Interface language switching, boot animation, new app icons
- **Sep 8** AI Remote, Zhuyin voice input
- **Sep 2** AI replies shown paragraph by paragraph
- **Sep 1** Companion app redesign, walkie-talkie push-to-talk
- **Aug 31** Companion app starts with Windows, walkie-talkie history
- **Aug 28** Windows companion app
- **Aug 26** More natural dragon movement
- **Aug 11** Vocabulary screen improvements
- **Aug 5** Zhuyin display adjustments
- **Aug 2** Parent mode, Zhuyin shown with AI replies
- **Aug 1** Game background music, small dragon animations
- **Jul 30** Walkie-talkie device filtering
- **Jul 29** Engineering calculator, steadier walkie-talkie
- **Jul 28** Walkie-talkie arrives
- **Jul 26** Zhuyin input, parent mode
- **Jul 25** Bomber game
- **Jul 23** Vocabulary learning, color fonts
- **Jul 22** Android host app arrives
- **Jul 19** Rock-paper-scissors, dragon fireballs
- **Jul 18** Tic-tac-toe, dragon duels
- **Jul 17** Tic-tac-toe, dragon map
- **Jul 16** LINE messages show the device name
- **Jul 11** Dragon egg interaction
- **Jul 10** Dragon progress saving
- **Jul 6** Dragon app takes shape
- **Jul 5** Dragon growth and exploration
- **Jun 28** Pixel dragon pet
- **Jun 11** Pixel-style digital pet
- **Jun 4** Choice of AI services
- **Jun 3** More reliable app closing
- **May 31** Clock app
- **May 29** Early pet battles
- **May 27** Steadier LINE controls, early clock
- **May 26** LINE voice messaging
- **May 23** Digital pet arrives
- **May 22** Volume confirmation tone
- **May 21** Screen burn-in protection
- **May 19** Steadier AI expressions, Wi-Fi icon color fixed
- **May 17** More stable AI companion
- **May 15** More reliable push-to-talk
- **May 14** AI companion layout centered, steadier conversations
- **May 13** AI replies streamed sentence by sentence
- **May 10** AI voice companion takes shape

</details>

### Questions

**Does it work without internet?**  
Raising the dragon, flights, duels, games, and tools all work. Talking with the dragon and the AI features need a network and a companion host: the computer app, the Android app, or the router host.

**Is it OK for kids?**  
Yes. Password-protected parent mode lets you choose which apps show and set class hours, and the interface includes Zhuyin.

**Do I have to wear it on my wrist to count steps?**  
No. A pocket works too; just pick it in settings.

**What do I install on the computer?**  
One Windows program file; double-click to run. AI features and the keyboard controller use it. Messenger and the controller can use the Android app instead. AI features can also use a router host that stays on at home, so no computer has to be running.

**Are the pictures from a real device?**  
Yes, all real screenshots. It is still in development, so the final version may look a little different.

### Tell us

Bugs, confusing spots, and things you wish it could do are all welcome. Guests can post without an account.

- [Report a bug](https://dreamcloud.ccwu.cc/forum/?c=bug)
- [Ask a question](https://dreamcloud.ccwu.cc/forum/?c=question)
- [Suggest an improvement](https://dreamcloud.ccwu.cc/forum/?c=improvement)
- [Make a wish](https://dreamcloud.ccwu.cc/forum/?c=feature)

[Open the forum →](https://dreamcloud.ccwu.cc/forum/)

### Images and copyright

All screenshots, icons and interface designs on this page are © 2026 Dreamcloud team, all rights reserved, and are not released under an open license. Do not copy, repost or adapt them, or use them for AI / machine-learning training or generative imitation, without permission. Images carry identifying digital marks. See [COPYRIGHT.md](COPYRIGHT.md).

