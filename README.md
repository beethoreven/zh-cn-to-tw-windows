# 中文

## zh-cn-to-tw-windows — Windows 桌面殼

「劇本殺繁化助手」的 Windows 桌面殼，角色對應 `zh-cn-to-tw-mac`：用原生殼包 WebView 內嵌 `zh-cn-to-tw-web` 的前端，並管理本機的 `zh-cn-to-tw-ocr-service` 子行程。這份文件分成兩個獨立的部分，請依需求閱讀:

- **[專案報告](#專案報告)**：這個殼用了什麼技術、為什麼這樣設計。
- **[架設 SOP](#架設-sop)**：在本機把殼跑起來、打包成安裝檔的步驟。

這兩部分刻意分開，不要交叉閱讀；報告是背景知識，SOP 是操作手冊。

---

## 專案報告

### 這是什麼

WPF（.NET 10）+ WebView2 的桌面殼，用 Inno Setup 打包成單一安裝檔 `ZhCnToTw-Setup-<版本>.exe`。功能跟 Mac 11+ 版對等：桌面版 Google 登入、Stage 1（本機 OCR + LLM 前置處理）、Stage 2（套用範本修改）、Stage 3（LLM 校對）、系統睡眠保護、下載結果。

支援範圍是 **Windows 10（1607 以上）／Windows 11，64 位元**，單一 build 涵蓋全部。

### 系統架構

```
zh-cn-to-tw/                       ← meta-repo，本身不部署
├── build_app_exe.bat              ← 打包入口：清 bin/obj 後呼叫 build_installer.bat
├── zh-cn-to-tw-backend/           ← 後端 API，部署在 Render
├── zh-cn-to-tw-web/               ← 前端，打包時複製進安裝檔
├── zh-cn-to-tw-mac/               ← macOS 桌面殼
├── zh-cn-to-tw-ocr-service/       ← 本機 OCR，PyInstaller 打包後放進安裝檔
└── zh-cn-to-tw-windows/           ← 本 repo
    ├── src/ZhCnToTw/
    └── packaging/
```

安裝後的目錄，殼在執行期照這個結構找東西：

```
%LocalAppData%\Programs\ZhCnToTw\
├── ZhCnToTw.exe                   ← 殼本身，self-contained，不需要另外裝 .NET
├── web\                           ← zh-cn-to-tw-web 的內容
└── ocr-service\
    └── zh-cn-to-tw-ocr-service.exe
```

本機開發時（`dotnet run`），執行檔旁邊沒有 `web\`，殼會往上層資料夾找旁邊的 `zh-cn-to-tw-web/index.html`。OCR 服務沒有這種退路，開發時要用環境變數指定（見架設 SOP）。

### 為什麼選 WebView2

WebView2 是微軟官方的內嵌瀏覽器元件，跟 Mac 的 WKWebView 概念最接近（殼掌控生命週期、內容跑在內嵌引擎），而且多數 Windows 10/11 機器已經透過 Windows Update 裝好 Runtime。Electron 要整包 Chromium 與 Node.js 一起發，動輒 100 MB 以上；Tauri 需要另一套 Rust 技術棧。

沒有做 WebView2 Runtime 的偵測或自動安裝：沒有 Runtime 時，`InitializeWebViewAsync` 的 `try/catch` 會跳出錯誤訊息後關閉 App。這層 `try/catch` 是刻意加的：它掛在 `Loaded` 的 async void lambda 底下，沒攔的話使用者只會看到視窗憑空消失。

### 網頁用虛擬主機載入

殼用 WebView2 的虛擬主機對應（`SetVirtualHostNameToFolderMapping`），把網頁資料夾對應到 `https://zh-cn-to-tw.example/` 再載入 `index.html`。

- **來源一定要固定**：`localStorage`（登入狀態存在這裡）照來源分開存。用本機 HTTP 伺服器的話 port 每次都不同，等於每次開 App 都要重新登入。虛擬主機沒有 port，名稱寫死在 `MainWindow.xaml.cs` 的 `WebVirtualHost`。
- **不用 `file://`**：`file://` 的來源是 `"null"`，網頁的 ES module 會被 CORS 擋下。
- **網域選 `.example`**：這是保留給範例用的頂級網域，保證不會有真實網站；刻意不用 `.local`，WebView2 文件註明它會讓導覽變慢。改這個名稱等於換來源：所有人的登入狀態都會失效，`zh-cn-to-tw-backend` 和 `zh-cn-to-tw-ocr-service` 的 CORS 允許清單也要跟著改。
- **存取權限用 `Deny`**：只有這個來源自己的頁面能讀這個資料夾。
- **每次啟動先清 HTTP 磁碟快取**：https 載入的檔案會進快取，App 更新之後 WebView2 可能還拿快取裡的舊程式出來用，而且看不出來。所以載入網頁前呼叫 `Profile.ClearBrowsingDataAsync(DiskCache)`；只清磁碟快取，`localStorage` 不受影響，清除失敗也不擋啟動。

### 支援範圍為什麼是 Win10 1607 以上、64 位元

- .NET 10 的下限就是 Windows 10 1607，Windows 7／8.1 不在支援清單裡。
- 只出 x64：`build_installer.bat` 用 `-r win-x64` 發布，`installer.iss` 用 `ArchitecturesAllowed=x64compatible`；內嵌的 OCR 服務也是在 x64 的 Python 上打包的。
- OCR 引擎不要求 AVX2：OCR 服務用 `rapidocr_onnxruntime`，不用 paddlepaddle（它的 pip wheel 假設 CPU 有 AVX2，在舊款 CPU 上會讓整個程式崩潰），這是能在舊款 CPU 上跑的前提。

### 怎麼跟為 WKWebView 寫的前端溝通

共用前端用 `window.webkit.messageHandlers.<name>.postMessage(...)` 呼叫殼，這是 WebKit 專有的 API，WebView2 沒有這個物件。刻意不改共用前端（改了兩邊都要重新驗證），而是在殼裡用 `AddScriptToExecuteOnDocumentCreatedAsync` 注入一段 shim，在頁面載入前補上這個物件，內部轉送到 WebView2 的 `window.chrome.webview.postMessage`；殼用 `WebMessageReceived` 依訊息的 `channel` 分派到對應的處理函式（`OnWebMessageReceived`）。

- shim 只補這個殼真的會處理的 channel：`consoleLog`、`desktopSignIn`、`ocrService`、`activityGuard`。Mac 10.15 才需要的 `legacyDownload` 不補，網頁偵測不到就不會呼叫：讓網頁直接叫殼寫檔的管道，沒有需要就不開。
- 處理每一則訊息前，先確認送訊息的頁面跟殼載入的網址同來源（`IsFromOwnPage`），不是就略過：WebView 萬一被帶到別的網站，那個網站一樣呼叫得到 `postMessage`。`WebMessageReceived` 只收最外層文件的訊息。
- 前端新增的功能只要不需要新的 channel，Windows 殼一行都不用改。

### 本機 OCR 服務：用到才開、用完就關

`OcrServiceManager.cs` 對應 Mac 的 `OCRServiceManager.swift`，行為刻意一致：

- **port 不寫死**：讓 OCR 服務自己跟系統要一個空 port，殼從子行程 stdout 讀 `OCR_SERVICE_PORT=<port>` 那一行，再用 `ExecuteScriptAsync` 寫進頁面的 `window.__OCR_PORT__`。固定 port 容易被沒結束乾淨的舊行程佔住。
- **token**：殼每次啟動產生一個隨機 token，用 `OCR_SERVICE_TOKEN` 環境變數傳給子行程，同時放進網頁網址的 `ocrToken`，本機服務只接受帶這個 token 的請求。兩邊一定要是同一個值。
- **生命週期**：服務平常關著，網頁要做 OCR 時透過 `ocrService` channel 送 `start`，結束（不論成敗）送 `stop`，App 關閉時也會停。刻意不做定時自動重啟。
- **啟動逾時與重試**：第一次啟動時系統（含防毒軟體）會先檢查服務裡上百個執行檔，可能要一兩分鐘，所以每次最多等 180 秒、最多試兩次。`EnsureRunning` 每次被呼叫都把重試次數歸零：每次都是使用者新的一次嘗試。
- **callback 一律比對是不是目前這個行程**：`OutputDataReceived`／`Exited` 可能在新行程起來之後才到，每個 callback 都用 `ReferenceEquals(_process, process)` 確認，否則會蓋掉新行程的狀態。

### 孤兒行程：用 Job Object

OCR 服務自己的孤兒看門狗靠輪詢 `os.getppid()`，在 Windows 上沒用：Windows 不會把孤兒行程重新掛到別的 parent，那個值建立時就固定了。`ProcessJobObject.cs` 改用 Windows 的 Job Object（`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`）：子行程啟動後立刻綁進殼持有的 job，殼不管是正常關閉、被工作管理員砍掉還是崩潰，系統都會連帶砍掉子行程，沒有輪詢的空窗。建立 job 失敗時靜默放棄，它是額外保險，不是核心功能。

### Google 桌面登入：系統瀏覽器 + loopback HTTP

Google 會限制內嵌瀏覽器裡的 OAuth，所以跟 Mac 版走同一套做法（RFC 8252，Google 對原生桌面 App 建議的方式）：

1. 本機起一個 loopback TCP 監聽，固定在 `127.0.0.1:53682`。
2. 用系統瀏覽器開 Google 登入頁，`redirect_uri` 指到這個監聽的 `/callback`，帶上這次登入專屬的隨機 `state`，以及這次登入的 nonce 原值的 SHA-256。
3. 使用者在瀏覽器完成登入，Google 用 `response_mode=form_post` 把 `id_token` 連同 `state` POST 回來。
4. `state` 不符（或沒帶）就當成不是這次登入的回呼，繼續等。`state` 相符時，`id_token` 是 JWT 形狀就連同 nonce 原值交給網頁的 `handleCredentialResponse()`；沒有 token（使用者取消、Google 回報錯誤）就立即回報登入失敗，不等到 300 秒逾時。

- **為什麼比對 `state`**：這個 port 是固定的，同一台電腦上的其他程式都連得到。
- **為什麼帶 nonce**：原值只留在 App 裡，token 會經過系統瀏覽器與本機回呼，原值不會，所以只拿到 token 的人換不到 session。雜湊算法（`HashedNonce`）要跟後端與 Mac 版一字不差。
- **監聽要一直接受連線，直到收到這次的回呼或逾時**：瀏覽器可能先開一條預熱的連線，只接受第一條連線就關掉的話，真正的回呼會被拒絕。
- token 交給網頁時用 `JsonSerializer` 轉成 JavaScript 字串字面值，不自己跳脫字元。
- 刻意不用 `HttpListener`：部分環境下非管理員要先用 `netsh` 保留 URL ACL 才能監聽，不該要求使用者為了登入先跑系統管理員指令。改用 `TcpListener` 手動處理最小的 HTTP 請求與回應。
- `client_id` 跟 Mac 版共用：Google 的「已授權的重新導向 URI」是精確字串比對，Windows 用同一個 port 與路徑，不用另外申請。
- 除錯 log 寫在 `%LocalAppData%\ZhCnToTw\oauth_debug.log`，`id_token` 只留長度，超過 256 KB 會輪替。

### 版本號與強制更新

版本號寫死在三個地方，要一起改：

| 位置 | 影響什麼 |
|---|---|
| `src/ZhCnToTw/ZhCnToTw.csproj` 的 `Version`／`FileVersion`／`AssemblyVersion` | 檔案總管「內容」看到的版本 |
| `packaging/installer.iss` 的 `MyAppVersion` | 安裝檔檔名與「程式和功能」顯示的版本 |
| `src/ZhCnToTw/MainWindow.xaml.cs` 的 `appMajor`／`appMinor` | 網頁向後端回報的版本 |

版本號跟 Mac 版對齊（同一個版本號代表同一份前端功能），但兩邊沒有共用機制。後端只比 major/minor，所以每次發版都要升 minor。網頁向後端查強制更新時送 `os=windows&os_version=default`；1.x 與第一次發布的 2.0 的前端送的是 `os=macos&os_version=windows`。

### 打包：Inno Setup 安裝檔

`packaging/build_installer.bat` 做四件事：

1. `dotnet publish`（self-contained、win-x64、Release）到 `packaging\staging\app\`，使用者不需要另外裝 .NET。包進去的 .NET 不會跟著 Windows Update 更新，所以目標框架要用還在支援期內的 LTS，並且用當下最新的 SDK 建置。
2. 把 `zh-cn-to-tw-web` 的 `index.html`、`assets\`、`css\`、`js\` 複製進 `staging\app\web\`。只挑這幾樣，不複製整個資料夾：資料夾裡可能有不進版控的本機檔案，會跟著安裝檔公開出去。
3. 照 `requirements.txt`、`requirements-build.txt` 同步 `zh-cn-to-tw-ocr-service` 的 venv，再用 PyInstaller 重新打包，複製進 `staging\app\ocr-service\`。同步不能省：PyInstaller 包進去的是 venv 裡實際裝著的版本，不是 requirements 檔寫的版本。venv 不是 Python 3.12 就中止。
4. 用 Inno Setup 的 `ISCC.exe` 把 `staging\app\` 封裝成 `packaging\dist\ZhCnToTw-Setup-<版本>.exe`。

每一步都真的重新 build、不沿用舊產物：沿用舊產物會把過期的內容包成一個看起來全新的檔案。

幾個刻意的決定：

- **安裝不需要系統管理員權限**：`PrivilegesRequired=lowest`，安裝到 `{localappdata}\Programs\ZhCnToTw`，WebView2 的使用者資料也放在 `%LocalAppData%\ZhCnToTw\WebView2`，整條路徑都不碰需要管理員權限的目錄。
- **解除安裝時詢問要不要刪掉登入狀態**：`%LocalAppData%\ZhCnToTw\`（WebView2 資料、登入 session、`oauth_debug.log`）不在安裝目錄底下，解除安裝時跳出詢問，使用者可能只是重灌、想保留登入。
- **顯示名稱用中文、檔名用 ASCII**：視窗標題、開始功能表、捷徑是「繁化助手」；執行檔與安裝檔檔名維持 ASCII，避開工具對非 ASCII 檔名處理不一致的問題。
- **PyInstaller 呼叫最多重試 3 次**：PyInstaller 寫出 exe 後立刻重新開啟它，可能被防毒軟體的即時掃描鎖住而失敗，重跑通常就成功。
- **批次檔不用多行括號區塊、只用 ASCII**：`cmd.exe` 對多行 `( ... )` 主體與非 ASCII 原始碼的處理不可靠，可能無聲中斷。全部用單行 `if X goto label`，路徑先用 `%%~f` 正規化。

### 正式版收起開發用入口，只打開自己的頁面

- **開發用的環境變數只有 Debug 版讀**：`WEB_BASE_URL_OVERRIDE`、`WEB_API_BASE_OVERRIDE`、`OCR_SERVICE_DEV_PATH`、`OCR_SERVICE_DEV_PYTHON_DIR`（`MainWindow.DevelopmentOverride`，`#if DEBUG`）。這些變數能讓 App 連到別的後端、載入別的網頁、執行別的程式；安裝檔用 Release 編譯。
- **正式版關掉 DevTools**（`AreDevToolsEnabled = false`）：DevTools 讀得到登入 session、能在頁面裡執行任意程式。
- **只打開自己的頁面**：`NavigationStarting` 只放行同來源的網址、`about:`／`data:`（殼自己顯示的錯誤頁），以及自己頁面產生的 `blob:` 網址（`IsAllowedInAppNavigation`）。使用者點的 http(s) 連結交給系統瀏覽器，其他直接擋下。這個殼沒有網址列，任何網站在這裡打開，使用者都分不出那是不是這個 App 的畫面。
- **不開新視窗**：`NewWindowRequested` 一律不給新視窗。
- 網頁本身另外有 CSP。殼注入的 shim 與 `ExecuteScriptAsync` 不受網頁的 CSP 限制；如果哪天被擋，殼跟網頁之間的訊息會整個斷掉（登入、OCR 都會失效）。

### 下載存到桌面

下載走 `fetch` + blob + `<a download>` 的標準路徑。`DownloadStarting` 把存檔位置換成桌面，同名檔案加 ` (1)`、` (2)` 後綴避免覆蓋。同一個事件只放行 `.txt`／`.docx`（`IsAllowedDownloadName`），檔名含 Windows 不允許的字元（例如 `:` 會被當成 NTFS 的替代資料流）也不收；不收的取消下載，並請網頁顯示錯誤提示，不然使用者按了下載卻什麼都沒發生。

### 檔案結構

```
src/ZhCnToTw/
├── ZhCnToTw.csproj             # 專案檔；版本號（三處之一）
├── App.xaml(.cs)               # 進入點
├── MainWindow.xaml(.cs)        # 主視窗、WebView2 初始化、虛擬主機、shim 與訊息分派、
│                               # 桌面版網址參數（含 appMajor/appMinor）、睡眠保護、下載、重新整理
├── GoogleDesktopSignIn.cs      # 桌面版 Google 登入（loopback + 系統瀏覽器）
├── OcrServiceManager.cs        # 本機 OCR 子行程生命週期、port/token、逾時重試
└── ProcessJobObject.cs         # Job Object：殼結束時連帶砍掉 OCR 子行程
packaging/
├── build_installer.bat         # 打包腳本（publish → web → ocr-service → Inno Setup）
├── installer.iss               # Inno Setup 腳本；版本號（三處之一）
└── AppIcon.ico
```

`packaging/staging/`、`packaging/dist/` 是打包產物，不進版控。

### 已知限制

- 版本號沒有自動化的追蹤機制，三處要手動一起改。
- 沒有 WebView2 Runtime 偵測與自動安裝：沒有 Runtime 時只會跳錯誤訊息然後關閉。
- 不支援 Windows 7／8.1、32 位元、ARM64。
- WebView2 的網頁程序掛掉時，只監聽 `ProcessFailed` 寫 log，沒有 Mac 版那種換成原生提示畫面的復原。
- 安裝檔沒有程式碼簽章。
- 從 1.x 升級到 2.0 要重新登入一次（網頁來源從 `file://` 換成虛擬主機）。
- Chromium 的 Local Network Access 之後可能限制網頁連到 `127.0.0.1`，本機 OCR 服務正好在那裡。WebView2 目前關著這項限制；哪天啟用了，要在 `MainWindow.xaml.cs` 替 `https://zh-cn-to-tw.example` 開權限。

---

# 架設 SOP / Setup Guide

## Part A. 開發環境需求

### 1. 只是要在本機把殼跑起來

1. **.NET SDK 10.0**：用 `dotnet --version` 確認，沒有的話：

   ```powershell
   winget install --id Microsoft.DotNet.SDK.10 --source winget
   ```

2. **Microsoft Edge WebView2 Runtime**：Windows 10/11 通常已經內建，沒有的話殼啟動時會跳錯誤訊息。
3. 這個 repo 要跟 `zh-cn-to-tw-web` 一起放在 meta-repo `zh-cn-to-tw` 底下。旁邊沒有 `zh-cn-to-tw-web` 的話，畫面會顯示「找不到前端網頁」。

### 2. 要打包成安裝檔，另外還需要

1. **Inno Setup 6**：

   ```powershell
   winget install --id JRSoftware.InnoSetup
   ```

   腳本會依序在 `%LOCALAPPDATA%\Programs\Inno Setup 6\`、`%ProgramFiles(x86)%\Inno Setup 6\`、`%ProgramFiles%\Inno Setup 6\` 找 `ISCC.exe`。
2. **Python 3.12**：從 python.org 下載 3.12 的安裝檔（會一起裝 `py` 啟動器）。
3. **`zh-cn-to-tw-ocr-service` 的 venv**：打包腳本用 `zh-cn-to-tw-ocr-service\venv\Scripts\python.exe` 跑 PyInstaller，找不到或不是 3.12 就中止。venv（虛擬環境）是專案專用的一份 Python 套件資料夾，不會跟系統的 Python 混在一起。第一次要先建好（用其他版本建過的 venv 要整個刪掉重建）：

   ```powershell
   cd ..\zh-cn-to-tw-ocr-service
   py -3.12 -m venv venv
   venv\Scripts\Activate.ps1
   pip install -r requirements.txt -r requirements-build.txt
   ```

## Part B. 本機執行

```powershell
cd src\ZhCnToTw
dotnet run
```

第一次執行時，WebView2 會在 `%LocalAppData%\ZhCnToTw\WebView2` 建立使用者資料夾（存 localStorage、登入 session）。

這樣跑起來，登入與 Stage 2、Stage 3 可以直接用。**Stage 1 需要本機 OCR 服務**，`dotnet run` 的輸出目錄旁邊沒有 `ocr-service\`，要先設環境變數。最快的做法是直接用 OCR 服務的 venv（照 Part A 建好）：

```powershell
$env:OCR_SERVICE_DEV_PYTHON_DIR = "<meta-repo 的路徑>\zh-cn-to-tw-ocr-service"
dotnet run
```

## Part C. 環境變數總覽

全部都是開發用的，正式安裝的版本不需要設。前四個只有 Debug 版（例如 `dotnet run`）會讀，安裝檔用 Release 編譯，設了也沒有作用。

| 變數 | 必填 | 說明 |
|---|---|---|
| `WEB_BASE_URL_OVERRIDE` | 否 | 改載入這個網址（例如本機 `python -m http.server` 開的網頁），不走虛擬主機 |
| `WEB_API_BASE_OVERRIDE` | 否 | 改連這個後端（例如 `http://127.0.0.1:5001`），省略時連正式後端 |
| `OCR_SERVICE_DEV_PATH` | 否 | 指到本機打包好的 `zh-cn-to-tw-ocr-service.exe`，只在執行檔旁邊沒有 `ocr-service\` 時使用 |
| `OCR_SERVICE_DEV_PYTHON_DIR` | 否 | 指到 `zh-cn-to-tw-ocr-service` 的資料夾，殼直接用它的 `venv\Scripts\python.exe app.py` 啟動服務，不用每次重新打包。優先順序在 `OCR_SERVICE_DEV_PATH` 之後 |
| `WEB_REPO_OVERRIDE` | 否 | 只有打包腳本會讀：把另一個資料夾的前端包進安裝檔，取代旁邊的 `zh-cn-to-tw-web`（見 Part D） |

## Part D. 打包成安裝檔

在 meta-repo 根目錄執行：

```bat
build_app_exe.bat
```

它會清掉 `bin/`、`obj/`、`packaging\staging\`、`packaging\dist\`，然後依序 `dotnet publish`、複製前端、同步 OCR 服務的 venv 並用 PyInstaller 重新打包、Inno Setup 封裝。產物在 `zh-cn-to-tw-windows\packaging\dist\ZhCnToTw-Setup-<版本>.exe`。

- 第 3 步連續三次失敗並提示防毒軟體時，把 `zh-cn-to-tw-ocr-service` 資料夾加進防毒軟體的即時掃描排除清單後重跑。
- 要包進別的資料夾的前端（例如另一個 git worktree 裡還沒合併的分支），在同一個命令提示字元視窗先設 `WEB_REPO_OVERRIDE`：

  ```bat
  set WEB_REPO_OVERRIDE=<前端資料夾的路徑>
  build_app_exe.bat
  ```

  第 2 步會印出實際複製的是哪個資料夾。測完要打正式版之前，執行 `set WEB_REPO_OVERRIDE=` 清掉它。

裝好之後確認：能登入、Stage 1 能跑完 OCR、Stage 2 與 Stage 3 能完成、能下載 .txt 與 .docx、關掉再打開仍是登入狀態。

---

# English

## zh-cn-to-tw-windows — Windows Desktop Shell

The Windows desktop shell of the script conversion tool, the counterpart of `zh-cn-to-tw-mac`: a native shell wrapping a WebView that embeds the `zh-cn-to-tw-web` frontend and manages the local `zh-cn-to-tw-ocr-service` subprocess. This document has two independent parts:

- **[Project Report](#project-report)**: what technology the shell uses and why it is designed this way.
- **[Setup Guide](#setup-guide)**: steps to run the shell locally and package it into an installer.

The two parts are deliberately separate; the report is background, the guide is the manual.

---

## Project Report

### What This Is

A WPF (.NET 10) + WebView2 desktop shell, packaged with Inno Setup into a single installer `ZhCnToTw-Setup-<version>.exe`. Features match the Mac 11+ build: desktop Google sign-in, Stage 1 (local OCR + LLM preprocessing), Stage 2 (template replacements), Stage 3 (LLM proofreading), sleep protection, and downloading results.

Supported: **Windows 10 (1607 or later) / Windows 11, 64-bit**, all in one build.

### System Architecture

```
zh-cn-to-tw/                       ← meta-repo, not deployed
├── build_app_exe.bat              ← packaging entry point: clears bin/obj, then calls build_installer.bat
├── zh-cn-to-tw-backend/           ← backend API, deployed on Render
├── zh-cn-to-tw-web/               ← frontend, copied into the installer when packaging
├── zh-cn-to-tw-mac/               ← macOS shell
├── zh-cn-to-tw-ocr-service/       ← local OCR, packaged with PyInstaller into the installer
└── zh-cn-to-tw-windows/           ← this repo
    ├── src/ZhCnToTw/
    └── packaging/
```

The installed layout, which the shell relies on at runtime:

```
%LocalAppData%\Programs\ZhCnToTw\
├── ZhCnToTw.exe                   ← the shell, self-contained, no separate .NET install needed
├── web\                           ← zh-cn-to-tw-web contents
└── ocr-service\
    └── zh-cn-to-tw-ocr-service.exe
```

During local development (`dotnet run`) there is no `web\` next to the executable, so the shell searches parent folders for the neighbouring `zh-cn-to-tw-web/index.html`. The OCR service has no such fallback; during development it is set with an environment variable (see the Setup Guide).

### Why WebView2

WebView2 is Microsoft's official embedded browser component, the closest concept to the Mac's WKWebView (the shell owns the lifecycle, content runs in an embedded engine), and most Windows 10/11 machines already have its Runtime through Windows Update. Electron ships a whole Chromium plus Node.js, easily over 100 MB; Tauri needs a separate Rust stack.

There is no detection or automatic installation of the WebView2 Runtime: without it, the `try/catch` in `InitializeWebViewAsync` shows an error and closes the app. That `try/catch` is deliberate: it sits under the async void lambda of `Loaded`, and without it users would just see the window vanish.

### The Page Loads from a Virtual Host

The shell uses WebView2's virtual host mapping (`SetVirtualHostNameToFolderMapping`) to map the web folder to `https://zh-cn-to-tw.example/` and load `index.html`.

- **The origin must be fixed**: `localStorage` (where sign-in state lives) is separated by origin. A local HTTP server would have a different port each time, so users would have to sign in on every launch. A virtual host has no port, and its name is hard-coded as `WebVirtualHost` in `MainWindow.xaml.cs`.
- **No `file://`**: its origin is `"null"`, and the page's ES modules would be blocked by CORS.
- **The `.example` domain**: a top-level domain reserved for examples, guaranteed never to be a real site; `.local` is deliberately avoided because the WebView2 docs say it slows navigation. Changing the name changes the origin: everyone's sign-in is lost and the CORS allow-lists of `zh-cn-to-tw-backend` and `zh-cn-to-tw-ocr-service` must change too.
- **Access is `Deny`**: only this origin's own pages can read the folder.
- **The HTTP disk cache is cleared on every launch**: files loaded over https are cached, and after an update WebView2 might keep serving old code from the cache without any sign. So `Profile.ClearBrowsingDataAsync(DiskCache)` runs before loading; it clears only the disk cache, leaves `localStorage` alone, and a failure does not block start-up.

### Why Windows 10 1607+, 64-bit

- .NET 10's minimum is Windows 10 1607; Windows 7 / 8.1 are not supported.
- x64 only: `build_installer.bat` publishes with `-r win-x64`, and `installer.iss` uses `ArchitecturesAllowed=x64compatible`; the bundled OCR service is also packaged on x64 Python.
- The OCR engine does not need AVX2: the OCR service uses `rapidocr_onnxruntime` rather than paddlepaddle (whose pip wheels assume AVX2 and crash the whole program on older CPUs), which is what lets it run on older CPUs.

### Talking to a Frontend Written for WKWebView

The shared frontend calls the shell with `window.webkit.messageHandlers.<name>.postMessage(...)`, a WebKit-only API that WebView2 lacks. Rather than change the shared frontend (which would need re-verifying on both platforms), the shell injects a shim with `AddScriptToExecuteOnDocumentCreatedAsync` that adds this object before the page loads and forwards calls to WebView2's `window.chrome.webview.postMessage`; the shell dispatches on each message's `channel` in `WebMessageReceived` (`OnWebMessageReceived`).

- The shim only provides channels this shell actually handles: `consoleLog`, `desktopSignIn`, `ocrService`, `activityGuard`. `legacyDownload`, needed only by Mac 10.15, is not provided, so the page never calls it: a channel letting the page make the shell write files stays closed when it is not needed.
- Before handling any message, the shell checks the sending page has the same origin it loaded (`IsFromOwnPage`) and ignores it otherwise: if the WebView were ever taken to another site, that site could call `postMessage` too. `WebMessageReceived` only receives messages from the top-level document.
- Frontend features that need no new channel require no change to the Windows shell.

### The Local OCR Service: Start on Use, Stop When Done

`OcrServiceManager.cs` mirrors the Mac's `OCRServiceManager.swift`, deliberately behaving the same:

- **No fixed port**: the OCR service asks the system for a free port; the shell reads the `OCR_SERVICE_PORT=<port>` line from the subprocess's stdout and writes it into the page's `window.__OCR_PORT__` with `ExecuteScriptAsync`. A fixed port is easily held by an old process that did not exit cleanly.
- **Token**: the shell generates a random token at every launch, passes it to the subprocess in `OCR_SERVICE_TOKEN`, and puts it in the page URL as `ocrToken`; the local service only accepts requests carrying it. Both must be the same value.
- **Lifecycle**: the service is normally off; the page sends `start` through the `ocrService` channel when it needs OCR and `stop` when done (success or failure), and it also stops when the app closes. There is deliberately no periodic auto-restart.
- **Start-up timeout and retries**: on first launch the system (including antivirus) checks the hundreds of executables inside the service, which can take a minute or two, so each attempt waits up to 180 seconds, for at most two attempts. `EnsureRunning` resets the retry count on every call: each call is a fresh attempt by the user.
- **Callbacks always check they belong to the current process**: `OutputDataReceived` / `Exited` can arrive after a new process has started, so each checks `ReferenceEquals(_process, process)`; otherwise it would overwrite the new process's state.

### Orphan Processes: a Job Object

The OCR service's own orphan watchdog polls `os.getppid()`, which is useless on Windows: Windows does not reparent orphans, so the value is fixed at creation. `ProcessJobObject.cs` uses a Windows Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) instead: the subprocess is added to a job held by the shell right after starting, and whether the shell closes normally, is killed from Task Manager or crashes, the system kills the subprocess with it, with no polling gap. If creating the job fails it is silently skipped; it is an extra safeguard, not a core feature.

### Google Desktop Sign-in: System Browser + Loopback HTTP

Google restricts OAuth inside embedded browsers, so this follows the same approach as the Mac build (RFC 8252, Google's recommendation for native desktop apps):

1. A loopback TCP listener starts on the fixed address `127.0.0.1:53682`.
2. The system browser opens Google's sign-in page with `redirect_uri` pointing at the listener's `/callback`, a random `state` unique to this sign-in, and the SHA-256 of this sign-in's raw nonce.
3. The user signs in in the browser, and Google POSTs the `id_token` with the `state` back using `response_mode=form_post`.
4. A missing or mismatched `state` is treated as not this sign-in's callback, and waiting continues. With a matching `state`, a JWT-shaped `id_token` is handed with the raw nonce to the page's `handleCredentialResponse()`; no token (the user cancelled, Google reported an error) fails the sign-in immediately instead of waiting for the 300-second timeout.

- **Why check `state`**: the port is fixed, and any program on the same computer can connect to it.
- **Why a nonce**: the raw value stays inside the app; the token passes through the system browser and the local callback but the raw value does not, so someone who only obtains the token cannot get a session. The hashing (`HashedNonce`) must match the backend and the Mac build exactly.
- **The listener keeps accepting connections until this sign-in's callback arrives or it times out**: the browser may open a pre-warmed connection first, and accepting only the first connection would reject the real callback.
- The token is passed to the page as a JavaScript string literal produced by `JsonSerializer`, never escaped by hand.
- `HttpListener` is deliberately avoided: in some environments non-admins must first reserve a URL ACL with `netsh`, and users should not need to run an admin command to sign in. `TcpListener` handles a minimal HTTP request and response by hand instead.
- The `client_id` is shared with the Mac build: Google's "authorised redirect URIs" are exact string matches, and Windows uses the same port and path, so nothing extra had to be registered.
- The debug log is `%LocalAppData%\ZhCnToTw\oauth_debug.log`, keeping only the length of `id_token`, rotated above 256 KB.

### Version Numbers and Forced Updates

The version is hard-coded in three places that must change together:

| Location | What it affects |
|---|---|
| `Version` / `FileVersion` / `AssemblyVersion` in `src/ZhCnToTw/ZhCnToTw.csproj` | the version in File Explorer's Properties |
| `MyAppVersion` in `packaging/installer.iss` | the installer file name and the version shown in Programs and Features |
| `appMajor` / `appMinor` in `src/ZhCnToTw/MainWindow.xaml.cs` | the version the page reports to the backend |

The version is kept aligned with the Mac build (the same number means the same frontend features), but there is no shared mechanism. The backend compares only major/minor, so every release must bump the minor. The page queries forced updates with `os=windows&os_version=default`; the frontend of 1.x and of the first 2.0 release sent `os=macos&os_version=windows`.

### Packaging: the Inno Setup Installer

`packaging/build_installer.bat` does four things:

1. `dotnet publish` (self-contained, win-x64, Release) to `packaging\staging\app\`, so users need no separate .NET install. Windows Update never touches the bundled .NET, so the target framework must be an LTS still in support, built with the newest SDK.
2. Copies `index.html`, `assets\`, `css\` and `js\` from `zh-cn-to-tw-web` into `staging\app\web\`. Only these, never the whole folder: it may hold local files that are not under version control, and they would be published in the installer.
3. Syncs `zh-cn-to-tw-ocr-service`'s venv to `requirements.txt` and `requirements-build.txt`, repackages it with PyInstaller, and copies it into `staging\app\ocr-service\`. The sync cannot be skipped: PyInstaller bundles what is actually installed in the venv, not what the requirements files say. It stops if the venv is not Python 3.12.
4. Wraps `staging\app\` into `packaging\dist\ZhCnToTw-Setup-<version>.exe` with Inno Setup's `ISCC.exe`.

Every step really rebuilds rather than reusing old output: reusing it would package stale content into a file that looks brand new.

Some deliberate decisions:

- **Installing needs no administrator rights**: `PrivilegesRequired=lowest`, installed to `{localappdata}\Programs\ZhCnToTw`, with WebView2 user data in `%LocalAppData%\ZhCnToTw\WebView2`, so nothing touches folders that need admin rights.
- **Uninstalling asks whether to delete the sign-in state**: `%LocalAppData%\ZhCnToTw\` (WebView2 data, sign-in session, `oauth_debug.log`) is outside the install folder, and the uninstaller asks, since a user may only be reinstalling and want to stay signed in.
- **Chinese display names, ASCII file names**: the window title, Start menu and shortcuts say 「繁化助手」; the executable and installer names stay ASCII to avoid tools that handle non-ASCII file names inconsistently.
- **The PyInstaller call is retried up to 3 times**: PyInstaller reopens the exe right after writing it, and antivirus real-time scanning can lock it and make it fail; rerunning usually succeeds.
- **The batch files avoid multi-line parenthesised blocks and use only ASCII**: `cmd.exe` handles multi-line `( ... )` bodies and non-ASCII source unreliably and can stop silently. Everything uses single-line `if X goto label`, and paths are normalised with `%%~f` first.

### Release Builds Close Developer Entry Points and Open Only Their Own Page

- **Development environment variables are read only by Debug builds**: `WEB_BASE_URL_OVERRIDE`, `WEB_API_BASE_OVERRIDE`, `OCR_SERVICE_DEV_PATH`, `OCR_SERVICE_DEV_PYTHON_DIR` (`MainWindow.DevelopmentOverride`, `#if DEBUG`). They can make the app connect to another backend, load another page or run another program; the installer is built in Release.
- **DevTools are off in release builds** (`AreDevToolsEnabled = false`): DevTools can read the sign-in session and run arbitrary code in the page.
- **Only its own page opens**: `NavigationStarting` allows only same-origin URLs, `about:` / `data:` (the shell's own error page), and `blob:` URLs created by its own page (`IsAllowedInAppNavigation`). http(s) links the user clicks go to the system browser; everything else is blocked. The shell has no address bar, so if any website opened inside it, users could not tell whether it was this app's screen.
- **No new windows**: `NewWindowRequested` never gets a new window.
- The page also has its own CSP. The shell's injected shim and `ExecuteScriptAsync` are not subject to the page's CSP; if they ever were blocked, all messaging between shell and page would break (sign-in and OCR would fail).

### Downloads Go to the Desktop

Downloads use the standard `fetch` + blob + `<a download>` path. `DownloadStarting` changes the save location to the Desktop and adds ` (1)`, ` (2)` suffixes so earlier files with the same name are not overwritten. The same event allows only `.txt` / `.docx` (`IsAllowedDownloadName`) and rejects names with characters Windows forbids (e.g. `:`, which NTFS would treat as an alternate data stream); rejected downloads are cancelled and the page is asked to show an error, otherwise the user would press download and nothing would happen.

### File Structure

```
src/ZhCnToTw/
├── ZhCnToTw.csproj             # project file; version (one of three places)
├── App.xaml(.cs)               # entry point
├── MainWindow.xaml(.cs)        # main window, WebView2 init, virtual host, shim and message dispatch,
│                               # desktop URL parameters (incl. appMajor/appMinor), sleep protection, downloads, reload
├── GoogleDesktopSignIn.cs      # desktop Google sign-in (loopback + system browser)
├── OcrServiceManager.cs        # local OCR subprocess lifecycle, port/token, timeout and retries
└── ProcessJobObject.cs         # Job Object: kills the OCR subprocess when the shell exits
packaging/
├── build_installer.bat         # packaging script (publish → web → ocr-service → Inno Setup)
├── installer.iss               # Inno Setup script; version (one of three places)
└── AppIcon.ico
```

`packaging/staging/` and `packaging/dist/` are build output, not under version control.

### Known Limitations

- There is no automated version tracking; the three places must be changed together by hand.
- No WebView2 Runtime detection or automatic installation: without it the app shows an error and closes.
- Windows 7 / 8.1, 32-bit and ARM64 are not supported.
- When WebView2's page process crashes, the shell only logs `ProcessFailed`; there is no recovery screen like the Mac build's.
- The installer is not code-signed.
- Upgrading from 1.x to 2.0 requires signing in once more (the page's origin changed from `file://` to the virtual host).
- Chromium's Local Network Access may later restrict pages from reaching `127.0.0.1`, where the local OCR service lives. WebView2 currently keeps this off; if it is ever enabled, `MainWindow.xaml.cs` must grant permission for `https://zh-cn-to-tw.example`.

---

# Setup Guide

## Part A. Development Environment Requirements

### 1. Just running the shell locally

1. **.NET SDK 10.0**: check with `dotnet --version`; if missing:

   ```powershell
   winget install --id Microsoft.DotNet.SDK.10 --source winget
   ```

2. **Microsoft Edge WebView2 Runtime**: usually built into Windows 10/11; without it the shell shows an error at start-up.
3. This repo must sit with `zh-cn-to-tw-web` inside the meta-repo `zh-cn-to-tw`. Without `zh-cn-to-tw-web` next to it, the window shows "frontend page not found".

### 2. Additionally needed for packaging an installer

1. **Inno Setup 6**:

   ```powershell
   winget install --id JRSoftware.InnoSetup
   ```

   The script looks for `ISCC.exe` in `%LOCALAPPDATA%\Programs\Inno Setup 6\`, `%ProgramFiles(x86)%\Inno Setup 6\` and `%ProgramFiles%\Inno Setup 6\`, in that order.
2. **Python 3.12**: download the 3.12 installer from python.org (it also installs the `py` launcher).
3. **`zh-cn-to-tw-ocr-service`'s venv**: the packaging script runs PyInstaller with `zh-cn-to-tw-ocr-service\venv\Scripts\python.exe` and stops if it is missing or not 3.12. A venv (virtual environment) is a project-only folder of Python packages, kept apart from the system Python. Create it the first time (delete and recreate any venv built with another version):

   ```powershell
   cd ..\zh-cn-to-tw-ocr-service
   py -3.12 -m venv venv
   venv\Scripts\Activate.ps1
   pip install -r requirements.txt -r requirements-build.txt
   ```

## Part B. Running Locally

```powershell
cd src\ZhCnToTw
dotnet run
```

On first run WebView2 creates its user folder at `%LocalAppData%\ZhCnToTw\WebView2` (localStorage, sign-in session).

Run this way, sign-in and Stages 2 and 3 work directly. **Stage 1 needs the local OCR service**, and there is no `ocr-service\` next to `dotnet run`'s output, so set an environment variable first. The quickest way is to use the OCR service's venv directly (built as in Part A):

```powershell
$env:OCR_SERVICE_DEV_PYTHON_DIR = "<path to the meta-repo>\zh-cn-to-tw-ocr-service"
dotnet run
```

## Part C. Environment Variables

All are for development; installed versions need none of them. The first four are read only by Debug builds (e.g. `dotnet run`); the installer is built in Release, where setting them has no effect.

| Variable | Required | Description |
|---|---|---|
| `WEB_BASE_URL_OVERRIDE` | No | load this address instead (e.g. a page from a local `python -m http.server`), bypassing the virtual host |
| `WEB_API_BASE_OVERRIDE` | No | connect to this backend instead (e.g. `http://127.0.0.1:5001`); defaults to the production backend |
| `OCR_SERVICE_DEV_PATH` | No | points at a locally packaged `zh-cn-to-tw-ocr-service.exe`, used only when there is no `ocr-service\` next to the executable |
| `OCR_SERVICE_DEV_PYTHON_DIR` | No | points at the `zh-cn-to-tw-ocr-service` folder; the shell starts the service with its `venv\Scripts\python.exe app.py`, no repackaging needed. Checked after `OCR_SERVICE_DEV_PATH` |
| `WEB_REPO_OVERRIDE` | No | read only by the packaging script: package the frontend from another folder instead of the neighbouring `zh-cn-to-tw-web` (see Part D) |

## Part D. Packaging an Installer

From the meta-repo root:

```bat
build_app_exe.bat
```

It clears `bin/`, `obj/`, `packaging\staging\` and `packaging\dist\`, then runs `dotnet publish`, copies the frontend, syncs the OCR service's venv and repackages it with PyInstaller, and wraps everything with Inno Setup. The output is `zh-cn-to-tw-windows\packaging\dist\ZhCnToTw-Setup-<version>.exe`.

- If step 3 fails three times in a row and mentions antivirus, add the `zh-cn-to-tw-ocr-service` folder to the antivirus real-time scanning exclusions and rerun.
- To package a frontend from another folder (for example an unmerged branch in another git worktree), set `WEB_REPO_OVERRIDE` in the same Command Prompt window first:

  ```bat
  set WEB_REPO_OVERRIDE=<path to the frontend folder>
  build_app_exe.bat
  ```

  Step 2 prints which folder was actually copied. Before building a release, clear it with `set WEB_REPO_OVERRIDE=`.

After installing, check: sign-in works, Stage 1 finishes OCR, Stages 2 and 3 complete, .txt and .docx download, and you are still signed in after closing and reopening the app.
