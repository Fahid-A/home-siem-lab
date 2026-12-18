# Home SIEM Detection Lab

> Status: in progress

A security monitoring lab built on my [Proxmox home lab](https://github.com/Fahid-A/proxmox-homelab).
I simulate real attacker techniques against Windows and Linux machines, measure what
a SIEM detects, and write and tune detections for the gaps.

## Planned scope
- [ ] Wazuh SIEM server with Linux and Windows agents (Sysmon on Windows)
- [ ] Kali attacker on an isolated lab network
- [ ] Five MITRE ATT&CK techniques simulated
- [ ] Detection coverage measured, with custom rules for gaps
- [ ] False positives tuned
- [ ] Automated response and file integrity monitoring
- [ ] Incident report

## Tools
Proxmox VE, Wazuh, Sysmon, Kali Linux, Hydra, Atomic Red Team

## Documentation
1. [Lab setup](docs/01-setup.md)
2. Attacks
3. Detection and response
4. Lessons learned
5. Incident report

*Links are added as each section is written.*

## Disclaimer
Built and tested only in an isolated home lab. Weak passwords used in the lab are deliberate.