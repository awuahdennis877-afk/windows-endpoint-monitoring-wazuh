# Windows Failed Logon Investigation — Event ID 4625

## 1. Overview

This investigation demonstrates the collection and analysis of failed Windows logon attempts using Windows Security Event Logs and Wazuh SIEM.

A controlled failed sign-in attempt was performed on the Windows 11 lab endpoint to verify that authentication events were successfully forwarded to Wazuh.

## 2. Lab Environment

- **Endpoint:** Windows 11
- **SIEM:** Wazuh 4.14.11
- **Log source:** Windows Security Event Log
- **Event ID:** 4625 — An account failed to log on
- **Wazuh Rule ID:** 60122
- **Logon Type:** 2 — Interactive

## 3. Investigation Objective

The objective was to verify Windows failed-logon auditing and confirm that Wazuh could collect, analyze, and generate alerts for failed authentication attempts.

Failed logon events are useful security indicators because repeated or unusual authentication failures can warrant further investigation.

## 4. Audit Policy Verification

Windows logon auditing was checked using:

```powershell
auditpol /get /subcategory:"Logon"
```

The system reported:

**Logon: Success and Failure**

This confirmed that Windows was configured to audit both successful and failed logon attempts.

## 5. Testing Procedure

A controlled test was performed by entering an incorrect password once at the Windows sign-in screen.

The local Security event log was then checked using:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 1 |
Select-Object TimeCreated, Id
```

A fresh Event ID 4625 was generated.

## 6. Wazuh Detection Result

<badge color="success">Successful ingestion</badge>

Wazuh successfully received the failed-logon event and generated an alert.

| Attribute | Result |
|---|---|
| Windows Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Rule Description | Logon Failure - Unknown user or bad password |
| Logon Type | 2 — Interactive |
| Result | Successfully detected |

## 7. Analyst Interpretation

The event represents a failed interactive logon attempt.

The Wazuh alert identifies an authentication failure associated with an unknown user or incorrect password.

A single failed attempt does not establish malicious activity. In this controlled test, the failure was intentional.

In a real SOC environment, an analyst should consider:

- Whether the attempt was expected.
- The account involved.
- The source of the authentication attempt.
- The surrounding authentication timeline.
- Whether multiple failures occurred.
- Whether subsequent successful logons followed the failures.

## 8. Conclusion

The investigation successfully demonstrated Windows failed-logon monitoring through Wazuh.

The exercise covered:

1. Verifying Windows logon auditing.
2. Generating a controlled failed authentication event.
3. Confirming Event ID 4625 locally.
4. Verifying event forwarding to Wazuh.
5. Identifying the corresponding Wazuh alert.
6. Interpreting the event from an SOC analyst perspective.

This demonstrates practical experience with Windows authentication monitoring, SIEM alert analysis, and initial security event triage.

## 9. Evidence

Add a redacted screenshot showing the Wazuh alert with:

- Event ID 4625.
- Wazuh Rule ID 60122.
- Logon Type 2.
- Alert description.

Remove usernames, hostnames, private IP addresses, and other identifying information before publishing.
