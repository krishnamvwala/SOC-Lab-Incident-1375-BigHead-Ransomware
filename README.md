![Static Badge](https://img.shields.io/badge/Soc%20Investigation-blue) ![Static Badge](https://img.shields.io/badge/Simulated%20Lab-green) ![Static Badge](https://img.shields.io/badge/High%20Severity-red) ![Static Badge](https://img.shields.io/badge/Microsoft%20Defender%20-%20navy) ![Static Badge](https://img.shields.io/badge/MITRE%20ATT%26CK-grey)






# SOC-Lab-Incident-1375-BigHead-Ransomware
Simulated SOC incident investigation documenting suspicious Windows registry modifications, potential BigHead ransomware activity, MITRE ATT&amp;CK mapping, and incident response procedures using Microsoft Defender for Endpoint



**1. Project Overview**

This repository documents a simulated Security Operations Center (SOC) investigation completed as part of a cybersecurity training exercise through an online learning community.

The investigation focuses on a Microsoft Defender for Endpoint alert titled:

**"Anomaly detected in ASEP registry"**

The simulated scenario involves suspicious Windows registry modifications, potentially malicious executable activity, and possible ransomware-related behavior on a Windows endpoint.

During the investigation, a suspicious executable named ***svchost.com*** was identified and classified by Microsoft Defender as:

***RansomWin32/BigHead!MTB***

The file also presented a ***VirusTotal*** detection ratio of 66/68.

Additional investigation identified another executable, ***FINDVO-1.EXE***, executing under the ***NT AUTHORITY\SYSTEM*** security context.

The objective of this project is to demonstrate practical SOC analyst investigation skills, including alert triage, endpoint investigation, registry analysis, malware identification, process tree analysis, threat mapping, and incident response documentation.

Lab Environment
Attribute	Details
Project Type	Simulated SOC Investigation
Training Context	Online Cybersecurity Learning Community
Incident ID	1375
Investigation Date	December 14, 2026
Security Platform	Microsoft Defender for Endpoint
Operating Environment	Simulated Windows Endpoint
Incident Category	Potential Malware / Ransomware
Assessed Severity	High
Investigation Status	Escalated – Open

**Disclaimer:** This is an educational simulation. It does not represent an actual security incident at an employer, client, or real-world organization. Findings and conclusions are limited to the evidence described in the training scenario.

**2. Investigation Objectives**

The primary objectives of this investigation were:

Investigate suspicious registry activity detected by Microsoft Defender.
Identify potentially malicious executable files.
Examine suspicious process execution and privilege context.
Evaluate potential registry-based persistence.
Investigate possible ransomware-related indicators.
Analyze relevant process relationships.
Map observed behaviors to ***MITRE ATT&CK.***
Recommend containment, eradication, and recovery actions.
Produce professional SOC incident documentation.

**3. Executive Summary**

Microsoft Defender for Endpoint generated an alert identifying anomalous activity involving an ***ASEP*** (Auto-Start Extensibility Point) registry location.

The investigation identified suspicious activity involving a ***OneDrive*** startup entry and an executable named ***svchost.com*** located in the Windows directory.

The executable presented several indicators of malicious activity:

Unknown digital signature.
VirusTotal detection ratio of 66/68.
Microsoft Defender detection: **RansomWin32/BigHead!MTB.**
Approximate file size of 40 KB.

An additional executable, **FINDVO-1.EXE**, was identified in a Windows temporary directory and was observed executing under the SYSTEM security context.

Process tree analysis also identified activity involving Windows Azure Guest Agent and Custom Script Handler components.

These findings warrant treating the simulated incident as a suspected malware compromise involving potential persistence and ransomware-related activity.

Successful file encryption, data exfiltration, and lateral movement were not established by the available evidence.

**4. Key Investigation Findings**

Finding	Description
Registry activity	Suspicious OneDrive startup entry
Executable 1	**svchost.com**
Executable 2	**FINDVO-1.EXE**
Malware detection	**RansomWin32/BigHead!MTB**
VirusTotal	**66/68** detections
Execution context	**NT AUTHORITY\SYSTEM**
Additional components	Azure Guest Agent and Custom Script Handler
Overall assessment	Suspected malware compromise

**5. MITRE ATT&CK Mapping**

Technique	Name	Finding
**T1112**	Modify Registry	Suspicious registry activity
**T1547.001**	Registry Run Keys / Startup Folder	Potential registry-based persistence

Technique mappings are based on observed or suspected behaviors and should be validated against the original lab telemetry.

**6. Investigation Workflow**

The investigation followed a structured SOC workflow:

Alert identification and triage.
Initial severity assessment.
Registry activity investigation.
Suspicious executable identification.
Malware classification review.
Process tree investigation.
Privilege context analysis.
MITRE ATT&CK mapping.
Impact assessment.
Incident response recommendations.

**7. Incident Response Recommendations**

Containment
Isolate the simulated endpoint.
Validate network isolation.
Preserve forensic evidence.
Identify related indicators.
Investigation
Collect SHA1 and SHA256 hashes.
Review process execution trees.
Investigate registry modifications.
Examine Windows event logs.
Review Azure Guest Agent activity.
Investigate network connections.
Eradication and Recovery
Quarantine confirmed malicious files.
Remove unauthorized persistence.
Reset potentially compromised credentials where appropriate.
Perform comprehensive endpoint scans.
Reimage if system integrity cannot be trusted.
Post-Incident Monitoring
Monitor registry modifications.
Monitor suspicious executable creation.
Investigate abnormal SYSTEM-level execution.
Search for matching indicators.


**8. Tools and Technologies**

Microsoft Defender for Endpoint

VirusTotal

Windows Registry

Windows Event Viewer

Microsoft Azure Guest Agent

MITRE ATT&CK Framework

PowerShell

SOC incident response methodology


**9. Skills Demonstrated**
    
Security alert triage
Endpoint Detection and Response (EDR)
Windows registry investigation
Malware analysis fundamentals
Process tree analysis
Privileged execution investigation
IOC identification
MITRE ATT&CK mapping
Incident severity assessment
Incident response documentation


**10. Project Disclaimer**

This project is a simulated cybersecurity training exercise developed for educational purposes and professional portfolio presentation.

It does not represent an actual organizational breach, confirmed ransomware infection, or professional incident response engagement.

No actual malware samples, confidential organizational information, credentials, or sensitive forensic data should be distributed through this repository.

**Project:** SOC Lab Incident 1375

**Role:** SOC Analyst – Training Simulation

**Platform:** Microsoft Defender for Endpoint

**Framework:** MITRE ATT&CK

**Classification:** Educational Cybersecurity Portfolio Project

**Status:** Investigation Documented

