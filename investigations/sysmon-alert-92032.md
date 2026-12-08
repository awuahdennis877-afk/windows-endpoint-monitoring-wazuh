# Investigation 002: Sysmon Process Creation Alert

## 1. Overview

This investigation examines a Wazuh alert generated from Sysmon process creation telemetry.

The alert was triggered by Wazuh Rule ID 92032, which identifies suspicious Windows command shell execution patterns.

## 2. Alert Details

| Field | Observed Value |
|---|---|
| Wazuh Rule ID | 92032 |
| Alert Description | Suspicious Windows cmd shell execution |
| Severity Level | 3 |
| Sysmon Event ID | 1 |
| Process Image | conhost.exe |
| Parent Process | cmd.exe |
| Parent Command Line | cmd.exe /C echo.%UserProfile% |

## 3. Investigation

The alert identified the creation of:

`C:\Windows\System32\conhost.exe`

The recorded parent process was:

`C:\Windows\System32\cmd.exe`

The parent command line was:

`cmd.exe /C echo.%UserProfile%`

The command uses Windows Command Prompt to display the UserProfile environment variable.

The alert was generated because the activity matched the detection rule's command-shell execution conditions.

## 4. Security Assessment

**Initial assessment: Likely benign activity.**

The command and process relationship are consistent with normal Windows command-line activity.

The alert demonstrates that a detection rule can identify activity matching a suspicious execution pattern, but an alert does not automatically establish malicious behavior.

## 5. Investigation Limitations

- The alert alone does not establish malicious intent.
- Additional process ancestry and surrounding event context would help strengthen the assessment.
- The detection rule's conditions should be considered when interpreting the alert.

## 6. Conclusion

Wazuh successfully detected and reported a Windows process creation event using Sysmon telemetry.

This investigation demonstrates the importance of examining process relationships and command-line arguments before classifying an alert as malicious.

## 7. Tools Used

- Wazuh SIEM
- Sysmon
- Windows 11
- Windows Event Logs
