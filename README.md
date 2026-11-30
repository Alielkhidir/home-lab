# Home Lab

![Stage 1](https://img.shields.io/badge/Stage_1-complete-2ea043)

A home lab for practicing detection and response, built and documented step by step. Every step has a sanitized, annotated screenshot, and the write-ups say plainly what went wrong and what was not captured.

This is a real lab, documented as it was built. Authenticity matters more here than polish.

## Status

| Stage | What it covers | Status |
|---|---|---|
| [**1. Environment setup**](stage-01-environment-setup/README.md) | Server, SIEM install, Windows endpoint, agent enrollment, Sysmon, snapshots | **Complete** |
| Later stages | More stages planned | Not started |

The current architecture is in [`docs/lab-architecture.md`](docs/lab-architecture.md).

## About the screenshots

Screenshots are **sanitized**: passwords, machine identifiers, MAC addresses and personal browser details are covered with solid bars. Nothing else was edited. The original captures are kept privately. See the [redaction log](stage-01-environment-setup/docs/Redaction-Log.md).

## Scope

This is an isolated lab on a private virtual network. It is not a production design.

## License

Documentation and screenshots are released under [CC BY 4.0](LICENSE). You may share and adapt them with credit.
