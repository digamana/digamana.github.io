---
layout: post
title: Visaul Studio 2022 安裝 .Net Framework 4.5 以下的版本
date: 2024-03-19 22:09 +0800
---

## 前言

<p>示範在Visaul Studio 2022 安裝 .Net Framework 4.5 以下版本 的環境</p>
![Desktop View](/assets/img/2024-03-19-visaul-studio-2022-setup-net-framework/1.png){: width="800" height="600" }
<p>2.進入以下網址點選 Download package </p>
<p>https://www.nuget.org/packages/microsoft.netframework.referenceassemblies.net40</p>
![Desktop View](/assets/img/2024-03-19-visaul-studio-2022-setup-net-framework/2.png){: width="800" height="600" }
<p>3.副檔名改成zip</p>
<p>4.開啟zip找到.net framework版本的資料夾</p>
![Desktop View](/assets/img/2024-03-19-visaul-studio-2022-setup-net-framework/3.png){: width="800" height="600" }
將其資料夾貼到以下本機路徑
![Desktop View](/assets/img/2024-03-19-visaul-studio-2022-setup-net-framework/4.png){: width="800" height="600" }
<script  type='text/javascript' src=''>


    C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework




<p>快速下載連結</p>
[https://drive.google.com/drive/folders/100EAto8JX8wEnV-vQyA_HxfDDc8znTw-?usp=sharing](https://drive.google.com/drive/folders/100EAto8JX8wEnV-vQyA_HxfDDc8znTw-?usp=sharing)





## 使用 VSCODE 啟動C#的方式
1.使用VSCODE作為C# IDE時，可以在VSCODE 的ternimal 使用指令
<script  type='text/javascript' src=''>


    dotnet build Aehnlich\Aehnlich\Aehnlich.csproj -p:FrameworkPathOverride="C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5.2"

    



## VSCODE 作為IDE的插件
1. 可以使用以下指令匯出清單，匯出後可以在＂C:\Users\User＂底下找到檔案
<script  type='text/javascript' src=''>


    code --list-extensions > extensions.txt


2.匯入的方式為在新電腦採用以下指令
<script  type='text/javascript' src=''>


    Get-Content extensions.txt | ForEach-Object { code --install-extension $_ }




3.同時當C# Java php的IDE的插件如下 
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



4.VSCODE 新增C# hello world指令如下
<script  type='text/javascript' src=''>


    dotnet new console -n MyConsoleApp --use-program-main



  
