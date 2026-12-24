# Codyapp

Cody（美國短毛貓）的照護與看診紀錄。

單一 `index.html`、vanilla JavaScript、無後端，部署於 GitHub Pages。

## 功能（v2）

- **首頁（便當格）**：照護看板（每項距上次幾天、週期進度條，超過週期變紅）、Cody 照片、最新體重與變化、最近一次症狀、最近一次檢查
- **新增（右下角＋）**：症狀、照護、體重、就診
- **症狀**：嘔吐（含內容物）、軟便、拉肚子、拒食、排尿異常、皮膚搔癢、其他（自己寫）；可記「可能相關的食物」與最多 3 張照片
- **照護**：一次勾多項一起存；週期在設定裡調整
- **紀錄頁**：依月份、日期分組；全部／異常／照護／就診／體重；點任何一筆就能編輯或刪除
- **看診頁（給獸醫師看）**：
  - 症狀時間軸：同類症狀在同一列，就診日畫成直線，重複出現一眼看得出來
  - 全部症狀紀錄（含照片、相關食物）
  - 每次檢查一張卡：關聯的症狀、超出參考範圍的數值、診斷、報告下載（多份 PDF 自動打包 ZIP）、影像與檔案、全部下載
  - 檢驗數值表（單位、參考區間、超出範圍標紅）
  - 體重曲線、基本資料；可列印或存成 PDF
- **相簿**：共用 Drive 資料夾 `photos/` 的照片牆
- **外觀**：毛玻璃導覽列、線條圖示、支援深色模式
- **雙人同步**：localStorage 離線可用 + Google Drive 共用資料夾同步（依 id 合併、較新的勝出），另有 JSON 匯出／匯入備援

舊版的「罐頭／零食紀錄」與「每日檢查」已從畫面移除，資料仍保留在 `cody-data.json`，紀錄頁與看診頁也看得到舊的罐頭紀錄。

## 新檢查資料自動收進 App

同步時會讀取共用資料夾 `medical/` 底下所有 `*.cody.json` 檔，依 id 合併進來（重複讀不會重複新增；App 裡編輯過的版本不會被蓋掉）。檔案格式與 `cody-data.json` 相同，可以只放部分欄位，例如：

```json
{
  "medical": [{
    "id": "med-20270105-clinic",
    "date": "2027-01-05", "time": "15:00", "title": "回診",
    "reason": "…", "clinic": "○○動物醫院", "diagnosis": "…",
    "labValues": { "BUN": 24 }, "labUnits": { "BUN": "mg/dL" }, "labRefs": { "BUN": [16, 36, "16–36"] },
    "linkedSymptoms": [], "attachments": [],
    "recordedBy": "Jerry", "updatedAt": "2027-01-05T08:00:00.000Z"
  }],
  "weights": [{ "id": "wt-20270105", "date": "2027-01-05", "kg": 4.8, "recordedBy": "○○動物醫院", "updatedAt": "2027-01-05T08:00:00.000Z" }]
}
```

`attachments` 格式：`{ group, kind: image|video|pdf|doc|dicom|folder, label, fileId?, thumbId?, url?, filename? }`。

## 雲端資料夾

- `cody-data.json`：所有紀錄
- `photos/`：相簿
- `symptoms/`：症狀照片原圖（檔名 `symptom-照片id.jpg`）
- `medical/`：檢查報告與影像，一次檢查一個日期資料夾

這個 repo 是公開的：**病歷、醫院、檢查結果都只放 Drive，不要寫進程式碼或 README**。「設定 → 整理雲端資料夾與隱私」會把症狀照片歸位，並關掉公開連結。

## Google Drive 同步設定

1. Google Cloud Console 建立專案並啟用 Drive API
2. 建立 OAuth 用戶端 ID（網頁應用程式），授權來源加入 GitHub Pages 網址
3. OAuth 同意畫面加入 Jerry 與 Phoebe 為測試使用者
4. Jerry 在 Drive 建共用資料夾分享給 Phoebe（編輯權限）
5. 兩人各自在 App「設定」按「登入並同步」（Client ID 與資料夾已內建，必要時在「進階」修改）

資料存於共用資料夾中的 `cody-data.json`；本機快取 key 為 `codyapp-data`。
