# Day 35 – IOC Enrichment

## 1. Introduction

IOC stands for Indicator of Compromise.

IOC Enrichment is the process of collecting additional information about an identified indicator to understand its reputation, background and potential security risk.

It helps SOC Analysts make better decisions during threat investigations.

## 2. What is IOC Enrichment?

IOC Collection gathers indicators, whereas IOC Enrichment adds more information to those indicators.

Example:

A SOC Analyst identifies an unknown IP address in network logs.

The analyst investigates:
- IP reputation
- Associated organization
- ASN
- Geographical information
- Abuse reports
- Related threat intelligence
- Network activity

This additional information is called IOC Enrichment.

## 3. Common IOC Enrichment Tools

### 3.1 VirusTotal

VirusTotal is a threat intelligence platform used to analyse files, URLs, domains and IP addresses.

It provides:
- Security vendor detection results
- IP and domain reputation
- Historical DNS information
- Related indicators
- Community information

### 3.2 AbuseIPDB

AbuseIPDB is a platform used to check IP addresses against reported abusive activities.

It provides:
- Abuse Confidence Score
- Total abuse reports
- Number of distinct reporters
- Report categories
- Recent reported activity
- Whitelist information

### 3.3 WHOIS

WHOIS provides domain registration information.

It can help identify:
- Domain registrar
- Registration date
- Expiration date
- Nameservers
- Domain registration details

## 4. Important IP Enrichment Fields

| Field | Meaning |
|---|---|
| IP Address | Network address being investigated |
| ISP | Internet Service Provider |
| ASN | Autonomous System Number |
| Hostname | Name associated with an IP |
| Country | Associated country |
| Abuse Score | AbuseIPDB confidence score |
| Total Reports | Number of submitted reports |
| Reputation | Overall security reputation |

## 5. Understanding Detection Ratios

A detection ratio represents the number of security vendors that flagged an indicator compared with the total number of vendors that analysed it.

Example:

1/92 means one out of 92 security vendors flagged the indicator.

Important points:
- A single detection does not automatically prove malicious activity.
- Zero detections do not guarantee that an indicator is safe.
- Multiple detections may increase concern, but context is still necessary.

## 6. Understanding Abuse Confidence Score

Abuse Confidence Score is a score provided by AbuseIPDB to indicate its assessment of reported abusive activity.

A higher score generally indicates greater confidence in abusive activity.

However, analysts should also examine:
- Report details
- Report dates
- Reporter information
- IP ownership
- Shared infrastructure
- Actual network activity

A score should never be interpreted without context.

## 7. Shared IP Infrastructure

A shared IP address may serve many different users or services.

Example:

`8.8.8.8` is associated with Google Public DNS.

Many users and systems use this service.

Therefore, reports associated with a shared IP do not automatically prove that the infrastructure owner is performing malicious activity.

Analysts should investigate the actual connection, process, protocol and destination port.

## 8. IOC Enrichment Process

1. Identify the IOC.
2. Search the IOC using threat intelligence tools.
3. Collect reputation information.
4. Review detection results and abuse reports.
5. Identify associated organization and infrastructure.
6. Correlate the findings with SIEM logs.
7. Assess the available evidence.
8. Record the final classification.

## 9. IOC Classification

- **Malicious:** Strong supporting evidence indicates harmful activity.
- **Suspicious:** Available information indicates potential risk.
- **Benign:** Evidence supports legitimate activity.
- **Unknown:** Insufficient information is available.

## 10. Importance of IOC Enrichment

- Provides additional threat intelligence.
- Helps identify suspicious indicators.
- Supports incident investigation.
- Improves threat hunting.
- Helps correlate network and endpoint activities.
- Reduces incorrect security classifications.

## 11. Key Learnings

- IOC Enrichment adds context to collected indicators.
- VirusTotal provides multi-vendor reputation information.
- AbuseIPDB provides IP abuse reports and confidence scores.
- WHOIS provides domain registration information.
- Shared infrastructure requires careful investigation.
- SIEM correlation helps validate threat intelligence findings.
- Analysts must use evidence before classifying an indicator as malicious.

## 12. Conclusion

IOC Enrichment is an important part of threat intelligence and SOC investigations.

It helps analysts understand the background and reputation of indicators and make informed security decisions using multiple sources of information.
