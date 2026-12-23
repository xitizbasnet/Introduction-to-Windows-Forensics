# Windows Startup Applications – Task Manager, Registry & PowerShell

![Windows](https://img.shields.io/badge/Platform-Windows-blue?logo=windows)
![PowerShell](https://img.shields.io/badge/Automation-PowerShell-5391FE?logo=powershell)
![Security](https://img.shields.io/badge/Focus-Endpoint%20Security-red)
![Documentation](https://img.shields.io/badge/Documentation-Technical-green)

A practical Windows administration and security guide to understanding startup applications, investigating Windows Registry startup locations, and retrieving startup configurations using Command Prompt and PowerShell.

## 📌 Overview

Have you ever wondered how Windows knows which applications should automatically launch when you sign in?

Most Windows users are familiar with:

**Task Manager → Startup apps**

This interface displays applications configured to launch automatically during user sign-in.

However, Windows maintains startup configurations through multiple mechanisms, including:

- Windows Registry
- Startup folders
- Application-specific startup configurations
- Other Windows auto-start mechanisms

This repository explores how to investigate these configurations using built-in Windows tools.

It is intended for:

- Windows System Administrators
- IT Support Engineers
- System Engineers
- Cybersecurity Analysts
- SOC Analysts
- Windows Administration Beginners

## 🎯 Objectives

By completing this guide, you will understand how to:

1. Identify startup applications through Task Manager.
2. Navigate Windows Registry startup locations.
3. Understand HKLM and HKCU Registry hives.
4. Differentiate between Run and RunOnce.
5. Retrieve startup information using Command Prompt.
6. Automate Registry inspection using PowerShell.
7. Investigate suspicious startup entries.
8. Understand Registry-based persistence from a cybersecurity perspective.

## 📖 Table of Contents

- [1. Understanding Startup Applications](#1-understanding-startup-applications)
- [2. Windows Registry Startup Locations](#2-windows-registry-startup-locations)
- [3. Understanding Run and RunOnce](#3-understanding-run-and-runonce)
- [4. Retrieving Startup Entries Using CMD](#4-retrieving-startup-entries-using-cmd)
- [5. Retrieving Startup Entries Using PowerShell](#5-retrieving-startup-entries-using-powershell)
- [6. Windows Startup Folders](#6-windows-startup-folders)
- [7. Startup Applications and Cybersecurity](#7-startup-applications-and-cybersecurity)
- [8. StartupApproved Registry Locations](#8-startupapproved-registry-locations)
- [9. Additional Investigation Tools](#9-additional-investigation-tools)
- [10. Important Considerations](#10-important-considerations)
- [11. References](#11-references)

---

## 1. Understanding Startup Applications

Windows allows applications to launch automatically when a user signs in.

To view these applications:

1. Press `Ctrl + Shift + Esc`.
2. Open Task Manager.
3. Navigate to **Startup apps**.
4. Review the available entries.

Task Manager generally displays:

| Field | Description |
|---|---|
| Name | Startup application name |
| Publisher | Application publisher |
| Status | Enabled or Disabled |
| Startup impact | Estimated impact on startup performance |

These entries help administrators understand which applications are configured to launch automatically.

However, Task Manager is only one way to investigate startup configurations.

We can also examine the Windows Registry directly.

## 2. Windows Registry Startup Locations

Open Registry Editor:

```text
Win + R
regedit
```

Navigate to the following Registry location:

### Machine-wide startup

```text
Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

This is one of the primary Registry locations used to configure applications to launch during user logon.

### Understanding the Registry path

| Component | Description |
|---|---|
| HKEY_LOCAL_MACHINE | Machine-wide configuration |
| SOFTWARE | Software configuration |
| Microsoft | Microsoft-related settings |
| Windows | Windows configuration |
| CurrentVersion | Current Windows configuration |
| Run | Automatic application launch configuration |

### Important Registry locations

**Machine-wide startup entries:**

| Registry Path | Purpose |
|---|---|
| `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | Runs applications at user logon |
| `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce` | One-time startup execution |
| `HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run` | 32-bit application startup entries on applicable 64-bit Windows systems |

**Current-user startup entries:**

| Registry Path | Purpose |
|---|---|
| `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | Current-user startup applications |
| `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce` | One-time startup execution for the current user |

### Understanding HKLM vs. HKCU

- **HKLM:** Contains computer-wide configuration.
- **HKCU:** Contains configuration associated with the current user.

## 3. Understanding Run and RunOnce

Windows uses different Registry keys for recurring and one-time startup execution.

| Feature | Run | RunOnce |
|---|---|---|
| Execution | Every applicable logon | Once |
| Entry removal | Remains registered | Normally removed after processing |
| Typical usage | Background applications | Software installation completion |

Example:

```text
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

An application configured here can launch whenever an applicable user signs in.

Whereas:

```text
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
```

is intended for one-time execution.

## 4. Retrieving Startup Entries Using CMD

Windows provides the `reg query` command to retrieve Registry information without opening Registry Editor.

### Machine-wide startup entries

```cmd
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
```

### Current-user startup entries

```cmd
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
```

### Machine-wide RunOnce entries

```cmd
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce"
```

### Current-user RunOnce entries

```cmd
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce"
```

### Example output

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run

    SecurityHealth    REG_EXPAND_SZ
    %windir%\system32\SecurityHealthSystray.exe

    OneDrive          REG_SZ
    "C:\Program Files\Microsoft OneDrive\OneDrive.exe" /background
```

**Explanation:**

- `SecurityHealth` represents the Registry value name.
- `REG_EXPAND_SZ` represents an expandable string.
- The data contains the executable path.
- `OneDrive` represents another startup configuration.

Actual output depends on installed applications and Windows configuration.

## 5. Retrieving Startup Entries Using PowerShell

PowerShell allows us to automate startup Registry inspection.

Instead of checking each Registry location manually, we can create a script to collect information from multiple locations.

### PowerShell Script

Create a file named:

`Get-StartupApplications.ps1`

```powershell
# ==========================================================
# Windows Startup Applications - Registry Investigation
# ==========================================================

$RegistryPaths = @(
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run",
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce",
    "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run",
    "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run",
    "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce"
)

$Results = @()

foreach ($Path in $RegistryPaths) {

    Write-Host "`nChecking: $Path" -ForegroundColor Cyan

    if (Test-Path $Path) {

        $RegistryValues = Get-ItemProperty -Path $Path

        $Properties = $RegistryValues.PSObject.Properties |
            Where-Object {
                $_.Name -notin @(
                    "PSPath",
                    "PSParentPath",
                    "PSChildName",
                    "PSDrive",
                    "PSProvider"
                )
            }

        foreach ($Property in $Properties) {

            $Results += [PSCustomObject]@{
                RegistryLocation = $Path
                ApplicationName  = $Property.Name
                Command          = $Property.Value
            }
        }
    }
}

Write-Host "`n========== STARTUP APPLICATION REPORT ==========" `
    -ForegroundColor Green

if ($Results.Count -gt 0) {

    $Results | Format-Table -AutoSize -Wrap

}
else {

    Write-Host "No startup entries found." -ForegroundColor Yellow

}
```

### How to execute

Open PowerShell and navigate to the script directory.

```powershell
.\Get-StartupApplications.ps1
```

### What does the script do?

1. Defines commonly used Registry startup locations.
2. Checks whether each Registry location exists.
3. Retrieves available Registry values.
4. Extracts application names and configured commands.
5. Organizes the information into a structured report.
6. Displays the collected information in PowerShell.

**Note:** This script retrieves Registry Run and RunOnce entries. It does not represent a complete inventory of everything displayed in Task Manager.

## 6. Windows Startup Folders

Windows also supports Startup folders.

These folders allow applications to launch automatically through shortcuts.

### Current-user Startup folder

```text
shell:startup
```

### All-users Startup folder

```text
shell:common startup
```

To access them:

1. Press `Win + R`.
2. Enter the desired command.
3. Press Enter.

The folders may contain application shortcuts or scripts configured to launch at sign-in.

## 7. Startup Applications and Cybersecurity

Startup Registry locations are important not only for Windows administration but also for cybersecurity investigations.

One important security concept is **Persistence**.

Persistence refers to techniques attackers use to maintain access to a compromised system, including after a restart or user logon.

### Example of a suspicious Registry entry

```text
Registry Path:
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run

Name:
WindowsUpdateService

Type:
REG_SZ

Data:
C:\Users\Public\update.exe
```

This is an illustrative example, not a legitimate Windows Update configuration.

### Why investigate this entry?

- The executable is located in a publicly accessible directory.
- The Registry name may imitate a legitimate Windows component.
- The publisher and digital signature should be verified.
- The executable may not be recognized by the organization's IT team.

These indicators do not independently prove malicious activity.

A proper investigation should include:

- Executable path verification.
- Digital signature verification.
- File hash analysis.
- Publisher identification.
- File creation and modification timestamps.
- Relevant execution and security logs.

## 8. StartupApproved Registry Locations

Windows also maintains startup approval information.

Important locations include:

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved
```

```text
HKLM\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved
```

These locations contain binary information associated with startup-item approval and enablement.

They are not ordinary application command-line locations.

Therefore, checking only the Registry Run keys is not sufficient to determine the complete enabled or disabled state of startup applications.

## 9. Additional Investigation Tools

### Microsoft Sysinternals Autoruns

Autoruns is a useful Microsoft utility for comprehensive Windows auto-start investigations.

It provides visibility into multiple automatic execution locations, including:

- Registry startup entries.
- Startup folders.
- Services.
- Drivers.
- Scheduled tasks.
- Other auto-start mechanisms.

Official download:

https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns

### Windows PowerShell

Useful for automating Registry investigations and collecting endpoint information.

### Microsoft Defender

Useful for investigating suspicious executables and potentially unwanted applications.

## 10. Important Considerations

A few things to remember:

1. Not every application shown in Task Manager comes from the Registry Run keys.
2. Run and RunOnce entries are generally processed during user logon, not simply at system power-on.
3. HKLM and HKCU represent different configuration scopes.
4. Registry data can contain environment variables, arguments, and executable paths.
5. Startup approval information is separate from the executable command stored in Run keys.
6. Do not delete unfamiliar Registry entries without investigating them first.

For comprehensive startup investigations, consider using Microsoft Sysinternals Autoruns.

## 11. References

Official Microsoft documentation and tools:

1. [Microsoft Learn – Run and RunOnce Registry Keys](https://learn.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys)
2. [Microsoft Support – Configure Startup Applications in Windows](https://support.microsoft.com/en-us/windows/configure-startup-applications-in-windows)
3. [Microsoft Learn – Win32_StartupCommand Class](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-startupcommand)
4. [Microsoft Sysinternals – Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns)

---

## 💡 Key Takeaway

Don't just look at which applications are running at startup.

Understand:

- Where they are configured.
- Why they are running.
- Which user or system scope they belong to.
- Whether they are legitimate.
- Whether they could represent a security risk.

Understanding Windows startup mechanisms is a useful foundation for Windows administration, endpoint security, and malware persistence investigations.

## 🤝 Contributions

Suggestions, corrections, and improvements are welcome.

If you find additional startup mechanisms or useful PowerShell techniques, feel free to contribute.

**Learn. Investigate. Automate. Secure.**

---

**Author:** Xitiz Basnet

**Topics:** Windows Administration | PowerShell | Windows Registry | Endpoint Security | Cybersecurity
