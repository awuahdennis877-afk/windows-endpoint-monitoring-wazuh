# Custom PowerShell Process Detection — Wazuh

## 1. Overview

This investigation documents the development and testing of a custom Wazuh detection rule designed to identify a PowerShell process spawning another PowerShell process.

The detection uses Windows Sysmon Process Creation events (Event ID 1) and builds on an existing Wazuh detection rule.

## 2. Lab Environment

- **Endpoint:** Windows 11
- **SIEM:** Wazuh 4.14.11
- **Endpoint telemetry:** Microsoft Sysmon
- **Log source:** Microsoft-Windows-Sysmon/Operational
- **Event ID:** 1 — Process Creation
- **Custom rule ID:** 100010
- **Parent rule ID:** 92027

## 3. Detection Objective

PowerShell is a legitimate Windows administration tool, but it can also be used in suspicious activity.

The objective was to create a custom detection that identifies a PowerShell process spawning another PowerShell instance.

This is a behavioral indicator worth investigating, not automatic proof of malicious activity.

## 4. Custom Detection Rule

**File:** `/var/ossec/etc/rules/local_rules.xml`

```xml
<rule id="100010" level="7">
  <if_sid>92027</if_sid>
  <description>Custom detection: PowerShell spawned another PowerShell process.</description>
  <group>windows,sysmon,powershell,</group>
</rule>
```

### Rule logic

- `<if_sid>92027</if_sid>` makes the custom rule depend on the existing Wazuh rule 92027.
- `level="7"` assigns the custom alert a higher severity level.
- The description explains the detected behavior.
- The group tags categorize the alert.

## 5. Testing Procedure

A controlled test was performed on the Windows endpoint using PowerShell:

```powershell
Start-Process powershell.exe
```

This launched another PowerShell instance.

The Wazuh Threat Hunting interface was then queried using:

```text
rule.id:100010
```

The time range was set to the last 15 minutes.

## 6. Detection Result

<badge color="success">Successful detection</badge>

Wazuh generated one matching alert.

| Field | Result |
|---|---|
| Rule ID | 100010 |
| Severity | Level 7 |
| Parent Rule | 92027 |
| Detection | Custom PowerShell process detection |
| Timestamp | 01:08:54.328 |
| Result | Successful |

**Alert description:**

`Custom detection: PowerShell spawned another PowerShell process.`

## 7. Analyst Interpretation

The alert confirms that a PowerShell process spawned another PowerShell process.

This behavior can occur during legitimate administration, automation, or software execution. It can also warrant investigation when the activity is unexpected.

An analyst should review:

- The parent and child process relationships.
- The process command lines.
- The user account associated with the activity.
- The process execution timeline.
- Whether the activity was expected in the endpoint environment.

The controlled lab test was intentional and does not indicate a security compromise.

## 8. Conclusion

The investigation successfully demonstrated custom Wazuh detection engineering.

The exercise covered:

1. Collecting Windows process-creation telemetry through Sysmon.
2. Forwarding endpoint events to Wazuh.
3. Creating a custom rule using an existing Wazuh rule as its parent.
4. Validating the Wazuh rule configuration.
5. Testing the detection using controlled PowerShell activity.
6. Confirming the resulting custom alert in Threat Hunting.

This demonstrates practical experience with SIEM monitoring, Windows endpoint telemetry, custom detection rules, and initial alert triage.

## 9. Evidence

Add redacted screenshots showing:

- The custom rule in `local_rules.xml`.
- The successful custom alert in Wazuh Threat Hunting.
- The expanded alert details showing rule ID 100010 and relevant process information.

**Security note:** Remove personal usernames, hostnames, private IP addresses, and other identifying information before publishing screenshots.
