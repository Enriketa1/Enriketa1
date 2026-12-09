<div align="center">

<a href="https://enriketa1.github.io/"><img src="assets/profile-banner-silver.svg" width="100%" alt="Enriketa Hoxha — SOC Analyst and Independent Researcher"/></a>

**[Website](https://enriketa1.github.io/)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/enriketahoxha)** &nbsp;·&nbsp; **[ORCID](https://orcid.org/0009-0005-0464-2494)** &nbsp;·&nbsp; **[Preprint](https://doi.org/10.5281/zenodo.24910901)**

</div>

## About

I'm a **SOC analyst at [Stargrid Solutions](https://www.stargridsolutions.com)** and an independent researcher in New York. I study whether security machine learning holds up outside the lab: on new data sources, over time, and without leaked answers.

- **Now:** security monitoring, alert triage, incident response and Microsoft 365 security at Stargrid Solutions
- **Researching:** cross-dataset generalization, data leakage and label bias in ML for security
- **Background:** M.S. Cybersecurity (Pace University) · B.S. Software Engineering (Epoka University) · CompTIA Security+

## Research

### [Beyond Accuracy: Evaluating Cross-Dataset Generalization and Data Leakage in NLP-Based Email Classification](https://doi.org/10.5281/zenodo.24910901)

`Preprint` `December 2026` `Not peer reviewed`

Email classifiers that look near-perfect on a mixed test set score much lower when tested on data sources they never saw in training. This study compares pooled and source-held-out evaluation of TF-IDF classifiers, controlling for overlapping text templates.

| Logistic regression | F1 |
| :--- | ---: |
| Pooled evaluation | **0.9863** |
| Cross-source evaluation (mean, templates excluded) | **0.8059** |
| **Gap** | **−18.0 points** |

📄 [Paper (PDF)](https://github.com/Enriketa1/ai-phishing-detection/blob/main/phishing_revised_preprint.pdf) · 🔗 [DOI](https://doi.org/10.5281/zenodo.24910901) · 💻 [Code & results](https://github.com/Enriketa1/ai-phishing-detection)

### Temporal Leakage and Label Bias in Machine-Learning Vulnerability Prioritization

`Work in progress`

How the timing of vulnerability information and incomplete outcome labels can inflate retrospective ML evaluation, using NVD records and the CISA Known Exploited Vulnerabilities catalog.

## Experience

| Role | Organization | Dates |
| :--- | :--- | :--- |
| **SOC Analyst** | [Stargrid Solutions](https://www.stargridsolutions.com) · New York | Jul 2026 – Present |
| Junior Cybersecurity Analyst | [NeaTech Solutions](https://neatechsolutions.com/) · Remote | Sep 2025 – Jul 2026 |
| Junior Cybersecurity Analyst | [ISSAT](https://issat.al/en/) · Tirana, Albania | Jan 2022 – Jun 2023 |

## Projects

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**ai-phishing-detection**](https://github.com/Enriketa1/ai-phishing-detection) | Code and results for the *Beyond Accuracy* preprint | Python · NLP |
| [**ml-intrusion-detection**](https://github.com/Enriketa1/ml-intrusion-detection) | ML intrusion detection on UNSW-NB15 with overlap auditing and sensitivity analysis | Python · ML |
| [**kev-risk-dashboard**](https://github.com/Enriketa1/kev-risk-dashboard) | Interactive dashboard for CISA Known Exploited Vulnerabilities | Python · Streamlit |
| [**wazuh-sysmon-detection-engineering**](https://github.com/Enriketa1/wazuh-sysmon-detection-engineering) | Windows telemetry with Sysmon, Wazuh SIEM integration and custom detections | Wazuh · Sysmon |
| [**defender-xdr-threat-hunting**](https://github.com/Enriketa1/defender-xdr-threat-hunting) | KQL hunts across endpoint, network and identity data | KQL · Defender XDR |
| [**m365-security-investigation-lab**](https://github.com/Enriketa1/m365-security-investigation-lab) | Email header analysis and identity investigations in Microsoft 365 | M365 · Identity |
| [**soc-alert-triage-lab**](https://github.com/Enriketa1/soc-alert-triage-lab) | Alert triage and incident investigations with case documentation | SIEM · IR |

## Skills

**Languages** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![KQL](https://img.shields.io/badge/KQL-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Data & ML** &nbsp;
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**SIEM & detection** &nbsp;
![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Defender XDR](https://img.shields.io/badge/Defender_XDR-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-65A637?style=flat-square&logo=splunk&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-3595F9?style=flat-square&logo=wazuh&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-00A4EF?style=flat-square&logo=windows&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-C33C3C?style=flat-square&logo=mitre&logoColor=white)

**Network & testing** &nbsp;
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square&logo=gnometerminal&logoColor=white)
![Nessus](https://img.shields.io/badge/Nessus-00A6E0?style=flat-square&logo=tenable&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Credentials

**CompTIA Security+** (SY0-701) · Jan 2025 – Jan 2028 · [Verify](http://verify.CompTIA.org) with code `BFG577DQ6EQEQTCS`

---

<sub>Public projects use lab, simulated or sanitized data. Research results reflect their current publication status.</sub>
