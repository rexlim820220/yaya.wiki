```
# TY_AXM25_DOE

TY_AXM25_DOE 是一套基於 .NET 的模組化工業自動化控制與電腦視覺平台，專為機台控制、視覺檢測、機器人整合與製程優化（DOE）設計。

---

## 📁 專案結構總覽

TY_AXM25_DOE/
├── AutoProcess/StateMachine # 自動化製程流程與狀態機控制
├── MachineConfig/ # 機台參數與配置檔案
├── Resources/Language/ # 語系與本地化支援
├── IO/ # I/O 設定與資料
├── bin/, obj/ # 編譯產物（已在 .gitignore 中排除）
├── SharedLibraries/ # 公用函式庫（見下方詳細說明）

yaml
Copy code

---

## 🧱 共用模組說明（SharedLibraries）

| 模組名稱 | 說明 |
|----------|------|
| `mtd-share-lib-iocontrol` | 控制 I/O 卡與感測器訊號 |
| `mtd-share-lib-motorcontrol` | 馬達控制與驅動邏輯 |
| `mtd-share-lib-mtdalignment` | 影像定位、校正處理 |
| `mtd-share-lib-mtdcv` | 電腦視覺處理，包括條碼、OCR、瑕疵、幾何比對等 |
| `mtd-share-lib-mtdcomponent` | 包含氣缸、壓力感測器、條碼掃描器等元件整合 |
| `mtd-share-lib-mtdframework` | 錯誤處理、狀態控制、硬體抽象層等框架邏輯 |
| `mtd-share-lib-mtdstatemachine` | 自動化狀態機邏輯與流程控制 |
| `mtd-share-lib-mtdlibrary` | 基本 UI 元件、授權驗證、數據分析等 |
| `mtd-share-lib-robotuilibrary` | 機器人 UI 與 FTP 控制 |
| `RobotMath` | 各類幾何/運動控制相關運算功能 |

---

## 📦 相依套件

- [MathNet.Numerics](https://numerics.mathdotnet.com/) 4.1.0 - 用於數值分析與數學運算

---

## 🛠️ 開發與執行環境

- **作業系統**：Windows 10/11
- **開發環境**：Visual Studio 2019 / 2022
- **.NET Framework**：支援 `net40` 和 `netstandard2.0`

---

## 🚀 功能特色

- 多軸馬達與 I/O 控制整合
- 視覺辨識與缺陷檢測（支援 OCR、QR、Pattern Match）
- 自動化流程控制（狀態機架構）
- 機器人控制與 UI 視覺化
- 自動對位校正與精度調整
- 支援本地語系化與操作紀錄

---

## 📁 日誌與數據目錄（建議不納入版本控）

- `RawData/`：原始測試數據
- `Log/`：測試紀錄與錯誤日誌
- `TestResult/`：DOE 結果與統計分析

---

## ⚙️ 建置方式

1. Clone 專案
2. 使用 Visual Studio 開啟 `TY_AXM25_DOE.sln`
3. 確認已安裝相依套件（如 MathNet）
4. 編譯並執行

---

## 📄 授權

內部專案，非公開授權。如需使用請聯繫原開發單位。
```