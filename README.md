# 英文作文錯誤訂正筆記（離線 App 版）

這個資料夾是一個可以安裝到手機或 iPad 主畫面的網頁 App（PWA）：

- 從主畫面圖示打開是全螢幕，沒有瀏覽器網址列
- 第一次連網打開後，之後沒有網路也能用
- 作答進度、錯誤分析、檢查表都存在裝置上，關掉再開還在
- 「錯誤分析」頁最下面可以產生備份碼，換裝置時用來還原進度

## 檔案

| 檔案 | 用途 |
| --- | --- |
| index.html | App 本體（筆記、練習題、錯誤分析） |
| manifest.webmanifest | App 名稱、圖示、全螢幕設定 |
| sw.js | 離線快取 |
| apple-touch-icon.png、icon-192.png、icon-512.png | App 圖示 |

## 放到 GitHub Pages

1. 登入 GitHub，按右上角「+」→「New repository」，名稱例如 `english-app`，選 **Public**，按「Create repository」。
2. 在新的 repository 頁面按「uploading an existing file」，把這個資料夾裡的所有檔案拖進去（不要拖資料夾本身），按「Commit changes」。
3. 到「Settings」→ 左邊「Pages」→「Build and deployment」：Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按「Save」。
4. 等一到兩分鐘，同一頁上方會出現網址，格式是 `https://你的帳號.github.io/english-app/`。

## 安裝到主畫面

**iPhone／iPad**：用 **Safari** 打開網址 → 點「分享」（方框加向上箭頭）→「加入主畫面」→「新增」。

**Android**：用 Chrome 打開網址 → 右上角「⋮」→「安裝應用程式」或「加到主畫面」。

安裝後先在有網路的時候從主畫面打開一次，讓它把檔案存起來，之後就能離線使用。

## 之後要更新內容

1. 在 GitHub 上傳新的 `index.html`，蓋掉舊檔。
2. 打開 `sw.js`，把第一行附近的 `ewn-v1` 改成 `ewn-v2`（之後每次更新都加一），存檔。
3. 手機在有網路時打開 App，關掉再打開一次，就會換成新版。作答進度不會因為更新而消失。

## 注意

- 進度只存在那一台裝置上，不同裝置不會同步。要搬到別台裝置，用「錯誤分析」頁的備份碼。
- 刪除主畫面上的 App，或清除瀏覽器資料，進度會一起被刪掉，刪之前先備份。
- iPhone／iPad 上，從主畫面打開的 App 和在 Safari 裡打開的網頁，進度是分開的。請固定從主畫面打開。
- 字型在第一次連網時下載並存起來；如果第一次就沒網路，會改用系統字型，功能不受影響。
- 網址是公開的，知道網址的人都能打開，但每個人的進度只存在自己的裝置上，別人看不到。
