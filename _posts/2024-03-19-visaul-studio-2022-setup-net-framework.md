---
layout: post
title: Visaul Studio 2022 安裝 .Net Framework 4.5 以下的版本
date: 2024-03-19 22:09 +0800
---

## 前言

<p>示範在 Visual Studio 2022 安裝 .Net Framework 4.5 以下版本 的環境</p>
![Desktop View](/assets/img/2024-03-19-visaul-studio-2022-setup-net-framework/1.png){: width="800" height="600" }
<p>2.進入以下網址點選 Download package </p>
<p>https://www.nuget.org/packages/microsoft.netframework.referenceassemblies.net40</p>
![Desktop View](/assets/img/2024-03-19-visaul-studio-2022-setup-net-framework/2.png){: width="800" height="600" }
<p>3.副檔名改成zip</p>
<p>4.開啟zip找到.net framework版本的資料夾</p>
![Desktop View](/assets/img/2024-03-19-visaul-studio-2022-setup-net-framework/3.png){: width="800" height="600" }
將其資料夾貼到以下本機路徑
![Desktop View](/assets/img/2024-03-19-visaul-studio-2022-setup-net-framework/4.png){: width="800" height="600" }

```text
C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework
```

<p>快速下載連結</p>
[https://drive.google.com/drive/folders/100EAto8JX8wEnV-vQyA_HxfDDc8znTw-?usp=sharing](https://drive.google.com/drive/folders/100EAto8JX8wEnV-vQyA_HxfDDc8znTw-?usp=sharing)

---

## VS Code 插件管理

### C# / Java / PHP 建議插件

同時把 VS Code 當作 C#、Java、PHP 的 IDE，需要安裝以下插件：

| 語言 | 插件 ID | 說明 |
|---|---|---|
| C# | `ms-dotnettools.csdevkit` | C# Dev Kit |
| C# | `ms-dotnettools.csharp` | C# 語言支援 |
| C# | `ms-dotnettools.vscode-dotnet-runtime` | .NET 安裝工具 |
| Java | `vscjava.vscode-java-pack` | Extension Pack for Java |
| Java | `redhat.java` | Java 語言支援 |
| Java | `vscjava.vscode-java-debug` | Java 除錯 |
| Java | `vscjava.vscode-java-test` | Java 測試 |
| Java | `vscjava.vscode-java-dependency` | Java 專案相依管理 |
| Java | `vscjava.vscode-maven` | Maven |
| Java | `vscjava.vscode-gradle` | Gradle |
| PHP | `bmewburn.vscode-intelephense-client` | PHP Intelephense（自動完成、跳轉） |
| PHP | `xdebug.php-debug` | PHP Debug（中斷點除錯） |

可直接複製以下清單到 `extensions.txt` 使用：

```text
bmewburn.vscode-intelephense-client
ms-dotnettools.csdevkit
ms-dotnettools.csharp
ms-dotnettools.vscode-dotnet-runtime
redhat.java
vscjava.vscode-gradle
vscjava.vscode-java-debug
vscjava.vscode-java-dependency
vscjava.vscode-java-pack
vscjava.vscode-java-test
vscjava.vscode-maven
xdebug.php-debug
```

> 插件只負責編輯與除錯功能，**執行環境要另外安裝**：C# 需要 .NET SDK、Java 需要 JDK、PHP 需要 PHP 本身。

### 匯出與匯入插件清單

在 A 電腦裝好插件後，想在 B 電腦快速安裝相同的插件：

#### 匯出（A 電腦）

```powershell
code --list-extensions > extensions.txt
```

檔案會存在**執行指令時所在的資料夾**，例如從 `C:\Users\User` 執行，就會在 `C:\Users\User` 底下找到。

#### 匯入（B 電腦）

先切到 `extensions.txt` 所在的資料夾，再執行：

```powershell
Get-Content extensions.txt | ForEach-Object { code --install-extension $_ }
```

---

## C#

### 建立 Hello World Console 專案

```powershell
dotnet new console -n MyConsoleApp --use-program-main
```

執行：

```powershell
dotnet run --project MyConsoleApp
```

### 用 VS Code 建置舊版 .NET Framework 專案

舊式 .NET Framework 專案若在 VS Code 的終端機建置時找不到參考組件，可先依前言的方式取得參考組件，再用 `FrameworkPathOverride` 指定路徑：

```powershell
dotnet build Aehnlich\Aehnlich\Aehnlich.csproj -p:FrameworkPathOverride="C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5.2"
```

---

## PHP

### 在 VS Code 使用中斷點除錯

適用環境：Windows、XAMPP 內建的 PHP 8.3（x64、Thread Safe）、VS Code。

#### 各角色說明

| 角色 | 位置 | 作用 |
|---|---|---|
| **PHP** | `C:\xampp\php\php.exe` | 執行 PHP 程式 |
| **Xdebug** | PHP 的擴充（一個 dll 檔） | 讓 PHP 能暫停並回報狀態 |
| **PHP Debug 插件** | VS Code 內 | 接收 Xdebug 的連線，顯示中斷點、變數、單步執行 |
| **PHP Intelephense 插件** | VS Code 內 | 自動完成、跳轉、錯誤提示（與除錯無關，建議安裝） |

> **PHP Debug 插件不等於 Xdebug。** 兩個都要有，缺少任何一個都無法停在中斷點。

**XAMPP 不需要啟動。** CLI 除錯只用到 `php.exe`，不需要 Apache 或 MySQL。

### 一次性設定（只做一次）

#### 1. 確認 PHP 可用

```powershell
C:\xampp\php\php.exe -v
```

應顯示 `PHP 8.3.x`，並註明 `ZTS`（Thread Safe）與 `x64`。

#### 2. 取得 PHP 資訊（判斷該下載哪個 Xdebug）

用**會持續開著的終端機**（PowerShell 或 VS Code 內建終端機），不要用 Win+R，否則視窗會一閃而逝。

```powershell
C:\xampp\php\php.exe -i | clip
```

輸出會進剪貼簿，可直接貼到 <https://xdebug.org/wizard> 分析。

本文的 PHP 規格重點：

| 項目 | 值 |
|---|---|
| PHP 版本 | 8.3 |
| 架構 | x64 |
| 執行緒 | **Thread Safe (TS)** |
| 編譯器 | VS16 |
| 擴充資料夾 | `C:\xampp\php\ext` |

#### 3. 下載 Xdebug 的 dll

下載條件必須**四項全部吻合**：PHP 8.3、x64、TS、VS16。

下載頁面（標示最清楚）：

```text
https://pecl.php.net/package/xdebug/<版本>/windows
```

在清單中點選：**PHP 8.3 → 8.3 Thread Safe (TS) x64**

**檔名規則（容易搞錯）**

| 檔名 | 版本 |
|---|---|
| `php_xdebug-3.x.x-8.3-vs16-x86_64.dll` | **TS**（需要的） |
| `php_xdebug-3.x.x-8.3-vs16-nts-x86_64.dll` | NTS（不要） |

TS 版的檔名**不會**出現 `ts`，只有 NTS 版才會加上 `nts`。

#### 4. 放置並改名

1. 複製 dll 到 `C:\xampp\php\ext\`
2. 改名為 **`php_xdebug.dll`**
3. 在檔案總管開啟「檢視 → 顯示 → 副檔名」，確認沒有變成 `php_xdebug.dll.dll`

```powershell
dir C:\xampp\php\ext\*xdebug*
```

#### 5. 驗證載入成功

```powershell
C:\xampp\php\php.exe -dzend_extension=xdebug -v
```

成功標準：

- 輸出包含 `with Xdebug v3.x.x`
- **沒有** `Failed loading Zend extension` 警告

若出現「找不到指定的模組」，即使檔案存在也可能發生，通常是下載到 NTS 版。用下面指令判斷：

```powershell
$t=[Text.Encoding]::ASCII.GetString([IO.File]::ReadAllBytes("C:\xampp\php\ext\php_xdebug.dll")); "TS: " + ($t -match "php8ts\.dll"); "NTS: " + ($t -match "php8\.dll")
```

| 輸出 | 意義 |
|---|---|
| `TS: True` | 版本正確 |
| `NTS: True` | 下載錯誤，換成 TS 版 |
| 兩者皆 False | PHP 主版本不符，重新下載 |

其他可能原因：缺少 **Microsoft Visual C++ 2015-2022 Redistributable (x64)**。

#### 6. 安裝 VS Code 插件並設定 PHP 路徑

| 插件 | 作者 | 必要性 |
|---|---|---|
| **PHP Debug** | Xdebug | 必要 |
| **PHP Intelephense** | Ben Mewburn | 建議 |

> Intelephense 啟動時會顯示「indexing」通知，等它跑完即可，與除錯無關。

（可選）在 `settings.json` 指定語法檢查用的 php 路徑：

```json
"php.validate.executablePath": "C:\\xampp\\php\\php.exe"
```

此設定只影響內建語法檢查，**不影響 F5 除錯**。

### 每個專案要做的事

#### 1. 開啟專案資料夾

**File → Open Folder**，選擇放 `.php` 檔的資料夾。沒有開資料夾的話，F5 不會有作用。

#### 2. 建立 `.vscode\launch.json`

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Launch current script",
      "type": "php",
      "request": "launch",
      "program": "${file}",
      "cwd": "${fileDirname}",
      "port": 0,
      "runtimeExecutable": "C:\\xampp\\php\\php.exe",
      "runtimeArgs": [
        "-dzend_extension=xdebug",
        "-dxdebug.mode=debug",
        "-dxdebug.start_with_request=yes"
      ],
      "env": {
        "XDEBUG_CONFIG": "client_port=${port}"
      }
    }
  ]
}
```

這份設定的特色：

- `runtimeExecutable` 直接指定 XAMPP 的 `php.exe`，**不需要加入 PATH**
- 用 `-dzend_extension=xdebug` 參數載入 Xdebug，**不需要修改 `php.ini`**
- 自動以 Xdebug 啟動目前開啟的檔案，不必等瀏覽器連線

#### 3. 設中斷點並啟動

1. 開啟 `.php` 檔，在行號左側點一下，出現**實心紅點**
2. `Ctrl+Shift+D` 開啟 Run and Debug
3. 上方下拉選 **Launch current script**
4. 按 **F5**

程式會停在中斷點，該行以黃色標示。

### 測試用範例 `hello.php`

```php
<?php

function greet(string $name): string
{
    $message = "Hello, " . $name . "!";
    return $message;
}

function sum(int $a, int $b): int
{
    $result = $a + $b;
    return $result;
}

$name = "World";                  // 建議在這行設中斷點
$greeting = greet($name);
echo $greeting . "\n";

$total = 0;
for ($i = 1; $i <= 5; $i++) {
    $total = sum($total, $i);     // 迴圈每一圈都會停一次
    echo "i = $i, total = $total\n";
}

$user = ["name" => "Alice", "age" => 30];
echo "User: {$user['name']}, Age: {$user['age']}\n";

echo "Done.\n";
```

驗證成功的標準：

- 停在中斷點時，Variables 面板能看到 `$name`、`$total` 等變數
- 迴圈中按 F5，`$i` 與 `$total` 逐次變化
- 按 F11 能進入 `greet()` 函式

### 除錯操作

| 按鍵 | 功能 |
|---|---|
| **F5** | 繼續執行到下一個中斷點 |
| **F10** | 單步執行（不進入函式） |
| **F11** | 單步進入函式 |
| **Shift+F11** | 跳出目前函式 |
| **Shift+F5** | 停止除錯 |

左側面板：

- **Variables**：查看目前的變數值
- **Watch**：手動加入要觀察的運算式
- **Call Stack**：查看呼叫堆疊

### 進階：除錯網頁（Apache 或內建伺服器）

CLI 腳本用前面的設定即可。網頁除錯需要 PHP 主動連回 VS Code，因此要把 Xdebug 設定寫進 `php.ini`。

#### 1. 修改 `C:\xampp\php\php.ini`

在檔案最後加入：

```ini
zend_extension=xdebug
xdebug.mode=debug
xdebug.start_with_request=yes
xdebug.client_host=127.0.0.1
xdebug.client_port=9003
```

#### 2. 重啟 Apache

用 XAMPP 控制台 Stop 再 Start。

#### 3. 在 launch.json 新增監聽設定

```json
{
  "name": "Listen for Xdebug",
  "type": "php",
  "request": "launch",
  "port": 9003
}
```

#### 4. 使用方式

1. 選 **Listen for Xdebug**，按 F5（VS Code 開始等待連線）
2. 用瀏覽器開啟網頁
3. 程式執行到中斷點時，VS Code 會自動停住

> **注意：** 修改 `php.ini` 後，`launch.json` 裡 `runtimeArgs` 的 `-dzend_extension=xdebug` 要移除，否則 Xdebug 會被載入兩次而出現警告。

> `php.ini` 內建 Xdebug 後，PHP 每次執行都會嘗試連線除錯器而變慢。不除錯時，把 `xdebug.mode` 改成 `off` 或將整段註解掉。

### 檢查清單

| 項目 | 確認方式 |
|---|---|
| PHP 可執行 | `C:\xampp\php\php.exe -v` |
| dll 檔案存在 | `dir C:\xampp\php\ext\*xdebug*` |
| dll 是 TS 版 | 判斷指令顯示 `TS: True` |
| Xdebug 載入成功 | 輸出有 `with Xdebug`，無警告 |
| PHP Debug 插件已裝 | 擴充功能頁面可見 |
| 已開啟專案資料夾 | Explorer 顯示資料夾名稱 |
| launch.json 已建立 | `.vscode` 資料夾內 |
| 中斷點是實心紅點 | 灰色空心圓代表尚未連上 |

### 疑難排解

| 現象 | 可能原因 | 處理 |
|---|---|---|
| 程式跑完卻沒停下，終端機有 `Failed loading Zend extension` | dll 不存在、檔名錯、或下載到 NTS 版 | 回到「下載、放置、驗證」步驟 |
| 中斷點是灰色空心圓 | 尚未連上 Xdebug | 確認 Xdebug 已載入、選對 launch 設定 |
| 按 F5 沒有任何反應 | 沒有 launch.json，或沒開資料夾 | 回到「每個專案要做的事」 |
| 找不到 `php` 指令 | `C:\xampp\php` 不在 PATH | launch.json 已用完整路徑，不影響；要用的話加入 PATH 並重開 VS Code |
| 網頁除錯沒反應 | 沒重啟 Apache，或改到別份 `php.ini` | 用 `php --ini` 確認載入的是哪一份 |
| 連線被擋 | 防火牆擋了 9003 port | 允許 VS Code 與 php 通過防火牆 |
| 終端機出現亂碼 | 主控台編碼 | 先執行 `chcp 65001` |

### 補充說明

- **XAMPP 的 PHP 升級後**，Xdebug 的 dll 必須換成對應版本。
- **Xdebug 只應安裝在開發電腦**，不要放到正式伺服器。
- **XAMPP 附帶的版本不含 Xdebug**，需要自行下載，這是 `ext` 資料夾裡找不到它的原因。
