```
# [Timothy Bulla] | Defensive Cybersecurity &amp; SOC Operations
**Focus:** Blue Team Operations • Municipal Infrastructure Protection • Incident Triage
📍 Raleigh–Durham / Wake County, NC • 🔗 [LinkedIn](https://linkedin.com/in/timothybulla) • ✉️ [TimothyBulla@gmail.com]

---

### 🛡️ Professional Summary
Defensive cybersecurity practitioner specializing in security operations center (SOC) monitoring, endpoint telemetry, and incident triage aligned with the **CISA NICE Framework (Defensive Cybersecurity / PD-WRL-001)**. Currently completing the **Wake Tech Sentinel Cybersecurity Cohort**, featuring hands-on SIEM detection engineering, network forensics, and an upcoming 160-hour supervised security internship. Dedicated to practical, budget-conscious cyber defense that preserves public infrastructure availability, protects citizen data, and maintains operational continuity for local and state government agencies.

---

### 📋 Baseline Credentials &amp; Training Milestones
* **Wake Tech Sentinel Cybersecurity Bootcamp** | *Nov 2026 – July 2027*
  * Intensive, hands-on defensive security program covering enterprise networking, host forensics, and a **160-hour supervised SOC internship** (May – July 2027).
* **Cisco Certified Support Technician (CCST)** | *Cybersecurity &amp; Networking*
* **Certified Wireless IoT Solutions Administrator (CWISA-103)** | *Wireless, RF, &amp; IoT/OT Infrastructure*
* **CompTIA Security+** | *Target Completion: Mid-May 2027*
* **IBM SkillsBuild / Explore Emerging Tech** | *Enterprise Security Operations Badge*

---

### 🛠️ Technical Competencies &amp; Compliance Mapping
| Domain | Tools &amp; Telemetry | Frameworks &amp; Standards |
| :--- | :--- | :--- |
| **SIEM &amp; Monitoring** | Wazuh SIEM, Microsoft Sentinel (KQL), Splunk (SPL), Linux auth logs (`/var/log/auth.log`), Windows Event IDs | **NIST CSF 2.0:** Detect (DE.CM), Respond (RS.RP) |
| **Host &amp; Endpoint Security** | Microsoft Sysmon, File Integrity Monitoring (FIM), OpenVAS, CISA KEV Catalog | **NIST SP 800-53 Rev. 5:** AC-3, AU-6, IR-4 |
| **Network &amp; Traffic Defense** | VMware Workstation Pro (VMnet8 Virtual Switching), Wireshark, TCP/IP, DNS &amp; Egress Monitoring | **NIST SP 800-53 Rev. 5:** SC-7 (Boundary Protection) |
| **Wireless &amp; IoT Systems** | 802.11, BLE, Zigbee, VLAN Segmentation, Rogue IoT Device Detection | **CISA NICE:** PD-WRL-001 (Protection and Defense) |
| **Scripting &amp; Automation** | Python (Threat Intel APIs: VirusTotal, AbuseIPDB), Bash, PowerShell | **MITRE ATT&amp;CK Matrix:** Enterprise TTPs |

---

### 📁 Featured Defensive Projects &amp; Case Studies

#### 1. [Municipal Ransomware Defense &amp; Egress Monitoring Lab](./link-to-repo)
* **Real-World Threat Model:** Modeled after the July 2024 Town of Apex ransomware incident and unauthorized cloud exfiltration.
* **Architecture:** Segmented virtual network separating critical public utility billing platforms (eSuite) from general office IT and guest endpoints.
* **Detection Engineering:** Custom Wazuh XML rules alerting on authentication brute force (T1110), rapid encryption/file tampering via FIM (T1486), and DNS egress choke points targeting unapproved cloud storage domains (T1567).
* **Incident Response Runbook:** Standard operating procedure (SOP) covering host isolation, forensic log preservation for state task forces (NC Joint Cybersecurity Task Force / FBI), and manual billing continuity.

#### 2. [Open-Source Home SOC &amp; Endpoint Telemetry Lab (Wazuh)](./link-to-repo)
* **Stack:** Wazuh SIEM Manager (v4.14) deployed on Amazon Linux with Ubuntu Server (`ubuntu26-target-01`) and Windows 11 endpoints over a VMware NAT virtual switch (`VMnet8`).
* **Detection &amp; Analysis:** Configured live agent enrollment, SSH brute-force detection rules (Rules 5710/5763), and Windows Sysmon process creation tracking (Event ID 4688).
* **Taxpayer Value:** Demonstrates how small municipalities can establish 24/7 visibility and audit compliance with zero ongoing software licensing overhead.

#### 3. [Automated Tier 1 Phishing Triage &amp; Threat Intel Enrichment](./link-to-repo)
* **Workflow:** Python automation parsing email headers (SPF, DKIM, DMARC), extracting observed URLs/hashes, and querying VirusTotal and AbuseIPDB APIs.
* **Public-Service Impact:** Streamlines triage for high-volume municipal email environments, reducing manual analyst backlog and isolating suspicious domains.

#### 4. [Municipal IoT/OT Network Segmentation &amp; Rogue Device Audit](./link-to-repo)
* **Focus:** Applying CWISA wireless and IoT principles to municipal environments (smart water meters, public Wi-Fi, traffic cameras).
* **Deliverable:** Wireshark packet baselines, firewall access matrices, and automated alerts detecting rogue wireless bridges connecting to internal corporate LANs.

---

### 🎯 Public-Sector Defense Philosophy
&gt; *"Local government IT requires balancing strict regulatory compliance with finite taxpayer resources. Effective public-sector defense relies on early detection, proactive network segmentation, and clear communication to ensure uninterrupted delivery of critical citizen services."*

```
