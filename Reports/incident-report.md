# SOC Lab Case 1375: Suspicious registry activity and a BigHead detection

**Original investigator:** Gatien Kamba · **Report date:** December 14, 2026  
**Platform:** Microsoft Defender for Endpoint · **Environment:** simulated Windows endpoint  
**Initial alert severity:** Medium · **Analyst recommendation:** High; escalate for investigation

## 1. Summary

Microsoft Defender flagged unusual activity in a Windows auto-start registry location on the lab endpoint. The investigation surfaced a OneDrive startup entry, a BigHead malware detection on a file named `svchost.com`, and process activity involving a temporary executable and Azure guest components. The combination warrants containment and escalation in the simulation. Encryption, exfiltration, lateral movement and the initial access route were not established.

## 2. Alert triage and scope

The lab ticket captured the initial alert. Follow the corresponding Defender case to see what the platform associated with it.

![Ticket intake](../Ticket%20alert.png)

**Figure 1. Ticket intake.** The lab ticket identifies the alert, its initial Medium severity and XDR as the source. Ticket incident 2647 and Defender case 1375 are separate identifiers for the records shown.

![Defender alerts list](../asep%20registry%201.png)

**Figure 2. Defender alerts list.** The Alerts view for case 1375 shows one alert about an auto-start registry location on the lab endpoint. It does not establish ransomware impact.

![Incident graph overview](../Screenshot%202026-12-14%20163614.png)

**Figure 3. Incident graph overview.** Defender groups the endpoint, users, files, processes and a OneDrive-related entity. The connections guide investigation; the diagram alone does not establish causation.

**Timeline note:** The ticket explicitly labels its activity timestamps UTC. The Defender graph shows display times without a zone in these captures. Reconcile both against the raw event export before putting them on one timeline. The evidence below is grouped by finding, not by a verified sequence of every event.

## 3. Registry and startup finding

Defender recorded a change to a OneDrive startup value in the current-user registry hive. Investigate the old and new resolved paths and the file identity before concluding that an unauthorized binary was configured to persist.

![OneDrive startup registry entry](../process%20tree%201.png)

**Figure 4. OneDrive startup registry entry.** The expanded event shows the OneDrive registry value, including the original and updated data. The entries appear to use different path representations; the screenshot does not by itself establish that the target changed or that persistence succeeded.

## 4. File and process findings

### BigHead detection

Use the file-creation event for process context and the artifact verdict for the malware identification. Scope the 66/68 result to the artifact shown.

![Suspicious file creation](../Screenshot%202026-12-14%20164100.png)

**Figure 5. Suspicious file creation.** Defender attributes creation of a file named `svchost.com` to `CustomScriptHandler.exe` and shows an unknown signer and a 66/68 reputation result. The process relationship is a lead, not proof that the Azure extension was compromised.

![BigHead signature](../Screenshot%202026-12-14%20164412.png)

**Figure 6. BigHead signature.** Defender labels this `svchost.com` artifact `Ransom:Win32/BigHead!MTB`; the same panel shows 66/68. This supports the malware classification of the artifact, not a conclusion that files were encrypted.

### Related process activity

The process views show different execution contexts and file references. The lab evidence supports further investigation into the temporary file and Azure components, but does not independently establish the initial access route, authorization of the deployment, or a complete execution chain.

![Process context and OneDrive reference](../process%20tree%202.png)

**Figure 7. Process context and OneDrive reference.** A separate process event shows `svchost.com` referencing a OneDrive updater and records high-integrity execution. Correlate by file hash rather than treating every same-named artifact as identical.

![SYSTEM context and temporary-file reference](../FINDVO-1.EXE.png)

**Figure 8. SYSTEM context and temporary-file reference.** The expanded event identifies `svchost.com` as the process running under SYSTEM and shows a temporary file referenced in its command line. This view alone does not establish that the referenced file ran as a separate SYSTEM process.

![Related files and case identifiers](../Screenshot%202026-12-14%20164340.png)

**Figure 9. Related files and case identifiers.** Defender lists the temporary executable metadata and related file entries, some with different verdicts despite having the same visible filename. The lower panel shows case 1375 and incident 2647.

### Separate OneDrive file verdict

Treat the OneDrive detection as a separate artifact. Correlate by hash and path, not name alone.

![Separate OneDrive artifact](../Screenshot%202026-12-14%20164500.png)

**Figure 10. Separate OneDrive artifact.** Defender assigns a separate Trojan verdict to the specific `OneDrive.exe` artifact shown. The 0/0 VirusTotal field has no scan count to interpret; it does not clear the Defender finding or apply to every OneDrive binary.

## 5. Evidence inventory and ATT&CK mapping

![Evidence inventory](../all%20evidence.png)

**Figure 11. Evidence inventory.** The case inventory lists seven items: three files, three processes and one registry value. The verdicts are useful for triage, but the screenshot does not show that remediation was completed.

| Technique | Basis and limitation |
| --- | --- |
| T1112, Modify Registry | Defender shows a registry value update involving OneDrive. |
| T1547.001, Registry Run Keys / Startup Folder | The startup entry supports a potential persistence finding. Successful persistence was not demonstrated. |

![ATT&CK reference matrix](../MITRE%20ATT%26CK.png)

**Figure 12. ATT&CK reference matrix.** The matrix gives context for classifying observed behavior. The Defender registry event supplies the incident evidence; the matrix itself does not confirm a technique occurred.

## 6. Impact and recommended response

- **Contain:** Recommend isolating the simulated endpoint, notifying incident response and preserving evidence before remediation.
- **Investigate:** Export the raw event timeline, correlate file hashes and parent-child process records, and compare the Azure activity against authorized deployment logs. Check other endpoints for matching indicators. Verify any hashes copied from the screenshots against the underlying records; confirm SHA-256 from an approved source if required.
- **Recover:** Use the approved response procedure for confirmed malicious files and unauthorized startup entries. Verify that containment and cleanup worked before restoring service.
- **Status:** Escalation recommended. These screenshots do not verify completed containment or remediation, or prove encryption, data theft or movement to another endpoint.

## Appendix: Supplemental screenshots

<details>
<summary>Alternate ticket view and background research</summary>

![Alternate intake view](../Screenshot%202026-12-14%20163346.png)

**Figure 13. Alternate intake view.** This wider capture shows the same ticket as Figure 1. It is retained for context and should not be counted as a second alert.

![Background search only](../wrong%20file%20extension.png)

**Figure 14. Background search only.** This is a Google AI Overview about the filename, not lab telemetry or a verified malware verdict. Use the Defender artifact details for the report’s finding.

</details>

*Source: [Gatien Kamba’s original incident report](https://github.com/gatienkg/SOC-Lab-Incident-1375-BigHead-Ransomware/blob/main/Reports/incident-report.md). This draft documents a training simulation, not an actual organizational incident.*
