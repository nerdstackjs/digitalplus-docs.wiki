# What To Install
#### This page will give you a detailed list of minimum system requirements, software packages and development tools to install.

## System Requirements
   #### To install and run the ZIGS system, your development environment must meet these minimum requirements:
   * Operating Systems: Windows 10 or later (64-bit), x86-64 based.

   _Note: Currently, Windows 10 is recommended over Windows 11._
    
   * Disk Space: At least 15 GB free (does not include disk space for IDE and other tools).
   * RAM: At least 8 GB is recommended

## Tools, Software and SDKs
#### Ensure that the following tools are installed:

1. [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) or later with the following workloads.
   * ASP.NET and web development (Web & Cloud)
   * Node.js development (Web & Cloud)
   * Azure development (Web & Cloud)
   * .NET desktop development (Desktop & Mobile)
   * Data storage and processing (Other Toolsets)
     
2. [Visual Studio Code.](https://code.visualstudio.com/download) Ensure that you download the system installer, not the user installer.

3. [Notepad++](https://notepad-plus-plus.org/downloads/)

4. Microsoft .NET SDKs: v6.0.403, v7.0.100, v7.0.101. You can check which versions are installed by typing the following command in the terminal or command line:

       `dotnet --list-sdks`

5. Microsoft .NET Runtimes:
* Microsoft AspNetCore v5, v6 and v7
* Microsoft .NETCore v5, v6 and v7

#### You can check which versions are installed by typing the following command in the terminal or command line:

      `dotnet --list-runtimes`

6. Microsoft .NET [Hosting bundle](https://dotnet.microsoft.com/permalink/dotnetcore-current-windows-runtime-bundle-installer) version 7.
7. Microsoft [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (Latest developer 64-bit edition). 
8. Microsoft [SQL Server Management Studio](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) (SSMS) 19.
9. [Git](https://git-scm.com/download/) version control.
10. [Node version manager](https://github.com/coreybutler/nvm-windows/releases) (nvm) 
    
    _ After installing nvm, use it to download node v14.12.1 and switch to this version._

## Other Prerequisites
  You will also need a folder with a copy of the necessary components from the DotGov engine. Ask your supervisor for a copy of the folder **DotGovServer.7.0.137** or later.




