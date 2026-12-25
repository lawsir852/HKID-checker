# HKID-checker

香港身份證號碼（HKID）格式及檢查碼核對工具。單頁 PWA，**全部計算喺用家部機完成**：零網絡請求、唔寫 localStorage、唔加統計、唔記錄輸入。

版本：**v1.0.2**

> ⚠️ 只核對格式同檢查碼，**唔證明號碼真實存在**。亂編 11 個號碼大約有 1 個會過關；要核實身份，請用入境事務處／「智方便」／e-Cert 等官方途徑。

## 功能

- 啟動 Splash：置中 logo ＋「Developed by Law Sir」，3 秒後淡出（撳一下可略過；`prefers-reduced-motion` 會跳過動畫、停留 1.5 秒）
- 頁尾依次顯示：私隱說明、免責聲明（「只核對格式同檢查碼，唔證明號碼真實存在」）、聯絡資料（「如有任何問題或查詢，請與本人聯絡 `lawsir.hk@gmail.com`」，`mailto:` 連結）
- 即時核對，唔使撳掣；手機優先、單手可用、跟系統深淺色、`aria-live` 讀屏播報
- **括號可選**：`A123456(3)`、`A1234563`、`A123456` 三種寫法都收
  - 有檢查碼 → 驗格式＋驗檢查碼
  - 冇檢查碼 → 只驗格式，並算出「檢查碼應為 X」連完整號碼
- 清洗大小寫、空格、連字符、全形字元；**唔會自動糾錯** O／0、I／1、S／5 等混淆字元，只會提示候選（最多改 2 個字元）
- 五級提示：空白／格式錯／檢查碼錯（附正確值）／疑似混淆字元／通過
- 可摺疊「睇下點計」：逐位加權表、加權和、mod 11 餘數、`11 − 餘數` 對應
- PWA：可加到主畫面、首次載入後**完整離線**、network-first HTML＋更新提示
- 自測：`?selftest=1` 或 console 執行 `__selfTest()`（已知向量＋0–9／A 全部檢查碼窮舉）

## 檔案

```
index.html             介面＋算法＋自測（全部邏輯喺呢一個檔）
standalone.html        單檔版本：圖示內嵌、冇 manifest／SW，適合直接傳去手機用 file:// 開
manifest.webmanifest   PWA manifest（name / short_name：HKID-checker）
sw.js                  Service Worker（network-first HTML、cache-first 靜態、版本清理）
icons/                 icon-192 / icon-512 / icon-maskable-512 / apple-touch-icon-180
```

## 唔用 hosting，直接擺落手機

Service Worker 同 PWA「安裝」一定要 HTTPS 或 localhost；用 `file://` 開係做唔到真正 PWA 安裝。唔想開 GitHub／Cloudflare 嘅話，用 `standalone.html`：

- 單一個檔（約 72KB），圖示已經 base64 內嵌，冇 manifest、冇 Service Worker、零網絡請求
- 用 AirDrop／WhatsApp／USB／雲端硬碟傳去手機，用瀏覽器開就用得；飛航模式都照用（因為根本冇網絡請求）
- Android：檔案管理員揀 Chrome 開；「加到主畫面」只會係書籤捷徑，唔係 PWA
- iPhone：存去「檔案」App，撳一下預覽（WebKit 渲染）；想加到主畫面，可用 a-Shell 之類 app 喺本機開 `localhost` 伺服器，再用 Safari 開（localhost 算安全來源，SW 行得通）

要真正 PWA（主畫面圖示、全屏、更新提示）仍然要 HTTPS：最簡單係 GitHub Pages（免費，開個帳號就得）。

改完 `index.html` 之後，記得重新跑 `python _tools/build_standalone.py` 重建 `standalone.html`（`_tools/` 唔會部署）。

## 演算法

1. 正規化：全形轉半形、轉大寫、剝走空格同連字符。
2. 解析：`1–2 個字母` ＋ `6 位數字` ＋ 可選檢查碼（括號內，或緊接數字後嘅第 7 位；檢查碼可為 `0–9` 或 `A`）。
3. 單字母前綴左邊補一個空格（值 36）；`A = 10 … Z = 35`，數字照面值。
4. 權重由左至右 `9, 8, 7, 6, 5, 4, 3, 2`，加權和 `sum`。
5. `r = sum mod 11`，`c = 11 − r`；`c = 10` 寫成 `A`，`c = 11` 寫成 `0`，其餘照數字。

已知向量：`A123456(3)`、`AB123456(9)`、`Z123456(1)`、`A000002(A)`、`A000010(0)`。

## 本機試

Service Worker 只喺 HTTPS 或 localhost 生效，所以唔好直接雙擊 `index.html`（演算法照行，但冇離線）。用任何靜態伺服器都得，例如：

```bash
cd checker
python -m http.server 8080
# 開 http://localhost:8080/
# 自測：http://localhost:8080/?selftest=1
```

## 部署上 GitHub Pages

1. 喺 GitHub 開一個 public repo，名 `HKID-checker`。
2. 把 `checker/` 入面全部檔案放喺 repo 根目錄（即 repo 根有 `index.html`、`manifest.webmanifest`、`sw.js`、`icons/`）。
3. Settings → Pages → Source 揀 `Deploy from a branch`，Branch 揀 `main`、資料夾 `/ (root)`，Save。
4. 等一兩分鐘，網址會係 `https://<你的用戶名>.github.io/HKID-checker/`（全部路徑都係相對路徑，之後搬去 Cloudflare Pages 或自訂網域都唔使改）。
5. 手機開網址：
   - iPhone（Safari）：「分享」→「加到主畫面」
   - Android（Chrome）：會彈安裝提示，或菜單 →「安裝應用程式／加到主畫面」

## 更新版本

改完 `index.html` 或任何靜態檔之後，把 `sw.js` 最上面嘅 `VERSION` 加一（例如 `'v1.0.2'` → `'v1.0.3'`，同 app 版本號一致）。已安裝嘅 PWA 下次開會偵測到新 Service Worker，畫面底部出現「有新版本 → 重新載入」，撳一下就會換新版；離線時照用舊 cache。

## 私隱

- 冇任何外部請求：唔用 CDN、唔用 web font、唔加分析或追蹤
- 輸入唔會離開部機、唔會寫入儲存空間、唔會出現喺 URL
- 原始碼冇任何真實身份證號碼；測試用例全部係構造出嚟嘅號碼
