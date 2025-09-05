### MTD IO控制架構(硬體)

硬體架構=>工控物件+電磁閥+IO控制卡=>(涵蓋80%)

- 工控物件
- 電磁閥
- IO控制卡

### MTD IO控制架構(軟體)

- 軟體架構=>IO_TABLE+MTD控件
- MTD控件

### IO TABLE建置

- IO TABLE是一個CSV檔
- 檔案名稱是”IOTable”是不得更改的
- 檔案路徑設定D:\專案名_Para\Para\config.ini
- 檔案預設路徑D:\專案名_Para\Para\IOTable.csv
- 檔案內容填寫必須依照以下順序填寫

### UI介面定義(linkType)關鍵字說明

- inputLB_=>輸入訊號
- outputCB_=>持續輸出直到解除
- outputBTN_=>輸出訊號一次
- pressureSensorLB_=>壓力感應器
- nozzleCTRL_=>吸嘴
- cylinderCTRL_=>氣壓缸

### IO_Table_輸入_範例說明

 | IO點位命名 | IO卡編號(CardIndex) | IO屬性   (IO) | IO卡位址(Port) | IO卡位址(Bit) | UI介面定義(LinkType) | 
 | -- | -- | -- | -- | -- | -- | 
 | Safety_EmergencyStop | 0 | I | 1 | 0 | inputLB_ | 

- 功能:即停按鈕
- 控制點位 =>”0”號卡 的 “輸入(I)” 在第”1” PORT 第 “0”個 BIT
- LINK_TYPE =>inputLB_
- 確認外部狀況,例如 <在席SENSOR> <光電感應器>  或是其他感應SENSOR

### IO_Table_輸出控制_範例說明

| IO點位命名 | IO卡編號(CardIndex) | IO屬性   (IO) | IO卡位址(Port) | IO卡位址(Bit) | UI介面定義(LinkType) |
| -- | -- | -- | -- | -- | -- |
| Safety_GreenLight | 0 | O | 0 | 0 | outputCB_ |
| Safety_YellowLight | 0 | O | 0 | 1 | outputCB_ |
| Safety_RedLight | 0 | O | 0 | 2 | outputCB_ |
| Safety_Buzzer | 0 | O | 0 | 3 | outputBTN_ |


- 因為機台三燈需要常亮所以使用outputCB_
- 機台蜂鳴器這邊就是只响一聲outputBTN_
- 這兩個輸出型態要確認

### IO_Table_壓力感應器_範例說明

| IO點位命名 | IO卡編號(CardIndex) | IO屬性   (IO) | IO卡位址(Port) | IO卡位址(Bit) | UI介面定義(LinkType) |
| -- | -- | -- | -- | -- | -- |
| Safety_Total_2In_PressureSensor_Arrive | 0 | I | 0 | 2 | pressureSensorLB_ |
| Safety_Total_2In_PressureSensor_Warn | 0 | I | 0 | 3 | pressureSensorLB_ |

- PressureSensor_Arrive=>壓力錶頭已到達設定值以上
- PressureSensor_Warn>壓力錶頭未到達設定值
- 利用Input點位來告知目前狀態
- 不會輸出訊號給壓力錶

### IO_Table_吸嘴_範例說明

| IO點位命名 | IO卡編號(CardIndex) | IO屬性   (IO) | IO卡位址(Port) | IO卡位址(Bit) | UI介面定義(LinkArrivepe) |
| -- | -- | -- | -- | -- | -- |
| MotorTable_2In2Out_Nozzle_Arrive | 0 | I | 0 | 3 | nozzleCTRL_ |
| MotorTable_2In2Out_Nozzle_Warn | 0 | I | 0 | 4 | nozzleCTRL_ |
| MotorTable_2In2Out_Nozzle_BreakVacuum | 0 | O | 0 | 5 | nozzleCTRL_ |
| MotorTable_2In2Out_Nozzle_Vacuum | 0 | O | 0 | 6 | nozzleCTRL_ |

- XX_Nozzle_Arrive=>壓力錶頭已到達設定值
- XX_Nozzle_Warn=>壓力錶頭未到達設定值
- 搭配壓力感應器來確認動作是否到位
- 利用Ooutput點位控制吸取或是放下(Vacuum\BreakVacuum)


### IO_Table_氣壓缸_範例說明

| IO點位命名 | IO卡編號(CardIndex) | IO屬性   (IO) | IO卡位址(Port) | IO卡位址(Bit) | UI介面定義(LinkType) |
| -- | -- | -- | -- | -- | -- |
| Scan_2In2Out_Pushing_Cylinder_In | 0 | I | 0 | 0 | cylinderCTRL_ |
| Scan_2In2Out_Pushing_Cylinder_Out | 0 | I | 0 | 1 | cylinderCTRL_ |
| Scan_2In2Out_Pushing_Cylinder_SetIn | 0 | O | 0 | 0 | cylinderCTRL_ |
| Scan_2In2Out_Pushing_Cylinder_SetOut | 0 | O | 0 | 1 | cylinderCTRL_ |

- 氣壓缸在Link_Type只能填 cylinderCTRL_
- 此範例使用雙線圈電池閥控制所以 I/O都用了2個(主要跟著電磁閥型號改變)
- 目前氣壓缸在輸出部分有不強制規定就是必須是XXX_Cylinder_SetIn和_Cylinder_SetOut
- 主要目的是控制氣壓缸伸縮

### C#_控件部屬_輸入(InputLB_)

<img width="1973" height="718" alt="image" src="https://github.com/user-attachments/assets/10971464-7052-48bc-9219-b96ec2d36911" />


```
D:\TY_AXM25_DOE_PARA
├─Para
│  ├─Components
│  ├─Components_Real
│  ├─ImageProcessSession
│  ├─ImgPattern
│  │  ├─Inspect
│  │  ├─Inspect2
│  │  ├─LabelA
│  │  ├─LabelB
│  │  ├─LookUpA
│  │  └─LookUpB
│  └─PointPosition
│      └─Backup
│          └─PointPosition_AXM
└─RawData
    ├─BigDataTestLog
    ├─Log
    │  └─2025-09
    ├─TestLog
    └─TestResult
```
