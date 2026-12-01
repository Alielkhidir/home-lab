# Environment Setup, Chapter 3: Building the Windows Endpoint and Connecting It to Wazuh

> **Environment setup, chapter 3 of 4.** Previous: [Chapter 2, installing Wazuh](02-Wazuh-Installation-and-Dashboard-Access.md) · Next: [Chapter 4, installing Sysmon](04-sysmon-installation.md) · [Environment setup overview](../README.md)

This document continues [`02-Wazuh-Installation-and-Dashboard-Access.md`](02-Wazuh-Installation-and-Dashboard-Access.md). The first two documents built the Wazuh server. This one covers screenshots 38 to 54: creating a Windows 11 Enterprise virtual machine, giving it a network path to the Wazuh server, installing the Wazuh agent on it, enrolling it with the server, and saving the state of both machines with snapshots.

The aim of this chapter is the first half of a full endpoint-monitoring loop: a monitored Windows endpoint that talks to a central server. The second half (Sysmon and the verification of Windows events in the dashboard) is **not** part of this document. Sysmon is installed in [chapter 4](04-sysmon-installation.md); its configuration and the verification are not done yet.

As in the earlier documents, each screenshot is explained at three levels (what is visible, what is happening technically, why it matters in a SOC), and the work that happened without being captured is listed in its own section.

> **Redaction note.** The screenshots in this chapter were edited for publication. The password fields (39), a MAC address (43), the IPv6 interface identifiers on both machines (44), a file label on the host's desktop (38 to 41), and my personal browser tabs and bookmarks (53) were covered with solid bars. Blue frames and numbered badges are annotations I added. See [`Redaction-Log.md`](Redaction-Log.md). The untouched originals are kept privately and are not published.

---

## Contents

