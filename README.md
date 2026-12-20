# 華語智慧備課系統｜TCFL Smart Prep Hub

本專案為可部署至 GitHub Pages 的靜態網站，首頁不包含姓名或學號。

## 內容
- `index.html`：整合首頁，含搜尋與分類篩選
- `style.css`：共用響應式樣式
- `tools/`：8 個可獨立開啟的 HTML 工具

## 部署到 GitHub Pages
1. 在 GitHub 建立一個新的 Repository（建議名稱 `tcfl-smart-prep`）。
2. 將本資料夾中的所有檔案上傳至 Repository 根目錄，保留 `tools/` 資料夾結構。
3. 進入 Repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 選擇 **Deploy from a branch**。
5. Branch 選 `main`，資料夾選 `/(root)`，按 Save。
6. 等待部署完成後，開啟 GitHub Pages 提供的網址。

## 注意
- 第 4 項是本地文本初步統計工具，未串接國教院官方詞表 API；請透過工具內的官方連結逐項核對 TBCL 等級。
- 第 7 項採規則式提示，不是聲學分析或自動語音辨識。
- 若課程要求 Python/Streamlit 工具，需另外部署 Streamlit 應用；此版本的 8 個工具均為獨立 HTML，符合靜態 GitHub Pages 部署方式。
- 請在繳交前依老師要求測試連結、核對教材內容與評量答案。
