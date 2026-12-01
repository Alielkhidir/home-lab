# Environment Setup, Chapter 3: Building the Windows Endpoint and Connecting It to Wazuh

> **Environment setup, chapter 3 of 4.** Previous: [Chapter 2, installing Wazuh](02-Wazuh-Installation-and-Dashboard-Access.md) · Next: [Chapter 4, installing Sysmon](04-sysmon-installation.md) · [Environment setup overview](../README.md)

Screenshots 38 to 54: building a Windows 11 VM, giving it a network path to the Wazuh server, installing and enrolling the Wazuh agent, and taking snapshots. Sysmon is [chapter 4](04-sysmon-installation.md), and verifying Windows events in the dashboard is not done yet.

> **Redaction note.** Password fields (39), a MAC address (43), IPv6 interface IDs on both machines (44), a file label on the host's desktop (38 to 41), and my personal browser tabs and bookmarks (53) were covered with solid bars. See [`Redaction-Log.md`](Redaction-Log.md). The originals are kept privately.

---

## Part L: Creating the Windows VM (screenshots 38-42)

### Screenshot 38: Naming the VM and choosing the Windows ISO

![Screenshot 38](../screenshots/38-_now_we_start_installing_the_windows_vm_-_picking_the_iso_and_set_configuarations.PNG)

**What it shows.** The VirtualBox wizard with the VM named `win-endpoint` and a Windows 11 Enterprise Evaluation ISO. VirtualBox read the image and filled in the edition and build (10.0.26300.9457, x64, en-US). An **evaluation** build is time-limited and needs no product key, which makes it suitable for testing but not production. **Proceed with Unattended Installation** is ticked, as it was for Ubuntu.

**Why it matters.** Windows is the platform a SOC analyst watches most, and the Enterprise edition matches corporate machines. Naming a machine by its role makes later alerts easy to read: `win-endpoint-agent` tells me which asset an alert is about.

---

### Screenshot 39: Unattended installation account settings

![Screenshot 39](../screenshots/39-_continueing_configurations.PNG)

**What it shows.** User `winuser` (password covered), host name `win-endpoint`, and Guest Additions unticked. The host name becomes the Windows computer name, which the Wazuh agent uses as its default agent name (screenshot 48).

**Why it matters.** The first Windows account is an administrator, so its password protects the whole endpoint. A descriptive host name also helps correlation, because Windows events and agent alerts both carry it.

---

### Screenshot 40: Memory, CPUs, and UEFI

![Screenshot 40](../screenshots/40-_continueing_setting_up_the_vm_configurations.PNG)

**What it shows.** 8192 MB of memory, 4 CPUs, and **Use EFI ticked**. Unlike the Ubuntu VM, this one uses UEFI, which Windows 11 expects.

**Why it matters.** Both VMs now reserve 8 GB and 4 CPUs each. The memory slider tops out at 20480 MB, which suggests the host has about 20 GB, so little is left for the host while both run. That's my inference from the slider, not a measurement.

---

### Screenshot 41: The virtual hard disk

![Screenshot 41](../screenshots/41-_disk_configurations.PNG)

**What it shows.** A new 80 GB dynamic disk, `win-endpoint.vdi`, on the D: drive. The list behind it names `ubuntu.vdi (50.73 GB)`, so I created a new disk and didn't reuse the Ubuntu one.

**Why it matters.** Both disks share one host drive and can grow, up to about 131 GB combined plus snapshots. A full host drive is a common silent reason for a VM to hang.

---

### Screenshot 42: Windows Setup starts

![Screenshot 42](../screenshots/42-_now_launching_the_windows_vm_after_fishing_vbox_configuarations.PNG)

**What it shows.** The VM running, with a "Windows 11 Setup" dialog and a spinner. The rest of the installation (partitioning, restarts, first sign-in) ran on its own and isn't captured.

**Why it matters.** This is the evidence that the VM was created and started. An automated install also means a damaged endpoint can be rebuilt identically.

---

## Part M: Networking and the pre-enrollment check (screenshots 43-45)

### Screenshot 43: Adding a host-only adapter to the Windows VM

![Screenshot 43](../screenshots/43-_configuaring_windows_vm_networking_settings_before_installing_wazuh_agent_on_it.PNG)

**What it shows.** Adapter 2 is enabled and attached to the **Host-only Adapter**, with the same network name the Ubuntu VM uses (chapter 1, screenshot 17), so both VMs share one private network. The MAC is covered. Adapter 1 is NAT by default and isn't shown here.

