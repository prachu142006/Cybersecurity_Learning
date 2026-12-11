# Day 34 – IOC Collection

## 1. Introduction

IOC stands for **Indicator of Compromise**.

An IOC is an indicator that may provide evidence of a potential security threat or malicious activity.

SOC Analysts use IOCs to identify, investigate and monitor suspicious activities.

**Important:** Every IOC is not necessarily malicious. Further investigation is required before making a final decision.

## 2. Types of IOCs

### 2.1 IP Address
An IP address identifies a device or network interface on a network.

Example: `192.0.2.10`

### 2.2 Domain
A domain is a human-readable name used to access websites or internet services.

Example: `example.com`

### 2.3 URL
A URL specifies the address of a particular web resource.

Example: `https://example.com/login`

### 2.4 File Hash
A file hash is a unique-looking digital value generated from file contents using a hashing algorithm.

Common algorithms:
- MD5
- SHA-1
- SHA-256

Hashes help analysts identify and compare files.

### 2.5 Email Address
A suspicious sender email address may be investigated during phishing analysis.

### 2.6 File Name
An unusual or suspicious file name can be an indicator for further investigation.

Example: `malware.exe`

## 3. Sources of IOC Collection

Common sources include:

1. VirusTotal
2. AbuseIPDB
3. Firewall logs
4. Windows Event Logs
5. Sysmon logs
6. SIEM platforms such as Splunk
7. Threat Intelligence Feeds
8. Endpoint Detection and Response (EDR) tools

## 4. What is IOC Collection?

IOC Collection is the process of identifying and gathering potential threat indicators from different security sources.

### IOC Collection Process

1. Identify a suspicious indicator.
2. Determine its type.
3. Collect information from available sources.
4. Record detection results.
5. Note the collection date.
6. Add observations and investigation status.
7. Maintain the information in an IOC Inventory.

## 5. What is IOC Inventory?

An IOC Inventory is an organised record of collected indicators and their investigation details.

It helps SOC Analysts maintain, track and review IOCs.

### Important IOC Inventory Fields

| Field | Description |
|---|---|
| IOC Type | IP, Domain, URL, Hash, etc. |
| Indicator | Actual indicator value |
| Source | Where the indicator was discovered |
| Detection | Detection ratio or reputation result |
| Collection Date | Date of collection |
| Status | Suspicious, Malicious, Benign or Unknown |
| Confidence Level | High, Medium or Low |
| Remarks | Additional observations |

## 6. IOC Classification

- **Malicious:** Strong evidence indicates harmful activity.
- **Suspicious:** Some indicators suggest potential risk.
- **Benign:** Available evidence supports legitimate activity.
- **Unknown:** Not enough information is available.

An IOC should not be classified as malicious based only on one detection result.

## 7. Importance of IOC Collection

- Helps identify potential threats.
- Supports threat intelligence investigations.
- Helps in threat hunting.
- Makes investigations organised.
- Supports incident response.
- Helps correlate information from different security tools.

## 8. Key Learnings

- IOC means Indicator of Compromise.
- IOCs can include IP addresses, domains, URLs and file hashes.
- IOCs can be collected from security tools and system logs.
- IOC Inventory helps maintain collected indicators.
- Every suspicious indicator requires investigation.
- Context and supporting evidence are important before making a security decision.

## 9. Conclusion

IOC Collection is an important activity in cybersecurity and SOC operations.

It helps analysts gather and organise potential threat indicators for further investigation and threat detection.
