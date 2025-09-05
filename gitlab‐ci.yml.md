```
"Add CI/CD pipeline for TY_AXM25 project with build and test stages using .NET SDK 8.0"
```


```
stages:
  - build
  - test

variables:
  DOTNET_CLI_TELEMETRY_OPTOUT: "1"

build_project:
  stage: build
  tags:
    - axm25
  script:
    - dotnet restore TY_AXM25_DOE/TY_AXM25_DOE.csproj
    - dotnet build TY_AXM25_DOE/TY_AXM25_DOE.csproj --configuration Release

unit_tests:
  stage: test
  tags:
    - axm25
  script:
    - dotnet test TY_AXM25_DOE/TY_AXM25_DOE.csproj --logger "trx;LogFileName=test-results.trx"
  artifacts:
    when: always
    paths:
      - TY_AXM25_DOE/TestResults/
      - TY_AXM25_DOE/TestResults/test-results.trx
```