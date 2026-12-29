[English](README.md) | 繁體中文

# 編輯工作台

## 推廣重點 ／ Why & Highlights

> **核准才算數的編輯台：稿子一改，核准就失效。**<br>
> **An editorial desk where approval means something: change the text and it expires.**

寫作工具幫你起稿，卻記不住核准的是哪一版、依據哪些來源。<br>
Writing tools help you draft, then lose track of which version was approved against which sources.

- **版本不可改寫，可比對可還原**<br>Immutable versions with diff and restore
- **規則審稿與來源裁定**<br>Rule-based review and source adjudication
- **人工核准後才產影片企劃草稿**<br>Video plan draft only after human approval
- **預設只在本機（介面與規則為繁中）**<br>Local by default (UI and rules in Traditional Chinese)

## 快速上手

```powershell
git clone https://github.com/TWilightStudio-AI/editorial-workbench.git
cd editorial-workbench
pip install -r requirements.txt
mkdir library
Set-Content library\INDEX.yaml 'active_assets: {}'
$env:WORKBENCH_LIBRARY_ROOT = "$PWD\library"
.\start.ps1
```

接著打開 `http://127.0.0.1:8765`。介面與審稿規則為繁體中文。

---

## 完整說明

編輯工作台是以文件為中心的本機 AI 文書工作台。前台分成「新聞審稿」與「寫作助手」兩個入口，卡庫複雜度留在系統內部。

## 現階段能力

- 從素材卡庫的 `INDEX.yaml` 唯讀載入正式卡、模板與人物卡。
- 狀態符合 `20plus_close_read_complete` 的卡獨立標為「完整文本書目風格卡」，其餘文學風格卡另列。
- 不載入 `_draft` 隔離草稿。
- 顯示卡片正本 frontmatter 狀態與資格標籤。
- 建立、編輯、儲存與重新開啟文件。
- 每次有效儲存建立新版本；原稿雜湊永不改寫。
- 比較任意歷史版本與目前版本。
- 還原舊版本時建立新版本，不刪除歷史。
- 執行本機規則審稿，檢查高風險套語、連續標點、格式與過長段落。
- 保存本次卡片、模板、人物、輸入雜湊與審稿結果。
- 新聞審稿可上傳 TXT、MD、DOCX，或直接貼入中央編輯器。
- 新聞模式固定呈現新聞編輯、總編質疑、總編成品審與人類核准流程，並依本機預檢建議改寫人物卡。
- 來源線索可逐項標成已確認、存疑或來源缺口；無來源稿不能用假線索解鎖流程。
- 新聞編輯卡與總編卡可建立獨立、可追溯的保守修訂版本，並立即顯示前後差異。
- 人工核准綁定目前修訂版本、目前審稿紀錄與完整來源裁定快照；任一項變更即自動失效。
- 只有來源已處理、人物卡已修訂、修訂版已重審且人工核准後，才可建立「影音企劃草稿」；草稿不會自動派工。
- 影音企劃包含影音價值問題、採訪與攝影任務、30／60／90 秒及 YouTube 長版骨架、風險缺口與下一步。
- 新聞稿只保留單一輸入入口；來源線索由附件檔名、內文網址、記者／來源／採訪等署名行自動擷取，無法辨識時由審稿結果列為待補缺口，不要求使用者另填來源欄。
- 來源裁定、人物卡改寫、核准與影音企劃都比對前端看到的版本；舊分頁操作會回覆 409，不會套到新稿。
- 寫作助手先讀概念，再推薦最多 5 張風格卡，以白話說明內容取向、推薦理由、適用情境、不適用情境與卡片資格。

## 重要邊界

