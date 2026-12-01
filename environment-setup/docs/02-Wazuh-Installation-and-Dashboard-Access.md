# Environment Setup, Chapter 2: Installing Wazuh and Reaching the Dashboard

> **Environment setup, chapter 2 of 4.** Previous: [Chapter 1, the Ubuntu server](01-Ubuntu-Wazuh-Server-Setup.md) · Next: [Chapter 3, the Windows endpoint](03-Windows-Endpoint-and-Wazuh-Agent.md) · [Environment setup overview](../README.md)

Screenshots 21 to 37: resizing the VM, installing Wazuh, checking its services, opening the dashboard from Windows, and replacing the generated password. The installer (`-a`, all-in-one) puts the Wazuh indexer, server (manager), Filebeat and dashboard on this one VM. Most of the troubleshooting happened here, and the mistakes are left in.

> **Redaction note.** Passwords (28, 34 to 37), the sudo prompt (26), a MAC address (31) and personal browser tabs (33) were covered with solid bars. See [`Redaction-Log.md`](Redaction-Log.md). The originals are kept privately.

---

## Part F: Preparing for the installation (screenshots 21-23)

### Screenshot 21: Opening the Devices menu to add Guest Additions

![Screenshot 21](../screenshots/21-_now_for_easier_use_we_want_to_enable_compy_to_clipboard_so_we_go_to_devices_then_insert_guest_additions_cd_image.PNG)

**What it shows.** The VM window's menu bar with **Devices** highlighted. I used it to insert the Guest Additions CD and enable a shared clipboard, so I could paste long commands instead of retyping them. The later steps are not captured, so I don't claim the clipboard works.

**Why it matters.** A shared clipboard is a data path between host and guest. That's fine for this server, but I'd keep it off on a machine that handles malware.

---

### Screenshot 22: Checking resources and the first download command

![Screenshot 22](../screenshots/22-_checking_recourses_and_then_installing_wazuh.PNG)

**Commands shown:** `free -h`, `nproc`, `df -h /`, `sudo apt install curl`, `curl -s0 https://packages.wazuh.com/4.14/wazuh-install.sh`

**What it shows.** The VM has **1.6 GiB** of RAM, **no swap** and **2 CPUs**. The chained first line printed only its last command, the same pipe mistake as chapter 1. curl was already installed. The last line is my first attempt to download the installer, and my capture reads `-s0` (zero) instead of the documented `-sO` (capital O). I read it as a zero, which prints the script on screen instead of saving it, and screenshot 23 shows script text on screen.

**Why it matters.** This is the evidence that the VM was undersized against Wazuh's recommended 8 GiB and 4 vCPUs. It also shows that one character in a flag changed what the command did.

---

### Screenshot 23: Running the installer

![Screenshot 23](../screenshots/23-_running_the_command_sudo_bash_wazuh-install_sh_-a.PNG)

**Command shown:** `sudo bash ./wazuh-install.sh -a`

**What it shows.** The end of the installer script, printed on screen instead of saved, so there was no file to run. The visible part handles passwords: it backs up the indexer's users file, tightens its permissions, and copies it into place. `-a` selects the all-in-one install.

**Why it matters.** Read a script before running it as administrator. This same logic comes back in part K.

---

## Part G: Raising the VM resources (screenshots 24-25)

### Screenshot 24: Memory raised to 8 GB

![Screenshot 24](../screenshots/24-_editing_the_resourses_of_the_ubuntu_vm_to_match_wazuh_recomendations_in_the_vbox_settings.PNG)

**What it shows.** VM Settings: memory raised from 2048 to **8192 MB**, matching Wazuh's quickstart for up to 25 agents (4 vCPUs, 8 GiB of RAM, 50 GB). The same page shows UEFI unticked and a "BIOS only" boot order, which settles the open question from chapter 1: the VM boots in BIOS mode.

**Why it matters.** A starved SIEM fails quietly: the indexer gets killed, searches time out, and events are dropped. That is a detection gap.

---

### Screenshot 25: CPUs raised to four

![Screenshot 25](../screenshots/25-_editing_the_resourses_of_the_ubuntu_vm_to_match_wazuh_recomendations_in_the_vbox_settings.PNG)

