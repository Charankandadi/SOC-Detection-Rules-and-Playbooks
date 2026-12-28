# Playbook: Phishing Email Triage (SOC L1)

**MITRE ATT&CK Mapping:** T1566 (Phishing)

## 1. Initial Identification
- Extract email headers (`Return-Path`, `Received`, `SPF`/`DKIM`/`DMARC` results).
- Capture sender domain, subject line, and any URLs or attachments (do **not** open attachments directly).

## 2. Enrichment & Analysis
- Defang URLs and check reputation (VirusTotal, URLScan, Microsoft Defender).
- Check attachment file hashes against threat intelligence feeds.
- Search mail logs to identify all recipients who received the same message or sender.

## 3. Containment & Remediation
- Block sender address/domain and malicious URLs in email/proxy controls.
- Purge remaining copies from user mailboxes.
- If a user clicked or entered credentials: force password reset, revoke active sessions/tokens, and run an endpoint scan.

## 4. Documentation
- Record timeline, IOCs (domains, IPs, hashes), affected users, and actions taken.
- Update ticket status and share any new phishing indicators with the team.
