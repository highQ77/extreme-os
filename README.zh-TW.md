# extremeOS

[English](README.md) | 繁體中文

在瀏覽器裡使用的桌面，把我做的網頁工具收在同一個地方：點圖示就以視窗開啟，可以移動、縮放、並排，再搭配會動的互動桌布。

整個桌面是一個 `index.html`，用原生 HTML、CSS、JavaScript 寫成，沒有框架，也不需要安裝或建置。

## 開始使用

用瀏覽器打開 `index.html` 就可以了。`strata.png` 是預設桌布，要和 `index.html` 放在同一個資料夾。

桌面可以離線使用，但各個 app 是獨立的網站，開啟時需要網路。離線時字型會改用系統字型。

## 內建 app

| 名稱 | 用途 |
| --- | --- |
| [WowFocus](https://highq77.github.io/claude-0023-wowfocus/) | 照片景深模擬 |
| [P5.py](https://highq77.github.io/claude-0022-p5.py/) | 在瀏覽器寫 Python 創作 |
| [Paper](https://highq77.github.io/claude-0021-paper/) | 文件、簡報與試算表 |
| [IDBSQL](https://highq77.github.io/claude-0019-idb-sql-manager/) | 用 SQL 管理 IndexedDB |
| [PeerRoom](https://highq77.github.io/claude-0018-mini-room/) | 點對點加密視訊會議 |
| [墨韻](https://highq77.github.io/claude-0015-calligraphy/) | 書法繪製 |
| [Works](https://highq77.github.io) | William77 作品集 |

## 桌布

點工作列右側的桌布按鈕更換。

| 桌布 | 互動 |
| --- | --- |
| 層疊（預設） | 靜態圖片 |
| 101 煙火 | 點夜空施放煙火，點 101 塔身引爆連發，移動滑鼠環顧四周 |
| 怒海木船 | 拖曳旋轉鏡頭，往上拖可潛入水中；滾輪拉近拉遠，點一下召來閃電 |
| 鯉魚池 | 點水面餵魚，滑過水面起漣漪，荷葉與荷花可以拖曳 |
| 流螢草地 | 滑過撥開草叢，點草地驚起流螢，點蒲公英吹散種子 |
| 我的照片 | 使用自己的圖片 |

「時段配色」有清晨、白天、黃昏、夜晚四種，選「自動」會依照現在時間切換。

## 操作

| 動作 | 方式 |
| --- | --- |
| 搜尋並開啟 app | `⌘K` 或 `Ctrl+K`，方向鍵選擇，`Enter` 開啟 |
| 最大化或還原視窗 | 雙擊標題列，或把視窗拖到畫面頂端 |
| 並排視窗 | 把視窗拖到畫面左緣或右緣 |
| 查看所有視窗 | 工作列左側的視窗總覽按鈕 |
| 排列圖示 | 直接拖曳；在桌面按右鍵選「整理圖示」可恢復排列 |
| 切換中英文 | 工作列右側的「EN」/「中文」按鈕 |
| 關閉面板或視窗總覽 | `Esc` |

切換語言只影響桌面本身，各 app 視窗內的語言要在該 app 裡設定。

## 瀏覽器需求

- 四個動態桌布需要 **WebGL2**。
- 怒海木船和 101 煙火比較吃顯示卡。怒海木船在速度跟不上時會自動降低解析度；如果仍然不順，請改用其他桌布。
- 視窗最大化蓋住桌布時，動態桌布會暫停。
- 系統開啟「減少動態效果」時，動態桌布會改為靜止畫面。
- 目前只在桌面版 Chrome 測試過，Safari、Firefox 與觸控裝置還沒有完整測試。

## 資料放在哪裡

語言、桌布、時段配色、圖示位置、開啟的視窗和自選照片，都存在這個瀏覽器的 localStorage，不會上傳。清除瀏覽資料會恢復成預設值。照片太大時可能存不下來，重新整理後會回到預設桌布。

## 修改

所有內容都在 `index.html`，搜尋下列名稱就能找到位置。介面文字寫成 `['中文', 'English']`，兩種語言相同時寫一個字串即可。

| 想改的東西 | 搜尋 |
| --- | --- |
| 新增或修改 app | `const APPS` |
| 介面文字 | `const TEXT` |
| 桌布名稱與操作提示 | `const WALLS`、`const TIPS` |
| 靜態桌布與縮圖 | `const ART` |
| 動態桌布清單 | `const LIVE` |
| 101 煙火、怒海木船的暗角、色差與顆粒 | `const LENS`（兩個桌布各有一組） |
| 怒海木船的燈光亮度 | `GLOW` |

新增 app 時，在 `APPS` 加一筆：

```js
{id:'myapp', name:'My App', desc:['中文說明', 'English description'], url:'https://example.com/',
 bar:'#131415', fg:'#ffffff', w:1100, h:740, icon:`<rect width="64" height="64" fill="#1d1e20"/>`},
```

`bar` 和 `fg` 是標題列的底色與文字色，`w` 和 `h` 是視窗的預設尺寸，`icon` 是 64 × 64 的 SVG 內容。網站必須允許被嵌入（iframe），否則視窗會是空白的。

## 檔案

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 整個桌面 |
| `strata.png` | 預設桌布 |
| `tips.txt` | app 名稱與網址的原始清單，執行時不會讀取 |
