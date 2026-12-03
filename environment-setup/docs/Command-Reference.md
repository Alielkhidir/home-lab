# Command Reference

Every terminal command that is identifiable in screenshots 1 to 59, grouped by purpose. Each entry gives what the command does, what its flags mean, why it was run at that point, and what a successful result looks like. Where a command is only partly visible or its exact text cannot be confirmed, it says so. Passwords are shown as `<password>`.

Screenshot numbers refer to files in `../screenshots/`. Context for each command is in [`01-Ubuntu-Wazuh-Server-Setup.md`](01-Ubuntu-Wazuh-Server-Setup.md) (screenshots 1-20) and [`02-Wazuh-Installation-and-Dashboard-Access.md`](02-Wazuh-Installation-and-Dashboard-Access.md) (screenshots 21-37), and [`03-Windows-Endpoint-and-Wazuh-Agent.md`](03-Windows-Endpoint-and-Wazuh-Agent.md) (screenshots 38-54), and [`04-sysmon-installation.md`](04-sysmon-installation.md) (screenshots 55-59).

## Contents

1. [Inspecting system state](#1-inspecting-system-state)
2. [Package management](#2-package-management)
3. [Connectivity tests](#3-connectivity-tests)
4. [Downloading files](#4-downloading-files)
5. [Wazuh installation and credentials](#5-wazuh-installation-and-credentials)
6. [Service management](#6-service-management)
7. [Power control](#7-power-control)
8. [Windows commands](#8-windows-commands)
9. [Concepts used across commands](#9-concepts-used-across-commands)

---

## 1. Inspecting system state

These commands only read information. They change nothing.

### `hostnamectl` (screenshot 12)
- **What it does:** Shows the static host name, machine ID, boot ID, virtualization type, operating system, kernel, architecture, and hardware vendor and model.
- **Why here:** To record a baseline of the new VM (asset inventory) before changing anything.
- **Success looks like:** All fields populated; `Virtualization: oracle` and `Hardware Model: VirtualBox` confirm it is a VirtualBox guest. Machine ID and Boot ID are redacted in the published image.

### `lsb_release -a` (screenshot 12)
- **What it does:** Prints distribution information (`-a` = all fields): distributor ID, description, release number, and codename.
- **Why here:** To confirm exactly which Ubuntu release is installed (26.04.1 LTS, codename `resolute`).
- **Success looks like:** The four fields appear. The line "No LSB modules are available." is informational, not an error: optional Linux Standard Base packages are not installed.

### `ip -br a` (screenshots 12, 18)
- **What it does:** Lists network interfaces and their addresses. `a` is short for `address`; `-br` selects the brief, one-line-per-interface format.
- **Why here:** To see which interfaces exist and their addresses, before and after adding the second adapter.
- **Success looks like:** Screenshot 12 shows `lo` and `enp0s3`. Screenshot 18 adds `enp0s8` with an address in the host-only range.

### `ip route` (screenshot 20)
- **What it does:** Prints the kernel routing table.
- **Why here:** To verify where traffic goes: which interface carries the default route and which carries the lab network.
- **Success looks like:** One default route via the NAT gateway on `enp0s3`, and a route for the host-only subnet on `enp0s8` with no default route.

### `nproc` (screenshot 22)
- **What it does:** Prints the number of processing units available to the process.
- **Why here:** To confirm the CPU count before installing Wazuh.
- **Success looks like:** A single number (2 at that time).

### `free -h` (screenshot 22)
- **What it does:** Reports memory and swap use. `-h` prints human-readable units (MiB, GiB).
- **Why here:** To check whether the VM had enough memory for Wazuh.
- **Success looks like:** A table with total, used, free, shared, buff/cache, and available. It showed 1.6 GiB total and no swap, which is below Wazuh's recommendation.

### `df -h` and `df -h /` (screenshots 13, 22)
- **What it does:** Reports disk space per filesystem. `-h` prints human-readable sizes; `/` limits the output to the filesystem holding the root directory.
- **Why here:** To confirm free disk space for Wazuh's data.
- **Success looks like:** `/dev/sda2` at 50 GB with 3.5 to 3.8 GB used.

### `timedatectl` (screenshot 14)
- **What it does:** Shows the system clock, time zone, and synchronisation status.
- **Why here:** Accurate time is essential for a SIEM, where events from different machines are correlated by timestamp.
- **Success looks like:** `System clock synchronized: yes` and `NTP service: active`.

### `pwd`, `ls -la`, `ls -lh <file>`, `head -n 1 <file>` (screenshots 26, 36)
- **`pwd`:** prints the current directory (`/home/ubuntu`).
- **`ls -la`:** lists everything in a directory, including hidden files (`-a`), in long format (`-l`).
- **`ls -lh <file>`:** long listing with human-readable sizes (`-h`). Used to check that a download exists and how large it is.
- **`head -n 1 <file>`:** prints the first line of a file. For the installer it printed `#!/bin/bash`, a quick check that the file is a shell script and not an error page.
- **Why here:** To diagnose why the installer script seemed to be missing.

---

## 2. Package management

### `sudo apt update` (screenshot 9)
- **What it does:** Refreshes the local package index from the configured repositories. It does not install anything.
- **Flags and parts:** `sudo` runs it with administrator privileges.
- **Why here:** Before upgrading, so apt knows what is available.
- **Success looks like:** `Hit:` lines for each repository and "51 packages can be upgraded."

### `sudo apt upgrade -y` (screenshots 10, 11)
- **What it does:** Installs newer versions of already-installed packages. It does not remove packages.
- **Flags:** `-y` answers "yes" to the confirmation prompt automatically.
- **Why here:** To patch the base system before installing Wazuh.
- **Success looks like:** A progress bar reaching 100% with no errors (screenshot 11 stops at 99%); a later login banner reporting "0 updates can be applied immediately" (screenshot 18).

### `sudo apt install curl` (screenshot 22)
- **What it does:** Installs curl, a command-line tool for transferring data from URLs.
- **Why here:** The Wazuh quickstart downloads the installer with curl.
- **Success looks like:** Either an installation, or "curl is already the newest version", which is what appeared. The summary showed 0 upgraded, 0 installed, 0 removed.

---

## 3. Connectivity tests

### `ping -c 4 8.8.8.8` (screenshot 19)
- **What it does:** Sends ICMP echo requests and measures replies.
- **Flags:** `-c 4` stops after four packets.
- **Why here:** To verify outbound routing from the VM.
- **Success looks like:** "4 packets transmitted, 4 received, 0% packet loss". It tests routing only, not DNS.

### `curl -I https://packages.wazuh.com` (screenshot 26)
- **What it does:** Sends a HEAD request and prints only the response headers. `-I` (capital i) means headers only.
- **Why here:** To check that the Wazuh package site could be reached.
- **Success looks like:** Any HTTP response proves reachability. A 403 on the bare site address is expected, because it is a storage bucket root, so it was not a fault.

---

## 4. Downloading files

The documented Wazuh form is `curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh`, where `-s` is silent mode and capital `-O` saves the file under its remote name.

| As typed | Screenshot | Notes |
|---|---|---|
| `curl -s0 https://packages.wazuh.com/4.14/wazuh-install.sh` | 22 | Reads as `-s0` (digit zero) rather than `-sO`. `-0` selects HTTP/1.0, and with no `-O` or `-o` curl prints the file to the terminal instead of saving it. I'm reading it as a zero, but the characters look alike at this resolution. |
| `curl -fl -o wazuh-install.sh https://packages.wazuh.com/4.14/wazuh-in...` | 26 | The line is cut off at the screen edge. `-f` fails on HTTP errors; `-l` is curl's FTP "list only" option (not intended); `-o` names the output file. |
| `curl -fsSL -o wazuh-install.sh https://packages.wazuh.com/4.14/wazuh-in...` | 26 | The line is cut off. `-f` fail on HTTP errors, `-s` silent, `-S` still show errors, `-L` follow redirects, `-o` output file. This is the robust form. |
| `curl -fLO https://packages.wazuh.com/4.14/wazuh-passwords-tool.sh` | 36 | `-f` fail on errors, `-L` follow redirects, `-O` keep the remote file name. |

- **Why these matter:** Silent mode hides failures, so a failing download looks like nothing happened. `-f` avoids saving an error page as if it were the script.
- **Success looks like:** A progress table ending at 100%, then `ls -lh` showing a file of the expected size (about 212K for the installer, 52K for the password tool).

---

## 5. Wazuh installation and credentials

### `sudo bash ./wazuh-install.sh -a` (screenshots 23, 26, 27)
- **What it does:** Runs the Wazuh installation assistant as administrator.
- **Parts:** `bash` is the interpreter; `./wazuh-install.sh` is the script in the current directory; `-a` selects the all-in-one installation (indexer, server, Filebeat, dashboard on one host).
- **Why here:** To install Wazuh's central components.
- **Success looks like:** A timestamped `INFO` log ending with "Installation finished." and a summary showing the `admin` user and a generated password (screenshot 28). Verbose logs are in `/var/log/wazuh-install.log`. The first attempt in screenshot 23 did not run because the script file did not exist; its result is not captured.

### `sudo bash wazuh-passwords-tool.sh -u admin -p '<password>'` (screenshots 36, 37)
- **What it does:** Changes the password of an indexer internal user using Wazuh's password tool.
- **Flags:** `-u admin` names the user; `-p` gives the new password. Single quotes stop the shell from interpreting symbols in the password.
- **Password policy (from the tool's error message):** 8 to 64 characters, at least one upper-case letter, one lower-case letter, one number, and one symbol from `.*+?-`.
- **Why here:** The dashboard refused the change with "Resource 'admin' is reserved" (screenshot 35).
- **Success looks like:** "Updating the internal users", a backup message, "filebeat.yml ... updated to use the Filebeat Keystore", and a warning "Password changed." (screenshot 37).
- **Caution:** A password on the command line is stored in the shell history.

---

## 6. Service management

### `sudo systemctl status ...` (screenshot 29)
- **Command text: unclear.** The command line is not visible in the screenshot. It was a `systemctl status` check of `wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`, and `filebeat` with `--no-pager`, possibly with a `grep`, but the output is unfiltered, so the exact syntax is not confirmed.
- **What `systemctl status` does:** Shows whether a service is loaded, enabled at boot, and running, with its start time, process ID, and resource use.
- **Success looks like:** `enabled` and `active (running)`. Visible for the dashboard and Filebeat in screenshot 29, where the indexer and manager blocks are above the visible area. Screenshot 45 shows the manager and indexer blocks (shown in a pager, "lines 1-49"), again without the command line.

### `sudo systemctl enable wazuh-indexer wazuh-manager filebeat wazuh-dashboard` (screenshot 30)
- **What it does:** Makes the four services start automatically at boot.
- **Why here:** The lab VM is powered off between sessions.
- **Success looks like:** No error. Messages about `systemd-sysv-install` appear for the indexer and Filebeat, which also ship SysV init scripts.

---

## 7. Power control

### `shutdown` and `shutdown now` (screenshot 14)
- **`shutdown`:** schedules a shutdown after a short default delay and prints the time ("Shutdown scheduled for ... use 'shutdown -c' to cancel"). Cancel with `shutdown -c`.
- **`shutdown now`:** powers off immediately. Its output is not shown.
- **Why here:** The VM had to be powered off before a second network adapter could be enabled.

---

## 8. Windows commands

These run in Windows PowerShell on the `win-endpoint` VM.

### `ipconfig` (screenshot 44)
- **What it does:** Lists the IP configuration of every network adapter on the Windows machine.
- **Why here:** To confirm the Windows VM's addresses before enrolling the agent: NAT on `Ethernet`, host-only on `Ethernet 2`.
- **Success looks like:** `Ethernet` with 10.0.2.15 and gateway 10.0.2.2; `Ethernet 2` with 192.168.56.103 and no gateway.

### `Invoke-WebRequest -Uri <url> -OutFile $env:tmp\wazuh-agent` (screenshots 49, 50, 52)
- **What it does:** Downloads a file over HTTP or HTTPS.
- **Flags:** `-Uri` is the address (here the Wazuh agent MSI, version 4.14.11); `-OutFile` is where to save it. `$env:tmp` is PowerShell's variable for the temporary folder, so the file is saved as `wazuh-agent` there.
- **Why here:** To fetch the agent package from the Wazuh package site through the VM's NAT adapter.
- **Success looks like:** A progress banner ("Writing web request ... Number of bytes written") and then the next command starting without error.

### `msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='192.168.56.102' WAZUH_AGENT_NAME='win-endpoint-agent'` (screenshots 49, 52)
- **What it does:** Installs a Windows Installer package.
- **Flags and parts:** `/i` installs; `/q` is quiet mode (no dialogs); `WAZUH_MANAGER` and `WAZUH_AGENT_NAME` are installer properties that write the server address and the agent name into the agent's configuration.
- **Why here:** To install the agent already pointed at the Wazuh server.
- **Success looks like:** No output (quiet mode). The proof is that the `Wazuh` service can be started next, and that the dashboard later shows the agent. Administrator rights are required.

### `NET START Wazuh` (screenshots 51, 52)
- **What it does:** Starts the Wazuh agent service (display name `Wazuh`, service name `WazuhSvc`).
- **Why here:** The wizard asks for an explicit start after installation.
- **Success looks like:** "The Wazuh service is starting." followed by "The Wazuh service was started successfully."

### `;` between commands (screenshots 49, 52)
- In PowerShell, a semicolon runs the commands one after another on the same line, so the installation command and the download are issued together.

### `cd C:\Sysmon` (screenshot 58)
- **What it does:** Changes the current folder. `cd` is an alias for PowerShell's `Set-Location`.
- **Why here:** To move into the folder where Sysmon was extracted, so the next command can run `.\Sysmon64.exe`.
- **Success looks like:** The prompt changes from `PS C:\WINDOWS\system32>` to `PS C:\Sysmon>`.
- **Failed attempt:** `cd C:\ Sysmon` (with a space) fails with "A positional parameter cannot be found that accepts argument 'Sysmon'", because the space splits the path into two arguments.

### `.\Sysmon64.exe -accepteula -i` (screenshot 58)
- **What it does:** Runs the 64-bit Sysmon program from the current folder and installs it as a service with its driver.
- **Flags:** `-accepteula` accepts the Sysinternals license agreement without a dialog; `-i` installs Sysmon. No configuration file is given, so Sysmon uses its built-in default settings.
- **Why here:** To put the monitoring tool on the endpoint. It needs an Administrator PowerShell.
- **Success looks like:** The version banner, then "Sysmon64 installed.", "SysmonDrv installed.", "Starting SysmonDrv.", "SysmonDrv started.", "Starting Sysmon64..", and "Sysmon64 started."

### `Get-CimInstance Win32_Service -Filter "<condition>" | Select-Object Name, State, StartMode` (screenshot 59)
- **What it does:** Lists Windows services that match the condition and shows three columns for each.
- **Parts:** `-Filter` takes a query. `Name='WazuhSvc'` matches one exact name, and `Name LIKE '%Sysmon%'` matches any name containing "Sysmon" (`%` is the wildcard). `Select-Object Name, State, StartMode` keeps the name, whether it is running, and how it starts.
- **Why here:** To confirm that the Wazuh agent and Sysmon are running and will start by themselves after a restart.
- **Success looks like:** `WazuhSvc` and `Sysmon64`, each with State `Running` and StartMode `Auto`. `SysmonDrv` is a driver and does not appear in a service query.

## 9. Concepts used across commands

- **Pipes (`|`)** connect one command's output to the next command's input. In `nproc | free -h | df -h` (screenshot 13) and `free -h | nproc | df -h /` (screenshot 22), the first two commands do not read input, so only the last prints. Separate commands with `;` to run them independently.
- **`sudo`** runs one command with administrator rights. It asks for the user's password the first time and caches it briefly.
- **`./script.sh`** means "the file in the current directory". If the file is missing, the error is "No such file or directory".
- **Exit behaviour of `curl -f`:** with `-f`, an HTTP error produces a failure instead of saving the error page.
- **PowerShell pipe (`|`)** passes objects, not text, from one command to the next. In screenshot 59, `Select-Object` receives the service objects from `Get-CimInstance` and keeps only three of their properties.