1. [Part L: Creating the Windows VM (screenshots 38-42)](#part-l-creating-the-windows-vm-screenshots-38-42)
2. [Part M: Networking and the pre-enrollment check (screenshots 43-45)](#part-m-networking-and-the-pre-enrollment-check-screenshots-43-45)
3. [Part N: Deploying the agent (screenshots 46-52)](#part-n-deploying-the-agent-screenshots-46-52)
4. [Part O: Verification and snapshots (screenshots 53-54)](#part-o-verification-and-snapshots-screenshots-53-54)
5. [Work done but not captured in screenshots 38-54](#work-done-but-not-captured-in-screenshots-38-54)
6. [Observations and open points](#observations-and-open-points)
7. [Security notes](#security-notes)
8. [Timeline from the screenshots](#timeline-from-the-screenshots)
9. [Project status and next stage](#project-status-and-next-stage)

---

## Part L: Creating the Windows VM (screenshots 38-42)

### Screenshot 38: Naming the VM and choosing the Windows ISO

![Screenshot 38](../screenshots/38-_now_we_start_installing_the_windows_vm_-_picking_the_iso_and_set_configuarations.PNG)

**What you are looking at.** The first page of VirtualBox's New Virtual Machine wizard, opened over the VirtualBox Manager window on my Windows host. The VM is named `win-endpoint` and its folder is on the D: drive. The ISO field holds a Windows 11 Enterprise Evaluation image (the file name is cut off at the left but ends in `CLIENTENTERPRISEEVAL_OEMRET_x64FRE_en-us.iso`). VirtualBox has filled in **OS Edition: Windows 11 Enterprise Evaluation (10.0.26300.9457 / x64 / en-US)**, and the greyed-out OS and version fields show Microsoft Windows and "Windows 11 (64-bit)". **Proceed with Unattended Installation** is ticked, and the heading of the unattended-install section carries a warning icon. A file label on the host's desktop at the bottom was covered during redaction.

**What is happening technically.** When an ISO is selected, VirtualBox reads the image's metadata and identifies the edition and build, which is why those fields are filled and locked. The image is an **evaluation** build of Windows 11 Enterprise, the time-limited edition Microsoft distributes for testing; it needs no product key, and it is meant for trial use and not for production. The unattended option works as it did for Ubuntu: VirtualBox answers the installer's questions itself, so the installation runs without someone clicking through it. The VM name `win-endpoint` follows a sensible convention: it is short, lower-case, and describes the machine's role, and the agent name chosen later (`win-endpoint-agent`) builds on it.

**Why it matters.** The goal of this chapter is to monitor a realistic enterprise endpoint, and Windows is by far the most common platform that a SOC analyst has to watch. Choosing the Enterprise edition matches the kind of machine found in corporate environments. Naming machines by role from the start makes the later alerts easier to read: an alert for `win-endpoint-agent` tells me at once which asset it concerns.

---

### Screenshot 39: Unattended installation account settings

![Screenshot 39](../screenshots/39-_continueing_configurations.PNG)

**What you are looking at.** The "Set up unattended guest OS installation" section. The user name is `winuser`. The password and confirmation fields are filled in and were covered for publication. The host name is `win-endpoint`, the domain name is the VirtualBox default `myguest.virtualbox.org`, and the Product Key field is an empty template. **Install Guest Additions** is unticked.

**What is happening technically.** These values are injected into the Windows setup so that it can create the first local account and name the computer without input. The product key is empty because the evaluation edition does not require one. The host name `win-endpoint` becomes the Windows computer name, which matters later because the Wazuh agent uses the host name as its default agent name unless another is given (screenshot 48). Guest Additions is unchecked here, as it was for the Ubuntu VM, so the VM has no shared clipboard or automatic display resizing from VirtualBox at this point.

**Why it matters.** The first account on a Windows machine is an administrator, so its password protects the whole endpoint; I treat it as a secret and it is redacted. A distinct, descriptive host name also helps later correlation: Windows events carry the computer name, and so do the agent's alerts.

---

### Screenshot 40: Memory, CPUs, and UEFI

![Screenshot 40](../screenshots/40-_continueing_setting_up_the_vm_configurations.PNG)

**What you are looking at.** The "Specify virtual hardware" section: **Base Memory 8192 MB**, **4 CPUs**, and **Use EFI ticked**.

**What is happening technically.** The VM gets 8 GB of RAM and four virtual processors. Unlike the Ubuntu VM in screenshot 4, **UEFI is on**: Windows 11 is designed to start with UEFI firmware, and the older BIOS mode is not what it expects. (Windows 11 also asks for a TPM and Secure Boot; this wizard page shows only the UEFI choice, and I have not examined the other settings.)

**Why it matters, and a capacity note.** Windows 11's own minimums are far lower than 8 GB, so this is a generous allocation, which helps because the endpoint will later run Sysmon and the agent on top of the operating system. The cost is that two VMs now compete for the same host: the Ubuntu server has 8 GB and 4 CPUs as well (screenshots 24 and 25), so together they reserve 16 GB of RAM and eight virtual CPUs. The slider maximum of 20480 MB suggests the host has about 20 GB of memory, so little is left for the host itself while both VMs run. That is an inference from the slider, not something I measured. Capacity planning applies to a lab just as it does to production hardware.

---

### Screenshot 41: The virtual hard disk

![Screenshot 41](../screenshots/41-_disk_configurations.PNG)

**What you are looking at.** The "Specify virtual hard disk" section: a new disk file `win-endpoint.vdi` in `D:\VirtualBox VMs\win-endpoint\`, size **80.00 GB**, format VDI, and **Pre-allocate Full Size** unticked. The "Use an Existing Virtual Hard Disk File" option is greyed out, and the list behind it names `ubuntu.vdi (Normal, 50.73 GB)`, the Ubuntu server's disk.

**What is happening technically.** As with the Ubuntu VM, the disk is dynamically allocated: the file starts small and grows as Windows writes to it, up to 80 GB. Windows 11 documents a minimum of 64 GB of storage, so 80 GB leaves room for updates and Sysmon logs. The greyed-out existing-disk entry is a small piece of evidence that VirtualBox has the Ubuntu disk registered, and that I created a new disk and did not reuse it.

**Why it matters.** Both VM disks live on the same host drive, and both can grow, so the drive must have enough free space for the two of them (up to about 131 GB combined at their maximum sizes) plus snapshots, which are taken at the end of this stage. A disk that fills up silently is a common reason for a lab VM to hang or fail.

---

### Screenshot 42: Windows Setup starts

![Screenshot 42](../screenshots/42-_now_launching_the_windows_vm_after_fishing_vbox_configuarations.PNG)

**What you are looking at.** The VM window titled "win-endpoint [Running]". Inside it, a **Windows 11 Setup** dialog on a dark blue background says "We're getting a few things ready" with a spinner. A VirtualBox hint about mouse integration appears at the top right, the same one that appeared for the Ubuntu VM in screenshot 7.

**What is happening technically.** After the wizard's Finish, I started the VM. VirtualBox attached the ISO and booted from it, and the unattended installer began running the Windows setup. The spinner is the early preparation phase. Everything after this point (partitioning, copying files, restarts, and first sign-in) happens automatically and is not captured. The mouse-integration message tells me that once the guest is ready to share the pointer, the mouse can move freely between the VM window and the host.

**Why it matters.** This screenshot is the evidence that the Windows VM was created and started. Automating the installation is also practical for the future: if the endpoint is damaged by a test, I can rebuild an identical one without manual steps.

---

## Part M: Networking and the pre-enrollment check (screenshots 43-45)

### Screenshot 43: Adding a host-only adapter to the Windows VM

![Screenshot 43](../screenshots/43-_configuaring_windows_vm_networking_settings_before_installing_wazuh_agent_on_it.PNG)

**What you are looking at.** The VM's Settings dialog, Network section, **Adapter 2** tab: enabled, **Attached to: Host-only Adapter**, name "VirtualBox Host-Only Ethernet Adapter", adapter type Intel PRO/1000 MT Desktop, promiscuous mode Deny, cable connected. The MAC address was covered for publication.

**What is happening technically.** This mirrors the configuration of the Ubuntu server's second adapter (screenshot 17) and uses the **same host-only network name**, so both VMs are placed on the same private virtual network and can reach each other directly. The first adapter is a NAT adapter by default (it is not shown in this capture, but `ipconfig` in the next screenshot lists both interfaces). As before, VirtualBox only lets an adapter be enabled while the VM is powered off.

**Why it matters.** The agent has to reach the Wazuh server, and that requires a network path between the two machines. The host-only network keeps that traffic private to the lab: it never leaves the host and is not reachable from the internet. The NAT adapter on the same VM still provides the internet access needed to download the agent package later. Separating "management and telemetry traffic" from "internet traffic" is a basic network-design habit.

---

### Screenshot 44: Comparing the two VMs' addresses

![Screenshot 44](../screenshots/44-_now_checking_our_configuration_on_both_vms_and_they_appear_to_be_different_while_they_should_be_the_same.PNG)

**Command shown:** `ipconfig` (Windows PowerShell); `ip -br a` output on the Ubuntu VM

**What you are looking at.** Two VM windows side by side. On the right, the Windows VM's PowerShell shows the output of `ipconfig`:

- **Ethernet adapter Ethernet:** IPv4 address **10.0.2.15**, subnet mask 255.255.255.0, default gateway **10.0.2.2** (and the IPv6 address of the NAT router).
- **Ethernet adapter Ethernet 2:** IPv4 address **192.168.56.103**, subnet mask 255.255.255.0, and **no default gateway**.

On the left, the Ubuntu VM shows its `ip -br a` output: `enp0s3` at 10.0.2.15/24 and `enp0s8` at **192.168.56.102**/24. The IPv6 values on both machines were covered for publication.

**What is happening technically.** `ipconfig` is the Windows counterpart of `ip -br a`: it lists each adapter and its addresses. Reading the two windows together:

- The two **host-only addresses**, 192.168.56.102 (Ubuntu) and 192.168.56.103 (Windows), are in the same /24 network, so they can talk directly to each other.
- Both machines show the **same NAT address, 10.0.2.15**. That is normal and is not a conflict: VirtualBox gives each VM its own private NAT network, so every VM sees the same address and gateway. The two NAT adapters are isolated from one another, which is why the host-only adapters are needed for VM-to-VM traffic.
- The host-only adapter has no gateway, because that network has no route to the outside.

The file name of this screenshot records that the two machines' configurations looked different when I expected them to match. The capture does not show what I noticed, so I do not describe a problem here. What the capture does show is the consistent picture above.

**Why it matters.** Verifying both ends of a link before building on it saves time. The two facts a SOC engineer needs here are that the machines share a subnet (so they can communicate) and that the NAT and host-only roles are clearly separated. The identical NAT addresses are also a good example of something that looks wrong and is not: knowing how the virtual networking behaves prevents wasted troubleshooting.

---

### Screenshot 45: The server is running, and the dashboard is reachable from the Windows VM

![Screenshot 45](../screenshots/45-NOW_1.PNG)

**What you are looking at.** On the left, the Ubuntu server shows service status output (in a pager, with "lines 1-49" at the bottom):

- **wazuh-manager.service:** loaded, **enabled**, **active (running)** since Sat 2026-11-28 20:33:34 UTC, "13min ago", with 235 tasks and 2.1 GB of memory. The list of processes under the service shows the manager's daemons (wazuh-apid, wazuh-authd, wazuh-db, wazuh-execd, wazuh-analysisd, wazuh-syscheckd, wazuh-remoted, wazuh-logcollector, wazuh-monitord, and wazuh-modulesd). The log lines below show these being started, and the modules daemon loading its router, content manager, and inventory harvester modules, ending with "Started wazuh-manager.service".
- **wazuh-indexer.service:** loaded, **enabled**, **active (running)** since 20:34:58 UTC ("11min ago"), a Java process with 87 tasks and 1.7 GB of memory.

On the right, inside the Windows VM, a browser shows the Wazuh dashboard at `https://192.168.56.102/app/wz-home#/overview`. The page marks the connection "Not secure" and says **"This instance has no agents registered. Please deploy agents to begin monitoring your endpoints."** with a **Deploy new agent** button. Critical and High severity counters read 0 for the last 24 hours. The taskbar shows 10:47 PM.

**What is happening technically.** Each of the manager's daemons has a specific job, and knowing them is useful for later troubleshooting:

| Daemon | Role |
|---|---|
| `wazuh-authd` | Enrolls (registers) new agents |
| `wazuh-remoted` | Receives events from agents |
| `wazuh-analysisd` | Decodes events and applies the detection rules |
| `wazuh-syscheckd` | File integrity monitoring on the server itself |
| `wazuh-logcollector` | Reads logs on the server itself |
| `wazuh-modulesd` | Runs modules such as vulnerability detection and inventory |
| `wazuh-db` | Stores per-agent data |
| `wazuh-execd` | Runs active responses |
| `wazuh-monitord` | Housekeeping and monitoring of the manager |
| `wazuh-apid` | Serves the Wazuh server API |

The browser tab proves something specific: the Windows VM can reach the Wazuh dashboard over the **host-only network** (port 443 on 192.168.56.102). That confirms the network path between the two VMs works, although the agent will use different ports (documented as 1514 and 1515). The "Not secure" label is the same self-signed-certificate warning I saw in screenshot 33.

The start times of the services (20:33 and 20:34 UTC, which is 22:33 and 22:34 on the Windows VM's clock) fall between the Windows VM's `ipconfig` capture in screenshot 44 (10:27 PM) and this capture (10:47 PM). That is consistent with the Ubuntu server having been restarted in between, with its services starting on their own thanks to the `systemctl enable` step in screenshot 30. A restart is not captured, so this is an inference.

**Why it matters.** This is the baseline "before" state: **zero agents**. Showing it makes the later result meaningful, because "one agent is active" only proves something if it was zero first. It also shows that every Wazuh daemon needed for agent communication was running before I tried to enroll anything. In an incident, an analyst checks exactly this first: is the platform healthy, and is anything already reporting?

---

## Part N: Deploying the agent (screenshots 46-52)

### Screenshot 46: Choosing the package

![Screenshot 46](../screenshots/46-_i_clicked_deploy_agent_in_the_preveous_image_then_choose_windows_as_my_vm_is.PNG)

**What you are looking at.** The dashboard's **Deploy new agent** wizard, opened in the browser of the Windows VM at `https://192.168.56.102/app/endpoints-summary#/agents-prev...`. Step 1 asks to "Select the package to download and install on your system". Three cards are shown: Linux (RPM and DEB for amd64 and aarch64), **Windows (MSI 32/64 bits), selected**, and macOS (Intel and Apple silicon). A note points to the documentation for other systems and architectures.

**What is happening technically.** The wizard does not install anything itself. It builds the right installation command for the operating system I choose, so that the package, the server address, and the agent name all match. I chose Windows because the VM is Windows. The MSI is a Windows Installer package that covers both 32-bit and 64-bit systems.

**Why it matters.** Using the wizard avoids typing mistakes in a long command and keeps the agent version matched to the server. In production environments, the same command is typically deployed to many endpoints by software-management tools instead of by hand.

---

### Screenshot 47: The server address

![Screenshot 47](../screenshots/47-_then_i_scroll_down_and_add_my_wazuh_ubuntu_server_ip_so_the_agent_can_send_logs_there.PNG)

**What you are looking at.** Step 2, "Server address": "This is the address the agent uses to communicate with the server. Enter an IP address or a fully qualified domain name (FQDN)." The field contains **192.168.56.102**, and **Remember server address** is switched on. Step 3, "Optional settings", begins below. A network tooltip from the Windows taskbar overlaps the lower right, showing "Network: Internet access" and "Unidentified network: No internet access".

**What is happening technically.** This value is the address of the Wazuh server on the host-only network, the address Ubuntu's `enp0s8` interface has (screenshots 18 and 44). It becomes the `WAZUH_MANAGER` setting in the installation command. The tooltip is informative too: Windows lists the NAT adapter as a normal network with internet access and the host-only adapter as an "unidentified network" with none, which is exactly what a host-only network without a gateway looks like to Windows.

**Why it matters.** The agent's whole job is to connect to this address, so it has to be the right one and it has to stay stable. An IP address is the simplest choice in a lab without DNS. The weak point is that the address was assigned by VirtualBox's DHCP service and not fixed by hand, so if it ever changed, the agent would lose the server until the address was updated. In production, a fixed address or a DNS name is used for this reason.

---

### Screenshot 48: Naming the agent

![Screenshot 48](../screenshots/48-_then_I_scroll_down_and_name_the_agent_a_unique_name.PNG)

**What you are looking at.** Step 3, "Optional settings". The text explains that the agent name defaults to the host name. The name field contains **win-endpoint-agent**. An amber notice reads: "The agent name must be unique. It can't be changed once the agent has been enrolled." The group selector shows **Default**. A taskbar tooltip about battery status overlaps the lower right, a host-device detail that does not matter here.

**What is happening technically.** The agent name is the identity under which the server registers this endpoint; it is what appears in the agent list, in the alerts, and in the API. The server refuses duplicate names, and the name cannot be edited after enrollment, so the notice is a real constraint and not a formality. Groups let several agents share one configuration; every new agent belongs to the **Default** group unless another is chosen, which is the one I kept.

**Why it matters.** Good naming is part of asset management. With dozens of endpoints, an unclear name like "DESKTOP-4F7K2" costs time during an investigation, while `win-endpoint-agent` is immediately understandable. Giving the agent a name that differs from the computer name also makes the two easy to tell apart: one is the machine, the other is the monitoring identity.

---

### Screenshot 49: The generated installation command

![Screenshot 49](../screenshots/49-_now_scroll_down_and_get_the_powershell_agent_installation_command_as_it_appear.PNG)

**What you are looking at.** Step 4, "Run the following commands to download and install the agent". The generated command reads:

```
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='192.168.56.102' WAZUH_AGENT_NAME='win-endpoint-agent'
```

A "Requirements" box says: "You will need administrator privileges to perform this installation. PowerShell 3.0 or greater is required." and "Keep in mind you need to run this command in a Windows PowerShell terminal." A taskbar tooltip shows Saturday, November 28, 2026, 10:54 PM (local time).

**What is happening technically.** The command is two commands joined by a semicolon:

- `Invoke-WebRequest -Uri <url> -OutFile $env:tmp\wazuh-agent` downloads the agent package. `-Uri` is the address, `-OutFile` is where to save it, and `$env:tmp` is the PowerShell variable for the user's temporary folder. The file is saved under the name `wazuh-agent` with no extension, and `msiexec` still opens it because the full path is given.
- `msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='192.168.56.102' WAZUH_AGENT_NAME='win-endpoint-agent'` runs the Windows Installer. `/i` means install, `/q` means quiet (no dialogs), and the two `NAME='value'` pairs are installer properties that write the server address and the agent name into the agent's configuration.

The package version is **4.14.11**, which matches the 4.14.x series of the server (the installer log in screenshot 27 showed 4.14.11, cut at the edge). An agent should never be a newer version than the server it reports to, and the wizard picks the matching version automatically. The download comes from `packages.wazuh.com` over HTTPS through the VM's NAT adapter.

**Why it matters.** This single command shows how the installation of a security agent can be scripted from a download to a configured, running package. Seeing the real parameters (`WAZUH_MANAGER`, `WAZUH_AGENT_NAME`) explains what the agent actually needs to work: a place to send data and a name to send it under. Running installers silently from scripts is also how administrators deploy software at scale, and how attackers sometimes deploy their own tools, so the pattern is worth recognising.

---

### Screenshot 50: The download in progress

![Screenshot 50](../screenshots/50-_here_the_command_working_on_installation_process_on_the_powershell.PNG)

**What you are looking at.** A PowerShell window running inside the Windows VM. The pasted command is visible at the top (`PS C:\WINDOWS\system32> Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i ...`), cut off by the window edge. A blue progress banner reads "Writing web request, Writing request stream... (Number of bytes written: 1603709)". The Wazuh dashboard page is visible behind the window, and the taskbar shows 10:55 PM.

**What is happening technically.** PowerShell shows a progress banner while `Invoke-WebRequest` runs. The byte count is the amount of data written so far; it is a running figure and not a final one, so this capture shows that the download had started and had reached about 1.6 MB, and not that it had finished. After the download, the same line proceeds to `msiexec`, which installs silently, so there is no further visible output.

**Why it matters.** Watching a download and installation progress is a small but real piece of evidence that the agent really came from the vendor's site and was installed by the command shown. A silent installer produces little output, so understanding what each stage looks like helps an analyst tell a stuck installation from a working one.

---

### Screenshot 51: The start command and the final wizard step

![Screenshot 51](../screenshots/51-_now_is_time_to_launch_the_agent_and_start_recieving_loggs.PNG)

**What you are looking at.** The lower part of the wizard. Step 5, "Start the agent", shows the command `NET START Wazuh`. Step 6, "Go to endpoints to verify the agent connection", shows a **Back to agent list** button. The taskbar shows 10:56 PM.

**What is happening technically.** The Wazuh agent installs as a Windows **service** named `Wazuh`. Installing it does not start it automatically in this flow, so the wizard gives the explicit command: `NET START` is the classic Windows command for starting a service by name. Step 6 points to the agent list in the dashboard, which is where the result is checked.

**Why it matters.** Services are how security tools run on Windows: they start at boot, run without a logged-in user, and keep reporting. Knowing the service name is also useful defensively, because "is the Wazuh service running on this host?" is one of the first checks when an endpoint stops reporting, and attackers sometimes try to stop security services.

---

### Screenshot 52: The agent service starts

![Screenshot 52](../screenshots/52-THE_1.PNG)

**Commands shown:** the installation command from screenshot 49, then `NET START Wazuh`

**What you are looking at.** A PowerShell window titled **"Administrator: Windows PowerShell"**. It shows the full installation command (it wraps across three lines because of the window width), followed by `NET START Wazuh`, and the output "The Wazuh service is starting." and "**The Wazuh service was started successfully.**" The taskbar shows 11:09 PM.

**What is happening technically.** The window title confirms the shell ran with administrator rights, which the "Requirements" box in screenshot 49 asks for; installing a service and writing to the program-files folder both need elevation. `msiexec /q` prints nothing on success, so the evidence that the installation worked is that the service now exists and starts. "Started successfully" is the Windows service manager's confirmation. The clock reads 11:09 PM, 13 minutes after the start-command screenshot (10:56 PM), so the installation took a while or I waited before taking the capture; the screenshots do not say which.

**Why it matters.** This is the moment the endpoint becomes a monitored asset: from here the agent can connect to the server, send its inventory, and begin reporting. The agent starts reading Windows event logs and monitoring files on the machine, which is the raw material of everything a SOC does. A successful service start does not by itself prove that the connection to the server works; that proof is in the next screenshot.

---

## Part O: Verification and snapshots (screenshots 53-54)

### Screenshot 53: One active agent

![Screenshot 53](../screenshots/53-_here_is_the_dashboard_in_my_host_main_system_showing_the_agent_is_installed_well.PNG)

**What you are looking at.** The Wazuh dashboard Overview in the browser of my **Windows host** (not the Windows VM). The address bar shows `Not Secure 192.168.56.102/ap...`. The **Agents summary** donut chart is fully green, with the legend **Active (1)** and **Disconnected (0)**. My personal browser tabs and bookmarks were covered for publication.

**What is happening technically.** "Active" means the server has recently heard from an enrolled agent: the agent registered with the server (through the enrollment service) and keeps sending periodic keep-alive messages (through the event-receiving service). The donut summarises all enrolled agents, so the count of one agrees with the single agent I deployed. The agent's name is not visible in this capture, so strictly it shows "one active agent", and the identification as `win-endpoint-agent` rests on it being the only one I deployed.

The address bar is also important. In this capture the Windows host reaches the dashboard through the **host-only address** `192.168.56.102`, not through the forwarded `localhost:8443` used in screenshot 33. Earlier, a ping from the host to that address had failed, so the host-only path from the Windows host must have started working at some point. The screenshots do not show what changed, and I do not claim a cause. The port-forward rule is still configured on the VM, as far as I know, but it is no longer the only way in.

**Why it matters.** This is the key result of this chapter: a monitored Windows endpoint is enrolled and talking to the central server, which turns two isolated virtual machines into a monitoring environment. It also gives the analyst a view with one endpoint to investigate. One caveat is worth stating: "Active (1)" proves the agent is connected, but it does not yet prove that Windows security events are arriving. That is checked in the next stage, once Sysmon is installed and events are visible in the dashboard.

---

### Screenshot 54: Snapshots of both VMs

![Screenshot 54](../screenshots/54-_now_after_we_done_all_that_we_should_take_a_snapshot_so_we_save_our_progress_if_anything_happend.PNG)

**What you are looking at.** VirtualBox Manager on the Windows host. The list shows two VMs. **ubuntu (Snapshot 1)** is shown as Running, which means the Ubuntu VM already has a snapshot named "Snapshot 1" (a VM shows its latest snapshot in brackets). **win-endpoint** is highlighted and its status reads **Taking Online Snapshot**; the notification area reports "Taking snapshot... 61%". The Snapshots tab for win-endpoint shows only "Current State" so far. A "Home" tooltip appears over the Take button.

**What is happening technically.** A snapshot saves the state of a VM so it can be returned to later. An **online** snapshot is taken while the VM is running, so VirtualBox also saves the contents of the VM's memory, which takes longer and uses more disk space (potentially several gigabytes for an 8 GB VM) than a snapshot of a powered-off machine. After a snapshot, new writes go to a separate differencing disk and the original disk is left untouched. The capture shows the operation at 61%, so the completion of the Windows VM's snapshot is not evidenced here. The existence of "Snapshot 1" on the Ubuntu VM is, but when it was taken is not captured.

**Why it matters.** This is the safety net before the riskiest part of the project. In the next stage I will install Sysmon and change what the endpoint logs, and I may also run test activity that triggers detections. With a snapshot, any mistake can be undone in seconds, and the lab can be returned to the clean, working "agent enrolled" state. Snapshots are not backups, because they live with the VM's own files on the same drive, and they grow, so old ones should be removed when no longer needed.

---

## Work done but not captured in screenshots 38-54

None of the following appears in these screenshots. I list it so that the documentation is not read as a complete record.

**Before screenshot 38**
- Downloading the Windows 11 Enterprise Evaluation ISO to the host's D: drive. The wizard shows its path and name, not the download.

**Between screenshots 42 and 44 (the Windows installation)**
- The Windows installation itself: partitioning, copying files, the automatic restarts, the first-run setup, and the first sign-in as the account created in screenshot 39. Screenshot 42 shows only the opening spinner. By screenshot 44, Windows 11 is installed and running, which is confirmed by the PowerShell window and the taskbar.
- Shutting the VM down to add the second adapter in screenshot 43 (the dialog is captured, the shutdown, the save, and the restart are not), and how the host-only address 192.168.56.103 was assigned. The assignment method is not shown; DHCP from VirtualBox is the likely source, but I did not verify that.

**Between screenshots 44 and 45**
- Restarting the Ubuntu server, if that is what happened. The service start times suggest a restart, but none is captured.
- Opening the browser in the Windows VM, accepting the certificate warning, and signing in to the dashboard. Screenshot 45 shows the Overview page, so the sign-in happened, but it is not captured, and the credentials used are not published.

**Between screenshots 49 and 53**
- Opening PowerShell as Administrator, including any permission prompt, and pasting the command.
- The silent installation by `msiexec`, and what was happening during the 13 minutes between screenshots 51 and 52.
- The agent's registration and first connection. No agent log, no dashboard agent page showing the agent's name, and no network capture is included. The only evidence of the connection is the Active (1) count in screenshot 53.
- What made the host-only address reachable from the Windows host (screenshot 53), since pings to it had failed earlier.

**Around screenshot 54**
- Taking the Ubuntu snapshot ("Snapshot 1"), and the completion of the Windows VM's snapshot.

---

## Observations and open points

1. **What looked different in screenshot 44 is not recorded.** The file name says the two configurations looked different when I expected them to match. The capture shows the host-only addresses in the same subnet and identical NAT addresses (which is expected). I have not described a fault because none is visible.
2. **The host-only path is now evidenced.** The Windows VM reaches the dashboard through it (45 to 49), and the Windows host does too (53). This resolves the open item from the earlier documents, with the cause of the earlier failures still unknown.
3. **The forwarded port may no longer be needed.** The rule from screenshot 32 should be restricted to 127.0.0.1 or removed now that the host-only path works.
4. **Time zones differ.** The Windows VM's clock reads 10:47 PM while the server's services started at 20:33 and 20:34 UTC, which implies the Windows VM is at UTC+2 (derived, not read from a setting). The server works in UTC (screenshot 14). Alerts store their own timestamps, but I must remember the difference when reading raw logs on both machines.
5. **The agent was addressed by IP.** If VirtualBox's DHCP assigned a different address to the Ubuntu VM, the agent would lose the server.
6. **Resource use is high.** Two VMs with 8 GB and 4 CPUs each leave little for the host, if my reading of the 20480 MB slider limit is right.
7. **The Windows image is an evaluation edition.** Evaluation editions are time-limited, so the endpoint will need to be rebuilt or re-evaluated at some point. I have not checked the exact expiry date.
8. **Only the summary is evidenced.** The Agents summary shows Active (1), but not the agent's name, version, operating system, or last keep-alive.
9. **Sysmon is installed in chapter 4, but event forwarding has not been done.** The agent is enrolled; Windows security telemetry is not yet verified in the dashboard.
10. **The Windows VM's snapshot was at 61%** in the capture, so I do not claim it completed.

## Security notes

- **Enrollment is open by default.** In a default Wazuh installation, agents enroll without a password, so anything that can reach the enrollment port on the server can register itself. That is acceptable on a private host-only network, and should not be left like that anywhere a stranger could connect. Wazuh supports enrollment passwords and certificates for production use. (This is documented default behaviour, not something visible in these screenshots.)
- **Self-signed certificate.** Both the host and the Windows VM show "Not secure" because the dashboard's certificate was issued by Wazuh's own CA (screenshot 27). The traffic is encrypted, but the browser cannot verify the issuer.
- **Credentials.** The Windows account password (screenshot 39) and the dashboard login are not published. The agent installation command contains no secrets, only the server address and the agent name.
- **Snapshots contain memory.** An online snapshot of the Windows VM includes its RAM, which can hold passwords and keys. Treat snapshot files as sensitive, and never publish them.
- **Personal data in screenshot 53** (browser tabs and bookmarks) was covered with solid bars.

## Timeline from the screenshots

The Windows VM's taskbar clock shows local time. From the server's service start times and the clock in screenshot 45, I derive that this clock is two hours ahead of UTC.

| Windows VM clock (11/28/2026) | Event | Screenshot |
|---|---|---|
| 10:27 PM | `ipconfig` in the Windows VM | 44 |
| 10:33 PM / 10:34 PM (20:33:34 and 20:34:58 UTC) | Wazuh manager and indexer services start on the server | 45 (service output) |
| 10:47 PM | Dashboard shows no agents registered | 45 |
| 10:49 PM | Package selected | 46 |
| 10:51 PM | Server address entered | 47 |
| 10:52 PM | Agent name entered | 48 |
| 10:54 PM | Installation command generated | 49 |
| 10:55 PM | Download in progress | 50 |
| 10:56 PM | Start command shown | 51 |
| 11:09 PM | `NET START Wazuh` succeeds | 52 |

Screenshots 38 to 43, 53, and 54 carry no usable timestamps.

## Project status and next stage

**Completed in chapter 3:**
- Windows 11 Enterprise Evaluation VM (`win-endpoint`) created in VirtualBox: 8 GB RAM, 4 CPUs, 80 GB dynamic disk, UEFI.
- NAT and host-only adapters configured; both VMs on the same host-only network (192.168.56.102 and 192.168.56.103).
- Dashboard reached from the Windows VM and from the Windows host over the host-only address.
- Wazuh agent 4.14.11 installed on the Windows VM with the server address 192.168.56.102 and the agent name `win-endpoint-agent`; the Wazuh service started successfully.
- The dashboard shows one active agent.
- Snapshots taken (Ubuntu: Snapshot 1; Windows: in progress at 61% in the capture).

**Not part of chapter 3** (Sysmon is installed in [chapter 4](04-sysmon-installation.md)):
- Configuring Sysmon to generate relevant telemetry.
- Forwarding Windows and Sysmon events to Wazuh.
- Verifying that Windows security events appear in the dashboard.

**Next:** apply a Sysmon configuration, make the Wazuh agent collect its event channel, generate a few test events, and confirm they appear in the dashboard. Before that, confirm that the Windows VM snapshot completed, and restrict the forwarded dashboard port on the server.
