```
[0KRunning with gitlab-runner 18.3.0 (9ba718cd)[0;m
[0K  on Local Windows Runner for TY_AXM25 yLL2UVSNo, system ID: s_633e72b84e1f[0;m
section_start:1757067114:prepare_executor
[0K[0K[36;1mPreparing the "shell" executor[0;m[0;m
[0KUsing Shell (powershell) executor...[0;m
section_end:1757067114:prepare_executor
[0Ksection_start:1757067114:prepare_script
[0K[0K[36;1mPreparing environment[0;m[0;m
Running on P224000279-NB...
section_end:1757067117:prepare_script
[0Ksection_start:1757067117:get_sources
[0K[0K[36;1mGetting source from Git repository[0;m[0;m
[32;1mGitaly correlation ID: 01K4CNYFF4MWBYD2G35EMCNGKF[0;m
[32;1mFetching changes with git depth set to 20...[0;m
Initialized empty Git repository in C:/GitLab-Runner/builds/yLL2UVSNo/0/Pisces_Zhang/ty_axm25_doe/.git/
[32;1mCreated fresh repository.[0;m
[32;1mChecking out b23f5b3a as detached HEAD (ref is master)...[0;m
git-lfs/3.7.0 (GitHub; windows amd64; go 1.24.4; git 92dddf56)

[32;1mSkipping Git submodules setup[0;m
section_end:1757067124:get_sources
[0Ksection_start:1757067124:step_script
[0K[0K[36;1mExecuting "step_script" stage of the job script[0;m[0;m
���� �u��:293 �r��:14
+ export PATH="$PATH:$HOME/.dotnet/tools"
+              ~~~~~~
�ܼưѦҵL�ġC':' �᭱�S�����ۦ��Ī��ܼƦW�٦r���C�ЦҼ{�ϥ� ${} �A���W�١C
���� �u��:1 �r��:3
+ & {
+   ~
���z���϶��������w�q���ʤ� '}'�C
    + CategoryInfo          : ParserError: (:) [], ParentContainsErrorRecordException
    + FullyQualifiedErrorId : InvalidVariableReferenceWithDrive
 
[32;1m$ dotnet --info[0;m
.NET SDK:
 Version:           8.0.413
 Commit:            a31823e79b
 Workload version:  8.0.400-manifests.6322a93a
 MSBuild version:   17.11.38+901dc04e4

執行階段環境:
 OS Name:     Windows
 OS Version:  10.0.22631
 OS Platform: Windows
 RID:         win-x64
 Base Path:   C:\Program Files\dotnet\sdk\8.0.413\

安裝的 .NET 工作負載:
設為在安裝新資訊清單時使用 loose manifests。
沒有已安裝的工作負載可顯示。

Host:
  Version:      8.0.19
  Architecture: x64
  Commit:       fce8ed90dc

.NET SDKs installed:
  8.0.413 [C:\Program Files\dotnet\sdk]

.NET runtimes installed:
  Microsoft.AspNetCore.App 8.0.19 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
  Microsoft.NETCore.App 8.0.19 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
  Microsoft.WindowsDesktop.App 8.0.19 [C:\Program Files\dotnet\shared\Microsoft.WindowsDesktop.App]

Other architectures found:
  None

Environment variables:
  Not set

global.json file:
  Not found

Learn more:
  https://aka.ms/dotnet/info

Download .NET:
  https://aka.ms/dotnet/download
[32;1m$ dotnet restore[0;m

歡迎使用 .NET 8.0!
---------------------
SDK 版本: 8.0.413

遙測
---------
.NET 工具會收集使用資料，協助我們改進您的體驗。資料會由 Microsoft 收集，並分享給社群使用。您可以選擇退出遙測，只要使用您慣用的殼層，將 DOTNET_CLI_TELEMETRY_OPTOUT 環境變數設定為 '1' 或 'true' 即可。

閱讀更多有關 .NET CLI 工具遙測的內容: https://aka.ms/dotnet-cli-telemetry

----------------
安裝 ASP.NET 核心 HTTPS 開發憑證。
若要信任憑證，請執行 'dotnet dev-certs https --trust'
了解 HTTPS: https://aka.ms/dotnet-https

----------------
編寫您的第一個應用程式: https://aka.ms/dotnet-hello-world
了解新功能: https://aka.ms/dotnet-whats-new
探索文件: https://aka.ms/dotnet-docs
在 GitHub 上報告問題和尋找來源: https://github.com/dotnet/core
使用 'dotnet --help' 查看可用的命令或瀏覽: https://aka.ms/dotnet-cli
--------------------------------------------------------------------------------------
MSBUILD : error MSB1003: 指定專案或方案檔。目前工作目錄未包含專案或方案檔。
section_end:1757067129:step_script
[0Ksection_start:1757067129:after_script
[0K[0K[36;1mRunning after_script[0;m[0;m
[32;1mRunning after script...[0;m
[32;1m$ echo "$CI_JOB_NAME is done!"[0;m
unit-tests is done!
section_end:1757067131:after_script
[0Ksection_start:1757067131:cleanup_file_variables
[0K[0K[36;1mCleaning up project directory and file based variables[0;m[0;m
section_end:1757067133:cleanup_file_variables
[0K[31;1mERROR: Job failed: exit status 1
[0;m
```