# Phishing Email Analysis and IOC Investigation

## Objective

The objective of this project was to analyze suspicious phishing email samples and identify Indicators of Compromise (IOCs) including spoofed domains, malicious URLs, suspicious attachments, and email authentication anomalies.

---

# Lab Environment

| Component | Details |
|---|---|
| Analysis Type | Phishing Email Investigation |
| Environment | Virtualized Home Lab |
| Platforms Used | TryHackMe SOC Labs |
| Investigation Focus | Email Headers, URLs, Sender Analysis |
| Detection Type | Phishing / Social Engineering |

---

# Tools Used

VirusTotal
MXToolbox
EML Analyzer
TryHackMe Labs

---

# Investigation Steps

## 1. Collected Suspicious Email Samples

Phishing email samples were collected from TryHackMe phishing analysis labs for investigation and IOC identification.

---

## 2. Analyzed Sender Information

Investigated sender email addresses and domain reputation to identify spoofing attempts and suspicious activity.

Checks performed:
- Sender domain verification
- WHOIS lookup
- Domain reputation analysis

---

## 3. Inspected Email Headers

Analyzed email headers to verify:
- SPF authentication
- DKIM validation
- Return-Path anomalies
- Originating mail server IP addresses

---

## 4. Investigated URLs and Attachments

Extracted suspicious URLs and attachments from phishing emails and analyzed them using:
- VirusTotal
- MXToolbox
- VirusTotal
- Safe browsing analysis

---

## 5. Identified Indicators of Compromise (IOCs)

### Suspicious Domain
```text
example-login-security.com
```

### Malicious URL
```text
http://fake-login-alert.example
```

### Suspicious Sender
```text
support@security-alert-mail.com
```

---

# Findings

- Suspicious sender behavior was identified.
- Email authentication failures were detected.
- Multiple phishing indicators were observed.
- URL reputation analysis identified potentially malicious activity.
- The email samples demonstrated common phishing and social engineering techniques.

---

# Skills Demonstrated

- Phishing Email Analysis
- IOC Investigation
- Email Header Analysis
- Threat Intelligence Basics
- URL Reputation Analysis
- OSINT Investigation
- Security Investigation Workflow

---

# MITRE ATT&CK Mapping

| Technique | ID |
|---|---|
| Phishing | T1566 |
| Spearphishing Link | T1566.002 |

---

# TryHackMe Labs Referenced

- Phishing Emails 1
- Phishing Emails 2

---

# Future Improvements

- Analyze attachments in sandbox environments
- Build automated phishing detection rules
- Expand IOC correlation capabilities
- Integrate phishing alerts into SIEM dashboards

---

# Conclusion

This project demonstrates a basic SOC investigation workflow involving phishing email analysis, IOC identification, header inspection, and threat intelligence investigation using industry-standard tools and phishing simulation labs.
