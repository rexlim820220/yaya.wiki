```
# AstraAOI

**AstraAOI** 是一個模組化的 AOI 外觀檢查系統，設計目標為支援工業相機影像擷取、瑕疵分析、結果判斷與流程整合，並具備良好的可維護性與擴充性。

---

## 專案架構

```plaintext
AstraAOI/
├── SharedLibraries/               # 共用邏輯（狀態機、工具類別）
│   └── StateMachine/
│   └── Utilities/
└── AstraAOI/
    ├── CameraControl/             # 攝影機控制模組（Basler SDK 封裝）
    ├── ImageProcessing/           # 影像前處理模組（OpenCV、濾波、ROI）
    ├── DefectDetection/           # 瑕疵分析模組（模板比對、輪廓分析）
    ├── Classification/            # 結果判斷模組（OK / NG / 疑似）
    ├── UI/                        # 使用者介面（WinForms / WPF）
    ├── Logging/                   # 資料儲存與紀錄（Log、JSON、MQTT）
    ├── AutoProcessIntegration/    # 與 AutoProcess 模組整合（流程節點）
    ├── Resources/                 # 多語系與影像資源
    ├── Tests/                     # 單元測試與模擬測試
    └── AstraAOI.csproj            # 專案設定檔（.NET SDK 8.0）

```