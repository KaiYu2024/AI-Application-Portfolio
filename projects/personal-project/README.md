# 手機攝影助教 — LINE Bot 攝影評價與修圖建議

商務 AI 班個人專題。使用者把手機拍的照片傳到 LINE Bot，系統會分析照片、給攝影評價，並回傳後製調整與智慧裁切建議，讓初學者不用先學修圖軟體，也能知道照片可以怎麼變好。

- 程式碼：[GitHub — KaiYu2024/Photography](https://github.com/KaiYu2024/Photography)

```mermaid
flowchart LR
    A[01 LINE Bot 圖片接收] --> B[02 OpenAI 攝影評價]
    B --> C[03 Azure AI Vision 智慧分析]
    C --> D[04 PIL 圖片後製處理]
    D --> E[05 Smart Crop 智慧裁切]
```

## 功能流程

1. **LINE Bot 圖片接收**：判斷使用者傳來的訊息是否為圖片；不是圖片時，回覆請傳送圖片進行分析。
2. **Azure AI Vision 智慧分析**：儲存圖片並分析內容，取得標籤與主體（Tags）。
3. **OpenAI 攝影評價**：把 AI Vision 分析出的標籤主體放進提示詞，再由 Azure OpenAI 給予攝影評價，降低模型看錯主體的認知偏差。
4. **Pillow 圖片後製處理**：使用 Pillow 的 ImageEnhance 調整圖片。
5. **Smart Crop 智慧裁切**：產生智慧裁切建議並畫上紅框標示裁切範圍。
6. **回傳結果**：處理後的圖片上傳至 Azure Blob Storage，再由 LINE Bot 回覆訊息給使用者。

```mermaid
flowchart TD
    START([START]) --> RECV[LINE Bot 接收使用者訊息]
    RECV --> ISIMG{判斷訊息類別是否為圖片？}
    ISIMG -- 否 --> ASK[回覆：請傳送圖片進行分析]
    ISIMG -- 是 --> ANALYZE[儲存圖片並分析圖片<br/>azure.ai.vision.imageanalysis]
    ANALYZE --> EVAL[Azure OpenAI 給予評價<br/>提示詞加入 AI Vision 標籤主體，避免認知偏差]
    ANALYZE --> CROP[Smart Crop 智慧裁切並畫上紅框]
    ANALYZE --> ENHANCE[Pillow ImageEnhance 調整圖片]
    CROP --> UPLOAD[上傳圖片至 Azure Blob Storage]
    ENHANCE --> UPLOAD
    EVAL --> REPLY[LINE Bot 回覆訊息]
    UPLOAD --> REPLY
    REPLY --> END([END])
```

## 使用技術

- **後端**：Python、Flask
- **對話介面**：LINE Bot
- **AI 服務**：Azure OpenAI、Azure AI Vision（`azure.ai.vision.imageanalysis`）
- **圖片處理**：Pillow（PIL）、ImageEnhance、Smart Crop
- **雲端部署**：Azure App Service、Azure Blob Storage
- **版本控制與 CI/CD**：Git、GitHub、GitHub Actions

## 部署方式

在 VS Code 完成 `git commit` 與 `git push` 後，GitHub Actions 執行 CI/CD，將 Web App 部署到 Azure App Service；處理後的圖片存放在 Azure Blob Storage。

```mermaid
flowchart LR
    VS[VS Code<br/>git commit / git push] --> GH[GitHub]
    GH --> GHA[GitHub Actions<br/>CI/CD]
    GHA --> APP[Azure App Service<br/>Web App]
    APP --> BLOB[Azure Blob Storage<br/>Save Image]
```

## 設計重點

- 先用 Azure AI Vision 辨識圖片主體與標籤，再把結果餵給 OpenAI 評價，避免 AI 只憑猜測評論照片。
- 不只給文字建議，還實際產出後製調整圖與智慧裁切範圍，讓使用者看得到差別。
- 從 LINE 接收、AI 分析、圖片處理到雲端部署與 CI/CD，串成一條完整可用的服務流程。
