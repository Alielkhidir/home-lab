<center>
# Wazuh SOC Home Lab

![Wazuh](https://img.shields.io/badge/Wazuh-4.14-005571) ![VirtualBox](https://img.shields.io/badge/Hypervisor-VirtualBox-183A61) ![Ubuntu](https://img.shields.io/badge/Server-Ubuntu_26.04_LTS-E95420) ![Windows](https://img.shields.io/badge/Endpoint-Windows_11_Enterprise-0078D4) ![Status](https://img.shields.io/badge/Stage_1-complete-2ea043)
</center>

A hands-on security operations (SOC) home lab built in VirtualBox: a **Wazuh** SIEM/XDR server on Ubuntu Server, a **Windows 11 Enterprise** endpoint, and a Wazuh agent connecting the two. Every step is backed by a sanitized, annotated screenshot, every command is explained, and the write-ups say plainly what went wrong, what is inferred, and what was not captured.

This is a real lab, documented as it was built. Authenticity matters more here than polish.

## Status

| Stage | What it covers | Status |
|---|---|---|
| [**1. Environment setup**](stage-01-environment-setup/README.md) | Ubuntu server, Wazuh install, Windows endpoint, agent enrollment, snapshots | **Complete** |
| 2. Sysmon telemetry | Install and configure Sysmon, collect its events with the agent, verify them in the dashboard | Planned, not started |
| Later stages | Ideas only: detection tests, custom rules, dashboards, incident write-ups | Not started |

## The lab at a glance

```
 Windows host (VirtualBox) ── host-only network 192.168.56.0/24
   win-endpoint (Windows 11, Wazuh agent 4.14.11)  ──►  ubuntu (Wazuh indexer · manager · Filebeat · dashboard)
   Browser ──► https://192.168.56.102   (or localhost:8443 through a NAT port forward)
```

More detail, including what is built and what is only planned, is in [`docs/lab-architecture.md`](docs/lab-architecture.md).

## Stage 1 in four screenshots

<table>
<tr>
<td><img src="stage-01-environment-setup/screenshots/28-_finish_installing_wazuh.PNG" alt="Wazuh installation finished" width="100%"><br><sub><b>Install complete.</b> The installation assistant finishes all four components in about 34 minutes (screenshot 28; the generated password is redacted).</sub></td>
<td><img src="stage-01-environment-setup/screenshots/44-_now_checking_our_configuration_on_both_vms_and_they_appear_to_be_different_while_they_should_be_the_same.PNG" alt="ipconfig on Windows next to the Ubuntu interfaces" width="100%"><br><sub><b>Two VMs, one private network.</b> Both machines on the same host-only subnet (screenshot 44).</sub></td>
</tr>
<tr>
<td><img src="stage-01-environment-setup/screenshots/45-NOW_1.PNG" alt="Dashboard before enrollment" width="100%"><br><sub><b>Before:</b> "This instance has no agents registered" (screenshot 45).</sub></td>
<td><img src="stage-01-environment-setup/screenshots/53-_here_is_the_dashboard_in_my_host_main_system_showing_the_agent_is_installed_well.PNG" alt="Agents summary with one active agent" width="100%"><br><sub><b>After:</b> one active agent, none disconnected (screenshot 53).</sub></td>
</tr>
</table>

## What this project demonstrates

- **SIEM deployment:** sizing a VM against vendor guidance, installing Wazuh all-in-one, verifying services, and making them survive a reboot.
- **Linux administration:** patching, system inspection, systemd services, reading installer and service logs.
- **Network design:** NAT versus host-only adapters, routing tables, port forwarding, and why two VMs can both show 10.0.2.15.
- **Endpoint onboarding:** building a Windows endpoint, generating and running the agent deployment command, and proving the result with a before-and-after view.
- **Troubleshooting:** a failed download, a one-character command typo, an undersized VM, and a protected-account error, each diagnosed and documented.
- **Security hygiene:** credential handling, redaction before publication, and an explicit list of residual risks.

## Honest notes

- The server VM started undersized (2 GB RAM, no swap), and its resources had to be raised to Wazuh's recommended 8 GB and 4 vCPUs.
- Two command typos (`-s0` instead of `-sO`, and `-fl` instead of `-fL`) are documented as they happened; the first probably explains the failed first installer run.
- The dashboard first had to be reached through a NAT port forward because the host-only path failed from the Windows host; it later worked, and the cause of the earlier failure is unknown.
- Where a step was not captured in a screenshot, the documents say so instead of describing it.

## Repository structure

```
wazuh-soc-home-lab/
├── README.md                          you are here
├── LICENSE
├── docs/
│   └── lab-architecture.md            current and planned architecture
└── stage-01-environment-setup/
    ├── README.md                      stage overview and reading guide
    ├── docs/
    │   ├── 01-Ubuntu-Wazuh-Server-Setup.md                  screenshots 1-20
    │   ├── 02-Wazuh-Installation-and-Dashboard-Access.md    screenshots 21-37
    │   ├── 03-Windows-Endpoint-and-Wazuh-Agent.md           screenshots 38-54
    │   ├── Command-Reference.md       every command, explained
    │   ├── Screenshot-Index.md        all 54 screenshots
    │   ├── Redaction-Log.md           what was covered before publishing
    │   └── QC-Report.md               quality-control results
    └── screenshots/                   54 sanitized, annotated screenshots
```

## How to read it

Start with the [stage 1 overview](stage-01-environment-setup/README.md), then read chapters 1 to 3 in order. Each screenshot is explained at three levels: what is visible, what is happening technically, and why it matters in a SOC.

## About the screenshots

The screenshots in this repository are **sanitized**. Passwords, machine identifiers, MAC addresses, MAC-derived IPv6 identifiers, and personal browser details were covered with solid bars, and numbered annotations were added. Nothing else was edited: no command, output, or result was changed. The original captures are kept privately. See the [redaction log](stage-01-environment-setup/docs/Redaction-Log.md).

## Notes and scope

- This is an isolated home lab on a private virtual network. It is not a production design.
- The Windows machine runs a time-limited evaluation edition of Windows 11 Enterprise.
- Lab addresses (10.0.2.x and 192.168.56.x) are VirtualBox defaults and are private.

## License

Released under the [MIT License](LICENSE).
