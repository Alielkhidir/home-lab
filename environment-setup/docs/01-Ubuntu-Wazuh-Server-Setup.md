# Environment Setup, Chapter 1: Building the Ubuntu Server Host for a Wazuh Home Lab

> **Environment setup, chapter 1 of 4.** Next: [Chapter 2, installing Wazuh](02-Wazuh-Installation-and-Dashboard-Access.md) · [Environment setup overview](../README.md)

Screenshots 1 to 20: building the Ubuntu Server VM that will host Wazuh, with two network adapters. Versions, sizing and addresses are in the [environment table](../README.md#environment). Mistakes are left in.

> **Redaction note.** Passwords, machine identifiers, MAC addresses, MAC-derived IPv6 IDs, one address from my real network, and an unrelated VirtualBox notification panel were covered with solid bars. See [`Redaction-Log.md`](Redaction-Log.md). The originals are kept privately.

---

## Part A: Creating the virtual machine (screenshots 1-5)

### Screenshot 1: VirtualBox Manager start page

![VirtualBox Manager start page](../screenshots/1-_Vbox_UI.PNG)

**What it shows.** VirtualBox Manager on the Windows host, with no VMs yet. VirtualBox runs ordinary guests on top of the host using the CPU's virtualization support. The notification panel was covered because it was stale and unrelated.

**Why it matters.** A hypervisor gives disposable infrastructure: rebuild, snapshot, and keep noisy activity contained.

---

### Screenshot 2: Naming the VM and choosing the installation ISO

![New VM wizard, name and ISO](../screenshots/2-_choosing_ubuntu_iso_file_amd_naming_vm.PNG)

**What it shows.** The VM is named `Ubuntu Server`, and the ISO is `ubuntu-26.04.1-live-server-amd64.iso`. The OS Version reads "Ubuntu 25.04" although the ISO is 26.04.1; that is only VirtualBox's closest match and has no effect on what gets installed. **Proceed with Unattended Installation** is checked, so VirtualBox answers the installer's questions itself.

**Why it matters.** I chose the Server edition on purpose: no desktop, less memory and disk, and a smaller attack surface for a machine run from a terminal and a browser.

---

### Screenshot 3: Unattended installation account settings

![Unattended install settings](../screenshots/3-_setting_host_name_and_password.PNG)

**What it shows.** User `vboxuser` (password covered) and a host name that reads `Ubuntuerver`, **a typo** for "Ubuntu Server". **Install Guest Additions** is unchecked, because a server used through a text console doesn't need a shared clipboard or display resizing.

**Why it matters.** The first account is privileged, so it needs a strong password. These weren't the final values: the running system uses `ubuntu` for both account and host name (screenshots 8 and 12). I changed them afterwards, and the method isn't captured.

---

### Screenshot 4: Memory and CPU allocation

![Virtual hardware page](../screenshots/4-_giving_ram_and_cpu.PNG)

**What it shows.** 2048 MB of memory, 2 CPUs, and **Use EFI** unchecked, so the VM gets a traditional BIOS.

**Why it matters.** This is the start of a later problem. Wazuh's quickstart recommends 4 vCPUs, 8 GiB of RAM and 50 GB for up to 25 agents, so 2048 MB is too little. I raised it before installing (chapter 2, screenshots 24 and 25). An undersized SIEM silently drops or delays events.

---

### Screenshot 5: Virtual hard disk

![Virtual hard disk page](../screenshots/5-_setting_up_disk_configurations.PNG)

**What it shows.** A new 50.73 GB VDI disk on the D: drive, **not** pre-allocated, so the file starts small and grows as the guest writes.

**Why it matters.** Wazuh data grows with the number of agents and the retention period. 50 GB is comfortable for a lab (3.5 GB was used right after the install, screenshot 13). The file doesn't shrink on its own, so the host needs free space later.

---

## Part B: First boot and login (screenshots 6-8)

### Screenshot 6: The VM is created and powering up

![VM powering up](../screenshots/6-_ubuntu_vm_is_done_and_will_start_setting_up_now.PNG)

**What it shows.** `Ubuntu Server` is **Powered Off**, with no snapshots, and a "Powering VM up" notification. The automatic Ubuntu installation ran before this point and isn't captured, so I treat screenshots 6 to 8 as a restart after it finished.

**Why it matters.** No snapshot exists yet. A snapshot of a clean, updated, networked system is a cheap safeguard.

---

### Screenshot 7: Boot messages on the console

![Boot log](../screenshots/7-_ubuntu_is_booting_and_launching_now_for_the_first_time.PNG)

**What it shows.** The boot log, with a green `[ OK ]` for each service that started, including `netplan-configure` (applies the network settings) and `ufw` (the firewall service started, but this doesn't show whether it has any rules). The status bar shows **Right Ctrl**, the key that releases the mouse and keyboard from the VM.

**Why it matters.** A boot of all `[ OK ]` is a quick health check, and a `[FAILED]` line is the first thing to investigate.

---

### Screenshot 8: First login on the console

![First login](../screenshots/8-_ubuntu_ready_launched.PNG)

**What it shows.** A login as `ubuntu` on Ubuntu 26.04.1 LTS, kernel 7.0.0-44-generic, stamped Fri Nov 27 07:36:57 PM UTC 2026. It reports 7.1% of 49.63 GB used, 14% memory, no swap, the address **10.0.2.15** on `enp0s3` (the NAT network's default), and "51 updates can be applied immediately".

**Why it matters.** This is the first baseline (OS, kernel, disk, memory, IP) to compare against later. The 51 pending updates lead to the next step.

---

## Part C: System updates (screenshots 9-11)

### Screenshot 9: Refreshing the package index

![apt update](../screenshots/9-_checking_for_system_updates.PNG)

**Command shown:** `sudo apt update`

**What it shows.** Four repositories answer with `Hit:` (security, base, updates, backports), then "51 packages can be upgraded." `apt update` only refreshes the package list, and installs nothing. It also proves the VM can resolve names and reach the internet through NAT.

**Why it matters.** A SIEM holds logs from the whole environment, which makes it a high-value target, so update before installing anything.

---

### Screenshot 10: Starting the upgrade

![apt upgrade command](../screenshots/10-_applying_updaes_by_the_command_sudo_apt_upgrade.PNG)

**Command shown:** `sudo apt upgrade -y`

**What it shows.** The next command, typed but not yet run (the file name omits `-y`, but the screenshot shows it). `apt upgrade` installs newer versions of installed packages and removes nothing. `-y` answers "yes" automatically, so the changes aren't reviewed first.

**Why it matters.** Patch management: refresh, review the count, then apply. Unreviewed automated changes on production should be a deliberate choice.

---

### Screenshot 11: Upgrade in progress

![Upgrade progress](../screenshots/11-_upgrading_process_running.PNG)

**What it shows.** The upgrade at 99%, configuring packages such as `systemd-resolved`, `snapd`, `netplan.io` and `ubuntu-pro-client`, then regenerating the boot image. A line about adding a boot entry for UEFI firmware settings looks like UEFI boot, but it is only a GRUB menu entry: "Use EFI" is unchecked (screenshot 4), and the VM settings in chapter 2 (screenshot 24) show a BIOS-only boot order.

**Why it matters.** One command touched the resolver, the package system and the boot files. Screenshot 18 later confirms "0 updates".

---

## Part D: Baseline inspection (screenshots 12-14)

### Screenshot 12: Identity, release, and interfaces

![hostnamectl, lsb_release, ip](../screenshots/12-_checking_details_with_the_command_hostnamectl_and_lsb-release_-a_and_ip_-br_a.PNG)

**Commands shown:** `hostnamectl`, `lsb_release -a`, `ip -br a`

**What it shows.** The host name is `ubuntu`, the virtualization is `oracle` (VirtualBox), and the system is Ubuntu 26.04.1 LTS (codename `resolute`). The Machine ID and Boot ID are covered. Only one real network interface exists so far: `enp0s3` at 10.0.2.15.

**Why it matters.** Recording system facts is basic asset inventory. The Machine ID uniquely identifies a host, so it is sensitive in a public write-up.

---

### Screenshot 13: Resource check with chained commands

![Chained resource commands](../screenshots/13-_using_nproc_free_-h_df_-h_commands.PNG)

**Command shown:** `nproc | free -h | df -h`

**What it shows.** Only a disk table: the 50 GB root disk has 3.5 GB used and 44 GB free. **My mistake:** a pipe `|` feeds one command's output into the next, and `nproc` and `free -h` ignore input, so only `df -h` printed. Separating the commands with `;` would have shown all three. This capture shows no CPU or memory figures, and chapter 2 (screenshot 22) confirms 1.6 GiB.

**Why it matters.** Misreading a command chain leads to wrong conclusions, so the mistake stays in.

---

### Screenshot 14: Time synchronisation, then shutdown

![timedatectl and shutdown](../screenshots/14-_command_timedatectl_then_shutdown_to_configure_VM_networking_-_i_forgot__now__firstly_then_fix_it.PNG)

**Commands shown:** `timedatectl`, `shutdown`, `shutdown now`

**What it shows.** The time zone is UTC, **System clock synchronized: yes**, and the NTP service is active. A plain `shutdown` only scheduled a shutdown for 20:02:46, and `shutdown now` followed. **My mistake:** I had forgotten to set up the second network adapter first, and VirtualBox only lets you enable one while the VM is off.

**Why it matters.** A SIEM needs consistent time: alerts from different machines only form one timeline if their clocks agree. UTC everywhere avoids time-zone confusion.

---

## Part E: Network configuration (screenshots 15-20)

### Screenshot 15: Back in VirtualBox Manager, opening Settings

![VirtualBox Manager, VM powered off](../screenshots/15-_back_to_vbox_-_right_click_on_the_machine_then_settings.PNG)

**What it shows.** The VM, now named `ubuntu`, is **Powered Off**, and the **Settings** button is highlighted. It was `Ubuntu Server` in screenshot 6; I renamed it in between and didn't capture how.

**Why it matters.** Two names could look like two machines, so the rename is noted.

---

### Screenshot 16: Adapter 1, NAT

![Adapter 1 settings](../screenshots/16-_in_settings_we_go_to_network_and_the_adapter_1_settings_should_be_like_this.PNG)

**What it shows.** Adapter 1 is attached to **NAT**, with the MAC covered. NAT makes VirtualBox act as a small home router: the VM gets a private address (10.0.2.15) and internet access, while connections into it are blocked unless a port forward allows them.

**Why it matters.** NAT gives the server internet access for packages without exposing it. The cost is that the host can't reach the dashboard without a port forward, which I added later (chapter 2, screenshots 31 and 32).

---

### Screenshot 17: Adapter 2, Host-only

![Adapter 2 settings](../screenshots/17-_adapter_2_setting_should_be_like_this_-_i_did_that_in_the_adapter2_tap_next_to_adapter_1_tab.PNG)

**What it shows.** Adapter 2 is attached to **Host-only Adapter**, with promiscuous mode on **Deny** (only traffic addressed to the VM is received). A host-only network is a private virtual network between the VMs and the host, with no internet route.

**Why it matters.** This is the lab's private segment: the Windows agent will reach the server here on TCP 1514 (events) and 1515 (enrollment). At this point the adapter is only configured, not proven. A ping from my Windows host failed later, and chapter 3 (screenshots 45 to 53) shows it working.

---

### Screenshot 18: Booting again and verifying the interfaces

![ip -br a with two interfaces](../screenshots/18-_launching_the_ubuntu_machine_again_to_check_for_the_updated_network_settings_by_the_command_ip_-br_a.PNG)

**Command shown:** `ip -br a`

**What it shows.** A login at 08:09 PM UTC with "0 updates", so the upgrade finished. The new interface **`enp0s8`** is up at **192.168.56.102/24**, next to `enp0s3` at 10.0.2.15. How the address was assigned isn't shown; it is most likely the host-only DHCP.

**Why it matters.** The VM now has two networks: internet through NAT and a private lab segment. Checking with a read-only command beats assuming it worked.

---

### Screenshot 19: Testing outbound connectivity

![ping to 8.8.8.8](../screenshots/19-_checking_connectivity_bu_ping_command.PNG)

**Command shown:** `ping -c 4 8.8.8.8`

**What it shows.** Four replies at about 41 to 56 ms and 0% packet loss. `-c 4` stops after four packets. Because the target is an IP address, this proves routing only, and screenshot 9 already proved name resolution.

**Why it matters.** Be precise about what a test proves: "routing works", not "everything works".

---

### Screenshot 20: Reading the routing table

![ip route](../screenshots/20-_verifying_network_routing.PNG)

**Command shown:** `ip route`

**What it shows.** Four routes:

- `default via 10.0.2.2 dev enp0s3`: the only default route, through NAT.
- `10.0.2.0/24 dev enp0s3`: the NAT network.
- `10.0.2.2 dev enp0s3`: the NAT gateway.
- `192.168.56.0/24 dev enp0s8`: the host-only network, with no default route.

A fifth route, learned from DHCP, was covered because it appears to belong to my real network (an unverified inference). More specific routes win, and everything else uses the default.

**Why it matters.** This is a compact map of the lab's data paths: internet traffic leaves through NAT, and lab traffic stays on the host-only network. Unexpected routes or traffic through the wrong interface are things a SOC analyst learns to notice.

---

## Next

[Chapter 2](02-Wazuh-Installation-and-Dashboard-Access.md) raises the VM's resources and installs Wazuh.
