# Threat Intelligence & Phishing Investigation Lab

![Status](https://img.shields.io/badge/Status-Completed-brightgreen) ![Tools](https://img.shields.io/badge/Tools-VirusTotal%20%7C%20URLScan%20%7C%20WHOIS-blue) ![Type](https://img.shields.io/badge/Type-Threat%20Intelligence-red)

## Overview

Investigated simulated phishing emails by analyzing headers, URLs, attachments, and sender infrastructure. Extracted IOCs and produced a structured incident report with containment and detection recommendations.

## Project Files

| File | Description |
|------|-------------|
| `Phishing_Investigation_Report.pdf` | Full report with IOCs, analysis, and containment recommendations |
| `Threat_Intel_Presentation.pptx` | Lab walkthrough with evidence and MITRE ATT&CK mapping |

## Investigation Methodology

- **Header Analysis** — Traced routing paths, identified spoofed domains, detected SPF/DKIM failures
- - **URL Analysis** — Submitted links to URLScan.io and VirusTotal; identified redirect chains
  - - **Attachment Analysis** — Extracted file hashes and cross-referenced against threat intel feeds
    - - **WHOIS Lookup** — Investigated domain registration age, registrar, and hosting
      - - **MITRE ATT&CK Mapping** — Mapped TTPs: T1566 Phishing, T1204 User Execution, T1071 C2
        - - **IOC Extraction** — Documented IPs, domains, file hashes, and URLs as actionable indicators
          - - **Incident Report** — Containment, user-awareness, and detection recommendations
           
            - ## Tools Used
           
            - | Tool | Purpose |
            - |------|---------|
            - | VirusTotal | File hash and URL reputation |
            - | URLScan.io | URL behavior analysis |
            - | WHOIS | Domain infrastructure lookup |
            - | MXToolbox | Email header and SPF/DKIM validation |
            - | MITRE ATT&CK Navigator | TTP mapping |
           
            - ## Skills Demonstrated
           
            - `Threat Intelligence` `Phishing Analysis` `IOC Extraction` `MITRE ATT&CK` `Email Forensics` `VirusTotal` `Incident Response`
           
            - ---

            **Associated with:** Roosevelt University — M.S. Cybersecurity & Information Assurance
            **Period:** Jan 2025 – Mar 2025
            **Author:** [Rethick Jeganathan](https://linkedin.com/in/rethick)
