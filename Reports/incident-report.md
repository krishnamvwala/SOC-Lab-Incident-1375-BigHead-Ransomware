## Investigation ID 1375
Anomaly Detected in ASEP Registry

**Report Title: Suspicious Registry Modification and Potential Ransomware Activity on desktop-1**

## Investigation Type: Simulated SOC Investigation – Cybersecurity Training Lab

Date of Report: December 14, 2026

Reported By: **Gatien Kamba**

Investigation Platform: Microsoft Defender for Endpoint

Severity Level: High – Recommended Escalation



**1. Report Title**

Suspicious Registry Modification and Potential Ransomware Activity on desktop-1.

**2. Date of Report**

December 14, 2026.

**3. Reported By**

SOC Analyst – SOC-Administrator.

**4. Severity Level**

High – Recommended Escalation

Microsoft Defender for Endpoint initially assigned the incident Medium severity. However, the detection of a suspicious executable identified as ***RansomWin32/BigHead!MTB***, combined with registry-based persistence indicators and SYSTEM-level execution, warrants escalation to High severity or Critical depending on organizational incident response procedures.

**5. Summary of Findings**

Microsoft Defender for Endpoint generated an alert titled ***"Anomaly detected in ASEP registry"*** on the endpoint desktop-1.

The investigation identified suspicious registry activity involving a ***OneDrive*** startup entry configured to execute ***OneDrive.exe*** in the background. Additional investigation revealed suspicious executable files, including svchost.com, located in the Windows directory.

The ***svchost.com*** executable presented several indicators of compromise:

Unknown digital signature.
VirusTotal detection ratio of ***66/68.***
Microsoft Defender detection: ***RansomWin32/BigHead!MTB.***
File size of approximately 40 KB.
Last modified date of December 14, 2026.

Another suspicious executable, ***FINDVO-1.EXE***, was identified in the Windows temporary directory and executed under the NT AUTHORITY\SYSTEM security context.

Process tree analysis also identified activity involving ***WindowsAzureGuestAgent.exe*** and ***CustomScriptHandler.exe***, suggesting a possible connection to an Azure virtual machine guest agent or custom script extension.

Based on the available evidence, the incident is classified as a suspected malware compromise involving potential registry-based persistence and possible ransomware activity.

There is currently insufficient evidence to confirm successful ransomware encryption, data exfiltration, or lateral movement.

**6. Investigation Timeline**

**17:43:37 (UTC-5):** First suspicious activity recorded by Microsoft Defender for Endpoint.

**17:43–17:45 (UTC-5):** Suspicious registry and executable activity observed on desktop-1.

**17:45:06 (UTC-5):** Last activity associated with the alert recorded.

**17:50:51 (UTC-5):** Security incident created in Microsoft Defender for Endpoint.

**During investigation:** Suspicious svchost.com executable identified with a VirusTotal detection ratio of 66/68.

**During investigation:** Microsoft Defender identified the executable as RansomWin32/BigHead!MTB.

**During investigation:** FINDVO-1.EXE identified executing under the SYSTEM security context.

**During investigation:** Process tree analysis identified possible involvement of Azure Guest Agent and Custom Script Handler components.


**7. Who, What, When, Where, Why, How?**

##***Who***

Associated account: **SOC-Administrator**

Execution context: **NT AUTHORITY\SYSTEM**

Affected endpoint: **desktop-1**

##***What***

Microsoft Defender detected suspicious registry activity associated with a OneDrive startup entry.

Further investigation identified:
Suspicious executable: svchost.com

Additional executable: FINDVO-1.EXE

Potential registry-based persistence.

Suspicious SYSTEM-level process execution.

Potential ransomware-related activity.

##***When***

First activity: December 14, 2026, 5:43:37 PM.

Last activity: December 14, 2026, 5:45:06 PM.

Incident creation: December 14, 2026, 5:50:51 PM.


##***Where***

**Affected endpoint:** desktop-1.

**Relevant file locations:**

C:\Windows\svchost.com 

C:\Windows\Temp\3582-490\FINDVO-1.EXE 

C:\Users\SOC-ADMIN1\AppData\Local\MICROS1\OneDrive\OneDrive.exe 


**Relevant registry information:**

**Registry hive:** HKEY_CURRENT_USER 

**Value name:** OneDrive 

**Executable:** OneDrive.exe

**Argument:** /background

##***Why***

The exact reason for the activity has not been established.
The registry modification may have been intended to establish persistence by allowing an executable to launch automatically during user login.
The suspicious executable activity suggests a possible malware infection involving ransomware.
The involvement of Azure Guest Agent and Custom Script Handler requires further investigation to determine whether the activity originated from an authorized administrative deployment or an unauthorized execution.

##***How***

The observed activity involved:
Modification or creation of a Windows registry startup entry.
Execution of a suspicious executable named svchost.com.
Execution of FINDVO-1.EXE from the Windows temporary directory.
Process activity involving Windows services and Azure guest agent components.

The initial access mechanism and exact execution chain remain undetermined.

**8. MITRE ATT&CK Techniques**

***T1112*** – Modify Registry: Suspicious modification or creation of a Windows registry entry associated with the OneDrive executable.

