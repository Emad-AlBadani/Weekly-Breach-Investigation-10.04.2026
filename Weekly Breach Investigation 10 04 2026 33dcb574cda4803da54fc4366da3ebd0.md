# Weekly Breach Investigation 10.04.2026

<aside>
🛡️

**Weekly Breach Investigation**

- Breach: **China-Linked Storm-1175 Exploits Zero-Days to Rapidly Deploy Medusa Ransomware**
- Date opened: **Apr 07, 2026**
- Source: [https://thehackernews.com/](https://thehackernews.com/)
</aside>

## 1. Executive Summary

> **What happened?**
Storm-1175, a China-linked financially motivated threat actor, is conducting high-velocity ransomware campaigns by weaponizing zero-day and N-day vulnerabilities in internet facing enterprise systems before patches are widely adopted.
> 

> **Who was affected?**
Organizations across healthcare, education, finance, and professional services in the US, UK, and Australia have been heavily impacted.
> 

> **What was the impact?**
The group moves from initial exploitation to full Medusa ransomware deployment in as little as 24 hours, using double extortion encrypting and threatening to leak stolen data.
> 

## 2. Attack Timeline

<aside>
⌛

- **Late 2023 present Storm-1175 begins systematically exploiting N-day vulnerabilities (16+ CVEs) across platforms including Microsoft Exchange, Ivanti, CrushFTP, JetBrains TeamCity, and BeyondTrust to achieve initial access via unauthenticated web-facing entry points**
</aside>

<aside>
⌛

- **During exploitation, the attacker drops a web shell or remote access payload, creates new user accounts, and installs RMM tools like Atera, AnyDesk, MeshAgent, or Level RMM. They use Impacket for lateral movement and credential theft, compress data with Bandizip, exfiltrate it via Rclone, and disable Microsoft Defender Antivirus to avoid detection.**
</aside>

<aside>
⌛

- **Within 24 hours to 6 days, the attacker deploys ransomware across the network using PDQ Deployer (RunFileCopy.cmd) or Group Policy. Medusa ransomware is then used to encrypt systems, and the breach is later publicly disclosed in the Microsoft Threat Intelligence blog on April 6, 2026.**
</aside>

## 3. MITRE ATT&CK Mapping

| **Tactic** | **Technique** | **ID** |
| --- | --- | --- |
| Initial Access | Exploit Public-Facing Application (GoAnywhere CVE-2025-10035, SmarterMail CVE-2026-23760, BeyondTrust CVE-2026-1731) | T1190 |
| Execution | Command and Scripting Interpreter / PDQ Deployer for payload delivery | T1059 |
| Impact | Data Encrypted for Impact (Medusa RaaS) + Exfiltration via Rclone | T1486 / T1567 |

## 4. Detection Opportunities

<aside>
💡

- **Log source:** Web server logs, Windows Event Logs (account creation 4720), EDR telemetry, network egress logs.
</aside>

<aside>
💡

- **Detection rule:** Alert on new local admin account creation following web shell activity; flag execution of Rclone.exe or Bandizip.exe; detect RMM tools like AnyDesk or MeshAgent launched from unusual parent processes; monitor PDQ Deployer running command scripts such as RunFileCopy.cmd.
</aside>

<aside>
💡

- **IOCs:** Detect exploit activity for CVE-2025-10035 and CVE-2026-23760 targeting GoAnywhere MFT and SmarterMail, monitor for Rclone exfiltration to attacker-controlled cloud endpoints, identify web shells on internet-facing applications, flag Medusa ransomware binaries, and look for Impacket artifacts on compromised hosts.
</aside>

## 5. Recommended Mitigations

> **Prioritize emergency patching of internet-facing systems especially GoAnywhere MFT, SmarterMail, BeyondTrust, CrushFTP and subscribe to CISA KEV alerts for rapid response.**
> 

> **Enforce allowlisting and MFA on all RMM tools; investigate and block any unauthorized deployments of Atera, AnyDesk, Level RMM, or MeshAgent.**
> 

> **Enable Microsoft Defender tamper protection and attack surface reduction (ASR) rules to prevent credential theft, web shell creation, and obfuscated script execution.**
> 

## 6. Analyst Notes

> What I learned
> 
> 
> <aside>
> 📋
> 
> - Speed is the entire strategy here. Storm-1175 doesn't linger, they weaponize vulnerabilities up to a full week before public disclosure, which means even a proactive patch team can still be caught off guard.
> </aside>
> 

> What surprised me
> 
> 
> <aside>
> 📋
> 
> - The use of Rclone for *real-time continuous* exfiltration throughout all attack stages, not just at the end, is particularly sophisticated. It means data is already gone long before ransomware even drops.
> </aside>
> 

> What I’d investigate further with internal access
> 
> 
> <aside>
> 📋
> 
> - With internal access, I'd focus on hunting Rclone execution, outbound traffic to cloud storage endpoints, and lateral movement via Impacket those are the clearest fingerprints in this kill chain.
> </aside>
> 

![image.png](image.png)

```jsx
@Emad Al-Baadani
```