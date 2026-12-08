# Windows Endpoint Monitoring & Threat Detection

## Project Overview

A hands-on Security Operations Center (SOC) lab focused on Windows endpoint monitoring, security event collection, and threat detection using Wazuh and Sysmon.

## Objectives

- Deploy and configure a Wazuh SIEM environment.
- Connect a Windows 11 endpoint to the Wazuh manager.
- Collect and analyze Sysmon telemetry.
- Monitor Windows Security Event Logs.
- Investigate process creation events (Event ID 4688).
- Develop and test detection rules.
- Document security investigations and findings.

## Lab Environment

| Component | Configuration |
|---|---|
| Endpoint | Windows 11 |
| Device | ASUS VivoBook |
| SIEM | Wazuh |
| Endpoint telemetry | Sysmon |
| Manager environment | Ubuntu 24.04 on WSL2 |

## Project Progress

- [x] Wazuh deployment
- [x] Windows agent enrollment
- [x] Sysmon installation
- [x] Sysmon event collection
- [x] Initial alert investigation
- [x] Windows Event ID 4688 collection
- [ ] Event ID 4625 ingestion verification
- [ ] Custom detection rules
- [ ] Detection testing
- [ ] Investigation documentation
- [ ] Final report

## Repository Structure

- `screenshots/` — Evidence from the lab
- `investigations/` — Security event investigations
- `detection-rules/` — Custom detection rules
- `documentation/` — Setup and configuration notes

## Disclaimer

This project is conducted in a controlled personal lab environment for educational and defensive cybersecurity purposes.
