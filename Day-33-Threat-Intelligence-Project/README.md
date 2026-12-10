# Day 33 – Threat Intelligence & IOC Investigation

## Project: TI-001 – Suspicious Domain Investigation

### 1. Objective
The objective of this project is to investigate a suspicious domain using threat intelligence sources and endpoint logs.

### 2. Target Indicators

- Domain: `buxumekazumpartners.sbs`
- URL: `http://buxumekazumpartners.sbs/`
- Associated IP: `8.8.8.8`

### 3. Tools Used

- VirusTotal
- Splunk
- PowerShell
- Sysmon

### 4. Investigation Activities

1. Domain reputation analysis using VirusTotal.
2. Identification of suspicious DGA indicators.
3. Historical DNS and IP investigation.
4. DNS lookup testing using PowerShell.
5. IOC searches in Splunk.
6. Sysmon DNS and network event analysis.
7. Endpoint investigation recommendations.

### 5. Key Findings

- 9/92 security vendors flagged the domain as malicious.
- The domain had a DGA tag.
- Historical DNS records showed multiple IP associations.
- DNS lookup attempts returned server failure.
- No matching events were found for historical IPs in the selected Splunk time range.
- DNS traffic to 8.8.8.8 was observed during manual investigation.
- Successful malicious communication was not established.

### 6. Final Assessment

**Classification: Suspicious – Further Investigation Required**

The available evidence indicates that the domain is suspicious. However, confirmed malware infection or endpoint compromise was not established.

### 7. Skills Demonstrated

- Threat Intelligence Analysis
- IOC Investigation
- VirusTotal Analysis
- DNS Investigation
- Splunk Searching
- Sysmon Event Analysis
- Endpoint Investigation
- Evidence-Based SOC Assessment

### 8. Project Structure

- `Evidence/` – Investigation evidence records.
- `Investigation/` – Detailed investigation report.
- `Screenshots/` – Supporting screenshots.
