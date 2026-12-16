# Day 37 – IP Intelligence & Reputation Analysis

## 1. What is IP Intelligence?

IP Intelligence means collecting and analysing information about an IP address to understand its ownership, reputation, location and possible association with suspicious activities.

It helps SOC Analysts investigate unknown IP addresses found in security logs.

## 2. IP Intelligence Tools

### VirusTotal
VirusTotal helps investigate:
- Detection ratio
- Country
- ASN
- IP owner
- Reputation
- Related domains

### AbuseIPDB
AbuseIPDB helps investigate:
- Abuse Confidence Score
- Total reports
- Distinct reporters
- ISP
- Usage type
- Abuse categories

### RIPEstat
RIPEstat provides network-related information such as ASN, network allocation and routing information.

## 3. Important IP Intelligence Terms

**ASN (Autonomous System Number):** A unique number assigned to an autonomous system on the internet.

**ISP (Internet Service Provider):** An organization that provides internet connectivity or network services.

**Abuse Confidence Score:** A score provided by AbuseIPDB indicating its confidence that an IP has been associated with abusive activity.

**Geolocation:** Approximate geographical location associated with an IP address. It does not prove the exact physical location of a user.

**IP Reputation:** An assessment based on available security detections, reports and observed activity.

## 4. IP Classification

- Malicious: Strong evidence of malicious activity.
- Suspicious: Indicators require further investigation.
- Benign: Available evidence supports normal activity.
- Unknown: Insufficient information to classify.

## 5. Important Investigation Points

1. An unknown IP is not automatically malicious.
2. A high number of reports does not automatically prove malicious activity.
3. Shared infrastructure may be used by many unrelated users.
4. A 0% Abuse Confidence Score does not guarantee complete safety.
5. Always correlate IP reputation with endpoint and network logs.

## 6. Key Learning

IP Intelligence helps SOC Analysts understand IP reputation and identify potentially suspicious network activity. Final classification should be based on multiple sources and supporting evidence.
