# Day 33 – Threat Intelligence & IOC Investigation

## Project: TI-001 – Suspicious Domain Investigation

### Objective
To investigate a suspicious domain using VirusTotal, Splunk, PowerShell and Sysmon.

### Target Indicators
- Domain: `buxumekazumpartners.sbs`
- URL: `http://buxumekazumpartners.sbs/`
- Associated IP: `8.8.8.8`

### Tools Used
- VirusTotal
- Splunk
- PowerShell
- Sysmon

### Key Findings
1. VirusTotal showed 9/92 malicious detections.
2. The domain had a DGA tag.
3. Historical DNS records showed multiple IP associations.
4. DNS lookup attempts returned server failure.
5. No matching events were found for historical IPs in the selected Splunk time range.
6. DNS traffic to 8.8.8.8 was observed during manual investigation.
7. Successful malicious communication or endpoint compromise was not established.

### Final Assessment
**Suspicious – Further Investigation Required**

The available evidence indicates that the domain is suspicious. However, confirmed malware infection or endpoint compromise was not established.

### Skills Demonstrated
- IOC Investigation
- Threat Intelligence Analysis
- VirusTotal Analysis
- DNS Investigation
- Splunk Log Analysis
- Sysmon Event Analysis
- SOC Investigation
