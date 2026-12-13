# Day 35 – IOC Enrichment Practical

## 1. Objective

The objective of this practical was to perform IOC enrichment on an IP address using VirusTotal and AbuseIPDB.

The investigation focused on analysing IP reputation, abuse reports, confidence scores and network activity.

## 2. Tools Used

- VirusTotal
- AbuseIPDB
- Splunk

## 3. IOC Details

| Field | Value |
|---|---|
| IOC Type | IP Address |
| IP Address | 8.8.8.8 |
| Associated Organization | Google LLC |
| ASN | AS15169 |
| Hostname | dns.google |
| Domain Name | google.com |
| Country | United States |

## 4. VirusTotal Investigation

**Indicator:** `8.8.8.8`

### Findings

- Detection ratio: 1/92
- Associated organization: Google LLC
- The IP is associated with Google Public DNS.

### Observation

Only one security vendor flagged the IP out of 92 vendors.

A single detection is not sufficient evidence to classify an IP as malicious.

Further investigation is required.

## 5. AbuseIPDB Investigation

**Indicator:** `8.8.8.8`

### Findings

| Field | Result |
|---|---|
| Abuse Confidence Score | 0% |
| Total Reports | 582 |
| Distinct Reporters | 179 |
| ISP | Google LLC |
| Usage Type | Content Delivery Network |
| ASN | AS15169 |
| Hostname | dns.google |
| Activity Status | Neutral Activity |
| Whitelist Status | Whitelisted IP |

### Report Categories

Some reported activities included:

- Port Scan
- Hacking
- Brute-Force
- Phishing
- Bad Web Bot

### Observation

Although AbuseIPDB showed 582 reports from 179 reporters, the Abuse Confidence Score was 0%.

The IP was also listed as Google Public DNS and marked as whitelisted.

AbuseIPDB warned that shared services can receive reports due to activity from different users.

Therefore, the reports should be reviewed in context instead of automatically classifying the IP as malicious.

## 6. Splunk Log Correlation

During the previous TI-001 investigation, network activity involving `8.8.8.8` was observed.

### Observed Details

| Field | Result |
|---|---|
| Process | `nslookup.exe` |
| Destination IP | `8.8.8.8` |
| Destination Port | 53 |
| Protocol | UDP |
| Activity | DNS Lookup |

### Observation

The activity was associated with manual DNS testing.

DNS communication to port 53 is expected for DNS queries.

However, unknown processes, unexpected destinations and unusual DNS activity should be investigated further.

## 7. Final Analysis

The following findings were considered:

1. VirusTotal detection ratio was 1/92.
2. AbuseIPDB Abuse Confidence Score was 0%.
3. The IP was associated with Google Public DNS.
4. AbuseIPDB listed the IP as whitelisted.
5. The observed Splunk activity was associated with manual DNS testing.
6. Abuse reports existed, but shared infrastructure context was important.

### Final Classification

**Low Risk – No Malicious Activity Established in This Investigation**

The available evidence does not establish that the IP itself was performing malicious activity.

This assessment does not guarantee that every connection involving the IP is safe.

## 8. Key Learnings

- IP reputation should be checked using multiple threat intelligence sources.
- Detection ratios must be interpreted carefully.
- Abuse reports do not automatically prove malicious activity.
- Shared IP infrastructure requires additional investigation.
- Splunk helps correlate threat intelligence findings with actual endpoint and network activity.
- Context is important