**What it shows.** The Processor tab: CPUs raised to **4**, with a 100% cap.

**Why it matters.** The manager analyses events while the indexer writes and searches them, so too few cores means a backlog when many agents report at once.

---

## Part H: Download problems and the installation (screenshots 26-28)

### Screenshot 26: Troubleshooting the download and starting the installer

![Screenshot 26](../screenshots/26-_wazuh_was_still_unable_to_be_unstaled_so_i_did_this_to_fix_the_problem.PNG)

**Commands shown:** `curl -I`, `curl -fl -o`, `ls -lh`, `pwd`, `ls -la`, `curl -fsSL -o`, `head -n 1`, `sudo bash ./wazuh-install.sh -a`

**What it shows.** A troubleshooting session on one screen:

1. `curl -I` to the Wazuh site returns **HTTP 403**. That is expected for a storage bucket's root, and it proves DNS, the internet and TLS all work.
2. A download with `-fl` (a typo for `-fL`) finishes at 211.5 KB, but `ls` says the file is missing. A later `ls -la` shows it, and I can't explain why the first listing failed.
3. A second download with `-fsSL` leaves a 212K file, and `head -n 1` prints `#!/bin/bash`, so it is a script and not an error page.
4. The installer starts and asks for the sudo password (the asterisks are covered).

**Why it matters.** This is the method: test connectivity, test the download, check what exists, and verify the file's first line before running it with `sudo`.

---

### Screenshot 27: The installation begins

![Screenshot 27](../screenshots/27-_here_the_installation_begin_after_fixing_the_problem.PNG)

**What it shows.** The installer starts at 22:54 (Wazuh 4.14.11, logging to `/var/log/wazuh-install.log`). It checks the hardware, adds the Wazuh repository, creates a private certificate authority with a certificate for each component, and starts with the indexer. It announces the web interface on port 443, which is why the forwarding rule in screenshot 32 targets guest port 443.

**Why it matters.** The internal certificate authority lets the components trust each other, and it explains the dashboard's "Not Secure" warning in screenshot 33.

---

### Screenshot 28: The installation finishes

![Screenshot 28](../screenshots/28-_finish_installing_wazuh.PNG)

**What it shows.** The log finishing at **23:28:05**, about 34 minutes after the start. The indexer, manager, Filebeat and dashboard installed and started in that order. The summary prints the `admin` password once (covered).

**Why it matters.** This is the proof that the full stack installed. Installers print generated secrets only once, so save them straight away.

---

## Part I: Verifying the services (screenshots 29-30)

### Screenshot 29: Service status

![Screenshot 29](../screenshots/29-_using_sudo_systemctl_status_wazuh-manager_wazuh-indexer_wazuh-dashboard_filebeat_--no-pager_grep_to_check_wazuh_status.PNG)

**What it shows.** `systemctl status` for the Wazuh services. The dashboard and Filebeat are **enabled** and **active (running)**. The indexer and manager blocks are scrolled out of view, so for them the evidence is the installer log in screenshot 28.

**Why it matters.** Check the services after installing, and don't trust the success message. In production, "service down" on a SIEM component is itself an alert.

---

### Screenshot 30: Starting Wazuh at boot

![Screenshot 30](../screenshots/30-_making_the_wazuh_system_start_whenever_I_boot_my_VM.PNG)

**Command shown:** `sudo systemctl enable wazuh-indexer wazuh-manager filebeat wazuh-dashboard`

**What it shows.** The command that makes all four services start at boot.

**Why it matters.** My VM is powered off between sessions. A SIEM that stays down after a restart is a blind spot.

---

## Part J: Reaching the dashboard from Windows (screenshots 31-33)

### Screenshot 31: Opening the port-forwarding settings

![Screenshot 31](../screenshots/31-_adding_port_forwarding_rules_so_connections_are_stablished_successfully.PNG)

**What it shows.** Network settings, Adapter 1 (NAT), with the **Port Forwarding** button. A ping from Windows to the VM's host-only address had failed, so I used port forwarding instead.

