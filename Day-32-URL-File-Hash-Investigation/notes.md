# Day 32 – URL & File Hash Investigation

## 1. Objective

To understand how SOC Analysts investigate suspicious URLs and file hashes using VirusTotal and PowerShell.

## 2. What is a URL?

URL stands for Uniform Resource Locator.

It is the address used to access a resource on the internet.

Example:

`https://example.com/login`

URL components:
- Protocol: HTTPS
- Domain: example.com
- Path: /login

### Common Suspicious URL Indicators

- Misspelled domain names.
- Unknown domains.
- Fake login pages.
- Suspicious redirects.
- Unusual subdomains.
- Misleading words such as verify-account or urgent-login.

A suspicious-looking URL is not automatically malicious. Additional investigation is required.

## 3. URL Investigation Using VirusTotal

VirusTotal helps analyze URLs using multiple security vendors.

Important fields:

**Detection Ratio:** Number of security vendors that flagged an indicator compared with the total number of vendors.

**Last Analysis Date:** Date and time of the latest analysis.

**Content Type:** Type of content associated with the URL.

**Redirect Information:** Shows where a URL may redirect, when available.

### Understanding URL Detection Results

- Malicious: Vendor considers the URL malicious.
- Suspicious: Vendor identifies potentially suspicious characteristics.
- Clean: Vendor did not flag the URL.
- Unrated: Vendor did not provide a verdict.

## 4. What is a File Hash?

A file hash is a digital fingerprint generated from file contents using a hashing algorithm.

Common algorithms:

- MD5
- SHA-1
- SHA-256

### SHA-256

SHA-256 generates a 256-bit hash, represented by 64 hexadecimal characters.

Important concepts:

- Same file content normally produces the same hash.
- Changing file content normally produces a different hash.
- Even a small content change can produce a completely different hash.

## 5. File Hash Generation Using PowerShell

Command:

```powershell
Get-FileHash "C:\Path\To\File.txt" -Algorithm SHA256
```

This command calculates the SHA-256 hash of a file.

## 6. File Hash Investigation Using VirusTotal

Steps:

1. Generate the file's SHA-256 hash.
2. Open VirusTotal.
3. Select Search.
4. Paste the hash.
5. Review the existing report if available.
6. If the report is unavailable, consider further investigation or an authorized sample submission.

### Understanding VirusTotal Results

**Undetected:** The vendor did not detect known malicious activity.

**Malicious:** The vendor flagged the file as malicious.

**Suspicious:** The vendor identified potentially suspicious activity.

**Unable to process file type:** The vendor could not analyze that particular file format.

**Item not found:** VirusTotal does not have an existing report for the searched hash.

Important: Undetected does not guarantee that a file is completely safe.

## 7. What to Do When a Hash Is Not Found?

A SOC Analyst should:

1. Verify the SHA-256 hash.
2. Check file name, size and type.
3. Investigate the file source and location.
4. Check the digital signature and publisher, if applicable.
5. Review endpoint logs for file creation and execution.
6. Consider uploading the sample only when authorized and permitted by organizational policy.

Confidential files should not be uploaded to public analysis platforms without authorization.

## 8. File Integrity Checking

File integrity checking means verifying whether a file has changed by comparing its hashes.

Example:

- Original file hash: Hash A
- Modified file hash: Hash B

If Hash A and Hash B are different, the file contents may have changed.

A changed hash does not automatically mean malware.

## 9. Key Learning

- URLs and file hashes are important IOCs.
- VirusTotal helps investigate suspicious indicators.
- Hash searches may return Item not found.
- File uploads can provide additional analysis.
- Undetected is not the same as guaranteed safe.
- Always investigate additional evidence before making a security decision.
