## PowerShell 7 Installer 🟦

> **Archived:** this was one of my first scripts and is no longer maintained. On current Windows, `winget install --id Microsoft.PowerShell` does the same job.

Installs PowerShell 7 on Windows with a single command.

## How to use ❓
**Paste the command into PowerShell and press Enter:**
   - **Windows 10 and 11**: 🚀
     ```
     irm https://github.com/Kxinha/PWSH7-Instalador/releases/download/pwsh7executor/PWSH7-Executor.ps1 | iex
     ```
   - **On Windows Server 2016, switch to TLS 1.2 first**: 🚀
     ```
     [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
     ```
