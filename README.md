# ScreenPinch

**[English](#english)**

ScreenPinch 是 Windows 10／11 的免費截圖工具，常駐在系統匣，可以截圖、把截圖釘在桌面上、標註、辨識文字與翻譯，也能錄製 GIF 和螢幕影片。免安裝，解壓縮就能用。

![截圖工具列](screenshots/toolbar.png)

## 主要功能

- **截圖**：按 F1 框選範圍，自動偵測視窗與介面元素；放大鏡、取色、方向鍵微調、輸入指定大小；支援多螢幕、不同縮放比例、直立螢幕與 HDR。
- **標註**：矩形、橢圓、箭頭、曲線箭頭、鉛筆、螢光筆、文字、對話框、序號、圖章、馬賽克、模糊、聚光燈、放大鏡、像素尺規、智慧擦除文字；畫好的標註可以再選取修改，全部可復原。
- **貼圖**：把截圖或剪貼簿內容（圖片、文字、色碼）釘在桌面最上層，可縮放、旋轉、調透明度、滑鼠穿透、分組；重新開機後自動恢復。
- **長截圖**：自動或手動捲動，自動拼接，處理固定的頁首、頁尾與側欄；也支援橫向捲動。
- **文字辨識（OCR）**：內建 PP-OCRv6 模型，在電腦上辨識，不用連網，支援繁中、簡中、英文、日文等，也能辨識表格；可在貼圖上直接選字。
- **翻譯**：辨識後直接翻譯，譯文卡片顯示在範圍旁邊。可選 Google 翻譯（免費，非官方，可能隨時失效）、Microsoft Translator、DeepL、Claude、ChatGPT、Gemini（後五種要自己申請金鑰）。
- **錄製 GIF 與螢幕錄影**：GIF 可剪頭尾；MP4／MKV 錄影可錄系統聲音與麥克風、錄指定視窗、顯示滑鼠點擊與按鍵，錄完可剪輯、加入文字、轉成 GIF。
- **其他**：條碼／QR Code 解碼、自動遮蔽敏感資訊（Email、電話、身分證字號、信用卡號等）、步驟截圖匯出 Word、螢幕畫筆、螢幕放大鏡、截圖歷史、浮水印、輸出外框與陰影。
- **介面**：繁體中文與英文；工具列可自訂；快捷鍵都可修改。

| 文字辨識與翻譯 | 擷取並翻譯 |
|---|---|
| ![文字辨識與翻譯](screenshots/ocr-translate.png) | ![譯文卡片](screenshots/translate-card.png) |

![設定](screenshots/settings.png)

## 下載與使用

1. 到 [Releases](../../releases/latest) 下載 `ScreenPinch-<版本>-win64.zip`。
2. 解壓縮到任一資料夾，執行 `ScreenPinch.exe`。不需要安裝，也不需要另外安裝 Visual C++ 執行環境。
3. 系統匣出現圖示後，按 **F1** 截圖、**F3** 把剪貼簿內容貼成貼圖。有新版時會跳出通知；更新方式是下載新的 zip 解壓縮，再把舊資料夾裡的 `data` 資料夾複製到新資料夾。完整說明在程式資料夾的 `使用說明.md`（系統匣右鍵 →「使用說明」）。

- **系統需求**：Windows 10／11 64 位元。
- **資料存放位置**：可攜版預設把設定、截圖歷史、貼圖存在程式旁的 `data` 資料夾，整個資料夾可以帶著走；取消可攜模式後改存在 `%LOCALAPPDATA%\ScreenPinch`。
- **移除**：結束程式後刪除整個資料夾即可。若開過「開機時自動啟動」，請先在設定中取消。

### 常用快捷鍵

| 按鍵 | 功能 |
|---|---|
| F1 | 截圖 |
| F3 | 把剪貼簿內容貼成貼圖 |
| Ctrl+F1／Ctrl+Shift+F1 | 快速截取整個螢幕／目前的視窗 |
| Ctrl+Shift+X | 文字擷取（框選範圍，直接複製辨識的文字） |
| Ctrl+Shift+Y | 擷取並翻譯 |
| Ctrl+Shift+G | 錄製 GIF |
| Ctrl+Shift+R | 螢幕錄影 |
| Ctrl+Shift+P | 螢幕畫筆 |

截圖畫面中按 **H** 可以看全部快捷鍵。

## 隱私

- ScreenPinch 不收集任何使用資料，沒有帳號、廣告或自動上傳。
- **檢查更新**：啟動後每天最多向 GitHub 查詢一次最新版本號，不傳送任何個人資料，有新版時以通知提醒（不會自動下載）。可在「設定 → 一般」取消「自動檢查更新」。
- **翻譯**：會把辨識出來的文字（看圖翻譯時是整張截圖）傳到你選的翻譯服務。第一次翻譯前會先詢問；含有機密或個人資料的內容請先確認可以傳到外部服務。
- 翻譯服務的金鑰以 Windows 的 DPAPI 加密保存，只有目前的 Windows 使用者解得開。
- 截圖歷史可能含有敏感畫面，可在設定中關閉或調整保留張數。

## 常見問題

- **按 F1 沒反應**：F1 可能被其他程式佔用，到「設定 → 快捷鍵」換一個。只在某些視窗上沒反應時，那個視窗可能是以系統管理員身分執行，可以在「設定 → 一般」勾選「以系統管理員身分執行」。
- **防毒軟體或 SmartScreen 警告**：ScreenPinch 沒有程式碼簽章，第一次執行時 Windows 可能顯示「Windows 已保護您的電腦」，按「其他資訊 → 仍要執行」即可。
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

ScreenPinch is a free screenshot tool for Windows 10/11. It sits in the system tray and lets you capture, pin screenshots on top of other windows, annotate, recognize and translate text, and record GIFs and screen videos. Portable: just unzip and run.

**Features**

- **Capture**: press F1 and drag; windows and UI elements are detected automatically. Magnifier, color picker, arrow-key nudging, exact size input. Multiple monitors, mixed scaling, portrait monitors and HDR are supported.
- **Annotate**: rectangle, ellipse, arrows, pencil, highlighter, text, callouts, numbers, stamps, mosaic, blur, spotlight, magnifier, pixel ruler and smart text erase. Existing annotations can be selected and edited; everything can be undone.
- **Pin**: keep screenshots or clipboard content (images, text, color codes) on top of all windows. Zoom, rotate, set opacity, click-through and groups; pins are restored after a restart.
- **Scrolling capture**: automatic or manual scrolling with automatic stitching, including fixed headers, footers and sidebars; horizontal scrolling is supported too.
- **OCR**: the bundled PP-OCRv6 model runs on your PC with no internet connection, for Traditional/Simplified Chinese, English, Japanese and more, including tables. You can also select text directly on a pin.
- **Translation**: translate recognized text in a card next to the selection, using Google Translate (free, unofficial, may stop working at any time), Microsoft Translator, DeepL, Claude, ChatGPT or Gemini (the last five need your own API key).
- **GIF and screen recording**: trim GIFs; record MP4/MKV with system audio and microphone, record a single window, show mouse clicks and keystrokes, then trim, add text or convert to GIF.
- **More**: barcode/QR code decoding, automatic redaction of sensitive information, step-by-step capture exported to Word, screen pen, screen magnifier, capture history, watermarks, output frames and shadows.
- **UI**: English and Traditional Chinese; customizable toolbar and shortcuts.

**Download**: get `ScreenPinch-<version>-win64.zip` from [Releases](../../releases/latest), unzip it and run `ScreenPinch.exe`. Switch the UI to English in Settings → General → UI language. The full guide is `UserGuide.md` in the program folder.

**Privacy**: no telemetry, accounts, ads or uploads. ScreenPinch asks GitHub for the latest version number at most once a day (no personal data; can be turned off in Settings → General). Translation sends the recognized text (or the whole screenshot for image translation) to the service you choose, after asking you the first time. API keys are encrypted with Windows DPAPI.

**License**: freeware, free for personal and commercial use; see [LICENSE.txt](LICENSE.txt). Third-party components are used under their own licenses (Qt under LGPL-3.0, zxing-cpp and PaddleOCR under Apache-2.0, ONNX Runtime under MIT, fonts under SIL OFL 1.1); full texts are in the `licenses\` and `fonts\` folders.

**Support**: if ScreenPinch helps you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/aiforme1225).
