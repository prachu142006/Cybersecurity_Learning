# TI-001 – Evidence Log

## Case Information
- Case ID: TI-001
- Investigation: Suspicious Domain and URL Investigation
- Domain: `buxumekazumpartners.sbs`
- Status: Suspicious – Further Investigation Required

## Evidence Collection

| Evidence ID | Evidence Description | Source | Observation |
|---|---|---|---|
| E-01 | Domain Detection | VirusTotal | 9/92 vendors flagged malicious |
| E-02 | Domain Details | VirusTotal | DGA tag present; registrar Dynadot |
| E-03 | Historical DNS Records | VirusTotal | Multiple historical IP associations |
| E-04 | Community Analysis | VirusTotal | 0 comments found |
| E-05 | DNS Lookup | PowerShell | DNS lookup timed out / server failed |
| E-06 | DNS Resolution | PowerShell | A and NS queries returned DNS server failure |
| E-07 | Domain Search | Splunk | 5 matching events |
| E-08 | Historical IP Search | Splunk | No matching events in Last 24 hours |
| E-09 | IP Investigation | Splunk | 13 matching events for 8.8.8.8 |
| E-10 | DNS Query Investigation | Splunk | No results in specific Event ID 22 search |

## Important Observations

1. The domain received malicious verdicts from multiple security vendors.
2. DGA was identified as a suspicious tag.
3. DNS lookup attempts failed.
4. Traffic to 8.8.8.8 was associated with manual DNS testing.
5. No successful malicious communication was established.
6. No confirmed endpoint compromise was identified.

## Evidence Limitations

- Evidence findings are based on available VirusTotal and Splunk results.
- No matching historical IP events were found in the selected time range.
- DNS failure does not establish that a domain is safe.
- Actual screenshot files have not yet been uploaded to this evidence folder.

## Final Assessment

**Suspicious – Further Investigation Required**

The available evidence indicates suspicious domain activity, but confirmed malware infection or endpoint compromise has not been established.
