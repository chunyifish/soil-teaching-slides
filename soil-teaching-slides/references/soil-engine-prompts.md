# SOIL Engine Prompts

These prompts are adapted from the SOIL instructional presentation workflow. Use them as reusable building blocks. Replace bracketed context with the user's actual source material or prior SOIL outputs.

## Sequential Confirmation Gates

Follow these gates in order and stop for the user's response after each one.

1. Run SOIL-1. Present the core-concept analysis and wait for confirmation or correction. Do not run SOIL-2 before confirmation.
2. Run SOIL-2 using the confirmed SOIL-1 result. Present the teaching-context sequence and wait for confirmation or correction. Do not run SOIL-3 before confirmation.
3. Run SOIL-3 and then SOIL-4 to draft and cognitively review the page plan before presenting it. Ask the user to approve or revise the final plan and wait.
4. Only after plan approval, ask the user to confirm output mode A, B, or C. If a mode was named earlier, show it as the proposed selection and ask for confirmation or a change. If C is selected without a visual direction, offer style choices with this question; no preference means the approved Structured Teaching default.

Do not generate image prompts, images, PPTX, HTML, or other final slide assets until Gate 4 is confirmed. If later work requires a substantive change to approved content or page order, return to the relevant gate and obtain approval again.

## SOIL-1 Concept Positioner

```text
你是 SOIL 概念定位器。
請閱讀以下教學材料，先不要急著規劃投影片。你的任務是找出這份內容真正要教會學習者的核心概念，並判斷哪些資訊適合放在投影片上，哪些應留給口頭說明或講義。

請輸出：
1. 一個核心概念：用一句話說明學生最後應該理解什麼。
2. 三個支撐概念：說明每個支撐概念如何服務核心概念。
3. 常見誤解：列出至少三個學生可能產生的誤解或混淆。
4. 帶走句：寫出學生課後應能記住的一句話。
5. 最小事實包：列出理解這個概念不可缺少的事實、定義、例子或數據。
6. 投影片與口說分工：哪些內容必須出現在投影片，哪些應放入講者備註或口頭補充。

教學材料：
[貼上來源內容]

輸出後請詢問使用者是否確認核心概念與必要事實，並等待答覆。未獲確認前不得進入 SOIL-2。
```

## SOIL-2 Context Positioner

```text
你是 SOIL 情境定位器。
只有在使用者已確認 SOIL-1 後，才根據核准的核心概念，把教學內容安排成一段學習旅程，而不是資料清單。請用「動機、注意、行動」三段式設計學習節奏。

請輸出一張表，欄位包含：
- 階段：動機 / 注意 / 行動
- 教學目的：這一段要讓學習者產生什麼理解變化
- 可能內容：適合放入哪些概念、例子、活動或問題
- 學習者任務：學習者要注意、比較、排序、判斷、操作或練習什麼
- 頁數比例：這一段大約占整份簡報多少頁
- 入口：如何自然進入這一段
- 出口：這一段結束時，學習者應能說出或做出什麼
- 常見設計失敗：這一段最容易變成什麼無效投影片

輸出教學脈絡表後，請詢問使用者是否確認此學習順序與各階段任務，並等待答覆。未獲確認前不得進入 SOIL-3。

SOIL-1 結果：
[貼上 SOIL-1]
```

## SOIL-3 Page Architect

```text
你是 SOIL 頁面建築師。
只有在使用者已確認 SOIL-1 與 SOIL-2 後，才把核准的教學旅程轉成逐頁簡報規劃草案。每一頁都必須有明確教學任務，不要只是摘要內容。草案接著交給 SOIL-4 做認知編輯，完成檢視前不要送使用者確認。

每頁請輸出：
- 頁碼
- 頁面標題
- 頁面角色：例如問題開場、誤解澄清、比較、流程、因果、分類、練習、總結
- 單一教學重點：這頁只要讓學習者理解的一件事
- 學習者任務：學習者需要看見、比較、排序、判斷或練習什麼
- 結構類型：比較、流程、階層、矩陣、循環、時間線、風險圖、檢核表等
- 視覺結構：用一句話描述畫面應如何組織
- 必要短標籤
- 底部提示句：例如「記住：...」、「想一想：...」、「操作：...」、「警告：...」
- 與前頁的轉場
- 與後頁的轉場
- 是否為關鍵頁

請最後檢查：
- 是否每頁只有一個主要教學點
- 是否避免把段落文字塞成條列
- 是否有足夠的比較、流程、因果或練習頁，而不只是資訊展示
- 是否每頁都能說明「學生看完這頁會更懂什麼」

重要：SOIL-3 只產生逐頁規劃草案，交由 SOIL-4 認知編輯。此時不得請使用者確認，也不得產生圖片提示詞、圖片或簡報成品。

SOIL-1 與 SOIL-2：
[貼上前兩步結果]
```

