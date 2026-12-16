# Day 37 – IP Intelligence & Reputation Investigation

## 1. Investigation Details

**Target IP:** `8.8.8.8`

**Objective:** To investigate an IP address using VirusTotal and AbuseIPDB and analyse its reputation.

## 2. VirusTotal Investigation

The IP address `8.8.8.8` was searched on VirusTotal.

### Findings

| Field | Result |
|---|---|
| IP Address | 8.8.8.8 |
| Detection Ratio | 0/92 |
| Country | United States |
| ASN | AS15169 |
| Owner | Google LLC |
| Reputation / Tag | suspicious-udp |
| Last Analysis | Approximately 6 minutes ago at the time of checking |

### Observation

- No security vendors detected the IP as malicious in the checked report.
- The IP is associated with Google LLC.
- ASN AS15169 belongs to Google's network.
- The suspicious-udp tag requires context-based investigation and is not itself proof of malicious activity.

## 3. AbuseIPDB Investigation

The same IP was searched on AbuseIPDB.

### Findings

| Field | Result |
|---|---|
| IP Address | 8.8.8.8 |
| Abuse Confidence Score | 0% |
| Total Reports | 593 |
| Distinct Reporters | 182 |
| ISP | Google LLC |
| Usage Type | Content Delivery Network |
| Country | United States |
| First Reported | 19 March 2026 |
| Most Recent Report | 16 hours ago at the time of checking |

### Most Common Abuse Categories

| Category | Reports |
|---|---:|
| Port Scan | 161 |
| Hacking | 23 |
| Brute-Force | 21 |
| Phishing | 9 |

### Top Reporter Locations

- Germany: 67
- France: 45
- India: 15

### Observation

- The IP has 593 historical reports from 182 distinct reporters.
- Port Scan is the most commonly reported category.
- Despite the historical reports, the Abuse Confidence Score is 0%.
- The reports should not automatically be attributed to Google because the IP is associated with shared infrastructure.

## 4. Correlation of Both Tools

| Indicator | VirusTotal | AbuseIPDB |
|---|---|---|
| Detection / Risk | 0/92 | 0% confidence |
| Owner / ISP | Google LLC | Google LLC |
| ASN | AS15169 | — |
| Country | United States | United States |
| Historical Reports | — | 593 |
| Reputation Tag | suspicious-udp | Historical abuse reports |

### Analysis

Both tools provide useful but different information.

VirusTotal showed no malicious detections in the checked report. AbuseIPDB showed historical reports but a 0% Abuse Confidence Score.

The IP is associated with Google's network infrastructure and is used for Google Public DNS.

The historical reports alone are not sufficient to establish malicious activity by the IP owner.

## 5. Final Investigation Assessment

**IP Address:** `8.8.8.8`

**Assessment:** Low Risk / Shared Infrastructure.

Reasons:

1. VirusTotal detection ratio was 0/92.
2. AbuseIPDB Abuse Confidence Score was 0%.
3. The IP is associated with Google LLC and ASN AS15169.
4. Historical abuse reports exist and require context.
5. The available reputation information does not establish malicious activity.

**Important:** Low risk does not mean guaranteed safe. Actual network activity should be correlated with process, destination port, protocol and endpoint logs.

## 6. Final Conclusion

The investigation of `8.8.8.8` showed no malicious detections in the checked VirusTotal report and a 0% Abuse Confidence Score on AbuseIPDB.

Although the IP has 593 historical reports, these reports do not independently prove malicious activity. Since the IP is associated with Google's shared network infrastructure, its activity should be investigated in context.

**Final SOC Assessment:** No sufficient evidence of malicious activity based on the available IP reputation results.

## 7. Key Learning

- VirusTotal and AbuseIPDB provide different types of IP reputation information.
- Historical reports should be analysed carefully.
- Shared IP infrastructure requires additional context.
- An IP should not be blocked only because it has historical reports.
- SOC Analysts should correlate threat intelligence with actual network and endpoint activity.
