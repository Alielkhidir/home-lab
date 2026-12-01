# Environment Setup, Chapter 1: Building the Ubuntu Server Host for a Wazuh Home Lab

> **Environment setup, chapter 1 of 4.** Next: [Chapter 2, installing Wazuh](02-Wazuh-Installation-and-Dashboard-Access.md) · [Environment setup overview](../README.md)

This chapter covers screenshots 1 to 20: building the Ubuntu Server VM that hosts Wazuh. Each screenshot has two parts: what it shows (with the technical detail) and why it matters in a SOC. Work that happened but is not visible is listed near the end, so nothing here is overstated. Chapter 2 continues with screenshots 21 to 37.

> **Redaction note.** Passwords, machine identifiers, MAC addresses, MAC-derived IPv6 IDs, one address from my real network, and an unrelated VirtualBox notification panel were covered with solid bars. Blue frames, numbered badges and the caption strips are my annotations. See [`Redaction-Log.md`](Redaction-Log.md). The untouched originals are kept privately.

---

## Background

Wazuh is an open-source security monitoring platform. Agents on endpoints send events to the Wazuh server, which applies detection rules. Filebeat forwards the alerts to the indexer, and the dashboard is the web interface. In an all-in-one deployment, everything except the agents runs on one machine, and that machine is what this chapter builds. A virtual lab gives a safe, isolated place to generate events, break things, and roll back.

