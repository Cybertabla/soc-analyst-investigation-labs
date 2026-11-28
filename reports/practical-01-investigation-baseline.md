# Practical 01 — Investigation Baseline

## System Time and Synchronization Investigation

**Author:** Anirban Roy Chowdhury  
**Project:** Project 01 — SOC Analyst Investigation Lab  
**Investigation Dates:** November 27–28, 2026  
**Environment:** Authorized Virtual Cybersecurity Home Lab  
**Investigation Type:** System Time and Log Correlation  
**Status:** Time Baseline Assessment Completed

---

## 1. Investigation Objective

The objective of this practical was to establish a reliable time baseline across a Windows Server 2019 domain controller and a Windows 11 endpoint before conducting security event investigations.

Accurate timestamps are essential for security monitoring, event correlation, authentication investigations, incident timelines, and digital evidence analysis.

## 2. Lab Environment

| Component | Details |
|---|---|
| Domain Controller | Windows Server 2019 |
| Endpoint | Windows 11 Pro |
| Active Directory Domain | test.local |
| Server Account | Administrator |
| Endpoint Account | ali1 |
| Command Shell | Command Prompt (CMD) |
| Virtualization | VMware Workstation |
| External Time Reference | time.nist.gov |

## 3. Windows Server Time Baseline

### Command Executed

```cmd
echo %date% %time%
```

### Actual Output

```text
Fri 11/27/2026 22:48:42.90
```

### Analysis

The system date and time were recorded from the Windows Server 2019 command prompt running under the Administrator account.

This established a local timestamp for the investigation.

### Evidence

![Windows Server Time Baseline](../screenshots/01-windows-server-time-baseline.png)

## 4. Windows 11 Time Baseline

### Command Executed

```cmd
echo %date% %time%
```

### Actual Output

```text
Fri 11/27/2026 22:48:06.21
```

### Analysis

The Windows 11 endpoint date and time were recorded under the ali1 user account.

Both systems reported the same calendar date during the initial baseline checks.

The commands were executed at different times. Therefore, the difference between these timestamps cannot be treated as a measured clock offset.

### Evidence

![Windows 11 Time Baseline](../screenshots/02-windows11-time-baseline.png)

## 5. Windows 11 Time Synchronization Status

### Command Executed

```cmd
w32tm /query /status
```

### Observed Results

| Parameter | Actual Result |
|---|---|
| Leap Indicator | 0 — No warning |
| Stratum | 2 |
| Precision | -23 |
| Root Delay | 0.0014136 seconds |
| Root Dispersion | 18.1314196 seconds |
| Reference IP | 192.168.1.100 |
| Time Source | SRV.test.local |
| Last Successful Sync | November 28, 2026, 12:00:16 AM |
| Poll Interval | 1024 seconds |

### Analysis

The Windows 11 endpoint reported the domain controller as its time synchronization source.

Stratum 2 indicates that the endpoint is one level below a Stratum 1 time source in the reported synchronization hierarchy.

The reported synchronization status alone does not establish absolute clock accuracy.

### Evidence

![Windows 11 Synchronization Status](../screenshots/03-windows11-time-sync-status.png)

## 6. Windows Server Time Synchronization Status

### Command Executed

```cmd
w32tm /query /status
```

### Observed Results

| Parameter | Actual Result |
|---|---|
| Leap Indicator | 0 — No warning |
| Stratum | 1 |
| Precision | -23 |
| Root Delay | 0 seconds |
| Root Dispersion | 10 seconds |
| Reference ID | LOCL |
| Time Source | Local CMOS Clock |
| Last Successful Sync | November 24, 2026, 9:50:59 PM |
| Poll Interval | 64 seconds |

### Analysis

The domain controller reported its Local CMOS Clock as the time source.

Although the server reported Stratum 1, this does not establish that it was synchronized with an authoritative external time server.

This configuration presents a potential timestamp accuracy concern that requires further administrative review.

### Evidence

![Windows Server Synchronization Status](../screenshots/04-windows-server-time-sync-status.png)

## 7. Windows Server External Time Verification

