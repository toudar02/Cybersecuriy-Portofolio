# Windows Security Monitoring with Sysmon

## Project Overview

This project demonstrates basic Windows security monitoring
and event log analysis using Microsoft Sysmon and Windows
Event Viewer.

The objective is to understand process creation, network
connections, and basic security investigation techniques.

## Tools Used

- Windows 11
- Microsoft Sysmon
- Windows Event Viewer
- Command Prompt (CMD)

## Lab 1: Process Creation Analysis

### Objective

Identify process creation events using Sysmon Event ID 1.

### Observation

A Windows Calculator process was launched from CMD.

Process: calc.exe
Parent Process: cmd.exe
Command Line: calc.exe

### Findings

The process creation was consistent with legitimate
user activity.

## Lab 2: Network Connection Analysis

### Objective

Analyze network connections using Sysmon Event ID 3.

### Observation

Process: WINWORD.EXE
Destination Port: 443

### Findings

Microsoft Word established a network connection
to a remote server using port 443.

This activity may be legitimate, but additional
context is required before confirming its nature.

## Skills Demonstrated

- Windows Event Log Analysis
- Sysmon Event ID 1 Analysis
- Sysmon Event ID 3 Analysis
- Parent-Child Process Analysis
- Network Connection Analysis
- Basic SOC Investigation

## Conclusion

This project helped me understand how Windows processes
and network connections can be monitored using Sysmon.

It also reinforced the importance of validating evidence
before classifying an activity as malicious.