***T1547.001***– Registry Run Keys / Startup Folder: Potential persistence mechanism through a registry startup entry configured to automatically launch OneDrive.exe in the background.

These techniques are based on the behaviors observed during the investigation. Additional MITRE ATT&CK techniques should only be assigned when supported by further forensic evidence.

**9. Impact Assessment**

Overall Risk: ***High Concern***

***The incident presents several security risks:***

Potential persistence: The suspicious registry activity may allow an executable to launch automatically during user login.
Potential ransomware infection: Microsoft Defender identified svchost.com as RansomWin32/BigHead!MTB.
Malicious executable activity: The VirusTotal detection ratio of 66/68 strongly supports treating the file as malicious.
Privileged execution: FINDVO-1.EXE was observed executing under the SYSTEM security context.
Potential infrastructure compromise: The involvement of Azure Guest Agent and Custom Script Handler requires validation.

***Potential consequences include:***

File encryption and disruption of business operations.

Unauthorized system modifications.

Privileged access abuse.

Additional malware deployment.

Potential compromise of other endpoints.


There is insufficient evidence to confirm data exfiltration, successful encryption, or lateral movement.

**10. Recommendations / Next Steps**

## **Phase 1 – Containment**

Isolate desktop-1 using Microsoft Defender for Endpoint.
Confirm that network isolation is successful.
Notify the Incident Response team.
Identify other endpoints with matching file hashes or execution behavior.
Preserve forensic evidence before performing destructive remediation.

## **Phase 2 – Investigation**

Collect SHA1 and SHA256 hashes of svchost.com and FINDVO-1.EXE.
Review the complete process execution tree and command-line arguments.
Investigate the OneDrive registry modification.
Review Windows Security, PowerShell, Microsoft Defender, and Sysmon logs where available.
Examine Azure Guest Agent and Custom Script Extension deployment logs.
Determine the initial delivery mechanism.
Review DNS requests, network connections, and outbound traffic.
Search the environment for matching file hashes and other indicators of compromise.

## **Phase 3 – Eradication and Recovery**

Quarantine or remove confirmed malicious files using approved EDR procedures.
Remove unauthorized persistence mechanisms.
Reset potentially compromised credentials if compromise is established.
Perform a full endpoint security scan.
Reimage the endpoint if system integrity cannot be trusted.
Restore business operations only after confirming the endpoint is clean.

##**Phase 4 – Post-Incident Monitoring**

Monitor for recurring registry modifications.
Monitor suspicious executable creation in Windows TEMP directories.
Monitor abnormal SYSTEM-level process execution.
Search Microsoft Defender for similar indicators across the environment.
Document findings and update detection rules where appropriate.

**11. Attachments / Evidence**

Microsoft Defender Alert: Screenshot of the "Anomaly detected in ASEP registry" alert.
Registry Information: Evidence of the OneDrive startup registry entry under HKEY_CURRENT_USER.
Suspicious Executable: File C:\Windows\svchost.com.
Additional Executable: File C:\Windows\Temp\3582-490\FINDVO-1.EXE.
Malware Classification: Microsoft Defender detection identifying svchost.com as RansomWin32/BigHead!MTB.
VirusTotal Results: Detection ratio of 66/68 for svchost.com.
Process Tree: Evidence showing activity involving services.exe, WindowsAzureGuestAgent.exe, cmd.exe, CustomScriptHandler.exe, svchost.com, and FINDVO-1.EXE.
File Hashes: SHA1 and SHA256 values pending collection.
Windows Event Logs: Security, PowerShell, Microsoft Defender, and Sysmon logs pending collection.
Azure Logs: Azure Guest Agent and Custom Script Extension deployment logs pending review.
12. Report Status

Status: Escalated – Open

The incident should be escalated to the Incident Response team for immediate containment and further forensic investigation.

The incident must remain open until:

The suspicious activity has been contained.
Malicious files have been investigated and addressed.
Unauthorized persistence mechanisms have been removed.
The initial access mechanism has been investigated.
The endpoint has been verified as clean.
The possibility of additional compromised endpoints has been assessed.

**Final SOC Assessment**

Based on the available evidence, this incident should be treated as a suspected malware compromise involving potential registry-based persistence and ransomware-related activity.

The most significant indicator is the detection of svchost.com, which Microsoft Defender classified as RansomWin32/BigHead!MTB and which had a VirusTotal detection ratio of 66/68.

The combination of suspicious executable activity, potential registry persistence, and SYSTEM-level execution warrants immediate escalation and containment.

Final Recommendation: Escalate the incident to the Incident Response team, isolate the affected endpoint, preserve forensic evidence, and investigate the potential ransomware infection before restoring normal operations.


Prepared by: **Gatien Kamba** – Training Simulation

Investigation Platform: Microsoft Defender for Endpoint

Report Classification: Simulated Security Incident Documentation – Educational Use

##**Simulation Disclaimer**

This investigation was conducted as part of a cybersecurity training exercise through an online school/community lab.

The report preserves the original investigation findings and technical observations from the simulated scenario. It does not represent an actual security incident at an employer, client, or real-world organization.