**Why it matters.** The agent needs a path to the server, and the host-only network keeps that traffic inside the lab. The NAT adapter still gives the internet access needed to download the agent. Separating telemetry traffic from internet traffic is a basic network design habit.

---

### Screenshot 44: Comparing the two VMs' addresses

![Screenshot 44](../screenshots/44-_now_checking_our_configuration_on_both_vms_and_they_appear_to_be_different_while_they_should_be_the_same.PNG)

**Command shown:** `ipconfig` (Windows PowerShell), and `ip -br a` on Ubuntu

**What it shows.** The Windows VM has **10.0.2.15** on its NAT adapter (gateway 10.0.2.2) and **192.168.56.103** on its host-only adapter, with no gateway. Ubuntu has 10.0.2.15 on `enp0s3` and **192.168.56.102** on `enp0s8`. The two host-only addresses are in the same /24, so the machines can talk directly. Both show the same NAT address, which isn't a conflict: VirtualBox gives each VM its own private NAT network. The file name says the two configurations looked different when I expected them to match, but the capture doesn't show what I noticed, so I don't describe a fault.

**Why it matters.** Check both ends of a link before building on it. The identical NAT addresses look wrong and aren't, and knowing how the virtual networking behaves saves troubleshooting time.

---

### Screenshot 45: The server is running, and the dashboard is reachable from the Windows VM

![Screenshot 45](../screenshots/45-NOW_1.PNG)

**What it shows.** On the left, the Ubuntu server's `systemctl status`: `wazuh-manager` is **active (running)** since Sat 2026-11-28 20:33:34 UTC, with its daemons listed (including `wazuh-authd` for enrolling agents and `wazuh-remoted` for receiving events), and `wazuh-indexer` has been running since 20:34:58. On the right, a browser inside the Windows VM shows the dashboard at `https://192.168.56.102`, with **"This instance has no agents registered"** and a **Deploy new agent** button. The service start times fall between the previous capture and this one, which is consistent with a restart of the Ubuntu VM in between, but no restart is captured (my inference).

**Why it matters.** This is the "before" state: **zero agents**, so "one active agent" later means something. It also proves the Windows VM reaches the dashboard over the host-only network, and that the platform was healthy before I enrolled anything.

---

## Part N: Deploying the agent (screenshots 46-52)

### Screenshot 46: Choosing the package

![Screenshot 46](../screenshots/46-_i_clicked_deploy_agent_in_the_preveous_image_then_choose_windows_as_my_vm_is.PNG)

**What it shows.** Step 1 of the dashboard's **Deploy new agent** wizard, with **Windows (MSI 32/64 bits)** selected. The wizard installs nothing itself; it builds the right command for the system I choose.

**Why it matters.** Using the wizard avoids typing mistakes in a long command and keeps the agent version matched to the server.

---

### Screenshot 47: The server address

![Screenshot 47](../screenshots/47-_then_i_scroll_down_and_add_my_wazuh_ubuntu_server_ip_so_the_agent_can_send_logs_there.PNG)

**What it shows.** Step 2: the server address **192.168.56.102**, with **Remember server address** switched on. A taskbar tooltip lists the NAT adapter as having internet access and the host-only one as an "unidentified network" with none, which is how Windows describes a host-only network without a gateway.

**Why it matters.** The agent's job is to reach this address, so it has to be right and stay stable. VirtualBox's DHCP assigned it, so a changed address would cut the agent off until updated. Production uses a fixed address or a DNS name for that reason.

---

### Screenshot 48: Naming the agent

![Screenshot 48](../screenshots/48-_then_I_scroll_down_and_name_the_agent_a_unique_name.PNG)

**What it shows.** Step 3: the agent name **win-endpoint-agent**, in the **Default** group. A notice says the name must be unique and can't be changed after enrollment.

**Why it matters.** Good names are part of asset management: `win-endpoint-agent` is understood at a glance, where `DESKTOP-4F7K2` costs time in an investigation. A name different from the computer name also separates the machine from its monitoring identity.

---

### Screenshot 49: The generated installation command

![Screenshot 49](../screenshots/49-_now_scroll_down_and_get_the_powershell_agent_installation_command_as_it_appear.PNG)

**What it shows.** Step 4, the generated command:

```
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='192.168.56.102' WAZUH_AGENT_NAME='win-endpoint-agent'
```

