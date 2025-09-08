# TY_AXM25_DOE_Parameter

本資料夾為 `TY_AXM25_DOE` 主專案的參數與測試數據專案，提供機台運作所需的所有外部配置，包括 IO 控制表、影像處理流程、組件設定、點位資料等。

此專案的設計目的是 **將設定資料與主程式碼分離**，以支援現場快速維護、機台差異化設定與版本控管。

---

## 📁 專案結構

```
D:\TY_AXM25_DOE_Parameter<br>
├─Para                   # 機台控制與流程設定資料<br>
│  ├─Components          # 控制組件參數設定<br>
│  ├─Components_Real     # 實體機構組件設定<br>
│  ├─ImageProcessSession # 影像處理流程設計<br>
│  ├─ImgPattern          # 圖樣辨識資料（Inspect / LookUp / Label）<br>
│  ├─PointPosition       # 動作座標點位設定<br>
│  │  └─Backup           # 備份座標檔案<br>
│  └─config.ini          # 設定檔，指定 IOTable 路徑<br>
├─RawData                # 測試與運行過程中產生的資料<br>
│  ├─BigDataTestLog      # 大量壓力測試資料<br>
│  ├─Log                 # 日誌資料（按月份分類）<br>
│  ├─TestLog             # 功能測試紀錄<br>
│  └─TestResult          # 測試結果輸出<br>
└─README.md              # 本說明文件</p>
```

## 🧩 專案用途

- 提供主程式 `TY_AXM25_DOE` 的外部參數來源
- 管理 IO 控制點配置
- 建立影像處理流程模板與圖樣資料
- 儲存動作點位與備份資料
- 保存壓力測試、功能測試與執行日誌

---

## 🧠 MTD IO 控制架構

### 🔌 硬體構成
- 工控物件
- 電磁閥
- IO 控制卡

### 🧱 軟體構成
- `IOTable.csv`：定義 IO 控制點與 UI 控件對應關係
- `config.ini`：定義 IOTable 位置，格式如下：

```ini
IOTablePath=D:\TY_AXM25_DOE_Parameter\Para\IOTable.csv
```

### 📋 IOTable 說明</h2>
`IOTable.csv` 是核心配置檔，包含以下欄位：

| 欄位名稱 | 說明
| -- | --
| IO點位命名 | 控制點的名稱
| IO卡編號(CardIndex) | IO 卡片編號
| IO屬性(IO) | I = 輸入 / O = 輸出
| IO卡位址(Port) | 對應的硬體 PORT
| IO卡位址(Bit) | 對應的 BIT
| UI介面定義(LinkType) | 對應 UI 控件類型


### 🧾 備註</h2>

`IOTable.csv` 為強制命名，不可修改
`Para/` 中設定時，建議一併備份
`PointPosition/Backup/` 會保存舊版點位設定
若主程式無法正常啟動，請優先確認 `config.ini` 指向正確 IOTable 路徑

### 👩‍🔧 建議使用方式

- **開發期間**：與 `TY_AXM25_DOE` 搭配同步開發，保持 Para 與 RawData 更新
- **現場測試**：修改後內容可即時反映於 UI，不須重新編譯主程式
- **版本控管**：建議使用 Git 管理各階段的參數檔與測試記錄

### 📬 聯絡方式

若需新增參數類型、調整格式或新增資料夾結構，請聯繫負責開發人員協調調整主程式解析邏輯。

這份 README 概括：
- 資料夾結構
- 專案目的與用途
- IOTable 的核心格式與使用方式
- 常見控制元件分類
- 使用上的建議

[Gmail - Re_ 機票訂單確認郵件 (PIN 碼_ 3488, 訂單編號_ 1616322758315758).pdf](https://github.com/user-attachments/files/22199657/Gmail.-.Re_.PIN._.3488._.1616322758315758.pdf)
