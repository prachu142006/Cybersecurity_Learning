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

**Observation:** Multiple security vendors flagged the domain. This indicates a suspicious reputation
