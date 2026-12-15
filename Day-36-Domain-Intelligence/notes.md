# Day 36 – Domain Intelligence & WHOIS Investigation

## 1. What is Domain Intelligence?

Domain Intelligence is the process of collecting and analysing information about a domain to understand its history, ownership, registration details and potential security risks.

## 2. What is WHOIS?

WHOIS is a lookup service that provides domain registration information.

It can provide:
- Registrar name
- Domain creation date
- Domain expiry date
- Last updated date
- Nameservers
- Registrant details (if publicly available)

## 3. WHOIS Investigation Tools

1. ICANN Lookup
2. Who.is
3. VirusTotal

## 4. Important WHOIS Fields

- **Registrar:** Company responsible for domain registration.
- **Creation Date:** Date when the domain was registered.
- **Expiry Date:** Date when domain registration expires.
- **Nameservers:** Servers responsible for handling domain DNS queries.
- **Registrant:** Person or organisation that registered the domain, if publicly visible.

## 5. Important SOC Observations

- A newly registered domain is not automatically malicious.
- Different sources may show different information because their data was collected at different times.
- Nameserver changes should be investigated.
- WHOIS information alone cannot confirm whether a domain is malicious.
- Always correlate WHOIS findings with DNS records, VirusTotal results and security logs.

## 6. SOC Analyst Approach

1. Identify the suspicious domain.
2. Perform a WHOIS lookup.
3. Collect registration details.
4. Check nameservers and registration dates.
5. Compare information from multiple sources.
6. Check timestamps for differences.
7. Correlate findings with other threat intelligence sources.
8. Document observations and investigation results.

## 7. Key Learning

WHOIS provides useful domain registration information, but it is only one part of domain investigation. A SOC Analyst must correlate multiple sources before making a security decision.
