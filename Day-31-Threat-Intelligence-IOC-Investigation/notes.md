# Day 31 – Threat Intelligence & IOC Investigation

## 1. What is Cyber Threat Intelligence (CTI)?

Cyber Threat Intelligence (CTI) is the process of collecting, analyzing, and using information about cyber threats to understand and prevent security attacks.

### Types of Threat Intelligence

1. **Strategic Intelligence:** High-level information about cyber threats and risks.
2. **Tactical Intelligence:** Information about attacker techniques and methods.
3. **Operational Intelligence:** Information about ongoing or planned attacks.
4. **Technical Intelligence:** Technical indicators such as IP addresses, domains, URLs, and file hashes.

## 2. What is an IOC?

IOC stands for Indicator of Compromise.

An IOC is a piece of information that may indicate suspicious or malicious activity in a system or network.

### Common IOC Examples

- Suspicious IP addresses
- Malicious domains
- Suspicious URLs
- File hashes
- Email addresses
- Suspicious file names

An IOC alone does not prove that a system is compromised. Additional investigation is required.

## 3. Threat Intelligence Tools

### VirusTotal
VirusTotal is an online platform used to analyze files, URLs, domains, and IP addresses using multiple security vendors.

### AbuseIPDB
Used to check IP address reputation and reported abusive activities.

### URLhaus
Used to investigate URLs and domains associated with malware distribution.

## 4. Understanding VirusTotal Detection

Example: 10/92 detection means 10 out of 92 security vendors flagged the indicator.

Important points:
- Detection by one vendor does not automatically prove malicious activity.
- Multiple detections may increase suspicion.
- Reputation and historical information should be reviewed.
- Additional evidence is required before making a final decision.

## 5. IOC Investigation Process

1. Collect the suspicious indicator.
2. Search the indicator in threat intelligence platforms.
3. Check detection ratio and reputation.
4. Review domain, IP, DNS, WHOIS, and certificate information.
5. Search local SIEM logs for the indicator.
6. Correlate available events.
7. Determine the investigation status.
8. Document findings and limitations.

## 6. Important Investigation Concepts

**Detection Ratio:** Number of security vendors detecting an indicator compared with the total number of vendors.

**Reputation Not Found:** No reputation information is available. It does not mean the indicator is safe.

**DGA Tag:** A tag associated with domains that may have characteristics of Domain Generation Algorithms. It is an indicator for further investigation, not proof of malicious activity.

**Passive DNS:** Historical DNS information showing domain-to-IP relationships.

**False Positive:** A legitimate indicator incorrectly identified as malicious.

**Inconclusive:** Available evidence is insufficient to reach a reliable conclusion.

## 7. IOC Hunting in Splunk

Splunk can be used to search collected logs for suspicious IP addresses and domains.

Example:

```spl
index=main "8.8.8.8"
| head 50
| table _time sourcetype host EventCode _raw
```

Domain search:

```spl
index=main "suspicious-domain.com"
| head 50
| table _time sourcetype host EventCode _raw
```

A zero-event result means no matching events were found in the searched data. It does not prove that the system is safe.

## 8. Key Learning

- Threat intelligence helps SOC analysts understand external threats.
- IOCs help identify potentially suspicious activity.
- VirusTotal detection ratios must be interpreted carefully.
- Domain reputation and SSL certificates require context.
- SIEM searches help correlate external intelligence with internal logs.
- Never declare an indicator malicious without sufficient evidence.
