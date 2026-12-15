# Day 36 – Domain Intelligence & WHOIS Investigation

## 1. Investigation Details

**Target Domain:** `buxumekazumpartners.sbs`

**Target URL:** `http://buxumekazumpartners.sbs/`

**Objective:** To investigate the domain using WHOIS, VirusTotal, DNS queries and Splunk logs.

---

## 2. WHOIS Investigation

WHOIS information was collected to understand the domain's registration details.

| Field | Finding |
|---|---|
| Domain | buxumekazumpartners.sbs |
| Registrar | DYNADOT LLC |
| Creation Date | 16 February 2026 |
| Expiry Date | 16 February 2027 |
| Current Nameservers | fish.ns.cloudflare.com, gabe.ns.cloudflare.com |
| Registrant Information | Privacy protected / obfuscated |

### Historical WHOIS Comparison

An earlier VirusTotal WHOIS record showed:

- `ns1.dyna-ns.net`
- `ns2.dyna-ns.net`

Later historical records showed Cloudflare nameservers.

The available records contain different nameserver information. However, an exact nameserver transition date could not be established.

**Observation:** Historical WHOIS records should be compared using their timestamps. A difference between records does not automatically indicate malicious activity.

---

## 3. VirusTotal Investigation

The domain was checked using VirusTotal.

### Findings

- Malicious detections: 9/92
- Additional suspicious detections: 2
- Domain tags included DGA, Malware Sites, spyware and malware.
- Latest analysis was approximately six days before the investigation.

**Observation:** Multiple security vendors flagged the domain. This indicates a suspicious reputation and requires further investigation.

The two suspicious detections were recorded separately and were not counted as malicious detections.

---

## 4. DNS Investigation

DNS queries were performed using public DNS resolvers and the domain's listed nameservers.

### Public DNS Resolver Testing

| DNS Server | Query Type | Result |
|---|---|---|
| 8.8.8.8 | NS | SERVFAIL |
| 8.8.8.8 | A | SERVFAIL |
| 1.1.1.1 | NS | SERVFAIL |
| 1.1.1.1 | A | SERVFAIL |

### Authoritative Nameserver Testing

The following nameservers were tested:

- `fish.ns.cloudflare.com`
- `gabe.ns.cloudflare.com`

NS, A and SOA queries returned **REFUSED** responses.

A non-recursive SOA query to the listed nameserver also returned REFUSED.

**Observation:** DNS resolution could not be established during testing. SERVFAIL and REFUSED indicate unsuccessful queries, but the exact underlying reason could not be determined.

---

## 5. Splunk Log Investigation

Splunk was used to investigate endpoint activity related to the suspicious domain.

### Search 1: Domain Activity

```spl
index=main "buxumekazumpartners.sbs"
| table _time host source sourcetype EventCode Image CommandLine QueryName QueryStatus QueryResults User ProcessId
| sort _time
```

The search identified Windows Security Event ID 4688 and Sysmon Event ID 1 process-creation records, along with a Sysmon Event ID 22 DNS-query record.

### Search 2: DNS Query Correlation

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" "buxumekazumpartners.sbs" "QueryStatus"
| table _time _raw
| sort _time
```

### Event ID 22 Findings

One matching DNS-query event was identified.

| Field | Value |
|---|---|
| Event ID | 22 |
| Date | 10 December 2026 |
| Query Name | buxumekazumpartners.sbs |
| Query Status | 9002 |
| Query Results | - |
| Image | powershell.exe |
| User | PRACHITI\prach |
| Process ID | 19216 |

**Interpretation:**

- Event ID 22 recorded a DNS query for the suspicious domain.
- QueryStatus 9002 indicated DNS server failure.
- QueryResults `-` indicated that no DNS result was returned.
- The query was associated with PowerShell process ID 19216.

Earlier Sysmon Event ID 1 records showed that this PowerShell process executed `nslookup.exe` commands during the manual investigation.

No matching Event ID 22 record was found for 15 December in this particular search.

This does not prove that no DNS activity occurred on that date.

### Process Correlation

The investigation identified:

- Security Event ID 4688 – Process Creation.
- Sysmon Event ID 1 – Process Creation.
- Sysmon Event ID 22 – DNS Query.

Event ID 4688 and Event ID 1 can record the same process creation through different Windows logging sources. They should not be counted as two separate executions.

The observed `nslookup.exe` commands were consistent with the manual investigation activities.

---

## 6. Final Investigation Assessment

| Investigation Area | Result |
|---|---|
| Domain Reputation | High concern |
| VirusTotal | 9/92 malicious, 2 suspicious |
| Registrar | DYNADOT LLC |
| Nameservers | Cloudflare in later records |
| DNS Resolution | SERVFAIL |
| Authoritative DNS Queries | REFUSED |
| Endpoint Process Activity | Manual nslookup commands identified |
| DNS Event ID 22 | One matching event on 10 December |
| Successful Domain Resolution | Not established |
| Malware Execution | Not established |
| Endpoint Compromise | Not confirmed |

---

## 7. Final Conclusion

The domain `buxumekazumpartners.sbs` has a suspicious threat-intelligence reputation based on VirusTotal detections and associated tags.

WHOIS investigation revealed differences between historical nameserver records. DNS testing returned SERVFAIL and REFUSED responses, so successful DNS resolution could not be established.

Splunk logs showed PowerShell and nslookup activity consistent with the manual investigation. The available evidence does not establish malware execution or endpoint compromise.

**Final SOC Assessment:** The domain should be treated as suspicious and investigated with caution. However, the available evidence is insufficient to confirm that the endpoint was compromised.

---

## 8. Key Learning

1. WHOIS helps identify domain registration information.
2. Historical WHOIS records should be compared using timestamps.
3. VirusTotal detection ratios help assess domain reputation.
4. DNS errors do not automatically prove malicious activity.
5. Splunk helps correlate process creation and DNS-query events.
6. A suspicious IOC is not proof of endpoint compromise.
7. SOC analysts should make conclusions based on correlated evidence.
