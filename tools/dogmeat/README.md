# 《異塵餘生 1》狗肉設定切換工具

這是 Windows x64 的自製工具。它會尋找 Steam App 38400 的本機繁中安裝，核對 Community Edition 引擎，再切換 `[system]` 區段的 `dogmeat_super`。兩種執行檔使用同一份 C# 原始碼。

相容清單由原始碼內兩個 SHA-256 定義，分別對應本機繁中舊版與術語校訂版的引擎。需要先有相符的 `Fallout_ZH_Hant/fallout-ce.exe` 與遊戲資料，其他 Community Edition 組建可能因雜湊不同而被拒絕。

## 建置

在有 .NET Framework x64 C# 編譯器的 Windows PowerShell 中，切換至這個資料夾後執行以下命令。兩個 EXE 會寫入 `out`。

```powershell
$compiler = Join-Path $env:WINDIR 'Microsoft.NET\Framework64\v4.0.30319\csc.exe'
if (-not (Test-Path -LiteralPath $compiler -PathType Leaf)) { throw "找不到 .NET Framework x64 C# 編譯器。" }
New-Item -ItemType Directory -Path '.\out' -Force | Out-Null
& $compiler /nologo /codepage:65001 /target:winexe /platform:x64 /optimize+ /reference:System.Windows.Forms.dll /define:ENABLE_SUPER_DOGMEAT '/out:.\out\啟用超狗.exe' '.\DogmeatToggle.cs'
if ($LASTEXITCODE -ne 0) { throw '啟用工具編譯失敗。' }
& $compiler /nologo /codepage:65001 /target:winexe /platform:x64 /optimize+ /reference:System.Windows.Forms.dll '/out:.\out\恢復原版狗肉.exe' '.\DogmeatToggle.cs'
if ($LASTEXITCODE -ne 0) { throw '恢復工具編譯失敗。' }
```

## 切換

1. 存檔並關閉遊戲。
2. 雙擊 `啟用超狗.exe` 或 `恢復原版狗肉.exe`。
3. 回到 Steam 啟動遊戲。已入隊且存活的狗肉會依支援組建的設定生效。

可用 `--check --quiet` 進行唯讀相容性檢查。工具預設自動找 Steam 安裝，亦支援 `--game-dir` 指定遊戲根目錄。退出碼 `0` 表示路徑、引擎與設定可辨識，`1` 表示檢查未通過。

```powershell
$result = Start-Process -FilePath '.\out\啟用超狗.exe' -ArgumentList '--check','--quiet' -Wait -PassThru
$result.ExitCode
```

隔離驗證涵蓋啟用、恢復、重跑、舊引擎相容性與拒絕未知引擎。實際遊戲中的能力表現應以相符引擎和存檔為準。
