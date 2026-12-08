# 山歌簿｜客語拼音對照與歌曲創作靈感

四縣腔客語詞彙、多語詞意查詢與客語歌曲創作靈感的靜態網站。

## 功能

- 依客語漢字、拼音、華語/英文/日語詞意和分類即時搜尋、篩選。
- 複製單筆詞語拼音。
- 選擇歌曲主題、曲風與情緒，或隨機組合靈感。
- 產生可修改歌詞草稿和可複製的 AI 音樂生成 Prompt。
- 在生成區編輯客語拼音來源，轉成可直接貼入 Suno 的多語字符演唱文本並複製。
- 響應式版面，無 API 金鑰及外部資料傳輸需求。

## 本機使用

用瀏覽器開啟 index.html，或執行 python -m http.server 8000 並瀏覽 http://localhost:8000。

## Render 部署

將專案推送至 GitHub，在 Render 選 New → Static Site 並連結 repository。Build Command 留空，Publish Directory 設為 .。也可用附帶的 render.yaml Blueprint 建立服務。

## 資料格式與注意事項

每筆詞彙包含 hakka（客語漢字）、pinyin（四縣腔拼音）、mandarin、english、japanese（詞意翻譯）和 category。客語拼音演唱文本轉換會套用使用者指定的混合字母規則：送氣聲母、介音/韻尾、`sii`→`sư` 與入聲例外，並以越南文附加符號呈現輸入調號。拼寫是 AI 演唱用近似稿，不是教育部官方拼音；使用者可編輯來源，請依在地腔調核對讀音。三種語言欄位是語意對照，並非客語的逐音轉寫。客語有不同腔調、變調及在地用法；正式學習與發表前請向母語講者或可靠教材核音、校字。歌詞草稿也應由創作者依熟悉腔調修改。

## 系統規格與 AI 協作提示詞

目標使用者為客語學習者、教師、母語創作者及音樂人。請製作繁體中文、手機友善的客語拼音對照與歌曲靈感靜態網站；詞表應支援即時搜尋、分類篩選、單筆複製；靈感工具提供主題、曲風、情緒與隨機選擇，產生可修改的歌詞段落及可複製 AI 音樂 Prompt；註明翻譯為詞意對照、客語讀音需核實；無 API 金鑰即可部署至 Render Static Site。

- Gemini 分析階段：拆解使用者、詞表、搜尋、創作器、提示詞複製及部署文件需求，規劃資料欄位。
- Codex 撰寫階段：建立原生 HTML/CSS/JavaScript 網站、互動詞簿、創作配方、README 與 Render Blueprint。
- 雲端部署階段：專案已推送至 GitHub，並已在 Render Static Site 成功部署。

## 部署資料

GitHub repository：https://github.com/pingkkk0901/hakka-songbook
Render URL：https://hakka-songbook-pn5c.onrender.com
