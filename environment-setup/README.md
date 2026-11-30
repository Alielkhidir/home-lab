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
| Sysmon 15.22 installed on the endpoint (default settings); Sysmon and the Wazuh agent services Running and set to Auto | Screenshots 55-59 |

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
- The dashboard first had to be reached through a NAT port forward because the host-only path failed from the Windows host; it later worked, and the cause of the earlier failure is unknown (possibly the VM's limited resources at that time).
- My first Sysmon `cd` command had an extra space and failed; the fix is in chapter 4.

## Reading order

| Chapter | Document | Screenshots | What it covers |
|---|---|---|---|
| 1 | [Building the Ubuntu server](docs/01-Ubuntu-Wazuh-Server-Setup.md) | 1-20 | VM creation, first boot, updates, baseline checks, two network
