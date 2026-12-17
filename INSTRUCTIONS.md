# 俄羅斯電影新聞每日翻譯任務

## 來源
- https://www.kinometro.ru/news
- https://www.kinometro.ru/interview
- https://www.kinometro.ru/analytics
- https://www.proficinema.com

## 規則
- 只處理 seen.json 的 `since` 日期（含）之後發布的文章。
- `seen.json` 記錄已翻譯文章網址；已在裡面的不再翻譯。
- 全文翻譯為繁體中文（台灣用語），禁用簡體字與中國用語（例：視頻→影片、質量→品質、網絡→網路、信息→資訊、票房仍用票房、發行商、院線等台灣慣用詞）。
- 電影片名格式：英文片名（俄文原名），例：The Master and Margarita（Мастер и Маргарита）。沒有官方英文片名時用直譯英文。
- 人名只寫英文拼寫（例：Nikita Mikhalkov），不譯成中文。
- 每篇附原文連結與發布日期。

## 寄送
- 收件人：joke0719@gmail.com
- 標題：【YYYY-MM-DD】俄羅斯電影新聞（台北時間當日日期）
- 沒有新文章時仍寄一封簡短信說明「今日無新文章」。
- 將當日譯文存到 `translations/YYYY-MM-DD.md`，更新 `seen.json`，commit 並 push 到 `claude/epic-newton-m6ker7`。
