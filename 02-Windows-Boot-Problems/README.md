# Windows 11 Boot Failure – SSD Diagnosis and System Recovery

[Back to portfolio](../README.md)

**Status:** Resolved | **Root cause:** Faulty SSD | **Personal data loss:** None

## 1. Incident Overview

My personal desktop computer failed to load Windows 11, displaying a black screen with a visible mouse cursor and intermittently losing monitor signal. I investigated possible software and hardware faults, identified a defective system SSD using a hardware testing kit, and restored normal operation by replacing the drive and reinstalling Windows.

## 2. Initial Symptoms

- Black screen with a visible mouse cursor.
- Intermittent monitor "No Signal" messages.
- BIOS accessible and apparently operating normally.
- Windows Automatic Repair did not resolve the startup problem.
- Windows Setup encountered a partition selection error.
- The system also attempted to boot from a secondary drive without Windows, as recorded in my earlier investigation.

## 3. Objectives

Identify the cause, distinguish hardware failure from software corruption, restore normal operation and prevent personal data loss.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| MSI BIOS/UEFI | Initial startup diagnostics |
| Windows Recovery Environment | Startup recovery |
| Windows Automatic Repair | Repair attempt |
| Bootable Windows 11 USB | Operating system installation |
| DiskPart | Disk and partition management |
| Hardware testing kit | SSD fault diagnosis |
| Replacement SSD | Hardware replacement |
| Cloud storage | Personal data protection |

## 5. Troubleshooting Process

### Stage 1 – Initial fault identification

The black screen and intermittent signal loss suggested possible Windows corruption, graphics driver issues, storage failure or hardware instability.

### Stage 2 – BIOS inspection

I successfully accessed the BIOS. This established that basic startup and display output were available, reducing the likelihood of a complete motherboard, CPU or GPU failure without ruling out intermittent faults.

### Stage 3 – Windows Automatic Repair

Windows entered Automatic Repair and displayed "Attempting repairs". Although the storage repair completed, the black screen persisted.

### Stage 4 – Windows installation investigation

During Windows 11 Setup, the installer displayed:

> There is an error selecting this partition for install. Please select a different partition or refresh selections.

This indicated a storage or partition-related obstacle but did not independently establish physical SSD failure.

### Stage 5 – SSD hardware diagnostics

I used a hardware testing kit to investigate the original SSD and identified it as faulty. The exact kit model, diagnostic readings and internal failure mechanism were not recorded in this report.

### Stage 6 – Replacement and disk preparation

I replaced the defective SSD with a new drive and used DiskPart to prepare storage for Windows installation. The exact commands were not recorded.

**Safety note:** DiskPart commands such as `clean` can erase partition information. Always verify the target disk and backups before performing destructive operations.

### Stage 7 – Windows 11 reinstallation

I installed Windows 11 using bootable USB installation media and configured the replacement SSD as the boot drive. The computer returned to normal operation.

### Stage 8 – Secondary storage and virtualisation

As documented in my earlier investigation, the secondary drives did not initially operate as expected following installation. Formatting restored their usability, although the cause of that separate issue was not established. I also created a dedicated partition on the new SSD for virtual machine storage.

Formatting erases data; verify backups and the target drive first.

## 6. Diagnostic Results

| ID | Diagnostic action | Result |
|---|---|---|
| T01 | Initial Windows startup | Failed – black screen |
| T02 | BIOS accessibility | Passed |
| T03 | Windows Recovery accessibility | Passed |
| T04 | Automatic Repair | Did not resolve issue |
| T05 | Startup following repair | Failed |
| T06 | Initial installation attempt | Failed – partition error |
| T07 | SSD hardware diagnostics | Faulty SSD identified |
| T08 | SSD replacement | Successful |
| T09 | DiskPart preparation | Successful |
| T10 | Windows installation on replacement SSD | Passed |
| T11 | Post-repair operation | Working normally |
| T12 | Personal data availability | Preserved through cloud storage |

## 7. Troubleshooting Flowchart

```mermaid
flowchart TD
    A[Windows boot failure] --> B[Inspect BIOS]
    B --> C[BIOS accessible]
    C --> D[Windows Automatic Repair]
    D --> E[Black screen persists]
    E --> F[Windows installation attempt]
    F --> G[Partition selection error]
    G --> H[SSD hardware diagnostics]
    H --> I[Faulty SSD identified]
    I --> J[Replace SSD]
    J --> K[DiskPart preparation]
    K --> L[Install Windows 11]
    L --> M[Verify system operation]
    M --> N[Incident resolved]
```

## 8. Root Cause Analysis

The original system SSD was identified as faulty through hardware testing. Successful replacement and Windows reinstallation support this diagnosis. The precise internal failure mechanism remains unknown.

| Potential cause | Investigation outcome |
|---|---|
| Motherboard failure | Not indicated by the investigation |
| Graphics card failure | Not identified as root cause |
| Windows corruption | Initially suspected |
| Partition configuration | Installation error encountered |
| SSD hardware failure | Identified through hardware testing |

## 9. Resolution and Verification

| Component or function | Result |
|---|---|
| Original SSD | Replaced |
| Windows 11 installation | Successful |
| Operating system startup | Restored |
| Desktop and general operation | Working normally |
| Personal files | Preserved through cloud storage |
| Secondary drives | Usable following formatting |
| Virtual machine storage | Separate partition created |

## 10. Data Protection

My important personal files were already saved to cloud storage, so the SSD failure and operating system reinstallation did not result in personal data loss.

## 11. Technical Skills Demonstrated

- IT support and systematic fault isolation
- BIOS and UEFI diagnostics
- Windows Recovery Environment and operating system installation
- SSD hardware diagnosis and replacement
- DiskPart and partition management
- Boot drive configuration
- Cloud backup and recovery awareness
- Storage preparation for virtualisation
- Root cause analysis and technical documentation
- Post-repair verification

## 12. Lessons Learned

- Successful BIOS access does not guarantee that all hardware is healthy.
- Windows startup failures can originate from defective storage hardware.
- Automatic Repair cannot necessarily resolve physical hardware faults.
- Installation errors alone do not prove hardware failure.
- Hardware testing helps distinguish storage faults from software corruption.
- Independent backups reduce the risk of personal data loss.
- Verify normal operation after completing repairs.

## Conclusion

The faulty SSD was identified and replaced, Windows 11 was successfully reinstalled, and the computer was restored to normal operation without personal data loss.

---

**Project:** PC Troubleshooting Portfolio  
**Case Study:** 03 – Windows Boot Failure and SSD Replacement  
**Category:** Windows and Storage Troubleshooting  
**Environment:** Personal Desktop Computer  
**Status:** Successfully resolved.