### Command Executed

```cmd
w32tm /stripchart /computer:time.nist.gov /dataonly /samples:5
```

### Actual Results

Five successful time offset measurements were collected from the external NIST time reference.

| Sample | Reported Offset |
|---|---|
| 1 | +1.1590629 seconds |
| 2 | +1.1493064 seconds |
| 3 | +1.1576008 seconds |
| 4 | +1.1613495 seconds |
| 5 | +1.1592724 seconds |

### Analysis

The Windows Server successfully communicated with the external time reference.

The reported offset was approximately +1.16 seconds during the measurement period.

The stripchart command measured time differences but did not modify the system clock or configure a new synchronization source.

### Evidence

![Windows Server External Time Verification](../screenshots/05-windows-server-external-time-verification.png)

## 8. Windows 11 External Time Verification

### Initial Command

```cmd
w32tm /stripchart /computer:time.nist.gov /dataonly:5
```

### Observed Error

```text
The parameter is incorrect. (0x80070057)
```

### Root Cause

The sample count was incorrectly supplied as an argument to the /dataonly parameter.

### Corrected Command

```cmd
w32tm /stripchart /computer:time.nist.gov /dataonly /samples:5
```

### Actual Results

| Sample | Reported Offset |
|---|---|
| 1 | +1.2525498 seconds |
| 2 | +1.2461620 seconds |
| 3 | +1.2473569 seconds |
| 4 | +1.2466394 seconds |
| 5 | +1.2467579 seconds |

### Analysis

The corrected command successfully collected five external time measurements.

The Windows 11 endpoint reported an offset of approximately +1.25 seconds during the measurement period.

This exercise also demonstrated command syntax troubleshooting and successful validation after correcting an error.

### Evidence

![Windows 11 External Time Verification](../screenshots/06-windows11-external-time-verification.png)

## 9. Investigation Findings

| Finding | Observation |
|---|---|
| System time baseline | Recorded on both systems |
| Endpoint time source | Domain controller |
| Server time source | Local CMOS Clock |
| Server external comparison | Successful |
| Endpoint external comparison | Successful |
| Server reported offset | Approximately +1.16 seconds |
| Endpoint reported offset | Approximately +1.25 seconds |
| Command syntax error | Identified and corrected |
| External clock synchronization | Not performed |

## 10. SOC Tier 1 Relevance

A SOC analyst must consider timestamp accuracy when investigating authentication events, suspicious activities, and security alerts across multiple systems.

Inconsistent system clocks can affect:

- Security event correlation
- SIEM investigation timelines
- Authentication log analysis
- Incident reconstruction
- Evidence reliability
- Detection of suspicious activity

Establishing a time baseline helps an analyst understand potential timestamp discrepancies before correlating security events.

## 11. Recommendations

- Review the domain controller's time source configuration.
- Verify the appropriate authoritative time reference.
- Review time synchronization across domain-joined systems.
- Confirm time zones before correlating security events.
- Document significant clock offsets and escalate according to organizational policy.

No system time configuration changes were performed during this practical.

## 12. Investigation Limitations

- The initial timestamps were captured at different times.
- External comparisons were performed separately.
- The external measurements represent a limited sampling period.
- Time zone configuration was not independently verified by these six screenshots.
- Successful external comparison does not prove external clock synchronization.
- No malicious activity was established by this time assessment.

## 13. CompTIA Security+ SY0-701 Alignment

Relevant security concepts include:

- Security monitoring and alerting
- Log analysis and event correlation
- Incident investigation
- Digital evidence integrity
- Security infrastructure configuration
- Authentication and domain security

## 14. Conclusion

The time baseline assessment was successfully performed on Windows Server 2019 and Windows 11.

The endpoint reported the domain controller as its synchronization source, while the domain controller reported its Local CMOS Clock.

Both systems successfully completed external time comparisons against a NIST time reference.

The findings establish an initial investigation baseline and identify a potential improvement in the domain controller's time source configuration.

---

[Return to Project Overview](../README.md)

All activities were conducted in an authorized virtual cybersecurity learning environment.
