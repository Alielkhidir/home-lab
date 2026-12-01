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

##
