# ScreenPinch

**[English](#english)** · **[简体中文](#简体中文)** · **[日本語](#日本語)** · **[한국어](#한국어)** · **[ภาษาไทย](#ภาษาไทย)**

ScreenPinch 是 Windows 10／11 的免費截圖工具，常駐在系統匣。截圖、標註、把截圖釘在桌面上、辨識文字與翻譯、長截圖、錄製 GIF 與螢幕影片，都在同一個小程式裡完成。免安裝，解壓縮就能用。

![截圖與標註](screenshots/capture-annotate.png)

## 目錄

- [快速開始](#快速開始)
- [截圖](#截圖)
- [標註](#標註)
- [輸出](#輸出)
- [貼圖](#貼圖)
- [長截圖](#長截圖)
- [文字辨識（OCR）](#文字辨識ocr)
- [翻譯](#翻譯)
- [錄製 GIF 與螢幕錄影](#錄製-gif-與螢幕錄影)
- [更多工具](#更多工具)
- [設定](#設定)
- [快捷鍵](#快捷鍵)
- [隱私](#隱私)
- [常見問題](#常見問題)
- [授權](#授權)
- [贊助](#贊助)

## 快速開始

1. 到 [Releases](../../releases/latest) 下載 `ScreenPinch-<版本>-win64.zip`。
2. 解壓縮到任一資料夾，執行 `ScreenPinch.exe`。不需要安裝，也不需要另外安裝 Visual C++ 執行環境。
3. 系統匣出現圖示後：
   - 按 **F1** 截圖，拖曳框選範圍，或直接點一下偵測到的視窗。
   - 選好範圍後按 **Enter** 或 **Ctrl+C** 複製、**Ctrl+S** 存檔、**F3** 釘在桌面上。
   - 按 **F3**（沒有在截圖時）把剪貼簿裡的圖片、文字或色碼貼成貼圖。
4. 系統匣圖示按右鍵可以開啟設定、截圖歷史、使用說明等。完整說明在程式資料夾的 `使用說明.md`。

**系統需求**：Windows 10／11 64 位元。

**更新**：有新版時會跳出通知（也可以從系統匣「檢查更新…」手動檢查）。下載新的 zip 解壓縮，把舊資料夾裡的 `data` 資料夾複製到新資料夾，設定、截圖歷史與貼圖就會接上。

**資料存放位置**：預設是可攜模式，設定、截圖歷史、貼圖都存在程式旁的 `data` 資料夾，整個資料夾可以帶著走；取消可攜模式後改存在 `%LOCALAPPDATA%\ScreenPinch`。

**移除**：結束程式後刪除整個資料夾即可。若開過「開機時自動啟動」，請先在設定中取消。

## 截圖

- **框選**：按 F1 後拖曳框選，放開後可以拖曳邊框與控制點調整；方向鍵移動 1 像素，Ctrl／Ctrl+Shift＋方向鍵調整邊緣。
- **自動偵測**：滑鼠移過去就框住視窗，滾輪可以逐層選取視窗裡的按鈕、面板等介面元素。截整個視窗時保留 Windows 11 的圓角與陰影。
- **放大鏡與取色**：框選前顯示游標附近的放大畫面與色碼，按 C 複製色碼、Shift 切換 RGB／HEX。
- **指定大小**：直接輸入數字（例如 `1920x1080`）設定選取範圍。
- **快速截圖**：Ctrl+F1 截整個螢幕、Ctrl+Shift+F1 截目前的視窗；也可以截取上一次的範圍、延遲 3／5／10 秒截圖。
- **形狀截圖**（V）：拖曳畫自由形狀或點出多邊形，只輸出形狀裡面的畫面，外面透明。
- **多螢幕**：不同縮放比例、直立螢幕與 HDR 螢幕都能正確擷取。
- **游標**：可以選擇是否把滑鼠游標一起截進去，截圖中按「`」切換。

## 標註

選好範圍後，下方工具列就是標註工具：

| 工具 | 快捷鍵 | 說明 |
|---|---|---|
| 矩形／橢圓 | R／E | 可填滿；Shift 畫正方形、正圓 |
| 直線／箭頭／曲線箭頭 | L／A／W | 箭頭有 6 種樣式；Shift 固定 45° |
| 鉛筆／螢光筆 | P／M | 自由描繪、半透明重點 |
| 文字／對話框 | T／Q | 粗體、斜體、3 套內建字型、描邊與底色；對話框 7 種樣式，可旋轉 |
| 序號 | N | 自動遞增的 ①②③ |
| 圖章 | I | 12 種符號與 6 種文字章（OK、NG、重要、已確認…） |
| 馬賽克／模糊 | X／B | 矩形或筆刷，可調強度 |
| 聚光燈／放大鏡 | S／Z | 讓重點以外變暗、局部放大 |
| 像素尺規 | U | 量測距離 |
| 橡皮擦／智慧擦除文字 | D／K | 擦除標註；把畫面上的文字抹掉並補上背景 |
| 自動遮蔽敏感資訊 | Ctrl+M | 一鍵遮住 Email、電話、身分證字號、信用卡號、地址等 |

- 畫好的標註可以再點選、拖曳、調整大小、改顏色與粗細，全部可以復原（Ctrl+Z）。
- 滾輪調整粗細或字級，數字鍵 1～8 切換顏色，也可以輸入任意色碼。
- 每個工具會記住自己的顏色、粗細與樣式。
- 工具列的按鈕順序與顯示可以在設定中自訂。

| 箭頭與對話框樣式 | 圖章 |
|---|---|
| ![箭頭與對話框樣式](screenshots/annotation-styles.png) | ![圖章](screenshots/stamps.png) |

## 輸出

- **複製**（Enter／Ctrl+C）：圖片立刻放進剪貼簿，貼到聊天軟體、文件都很快。
- **存檔**（Ctrl+S）：PNG、JPG、BMP、WebP；可設定預設資料夾與檔名規則，或不跳對話框直接存檔。
- **存檔並剪下**（Ctrl+X）：存檔後以「剪下」放進剪貼簿，到資料夾按 Ctrl+V 就能搬移檔案。
- **釘到桌面**（F3／Ctrl+T）：在原位置變成貼圖。
- **外框與浮水印**：輸出時自動加上陰影、白框、漸層背景等外框，也可以加上文字或 Logo 浮水印（可選位置、大小、透明度，或斜向平鋪）。
- **截圖歷史**：最近輸出的截圖會自動保留（預設 30 張），可以重新釘到桌面、複製，或把多張上下／左右拼接成一張。

![截圖歷史](screenshots/history.png)

## 貼圖

把截圖或剪貼簿內容釘在所有視窗的最上層，方便對照資料或當作參考圖。

- 拖曳移動，滾輪縮放，Ctrl+滾輪調整透明度；可以旋轉、翻轉、裁剪。
- **滑鼠穿透**：讓貼圖不擋住下面的視窗操作（Ctrl+Shift+T 切換）。
- **群組**：把貼圖分成 1～5 組，一次隱藏或顯示；多選貼圖後可以一起移動，移動時會自動對齊。
- **在貼圖上標註**：按空白鍵進入標註模式。
- **直接選字**：Ctrl+Shift+O 辨識貼圖上的文字後，可以像網頁一樣拖曳選字並複製。
- 剪貼簿裡的文字、HTML、色碼也能貼成貼圖；重新開機後貼圖會自動恢復；不小心關掉的貼圖可以從系統匣復原。

| 貼圖右鍵選單 | 在貼圖上選字 |
|---|---|
| ![貼圖右鍵選單](screenshots/pin-menu.png) | ![在貼圖上選字](screenshots/pin-text-select.png) |

## 長截圖

截圖時按 Ctrl+L（或工具列的長截圖按鈕），可以截取需要捲動才看得完的網頁、文件、表格。

- 自動捲動或自己用滾輪捲動，程式會自動拼接。
- 會處理固定不動的頁首、頁尾、側欄與捲軸，避免重複出現。
- 支援橫向捲動的長截圖。
- 完成後在預覽視窗複製、存檔或釘到桌面。

![長截圖預覽](screenshots/long-screenshot.png)

## 文字辨識（OCR）

- 內建 PP-OCRv6 模型，**在電腦上辨識、不需要連網**，支援繁體中文、簡體中文、英文、日文等。
- 截圖中按 Ctrl+O，或對貼圖按右鍵「辨識文字」；結果視窗可以編輯、複製全部或保留表格格式。
- **文字擷取**（Ctrl+Shift+X）：框選範圍後直接把辨識出的文字放進剪貼簿。
- 也可以改用 Windows 內建的文字辨識。

![文字辨識與翻譯](screenshots/ocr-translate.png)

## 翻譯

- OCR 結果視窗按「翻譯」，原文與譯文並排顯示。
- **擷取並翻譯**（Ctrl+Shift+Y）：框選範圍後，譯文卡片直接顯示在旁邊；截圖時按 Y 可以連續翻譯好幾個地方。
- 翻譯引擎：Google 翻譯（免費、非官方，可能隨時失效）、Microsoft Translator、DeepL、Claude、ChatGPT、Gemini。後五種需要自己申請金鑰；AI 引擎可以選模型與思考程度，也能直接看圖翻譯。
- 依原文自動決定翻譯方向（例如中文翻英文、其他語言翻中文），支援 14 種目標語言。
- **備援順序**：預設引擎失敗時，自動依序改用下一個引擎。

| 擷取並翻譯 | 翻譯設定與備援順序 |
|---|---|
| ![譯文卡片](screenshots/translate-card.png) | ![翻譯設定](screenshots/settings-translate.png) |

## 錄製 GIF 與螢幕錄影

**錄製 GIF**（Ctrl+Shift+G，或截圖時 Ctrl+G）

- 框選範圍或整個螢幕錄成 GIF，每秒 10／15／20 張，最長 60 秒。
- 錄完可以拖曳時間軸剪掉開頭和結尾，再複製檔案或存檔。

**螢幕錄影**（Ctrl+Shift+R，或截圖時 Ctrl+R）

- 錄成 MP4 或 MKV，可錄系統聲音與麥克風，可暫停；可以錄整個螢幕、選取範圍或指定視窗。
- 錄影時可以顯示滑鼠點擊與按下的快捷鍵、游標光暈，點擊時自動放大；也能邊錄邊用螢幕畫筆畫重點。
- 錄完在小型剪輯器裡刪除不要的段落、加入文字說明、分割或轉成 GIF，一次另存。

| 錄影中 | 錄影剪輯 |
|---|---|
| ![錄影面板](screenshots/record-panel.png) | ![錄影剪輯](screenshots/video-editor.png) |

![GIF 剪頭尾](screenshots/gif-editor.png)

## 更多工具

- **條碼／QR Code 解碼**（Ctrl+B）：網址要按了才開啟。
- **步驟截圖**：連續截好幾張，自動加上「步驟 1、2、3…」，組成一張長圖或匯出成 Word 文件。
- **螢幕畫筆**（Ctrl+Shift+P）：直接在畫面上畫重點，適合簡報或教學。
- **螢幕放大鏡**：放大游標附近的畫面。
- **開啟圖片標註**：從系統匣或檔案總管開啟本機圖片，用同一套工具標註。

## 設定

設定視窗分成一般、快捷鍵、截圖、工具列、輸出、錄製、通知、翻譯八頁。每一頁都可以單獨還原預設值；設定可以匯出、匯入，介面語言可選繁體中文、简体中文、English、日本語、한국어、ไทย。

| 一般 | 浮水印 |
|---|---|
| ![設定](screenshots/settings.png) | ![浮水印設定](screenshots/settings-watermark.png) |

## 快捷鍵

全域快捷鍵（任何時候都能用，全部可以在設定中修改）：

| 按鍵 | 功能 |
|---|---|
| F1 | 截圖 |
| F3 | 把剪貼簿內容貼成貼圖 |
| Shift+F3 | 隱藏／顯示所有貼圖 |
| Ctrl+F1／Ctrl+Shift+F1 | 快速截取整個螢幕／目前的視窗 |
| Ctrl+Shift+X | 文字擷取 |
| Ctrl+Shift+Y | 擷取並翻譯 |
| Ctrl+Shift+G | 錄製 GIF |
| Ctrl+Shift+R | 螢幕錄影 |
| Ctrl+Shift+P | 螢幕畫筆 |
| Ctrl+Shift+T | 切換游標下貼圖的滑鼠穿透 |

截圖畫面中按 **H** 可以看全部快捷鍵：

![快捷鍵總覽](screenshots/shortcuts.png)

## 隱私

- ScreenPinch 不收集任何使用資料，沒有帳號、廣告或自動上傳。
- **檢查更新**：啟動後每天最多向 GitHub 查詢一次最新版本號，不傳送任何個人資料，有新版時以通知提醒（不會自動下載）。可在「設定 → 一般」取消「自動檢查更新」。
- **翻譯**：會把辨識出來的文字（看圖翻譯時是整張截圖）傳到你選的翻譯服務。第一次翻譯前會先詢問；含有機密或個人資料的內容請先確認可以傳到外部服務。
- 翻譯服務的金鑰以 Windows 的 DPAPI 加密保存，只有目前的 Windows 使用者解得開。
- 文字辨識、自動遮蔽、條碼解碼都在電腦上完成，不會連網。
- 截圖歷史可能含有敏感畫面，可在設定中關閉或調整保留張數。

## 常見問題

- **按 F1 沒反應**：F1 可能被其他程式佔用，到「設定 → 快捷鍵」換一個。只在某些視窗上沒反應時，那個視窗可能是以系統管理員身分執行，可以在「設定 → 一般」勾選「以系統管理員身分執行」。
- **防毒軟體或 SmartScreen 警告**：ScreenPinch 沒有程式碼簽章，第一次執行時 Windows 可能顯示「Windows 已保護您的電腦」，按「其他資訊 → 仍要執行」即可。
- **翻譯失敗**：免費的 Google 翻譯不是官方服務，可能暫時無法使用；可以在「設定 → 翻譯」填入其他引擎的金鑰並設定備援順序。
- **長截圖接不起來**：捲動慢一點，或改用手動捲動；網頁有動畫時先等它停下來。
- **回報問題**：請在 [Issues](../../issues) 回報。系統匣右鍵 →「收集診斷資訊…」會在桌面產生診斷 zip（路徑、使用者名稱、電腦名稱都已去除，不含截圖），可以附上。

## 授權

- ScreenPinch 是免費軟體，個人與商業用途都可以免費使用，詳見 [LICENSE.txt](LICENSE.txt)。
- 第三方元件依各自的授權使用，授權全文在程式資料夾的 `licenses\` 與 `fonts\`：
  - [Qt](https://www.qt.io/) 6.11.3（LGPL-3.0，動態連結，可自行替換 DLL）
  - [zxing-cpp](https://github.com/zxing-cpp/zxing-cpp)（Apache-2.0）
  - [ONNX Runtime](https://github.com/microsoft/onnxruntime)（MIT）
  - [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) PP-OCRv6 模型（Apache-2.0）
  - 思源黑體、思源宋體、霞鶩文楷（SIL Open Font License 1.1）
  - Microsoft Visual C++ 執行環境（Microsoft 可轉散發檔案）

## 贊助

如果 ScreenPinch 對你有幫助，歡迎[請我喝杯咖啡](https://portaly.cc/aiforme1225/support)（[Ko-fi](https://ko-fi.com/aiforme1225)）。設定視窗左上角也有贊助按鈕。

---

## English

ScreenPinch is a free screenshot tool for Windows 10/11. It sits in the system tray and lets you capture, annotate, pin screenshots on top of other windows, recognize and translate text, take scrolling screenshots, and record GIFs and screen videos. Portable: just unzip and run. (The screenshots above show the Chinese UI; switch to English, Simplified Chinese, Japanese, Korean or Thai in Settings → General → UI language.)

### Getting started

1. Download `ScreenPinch-<version>-win64.zip` from [Releases](../../releases/latest).
2. Unzip it anywhere and run `ScreenPinch.exe`. No installation and no separate Visual C++ runtime needed.
3. Press **F1** to capture: drag a region or click a detected window, then press **Enter**/**Ctrl+C** to copy, **Ctrl+S** to save or **F3** to pin. Press **F3** at other times to pin the clipboard content.
4. Right-click the tray icon for Settings, capture history and the user guide (`UserGuide.md` in the program folder).

**Updates**: you get a notification when a new version is out (or use "Check for updates…" in the tray menu). Unzip the new version and copy the `data` folder from the old program folder into the new one to keep your settings, history and pins.

**Data location**: portable mode is on by default, so everything is stored in the `data` folder next to the program. Without portable mode, data goes to `%LOCALAPPDATA%\ScreenPinch`. To uninstall, quit the program and delete its folder (turn off "Start with Windows" first if you enabled it).

### Features

- **Capture**: windows and UI elements are detected automatically (scroll to pick nested elements); magnifier and color picker; arrow-key nudging; type an exact size such as `1920x1080`; full-screen and active-window quick capture, delayed capture, repeat last region, freehand/polygon shaped capture with a transparent outside. Multiple monitors, mixed scaling, portrait monitors and HDR are supported.
- **Annotate**: rectangle, ellipse, line, arrow (6 styles), curved arrow, pencil, highlighter, text and callouts (7 styles, rotatable), numbers, 18 stamps, mosaic, blur, spotlight, magnifier, pixel ruler, eraser, smart text erase, and automatic redaction of emails, phone numbers, ID and card numbers, addresses and more (Ctrl+M). Annotations stay editable and everything can be undone. Each tool remembers its own color and style; the toolbar is customizable.
- **Output**: copy (the image is on the clipboard instantly), save as PNG/JPG/BMP/WebP with file-name patterns, save-and-cut to move the file with Ctrl+V, pin in place, automatic frames and shadows, text or logo watermarks, and a capture history (30 by default) that can stitch several captures together.
- **Pin**: keep screenshots or clipboard content (images, text, HTML, color codes) on top of all windows. Zoom, rotate, flip, crop, opacity, click-through, groups 1–5, multi-select with snapping, annotate on a pin, and select text directly on a pin. Pins are restored after a restart, and closed pins can be brought back.
- **Scrolling capture** (Ctrl+L): automatic or manual scrolling with automatic stitching that handles fixed headers, footers, sidebars and scroll bars; horizontal scrolling too.
- **OCR**: the bundled PP-OCRv6 model runs on your PC with no internet connection, for Traditional/Simplified Chinese, English, Japanese and more, including tables. Ctrl+Shift+X copies recognized text straight to the clipboard. Windows' built-in OCR is available as an alternative.
- **Translation**: side-by-side translation in the OCR window, or a translation card next to the selection (Ctrl+Shift+Y; press Y while capturing to translate several spots). Engines: Google Translate (free, unofficial, may stop working at any time), Microsoft Translator, DeepL, Claude, ChatGPT and Gemini (the last five need your own API key; AI engines support model choice and image translation). The target language follows the source text, 14 languages are available, and a fallback order is used when an engine fails.
- **GIF recording** (Ctrl+Shift+G): 10/15/20 fps, up to 60 seconds, with trimming.
- **Screen recording** (Ctrl+Shift+R): MP4 or MKV with system audio and microphone, pause, full screen, region or a single window; show clicks and keystrokes, cursor highlight and auto-zoom on clicks; afterwards delete segments, add captions, split or convert to GIF in a small editor.
- **More**: barcode/QR code decoding, step-by-step capture exported to an image or Word, screen pen, screen magnifier, open local images for annotation.
- **Settings**: eight pages, per-page reset, export/import, UI in Traditional Chinese, Simplified Chinese, English, Japanese, Korean and Thai; every shortcut can be changed. Press **H** while capturing to see all shortcuts.

### Privacy

No telemetry, accounts, ads or uploads. ScreenPinch asks GitHub for the latest version number at most once a day (no personal data; can be turned off in Settings → General). OCR, redaction and barcode decoding run locally. Translation sends the recognized text (or the whole screenshot for image translation) to the service you choose, after asking you the first time. API keys are encrypted with Windows DPAPI. The capture history can be turned off in Settings.

### FAQ

- **F1 does nothing**: another program may be using F1; pick another key in Settings → Shortcuts. If it fails only over certain windows, they may be running as administrator; enable "Run as administrator" in Settings → General.
- **SmartScreen warning**: ScreenPinch is not code-signed, so Windows may show "Windows protected your PC" the first time. Click "More info → Run anyway".
- **Bug reports**: please use [Issues](../../issues). Tray menu → "Collect diagnostic info…" creates a zip on the desktop with paths, user name and computer name removed and no screenshots.

### License

Freeware, free for personal and commercial use; see [LICENSE.txt](LICENSE.txt). Third-party components are used under their own licenses (Qt under LGPL-3.0, zxing-cpp and PaddleOCR under Apache-2.0, ONNX Runtime under MIT, fonts under SIL OFL 1.1); full texts are in the `licenses\` and `fonts\` folders.

### Support

If ScreenPinch helps you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/aiforme1225).

---

## 日本語

ScreenPinch は Windows 10／11 用の無料スクリーンショットツールです。通知領域に常駐し、キャプチャ、注釈、デスクトップへのピン留め、文字認識と翻訳、スクロールキャプチャ、GIF と画面録画をひとつの小さなアプリで行えます。インストール不要で、展開するだけで使えます。（上のスクリーンショットは中国語の画面です。「設定 → 一般 → 表示言語」で日本語に切り替えられます。）

### はじめに

1. [Releases](../../releases/latest) から `ScreenPinch-<バージョン>-win64.zip` をダウンロードします。
2. 任意の場所に展開して `ScreenPinch.exe` を実行します。インストールも Visual C++ ランタイムの別途導入も不要です。
3. **F1** でキャプチャ：範囲をドラッグするか検出されたウィンドウをクリックし、**Enter**／**Ctrl+C** でコピー、**Ctrl+S** で保存、**F3** でピン留めします。それ以外のときに **F3** を押すと、クリップボードの内容をピン留めします。
4. 通知領域のアイコンを右クリックすると、設定、キャプチャ履歴、使い方（プログラムフォルダーの `UserGuide-ja.md`）を開けます。

**更新**：新しいバージョンが出ると通知でお知らせします（通知領域のメニューの「更新を確認…」でも確認できます）。新しいバージョンを展開し、古いプログラムフォルダーの `data` フォルダーを新しいフォルダーにコピーすると、設定、履歴、ピン留め画像を引き継げます。

**データの場所**：既定でポータブルモードがオンなので、すべてプログラムの隣の `data` フォルダーに保存されます。ポータブルモードでない場合は `%LOCALAPPDATA%\ScreenPinch` に保存されます。アンインストールはプログラムを終了してフォルダーを削除するだけです（「Windows 起動時に自動で開始」をオンにしていた場合は先にオフにしてください）。

### 主な機能

- **キャプチャ**：ウィンドウと UI 要素を自動検出（ホイールで入れ子の要素を選択）、拡大鏡とカラーピッカー、方向キーでの微調整、`1920x1080` のようなサイズ指定、画面全体／アクティブウィンドウのクイックキャプチャ、遅延キャプチャ、前回の範囲、外側を透明にする自由形状／多角形のキャプチャ。複数モニター、異なる拡大率、縦向きモニター、HDR に対応。
- **注釈**：四角形、楕円、直線、矢印（6 種類）、曲線矢印、鉛筆、蛍光ペン、テキストと吹き出し（7 種類、回転可）、番号、18 種類のスタンプ、モザイク、ぼかし、スポットライト、拡大鏡、ピクセル定規、消しゴム、スマート文字消去、メールアドレス・電話番号・身分証やカード番号・住所などの自動マスク（Ctrl+M。検出ルールは台湾の書式向け）。注釈は後から編集でき、すべて元に戻せます。ツールごとに色とスタイルを記憶し、ツールバーもカスタマイズできます。
- **出力**：コピー（画像はすぐにクリップボードへ）、ファイル名のルール付きで PNG／JPG／BMP／WebP に保存、保存して切り取り（Ctrl+V でファイルを移動）、その場でピン留め、自動の枠と影、文字やロゴの透かし、キャプチャ履歴（既定 30 枚。複数枚の結合も可）。
- **ピン留め**：スクリーンショットやクリップボードの内容（画像、テキスト、HTML、カラーコード）をすべてのウィンドウの上に表示。拡大縮小、回転、反転、トリミング、透明度、クリック透過、グループ 1～5、吸着付きの複数選択、ピン留め画像への注釈、画像上での文字選択。再起動後も復元され、閉じた画像も元に戻せます。
- **スクロールキャプチャ**（Ctrl+L）：自動または手動スクロールで自動的につなぎ、固定ヘッダー、フッター、サイドバー、スクロールバーも処理。横方向のスクロールにも対応。
- **文字認識**：同梱の PP-OCRv6 モデルが PC 上で動作し、ネット接続不要で繁体字・簡体字中国語、英語、日本語などを認識、表にも対応。Ctrl+Shift+X で認識した文字を直接クリップボードへ。Windows 内蔵の OCR も選べます。
- **翻訳**：OCR ウィンドウでの対訳表示、または選択範囲の横に訳文カード（Ctrl+Shift+Y。キャプチャ中に Y を押すと複数か所を続けて翻訳）。エンジンは Google 翻訳（無料・非公式で、いつ使えなくなってもおかしくありません）、Microsoft Translator、DeepL、Claude、ChatGPT、Gemini（後の 5 つは自分の API キーが必要。AI エンジンはモデル選択と画像翻訳に対応）。翻訳先は原文に合わせて自動で切り替わり、14 言語に対応、エンジンが失敗したときはフォールバック順序で次を使います。日本語の Windows では翻訳先の既定は日本語です。
- **GIF の記録**（Ctrl+Shift+G）：10／15／20 fps、最長 60 秒、前後のカットも可能。
- **画面録画**（Ctrl+Shift+R）：MP4 または MKV、システム音声とマイク、一時停止、全画面・範囲・単一ウィンドウ。クリックとキー入力の表示、カーソルの強調、クリック時の自動拡大。録画後は小さなエディターで区間の削除、テキストの追加、分割、GIF への変換ができます。
- **その他**：バーコード／QR コードの読み取り、ステップキャプチャ（画像または Word に書き出し）、画面ペン、画面拡大鏡、ローカル画像を開いて注釈。
- **設定**：8 ページ、ページごとに既定値へ戻す、エクスポート／インポート、表示言語は繁體中文・简体中文・English・日本語・한국어・ไทย。ショートカットはすべて変更できます。キャプチャ中に **H** を押すとショートカット一覧を表示します。

### プライバシー

テレメトリー、アカウント、広告、アップロードは一切ありません。最新のバージョン番号を GitHub に問い合わせるのは 1 日に 1 回までです（個人情報は送りません。「設定 → 一般」でオフにできます）。文字認識、自動マスク、バーコード読み取りはローカルで動作します。翻訳では、初回に確認したうえで、認識した文字（画像翻訳ではスクリーンショット全体）を選んだサービスに送ります。API キーは Windows DPAPI で暗号化されます。キャプチャ履歴は設定でオフにできます。

### よくある質問

- **F1 を押しても反応しない**：他のアプリが F1 を使っている可能性があります。「設定 → ショートカット」で別のキーにしてください。特定のウィンドウ上でだけ反応しない場合は、そのウィンドウが管理者として実行されている可能性があるので、「設定 → 一般」で「管理者として実行」をオンにします。
- **SmartScreen の警告**：ScreenPinch はコード署名していないため、初回に「Windows によって PC が保護されました」と表示されることがあります。「詳細情報 → 実行」を押してください。
- **不具合の報告**：[Issues](../../issues) をご利用ください。通知領域のメニュー →「診断情報を収集…」で、パス・ユーザー名・PC 名を取り除き、スクリーンショットを含まない zip がデスクトップに作られます。

### ライセンス

フリーウェアで、個人・商用を問わず無料で使えます。詳しくは [LICENSE.txt](LICENSE.txt) をご覧ください。サードパーティーのコンポーネントはそれぞれのライセンスで使用しています（Qt は LGPL-3.0、zxing-cpp と PaddleOCR は Apache-2.0、ONNX Runtime は MIT、フォントは SIL OFL 1.1）。全文は `licenses\` と `fonts\` フォルダーにあります。

### 支援

ScreenPinch がお役に立ったら、[Ko-fi でコーヒーをおごって](https://ko-fi.com/aiforme1225)いただけるとうれしいです。

---

## 한국어

ScreenPinch는 Windows 10/11용 무료 화면 캡처 도구입니다. 알림 영역에 상주하며 캡처, 주석, 바탕 화면에 고정, 텍스트 인식과 번역, 스크롤 캡처, GIF와 화면 녹화를 작은 프로그램 하나로 할 수 있습니다. 설치가 필요 없고 압축만 풀면 바로 쓸 수 있습니다. (위 스크린샷은 중국어 화면입니다. 「설정 → 일반 → 표시 언어」에서 한국어로 바꿀 수 있습니다.)

### 시작하기

1. [Releases](../../releases/latest)에서 `ScreenPinch-<버전>-win64.zip`을 내려받습니다.
2. 아무 곳에나 압축을 풀고 `ScreenPinch.exe`를 실행합니다. 설치도, Visual C++ 런타임을 따로 설치할 필요도 없습니다.
3. **F1**로 캡처: 범위를 드래그하거나 감지된 창을 클릭한 뒤 **Enter** / **Ctrl+C**로 복사, **Ctrl+S**로 저장, **F3**으로 고정합니다. 그 밖의 때에 **F3**을 누르면 클립보드 내용을 고정 이미지로 붙입니다.
4. 알림 영역 아이콘을 오른쪽 클릭하면 설정, 캡처 기록, 사용 설명서(프로그램 폴더의 `UserGuide-ko.md`)를 열 수 있습니다.

**업데이트**: 새 버전이 나오면 알림으로 알려 줍니다(알림 영역 메뉴의 「업데이트 확인…」으로도 확인 가능). 새 버전의 압축을 풀고 이전 프로그램 폴더의 `data` 폴더를 새 폴더로 복사하면 설정, 기록, 고정 이미지를 그대로 쓸 수 있습니다.

**데이터 위치**: 기본적으로 포터블 모드가 켜져 있어 모든 데이터가 프로그램 옆의 `data` 폴더에 저장됩니다. 포터블 모드가 아니면 `%LOCALAPPDATA%\ScreenPinch`에 저장됩니다. 제거하려면 프로그램을 끝내고 폴더를 지우면 됩니다(「Windows 시작 시 자동 실행」을 켰다면 먼저 끄세요).

### 주요 기능

- **캡처**: 창과 UI 요소 자동 감지(휠로 안쪽 요소 선택), 돋보기와 색 선택, 방향키 미세 조정, `1920x1080` 같은 크기 직접 입력, 전체 화면 / 현재 창 빠른 캡처, 지연 캡처, 지난번 범위, 바깥을 투명하게 하는 자유형 / 다각형 모양 캡처. 여러 모니터, 서로 다른 배율, 세로 모니터, HDR 지원.
- **주석**: 사각형, 타원, 직선, 화살표(6가지), 곡선 화살표, 연필, 형광펜, 텍스트와 말풍선(7가지, 회전 가능), 번호, 스탬프 18가지, 모자이크, 흐리기, 스포트라이트, 돋보기, 픽셀 자, 지우개, 스마트 텍스트 지우기, 이메일·전화번호·신분증과 카드 번호·주소 등의 자동 가리기(Ctrl+M, 감지 규칙은 대만 형식 기준). 주석은 나중에도 고칠 수 있고 모두 되돌릴 수 있습니다. 도구마다 색과 스타일을 기억하며 도구 모음도 바꿀 수 있습니다.
- **출력**: 복사(이미지가 바로 클립보드에 들어감), 파일 이름 규칙으로 PNG / JPG / BMP / WebP 저장, 저장하고 잘라내기(Ctrl+V로 파일 이동), 제자리 고정, 자동 테두리와 그림자, 텍스트나 로고 워터마크, 캡처 기록(기본 30장, 여러 장 이어 붙이기 가능).
- **고정 이미지**: 스크린샷이나 클립보드 내용(이미지, 텍스트, HTML, 색상 코드)을 모든 창 위에 띄웁니다. 확대·축소, 회전, 뒤집기, 자르기, 투명도, 클릭 통과, 그룹 1~5, 자석 정렬이 되는 여러 개 선택, 고정 이미지에 주석 달기, 이미지 위에서 바로 텍스트 선택. 다시 시작해도 복원되고 닫은 이미지도 되살릴 수 있습니다.
- **스크롤 캡처**(Ctrl+L): 자동 또는 수동 스크롤로 자동 이어 붙이며 고정 헤더, 푸터, 사이드바, 스크롤 막대도 처리합니다. 가로 스크롤도 지원합니다.
- **텍스트 인식**: 함께 들어 있는 PP-OCRv6 모델이 PC에서 실행되어 인터넷 없이 번체·간체 중국어, 영어, 일본어 등을 인식하며 표도 지원합니다. Ctrl+Shift+X로 인식한 텍스트를 바로 클립보드에 복사합니다. Windows 내장 OCR도 고를 수 있습니다.
- **번역**: OCR 창에서 원문과 나란히 번역하거나, 선택 범위 옆에 번역 카드 표시(Ctrl+Shift+Y. 캡처 중에 Y를 누르면 여러 곳을 이어서 번역). 엔진은 Google 번역(무료·비공식이라 언제든 쓸 수 없게 될 수 있음), Microsoft Translator, DeepL, Claude, ChatGPT, Gemini(뒤의 다섯은 본인 API 키 필요, AI 엔진은 모델 선택과 이미지 번역 지원). 번역 대상은 원문에 맞춰 자동으로 바뀌고 14개 언어를 지원하며, 엔진이 실패하면 대체 순서에 따라 다음 엔진을 씁니다. 한국어 Windows에서는 번역 대상의 기본값이 한국어입니다.
- **GIF 기록**(Ctrl+Shift+G): 10 / 15 / 20 fps, 최대 60초, 앞뒤 자르기 가능.
- **화면 녹화**(Ctrl+Shift+R): MP4 또는 MKV, 시스템 소리와 마이크, 일시 정지, 전체 화면·범위·창 하나. 클릭과 키 입력 표시, 커서 강조, 클릭 시 자동 확대. 녹화 뒤 작은 편집기에서 구간 삭제, 텍스트 추가, 나누기, GIF 변환을 할 수 있습니다.
- **그 밖의 기능**: 바코드 / QR 코드 읽기, 단계 캡처(이미지나 Word로 내보내기), 화면 펜, 화면 돋보기, 로컬 이미지 열어 주석 달기.
- **설정**: 8개 페이지, 페이지별 기본값 복원, 내보내기 / 가져오기, 표시 언어는 繁體中文·简体中文·English·日本語·한국어·ไทย. 단축키는 모두 바꿀 수 있습니다. 캡처 중에 **H**를 누르면 단축키를 한눈에 볼 수 있습니다.

### 개인 정보

원격 측정, 계정, 광고, 업로드가 전혀 없습니다. GitHub에 최신 버전 번호를 조회하는 것은 하루에 한 번까지입니다(개인 정보는 보내지 않으며 「설정 → 일반」에서 끌 수 있음). 텍스트 인식, 자동 가리기, 바코드 읽기는 로컬에서 실행됩니다. 번역은 처음에 확인을 받은 뒤 인식한 텍스트(이미지 번역은 스크린샷 전체)를 고른 서비스로 보냅니다. API 키는 Windows DPAPI로 암호화됩니다. 캡처 기록은 설정에서 끌 수 있습니다.

### 자주 묻는 질문

- **F1을 눌러도 반응이 없음**: 다른 프로그램이 F1을 쓰고 있을 수 있습니다. 「설정 → 단축키」에서 다른 키로 바꾸세요. 특정 창 위에서만 안 된다면 그 창이 관리자 권한으로 실행 중일 수 있으니 「설정 → 일반」에서 「관리자 권한으로 실행」을 켜세요.
- **SmartScreen 경고**: ScreenPinch는 코드 서명이 없어 처음 실행할 때 「Windows의 PC 보호」가 나타날 수 있습니다. 「추가 정보 → 실행」을 누르세요.
- **버그 신고**: [Issues](../../issues)를 이용해 주세요. 알림 영역 메뉴 → 「진단 정보 수집…」을 누르면 경로·사용자 이름·컴퓨터 이름을 지우고 스크린샷이 없는 zip이 바탕 화면에 만들어집니다.

### 라이선스

프리웨어로, 개인·상업 용도 모두 무료입니다. 자세한 내용은 [LICENSE.txt](LICENSE.txt)를 보세요. 서드파티 구성 요소는 각자의 라이선스로 사용합니다(Qt는 LGPL-3.0, zxing-cpp와 PaddleOCR는 Apache-2.0, ONNX Runtime은 MIT, 글꼴은 SIL OFL 1.1). 전문은 `licenses\`와 `fonts\` 폴더에 있습니다.

### 후원

ScreenPinch가 도움이 되었다면 [Ko-fi에서 커피 한 잔 사 주세요](https://ko-fi.com/aiforme1225).

---

## 简体中文

ScreenPinch 是一款适用于 Windows 10/11 的免费截图工具。它常驻系统托盘，一个小程序就能截图、标注、把截图贴在桌面最上层、识别与翻译文字、滚动长截图，以及录制 GIF 和屏幕视频。免安装，解压即可使用。（上方截图为繁体中文界面，可在「设置 → 常规 → 界面语言」切换成简体中文。）

### 开始使用

1. 从 [Releases](../../releases/latest) 下载 `ScreenPinch-<版本>-win64.zip`。
2. 解压到任意位置，运行 `ScreenPinch.exe`。不需要安装，也不需要另外安装 Visual C++ 运行库。
3. 按 **F1** 截图：拖动框选范围或点击检测到的窗口，按 **Enter**／**Ctrl+C** 复制、**Ctrl+S** 保存、**F3** 贴到桌面。其他时候按 **F3** 会把剪贴板的内容贴到桌面。
4. 右键单击托盘图标可以打开设置、截图历史与使用说明（程序文件夹中的 `UserGuide-zh-CN.md`）。

**更新**：有新版本时会发出通知（也可以用托盘菜单的「检查更新…」）。解压新版本后，把旧程序文件夹中的 `data` 文件夹复制到新文件夹，就能保留设置、历史与贴图。

**数据位置**：默认开启便携模式，所有数据都保存在程序旁边的 `data` 文件夹。不使用便携模式时，数据保存在 `%LOCALAPPDATA%\ScreenPinch`。卸载时退出程序并删除文件夹即可（如果开启了「开机时自动启动」，请先关闭）。

### 主要功能

- **截图**：自动检测窗口与界面元素（滚轮逐层选择）、放大镜与取色、方向键微调、输入指定大小（例如 `1920x1080`）、整个屏幕／当前窗口快速截图、延迟截图、上一次的范围、外侧透明的自由形状／多边形截图。支持多显示器、不同缩放比例、竖屏与 HDR。
- **标注**：矩形、椭圆、直线、箭头（6 种）、曲线箭头、铅笔、荧光笔、文字与对话框（7 种，可旋转）、序号、18 种图章、马赛克、模糊、聚光灯、放大镜、像素标尺、橡皮擦、智能擦除文字，以及自动遮盖电子邮件、电话、证件与卡号、地址等（Ctrl+M，检测规则针对台湾格式）。标注可以再编辑，全部可以撤销。每个工具记住自己的颜色与样式，工具栏可以自定义。
- **输出**：复制（图片立即放进剪贴板）、按文件名规则保存为 PNG／JPG／BMP／WebP、保存并剪切（Ctrl+V 移动文件）、原位贴图、自动外框与阴影、文字或 Logo 水印、截图历史（默认 30 张，可拼接多张）。
- **贴图**：把截图或剪贴板内容（图片、文字、HTML、色码）置顶显示在所有窗口之上。缩放、旋转、翻转、裁剪、透明度、鼠标穿透、群组 1～5、带吸附的多选、在贴图上标注、直接在贴图上选取文字。重新启动后自动恢复，关闭的贴图也能恢复。
- **长截图**（Ctrl+L）：自动或手动滚动并自动拼接，可处理固定页眉、页脚、侧栏与滚动条，也支持横向滚动。
- **文字识别**：附带的 PP-OCRv6 模型在本机运行，不需要网络，可识别繁体／简体中文、英文、日文等，也支持表格。Ctrl+Shift+X 直接把识别的文字复制到剪贴板。也可以改用 Windows 内置 OCR。
- **翻译**：OCR 窗口原文与译文并排，或在选取范围旁显示译文卡片（Ctrl+Shift+Y；截图时按 Y 可以连续翻译多处）。引擎有 Google 翻译（免费、非官方，随时可能无法使用）、Microsoft Translator、DeepL、Claude、ChatGPT、Gemini（后五个需要自己的 API 密钥；AI 引擎支持选择模型与看图翻译）。目标语言会依原文自动切换，支持 14 种语言，引擎失败时依备援顺序改用下一个。简体中文 Windows 上翻译默认翻成简体中文。
- **录制 GIF**（Ctrl+Shift+G）：10／15／20 fps，最长 60 秒，可剪头尾。
- **屏幕录像**（Ctrl+Shift+R）：MP4 或 MKV，系统声音与麦克风，暂停，全屏、范围或单一窗口；显示点击与按键、光标光晕、点击时自动放大；录完可在小型编辑器中删除片段、加入文字、分割或转成 GIF。
- **更多**：条码／二维码解码、步骤截图（导出图片或 Word）、屏幕画笔、屏幕放大镜、打开本机图片标注。
- **设置**：8 个页面，每页可恢复默认值，可导出／导入，界面语言有繁體中文、简体中文、English、日本語、한국어、ไทย。所有快捷键都可以更改。截图时按 **H** 查看全部快捷键。

### 隐私

没有遥测、账号、广告，也不上传任何内容。ScreenPinch 每天最多向 GitHub 查询一次最新版本号（不发送个人数据，可在「设置 → 常规」关闭）。文字识别、自动遮盖与条码解码都在本机运行。翻译会在第一次询问你之后，把识别的文字（看图翻译时为整张截图）发送到你选择的服务。API 密钥以 Windows DPAPI 加密。截图历史可以在设置中关闭。

### 常见问题

- **按 F1 没反应**：可能有其他程序占用了 F1，请在「设置 → 快捷键」换一个键。如果只在某些窗口上没反应，那些窗口可能以管理员身份运行，请在「设置 → 常规」开启「以管理员身份运行」。
- **SmartScreen 警告**：ScreenPinch 没有代码签名，第一次运行时 Windows 可能显示「Windows 已保护你的电脑」。请点击「更多信息 → 仍要运行」。
- **问题回报**：请使用 [Issues](../../issues)。托盘菜单 →「收集诊断信息…」会在桌面生成 zip，已去除路径、用户名与计算机名，也不含截图。

### 许可

免费软件，个人与商业用途皆可免费使用，详见 [LICENSE.txt](LICENSE.txt)。第三方组件依各自的许可使用（Qt 为 LGPL-3.0，zxing-cpp 与 PaddleOCR 为 Apache-2.0，ONNX Runtime 为 MIT，字体为 SIL OFL 1.1），全文在 `licenses\` 与 `fonts\` 文件夹中。

### 赞助

如果 ScreenPinch 对你有帮助，欢迎[在 Ko-fi 请我喝杯咖啡](https://ko-fi.com/aiforme1225)。

---

## ภาษาไทย

ScreenPinch เป็นเครื่องมือจับภาพหน้าจอฟรีสำหรับ Windows 10/11 ทำงานอยู่ในถาดระบบ และรวมการจับภาพ การใส่คำอธิบายประกอบ การปักหมุดภาพไว้เหนือหน้าต่างอื่น การรู้จำและแปลข้อความ การจับภาพแบบเลื่อน การบันทึก GIF และวิดีโอหน้าจอไว้ในโปรแกรมเล็กๆ ตัวเดียว ไม่ต้องติดตั้ง แค่แตกไฟล์ก็ใช้ได้ (ภาพหน้าจอด้านบนเป็นอินเทอร์เฟซภาษาจีน เปลี่ยนเป็นภาษาไทยได้ที่ การตั้งค่า → ทั่วไป → ภาษาของอินเทอร์เฟซ)

### เริ่มต้นใช้งาน

1. ดาวน์โหลด `ScreenPinch-<เวอร์ชัน>-win64.zip` จาก [Releases](../../releases/latest)
2. แตกไฟล์ไว้ที่ใดก็ได้แล้วเรียกใช้ `ScreenPinch.exe` ไม่ต้องติดตั้ง และไม่ต้องติดตั้ง Visual C++ runtime แยก
3. กด **F1** เพื่อจับภาพ: ลากเลือกพื้นที่หรือคลิกหน้าต่างที่ตรวจพบ แล้วกด **Enter**/**Ctrl+C** เพื่อคัดลอก **Ctrl+S** เพื่อบันทึก หรือ **F3** เพื่อปักหมุด ในเวลาอื่น การกด **F3** จะปักหมุดเนื้อหาในคลิปบอร์ด
4. คลิกขวาที่ไอคอนในถาดระบบเพื่อเปิดการตั้งค่า ประวัติการจับภาพ และคู่มือการใช้งาน (`UserGuide-th.md` ในโฟลเดอร์โปรแกรม)

**การอัปเดต**: เมื่อมีเวอร์ชันใหม่จะมีการแจ้งเตือน (หรือใช้ “ตรวจหาการอัปเดต…” ในเมนูถาดระบบ) แตกไฟล์เวอร์ชันใหม่ แล้วคัดลอกโฟลเดอร์ `data` จากโฟลเดอร์โปรแกรมเดิมไปยังโฟลเดอร์ใหม่ เพื่อเก็บการตั้งค่า ประวัติ และภาพปักหมุดไว้

**ตำแหน่งข้อมูล**: โหมดพกพาเปิดเป็นค่าเริ่มต้น ข้อมูลทั้งหมดจึงเก็บในโฟลเดอร์ `data` ข้างโปรแกรม หากไม่ใช้โหมดพกพา ข้อมูลจะอยู่ที่ `%LOCALAPPDATA%\ScreenPinch` หากต้องการถอนการติดตั้ง ให้ปิดโปรแกรมแล้วลบโฟลเดอร์ (หากเปิด “เริ่ม ScreenPinch พร้อม Windows” ไว้ ให้ปิดก่อน)

### ฟีเจอร์หลัก

- **จับภาพ**: ตรวจหาหน้าต่างและองค์ประกอบของอินเทอร์เฟซอัตโนมัติ (หมุนล้อเพื่อเลือกองค์ประกอบที่ซ้อนกัน) แว่นขยายและตัวเลือกสี ขยับละเอียดด้วยปุ่มลูกศร ป้อนขนาดที่แน่นอน เช่น `1920x1080` จับภาพด่วนทั้งหน้าจอ/หน้าต่างที่ใช้งาน จับภาพแบบหน่วงเวลา พื้นที่ล่าสุด และจับภาพตามรูปทรงอิสระ/หลายเหลี่ยมโดยด้านนอกโปร่งใส รองรับหลายจอภาพ การปรับขนาดต่างกัน จอแนวตั้ง และ HDR
- **คำอธิบายประกอบ**: สี่เหลี่ยม วงรี เส้นตรง ลูกศร (6 แบบ) ลูกศรโค้ง ดินสอ ปากกาเน้นข้อความ ข้อความและบอลลูนคำพูด (7 แบบ หมุนได้) หมายเลข ตราประทับ 18 แบบ โมเสก เบลอ สปอตไลต์ แว่นขยาย ไม้บรรทัดพิกเซล ยางลบ ลบข้อความอัจฉริยะ และปิดบังอีเมล หมายเลขโทรศัพท์ เลขบัตร ที่อยู่ ฯลฯ อัตโนมัติ (Ctrl+M กฎการตรวจจับออกแบบสำหรับรูปแบบของไต้หวัน) คำอธิบายแก้ไขภายหลังได้และเลิกทำได้ทั้งหมด แต่ละเครื่องมือจำสีและสไตล์ของตัวเอง และปรับแต่งแถบเครื่องมือได้
- **ผลลัพธ์**: คัดลอก (ภาพเข้าคลิปบอร์ดทันที) บันทึกเป็น PNG/JPG/BMP/WebP ตามรูปแบบชื่อไฟล์ บันทึกและตัดเพื่อย้ายไฟล์ด้วย Ctrl+V ปักหมุดที่ตำแหน่งเดิม กรอบและเงาอัตโนมัติ ลายน้ำข้อความหรือโลโก้ และประวัติการจับภาพ (ค่าเริ่มต้น 30 ภาพ ต่อหลายภาพเข้าด้วยกันได้)
- **ปักหมุด**: แสดงภาพหน้าจอหรือเนื้อหาในคลิปบอร์ด (ภาพ ข้อความ HTML รหัสสี) ไว้เหนือทุกหน้าต่าง ซูม หมุน พลิก ครอบตัด ความทึบ คลิกทะลุ กลุ่ม 1–5 เลือกหลายภาพพร้อมการดูดติด ใส่คำอธิบายบนภาพปักหมุด และเลือกข้อความบนภาพโดยตรง ภาพปักหมุดจะกู้คืนหลังรีสตาร์ท และนำภาพที่ปิดกลับมาได้
- **จับภาพแบบเลื่อน** (Ctrl+L): เลื่อนอัตโนมัติหรือด้วยตนเองพร้อมต่อภาพอัตโนมัติ จัดการส่วนหัว ส่วนท้าย แถบด้านข้าง และแถบเลื่อนที่อยู่กับที่ได้ รองรับการเลื่อนแนวนอนด้วย
- **รู้จำข้อความ**: โมเดล PP-OCRv6 ที่มาพร้อมโปรแกรมทำงานในเครื่องโดยไม่ใช้อินเทอร์เน็ต รู้จำภาษาจีนตัวเต็ม/ตัวย่อ อังกฤษ ญี่ปุ่น และอื่นๆ รวมถึงตาราง (ไม่รองรับภาษาไทย) Ctrl+Shift+X คัดลอกข้อความที่รู้จำได้ไปยังคลิปบอร์ดทันที เลือกใช้ OCR ในตัว Windows แทนได้
- **แปล**: แปลเคียงข้างต้นฉบับในหน้าต่าง OCR หรือการ์ดคำแปลข้างส่วนที่เลือก (Ctrl+Shift+Y กด Y ขณะจับภาพเพื่อแปลหลายจุดต่อเนื่อง) เอนจิน: Google แปลภาษา (ฟรี ไม่เป็นทางการ อาจหยุดทำงานได้ทุกเมื่อ) Microsoft Translator, DeepL, Claude, ChatGPT และ Gemini (ห้าตัวหลังต้องใช้คีย์ API ของคุณเอง เอนจิน AI รองรับการเลือกโมเดลและการแปลจากภาพ) ภาษาเป้าหมายเปลี่ยนตามข้อความต้นฉบับ รองรับ 14 ภาษา และเมื่อเอนจินล้มเหลวจะใช้ตัวถัดไปตามลำดับสำรอง บน Windows ภาษาไทย การแปลจะแปลเป็นภาษาไทยเป็นค่าเริ่มต้น
- **บันทึก GIF** (Ctrl+Shift+G): 10/15/20 fps สูงสุด 60 วินาที ตัดต้น/ท้ายได้
- **บันทึกหน้าจอ** (Ctrl+Shift+R): MP4 หรือ MKV พร้อมเสียงระบบและไมโครโฟน หยุดชั่วคราว เต็มหน้าจอ พื้นที่ หรือหน้าต่างเดียว แสดงการคลิกและการกดปุ่ม เน้นเคอร์เซอร์ และซูมอัตโนมัติเมื่อคลิก หลังบันทึกแล้วลบช่วง เพิ่มคำบรรยาย แบ่งไฟล์ หรือแปลงเป็น GIF ได้ในโปรแกรมตัดต่อขนาดเล็ก
- **อื่นๆ**: ถอดรหัสบาร์โค้ด/QR Code จับภาพทีละขั้นตอน (ส่งออกเป็นภาพหรือ Word) ปากกาหน้าจอ แว่นขยายหน้าจอ เปิดภาพในเครื่องเพื่อใส่คำอธิบาย
- **การตั้งค่า**: 8 หน้า คืนค่าเริ่มต้นได้ทีละหน้า ส่งออก/นำเข้า อินเทอร์เฟซเป็น 繁體中文, 简体中文, English, 日本語, 한국어 และ ไทย เปลี่ยนปุ่มลัดได้ทุกปุ่ม กด **H** ขณะจับภาพเพื่อดูปุ่มลัดทั้งหมด

### ความเป็นส่วนตัว

ไม่มีการเก็บข้อมูลการใช้งาน บัญชี โฆษณา หรือการอัปโหลด ScreenPinch ถาม GitHub ถึงหมายเลขเวอร์ชันล่าสุดไม่เกินวันละครั้ง (ไม่ส่งข้อมูลส่วนบุคคล ปิดได้ที่ การตั้งค่า → ทั่วไป) การรู้จำข้อความ การปิดบัง และการถอดรหัสบาร์โค้ดทำงานในเครื่อง การแปลจะส่งข้อความที่รู้จำได้ (หรือทั้งภาพหน้าจอสำหรับการแปลจากภาพ) ไปยังบริการที่คุณเลือก หลังถามคุณในครั้งแรก คีย์ API เข้ารหัสด้วย Windows DPAPI ปิดประวัติการจับภาพได้ในการตั้งค่า

### คำถามที่พบบ่อย

- **กด F1 แล้วไม่เกิดอะไรขึ้น**: โปรแกรมอื่นอาจใช้ F1 อยู่ ให้เลือกปุ่มอื่นที่ การตั้งค่า → ปุ่มลัด หากไม่ทำงานเฉพาะบนบางหน้าต่าง หน้าต่างเหล่านั้นอาจทำงานในฐานะผู้ดูแลระบบ ให้เปิด “เรียกใช้ในฐานะผู้ดูแลระบบ” ที่ การตั้งค่า → ทั่วไป
- **คำเตือน SmartScreen**: ScreenPinch ไม่ได้ลงนามรหัส ครั้งแรก Windows จึงอาจแสดง “Windows ได้ป้องกันพีซีของคุณ” ให้คลิก “ข้อมูลเพิ่มเติม → เรียกใช้ต่อไป”
- **รายงานปัญหา**: โปรดใช้ [Issues](../../issues) เมนูถาดระบบ → “รวบรวมข้อมูลวินิจฉัย…” จะสร้าง zip บนเดสก์ท็อป โดยตัดเส้นทาง ชื่อผู้ใช้ และชื่อคอมพิวเตอร์ออก และไม่มีภาพหน้าจอ

### สัญญาอนุญาต

ฟรีแวร์ ใช้ได้ฟรีทั้งส่วนบุคคลและเชิงพาณิชย์ ดู [LICENSE.txt](LICENSE.txt) ส่วนประกอบของบุคคลที่สามใช้ภายใต้สัญญาอนุญาตของแต่ละรายการ (Qt ภายใต้ LGPL-3.0, zxing-cpp และ PaddleOCR ภายใต้ Apache-2.0, ONNX Runtime ภายใต้ MIT, แบบอักษรภายใต้ SIL OFL 1.1) ข้อความเต็มอยู่ในโฟลเดอร์ `licenses\` และ `fonts\`

### สนับสนุน

หาก ScreenPinch เป็นประโยชน์ คุณสามารถ[เลี้ยงกาแฟผ่าน Ko-fi](https://ko-fi.com/aiforme1225)