**Why it matters.** When one path fails, find another. One forwarded port is a narrower opening than a whole network segment.

---

### Screenshot 32: The forwarding rule

![Screenshot 32](../screenshots/32-_this_rule_enables_me_to_open_the_wazuh_dashboard_in_my_browser.PNG)

**What it shows.** One rule: TCP, host port **8443** to guest port **443**, with the host IP blank.

**Why it matters.** A blank host IP listens on all of the host's addresses, so another device on my network could reach the dashboard. `127.0.0.1` would limit it to this PC. I haven't changed it yet.

---

### Screenshot 33: The dashboard login page

![Screenshot 33](../screenshots/33-_now_wazuh_dashboard_is_launched_in_my_basic_browser_not_my_vms_using_port_forwarding_instead_of__host-only_route.PNG)

**What it shows.** The login page at `localhost:8443` in my Windows browser, with **Not Secure** in the address bar. That comes from the self-signed certificate, and the traffic is still encrypted. The path is:

```
Windows browser ──► localhost:8443 ──► VirtualBox NAT rule ──► VM 10.0.2.15:443 ──► Wazuh dashboard
```

**Why it matters.** This is the first end-to-end proof that the indexer, manager, Filebeat and dashboard all work together. In production this page would use a trusted certificate behind a VPN.

---

## Part K: Replacing the generated password (screenshots 34-37)

### Screenshot 34: The Reset password dialog

![Screenshot 34](../screenshots/34-_now_reseting_the_wazuh_password_that_it_gave_to_me_to_a_one_I_can_easly_use.PNG)

**What it shows.** The dashboard's "Reset password for admin" dialog and its policy: 8 or more characters with an uppercase letter, a lowercase letter, a digit and a symbol. The Overview behind it shows no agents yet.

**Why it matters.** The generated password is secure but impractical. The empty Overview is the "before" picture for chapter 3.

---

### Screenshot 35: "Resource 'admin' is reserved"

![Screenshot 35](../screenshots/35-_an_errorn_accures_I_acn_t_change_the_password_through_the_browser_so_I_need_to_change_it_throuhg_wazuh_server_terminal.PNG)

**What it shows.** The reset fails with `{"status":"FORBIDDEN","message":"Resource 'admin' is reserved."}`. The indexer makes built-in accounts read-only through the dashboard, so the password has to be changed on the server.

**Why it matters.** Protected built-in accounts are a security control. Read the error, then take the supported route.

---

### Screenshot 36: Downloading the password tool

![Screenshot 36](../screenshots/36-_CH~1.PNG)

**Commands shown:** `curl -fLO https://packages.wazuh.com/4.14/wazuh-passwords-tool.sh`, `sudo bash wazuh-passwords-tool.sh -u admin -p '<password>'`

**What it shows.** Downloading Wazuh's password tool (`curl -fLO` is the correct form of the flag I mistyped in 22) and starting it with `-u admin -p '<password>'` (covered).

**Why it matters.** The vendor tool changes credentials the supported way and keeps the stack consistent. A password on the command line ends up in the shell history, which is fine in a lab but not on a shared system.

---

### Screenshot 37: Password changed successfully

![Screenshot 37](../screenshots/37-_password_changes_successfully.PNG)

**What it shows.** The tool first rejects a password (8 to 64 characters, upper and lower case, a digit and one of `.*+?-`), then accepts the second one. It updates the internal users, backs up the old file, updates Filebeat's keystore, and warns that other components may need the new password.

**Why it matters.** The Filebeat line is the important one: changing a password in a multi-component system can silently break a service that still uses the old one.

---

## Security notes

- The generated password (28) and the one I chose (37) were visible in the originals, which stay private. Treat the chosen one as exposed, and change it again before the lab holds anything real.
- `wazuh-install-files.tar` holds the generated passwords and certificates. Move it somewhere safe, or delete it.
- The forwarded port (32) listens on all host addresses. Restrict it to `127.0.0.1`, or remove it, since the host-only path works (chapter 3).

## Next

[Chapter 3](03-Windows-Endpoint-and-Wazuh-Agent.md) builds the Windows endpoint and enrolls the agent.
