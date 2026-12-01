# Environment Setup, Chapter 1: Building the Ubuntu Server Host for a Wazuh Home Lab

> **Environment setup, chapter 1 of 4.** Next: [Chapter 2, installing Wazuh](02-Wazuh-Installation-and-Dashboard-Access.md) · [Environment setup overview](../README.md)

This document walks through, screenshot by screenshot, how I built the virtual machine that hosts my Wazuh security monitoring server. It covers VM creation in VirtualBox, the first boot of Ubuntu Server, system updates, baseline inspection, and network configuration. Every screenshot is explained at three levels: what is visible, what is happening technically, and why it matters in a security operations (SOC) context. A dedicated section near the end lists the work that was done but is **not** visible in these screenshots, so that nothing in this write-up is overstated.

Screenshots 1 to 20 are covered here. Screenshots 21 to 37 (raising the VM resources, installing Wazuh, reaching the dashboard, and replacing the generated password) continue in [`02-Wazuh-Installation-and-Dashboard-Access.md`](02-Wazuh-Installation-and-Dashboard-Access.md).

> **Redaction note.** Screenshots in this repository were edited for publication. Passwords, machine identifiers, MAC addresses, MAC-derived IPv6 interface IDs, one address from my real network, and an unrelated VirtualBox notification panel were covered with solid bars. Blue frames and numbered badges are annotations I added; the captions below each image are in a strip added under the original capture. See [`Redaction-Log.md`](Redaction-Log.md). The untouched originals are kept privately and are not part of this repository.

---

## Contents

