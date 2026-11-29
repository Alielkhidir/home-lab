# Stage 1: Environment Setup

This stage builds the lab's foundation: a Wazuh server, a Windows endpoint, and the connection between them. It is complete, and it ends at the point where the dashboard shows one active agent.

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

## Reading order

| Chapter | Document | Screenshots | What it covers |
|---|---|---|---|
| 1 | [Building the Ubuntu server](docs/01-Ubuntu-Wazuh-Server-Setup.md) | 1-20 | VM creation, first boot, updates, baseline checks, two network adapters |
| 2 | [Installing Wazuh](docs/02-Wazuh-Installation-and-Dashboard-Access.md) | 21-37 | Resources, the installer (and its download problems), service checks, port forwarding, password change |
| 3 | [The Windows endpoint and agent](docs/03-Windows-Endpoint-and-Wazuh-Agent.md) | 38-54 | Windows VM, networking, agent deployment and enrollment, snapshots |

Reference material:

- [Command reference](docs/Command-Reference.md): every identifiable command, with flags, purpose, and what success looks like.
- [Screenshot index](docs/Screenshot-Index.md): all 54 screenshots with links to the sections that explain them.
- [Redaction log](docs/Redaction-Log.md): what was covered before publishing, and why.
- [QC report](docs/QC-Report.md): checks performed, problems found and fixed, and what could not be verified.
- [Lab architecture](../docs/lab-architecture.md): what is built, what is planned, and the telemetry flow.

## Environment

| Item | Value |
|---|---|
| Hypervisor | Oracle VirtualBox on a Windows host |
| Server VM `ubuntu` | Ubuntu Server 26.04.1 LTS, BIOS boot, 8192 MB RAM, 4 vCPUs, 50.73 GB dynamic disk |
| Wazuh | 4.14 (agent package 4.14.11), all-in-one |
| Endpoint VM `win-endpoint` | Windows 11 Enterprise Evaluation (UEFI), 8192 MB RAM, 4 vCPUs, 80 GB dynamic disk |
| Networks | NAT per VM (each shows 10.0.2.15) plus a shared host-only network: server 192.168.56.102, endpoint 192.168.56.103 |

## Limits of the evidence

- "Active (1)" proves an agent is connected. It does not yet prove that Windows security events are arriving; that is the next stage.
- Some steps happened but are not in any screenshot (for example the Windows installation itself). Each chapter lists these explicitly.
- A few conclusions are inferences, such as the host's memory size and the Windows VM's time zone, and they are labelled as such in the text.

## Not done in this stage

- Installing and configuring Sysmon.
- Collecting Sysmon and other Windows events with the agent.
- Verifying Windows events in the dashboard.

These are the planned next stage of the project.

## Security notes

Several credentials appeared in the original captures and were redacted. Before treating the lab as anything more than a sandbox: change the dashboard password again, restrict the forwarded dashboard port to 127.0.0.1 (or remove it), and keep snapshot files private, because an online snapshot includes the VM's memory. Details are in each chapter's security notes.
