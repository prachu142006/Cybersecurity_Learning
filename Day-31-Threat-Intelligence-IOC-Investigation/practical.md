# Day 31 – Threat Intelligence & IOC Investigation Practical

## 1. Objective

To investigate suspicious IP addresses and domains using VirusTotal and search for matching indicators in Splunk.

## 2. Tools Used

- VirusTotal
- Splunk
- Windows Security Logs
- Sysmon Logs

## 3. Practical 1 – IP Investigation

### Indicator

IP Address: `8.8.8.8`

### VirusTotal Findings

- Detection ratio: 1/92
- Owner: Google LLC
- ASN: AS15169
- Country: United States
- Community Score: 567
- Tag: suspicious-udp
- Network: 8.8.8.0/24
- Historical SSL certificate subject: dns.google

### Analysis

Only one security vendor flagged the IP.

The IP belongs to Google's public DNS service. VirusTotal also showed related domains and communicating files.

However, relationships shown by VirusTotal do not automatically mean that Google DNS hosts or controls those domains or files.

### Conclusion

The IP is associated with Google Public DNS. The single vendor detection and suspicious tag require context but are insufficient to classify the IP as malicious.

Preliminary classification: Likely legitimate service; no confirmed malicious activity.

## 4. Practical 2 – Domain Investigation

### Indicator

Domain: `buxumekazumpartners.sbs`

### VirusTotal Findings

- Detection ratio: 10/92
- Domain creation date: 16 February 2026
- Last analysis: 6 days ago
- Tag: dga
- Reputation: Not Found
- Registrar: Dynadot
- Name servers: ns1.dyna-ns.net and ns2.dyna-ns.net
- A record: 8.8.8.8
- TTL: 120 seconds

### SSL Certificate Findings

- Certificate subject: dns.google
- Issuer: Google Trust Services
- Validity: 3 November 2026 to 26 January 2027
- Certificate SAN entries included Google DNS names and IP addresses.

### Analysis

10 out of 92 security vendors flagged the domain.

The DGA tag and detection ratio indicate that the domain requires further investigation.

The A record pointing to 8.8.8.8 is unusual and needs additional context.

The SSL certificate subject dns.google does not prove that the investigated domain belongs to Google. The certificate information may be associated with the IP address rather than the investigated domain itself.

Reputation Not Found does not mean the domain is safe.

### Conclusion

Preliminary classification: Suspicious – Requires Further Investigation.

The available information is insufficient to confirm that the domain is malicious.

## 5. Practical 3 – IOC Hunting in Splunk

### Objective

To check whether the investigated indicators were present in locally collected logs.

### IP Search

```spl
index=main "8.8.8.8"
| head 50
| table _time sourcetype host EventCode _raw
```

**Result:** 0 events.

Observation: No matching event was found in the searched Splunk data.

### Domain Search

```spl
index=main "buxumekazumpartners.sbs"
| head 50
| table _time sourcetype host EventCode _raw
```

**Result:** 0 events.

Observation: No matching event was found in the searched Splunk data.

## 6. Final Investigation Summary

| Indicator | VirusTotal Findings | Splunk Findings | Preliminary Status |
|---|---|---|---|
| 8.8.8.8 | 1/92 detection | 0 events | Likely legitimate Google DNS service |
| buxumekazumpartners.sbs | 10/92 detection, DGA tag | 0 events | Suspicious – Requires Further Investigation |

## 7. Investigation Limitations

- No matching IOC activity was found in the available Splunk data.
- Zero events do not prove that an indicator was never accessed.
- Log collection, retention, and field extraction may affect search results.
- VirusTotal detection results can change over time.
- No confirmed compromise was established during this investigation.

## 8. Key Learning

1. Investigated IP and domain indicators using VirusTotal.
2. Understood detection ratios and domain reputation.
3. Reviewed DNS, WHOIS, and SSL certificate information.
4. Performed IOC searches in Splunk.
5. Learned to distinguish suspicious indicators from confirmed malicious activity.

## 9. Final Conclusion

The investigation identified a suspicious domain requiring further investigation and an IP associated with Google's public DNS service.

Neither indicator produced matching results in the searched local Splunk logs.

Based on the available evidence, no compromise was confirmed.
