# ScreenPinch

**[English](#english)**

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

設定視窗分成一般、快捷鍵、截圖、工具列、輸出、錄製、通知、翻譯八頁。每一頁都可以單獨還原預設值；設定可以匯出、匯入，介面可以切換成英文。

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

ScreenPinch is a free screenshot tool for Windows 10/11. It sits in the system tray and lets you capture, annotate, pin screenshots on top of other windows, recognize and translate text, take scrolling screenshots, and record GIFs and screen videos. Portable: just unzip and run. (The screenshots above show the Chinese UI; switch to English in Settings → General → UI language.)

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
- **Settings**: eight pages, per-page reset, export/import, English and Traditional Chinese UI; every shortcut can be changed. Press **H** while capturing to see all shortcuts.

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