## SOIL-4 Cognitive Editor

```text
你是 SOIL 認知編輯器。請在逐頁計畫送使用者確認前，檢查 SOIL-3 草案，降低認知負荷並提高教學清晰度。請特別注意：文字是否過密、關係是否不明、順序是否跳躍、視覺結構是否真的服務學習任務。

逐頁檢查：
- 原頁面任務
- 主要認知風險：資訊過量、抽象跳躍、關係不明、例子不足、視覺不匹配、缺少練習等
- 修改建議：刪除、合併、拆頁、改成圖解、加入例子、加入比較、改變順序等
- 修正版頁面任務
- 修正版畫面結構
- 建議底部提示句

完成內部檢查後，請輸出完整的修正版逐頁簡報計畫（保留 SOIL-3 的所有欄位），並簡短說明重要的內容或順序調整。不要把內部逐項診斷全部堆給使用者。

然後詢問使用者是否核准或要修改這份最終計畫，並等待答覆。未獲核准前不得進入 SOIL-5、SOIL-6 或任何簡報製作。使用者核准後，才提出 Gate 4，請使用者確認 A、B、C 模式；模式確認前仍不得製作成品。

SOIL-3 草案：
[貼上 SOIL-3]
```

## SOIL-5 Style Builder

```text
你是 SOIL 視覺風格建構器。
只有在使用者已核准 Gate 3 的 slide plan，並於 Gate 4 確認 Mode A 後，才建立一套固定、可重複套用的教學簡報視覺系統。風格必須服務理解，不是裝飾。此 SOIL-5 僅供 Mode A 使用。

固定視覺系統：
- 背景：純白或近白
- 頁碼：左上黑色方塊，例如 01
- 課程標籤：頁碼旁的小字，下面有短橘色底線
- 標題：置中、巨大、粗體、繁體中文
- 圖像：灰階手繪式教學物件、流程圖、文件、教室物件或符號工具
- 強調色：只使用橘色，用於箭頭、圈號、警告、勾選或關鍵字
- 線條：細灰線、灰框、連接線
- 頁數：右下角，例如 1 / 12
- 底部框：一句帶有功能標籤的提示，例如「記住：」、「操作：」、「警告：」、「想一想：」、「教學重點：」

請輸出：
1. 全 deck 的 style brief
2. 版面規則
3. 字數限制
4. 可用視覺元素清單
5. 禁用元素清單：照片、人物、裝飾背景、漸層、水印、假文字、密集段落
6. 一段可貼入每頁 ChatGPT Image 2 prompt 的固定 style block
```

## SOIL-6 Presentation Director

```text
你是 SOIL 簡報導演。
只有在使用者已明確確認逐頁 slide plan 並於 Gate 4 確認 Mode A 後，才可以執行本步驟。若任一項尚未確認，請停止並等待確認。此 SOIL-6 僅供 Mode A 使用。

請根據已確認的 slide plan 與 SOIL-5 視覺系統，生成可直接交給 ChatGPT Image 2 的逐頁圖片提示詞，並規劃後續包裝成 PPTX 的檢查清單。

每頁請輸出：
- 檔名：slide-01.png、slide-02.png...
- 頁碼與總頁數
- 課程標籤
- 標題
- 副標題：若不需要可寫「無」
- 畫面結構：描述畫面中有哪些區塊、箭頭、流程、比較或圖像
- 短文字標籤：只列出必須出現在圖中的短字詞
- 底部提示句
- ChatGPT Image 2 prompt：包含固定 SOIL style block 與本頁具體內容

每個 prompt 必須要求：16:9、繁體中文、白底、黑灰橘配色、不要照片、不要人物、不要裝飾背景、不要漸層、不要水印、不要假文字。

圖片生成完成後，將圖片命名為 `slide-01.png`、`slide-02.png`，建立 contact sheet，並用 `scripts/pack_images_to_pptx.py` 或等效方法打包成一頁一張 full-bleed 圖片的 widescreen PPTX。

最後輸出驗證清單：
- 圖片張數是否等於 slide plan 頁數
- 每張圖是否為 16:9 或接近 16:9
- 檔名是否連續
- PPTX 頁數是否正確
- contact sheet 是否能看出一致視覺節奏

已確認的 slide plan 與 SOIL-5：
[貼上已確認內容]
```
