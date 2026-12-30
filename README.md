# HTML / CSS 學習筆記與練習

這是一個網頁設計入門的學習專案,收錄 HTML 與 CSS 的各單元範例與練習檔,可直接用瀏覽器開啟檢視。

## 專案結構

```
HTML/
├── 01_html-skeleton.html      # HTML 文件結構
├── 02_text.html               # 文字元素
├── 03_image.html              # 圖片元素
├── 04_list.html               # 清單元素
├── 05_anchor.html             # 超連結元素
├── 06_text-css.html           # 文字樣式 (CSS)
├── 07_css-selector.html       # CSS 選擇器
├── 08_text-css-2.html         # 文字樣式進階 (CSS)
├── 09_anchor-css.html         # 超連結樣式
├── 10_list-css.html           # 清單樣式
├── 11_box-model.html          # 方塊模型
├── 12_float.html              # 浮動
├── 13_table.html              # 表格
├── 14_form.html               # 表單
├── 15_input.html              # input 元素
├── 16_iframe.html             # iframe
├── 17_position.html           # 定位 (position)
├── 18_display.html            # display
├── 19_flex.html               # Flexbox
├── css-weight.html            # CSS 權重
├── news.html / news-1.html    # 新聞頁面練習（本機保留，未納入版控）
├── practice.html              # 綜合練習筆記（本機保留，未納入版控）
├── style/                     # 外部 CSS 樣式表（news.css 本機保留，未納入版控）
├── generated_images/          # AI 生成之教學練習替代圖片
├── images/                    # 原始課堂圖片（本機保留，未納入版控）
├── fonts/                     # 本機自訂字型檔（未納入版控）
├── git/                       # （本機保留，未納入版控）
│   ├── flexbox/               # Flexbox 互動教學頁面 (含 nav.css / nav.js)
│   └── 課程範例/              # 課程單元範例 (Git 版本管理)
├── favicon.ico                # 網站圖示
├── 快捷鍵.txt                  # 編輯器快捷鍵筆記
└── 網頁設計入門-0819.pdf        # 課程講義（本機保留，未納入版控）
```

## 使用方式

1. 下載或 clone 本專案。
2. 以瀏覽器直接開啟任一 `.html` 檔即可;或使用 VS Code 搭配 Live Server 擴充功能預覽。
3. 建議依檔名編號順序閱讀,由基礎 HTML 到 CSS 版面配置。

## 學習內容

- **HTML 基礎**:文件結構、文字、圖片、清單、超連結、表格、表單、iframe
- **CSS 基礎**:選擇器、權重、文字/超連結/清單樣式、自訂字型
- **版面配置**:方塊模型、float、position、display、Flexbox

## 開發工具

- [Visual Studio Code](https://code.visualstudio.com/)
- 現代瀏覽器 (Chrome / Edge / Firefox)
- Git

## 備註

- 本儲存庫僅收錄個人學習筆記與練習檔。
- `generated_images/` 內的圖片為 AI 生成之教學練習替代素材（用以取代原始課堂與網路下載圖片）。
- `git/`（老師提供的獨立教學儲存庫）、`images/`（舊版素材）、`news.html`、`news-1.html`、`style/news.css`、`practice.html`、`網頁設計入門-0819.pdf`、VS Code 安裝檔、`favicon_io.zip`、`Thumbs.db` 以及 `fonts/` 下的 `.ttf`/`.otf` 字型檔皆已由 `.gitignore` 排除，僅保留於本機。
- 因此 clone 後，`05_anchor.html` 與 `16_iframe.html` 內的講義/安裝檔連結，以及 `08_text-css-2.html` 引用的自訂字型無法直接載入屬正常現象。
