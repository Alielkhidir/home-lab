# Environment Setup, Chapter 4: Installing Sysmon on the Windows Endpoint

> **Environment setup, chapter 4 of 4.** Previous: [Chapter 3, the Windows endpoint](03-Windows-Endpoint-and-Wazuh-Agent.md) · [Environment setup overview](../README.md)

This document continues [`03-Windows-Endpoint-and-Wazuh-Agent.md`](03-Windows-Endpoint-and-Wazuh-Agent.md). By the end of chapter 3 the Windows endpoint was enrolled and showed as one active agent. This chapter covers screenshots 55 to 59: finding Microsoft's Sysmon download, extracting it, installing it, and checking that its service starts by itself.

Sysmon (System Monitor, from Microsoft's Sysinternals suite) records detailed activity on a Windows machine, such as process creation, into the Windows event log. Wazuh can collect those events, which gives a SOC far more to work with than the default Windows logs.

This chapter installs Sysmon and nothing more. Sysmon was installed **without a configuration file**, and nothing in these screenshots shows its events reaching Wazuh. Those steps are not done yet, and the document does not claim them.

As in the earlier documents, each screenshot is explained at three levels (what is visible, what is happening technically, why it matters in a SOC), and the work that happened without being captured is listed in its own section.

> **Redaction note.** The screenshots in this chapter were edited for publication. My Microsoft account avatar in the browser toolbar (55, 56), the search-session part of the Bing address (55), and the weather widget on the taskbar (55 to 59) were covered with solid bars. Blue frames and numbered badges are annotations I added. See [`Redaction-Log.md`](Redaction-Log.md). The untouched originals are kept privately and are not published.

---

## Contents

1. [Part P: Finding and downloading Sysmon (screenshots 55-57)](#part-p-finding-and-downloading-sysmon-screenshots-55-57)
2. [Part Q: Installing Sysmon and checking the services (screenshots 58-59)](#part-q-installing-sysmon-and-checking-the-services-screenshots-58-59)
3. [Work done but not captured in screenshots 55-59](#work-done-but-not-captured-in-screenshots-55-59)
4. [Observations and open points](#observations-and-open-points)
5. [Security notes](#security-notes)
6. [Timeline from the screenshots](#timeline-from-the-screenshots)
7. [Project status and next steps](#project-status-and-next-steps)

---

## Part P: Finding and downloading Sysmon (screenshots 55-57)

### Screenshot 55: Searching for the official Sysmon page

![Screenshot 55](../screenshots/55-_search-sysmon-microsoft-learn.png)

**What you are looking at.** Microsoft Edge inside the `win-endpoint` VM. Three tabs are open: Wazuh, a Bing search for "microsoft sysmon install", and a page titled "Sysmon - Sysinternals". The results show a Microsoft Learn entry titled "Sysmon - Sysinternals | Microsoft Learn", with the address `learn.microsoft.com › en-us › sysinternals › downloads › sysmon` and the date Sep 10, 2026. Bing's "People also search for" suggestions are below it. The taskbar clock reads 12:03 AM on 11/30/2026.

**What is happening technically.** I searched for the tool by name and picked the result whose address is Microsoft's own documentation site, because Sysmon is part of Microsoft's Sysinternals suite and Microsoft Learn hosts its description and download. The third tab already exists in this capture, so the result had been opened before the screenshot was taken; the click itself is not captured.

**Why it matters.** Sysmon runs with high privileges (screenshot 58 shows it installing a driver), so where the installer comes from matters. Search results can include imitation download sites. Checking that the address is `learn.microsoft.com` before downloading is a cheap protection, and it is the same habit a SOC analyst applies to any tool or file: confirm where it came from first.

---

### Screenshot 56: The Microsoft Learn download page

![Screenshot 56](../screenshots/56_-sysmon-download-page.png)

**What you are looking at.** The Microsoft Learn page at `https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon`. The left menu shows the Sysinternals section with "Sysmon" highlighted. The article is by Mark Russinovich and Thomas Garnier and was published September 10, 2026. A **Download Sysmon (2.8 MB)** link sits above the Introduction, with a separate "Download Sysmon for Linux (GitHub)" link below it. A clock pop-up at the bottom right reads Monday, November 30, 2026, 12:04 AM (Local time).

**What is happening technically.** The 2.8 MB link is the Windows download. The Linux version is a different project on GitHub and is not used here, because the endpoint runs Windows. The two authors named on this page are the same two names shown in the installer's banner in screenshot 58, which is a small consistency check between the page and the tool. The download itself is not captured; my file name for the next screenshot says it was a zip archive.

**Why it matters.** This page ties the download to its vendor: the address bar, the Sysinternals menu, and the authors all point to Microsoft. No checksum comparison is shown here, so the evidence for the file's authenticity is the source, not a verified hash.

---

### Screenshot 57: The Sysmon folder on the C: drive

![Screenshot 57](../screenshots/57_-extract-to-c-sysmon.png)

**What you are looking at.** File Explorer showing the root of Windows (C:) inside the VM. The folders are `inetpub`, `PerfLogs`, `Program Files`, `Program Files (x86)`, `Users`, `Windows`, `Windows.old`, a text file `vboxpostinstall`, and a new folder `Sysmon`, which is selected. Its "Date modified" column reads 11/30/2026 12:06 AM. The status bar shows "9 items" and "1 item selected". The clock reads 12:07 AM.

**What is happening technically.** The downloaded archive was extracted into a new folder directly under `C:\`, which gives a short path (`C:\Sysmon`) that is easy to type in a command. The folder's contents are not shown here; screenshot 58 runs `Sysmon64.exe` from it. The extraction itself is not captured.

**Why it matters.** Keeping a tool in one known, short location makes the later steps and the write-up simpler and repeatable. It also leaves a clear record of what was placed on the machine, which matters when you need to explain afterwards exactly what was installed.

---

## Part Q: Installing Sysmon and checking the services (screenshots 58-59)

### Screenshot 58: Installing Sysmon from an elevated PowerShell

![Screenshot 58](../screenshots/58_-install-sysmon-powershell.png)

**Commands shown:** `cd C:\ Sysmon` (fails), `cd C:\Sysmon`, `.\Sysmon64.exe -accepteula -i`

**What you are looking at.** A window titled "Administrator: Windows PowerShell" over the File Explorer window, which now shows the Sysmon folder. The first command, `cd C:\ Sysmon`, produces red error text: "Set-Location : A positional parameter cannot be found that accepts argument 'Sysmon'." The next command, `cd C:\Sysmon`, works, and the prompt changes from `PS C:\WINDOWS\system32>` to `PS C:\Sysmon>`. Then `.\Sysmon64.exe -accepteula -i` prints the banner "System Monitor v15.22 - System activity monitor" (by Mark Russinovich and Thomas Garnier, Copyright 2014-2026 Microsoft Corporation) and the lines "Sysmon64 installed.", "SysmonDrv installed.", "Starting SysmonDrv.", "SysmonDrv started.", "Starting Sysmon64..", and "Sysmon64 started." The clock reads 12:11 AM.

**What is happening technically.** The first command failed because of a typo: the extra space made PowerShell see two separate arguments, `C:\` and `Sysmon`, and `cd` (an alias of `Set-Location`) accepts only one path. Removing the space fixed it. In the install command, `-accepteula` accepts the Sysinternals license agreement without showing a dialog, and `-i` installs Sysmon. No configuration file is named, so Sysmon starts with its built-in default settings, which record far fewer event types than a tuned configuration. The output shows two parts being installed: `SysmonDrv`, a driver, and `Sysmon64`, the service. By Sysmon's documented design, the driver observes system activity and the service writes it to the Windows event log. That design is not something these screenshots demonstrate.

**Why it matters.** Installing a driver needs administrator rights, which is why the window title matters. The missing configuration also matters: what a Sysmon installation records is decided by its configuration, so choosing one is a real design step and it comes later. The failed `cd` is left in on purpose. The error text says exactly what was wrong, and reading an error message carefully is a skill the SOC job uses daily.

---

### Screenshot 59: Checking that both services run and start automatically

![Screenshot 59](../screenshots/59_-verify-services-running.png)

**Commands shown:** `Get-CimInstance Win32_Service -Filter "Name='WazuhSvc'" | Select-Object Name, State, StartMode` and `Get-CimInstance Win32_Service -Filter "Name LIKE '%Sysmon%'" | Select-Object Name, State, StartMode`

**What you are looking at.** The same elevated PowerShell window, at `PS C:\Sysmon>`. The first command lists a service named `WazuhSvc`, with State **Running** and StartMode **Auto**. The second lists `Sysmon64`, also **Running** and **Auto**. A tooltip ("Battery status: fully charged 100%") partly covers the taskbar clock.

**What is happening technically.** `Get-CimInstance Win32_Service` reads the list of Windows services. `-Filter` narrows it with a query: `Name='WazuhSvc'` matches one exact name, and `LIKE '%Sysmon%'` matches any name containing "Sysmon" (the `%` is the wildcard). `Select-Object Name, State, StartMode` keeps only those three columns. **Running** means the service is running now, and **Auto** means Windows starts it at boot. Only `Sysmon64` appears in the second result. `SysmonDrv` is a driver, which a query for services does not normally list; I did not query it separately, and its start message is in screenshot 58. The agent's service name is `WazuhSvc`; `NET START Wazuh` in chapter 3 used its display name.

**Why it matters.** A security sensor that does not come back after a restart leaves the endpoint blind without anyone noticing. Checking the start mode now is how you find that out before it matters. This result proves the install worked and that both services are set to start at boot. It does not prove that a restart was tested (none is captured) or that Sysmon events reach Wazuh.

---

## Work done but not captured in screenshots 55-59

None of the following appears in these screenshots. I list it so that the documentation is not read as a complete record.

**Before screenshot 55**
- Opening Edge and starting the search, and clicking the Microsoft Learn result. The third tab is already open in screenshot 55.

**Between screenshots 56 and 57**
- Clicking the download link, the download itself, and the extraction of the archive into `C:\Sysmon`. The archive's file name and the folder's contents are not shown.

**Before screenshot 58**
- Opening PowerShell as Administrator, including any permission prompt. The window title confirms the elevation.

**After screenshot 59**
- Opening Event Viewer or the Wazuh dashboard to look for Sysmon events. No event from Sysmon is shown anywhere in this chapter.
- Restarting the VM to prove the services come back by themselves.
- Taking a snapshot after the Sysmon installation.

---

## Observations and open points

1. **Sysmon runs on default settings.** The command was `-accepteula -i` with no configuration file. What it records is therefore limited, and choosing a configuration is a later step.
2. **Running services are not events in the dashboard.** The services are Running and Auto, but the Wazuh agent's configuration was not changed in these screenshots, and no Sysmon event is shown in Event Viewer or in Wazuh.
3. **The typo is documented as it happened.** `cd C:\ Sysmon` with an extra space failed, and the fix is in screenshot 58.
4. **No newer snapshot is evidenced.** The VM title bar still reads "Snapshot 1", the snapshot from chapter 3. Whether a snapshot exists after the Sysmon install is not shown.
5. **Restart persistence was not tested.** `StartMode Auto` says the services should start at boot, but no restart was captured.
6. **Different date from chapters 1 to 3.** Chapters 1 to 3 carry clock times from 11/28/2026, and these five screenshots carry 11/30/2026 (about 12:03 AM to 12:13 AM), two days later.

## Security notes

- **Source of the download.** The installer came from Microsoft Learn, but no checksum was compared. Sysmon installs a driver and runs with high privileges, so the source matters.
- **Logs can contain secrets.** Sysmon records process command lines. Once its events are collected, a command line that contains a password or key will be in the logs, so treat the logs and any snapshot of this VM as sensitive.
- **Leftover files.** The extracted files stay in `C:\Sysmon`. I did not check that folder's permissions.
- **Personal data in 55 and 56** (account avatar, search-session part of the address) and the weather widget in 55 to 59 were covered with solid bars.

## Timeline from the screenshots

The Windows VM's taskbar clock shows local time. All five screenshots are dated 11/30/2026.

| Windows VM clock | Event | Screenshot |
|---|---|---|
| 12:03 AM | Search results for "microsoft sysmon install" | 55 |
| 12:04 AM | Microsoft Learn download page (clock pop-up) | 56 |
| 12:06 AM / 12:07 AM | `Sysmon` folder modified / File Explorer clock | 57 |
| 12:11 AM | `Sysmon64.exe -accepteula -i` installs and starts Sysmon | 58 |
| after 12:11 AM | Both services shown as Running and Auto (clock partly covered by a tooltip) | 59 |

## Project status and next steps

**Completed in chapter 4:**
- Sysmon 15.22 installed on `win-endpoint`, with default settings (`SysmonDrv` and `Sysmon64` started).
- `Sysmon64` and the Wazuh agent service (`WazuhSvc`) shown as Running and set to start automatically.

**Not started and not claimed as done:**
- Applying a Sysmon configuration.
- Adding the Sysmon event channel to the Wazuh agent's configuration and restarting the agent.
- Confirming Sysmon events in the Wazuh dashboard.
- Taking a snapshot after the Sysmon installation.

**Next:** take a snapshot, apply a Sysmon configuration, make the agent collect the Sysmon event channel, and confirm that the events appear in the dashboard.