1. [Project background](#project-background)
2. [Lab environment summary](#lab-environment-summary)
3. [Part A: Creating the virtual machine (screenshots 1-5)](#part-a-creating-the-virtual-machine-screenshots-1-5)
4. [Part B: First boot and login (screenshots 6-8)](#part-b-first-boot-and-login-screenshots-6-8)
5. [Part C: System updates (screenshots 9-11)](#part-c-system-updates-screenshots-9-11)
6. [Part D: Baseline inspection (screenshots 12-14)](#part-d-baseline-inspection-screenshots-12-14)
7. [Part E: Network configuration (screenshots 15-20)](#part-e-network-configuration-screenshots-15-20)
8. [Work done but not captured in screenshots 1-20](#work-done-but-not-captured-in-screenshots-1-20)
9. [Observations and open points](#observations-and-open-points)
10. [Command summary](#command-summary)
11. [Timeline from the screenshots](#timeline-from-the-screenshots)
12. [Project status and next stage](#project-status-and-next-stage)

---

## Project background

**What Wazuh is.** Wazuh is an open-source security monitoring platform that combines endpoint detection, log analysis, file integrity monitoring, vulnerability detection, and compliance checks. It works with a small set of cooperating components:

- **Wazuh agents** run on monitored endpoints (servers, workstations) and collect events such as logs, file changes, and process activity.
- The **Wazuh server** (also called the manager) receives that data from agents, decodes it, and applies detection rules to generate alerts.
- The **Wazuh indexer** stores and indexes alerts so they can be searched quickly. It is based on OpenSearch.
- The **Wazuh dashboard** is the web interface used to browse alerts, agents, and dashboards.
- **Filebeat** forwards alerts from the server to the indexer.

In an all-in-one deployment, the indexer, server, Filebeat, and dashboard all run on one machine. That machine is what this stage builds.

**Why a virtual lab.** A SOC analyst needs a safe place to generate security events, break things, and observe the results without touching a production system. VirtualBox lets me run isolated virtual machines on a single Windows PC, take snapshots, and control exactly how those machines are networked.

**Goal of this chapter.** Create a clean, updated, correctly networked Ubuntu Server VM that is ready to host Wazuh. The rest of the environment setup (the Wazuh installation and the Windows endpoint, in chapters 2 and 3) depends on this foundation.

## Lab environment summary

| Item | Value (as shown in the screenshots) |
|---|---|
| Hypervisor | Oracle VirtualBox on a Windows host |
| Guest OS | Ubuntu Server 26.04.1 LTS (codename `resolute`), kernel 7.0.0-44-generic, x86_64 |
| VM name | `Ubuntu Server` at creation, shown as `ubuntu` from screenshot 8 onward |
| Initial resources | 2048 MB RAM, 2 vCPUs (RAM was increased later, see below) |
| Virtual disk | 50.73 GB VDI, dynamically allocated, stored on the host's D: drive |
| Adapter 1 | NAT, Intel PRO/1000 MT Desktop; guest address 10.0.2.15 |
| Adapter 2 | Host-only, Intel PRO/1000 MT Desktop; guest address 192.168.56.102 |
| Installation method | VirtualBox unattended installation from the Ubuntu Server live ISO |

---

## Part A: Creating the virtual machine (screenshots 1-5)

### Screenshot 1: VirtualBox Manager start page

![VirtualBox Manager start page](../screenshots/1-_Vbox_UI.PNG)

**What you are looking at.** This is the VirtualBox Manager window on the Windows host, showing the "Get started" page. No virtual machines are listed, which is why the window offers links to create or open a VM instead of showing machine details. The toolbar at the top offers New, Open, Preferences, Import, and Export. The panel on the right is VirtualBox's notification area; its content was covered during redaction because it was stale and unrelated to this lab.

**What is happening technically.** VirtualBox is a type-2 hypervisor: it runs as an ordinary application on the host operating system and uses the processor's hardware virtualization extensions (Intel VT-x or AMD-V) to run complete guest operating systems in isolated virtual machines. Clicking **New** starts a wizard that collects the VM's name, installation media, hardware, and disk. Everything the wizard asks is stored in a machine definition file, so the VM can be modified or cloned later.

**Why it matters.** A home lab built on a hypervisor gives a SOC analyst repeatable, disposable infrastructure. Servers can be rebuilt from scratch, snapshots can undo mistakes, and malicious or noisy activity stays contained on virtual networks. Starting from a clean manager window also makes the later documentation unambiguous: everything shown afterward was built for this project.

---

### Screenshot 2: Naming the VM and choosing the installation ISO

![New VM wizard, name and ISO](../screenshots/2-_choosing_ubuntu_iso_file_amd_naming_vm.PNG)

**What you are looking at.** The first page of the New Virtual Machine wizard. The VM is named `Ubuntu Server`, its configuration folder is on the host's C: drive, and the ISO image field points to `ubuntu-26.04.1-live-server-amd64.iso` on the D: drive. The OS Edition, OS, OS Distribution, and OS Version fields are greyed out. The OS Version reads "Ubuntu 25.04 (Plucky Puffin) (64-bit)" even though the ISO is 26.04.1. **Proceed with Unattended Installation** is checked, and the heading for the unattended-install section carries a warning icon.

**What is happening technically.** When an ISO is selected, VirtualBox inspects it and fills in the guest operating system type automatically, which is why those fields are locked. The version label shown is VirtualBox's best match from its own list of known releases; it is a label used to select sensible virtual hardware defaults and has no effect on what actually gets installed. The ISO is the Ubuntu **Server** "live" installer for 64-bit (amd64) processors. The unattended-installation option tells VirtualBox to answer the installer's questions itself (user account, host name, locale, disk layout) instead of waiting for someone to click through them. I read the warning icon as the wizard indicating that section still needed values at that moment; it is cleared once the credentials are filled in on the next screen, although I did not capture that transition.

**Why it matters.** I chose the Server edition deliberately. It has no desktop environment, so it uses less memory and disk and exposes a smaller attack surface, which is the right profile for a security monitoring server that is administered through a terminal and a browser dashboard. Automating the installation also makes the build reproducible, a habit that carries over into real-world infrastructure work.

---

### Screenshot 3: Unattended installation account settings

![Unattended install settings](../screenshots/3-_setting_host_name_and_password.PNG)

**What you are looking at.** The "Set up unattended guest OS installation" section of the wizard. The user name is `vboxuser`. The password and confirmation fields are filled in but were covered for publication. The host name field reads `Ubuntuerver`, which appears to be a typing slip for "Ubuntu Server". The domain name is the VirtualBox default, `myguest.virtualbox.org`. **Install Guest Additions** and **Install in Background** are both unchecked. The Product Key field is greyed out because it only applies to Windows guests.

**What is happening technically.** These values are passed to the Ubuntu installer so that it can create the first administrative account and set the system's host name without human input. The host name and domain together form the machine's fully qualified name. Guest Additions is VirtualBox's optional software package for guests that adds features such as shared clipboard, shared folders, and automatic display resizing. I left it unchecked because a server accessed through a text console does not need those features, and skipping it avoids installing extra kernel modules on the future Wazuh host.

**Why it matters.** Account and host naming choices are the first security-relevant decisions on a new system: the first account is typically privileged, so it needs a strong password, and consistent host names make events easier to attribute once logs from several machines arrive in a SIEM. The values entered here were **not** the ones the running system ended up with: the installed system uses the account and host name `ubuntu` (screenshots 8 and 12). I changed these names afterward; the method is not captured in any screenshot (see the "not captured" section).

---

### Screenshot 4: Memory and CPU allocation

![Virtual hardware page](../screenshots/4-_giving_ram_and_cpu.PNG)

**What you are looking at.** The "Specify virtual hardware" section. **Base Memory** is set to 2048 MB on a slider that runs from 4 MB to 20480 MB, and **Number of CPUs** is 2 on a slider from 1 to 8. **Use EFI** is unchecked.

**What is happening technically.** The base memory is the RAM that VirtualBox reserves from the host for the guest while it runs. The coloured slider marks the safe range in green and the range that could starve the host in red. The vCPU count controls how many virtual processors the guest sees; VirtualBox schedules them on the host's physical cores. With EFI unchecked, VirtualBox presents a traditional BIOS to the guest rather than UEFI firmware.

**Why it matters.** This screenshot is the starting point of a later problem. 2048 MB is below what a Wazuh all-in-one installation needs: the indexer in particular is memory-hungry. Wazuh's quickstart recommends 4 vCPUs, 8 GiB of RAM, and 50 GB of storage for a small all-in-one deployment of up to 25 agents. I raised the memory to 8192 MB and the CPUs to 4 before installing, which screenshots 24 and 25 in the second document show. Sizing a monitoring platform properly is part of the job: an undersized SIEM silently drops or delays events, which is a detection gap.

---

### Screenshot 5: Virtual hard disk

![Virtual hard disk page](../screenshots/5-_setting_up_disk_configurations.PNG)

**What you are looking at.** The "Specify virtual hard disk" section with **Create a New Virtual Hard Disk** selected. The disk file is `Ubuntu Server.vdi` on the D: drive, the size slider is at 50.73 GB, the format is VDI (VirtualBox Disk Image), and **Pre-allocate Full Size** is unchecked.

**What is happening technically.** A VDI is VirtualBox's native disk container. Because pre-allocation is off, the file is *dynamically allocated*: it starts small and grows as the guest writes data, up to the 50.73 GB limit. The guest sees a full-size disk regardless. The VM's configuration folder is on C: (screenshot 2) while this disk file is on D:, so the two parts of the VM live on different host drives.

**Why it matters.** A Wazuh server accumulates data continuously: alerts, archives, and indexer shards all grow with the number of monitored endpoints and the retention period. A 50 GB disk is comfortable for a lab (screenshot 13 shows only 3.5 GB used right after the OS install). The trade-off of a dynamic disk is that the host must have free space available later, and that the file can grow but does not shrink on its own. Knowing where the data lives and how fast it grows is a basic capacity-planning skill for anyone operating a log platform.

---

## Part B: First boot and login (screenshots 6-8)

### Screenshot 6: The VM is created and powering up

![VM powering up](../screenshots/6-_ubuntu_vm_is_done_and_will_start_setting_up_now.PNG)

**What you are looking at.** VirtualBox Manager now lists a machine called `Ubuntu Server` with the status **Powered Off**. The Snapshots tab is open and shows only "Current State", which means no snapshots exist yet. A notification reads "Powering VM up... 0%". The toolbar shows Take, Delete, Restore, Properties, Clone, Settings, Discard, and Start. The lower part of the notification area was covered during redaction; the power-up notification was deliberately left visible as evidence that the VM was being started.

**What is happening technically.** After the wizard's Finish button, VirtualBox writes the machine definition, creates the VDI file, and attaches the ISO. Clicking Start launches the VM process, which is what the "Powering VM up" message shows. The Snapshots tab with a single "Current State" entry confirms there is no saved restore point.

**Why it matters, and what is not shown.** The first installation of Ubuntu happened automatically between creating the VM and this point; I describe screenshots 6 to 8 as me starting the VM again after that first installation had finished. The installer itself was not captured, so I do not describe what it displayed. The empty snapshot list is worth noting: a snapshot taken right after a clean, updated OS and network setup is a cheap safeguard, and it is part of the recommendations at the end of this document.

---

### Screenshot 7: Boot messages on the console

![Boot log](../screenshots/7-_ubuntu_is_booting_and_launching_now_for_the_first_time.PNG)

**What you are looking at.** The VM window titled "Ubuntu Server [Running]" displays the text-mode boot log. Each line with a green `[ OK ]` marks a service or target that started successfully. Visible units include the snap mount target, the local filesystem target, `finalrd`, `kdump-tools` (crash-dump support), `netplan-configure` (network configuration), `plymouth-read-write`, `systemd-tmpfiles-setup`, `ldconfig`, and `ufw` (the Uncomplicated Firewall). Two VirtualBox pop-ups about mouse integration and automatic keyboard capture overlap the right side. At the bottom right, the status bar shows the host key, **Right Ctrl**.

**What is happening technically.** Ubuntu uses systemd as its init system. During boot, systemd starts services in dependency order and prints a status for each. `netplan-configure` is the step that applies the network configuration written by the installer, which is what later gives the VM its IP address. The `ufw` entry shows that the firewall *service* was started; this screenshot does not show whether the firewall has any rules enabled. The VirtualBox pop-ups describe input handling: the VM window captures the keyboard and mouse when clicked, and the **Right Ctrl** key releases them back to Windows.

**Why it matters.** Reading boot output is a core troubleshooting skill. A boot with only `[ OK ]` lines is a quick sign the base system is healthy, and a `[FAILED]` line would be the first thing to investigate. For a security host, it also shows which services start automatically, which is relevant for attack-surface reviews. The Right Ctrl detail is a practical one: it is easy to feel "locked" inside a VM without knowing the release key.

---

### Screenshot 8: First login on the console

![First login](../screenshots/8-_ubuntu_ready_launched.PNG)

**What you are looking at.** The login prompt `ubuntu login:` and a successful login as `ubuntu`. The welcome banner reports Ubuntu 26.04.1 LTS with kernel 7.0.0-44-generic on x86_64. The "System information" block, stamped Fri Nov 27 07:36:57 PM UTC 2026, shows system load 1.82, 7.1% of 49.63 GB used on `/`, 14% memory usage, 0% swap, 120 processes, and no other logged-in users. It lists the IPv4 address **10.0.2.15** on `enp0s3`; the IPv6 interface ID was covered for publication. Below it, the system reports "51 updates can be applied immediately" and that Expanded Security Maintenance for Applications is not enabled.

**What is happening technically.** This text is the message of the day (MOTD), assembled at login by scripts that collect load, disk, memory, network, and update information. The kernel version and OS release confirm exactly what is running. The address 10.0.2.15 is the standard address VirtualBox's built-in DHCP service hands to the first NAT adapter, so it confirms the VM obtained a network configuration automatically. The interface name `enp0s3` follows Linux predictable naming: `en` for Ethernet, `p0` for PCI bus 0, `s3` for slot 3. ESM is part of Ubuntu Pro, a subscription service; its "not enabled" message is informational.

**Why it matters.** This login page works as a first system baseline. Recording the OS version, kernel, disk and memory use, and IP address at the start of a project gives a reference point for later comparison, which is how analysts notice something has changed. The "51 updates" line is the practical trigger for the next three screenshots: a security monitoring server should be fully patched before it is put to work.

---

## Part C: System updates (screenshots 9-11)

### Screenshot 9: Refreshing the package index

![apt update](../screenshots/9-_checking_for_system_updates.PNG)

**Command shown:** `sudo apt update`

**What you are looking at.** The command and its output. Four lines begin with `Hit:` and each refers to a repository for the `resolute` release: the security pocket (`security.ubuntu.com`), the base release, `resolute-updates`, and `resolute-backports` on a regional Ubuntu mirror. The final line says "51 packages can be upgraded. Run 'apt list --upgradable' to see them."

**What is happening technically.** `apt update` downloads the current list of available packages and versions from each repository configured in the system, and stores it in a local index. It does **not** install anything. `sudo` runs the command with administrator privileges, which is required to write to the system's package database. `Hit:` means the repository's index was checked and is already up to date, so no download was needed for it. The 51 figure is computed by comparing installed versions with the freshly read index. The fact that the index could be read at all also proves the VM could resolve host names and make outbound HTTP connections through the NAT adapter.

**Why it matters.** Updating before installing is a security baseline: many of the 51 pending packages are likely to include fixes, and a SIEM server is a high-value target because it holds logs from the whole environment. The security pocket in the list is Ubuntu's channel for security fixes, which is why it appears first. The result also gives a quick, low-effort proof of connectivity, which matters because the Wazuh installer later downloads its components from the internet.

---

### Screenshot 10: Starting the upgrade

![apt upgrade command](../screenshots/10-_applying_updaes_by_the_command_sudo_apt_upgrade.PNG)

**Command shown:** `sudo apt upgrade -y`

**What you are looking at.** The same screen as the previous screenshot with the next command typed and not yet executed (no output has appeared). The file name omits the `-y` flag, but the screenshot shows it.

**What is happening technically.** `apt upgrade` installs the newer versions of packages that are already installed. It will not remove packages or install new dependencies that require removals, which makes it the more conservative option compared with `apt full-upgrade`. The `-y` flag answers "yes" to the confirmation prompt, so the process runs without waiting for input. It is a convenience, with a trade-off: the person running it does not get to review the list of changes before they are applied.

**Why it matters.** Patch management is one of the most common findings in security assessments, and the discipline of running updates in a controlled order (refresh the index, review the count, then apply) is the same at any scale. Knowing what flags like `-y` do is also important because running automated, unreviewed changes on production systems is a risk that should be a deliberate choice rather than a habit.

---

### Screenshot 11: Upgrade in progress

![Upgrade progress](../screenshots/11-_upgrading_process_running.PNG)

**What you are looking at.** The final stretch of the upgrade, with the progress bar at 99%. The scrolling output shows dpkg configuring packages: `systemd-resolved`, `snapd`, `vim`, `python3-apt`, `ubuntu-pro-client`, `open-iscsi`, `netplan.io`, `ubuntu-drivers-common`, and the `ubuntu-server` family of meta-packages. Several "Processing triggers" lines follow, and the last visible action is `update-initramfs: Generating /boot/initrd.img-7.0.0-44-generic`. At the top, GRUB reports that it is adding a boot menu entry for UEFI Firmware Settings. A few `snapd` lines are cut off at the right edge.

**What is happening technically.** Packages go through two phases: unpacking the new files, then "Setting up", which runs each package's configuration scripts. Triggers are post-install hooks that refresh shared data such as manual-page indexes or MIME databases. The line "Installing new version of config file /etc/systemd/resolved.conf" means the package shipped a new default for a configuration file that had not been customised, so it was replaced without asking. The initramfs is the small temporary filesystem the kernel uses during early boot; it is regenerated here for the kernel version already in use, which can happen when an upgraded package ships boot-time hooks. The `snapd` lines about units being "disabled or a static unit not running" are normal informational messages.

**Why it matters.** This screenshot shows how much happens behind a single command, and that the upgrade touched components central to system trust: the network resolver, the package system, and boot files. Watching for errors during such steps is useful, and the clean end of the output gives confidence in the result; screenshot 18 later confirms "0 updates can be applied immediately".

**Open point.** The GRUB line about UEFI firmware settings might suggest UEFI boot, while screenshot 4 shows "Use EFI" unchecked, and `df -h` in screenshot 13 shows no `/boot/efi` mount, which points toward a BIOS boot. Screenshot 24 in the second document settles it: the VM's Motherboard settings show UEFI unticked and a boot order labelled "BIOS only", so the VM boots in BIOS mode. The GRUB message is just a boot-menu entry and does not change that.

---

## Part D: Baseline inspection (screenshots 12-14)

### Screenshot 12: Identity, release, and interfaces

![hostnamectl, lsb_release, ip](../screenshots/12-_checking_details_with_the_command_hostnamectl_and_lsb-release_-a_and_ip_-br_a.PNG)

**Commands shown:** `hostnamectl`, `lsb_release -a`, `ip -br a`

**What you are looking at.** Three commands run in sequence. `hostnamectl` reports the static host name `ubuntu`, icon name `computer-vm`, chassis `vm`, virtualization `oracle`, operating system Ubuntu 26.04.1 LTS, kernel Linux 7.0.0-44-generic, architecture x86-64, hardware vendor innotek GmbH, hardware model VirtualBox, and a firmware date of 2006-12-01. The Machine ID and Boot ID values were covered for publication. `lsb_release -a` prints the distributor ID (Ubuntu), the description (Ubuntu 26.04.1 LTS), the release number (26.04), and the codename (`resolute`), preceded by the message "No LSB modules are available." `ip -br a` lists two interfaces: `lo` and `enp0s3`, with 10.0.2.15/24 on the latter.

**What is happening technically.** `hostnamectl` queries the systemd host-name service and prints identity and platform data. The "oracle" virtualization value and the VirtualBox hardware model are how the OS recognises that it is running inside a VM; the odd firmware age of almost twenty years just reflects the emulated BIOS date VirtualBox presents. `lsb_release -a` reads the distribution's release information; "No LSB modules" refers to optional Linux Standard Base compliance packages that are simply not installed, so it is not an error. In `ip -br a`, the `-br` flag selects the brief, one-line-per-interface format, `a` is short for `address`, and `UNKNOWN` for `lo` is normal for the loopback device. At this stage only one real network interface exists, because the second adapter had not yet been added.

**Why it matters.** Collecting system facts and recording them is basic asset inventory, and incident responders rely on exactly this information to know what they are dealing with. The Machine ID is a unique identifier that tools and logs can use to track a host, so it is treated as sensitive in a public write-up. The host name `ubuntu` here also confirms that the name I entered in the wizard (screenshot 3) was changed.

---

### Screenshot 13: Resource check with chained commands

![Chained resource commands](../screenshots/13-_using_nproc_free_-h_df_-h_commands.PNG)

**Command shown:** `nproc | free -h | df -h`

**What you are looking at.** Only a disk-usage table appears. The root filesystem `/dev/sda2` is 50 GB with 3.5 GB used, 44 GB available (8%), mounted on `/`. Other rows are memory-backed `tmpfs` filesystems (`/run`, `/dev/shm`, `/tmp`, `/run/user/1000`) and small systemd credential mounts.

**What is happening technically.** The three commands were joined with the pipe character `|`, which connects the *output* of one command to the *input* of the next. `nproc` (CPU count) and `free -h` (memory usage in human-readable units) do not read from standard input, so their output was discarded as it passed along the chain, and only the last command, `df -h` (filesystem usage in human-readable units), printed anything. That means this screenshot does **not** show the CPU count or memory figures. To print all three, the commands would be separated with semicolons (`nproc; free -h; df -h`). What the screenshot does support: the 50 GB root partition matches the VDI created in screenshot 5, and `/run/user/1000` is the runtime directory of user ID 1000, the first regular account. One more inference: `tmpfs` volumes default to half of the system's RAM, so the 822 MB shown for `/dev/shm` and `/tmp` is consistent with roughly 1.6 GB of usable memory on this VM, in line with the 2048 MB allocation. Screenshot 22 in the second document confirms it: `free -h` reports 1.6 GiB of total memory.

**Why it matters.** Knowing how pipes work matters because misreading command chains leads to wrong conclusions, and I am documenting the mistake openly instead of hiding it. The check itself shows the capacity of the host before installing Wazuh: 44 GB free is plenty, but the memory figures are what would have flagged the RAM shortfall. Resource baselines are a routine part of preparing any log-collection server.

---

### Screenshot 14: Time synchronisation, then shutdown

![timedatectl and shutdown](../screenshots/14-_command_timedatectl_then_shutdown_to_configure_VM_networking_-_i_forgot__now__firstly_then_fix_it.PNG)

**Commands shown:** `timedatectl`, `shutdown`, `shutdown now`

**What you are looking at.** `timedatectl` reports Local time, Universal time, and RTC time of Fri 2026-11-27 around 19:57 UTC, with the time zone `Etc/UTC (UTC, +0000)`, **System clock synchronized: yes**, **NTP service: active**, and **RTC in local TZ: no**. Next, `shutdown` prints "Shutdown scheduled for Fri 2026-11-27 20:02:46 UTC, use 'shutdown -c' to cancel." Finally, `shutdown now` has been typed, and no output is shown after it. The file name records the reason: I had forgotten to configure the VM's networking first and needed to power the machine off to fix that.

**What is happening technically.** `timedatectl` is the systemd interface for system time. Synchronised and active NTP means the clock is being kept correct automatically by a network time service, and "RTC in local TZ: no" means the hardware clock holds UTC, the recommended setting on Linux. A plain `shutdown` with no time argument schedules a shutdown after a short default delay and prints the target time; I did not verify the exact delay from this capture. It can be cancelled with `shutdown -c`. `shutdown now` replaces that plan with an immediate shutdown. The result of the second command is not shown in the screenshot. Powering the VM off was necessary because VirtualBox only lets you enable an additional network adapter while the VM is not running.

**Why it matters.** Accurate, consistent time is foundational for a SIEM. Alerts from different machines are only meaningful in a single timeline if their clocks agree, and timestamps are central to incident reconstruction and to correlating Windows endpoint events with the Wazuh server later in this project. Using UTC across the lab avoids time-zone ambiguity when logs from different systems are compared.

---

## Part E: Network configuration (screenshots 15-20)

### Screenshot 15: Back in VirtualBox Manager, opening Settings

![VirtualBox Manager, VM powered off](../screenshots/15-_back_to_vbox_-_right_click_on_the_machine_then_settings.PNG)

**What you are looking at.** VirtualBox Manager with the VM, now named `ubuntu`, shown as **Powered Off** with only "Current State" in the Snapshots tab. The **Settings** button is highlighted. As in earlier Manager screenshots, the notification area on the right was covered.

**What is happening technically.** The Settings dialog edits the VM's configuration, and several categories, including network adapters, can only be changed when the machine is powered off, which is why the shutdown in screenshot 14 came first. Clicking this button, or right-clicking the VM and choosing Settings as the file name describes, opens that dialog.

**Why it matters.** The VM is listed here as `ubuntu`, while screenshot 6 listed it as `Ubuntu Server`. I renamed the VM at some point between the two; the exact moment and method were not captured. Keeping track of such changes matters for documentation accuracy, since a reader comparing screenshots would otherwise suspect two different machines.

---

### Screenshot 16: Adapter 1, NAT

![Adapter 1 settings](../screenshots/16-_in_settings_we_go_to_network_and_the_adapter_1_settings_should_be_like_this.PNG)

**What you are looking at.** The Network section of the VM's settings, Adapter 1 tab. **Enable Network Adapter** is ticked and **Attached to** is **NAT**. The adapter type is Intel PRO/1000 MT Desktop (82540EM), and **Virtual Cable Connected** is ticked. The MAC address was covered for publication. A **Port Forwarding** button is visible under the Advanced area, but its rules window is not opened in this screenshot.

**What is happening technically.** In NAT mode, VirtualBox behaves like a small home router placed between the VM and the host's network. It gives the guest a private address (10.0.2.15 by default, as seen in screenshot 8), a gateway (10.0.2.2), and DNS, and it translates the guest's outbound traffic so it appears to come from the host. The reverse does not hold: connections *from* the host or outside *into* the guest are blocked unless a port forwarding rule maps a host port to a guest port. The adapter type is an emulated Intel network card that Linux supports out of the box. The MAC address is the adapter's hardware identifier, and the guest's IPv6 interface ID is derived from it, which is why that part was redacted too.

**Why it matters.** NAT gives the Wazuh host what it needs first: internet access for downloading packages and installers, with no exposure of the VM to other networks. The cost is that the host cannot browse to the Wazuh dashboard through this adapter without help. Port forwarding on this same adapter is the method I later used to reach the dashboard (screenshots 31 and 32 in the second document). Understanding which direction of traffic each network mode allows is essential when designing monitoring labs and, in real environments, when reasoning about segmentation.

---

### Screenshot 17: Adapter 2, Host-only

![Adapter 2 settings](../screenshots/17-_adapter_2_setting_should_be_like_this_-_i_did_that_in_the_adapter2_tap_next_to_adapter_1_tab.PNG)

**What you are looking at.** The Adapter 2 tab, enabled, **Attached to: Host-only Adapter**, with the name "VirtualBox Host-Only Ethernet Adapter". The adapter type is again Intel PRO/1000 MT Desktop, **Promiscuous Mode** is set to **Deny**, and the cable is connected. The MAC address was covered for publication.

**What is happening technically.** A host-only network is a private virtual network that connects the VMs and the host computer, and nothing else. It has no route to the internet. "Name" selects which of the host's virtual host-only networks to join; VirtualBox creates that virtual network card on the Windows host. Promiscuous mode "Deny" means the adapter only receives traffic addressed to it, which is the safe default. VirtualBox typically runs a DHCP service on the default host-only network, using the range 192.168.56.0/24.

**Why it matters.** This is the segment I planned for talking to other lab machines. The Windows VM that will run the Wazuh agent is meant to reach the server on a private network like this one. The Wazuh agent normally connects to the server on TCP port 1514 for events and 1515 for enrollment, and the server's API uses port 55000. A host-only network keeps that traffic contained inside the lab, a design choice that mirrors placing monitoring traffic in a management network in production. One caveat: although the adapter is configured here and the guest shows an address (screenshot 18), a ping from my Windows host to that address failed during later testing, so at this point I only describe this adapter as *configured*, not as a proven working path. (Later screenshots 45 to 53 in the third document show the address working from both the Windows VM and the Windows host.)

---

### Screenshot 18: Booting again and verifying the interfaces

![ip -br a with two interfaces](../screenshots/18-_launching_the_ubuntu_machine_again_to_check_for_the_updated_network_settings_by_the_command_ip_-br_a.PNG)

**Command shown:** `ip -br a`

**What you are looking at.** A fresh login, with the banner stamped Fri Nov 27 08:09:13 PM UTC 2026 and "0 updates can be applied immediately". The `ip -br a` output now lists three interfaces: `lo`, `enp0s3` (UP, 10.0.2.15/24, metric 100), and a **new `enp0s8`** (UP, **192.168.56.102/24**, metric 1024). The IPv6 columns were covered for publication.

**What is happening technically.** After the shutdown, the second adapter was enabled in VirtualBox, and on this boot Ubuntu detected the second network card and brought it up. It appears as `enp0s8`: the same naming scheme as before, now with PCI slot 8. The address 192.168.56.102 is within the host-only 192.168.56.0/24 network from screenshot 17. How the address was assigned is not shown; it is most likely VirtualBox's host-only DHCP service, but I did not verify that. The *metric* values decide which route Linux prefers when several could carry the same traffic: lower wins, so `enp0s3` is preferred. The login banner lists only the primary interface's addresses, which is why it still shows just 10.0.2.15. The "0 updates" line confirms the upgrade from screenshots 10 and 11 completed.

**Why it matters.** This is the moment the VM becomes a two-network host: one interface for internet access, one for the private lab segment. Verifying configuration changes with a read-only command, instead of assuming they worked, is the habit that prevents subtle faults later. A server with an interface that is not up, or on the wrong subnet, can run for weeks while silently receiving no data from its agents.

---

### Screenshot 19: Testing outbound connectivity

![ping to 8.8.8.8](../screenshots/19-_checking_connectivity_bu_ping_command.PNG)

**Command shown:** `ping -c 4 8.8.8.8`

**What you are looking at.** Four replies from 8.8.8.8, with round-trip times between about 41 and 56 ms and TTL 117. The summary reads "4 packets transmitted, 4 received, 0% packet loss", with an average of roughly 47.7 ms.

**What is happening technically.** `ping` sends ICMP echo requests and measures the replies. The flag `-c 4` stops after four packets, whereas ping on Linux otherwise runs until interrupted. The address 8.8.8.8 is Google's public DNS resolver, used as a convenient, reliable destination. Because the target is given as an IP address, this test checks *routing* to the internet and does not prove that DNS name resolution works; screenshot 9 already showed that independently, since apt resolved repository names. It also does not test whether the host or other VMs can reach this VM. The TTL of 117 means the packets crossed a number of routers on the way, which is normal for an internet destination.

**Why it matters.** Connectivity testing is layered troubleshooting: confirm the local interface, then the gateway, then the wider network, and then name resolution. A clean ping with 0% loss gives a good starting point before downloading the Wazuh installer. For an analyst, being precise about what a test does and does not prove is valuable: "the ping works" is a statement about routing, not about everything else.

---

### Screenshot 20: Reading the routing table

![ip route](../screenshots/20-_verifying_network_routing.PNG)

**Command shown:** `ip route`

**What you are looking at.** The kernel routing table, with one line per route:

- `default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100`: the default route.
- `10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100`: the directly attached NAT network.
- `10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100`: a specific route to the NAT gateway.
- `192.168.56.0/24 dev enp0s8 proto kernel scope link src 192.168.56.102 metric 1024`: the directly attached host-only network.
- One further DHCP-learned host route reached through the NAT gateway, whose address was covered for publication because it appears to belong to my real network.

**What is happening technically.** A routing table tells the system where to send each packet: traffic for a destination matching a specific route goes where that route says, and everything else uses the *default* route. Here the only default route points to 10.0.2.2, VirtualBox's NAT gateway, on `enp0s3`. The `enp0s8` interface has a route only for its own subnet and no default route, so it can talk to hosts in 192.168.56.0/24 and nothing else. `proto dhcp` marks routes learned from the DHCP server and `proto kernel` marks routes the kernel added automatically when an interface got its address.

**Why it matters.** This is a compact description of the lab's data paths: internet-bound traffic leaves through NAT, and traffic to lab machines stays on the host-only network. That is exactly the separation needed for the next stage, in which agent traffic should use the private network and package downloads should use NAT. Reading a routing table is also a frequent step in real investigations: unexpected routes, extra default routes, or traffic leaving through the wrong interface are all things a SOC analyst learns to notice.

---

## Work done but not captured in screenshots 1-20

The screenshots show only part of what was done. The items below are things I did, or that took place, that none of screenshots 1 to 20 show. I list them so that a reader does not assume the screenshots are a complete record.

**Before screenshot 1 (host preparation)**

- Installing VirtualBox on the Windows host. The Manager window is the evidence that it was installed, but not the installation itself.
- Downloading the Ubuntu Server 26.04.1 live ISO to the host's D: drive. Screenshot 2 shows the file path and nothing about the download.
- Hardware virtualization had to be available and enabled on the host for VirtualBox to run a 64-bit guest. This is a requirement and I did not capture how it was verified.
- The Host-only network named in screenshot 17 must already have existed on the host. I did not capture how it was created, so I do not say whether VirtualBox created it by default or I created it.

**Between screenshots 5 and 8 (installation)**

- Finishing the wizard created the VM, and the **automatic Ubuntu installation ran** inside it. This includes partitioning the 50 GB disk, installing the system, creating the first account and setting the host name. None of that was captured. I describe screenshots 6 to 8 as me starting the VM again after this first installation finished, as I did not capture the installer.

**Account, host, and VM name changes**

- The user name and host name entered in screenshot 3 (`vboxuser`, `Ubuntuerver`) are not what the running system uses (`ubuntu` and `ubuntu`, screenshots 8 and 12), and the VM was renamed from `Ubuntu Server` to `ubuntu` (screenshots 6 and 15). I did make those changes, but how I made them was not captured, so I do not describe a method.

**Between screenshots 11 and 12**

- The upgrade finished (screenshot 11 stops at 99%, with no final output), and the 51 updates were applied. The evidence for completion is the "0 updates can be applied immediately" line in screenshot 18.

**Between screenshots 14 and 18 (network change)**

- Confirming the shutdown completed. The result of `shutdown now` is not shown.
- Pressing OK in Settings to save each adapter, and starting the VM again. Screenshots 16 and 17 show the Settings tabs but not the confirmation or the restart.
- Logging in again, which screenshot 18 shows only in its result.

**After screenshot 20**

The resource change, the Wazuh installation, the port forward, and the password change are documented with their own screenshots in [`02-Wazuh-Installation-and-Dashboard-Access.md`](02-Wazuh-Installation-and-Dashboard-Access.md), together with a list of what is still not captured there. The Windows VM and the agent come after that, in the third document; Sysmon is still a future stage.

---

## Observations and open points

1. **Typo in the host name field (screenshot 3).** The value `Ubuntuerver` was entered and later replaced.
2. **Chained command output (screenshot 13).** Only `df -h` printed. CPU and memory figures from `nproc` and `free -h` are not part of the evidence.
3. **BIOS versus UEFI is resolved.** Screenshots 4 and 13 pointed toward BIOS and screenshot 11 hinted at UEFI; screenshot 24 (second document) shows UEFI unticked and a BIOS-only boot order.
4. **Host-only path was unproven at this point (resolved later).** The guest shows `enp0s8` with 192.168.56.102, but a ping from the Windows host failed. The documentation claims the adapter is configured, not that it works from the host. This is an open networking item for the agent stage, since the Windows VM must be able to reach the server on ports 1514 and 1515.
5. **No snapshot exists in this chapter.** Screenshots 6 and 15 show only "Current State".
6. **Window titles change.** The VM window is titled "Ubuntu Server [Running]" in screenshot 7 and "ubuntu [Running]" from screenshot 8, consistent with the rename.

## Command summary

| Command | Purpose | Screenshot |
|---|---|---|
| `sudo apt update` | Refresh the package index from the configured repositories | 9 |
| `sudo apt upgrade -y` | Install pending package updates without a confirmation prompt | 10 |
| `hostnamectl` | Show host name, OS, kernel, virtualization, and hardware model | 12 |
| `lsb_release -a` | Show distribution name, release number, and codename | 12 |
| `ip -br a` | List network interfaces and addresses in brief form | 12, 18 |
| `nproc \| free -h \| df -h` | Intended: CPU count, memory, disk; only `df -h` output appeared | 13 |
| `timedatectl` | Show time, time zone, and clock synchronisation status | 14 |
| `shutdown` | Schedule a shutdown after a short default delay | 14 |
| `shutdown now` | Power off immediately | 14 |
| `ping -c 4 8.8.8.8` | Send four ICMP echo requests to test outbound routing | 19 |
| `ip route` | Display the kernel routing table | 20 |

## Timeline from the screenshots

| Time (UTC, 27 Nov 2026) | Event | Screenshot |
|---|---|---|
| 19:36:57 | First login banner | 8 |
| 19:57:55 | `timedatectl`, shortly before the shutdown | 14 |
| 20:02:46 | Time the shutdown was scheduled for | 14 |
| 20:09:13 | Second login, after the network change | 18 |

## Project status and next stage

**Completed in this chapter:** an Ubuntu Server 26.04.1 LTS VM was created in VirtualBox, installed, booted, updated, inspected, and given two network adapters (NAT and host-only). Outbound connectivity and routing were verified from inside the guest.

**Continued in the second document:** Wazuh all-in-one installation, dashboard access through NAT port forwarding, and an admin password change.

**Update.** The Windows VM and the Wazuh agent were built later and are documented in [`03-Windows-Endpoint-and-Wazuh-Agent.md`](03-Windows-Endpoint-and-Wazuh-Agent.md), which also shows the host-only path working.

**Still open at the time of this document:**

- Installing and configuring Sysmon.
- Forwarding Windows events to Wazuh and confirming that they appear in the dashboard.
