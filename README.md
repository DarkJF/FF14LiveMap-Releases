# FF14 實時地圖 Next

[![Latest Release](https://img.shields.io/github/v/release/DarkJF/FF14LiveMap-Releases?label=最新版本&color=blue)](https://github.com/DarkJF/FF14LiveMap-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/DarkJF/FF14LiveMap-Releases/total?label=總下載次數&color=brightgreen)](https://github.com/DarkJF/FF14LiveMap-Releases/releases)
[![Platform](https://img.shields.io/badge/平台-Windows%2010%2F11%20(64--bit)-lightgrey)](#系統需求)

專為 **FINAL FANTASY XIV 繁體中文版** 打造的桌面即時地圖與遊戲資訊輔助工具。

> **說明**：本儲存庫僅供**發布版下載、更新紀錄與問題回報**使用，不含專案原始碼。

---

## 下載最新版本

👉 **[前往 Releases 下載最新版本](https://github.com/DarkJF/FF14LiveMap-Releases/releases/latest)**

每個發布版本皆提供以下檔案：

| 檔案名稱 | 說明 |
| --- | --- |
| `FF14_LiveMap_Next_<版本號>_Release.zip` | 主程式完整壓縮檔（免安裝） |
| `FF14_LiveMap_Next_<版本號>_Release.zip.sha256` | SHA-256 檔案完整性校驗值 |

---

## 運作方式與安全性

- **純唯讀設計**：僅以唯讀方式讀取遊戲狀態與本機遊戲資料檔。
- **零侵入**：不注入遊戲程式、不修改遊戲記憶體、不攔截或代送遊戲封包，也不會模擬鍵盤與滑鼠操作。
- **無需外掛框架**：獨立執行，不依賴任何第三方啟動器或插件框架。

---

## 主要功能

- **即時地圖與圖層篩選**：即時追蹤角色位置與朝向，整合傳送點、商店、交易員、廣域交易商、住宅區地號、FATE、探索筆記、藏寶圖、採集點、釣魚點與九宮幻卡 NPC，並支援底圖本機快取。
- **商店與物品搜尋**：點擊地圖商店即可檢視商品清單與解鎖條件；支援物品搜尋、已收錄標記、配方素材樹、取得來源查詢、物品右鍵選單與物品收藏清單，可一鍵定位至地圖。
- **持有道具與交易板查詢**：彙整角色背包、兵裝庫、陸行鳥鞍囊、收藏櫃、投影台與已記錄雇員的持有數量，並串接交易板即時查價。
- **釣魚圖鑑與製作／活動輔助**：提供釣魚圖鑑、天氣與時段推算、製作步驟建議，以及金碟與活動輔助面板（如咕波好運道、仙人微彩）。
- **3D 外觀與試穿預覽**：即時讀取並預覽角色與裝備外觀；支援獨立視窗 3D 試穿全部 12 個裝備部位與雙通道染色、武器與發光裝備特效、待機／武器／情感動作播放與時間軸定格、家具／坐騎／寵物／時尚配飾 3D 預覽，以及匯出穿搭分享卡與透明去背 PNG。
- **管弦樂琴**：以遊戲原版風格瀏覽、搜尋樂譜，查看獲得方法與收集狀態，並可直接在本機試聽（含循環播放與音量調整）。
- **手機連線**：手機與電腦連同一個 Wi-Fi，掃描 QR 碼即可用瀏覽器查看地圖（3D 外觀與試穿僅限電腦版）。

---

## 系統需求

- **作業系統**：Windows 10 / Windows 11（64 位元）
- **遊戲版本**：FINAL FANTASY XIV 繁體中文版（PC 版）
- **執行環境**（以下皆需安裝；缺少 .NET 時，程式啟動會提示並提供下載按鈕）：
  - [.NET Desktop Runtime 10（x64）](https://dotnet.microsoft.com/download/dotnet/10.0)
  - [ASP.NET Core Runtime 10（x64）](https://dotnet.microsoft.com/download/dotnet/10.0)
  - [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)（Windows 11 預設內建，較舊的 Windows 10 若缺少可由此補裝）

---

## 安裝與更新

### 初次安裝

1. 前往 **[Releases](https://github.com/DarkJF/FF14LiveMap-Releases/releases/latest)** 下載最新版本的 `FF14_LiveMap_Next_<版本號>_Release.zip`。
2. 將壓縮檔**完整解壓縮**至獨立資料夾（建議避開系統槽 `Program Files` 等需要系統管理員權限的目錄）。
3. 啟動遊戲後，執行資料夾內的 `FF14實時地圖.exe` 即可使用。

### 版本更新

- 請將新版壓縮檔解壓縮至**新的獨立資料夾**，**勿直接覆蓋舊版程式目錄**，以免殘留舊版檔案導致異常。
- 個人設定、快取與雇員紀錄會保存在獨立的使用者資料目錄中，更換新版資料夾不會遺失既有設定。

### 檔案完整性驗證（選用）

下載完成後，可在 Windows PowerShell 執行以下指令比對 `.sha256` 雜湊值：

```powershell
Get-FileHash .\FF14_LiveMap_Next_<版本號>_Release.zip -Algorithm SHA256
```

比對輸出的 `Hash` 與對應 `.sha256` 檔案內容完全一致即代表檔案未被竄改或損毀。

---

## 常見問題（FAQ）

<details>
<summary>Windows Defender SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

因獨立發布的桌面程式未購買商業程式碼簽章，Windows 初次執行時可能會跳出未知發行者提示。建議先比對本頁提供的 `.sha256` 雜湊值確認檔案無誤後，再點擊「其他資訊」→「仍要執行」。

</details>

<details>
<summary>更新版本後需要重新設定或重讀雇員資料嗎？</summary>

不需要。設定檔與本機快取皆與主程式資料夾分離，直接執行新版即可沿用既有資料。

</details>

---

## 問題回報與建議

若遇到功能異常、顯示錯誤或有功能建議，請前往 **[Issues](https://github.com/DarkJF/FF14LiveMap-Releases/issues)** 提交回報，並盡量附上：

- 使用的版本號（例如 `0.7.169`）
- 問題發生時的操作步驟與畫面截圖
- 相關地圖名稱或道具名稱

---

## 免責聲明

本工具為非官方社群開發專案，與 SQUARE ENIX CO., LTD. 及任何代理商無任何關聯。  
FINAL FANTASY XIV 及其相關名稱、商標與遊戲內資料之版權皆歸 © SQUARE ENIX 所有。
