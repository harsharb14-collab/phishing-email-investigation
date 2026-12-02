# Phishing Email Investigation Lab

**Project by Harsha Bidarakoppa**

A defensive, beginner-friendly SOC investigation lab that demonstrates how to triage a suspicious email, inspect its headers, identify indicators of compromise (IOCs), assess risk, and write an incident report.

> **Lab safety:** All names, IP addresses, domains, and message content in this repository are fictional. The reserved `.test` domain and documentation IP ranges are used for training. No live malicious links or payloads are included. This is a simulated investigation, not evidence from a real incident.

## Objectives
- Review sender, reply-to, subject, and authentication clues.
- Identify social-engineering indicators.
- Extract and classify observable IOCs.
- Record findings and recommend containment steps.
- Produce a concise SOC-style incident report.

## Repository contents
- `sample_email/suspicious_email.eml` — fictional email sample.
- `data/ioc_register.csv` — extracted indicators and analyst disposition.
- `reports/investigation_report.md` — worked investigation and conclusions.
- `checklist/triage_checklist.md` — repeatable analyst checklist.

## Investigation workflow
1. Preserve the original message and work on a copy.
2. Inspect the visible sender and the full `From`, `Reply-To`, and `Return-Path` fields.
3. Review SPF, DKIM, and DMARC results when available. Do not assume missing headers mean a pass or fail.
4. Check urgency, unexpected attachments, credential requests, and mismatched sender identities.
5. Extract domains, IPs, attachment names, and hashes where available.
6. Record each indicator, its source, confidence, and disposition.
7. Recommend containment and user communication; escalate uncertain findings.

## Key learning
Email display names can be spoofed. A suspicious message should be assessed using multiple signals rather than one field alone. Never open an unexpected attachment or follow a suspicious link during triage.

## How to use
Read the sample email, follow the checklist, then compare your findings with the worked report and IOC register. Try writing your own report before reading the example.

## Tools and concepts
Email header analysis, SPF/DKIM/DMARC, IOC extraction, phishing triage, incident documentation, SOC workflow.

## Disclaimer
This project is for authorized defensive education only. The sample is synthetic and does not represent a real organization or incident.