**Goal:** a clean, updated, correctly networked Ubuntu Server VM ready for Wazuh. Versions, sizing and addresses are in the [environment table](../README.md#environment).

---

## Part A: Creating the virtual machine (screenshots 1-5)

### Screenshot 1: VirtualBox Manager start page

![VirtualBox Manager start page](../screenshots/1-_Vbox_UI.PNG)

**What it shows.** VirtualBox Manager on the Windows host, on the "Get started" page with no VMs. VirtualBox is a type-2 hypervisor: an ordinary application that uses the CPU's virtualization extensions (Intel VT-x or AMD-V) to run isolated guests. **New** starts the wizard. The notification panel on the right was covered because it was stale and unrelated.

**Why it matters.** A hypervisor gives repeatable, disposable infrastructure: rebuild, snapshot, and keep noisy or malicious activity contained. A clean manager window also shows that everything after it was built for this project.

---

### Screenshot 2: Naming the VM and choosing the installation ISO

![New VM wizard, name and ISO](../screenshots/2-_choosing_ubuntu_iso_file_amd_naming_vm.PNG)

**What it shows.** The first wizard page. The VM is named `Ubuntu Server`, its folder is on C:, and the ISO is `ubuntu-26.04.1-live-server-amd64.iso` on D:. The OS fields are greyed out and VirtualBox fills them in itself. The OS Version reads "Ubuntu 25.04 (Plucky Puffin) (64-bit)" although the ISO is 26.04.1; that is VirtualBox's closest match from its own list and only selects hardware defaults. **Proceed with Unattended Installation** is checked, so VirtualBox answers the installer's questions itself. The warning icon on that heading is, I read it, the wizard still needing credentials; it clears on the next screen, though I did not capture that.

**Why it matters.** I chose the Server edition on purpose. It has no desktop, so it uses less memory and disk and exposes a smaller attack surface, which fits a machine run from a terminal and a browser dashboard. The unattended install makes the build reproducible.

---

### Screenshot 3: Unattended installation account settings

![Unattended install settings](../screenshots/3-_setting_host_name_and_password.PNG)

**What it shows.** The user name is `vboxuser`, and the password fields are filled and covered. The host name reads `Ubuntuerver`, a typo for "Ubuntu Server". The domain is the default `myguest.virtualbox.org`. **Install Guest Additions** and **Install in Background** are unchecked, and Product Key is greyed out because it only applies to Windows. These values go to the Ubuntu installer to create the first admin account and set the host name. I skipped Guest Additions (shared clipboard, shared folders, display resizing) because a server used through a text console does not need them, and it avoids extra kernel modules.

**Why it matters.** The first account is privileged, so it needs a strong password, and consistent host names make events easier to attribute in a SIEM. These were not the final values: the running system uses `ubuntu` for both account and host name (screenshots 8 and 12). I changed them afterward, and the method is not captured.

---

### Screenshot 4: Memory and CPU allocation

![Virtual hardware page](../screenshots/4-_giving_ram_and_cpu.PNG)

**What it shows.** Base Memory 2048 MB (slider from 4 to 20480 MB), 2 CPUs (slider from 1 to 8), and **Use EFI** unchecked, so the guest gets a traditional BIOS. The coloured slider marks the range that is safe for the host.

**Why it matters.** This is the start of a later problem. 2048 MB is below what a Wazuh all-in-one installation needs; the quickstart recommends 4 vCPUs, 8 GiB of RAM and 50 GB of storage for up to 25 agents. I raised it to 8192 MB and 4 CPUs before installing (chapter 2, screenshots 24 and 25). An undersized SIEM silently drops or delays events, which is a detection gap.

---

### Screenshot 5: Virtual hard disk

![Virtual hard disk page](../screenshots/5-_setting_up_disk_configurations.PNG)

**What it shows.** A new disk, `Ubuntu Server.vdi` on D:, 50.73 GB, VDI format, with **Pre-allocate Full Size** unchecked. The disk is dynamically allocated: the file starts small and grows as the guest writes, up to the limit, while the guest sees the full size. The VM's configuration folder is on C: and its disk is on D:.

**Why it matters.** Wazuh data (alerts, archives, indexer shards) grows with the number of agents and the retention period. 50 GB is comfortable for a lab (screenshot 13 shows 3.5 GB used after the install). The trade-off is that the host needs free space later, and the file does not shrink on its own.

---

## Part B: First boot and login (screenshots 6-8)

### Screenshot 6: The VM is created and powering up

![VM powering up](../screenshots/6-_ubuntu_vm_is_done_and_will_start_setting_up_now.PNG)

**What it shows.** The Manager lists `Ubuntu Server` as **Powered Off**, and the Snapshots tab shows only "Current State", so no snapshot exists. A "Powering VM up... 0%" notification is left visible as evidence (the rest of the panel is covered). After **Finish**, VirtualBox writes the machine definition, creates the VDI and attaches the ISO; **Start** launches the VM. The automatic Ubuntu installation ran between the wizard and this point and was not captured, so I treat screenshots 6 to 8 as me starting the VM again after that first installation finished.

**Why it matters.** No snapshot exists yet, and none is taken anywhere in this chapter. A snapshot right after a clean, updated, networked system is a cheap safeguard.

---

### Screenshot 7: Boot messages on the console

![Boot log](../screenshots/7-_ubuntu_is_booting_and_launching_now_for_the_first_time.PNG)

**What it shows.** The text-mode boot log, with a green `[ OK ]` for each service that started: the snap mount target, local filesystem target, `finalrd`, `kdump-tools`, `netplan-configure`, `plymouth-read-write`, `systemd-tmpfiles-setup`, `ldconfig` and `ufw`. Two VirtualBox pop-ups about mouse integration and keyboard capture overlap the right side, and the status bar shows the host key, **Right Ctrl**, which releases the keyboard and mouse back to Windows. systemd starts services in dependency order; `netplan-configure` applies the network configuration written by the installer. The `ufw` line shows the firewall *service* started, not whether any rules are enabled.

**Why it matters.** Reading boot output is a basic troubleshooting skill: all `[ OK ]` is a quick health sign, and a `[FAILED]` line is the first thing to check. It also shows which services start automatically, which matters in attack-surface reviews.

---

### Screenshot 8: First login on the console

![First login](../screenshots/8-_ubuntu_ready_launched.PNG)

**What it shows.** A successful login as `ubuntu` at the `ubuntu login:` prompt. The banner reports Ubuntu 26.04.1 LTS, kernel 7.0.0-44-generic, x86_64. The system information is stamped Fri Nov 27 07:36:57 PM UTC 2026: load 1.82, 7.1% of 49.63 GB used on `/`, 14% memory, 0% swap, 120 processes, no other users. The IPv4 address is **10.0.2.15** on `enp0s3` (IPv6 ID covered). It also reports "51 updates can be applied immediately" and that Expanded Security Maintenance (part of Ubuntu Pro) is not enabled. This text is the message of the day, built at login. 10.0.2.15 is the address VirtualBox's NAT DHCP gives the first adapter, and `enp0s3` follows predictable naming: `en` Ethernet, `p0` PCI bus 0, `s3` slot 3.

**Why it matters.** This is the first system baseline (OS, kernel, disk, memory, IP), a reference for noticing change later. The "51 updates" line triggers the next step: a security monitoring server should be patched before it goes to work.

---

## Part C: System updates (screenshots 9-11)

### Screenshot 9: Refreshing the package index

![apt update](../screenshots/9-_checking_for_system_updates.PNG)

**Command shown:** `sudo apt update`

**What it shows.** Four `Hit:` lines for repositories of the `resolute` release (the security pocket on `security.ubuntu.com`, the base release, `resolute-updates`, and `resolute-backports` on a regional mirror), then "51 packages can be upgraded." `apt update` refreshes the local package index and installs nothing; `Hit:` means that index was already current. Reading it also proves the VM resolved names and made outbound HTTP connections through the NAT adapter.

**Why it matters.** Update before installing: a SIEM holds logs from the whole environment, so it is a high-value target. The security pocket is Ubuntu's channel for security fixes. The result also proves the connectivity the Wazuh installer will need.

---

### Screenshot 10: Starting the upgrade

![apt upgrade command](../screenshots/10-_applying_updaes_by_the_command_sudo_apt_upgrade.PNG)

**Command shown:** `sudo apt upgrade -y`

**What it shows.** The next command typed but not yet run (the file name omits `-y`, but the screenshot shows it). `apt upgrade` installs newer versions of installed packages and removes nothing, which is more conservative than `apt full-upgrade`. `-y` answers "yes" automatically, which is convenient, but you do not review the changes first.

**Why it matters.** Patch management is a common assessment finding. The order (refresh, review the count, apply) is the same at any scale, and unreviewed automated changes on production should be a deliberate choice.

---

### Screenshot 11: Upgrade in progress

![Upgrade progress](../screenshots/11-_upgrading_process_running.PNG)

**What it shows.** The progress bar at 99%. dpkg is configuring `systemd-resolved`, `snapd`, `vim`, `python3-apt`, `ubuntu-pro-client`, `open-iscsi`, `netplan.io`, `ubuntu-drivers-common` and the `ubuntu-server` meta-packages, followed by "Processing triggers" lines. The last action is `update-initramfs: Generating /boot/initrd.img-7.0.0-44-generic`, and GRUB reports adding a boot entry for UEFI Firmware Settings. A few `snapd` lines are cut off at the right edge. Packages are unpacked, then "Setting up" runs their scripts; triggers refresh shared data. "Installing new version of config file /etc/systemd/resolved.conf" means an uncustomised config was replaced. The initramfs is the small filesystem used in early boot. The `snapd` "disabled or static unit" lines are normal.

**Why it matters.** It shows how much one command touches (the resolver, the package system, boot files). The clean ending gives confidence, and screenshot 18 confirms "0 updates".

**Open point.** GRUB's UEFI line could suggest UEFI boot, but "Use EFI" is unchecked (screenshot 4), `df -h` shows no `/boot/efi` (13), and the VM settings in chapter 2 (screenshot 24) show a BIOS-only boot order. The VM boots in BIOS mode, and the GRUB line is just a menu entry.

---

## Part D: Baseline inspection (screenshots 12-14)

### Screenshot 12: Identity, release, and interfaces

![hostnamectl, lsb_release, ip](../screenshots/12-_checking_details_with_the_command_hostnamectl_and_lsb-release_-a_and_ip_-br_a.PNG)

**Commands shown:** `hostnamectl`, `lsb_release -a`, `ip -br a`

**What it shows.** `hostnamectl` reports host name `ubuntu`, icon `computer-vm`, chassis `vm`, virtualization `oracle`, Ubuntu 26.04.1 LTS, kernel 7.0.0-44-generic, x86-64, vendor innotek GmbH, model VirtualBox, and a firmware date of 2006-12-01 (VirtualBox's emulated BIOS date). The Machine ID and Boot ID are covered. `lsb_release -a` gives Ubuntu, 26.04.1 LTS, 26.04, codename `resolute`; "No LSB modules are available" means optional packages are not installed, not an error. `ip -br a` lists `lo` and `enp0s3` (10.0.2.15/24); `-br` is the brief format, `a` is `address`, and `UNKNOWN` is normal for loopback. Only one real interface exists yet.

**Why it matters.** Recording system facts is basic asset inventory, and incident responders rely on exactly this. The Machine ID is a unique identifier, so it is sensitive in a public write-up. The host name `ubuntu` confirms the name from screenshot 3 was changed.

---

### Screenshot 13: Resource check with chained commands

![Chained resource commands](../screenshots/13-_using_nproc_free_-h_df_-h_commands.PNG)

**Command shown:** `nproc | free -h | df -h`

**What it shows.** Only a disk table. `/dev/sda2` is 50 GB with 3.5 GB used and 44 GB available (8%) on `/`; the other rows are `tmpfs` mounts (`/run`, `/dev/shm`, `/tmp`, `/run/user/1000`) and small systemd credential mounts. **My mistake:** the pipe `|` connects one command's output to the next one's input, and `nproc` and `free -h` ignore input, so only `df -h` printed. This capture does not show CPU or memory; `nproc; free -h; df -h` (with semicolons) would. What it does support: the 50 GB root matches the VDI from screenshot 5, `/run/user/1000` is the first regular account, and `tmpfs` defaults to half of RAM, so 822 MB for `/dev/shm` and `/tmp` implies about 1.6 GB usable, consistent with 2048 MB. Chapter 2 (screenshot 22) confirms 1.6 GiB.

**Why it matters.** Misreading command chains leads to wrong conclusions, so I document the mistake. 44 GB free is plenty, but the memory figures are what would have flagged the RAM shortfall.

---

### Screenshot 14: Time synchronisation, then shutdown

![timedatectl and shutdown](../screenshots/14-_command_timedatectl_then_shutdown_to_configure_VM_networking_-_i_forgot__now__firstly_then_fix_it.PNG)

**Commands shown:** `timedatectl`, `shutdown`, `shutdown now`

**What it shows.** `timedatectl` reports local, UTC and RTC time of Fri 2026-11-27 about 19:57 UTC, zone `Etc/UTC (UTC, +0000)`, **System clock synchronized: yes**, **NTP service: active** and **RTC in local TZ: no** (the hardware clock holds UTC, which is recommended on Linux). `shutdown` prints "Shutdown scheduled for Fri 2026-11-27 20:02:46 UTC, use 'shutdown -c' to cancel." Then `shutdown now` is typed, with no output shown. **My mistake:** the file name says I forgot to configure networking first and had to power off. VirtualBox only lets you enable an extra adapter while the VM is off. A plain `shutdown` schedules the shutdown after a short default delay (I did not verify the exact delay), and `shutdown now` makes it immediate.

**Why it matters.** Accurate, consistent time is foundational for a SIEM: alerts from different machines
