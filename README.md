# 三分鐘客語｜Hakka Microlearning

適合通勤與工作空檔的客語句型練習 Web App。使用 FastAPI + Jinja2 + 原生 JavaScript + SQLite，單一 Web service 即可執行。

## 功能

- 四縣腔、海陸腔及四種上班族情境篩選
- 句型漢字、拼音、中文翻譯和發音提示
- 瀏覽器 Speech Synthesis 示範語音；麥克風錄音可回放
- 自我評分提示（目前為本地模擬回饋）
- SQLite 儲存完成單元、連續天數、待複習清單
- Render Blueprint 與持久化磁碟設定

> 原型使用瀏覽器合成語音作為免外部音檔的播放方式，讀音會因裝置語音引擎而異，並非客語錄音。麥克風錄音只在瀏覽器內回放、不會上傳伺服器。日後可替換播放器並在 `app.js` 評分事件串接 Speech API。

## 專案結構

```text
app/
  main.py             頁面與 JSON API
  database.py         SQLite 連線與 schema
  seed.py             可重複執行的種子資料
  templates/index.html
  static/app.js
  static/styles.css
requirements.txt
.env.example
render.yaml
```

## 本機啟動

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m app.seed
uvicorn app.main:app --reload
```

瀏覽 http://127.0.0.1:8000 。麥克風功能需 localhost 或 HTTPS，首次使用需允許瀏覽器存取麥克風。資料預設寫到 `./data/hakka.sqlite3`；透過環境變數設定 `DATABASE_PATH` 可更換位置（應用程式不會自動載入 `.env` 檔）。

## 測試方式

開啟首頁，切換腔調和情境、播放語音、錄音並回放、點選自我評分、收藏/移除句型、完成一個句型後重新載入確認進度。API 可在 `/docs` 查看及操作。此專案目前未附自動化測試。

## Render 部署

1. 將專案推送到 GitHub，於 Render 選 **New + → Blueprint** 並連結 repository。
2. Blueprint 指令：**Build Command** `pip install -r requirements.txt`；**Start Command** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`。Render 提供 `$PORT`，服務需綁定 `0.0.0.0`。
3. `render.yaml` 掛載 1 GB 持久化磁碟到 `/var/data`，並設 `DATABASE_PATH=/var/data/hakka.sqlite3`。磁碟可能需要付費方案，建立服務前請查看帳戶方案；未掛載持久磁碟時，本機檔案系統在重啟/重新部署後不保證保留。SQLite 不適合多個並行寫入副本。
4. 也可手動建立 Render Web Service，Python 環境，使用相同 Build/Start Command，並新增磁碟與 `DATABASE_PATH` 環境變數。

## API

- `GET /api/lessons?dialect=四縣腔&scenario=`：句型與情境
- `GET /api/progress`、`POST /api/complete/{lesson_id}`：進度
- `GET /api/review`、`POST /api/review/{lesson_id}`：待複習切換
