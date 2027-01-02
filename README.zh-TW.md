# kotsubu-pearl — 適用於 NVIDIA 顯示卡的非官方 PearlHash 挖礦程式（Windows 與 Linux）

[English](README.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [日本語](README.ja.md) | [Русский](README.ru.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Português (Brasil)](README.pt-BR.md) | [Türkçe](README.tr.md) | [한국어](README.ko.md) | [Tiếng Việt](README.vi.md)

> 本文是 README.md（英文）的譯文。如有出入，以英文版為準。

**非官方。** 這是一個業餘興趣專案，與 Pearl 專案、NVIDIA 以及任何礦池均無關聯，也未獲得其認可。

本程式以 *blackwell_pearl_miner*（bpm，ISC 授權條款，作者為該專案的貢獻者）為基礎，由 kotsubu 修改。
https://github.com/pushsoftnow/blackwell_pearl_miner

每一個份額（share）在送往礦池之前，都會先用 Pearl 官方驗證程式（`zk-pow`）檢查。

提問與回報問題，請使用本專案在 GitHub 上的 Issues 頁面：https://github.com/akabone-kotsubu/kotsubu-pearl/issues

## 壓縮檔內容

| 檔案 | 說明 |
|---|---|
| `kotsubu-pearl.exe` | 挖礦程式本體。它是單一檔案：旁邊不需要其他任何檔案。 |
| `start-example.bat` | 啟動檔範例。複製一份，在複本中填入你的礦池和錢包，然後按兩下複本。 |
| `README.md` | 本說明文件的英文原文（`README.<language>.md` 為各語言譯文）。 |
| `LICENSE` | 本程式的授權條款（ISC）。 |
| `THIRD_PARTY_NOTICES.md` | 本程式所使用的元件（Pearl、CUTLASS、CUDA 執行階段）。 |
| `THIRD_PARTY_LICENSES.txt` | 連結進本程式的 Rust 函式庫的授權條款全文。 |
| `SHA256SUMS.txt` | 壓縮檔內各檔案的 SHA-256。 |

上表列出的是 Windows 版壓縮檔。Linux 版壓縮檔以另外三個檔案取代表中的前兩個檔案：請參閱下方的「Linux」。

## 系統需求

* Windows 10 或 11，64 位元
* NVIDIA GeForce RTX 50 系列顯示卡（compute capability 12.0），至少 2 GiB 可用的顯示卡記憶體
* 較新的 NVIDIA 顯示卡驅動程式（支援 CUDA 12.8 或更新版本的驅動程式）。**不需要**安裝 CUDA Toolkit。

只在一張 RTX 50 系列顯示卡上測試過。同系列的其他顯示卡預期可以運作，但尚未試過。最近一次測試使用的是 NVIDIA 驅動程式 621.47。

本版本僅適用於 RTX 50 系列。其中不含給較舊顯示卡（RTX 40 系列及更早）使用的程式碼。

關於 Linux，請參閱下方的「Linux」。

## 開始之前

* **檢查下載的檔案。** 在 PowerShell 中執行 `Get-FileHash .\kotsubu-pearl.exe`，顯示的 SHA-256 必須與 `SHA256SUMS.txt` 中的相同（在舊式的命令提示字元中：`certutil -hashfile kotsubu-pearl.exe SHA256`）。請只從 https://github.com/akabone-kotsubu/kotsubu-pearl/releases 下載。
* **防毒軟體。** 不論作者是誰，挖礦程式常被防毒軟體標示為可疑。請不要關閉防毒軟體。如果它提出警告，請先核對上面的雜湊值，再自行判斷。
* **Windows 警告。** `kotsubu-pearl.exe` 沒有程式碼簽章。第一次執行下載的檔案時，Windows 可能會顯示 "Windows protected your PC"（中文為「Windows 已保護您的電腦」）。在決定是否執行之前，請先核對上面的雜湊值。
* **溫度與耗電。** 挖礦時顯示卡會持續滿載。請留意溫度和耗電量。顯示卡達到 85 °C 時，程式會自行停止挖礦並結束（`--max-temp`）。程式既不會更改顯示卡的功耗上限，也不會更改它的時脈。

## 快速開始

1. 在 `kotsubu-pearl.exe` 所在的資料夾中開啟 PowerShell。

2. 執行內建的自我測試。自我測試可離線執行，不需要礦池和錢包，大約十秒完成：

   ```powershell
   .\kotsubu-pearl.exe --self-test
   ```

   最後必須顯示 `self-test passed`。如果沒有顯示，請不要在這台電腦上用這個版本挖礦。

3. 開始挖礦。礦池位址請以礦池自己的頁面為準：

   ```powershell
   .\kotsubu-pearl.exe --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
   ```

   `YOUR_ADDRESS` 填礦池要求的內容（Pearl 地址或礦池帳號 ID）。`rig1` 是這台電腦的名稱，可以隨意取。

   有些礦池不讀取 `--worker`，而是讀取寫在地址後面的名稱（形如 `YOUR_ADDRESS/rig1`）。如果礦池頁面上顯示的名稱不是您設定的，請寫成 `--wallet YOUR_ADDRESS/rig1`（`--worker` 可以保留不動）。具體用哪種寫法，以礦池自己的頁面為準。

   如果不想每次都輸入指令，可以複製 `start-example.bat`，用文字編輯器在複本中填入同樣的值，然後按兩下複本。

4. 按 Ctrl+C 停止。程式會完成進行中的步驟，並等待礦池的最後回覆。再按一次 Ctrl+C 會立即結束。

## 選項

| 選項 | 意義 |
|---|---|
| `--pool URL` | 礦池端點：`HOST:PORT`、`stratum+tcp://HOST:PORT` 或 `stratum+ssl://HOST:PORT`（TLS）。每個備用礦池各再指定一次這個選項 |
| `--wallet`, `--worker` | 登入礦池時所需的資訊 |
| `--password TEXT` | 礦池密碼（礦池要求時填寫）。不加這個選項時，如果已設定環境變數 `POOL_PASSWORD`，程式就使用它的值；沒有設定則使用 `x` |
| `--seconds N` | 挖礦 N 秒後停止；礦池在最初的 N 秒內沒有送來任何任務時也會停止（預設：不限時） |
| `--device N` | 顯示卡編號（預設 0） |
| `--list-devices` | 列出顯示卡及其用於 `--device` 的編號，然後結束 |
| `--max-temp C` | 顯示卡達到此溫度時停止挖礦並結束（預設 85 °C） |
| `--resume-temp C` | 加上此選項後，達到 `--max-temp` 時程式不會結束，而是等待，一旦顯示卡降到這裡指定的溫度，就重新開始挖礦。每次等待至少一分鐘；每當重新開始挖礦後不久又達到上限，等待時間就會加長。 |
| `--max-rejects N` | 連續 N 個份額被拒絕後重新登入礦池（預設 10，0 表示永不） |
| `--watchdog-seconds N` | 挖礦連續 N 秒沒有進展時（例如因為顯示卡不再回應），以結束代碼 4 結束（預設 300，0 表示關閉） |
| `--api-port PORT` | 在 `http://127.0.0.1:PORT/` 以 JSON 提供狀態（預設關閉；僅限本機，唯讀） |
| `--background` | 有其他程式在用顯示卡運算時，本程式暫停。在 Windows 上，使用此選項執行期間，本程式還會把自己的顯示卡運算工作設為最低優先順序，讓其他程式的工作先執行。這不會變更 Windows 的任何設定；本程式結束後，這個最低優先順序也隨之失效。 |
| `--tune` | 在你的顯示卡上對程式隨附的核心（kernel）變體計時一次，此後就使用最快的那一個 |
| `--log PATH` | 事件記錄檔，每行一筆 JSON（預設 `logs\kotsubu-pearl-<time>.jsonl`） |
| `--cpu` | 用處理器而非顯示卡挖礦（實驗性功能，比顯示卡慢得多；需要 AVX2） |
| `--json` | 不使用一般的顯示方式，而是把事件以每行一筆 JSON 輸出（供監控工具使用） |

`.\kotsubu-pearl.exe --help` 會列出更多選項。

腳本可以根據 `kotsubu-pearl.exe` 的結束代碼判斷一次挖礦執行是怎樣結束的：

| 結束代碼 | 意義 |
|---|---|
| 0 | 你按了一次 Ctrl+C；或者 `--seconds` 的時間已到，而且礦池在此之前至少接受了一個份額 |
| 1 | 發生錯誤。命令列選項中的某些錯誤也會使程式以此代碼結束 |
| 2 | 命令列選項中的其餘錯誤，例如不存在的選項；或者 `--seconds` 的時間已到，而礦池在此之前沒有接受任何份額 |
| 3 | 顯示卡達到了 `--max-temp` 的上限；或者顯示卡的功耗上限與 `--power-limit` 指定的值不同 |
| 4 | 在 `--watchdog-seconds` 規定的時間內，挖礦沒有進展 |
| 130 | 你第二次按了 Ctrl+C |

使用 `stratum+ssl://` 時，程式會對照公用憑證授權單位和主機名稱來檢查礦池的憑證。沒有可以略過這項檢查的選項：使用自簽憑證的礦池會被拒絕。

預設情況下，程式不會開啟任何用來接受外來連線的連接埠。加上 `--api-port PORT` 後，可透過 `http://127.0.0.1:PORT/` 以 JSON 讀取狀態（速度、份額、礦池、顯示卡溫度）。只有本機上的程式可以存取，且為唯讀（無法透過它停止或變更任何東西），錢包地址不會顯示（會以與事件記錄檔中相同的遮罩取代）。監控工具也可以讀取 `--json` 的輸出或事件記錄檔。

## 多張顯示卡

一個 `kotsubu-pearl.exe` 處理程序在一張顯示卡上挖礦。在有多張顯示卡的電腦上，請為每張顯示卡各啟動一個處理程序：`--device 0`、`--device 1`，依此類推。使用 `start-example.bat` 時，請為每張顯示卡各複製一份該檔案，並把這個選項寫進每份複本的 `EXTRA` 那一行。請為每個處理程序設定各自的 `--worker` 名稱，讓礦池把它們分開顯示。也請為每個處理程序設定各自的 `--log` 檔案。
對於讀取地址後面名稱的礦池（見「快速開始」），請在地址後面為每個處理程序寫上不同的名稱。

尚未在有多張顯示卡的電腦上試過。

## Linux

Linux 版壓縮檔 `kotsubu-pearl-0.1.4-linux64.tar.gz` 裡是同一個挖礦程式。本說明文件的其餘內容同樣適用於它。本節列出不同之處。

**只在 WSL2 下確認過。** Linux 版本已在 WSL2 下建置並測試過（Windows 內的 Ubuntu 24.04，搭配 Windows 版 NVIDIA 驅動程式）。它尚未在直接以 Linux 開機的電腦上執行過，也尚未在挖礦作業系統上執行過。請把它當作實驗性版本看待。

### Linux 版壓縮檔內容

| 檔案 | 說明 |
|---|---|
| `kotsubu-pearl` | 挖礦程式本體。它是單一檔案：旁邊不需要其他任何檔案。 |
| `start-example.sh` | 啟動檔範例。複製一份，在複本中填入你的礦池和錢包，然後執行複本。 |
| `kotsubu-pearl.service.example` | systemd 使用者單元（user unit）範例，用來以服務的方式執行挖礦程式。 |

其餘檔案與 Windows 版壓縮檔中的相同。

### Linux 上的系統需求

* x86-64 處理器上的 64 位元 Linux，且 glibc 為 2.34 或更新版本（例如 Ubuntu 22.04 或更新版本）
* 上方「系統需求」中所列的顯示卡，搭配 Linux 版 NVIDIA 驅動程式（支援 CUDA 12.8 或更新版本的驅動程式）。**不需要**安裝 CUDA Toolkit。
* 不需要 root 權限。程式不會要求這項權限。

### 檢查下載的檔案並解壓縮

```bash
sha256sum kotsubu-pearl-0.1.4-linux64.tar.gz
tar -xzf kotsubu-pearl-0.1.4-linux64.tar.gz
cd kotsubu-pearl-0.1.4-linux64
sha256sum -c SHA256SUMS.txt
```

第一個指令顯示的 SHA-256 必須與發布頁面上所示的相同。最後一個指令必須對每個檔案都顯示 `OK`。請只從 https://github.com/akabone-kotsubu/kotsubu-pearl/releases 下載。

### 啟動

```bash
./kotsubu-pearl --self-test
./kotsubu-pearl --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
```

自我測試最後必須顯示 `self-test passed`。如果沒有顯示，請不要在這台電腦上用這個版本挖礦。與在 Windows 上一樣，按 Ctrl+C 停止挖礦程式。

如果不想每次都輸入指令，可以複製 `start-example.sh`（例如複製為 `start.sh`），用文字編輯器在複本中填入同樣的值，再用 `sh start.sh` 執行複本。若要以服務的方式執行挖礦程式，請參閱 `kotsubu-pearl.service.example` 開頭的幾行。

### 其他不同之處

* 本說明文件中寫著 `kotsubu-pearl.exe` 的地方，Linux 上的檔案是 `kotsubu-pearl`。請以 `./kotsubu-pearl` 啟動。
* 顯示卡核心（kernel）函式庫是從記憶體載入的：程式不會把任何函式庫檔案寫到暫存資料夾。
* `--tune` 的結果會存到 `~/.cache/kotsubu-pearl/tune.json`。如果已設定 `XDG_CACHE_HOME`，則改存到 `$XDG_CACHE_HOME/kotsubu-pearl/tune.json`。
* 事件記錄檔是目前資料夾下的 `logs/kotsubu-pearl-<time>.jsonl`。
* 關於防毒軟體和 Windows 警告的說明不適用。
* `--background` 在 WSL（Windows 內的 Linux）下無法使用。在那裡，NVIDIA 驅動程式不會把挖礦程式自己的工作與其他程式的工作區分開，因此若加上這個選項，挖礦程式就會因為自己的工作而一再暫停。在 WSL 下加上 `--background` 時，挖礦程式會拒絕啟動。如果想在 Windows 電腦上使用 `--background`，請用 Windows 版壓縮檔。
* 在直接以 Linux 開機的電腦上，這個版本尚未加上 `--background` 執行過。
* Linux 版本多了一個選項 `--priority PATH`：指定的程式在用顯示卡運算時，挖礦程式會暫停。在 WSL 下這個選項無法運作：那裡的 NVIDIA 驅動程式不會告知是哪個程式在用顯示卡運算，因此挖礦程式不會為指定的程式暫停，或者暫停片刻後，在該程式仍在運算時就恢復挖礦。在 WSL 下加上 `--priority` 啟動時，挖礦程式會顯示一則提示，說明 `--priority` 在那裡無法運作。在直接以 Linux 開機的電腦上，這個版本尚未加上 `--priority` 執行過。
* 回報問題時，請以你的 Linux 發行版及其版本代替 Windows 版本。

## 份額訊息行的意義

| 螢幕顯示 | 意義 |
|---|---|
| `SHARE ACCEPTED` | 礦池接受了這個份額。 |
| `SHARE STALE` | 份額送達時，礦池已經換到下一個任務。這不是故障：每個礦池都偶爾會發生。 |
| `SHARE REJECTED` | 礦池因其他原因拒絕了這個份額。這種情況不應該發生。如果一再發生，請停止並回報。連續 10 個被拒絕後，程式會自動重新登入礦池（`--max-rejects`）。 |

如果與礦池的連線中斷，程式會每隔幾秒重試一次，直到連線恢復。

## 遇到問題時

| 狀況 | 處理方式 |
|---|---|
| 按兩下 `kotsubu-pearl.exe` 後視窗立刻關閉 | 程式需要搭配選項執行。請從 PowerShell 啟動，或用 `start-example.bat` 的複本啟動。 |
| Windows 顯示 "Windows protected your PC"（中文為「Windows 已保護您的電腦」） | 這個檔案沒有程式碼簽章，而且對 Windows 來說是新檔案。請先核對 SHA-256，再自行判斷。 |
| `kotsubu-pearl.exe` 或 `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` 不見了 | 被你的防毒軟體移除了。請參閱「開始之前」。 |
| `this build has no kernels for ...` | 這張顯示卡不是 RTX 50 系列顯示卡。本版本無法使用它。 |
| `invalid device ordinal` | 沒有 `--device` 所指定編號的顯示卡。第一張顯示卡是 0。 |
| 其他的 `CUDA ... failed` | 請更新 NVIDIA 驅動程式，重新啟動電腦，然後再執行一次 `--self-test`。 |
| `TLS handshake ... invalid peer certificate` | 礦池的憑證未通過檢查。請檢查主機名稱，並確認連接埠是礦池的 TLS（SSL）連接埠。 |
| `pool did not authorize` | 礦池沒有接受登入。請把 `--wallet` 和 `--worker` 與礦池自己的頁面對照。 |
| `mining stopped: GPU temperature ...` | 顯示卡達到了 `--max-temp` 的上限。再次啟動前請先改善散熱。這種情況下 kotsubu-pearl 以結束代碼 3 結束，因此你自己撰寫的自動重新啟動腳本可以把這次停止與錯誤區分開，讓它保持停止。加上 `--resume-temp C` 後，程式不會在此結束，而是等待顯示卡降到該溫度後繼續挖礦。如果希望程式在散熱出問題之後保持停止，請不要加上這個選項。 |
| `WATCHDOG: mining made no progress ...` | 顯示卡不再回應，程式已以結束代碼 4 結束。`start-example.bat` 會自動重新啟動它（最多 5 次）。如果一再發生，請更新 NVIDIA 驅動程式，把顯示卡的任何超頻或降壓設定都還原為預設值，並檢查電腦的電源供應器與散熱。 |
| 大部分份額都是 `SHARE STALE` | 請檢查你的網路連線，或選擇離你較近的礦池伺服器。 |
| 視窗不再出現新的行 | 視窗暫停了輸出：在視窗內點擊並選取文字時會這樣。請按 Esc 或 Enter。這段期間挖礦仍在繼續，事件記錄檔中保留了所有的行。 |

回報問題時，請附上：以 `diag:` 開頭的那一行（程式在發生錯誤後會顯示它）、你的顯示卡名稱、你的 Windows 版本、你執行的指令（去掉你的錢包地址）、以及 `logs\` 中的事件記錄檔。
問題回報指南說明了上述各項在哪裡可以找到，以及哪些內容不能張貼：
https://github.com/akabone-kotsubu/kotsubu-pearl/blob/main/SUPPORT.md

## 開發者費用

本版本有 1 % 的時間為開發者挖礦：每為你挖礦大約一小時之後，就為開發者挖礦 36 秒。在礦池挖礦時，程式每隔固定時間會在同一個礦池另外登入一次（礦工名稱 `devfee`），工作一小段時間，然後回到你自己的登入；這段期間你自己的連線保持不斷。每一段都會顯示在螢幕上，並記錄在事件記錄檔中（`fee_slice`）。
第一段大約在啟動後 30 分鐘開始。
每次啟動程式，計時都從零重新開始。在第一段開始之前就結束的執行，一段也沒有。在第一段之後不久就結束的執行，為開發者挖礦的時間最多約占這次執行時間的 2 %。
程式沒有在挖礦的時間不計算在內，例如電腦睡眠的時間，或是因 `--resume-temp` 或 `--background` 選項而暫停的時間。如果在為開發者挖礦的過程中，這兩個選項之一使程式暫停，為開發者的挖礦就在那一刻結束，36 秒中剩下的部分之後也不會補上。
費率在本版本中是固定的，沒有變更或關閉它的選項。執行 `.\kotsubu-pearl.exe --fee-info` 可以顯示本版本的開發者費用。
開發者的地址不會顯示在螢幕上。在事件記錄檔中，它會以與你自己的地址相同的方式被遮蔽。

## 程式會在你的電腦上寫入什麼

* `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` — 顯示卡核心（kernel）函式庫。第一次啟動時從 `kotsubu-pearl.exe` 中寫出；之後只要這個檔案不見了，或與程式內的那一份不同，就會再寫出一次。如果新版本程式中的函式庫有變動，程式會用另一個檔名寫出新檔案，舊檔案仍會保留。舊檔案可以在程式沒有執行時刪除。
* `%LOCALAPPDATA%\kotsubu-pearl\tune.json` — `--tune` 的結果。
* 目前資料夾下的 `logs\kotsubu-pearl-<time>.jsonl` — 事件記錄檔。你的錢包地址不會寫入其中：在它的位置上，記錄檔只記錄每個 Pearl 地址開頭都有的前綴，以及你的地址的長度，例如 `prl1...(63 characters)`。少於 8 個字元的登入名稱（例如較短的礦池帳號名稱）會原樣寫入。記錄檔中仍有你的礦工名稱和礦池位址，所以分享記錄檔之前，請先看過一遍。使用 `--background` 或 `--priority` 時，記錄檔中還會有導致本程式暫停的那些程式的名稱（在 Linux 上還包括這些程式所在的資料夾）。
* 與事件記錄檔在同一個資料夾中的 `accepted-pool-proof.json` — 礦池最近一次接受的份額。程式寫入這個檔案時，旁邊會短暫出現一個暫存檔（`accepted-pool-proof.json.<number>.tmp`）。

程式只連線到你指定的一個或多個礦池。它不會檢查更新，也不會傳送使用資料。

## 測試狀態

已驗證和尚未驗證的項目：

* 已驗證：自我測試；在三個礦池上挖礦（一張 RTX 50 系列顯示卡）：在第一個礦池上透過一般 TCP 連線和 TLS 連線都執行過（最長一次執行 2 小時），在第二個和第三個礦池上透過一般 TCP 連線各執行了 15 分鐘。
* 只在本程式內建的測試礦池上驗證過、未在真實礦池上驗證：連線中斷後的重新連線。
* `--background` 只在一台 Windows 11 電腦上驗證過。在本程式內建的測試礦池上，另一個程式先後 13 次開始用顯示卡運算，本程式每次都暫停了。在第一個礦池上，同樣的情況出現了 6 次，本程式每次都暫停了，而且每次暫停結束後，份額都重新被接受。
* Windows 版本本身已在第一個礦池上透過 TLS 執行過 35 分鐘，執行時使用了 `--background`。在這 35 分鐘內，這個版本切換到用於開發者費用的登入再切換回來，共一個來回。在使用者的登入上，除了一個份額以外，所有份額都被接受；那個份額送達時，礦池已經換到下一個任務（`SHARE STALE`）。在用於開發者費用的登入上的那 36 秒內，沒有找到任何份額。其餘的執行，用的是幾個較早的版本。
* Linux 版本：只在 WSL2 下驗證過（自我測試、本程式內建的測試礦池，以及在第一個礦池上透過 TLS 進行的一次 35 分鐘的執行）。在這 35 分鐘內，這個版本切換到用於開發者費用的登入再切換回來，共一個來回。在使用者的登入上，所有份額都被接受。在用於開發者費用的登入上，找到了一個份額，而且已被接受。這個版本尚未在直接以 Linux 開機的電腦上執行過。
* 尚未驗證：超過 2 小時的連續執行、其他礦池、其他顯示卡、多張顯示卡、既從未安裝過 CUDA Toolkit 也從未安裝過 Visual Studio 的電腦。

請把這個版本當作早期版本看待。

## 授權條款

ISC，請見 `LICENSE`。第三方元件適用各自的授權條款，請見 `THIRD_PARTY_NOTICES.md` 和 `THIRD_PARTY_LICENSES.txt`。

本軟體依「現狀」提供，不附帶任何擔保。使用風險由你自行承擔。
