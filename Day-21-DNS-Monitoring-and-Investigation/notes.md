# Day 21 – DNS Monitoring & Suspicious DNS Investigation

## 1. What is DNS?

DNS stands for Domain Name System. It translates human-readable domain names into IP addresses so that computers can communicate with servers.

Example:
- Domain: google.com
- DNS resolves the domain to an IP address.

## 2. Sysmon Event ID 22 – DNS Query

Sysmon Event ID 22 records DNS query activity performed by processes on a Windows system.

Important fields:

- Image: Application or process responsible for the recorded query.
- User: User account associated with the activity.
- QueryName: Domain name being queried.
- QueryStatus: Indicates whether the DNS query succeeded or failed.
- QueryResults: Contains the DNS response or resolved information.

## 3. DNS Query Status

- Status 0: Successful DNS query.
- Status 9003: DNS name does not exist (NXDOMAIN).

## 4. Suspicious DNS Activity

Attackers may misuse DNS communication for malicious activities, including DNS tunneling and Command and Control (C2) communication.

Possible indicators include:

- Long or random-looking subdomains.
- Repeated DNS queries.
- Unusual query patterns.
- Unknown or suspicious domains.
- Unexpected DNS activity from applications.

These indicators require investigation and do not automatically confirm an attack.

## 5. DNS Tunneling

DNS tunneling is a technique in which attackers misuse DNS queries and responses to transfer encoded data through DNS communication.

SOC Analysts should investigate unusual query lengths, domain patterns, query frequency and domain reputation.

## 6. SOC Investigation Approach

A SOC Analyst should:

1. Identify the process generating DNS queries.
2. Check the associated user account.
3. Examine the queried domain.
4. Review query status and results.
5. Investigate repeated queries and unusual patterns.
6. Check domain reputation.
7. Correlate DNS events with network connection events.
8. Decide whether the activity is normal or requires further investigation.

## 7. Event Correlation

- Event ID 22: Records DNS query activity.
- Event ID 3: Records network connection activity.

Correlating these events helps SOC Analysts understand DNS activity and related network communication.

Important: Matching hostnames alone does not prove that two events belong to the same activity. Timestamps and process information must also be compared.
