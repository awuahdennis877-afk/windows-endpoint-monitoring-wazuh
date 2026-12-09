# Project 1 Final Report: Windows Endpoint Monitoring & Threat Detection

## 1. Executive Summary

This project involved building a Windows endpoint monitoring and threat detection lab using Wazuh SIEM and Microsoft Sysmon.

The lab was designed to collect Windows endpoint telemetry, monitor security events, develop custom detections, and investigate alerts using a Security Operations Center (SOC) workflow.

The project successfully demonstrated endpoint log collection, process monitoring, failed-logon monitoring, and custom detection engineering.

## 2. Lab Architecture

| Component | Configuration |
|---|---|
| Endpoint | Windows 11 |
| SIEM | Wazuh 4.14.11 |
| Endpoint telemetry | Microsoft Sysmon |
| Manager | Ubuntu 24.04 on WSL2 |
| Agent | Wazuh Windows Agent |

## 3. Implemented Capabilities

- Deployed Wazuh SIEM.
- Enrolled a Windows endpoint.
- Installed and configured Sysmon event collection.
- Forwarded Sysmon telemetry to Wazuh.
- Collected Windows Security Event ID 4688.
- Verified Windows Security Event ID 4625 ingestion.
- Investigated Wazuh-generated alerts.
- Developed and tested a custom PowerShell detection rule.

## 4. Detection and Investigation Results

### 4.1 Windows Process Creation

- Source: Sysmon Operational channel.
- Event ID: 1.
- Verified process creation telemetry reaching Wazuh.

### 4.2 Custom PowerShell Detection

- Custom rule ID: 100010.
- Severity: Level 7.
- Parent rule: 92027.
- Result: Successfully generated a custom alert during controlled testing.

### 4.3 Windows Failed Logon

- Windows Event ID: 4625.
- Wazuh Rule ID: 60122.
- Logon Type: 2 — Interactive.
- Result: Successfully detected a controlled failed sign-in attempt.

### 4.4 Windows Process Creation Auditing

- Windows Event ID: 4688.
- Result: Successfully collected and investigated process creation events through Wazuh.

## 5. Skills Demonstrated

- SIEM deployment and configuration.
- Windows endpoint monitoring.
- Sysmon telemetry collection.
- Windows Security Event Log analysis.
- Wazuh alert investigation.
- Custom detection rule development.
- Basic event correlation and process analysis.
- Security investigation documentation.

## 6. Limitations and Future Improvements

This lab represents a controlled single-endpoint environment.

Future improvements could include:

- Additional custom detection rules.
- More comprehensive authentication monitoring.
- Improved event correlation.
- Additional endpoint integrations.
- Broader investigation scenarios.
- Alert tuning to reduce false positives.

## 7. Conclusion

The project successfully established a functional Windows endpoint monitoring environment using Wazuh and Sysmon.

It demonstrated the ability to collect endpoint telemetry, investigate Windows security events, develop custom SIEM detections, and verify alerts through controlled testing.

The completed work provides practical foundational experience relevant to junior SOC analyst responsibilities.

## 8. Evidence and Documentation

Supporting investigations:

- `investigations/event-4688.md`
- `investigations/sysmon-alert-92032.md`
- `investigations/custom-powershell-detection.md`
- `investigations/event-4625.md`

Screenshots are stored in the repository's `screenshots/` directory.
