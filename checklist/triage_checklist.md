# Phishing Email Triage Checklist

- [ ] Preserve the original message and record when/how it was received.
- [ ] Review sender display name and full sender address.
- [ ] Compare `From`, `Reply-To`, and `Return-Path`.
- [ ] Review authentication results (SPF, DKIM, DMARC) if full headers are available.
- [ ] Check for urgency, threats, unexpected requests, and credential harvesting.
- [ ] Identify links and attachments without opening or executing them.
- [ ] Defang URLs before documenting or sharing them.
- [ ] Extract available domains, IPs, filenames, and hashes.
- [ ] Record evidence, confidence, and limitations.
- [ ] Recommend blocking/quarantining and password reset only where justified by evidence.
- [ ] Escalate uncertain or potentially compromised cases.
- [ ] Document user impact and closure criteria.

## Important
Do not click suspicious links, open unexpected attachments, or upload confidential email content to public scanning services. Follow your organization's incident-response policy.
