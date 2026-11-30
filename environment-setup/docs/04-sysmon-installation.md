# 01 – Installing Sysmon on the Windows endpoint

Sysmon (System Monitor, by Microsoft Sysinternals) logs process creation, network connections, file creation and more
to the Windows event log. Wazuh can collect those events, which gives the SOC much better visibility than default Windows logs.

**Machine:** `win-endpoint` (Windows 11 Enterprise Evaluation, VirtualBox)
**Sysmon version:** 15.22
**Date:** 30 Nov 2026

## Steps

### Step 1 – Find the official download page
Searched for the Sysmon install page and opened the Microsoft Learn result (Sysinternals → Sysmon).
Only download from `learn.microsoft.com`, never from a random mirror.

![Step 1](screenshots/01-search-sysmon-microsoft-learn.png)

### Step 2 – Download Sysmon
Used the **Download Sysmon** link on the Microsoft Learn page (2.8 MB zip).

![Step 2](screenshots/02-sysmon-download-page.png)

### Step 3 – Extract to `C:\Sysmon`
Extracted the zip to a folder in the root of the C: drive so the path is short and easy to type.

![Step 3](screenshots/03-extract-to-c-sysmon.png)

### Step 4 – Install from an Administrator PowerShell
Opened PowerShell as Administrator and ran:

```powershell
cd C:\Sysmon
.\Sysmon64.exe -accepteula -i
```

Result: `SysmonDrv` and `Sysmon64` were installed and started.

> **Mistake I made:** my first command was `cd C:\ Sysmon` (extra space). PowerShell returned
> `Set-Location : A positional parameter cannot be found that accepts argument 'Sysmon'`.
> Fix: no space, `cd C:\Sysmon`.

![Step 4](screenshots/04-install-sysmon-powershell.png)

### Step 5 – Verify the services and auto-start
```powershell
Get-CimInstance Win32_Service -Filter "Name='WazuhSvc'" | Select-Object Name, State, StartMode
Get-CimInstance Win32_Service -Filter "Name LIKE '%Sysmon%'" | Select-Object Name, State, StartMode
```

| Service | State | StartMode |
|---|---|---|
| WazuhSvc | Running | Auto |
| Sysmon64 | Running | Auto |

`Auto` means both come back by themselves after the VM reboots.

![Step 5](screenshots/05-verify-services-running.png)

## Notes and limits
- This install ran with `-accepteula -i` and **no config file**, so Sysmon is on its default configuration.
- Not done yet: applying a Sysmon config (SwiftOnSecurity) and adding the Sysmon `<localfile>` block to the Wazuh agent
  so the events reach the dashboard. That is stage 02.

## Next
[Stage 02 – Apply the Sysmon config and forward events to Wazuh](../README.md#progress)
