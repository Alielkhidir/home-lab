# Environment Setup

This folder builds the lab's foundation: a Wazuh server, a Windows endpoint with the Wazuh agent, and Sysmon on the endpoint. It ends with the dashboard showing one active agent and Sysmon installed.

## Result

| Outcome | Evidence |
|---|---|
| Ubuntu Server 26.04.1 LTS VM built, updated, and networked (NAT + host-only) | Screenshots 1-20 |
| VM sized to Wazuh's recommendation: 8 GB RAM, 4 vCPUs, 50 GB disk | Screenshots 22, 24, 25 |
| Wazuh 4.14 installed all-in-one (indexer, server, Filebeat, dashboard) | Screenshots 27, 28, 29 |
| Services enabled at boot | Screenshot 30 |
| Dashboard reachable from the Windows host | Screenshots 31-33, 53 |
| Windows 11 Enterprise Evaluation VM built and placed on the same host-only network | Screenshots 38-44 |
| Wazuh agent installed, started, and enrolled; **one active agent** | Screenshots 46-53 |
| Snapshots taken | Screenshot 54 |
| Sysmon 15.22 installed on the endpoint (default config file); Sysmon and the Wazuh agent services Running and set to Auto | Screenshots 55-59 |

## In four screenshots

<table>
<tr>
<td><img src="screenshots/28-_finish_installing_wazuh.PNG" alt="Wazuh installation finished" width="100%"><br><sub><b>Install complete.</b> The installation assistant finishes all four components in about 34 minutes (screenshot 28; the generated password is redacted).</sub></td>
<td><img src="screenshots/44-_now_checking_our_configuration_on_both_vms_and_they_appear_to_be_different_while_they_should_be_the_same.PNG" alt="ipconfig on Windows next to the Ubuntu interfaces" width="100%"><br><sub><b>Two VMs, one private network.</b> Both machines on the same host-only subnet (screenshot 44).</sub></td>
</tr>
<tr>
<td><img src="screenshots/45-NOW_1.PNG" alt="Dashboard before enrollment" width="100%"><br><sub><b>Before:</b> "This instance has no agents registered" (screenshot 45).</sub></td>
<td><img src="screenshots/53-_here_is_the_dashboard_in_my_host_main_system_showing_the_agent_is_installed_well.PNG" alt="Agents summary with one active agent" width="100%"><br><sub><b>After:</b> one active agent, none disconnected (screenshot 53).</sub></td>
</tr>
</table>

## Honest notes

- The server VM started undersized (2 GB RAM, no swap), and its resources had to be raised to Wazuh's recommended 8 GB and 4 vCPUs.
- Two command typos (`-s0` instead of `-sO`, and `-fl` instead of `-fL`) are documented as they happened; the first probably explains the failed first installer run.
- The dashboard first had to be reached through a NAT port forward because the host-only path failed from the Windows host; it later worked, and the cause of the earlier failure limited computing recourses.
- My first Sysmon `cd` command had an extra space and failed; the fix is in chapter 4.

## Reading order

| Chapter | Document | Screenshots | What it covers |
|---|---|---|---|
| 1 | [Building the Ubuntu server](docs/01-Ubuntu-Wazuh-Server-Setup.md) | 1-20 | VM creation, first boot, updates, baseline checks, two network adapters |
| 2 | [Installing Wazuh](docs/02-Wazuh-Installation-and-Dashboard-Access.md) | 21-37 | Resources, the installer (and its download problems), service checks, port forwarding, password change |
| 3 | [The Windows endpoint and agent](docs/03-Windows-Endpoint-and-Wazuh-Agent.md) | 38-54 | Windows VM, networking, agent deployment and enrollment, snapshots |
| 4 | [Installing Sysmon](docs/04-sysmon-installation.md) | 55-59 | Download, install, service checks |

Reference material:

- [Command reference](docs/Command-Reference.md): every identifiable command, with flags, purpose, and what success looks like.
- [Screenshot index](docs/Screenshot-Index.md): all screenshots with links to the sections that explain them.
- [Redaction log](docs/Redaction-Log.md): what was covered before publishing, and why.
- [QC report](docs/QC-Report.md): checks performed on screenshots 1-54, problems found and fixed, and what could not be verified.
- [Lab architecture](../docs/lab-architecture.md): what is built, what is planned, and the telemetry flow.

## Environment

| Item | Value |
|---|---|
| Hypervisor | Oracle VirtualBox on a Windows host |
| Server VM `ubuntu` | Ubuntu Server 26.04.1 LTS, BIOS boot, 8192 MB RAM, 4 vCPUs, 50.73 GB dynamic disk |
| Wazuh | 4.14 (agent package 4.14.11), all-in-one |
| Endpoint VM `win-endpoint` | Windows 11 Enterprise Evaluation (UEFI), 8192 MB RAM, 4 vCPUs, 80 GB dynamic disk |
| Sysmon | 15.22 on `win-endpoint`, installed without a config file (default settings) |
| Networks | NAT per VM (each shows 10.0.2.15) plus a shared host-only network: server 192.168.56.102, endpoint 192.168.56.103 |

## Limits

- "Active (1)" proves an agent is connected. It does not prove that Windows or Sysmon events are arriving in the dashboard; that has not been checked.
- Not done: applying a Sysmon configuration, adding the Sysmon event channel to the agent, and confirming Sysmon events in the dashboard.
- Some steps happened but are not in any screenshot (for example the Windows installation itself). Each chapter lists these explicitly.
- A few conclusions are inferences, such as the host's memory size and the Windows VM's time zone, and they are labelled as such in the text.

## Security notes

Several credentials appeared in the original captures and were redacted. Before treating the lab as anything more than a sandbox: change the dashboard password again, restrict the forwarded dashboard port to 127.0.0.1 (or remove it), and keep snapshot files private, because an online snapshot includes the VM's memory. Details are in each chapter's security notes.
