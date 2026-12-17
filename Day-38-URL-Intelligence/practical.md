# Day 38 – URL Intelligence Practical

## 1. Objective

To investigate a suspicious URL using VirusTotal, URLScan.io and Splunk, and correlate threat intelligence findings with endpoint logs.

## 2. Investigation Details

**Target URL:** `http://buxumekazumpartners.sbs/`

**Domain:** `buxumekazumpartners.sbs`

**Investigation Type:** URL Intelligence

## 3. VirusTotal Analysis

The target URL was checked using VirusTotal.

### Findings

- Detection ratio: 9/93
- Malicious detections: 9
- Suspicious detections: 3
- Clean detections: 51
- Unrated vendors: 30
- Content type: text/html
- Last analysis: 7 days ago

### Security Vendor Results

Some vendors that classified the URL as malicious:

- BitDefender
- Fortinet
- G-Data
- Forcepoint ThreatSeeker
- Webroot
- VIPRE

Suspicious classifications included:

- ESET
- Gridinsoft
- SOCRadar

Google Safe Browsing classified the URL as clean.

### Observation

Multiple security vendors identified the URL as malicious or suspicious.

A clean result from one vendor does not cancel out detections from other vendors.

The URL has a suspicious reputation and requires further investigation.

## 4. URLScan.io Analysis

The domain was searched on URLScan.io to check whether an existing scan report was available.

### Findings

- Hostname: buxumekazumpartners.sbs
- Hostname age: First seen 10 months ago
- Last seen: 11 days ago
- Hostname status: Never scanned
- URL status: Never scanned
- Malicious verdicts: None recorded
- Canonical URL: buxumekazumpartners.sbs

### Observation

URLScan.io did not have an existing scan report for this domain.

Therefore, page title, HTTP status, IP address, connected domains and redirects could not be verified using URLScan.

No new public scan was submitted.

The absence of a malicious verdict does not establish that the URL is safe.

## 5. Splunk Log Investigation

Splunk was used to search for events related to the suspicious domain.

### Search Query 1

```spl
index=main "buxumekazumpartners.sbs"
```

### Observations

- Windows Security Event ID 4688 recorded process creation.
- Sysmon Event ID 1 recorded process creation.
- The process was `nslookup.exe`.
- Parent process was PowerShell.
- User was `PRACHITI\prach`.
- DNS testing commands were executed manually during the investigation.
- Sysmon Event ID 22 recorded a DNS query for the domain.

### DNS Query Result

- Query Name: `buxumekazumpartners.sbs`
- Query Status: `9002`
- Query Results: `-`
- Process: `powershell.exe`

Query status 9002 indicates a DNS server failure.

No DNS result was returned in this event.

### Search Query 2

```spl
index=main "8.8.8.8"
```

### Observations

- DNS traffic to 8.8.8.8 was observed.
- Destination port: 53
- Protocol: UDP
- Process: `nslookup.exe`
- DNS resolver traffic from Windows services was also observed.

These events were consistent with the manual DNS investigation.

The presence of DNS traffic alone does not prove malicious communication.

## 6. DNS Investigation

DNS queries were performed using Google DNS (8.8.8.8), Cloudflare DNS (1.1.1.1) and the domain's listed Cloudflare nameservers.

### Results

- DNS queries returned SERVFAIL responses.
- Queries to authoritative nameservers returned REFUSED responses.
- No usable DNS answer was obtained.

### Observation

DNS resolution could not be confirmed during the investigation.

The available responses are insufficient to determine the exact reason for the DNS failures.

## 7. Correlation of Findings

| Source | Finding |
|---|---|
| VirusTotal URL | 9 malicious and 3 suspicious detections |
| Google Safe Browsing | Clean |
| URLScan.io | No existing scan report |
| Splunk Event ID 1 | Manual nslookup process creation |
| Windows Event ID 4688 | Process creation records |
| Sysmon Event ID 22 | DNS query with status 9002 |
| DNS investigation | SERVFAIL and REFUSED responses |

## 8. Final Assessment

**Classification: Suspicious – High Concern**

Reasons:

1. Multiple VirusTotal vendors flagged the URL as malicious or suspicious.
2. The domain also had concerning reputation findings.
3. URLScan.io had no existing scan report.
4. Splunk showed manually executed DNS investigation commands.
5. DNS resolution could not be confirmed.
6. No evidence supplied during this investigation confirmed successful communication with the suspicious website or malware execution.

**Endpoint compromise: Not confirmed.**

## 9. Conclusion

The URL `http://buxumekazumpartners.sbs/` has a concerning threat intelligence reputation.

VirusTotal provided multiple malicious and suspicious detections, while URLScan.io had no existing scan information.

Splunk logs showed manual DNS testing activity, but the available evidence did not establish successful communication with the suspicious domain or endpoint compromise.

This investigation demonstrates the importance of correlating threat intelligence, DNS information and endpoint logs before making a security decision.
