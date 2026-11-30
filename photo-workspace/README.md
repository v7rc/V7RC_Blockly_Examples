# iOS 暫存照片與 Canvas 圖片組

2026-11-30 更新。這兩份可直接匯入的 Blockly XML 涵蓋九個照片工作區積木，對應積木型錄 1.4.0 與 Blockly 11.2.2。官網與支援這次更新的 iOS 內嵌編輯器會在標題後顯示 `v1.4.0`。Android 的 `v1.3.1` 是另一條平台版本，照片工作區的原生執行需要支援照片橋接的 V7RC iOS App。

| XML 範例 | 執行內容 |
| --- | --- |
| [拍照、裁切與圖文提問](photo-workspace-camera.xml) | 開啟相機後等待 1500 ms，拍照到暫存。從左上裁出 128 × 128 像素，將裁切結果顯示在 Canvas 0，並交給本機圖文模型回答。 |
| [選圖、分組與儲存相簿](photo-workspace-file.xml) | 從 iOS 檔案選擇器載入圖片，在 Canvas 1 顯示預設組，並用同一個變數 ID 疊加兩張圖片。執行時會將一張原圖存入相簿，稍後只清除變數指定的圖片組。 |

在官網匯入 XML 後，可檢查、編輯和匯出積木。要執行拍照範例，請在相容 iOS App 允許相機權限並先設定支援圖片的本機模型。相機啟動速度依裝置而異，可調整等待時間。選圖範例需要選取本機圖片，存檔時可能需要照片新增權限。 [官網編輯器](https://blocky.v7rc.io/)

- 拍照、選圖和裁切會在 `DO` 完成區檢查 `OK`。原圖和裁切結果都是 Base64 JPEG 字串，可連到 LLM 圖文提問的 `IMAGE`。
- 裁切使用原圖左上角像素座標，顯示則使用 Canvas 座標。
- `LAYER` 選擇 Canvas 0 或 1，`IMAGE_LAYER` 是可接字串或變數的輸入，留空使用 `default`。移除會清除該 Canvas 中同組的所有圖片，保留其他組、文字和線條。

兩份 XML 已通過官網匯入、匯出、重新匯入，以及 JavaScript 產碼和 iOS 橋接的模擬測試。實機的相機、檔案選擇器、相簿和圖文模型結果需在目標 App 驗證。 [官網開發者說明](https://blocky.v7rc.io/docs/#photo-workspace) · [積木型錄](https://blocky.v7rc.io/docs/block-catalog.json)
