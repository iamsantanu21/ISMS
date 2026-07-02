# ISMS — Information Security Management & Standards

Coursework and assignment submissions for the **Information Security Management and Standards (ISMS)** course, M.Tech. Network & Information Security, Pondicherry University. This repository holds the assignment write-ups (Word + PDF) and supporting audit evidence. It is a **documents-only** repository — there is no source code.

## Contents

| File | Assignment | Topic |
|------|-----------|-------|
| `Assignmemt ISMS.docx` / `.pdf` | Assignment II | **Banking Information System (BIS)** — risk management and control selection exercise. |
| `Assignment 2.docx` | Assignment III | **DVWA security audit with OWASP ZAP** (Word version — note the filename; its content is the Assignment III write-up). |
| `Assignment 3.pdf` | Assignment III | **DVWA security audit with OWASP ZAP** (final PDF). |
| `zap_report.pdf` | Assignment III evidence | The raw **OWASP ZAP scan report** (ZAP 2.16.1) generated from the audit. |

### Assignment II — Banking Information System
A full information-security management exercise built around a banking system, covering:

- **System definition & categorization** — classifying 10 data types under **FIPS 199** for Confidentiality, Integrity, and Availability, then deriving the system security baseline.
- **Control selection** — choosing mandatory controls from the **FIPS 200 / NIST SP 800-53** control families for that baseline.
- **Security plan** — documenting the system and controls per **NIST SP 800-18**.
- **Risk analysis** — qualitative threat analysis plus quantitative **Annual Loss Expectancy (ALE)** calculations (AV → EF → SLE → ARO → ALE).
- **Business continuity & availability** — ranking critical business functions and planning for availability during disruption.

### Assignment III — Web Application Security Audit
A hands-on security audit of the **Damn Vulnerable Web Application (DVWA)** using the open-source scanner **OWASP ZAP**. Covers what a security audit is and its purpose, the **NIST 800-53** control families, the scanning methodology, and the findings. `zap_report.pdf` is the tool-generated report backing the write-up, summarizing alerts by risk and confidence (Medium/Low/Informational) for the scanned `http://localhost` target.

## Notes

- These are academic submissions; the `.docx` files are the editable sources and the `.pdf` files are the final rendered versions.
- Filename caveat: `Assignment 2.docx` actually contains the **Assignment III** (OWASP ZAP) content — the Word and PDF pairs don't line up by number, so refer to the table above by topic.
- The ZAP report describes vulnerabilities found in a deliberately vulnerable practice application (DVWA) running locally; it is coursework evidence, not a report on a production system.
