# Windows Endpoint Monitoring & Threat Detection

## Project Overview

A hands-on Security Operations Center (SOC) lab focused on Windows endpoint monitoring, security event collection, threat detection, and alert investigation using Wazuh SIEM and Microsoft Sysmon.

The project demonstrates practical experience with endpoint telemetry, Windows security logs, custom detection engineering, and security event analysis in a controlled lab environment.

## Objectives

- Deploy and configure a Wazuh SIEM environment.
- Connect a Windows 11 endpoint to the Wazuh manager.
- Collect and analyze Sysmon telemetry.
- Monitor Windows Security Event Logs.
- Investigate process creation events (Event ID 4688).
- Develop and test custom Wazuh detection rules.
- Analyze security alerts and distinguish potentially suspicious activity from legitimate system behavior.
- Document investigations and findings.

## Lab Environment

| Component | Configuration |
|---|---|
| Endpoint | Windows 11 |
| Device | ASUS VivoBook |
| SIEM | Wazuh 4.14.11 |
| Endpoint telemetry | Microsoft Sysmon |
| Manager environment | Ubuntu 24.04 on WSL2 |

## Project Progress

### SIEM Deployment & Endpoint Monitoring

- [x] Wazuh deployment
- [x] Windows agent enrollment
- [x] Sysmon installation
- [x] Sysmon event forwarding and collection verification
- [x] Windows Security Event ID 4688 collection

### Detection Engineering & Investigation

- [x] Initial Wazuh alert investigation
- [x] Custom PowerShell detection rule development
- [x] Custom rule configuration validation
- [x] Controlled detection testing
- [x] Successful custom alert verification
- [x] Custom PowerShell detection documentation
- [ ] Event ID 4625 ingestion verification
- [ ] Additional custom detection development
- [ ] Final investigation report

## Custom Detection Engineering

A custom Wazuh rule was developed to identify a PowerShell process spawning another PowerShell process.

| Detection Attribute | Value |
|---|---|
| Custom Rule ID | 100010 |
| Severity Level | 7 |
| Parent Rule | 92027 |
| Log Source | Sysmon Operational |
| Event ID | 1 |
| Test Result | Successful |

The detection was tested through controlled PowerShell activity and successfully generated a custom Wazuh alert.

**Investigation:** [Custom PowerShell Detection](investigations/custom-powershell-detection.md)

**Evidence:** [Custom Detection Screenshot](screenshots/custom-powershell-detection.png)

## Investigation Documentation

- [Windows Event ID 4688 Investigation](investigations/event-4688.md)
- [Sysmon Alert 92032 Investigation](investigations/sysmon-alert-92032.md)
- [Custom PowerShell Detection](investigations/custom-powershell-detection.md)

## Repository Structure

```text
windows-endpoint-monitoring-wazuh/
│
├── README.md
├── screenshots/
├── investigations/
│   ├── event-4688.md
│   ├── sysmon-alert-92032.md
│   └── custom-powershell-detection.md
├── detection-rules/
└── documentation/
```

## Disclaimer

This project is conducted in a controlled personal lab environment for educational and defensive cybersecurity purposes. All detection testing is performed on systems within the lab environment.