The first half downloads the agent package to the temporary folder. The second half installs it quietly (`/q`), with the server address and agent name passed in as settings. A "Requirements" box asks for administrator rights and PowerShell 3.0 or later. The agent version, **4.14.11**, matches the server, which matters because an agent should never be newer than its server. The full Command Reference explains the flags.

**Why it matters.** One command takes a security agent from download to configured service. Silent scripted installs are how administrators deploy software at scale, and how attackers sometimes deploy their own tools, so the pattern is worth recognising.

---

### Screenshot 50: The download in progress

![Screenshot 50](../screenshots/50-_here_the_command_working_on_installation_process_on_the_powershell.PNG)

**What it shows.** PowerShell running the pasted command, with a banner reading "Writing web request" and 1603709 bytes written. That figure is a running count, so the capture proves the download had started and not that it finished.

**Why it matters.** A silent installer prints little, so knowing what each stage looks like helps tell a stuck installation from a working one.

---

### Screenshot 51: The start command and the final wizard step

![Screenshot 51](../screenshots/51-_now_is_time_to_launch_the_agent_and_start_recieving_loggs.PNG)

**What it shows.** Step 5, `NET START Wazuh`, and step 6, "Back to agent list". The agent installs as a Windows service named `Wazuh`, and this flow doesn't start it automatically.

**Why it matters.** Services are how security tools run on Windows, and "is the Wazuh service running?" is one of the first checks when an endpoint stops reporting. Attackers sometimes try to stop security services.

---

### Screenshot 52: The agent service starts

![Screenshot 52](../screenshots/52-THE_1.PNG)

**Commands shown:** the installation command from screenshot 49, then `NET START Wazuh`

**What it shows.** A PowerShell window titled **"Administrator: Windows PowerShell"** with the installation command and the output "The Wazuh service was started successfully." `msiexec /q` prints nothing on success, so the evidence the install worked is that the service now exists and starts. The clock reads 11:09 PM, 13 minutes after screenshot 51, and I can't say whether the install took that long or I waited before capturing.

**Why it matters.** This is the moment the endpoint becomes a monitored asset. A successful start doesn't prove the connection to the server works, and that proof is in the next screenshot.

---

## Part O: Verification and snapshots (screenshots 53-54)

### Screenshot 53: One active agent

![Screenshot 53](../screenshots/53-_here_is_the_dashboard_in_my_host_main_system_showing_the_agent_is_installed_well.PNG)

**What it shows.** The dashboard Overview in the browser of my **Windows host**, not the VM. The Agents summary is fully green, with **Active (1)** and **Disconnected (0)**. Personal tabs and bookmarks are covered. The agent's name isn't visible, so the capture proves "one active agent", and calling it `win-endpoint-agent` rests on it being the only one I deployed. The address bar shows the host reaching the dashboard through the host-only address `192.168.56.102`, not the forwarded `localhost:8443` from chapter 2. A host ping to that address had failed earlier, so the path started working at some point, and the screenshots don't show what changed. The cause is unknown.

**Why it matters.** This is the key result of the chapter: two isolated VMs are now a monitoring environment. One caveat: "Active (1)" proves the agent is connected, and not that Windows events are arriving in the dashboard.

---

### Screenshot 54: Snapshots of both VMs

![Screenshot 54](../screenshots/54-_now_after_we_done_all_that_we_should_take_a_snapshot_so_we_save_our_progress_if_anything_happend.PNG)

**What it shows.** VirtualBox Manager. **ubuntu (Snapshot 1)** already has a snapshot, and **win-endpoint** shows **Taking Online Snapshot** at **61%**. The capture doesn't show the Windows snapshot finishing, so I don't claim it did. An online snapshot also saves the VM's memory, so it takes longer and uses more disk, potentially several gigabytes for an 8 GB VM.

**Why it matters.** Next I'll install Sysmon and change what the endpoint logs, so a snapshot lets me undo mistakes in seconds. Snapshots aren't backups: they live on the same drive and grow, so delete old ones.

---

## Security notes

- **Enrollment is open by default.** In a default install, agents enroll without a password. That's acceptable on a private host-only network, but Wazuh supports enrollment passwords and certificates for production. This is documented behaviour, not something visible in the screenshots.
- **Snapshots contain memory.** An online snapshot includes the VM's RAM, which can hold passwords and keys. Treat snapshot files as sensitive.
- **Credentials.** The Windows password (39) and the dashboard login aren't published, and the agent command contains only the server address and agent name.

## Next

[Chapter 4](04-sysmon-installation.md) installs Sysmon on this endpoint.
