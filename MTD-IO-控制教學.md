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

<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=PowerPoint.Slide>
<meta name=Generator content="Microsoft PowerPoint 15">
<style>
<!--tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
td
	{padding-top:1.0px;
	padding-right:1.0px;
	padding-left:1.0px;
	mso-ignore:padding;
	color:windowtext;
	font-size:18.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;}
.oa1
	{border-top:1.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:3.0pt solid white;
	border-left:1.0pt solid white;
	background:#99CCFF;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:0pt;}
.oa2
	{border-top:3.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:1.0pt solid white;
	border-left:1.0pt solid white;
	background:#DEECFF;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;}
-->
</style>
</head>

<body>
<!--StartFragment-->


IO點位命名 | IO卡編號(CardIndex) | IO屬性   (IO) | IO卡位址(Port) | IO卡位址(Bit) | UI介面定義(LinkType)
-- | -- | -- | -- | -- | --
Safety_EmergencyStop | 0 | I | 1 | 0 | inputLB_



<!--EndFragment-->
</body>

</html>

功能:即停按鈕 控制點位 =>”0”號卡 的 “輸入(I)” 在第”1” PORT 第 “0”個 BIT LINK_TYPE =>inputLB_ 確認外部狀況,例如 <在席SENSOR> <光電感應器>  或是其他感應SENSOR