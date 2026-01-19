# results-from-cvs-file
This is a script that will make a cvs file and make a quick text file of pentest audit. 

Pentest Results Parser & Reporting Tool

This repository contains a lightweight Python utility for parsing penetration‑testing form‑submission data and generating a summarized text‑based engagement report.

It reads a CSV file (pentest_results.csv) containing captured form‑submission metadata (IP, user‑agent, timestamps, etc.) and outputs a human‑readable report (pentest_report.txt).

🚀 Features

Parses pentest event data from a CSV file

Counts:


total events

top source IPs

most common user‑agents



Identifies first and last activity timestamps

Automatically generates a structured TXT report

Includes MITRE ATT&CK mapping

Provides security recommendations based on findings


📁 File Overview

results.py

Main script that:

Reads pentest_results.csv using csv.DictReader

Tracks IP frequency, user‑agent frequency, and timestamps

Writes a full pentest engagement report to pentest_report.txt

Prints a completion message upon success


📄 Input Format (pentest_results.csv)

Your CSV should contain at least the following fields:
```

timestamp,source_ip,user_agent
2025-08-10T12:33:00Z,192.168.1.10,Mozilla/5.0 ...
```

📤 Output (pentest_report.txt)

Example sections generated:
```
=== PENTEST ENGAGEMENT REPORT ===
Generated: 2026-01-19T18:32:59 UTC

== Engagement Summary ==
Total form submissions: 152
First activity: 2025-08-10T12:33:00Z
Last activity: 2025-08-11T09:21:44Z

== Top Source IPs ==
192.168.1.10: 44 submissions
...

== User-Agent Breakdown ==
32x Mozilla/5.0 ...
...

== Assessment ==
The application accepted credential-form submissions without technical controls...

== MITRE ATT&CK Mapping ==
T1566 – Phishing
TA0001 – Initial Access

== Recommendation ==
- Implement MFA
- Add anti-phishing banners
- Enforce DMARC, SPF, DKIM
- Monitor for lookalike domains
```
Usage
1. Place your CSV file

Make sure pentest_results.csv is in the same directory as results.py.

2. Run the script
```
python3 results.py
```

Retrieve the report

The script outputs:
```
[+] Report generated: pentest_report.txt
```
Open the file to view the results.

 Requirements
Python 3.7+
Standard library only — no external dependencies needed.

🛡️ Purpose
This tool is designed to help penetration testers and security analysts quickly summarize high‑volume phishing or credential‑harvesting engagement data.
It supports reporting requirements for internal assessments, red‑team engagements, and validation of detection capabilities.
