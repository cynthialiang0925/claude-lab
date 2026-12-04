# 梁宇芹 Cynthia｜作品集 Portfolio

個人作品集 Landing Page，呈現「教育 × 內容設計 × 專案企劃」的經歷與專案實踐。

## 網站功能

- **首頁 Hero**：個人介紹與定位
- **個人簡介（About）**：背景、專長與經歷
- **專案實踐（Projects）**：專案卡片列表，支援分類篩選，點擊可開啟詳細內容視窗
- **聯繫合作（Contact）**：聯絡方式
- **導覽列**：固定於頂端，手機版提供選單按鈕（漢堡選單）
- **閱讀進度條**：捲動時於頁面頂端顯示閱讀進度
- **RWD 響應式設計**：針對平板與手機（760px / 720px / 600px / 560px / 520px 斷點）優化版面
- **無障礙設計**：跳至主要內容連結、鍵盤焦點樣式、尊重「減少動態效果」系統設定

## 使用技術

- **HTML5**：語意化結構（`header`、`section`、`aria-*` 屬性）
- **CSS3**：CSS 變數（莫蘭迪色系）、Flexbox / Grid 版面、Media Queries 響應式設計
- 少量原生 JavaScript：選單開合、專案篩選、詳細內容視窗與閱讀進度條

不需安裝任何套件或建置工具，所有程式碼都在單一檔案 `index.html` 中。

## 如何開啟

1. 下載或複製此專案：
   ```bash
   git clone https://github.com/cynthialiang0925/claude-lab.git
   ```
2. 進入資料夾，直接用瀏覽器開啟 `index.html`：
   - **方法一**：在檔案總管中對 `index.html` 按兩下
   - **方法二**：在 `index.html` 上按右鍵 →「開啟檔案」→ 選擇 Chrome、Edge、Firefox 或 Safari
   - **方法三**：將 `index.html` 拖曳到已開啟的瀏覽器視窗中
3. 想預覽手機版：在瀏覽器按 `F12` 開啟開發者工具，點選「裝置模擬」圖示（或 `Ctrl + Shift + M`）切換為手機尺寸。

## 檔案結構

```
claude-lab/
├── index.html   # 作品集網頁（HTML + CSS + JS）
├── note.txt     # 筆記
└── README.md    # 專案說明
```
