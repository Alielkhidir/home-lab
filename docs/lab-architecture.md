# Lab Architecture

This document describes the lab as it exists after the environment setup (chapters 1 to 4) and the components still planned. Nothing planned is presented as built. Information marked "documentation" comes from Wazuh's published defaults and is not visible in a screenshot.

## Currently implemented

| Component | Details | Evidence |
|---|---|---|
| Windows host with Oracle VirtualBox | Runs both VMs; its browser reaches the dashboard | Screenshots 1, 33, 53, 54 |
| `ubuntu` VM (Wazuh server) | Ubuntu Server 26.04.1 LTS, BIOS boot, 8192 MB RAM, 4 vCPUs, 50.73 GB dynamic disk | Screenshots 4, 5, 8, 24, 25 |
| Wazuh 4.14 all-in-one | Indexer, manager (server), Filebeat, dashboard on the `ubuntu` VM | Screenshots 27, 28, 29, 45 |
| Server adapters | `enp0s3` NAT 10.0.2.15; `enp0s8` host-only 192.168.56.102 | Screenshots 16, 17, 18, 44 |
| Port forward | Host TCP 8443 to guest TCP 443 on the server's NAT adapter | Screenshots 31, 32, 33 |
| `win-endpoint` VM | Windows 11 Enterprise Evaluation, UEFI, 8192 MB RAM, 4 vCPUs, 80 GB dynamic disk | Screenshots 38 to 42, 44 |
| Windows adapters | `Ethernet` NAT 10.0.2.15 (gateway 10.0.2.2); `Ethernet 2` host-only 192.168.56.103 (no gateway) | Screenshots 43, 44 |
| Wazuh agent | Version 4.14.11, agent name `win-endpoint-agent`, manager address 192.168.56.102, service `WazuhSvc` started | Screenshots 49, 52 |
| Agent connection | One active agent, none disconnected | Screenshot 53 |
| Snapshots | `ubuntu` has Snapshot 1; `win-endpoint` snapshot was at 61% in the screenshot | Screenshot 54 |
| Sysmon | Version 15.22 installed on `win-endpoint` with default settings (no configuration file); `SysmonDrv` and `Sysmon64` started; `Sysmon64` set to start automatically | Environment setup chapter 4, screenshots 58 and 59 |

Both VMs show the same NAT address (10.0.2.15). That is expected: VirtualBox gives each VM its own isolated NAT network, so the NAT adapters cannot reach each other. VM-to-VM traffic uses the host-only network.

### Current diagram

```
 Windows host (VirtualBox)
 ┌─────────────────────────────────────────────────────────────────────────┐
 │  Browser ──► https://192.168.56.102   (or localhost:8443 via port fwd)   │
 │                                                                         │
 │   host-only network 192.168.56.0/24 (private, no internet)              │
 │  ┌───────────────────────────┐          ┌───────────────────────────┐   │
 │  │ win-endpoint (Windows 11) │  agent   │ ubuntu (Wazuh server)     │   │
 │  │  Wazuh agent 4.14.11      │ ───────► │  manager · indexer        │   │
 │  │  Ethernet 2  .103         │          │  Filebeat · dashboard     │   │
 │  │                           │          │  enp0s8  .102             │   │
 │  │  Ethernet (NAT) ──► internet         │  enp0s3 (NAT) ──► internet│   │
 │  └───────────────────────────┘          └───────────────────────────┘   │
 └─────────────────────────────────────────────────────────────────────────┘
```

### Communication relationships now in place

- **Agent to server:** the Windows agent is configured with the server address 192.168.56.102 and is shown as Active, so it is connected. The documented defaults are TCP 1514 (events) and 1515 (enrollment); these ports are not visible in any screenshot.
- **Windows VM to dashboard:** the dashboard loads over the host-only address (screenshots 45 to 49).
- **Windows host to dashboard:** through the host-only address (screenshot 53) and through the NAT port forward (screenshot 33).
- **Each VM to the internet:** through its own NAT adapter, for package downloads (the Windows agent MSI was downloaded this way).
- **Between the Wazuh components (by design):** the manager's alerts are read by Filebeat and delivered to the indexer; the dashboard reads from the indexer and queries the server API. These stay inside the Ubuntu VM and use the certificates generated in screenshot 27.

## Planned, not built

| Component | Purpose | Status |
|---|---|---|
| Sysmon configuration | Choose which events are generated (Sysmon currently runs on default settings) | **Not started** |
| Collection of the Sysmon event channel by the agent | Sends Sysmon events to the server | **Not started** |
| Verification in the dashboard | Confirm Windows and Sysmon events appear | **Not started** |

### Expected telemetry flow

The agent connection exists today. Sysmon is installed, but collecting its events with the agent is planned and not operational.

```
 Sysmon (installed) ─► Windows Event Log ─► Wazuh agent ─► manager ─► rules/analysis ─► alert
                                                                                        │
                                                       Filebeat ◄───────────────────────┘
                                                          │
                                                       indexer ─► dashboard (analyst)
```

## Ports

| Port | Use | Source of information |
|---|---|---|
| TCP 443 | Dashboard (HTTPS) | Visible in screenshot 27 |
| TCP 8443 (host) | Forwarded to guest 443 | Visible in screenshot 32 |
| TCP 1514 | Agent events to the manager | Wazuh documentation (default) |
| TCP 1515 | Agent enrollment | Wazuh documentation (default) |
| TCP 55000 | Wazuh server API | Wazuh documentation (default) |
| TCP 9200 | Indexer | Wazuh documentation (default) |

## Open items

- The cause of the earlier failed pings from the Windows host to the host-only address is unknown; the path works in screenshot 53.
- The forwarded dashboard port is bound to all host addresses (Host IP left blank). Restricting it to 127.0.0.1, or removing it now that the host-only path works, is planned.
- The server address is configured on the agent as an IP assigned by VirtualBox's DHCP; if it changed, the agent would lose the server.
- Agent enrollment uses Wazuh's default (no enrollment password); acceptable only on this private network.
- The Windows image is an evaluation edition and will expire.
