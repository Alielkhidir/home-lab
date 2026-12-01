# Environment Setup, Chapter 4: Installing Sysmon on the Windows Endpoint

> **Environment setup, chapter 4 of 4.** Previous: [Chapter 3, the Windows endpoint](03-Windows-Endpoint-and-Wazuh-Agent.md) · [Environment setup overview](../README.md)

Screenshots 55 to 59: finding Microsoft's Sysmon download, installing it, and checking that its service starts by itself. Sysmon (from Microsoft's Sysinternals suite) records detailed activity such as process creation into the Windows event log, which gives a SOC far more to work with than the default logs. This chapter only **installs** it, with no configuration file, and nothing here shows its events reaching Wazuh yet.

> **Redaction note.** My Microsoft account avatar (55, 56), the search-session part of the Bing address (55), and the weather widget (55 to 59) were covered with solid bars. See [`Redaction-Log.md`](Redaction-Log.md). The originals are kept privately.

---

## Part P: Finding and downloading Sysmon (screenshots 55-57)

### Screenshot 55: Searching for the official Sysmon page

![Screenshot 55](../screenshots/55-_search-sysmon-microsoft-learn.png)

**What it shows.** Edge inside the `win-endpoint` VM, with a Bing search for "microsoft sysmon install" and a Microsoft Learn result at `learn.microsoft.com › en-us › sysinternals › downloads › sysmon`. A third tab is already open, so the result had been clicked before this capture. The clock reads 12:03 AM on 11/30/2026.

**Why it matters.** Sysmon runs with high privileges, so its source matters, and search results can include imitation download sites. Checking that the address is `learn.microsoft.com` first is the same habit an analyst applies to any tool or file.

---

### Screenshot 56: The Microsoft Learn download page

![Screenshot 56](../screenshots/56_-sysmon-download-page.png)

**What it shows.** The Learn page for Sysmon, by Mark Russinovich and Thomas Garnier, published September 10, 2026, with a **Download Sysmon (2.8 MB)** link and a separate Linux link on GitHub that I don't use. The download itself isn't captured. My file name for the next screenshot says it was a zip archive.

**Why it matters.** The address bar, the Sysinternals menu and the authors all point to Microsoft. I didn't compare a checksum, so the evidence for the file's authenticity is its source, not a verified hash.

---

### Screenshot 57: The Sysmon folder on the C: drive

![Screenshot 57](../screenshots/57_-extract-to-c-sysmon.png)

**What it shows.** File Explorer at the root of `C:\`, with a new `Sysmon` folder (modified 11/30/2026 12:06 AM). I extracted the archive directly under `C:\`, which gives a short path that is easy to type. The extraction itself isn't captured.

**Why it matters.** Keeping a tool in one known location keeps the later steps repeatable and leaves a clear record of what was placed on the machine.

---

## Part Q: Installing Sysmon and checking the services (screenshots 58-59)

### Screenshot 58: Installing Sysmon from an elevated PowerShell

![Screenshot 58](../screenshots/58_-install-sysmon-powershell.png)

**Commands shown:** `cd C:\ Sysmon` (fails), `cd C:\Sysmon`, `.\Sysmon64.exe -accepteula -i`

**What it shows.** **My mistake:** `cd C:\ Sysmon` has an extra space, so PowerShell sees two arguments and answers "A positional parameter cannot be found that accepts argument 'Sysmon'." After `cd C:\Sysmon` worked, `.\Sysmon64.exe -accepteula -i` printed "System Monitor v15.22" and installed and started `SysmonDrv` (a driver) and `Sysmon64` (the service), at 12:11 AM. `-accepteula` accepts the license without a dialog, and `-i` installs. No configuration file is named, so Sysmon runs on its built-in defaults, which record far fewer events than a tuned configuration.

**Why it matters.** Installing a driver needs administrator rights, and the window title shows them. What Sysmon records depends on its configuration, so choosing one is a real design step that comes later. The failed `cd` stays in on purpose, because reading an error message carefully is a daily SOC skill.

---

### Screenshot 59: Checking that both services run and start automatically

![Screenshot 59](../screenshots/59_-verify-services-running.png)

**Commands shown:** `Get-CimInstance Win32_Service -Filter
