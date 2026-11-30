# Home Lab

![Stage 1](https://img.shields.io/badge/Stage_1-complete-2ea043) ![Stage 2](https://img.shields.io/badge/Stage_2-in_progress-d29922)

A home lab for practicing detection and response, built and documented step by step. Every step has a sanitized, annotated screenshot, and the write-ups say plainly what went wrong and what was not captured.

This is a real lab, documented as it was built. Authenticity matters more here than polish.

## Status

| Stage | What it covers | Status |
|---|---|---|
| [**1. Environment setup**](stage-01-environment-setup/README.md) | Server, SIEM install, Windows endpoint, agent enrollment, snapshots | **Complete** |
| [**2. Sysmon telemetry**](stage-02-sysmon-telemetry/README.md) | Install and configure Sysmon, collect its events, verify them in the dashboard | **In progress** |
| Later stages | More stages planned | Not started |

The current architecture is in [`docs/lab-architecture.md`](docs/lab-architecture.md).

## Repository structure

```
home-lab/
├── README.md
├── LICENSE
├── docs/
├── stage-01-environment-setup/
└── stage-02-sysmon-telemetry/
```

## About the screenshots

Screenshots are **sanitized**: passwords, machine identifiers, MAC addresses and personal browser details are covered with solid bars. Nothing else was edited. The original captures are kept privately. See the [redaction log](stage-01-environment-setup/docs/Redaction-Log.md).

## Scope

This is an isolated lab on a private virtual network. It is not a production design.

## License

Released under the [MIT License](LICENSE).
