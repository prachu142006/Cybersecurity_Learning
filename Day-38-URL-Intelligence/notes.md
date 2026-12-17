# Day 38 – URL Intelligence

## 1. What is URL Intelligence?

URL Intelligence is the process of collecting and analysing information about a URL to identify suspicious, malicious, phishing or malware-related activities.

It helps SOC Analysts understand whether a URL may be associated with cyber threats.

## 2. What is a URL?

URL stands for Uniform Resource Locator.

It is the complete web address used to access a particular resource on the internet.

Example:

`https://www.example.com/login`

### Components of a URL

- **Protocol:** Defines how the browser communicates, such as HTTP or HTTPS.
- **Subdomain:** An additional part before the main domain, such as www.
- **Domain:** The registered website name.
- **TLD:** The extension, such as .com, .org or .net.
- **Path:** Identifies a particular resource, such as /login.
- **Query String:** Contains additional parameters after a question mark (?).

## 3. Types of Malicious URLs

### Phishing URL
A URL designed to imitate a genuine website and steal sensitive information such as passwords or banking details.

### Malware Download URL
A URL that distributes malicious files or software.

### Scam URL
A URL used to trick users into fraudulent activities.

### Redirect URL
A URL that redirects users to another website. Suspicious redirects may lead to phishing or malicious websites.

## 4. Warning Signs of Suspicious URLs

- Misspelled domain names.
- Unusual or suspicious subdomains.
- Unexpected redirects.
- Unknown website domains.
- Suspicious download links.
- URLs requesting sensitive information unexpectedly.

These signs indicate possible risk, but none of them alone proves that a URL is malicious.

## 5. Tools Used for URL Intelligence

### VirusTotal
VirusTotal analyses URLs and domains using multiple security vendors.

It provides:
- Malicious and suspicious detections.
- Clean and undetected results.
- Domain reputation.
- Historical analysis information.

### URLScan.io
URLScan.io is a website analysis service that can inspect website behaviour in a browser-based sandbox.

It can provide:
- Page title.
- HTTP status.
- IP addresses.
- Connected domains.
- Redirect information.
- Website resources and behaviour.

**Important:** Public scans may be visible to others. Avoid submitting private or sensitive URLs.

### Google Safe Browsing
Google Safe Browsing helps identify websites associated with phishing, malware and other unsafe content.

## 6. Understanding Detection Results

A detection ratio shows how many security vendors flagged a URL.

Example:

`5/90`

This means 5 out of 90 security vendors flagged the URL.

- Multiple malicious detections increase concern.
- Suspicious detections require further investigation.
- Clean results do not guarantee that a URL is safe.
- Unrated results mean that a vendor has not provided a clear classification.

## 7. URL Classification

A SOC Analyst can classify URLs as:

- **Malicious:** Strong evidence indicates harmful activity.
- **Suspicious:** Warning signs or threat intelligence indicate possible risk.
- **Benign:** Available evidence supports normal activity.
- **Unknown:** Not enough information is available.

## 8. SOC Analyst Best Practices

1. Never open suspicious URLs directly on your personal computer.
2. Check URLs using trusted threat intelligence tools.
3. Compare results from multiple sources.
4. Check domain and URL reputation separately.
5. Correlate URL findings with endpoint and network logs.
6. Do not treat a single detection as complete proof.
7. Record evidence and investigation results.

## 9. Key Learning

URL Intelligence helps SOC Analysts identify potentially harmful web addresses.

A URL flagged by threat intelligence tools requires investigation, but a suspicious URL alone does not prove that an endpoint is compromised.
