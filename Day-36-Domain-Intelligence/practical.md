# Day 36 – Domain Intelligence & WHOIS Investigation

## 1. Objective

To investigate a suspicious domain using WHOIS information and identify important domain registration details.

## 2. Target Domain

`buxumekazumpartners.sbs`

## 3. Tools Used

- ICANN Lookup
- Who.is
- VirusTotal

## 4. WHOIS Investigation Results

| Field | Observed Information |
|---|---|
| Domain | buxumekazumpartners.sbs |
| Registrar | DYNADOT LLC |
| Creation Date | 2026-02-16 08:45:51 UTC |
| Expiry Date | 2027-02-16 23:59:59 UTC |
| Current Nameservers | fish.ns.cloudflare.com, gabe.ns.cloudflare.com |
| Registrant Details | Visible |

## 5. Nameserver Comparison

During the investigation, different nameservers were observed across sources.

**Previously observed VirusTotal nameservers:**
- ns1.dyna-ns.net
- ns2.dyna-ns.net

**Current WHOIS nameservers:**
- fish.ns.cloudflare.com
- gabe.ns.cloudflare.com

### Observation

The two sources show different nameservers. This may indicate a nameserver change or differences in data collection timestamps.

Both sources should be checked for their last-updated or collection dates before drawing a conclusion.

## 6. SOC Analysis

1. The domain was registered on 16 February 2026.
2. The domain uses Cloudflare nameservers in the current WHOIS result.
3. Earlier VirusTotal information showed Dynadot nameservers.
4. The difference requires further verification using timestamps.
5. A newly registered domain is not automatically malicious.
6. WHOIS information alone cannot confirm malicious activity.

## 7. Final Assessment

**Status: Suspicious – Further Investigation Required**

The domain has some observations that require additional investigation. However, the available WHOIS information does not independently confirm that the domain is malicious.

## 8. Recommended Next Steps

- Compare timestamps from both sources.
- Verify current DNS records.
- Review VirusTotal domain intelligence.
- Correlate findings with available security logs.
- Document any confirmed changes.

## 9. Conclusion

WHOIS investigation helps SOC Analysts understand domain registration details and identify changes in domain infrastructure. Multiple sources and timestamps should be compared before making a security decision.