- 現在只有 `local_rules` 本機規則引擎，尚未連接外部模型。
- 新聞模式目前完成本機預檢與保守格式修訂；來源語義質疑、可讀性、有趣性與深度仍標示為等待語義模型。
- 選擇風格卡與人物卡會建立可追溯配置，但目前不會假裝已執行完整 AI 人格審稿。
- 新聞工作流已納入「新聞編輯卡 → 總編卡（質疑審＋成品審）」的卡片配置；目前執行引擎仍只有本機規則預檢，尚未連接完整語義模型。
- 人類可以在語義總編尚未接入時越權定稿，但介面與影音風險清單會明示「內部語義待補」，不可冒充總編通過。
- 影音企劃目前只產生可追溯的結構化骨架，固定標示「企劃草稿・不可派工」；不得視為正式採攝任務。
- 預設只綁定 `127.0.0.1`；要綁其他位址必須先在 `data/access.json` 把 `allow_external` 設為 `true` 並設定密碼，否則啟動即報錯。
- 本機 HTTP 服務會拒絕非本機 Host、跨站寫入與非 JSON 寫入；這仍不等於外網安全。
- **沒有 HTTPS**：對外開放時全程 HTTP 明文，密碼與稿件內容在網路上可被同網段側錄或竄改。只可用在區網或 Tailscale 等受信任網路，絕不可直接掛到公網或連接埠轉發到 Internet。
- 密碼是單一共用密碼，沒有帳號、沒有多因素、沒有稽核；session 只存在記憶體，伺服器重啟即全部失效。
- 登入通過後就是完整權限，包含改稿、核准與建立影音企劃草稿。

## 啟動

```powershell
Set-Location -LiteralPath '<你 clone 這個 repo 的位置>'
python -m pip install -r requirements.txt
.\start.ps1
```

瀏覽器入口：`http://127.0.0.1:8765`

### 開放外部連線（區網／Tailscale）

先確認 `data/access.json`：

```json
{ "password": "你的密碼", "allow_external": true }
```

再以對外位址啟動：

```powershell
python app.py --host 0.0.0.0 --port 8765
```

其他機器連 `http://<本機IP>:8765` 會被導向 `/login`，輸入密碼後取得 12 小時有效的 session；本機 `127.0.0.1` 來源維持免登入。開放前請先讀「重要邊界」的 HTTP 明文風險。

## 測試

```powershell
python -m compileall src tests
python -m unittest discover -s tests
```

## 主要路徑

- `app.py`：啟動入口。
- `src/catalog.py`：素材卡庫唯讀轉接器。
- `src/repository.py`：文件、版本與審稿紀錄。
- `src/review.py`：本機規則審稿。
- `src/server.py`：本機 HTTP API 與靜態網站。
- `static/`：三欄文檔工作台介面。
- `data/studio.db`：本機 SQLite 資料庫，首次啟動時建立。
- `data/access.json`：外部連線開關與登入密碼；不存在或 `allow_external` 為 false 時只綁本機。
- `tests/`：卡庫、原稿不可變與審稿規則測試。

## 資料正本

- 素材卡庫：環境變數 `WORKBENCH_LIBRARY_ROOT`（未隨 repo 發布）
- 新聞語料：環境變數 `WORKBENCH_NEWS_CORPUS_ROOT`（未隨 repo 發布）

應用程式不修改上述正本。

## 補充：啟動前需要卡庫、資料與限制

- **倉庫不含卡庫，而伺服器需要一個才能啟動。** 用 `--library-root` 或 `WORKBENCH_LIBRARY_ROOT` 指向含 `INDEX.yaml` 的目錄；內容只有 `active_assets: {}` 就能以空卡庫啟動。`src/catalog.py` 以 `INDEX.yaml` 為卡片、模板與人物卡的唯一正本。
- 第二個選填唯讀來源是 `WORKBENCH_NEWS_CORPUS_ROOT`（新聞分析語料目錄）。
- 需要 Python 3.10 以上，唯一相依是 `PyYAML`（`pip install -r requirements.txt`）。
- 選配：寫手引擎需要 `PATH` 上已登入的 `codex` CLI（指令定義在 `data/engine.json`，唯讀沙盒執行）；媒體流程需要 `ffmpeg`、`ffprobe` 與本機 faster-whisper 模型（`FFMPEG_DIR`、`data/media_config.json`）。
- `data/` 除了 `engine.json`、`media_config.json`、`writer_cards.json` 三個隨附設定檔外全部 gitignore；`studio.db`、上傳媒體、`access.json` 與暫存檔留在你的機器。**`data/access.json` 含明文共用密碼，務必維持 gitignore。**
- 介面、審稿規則與文件以繁體中文為主；規則審稿是為中文文章寫的。

## 授權

MIT，見 [LICENSE](LICENSE)。

English version: [README.md](README.md)
