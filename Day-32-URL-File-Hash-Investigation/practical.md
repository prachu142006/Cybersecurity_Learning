# Day 32 – URL & File Hash Investigation Practical

## 1. Objective

To investigate a suspicious URL and understand file hash generation, comparison and analysis using VirusTotal.

## 2. Tools Used

- VirusTotal
- PowerShell
- Windows 10

# Practical 1 – URL Investigation

## 3. Investigated URL

`http://buxumekazumpartners.sbs/`

## 4. VirusTotal Findings

- Domain: buxumekazumpartners.sbs
- Associated IP: 8.8.8.8
- Content Type: text/html
- Last Analysis: 9 December 2026
- Analysis Time: 11:34:46 UTC
- Connection Status: Could not connect

### Security Vendor Results

- 9 vendors classified the URL as Malicious or Malware.
- 3 vendors classified it as Suspicious.
- Multiple vendors classified it as Clean.
- Other vendors returned Unrated.

### Analysis

Multiple security vendors flagged the URL as malicious or suspicious.

The domain had also shown 10/92 detections and a DGA tag during the previous day's domain investigation.

The URL analysis could not retrieve the webpage content.

The associated IP 8.8.8.8 belongs to Google's public DNS service, but this does not establish that the domain belongs to Google.

### Conclusion

Classification: High Suspicion – Potentially Malicious.

The URL requires further investigation. The available findings do not prove successful phishing, malware infection or system compromise.

# Practical 2 – SHA-256 Hash Generation

## 5. Creating a Test File

A harmless text file named `hash-test.txt` was created on the Windows Desktop.

PowerShell command:

```powershell
"Day 32 File Hash Investigation" | Out-File "$env:USERPROFILE\Desktop\hash-test.txt"
```

## 6. Generating the First Hash

Command:

```powershell
Get-FileHash "$env:USERPROFILE\Desktop\hash-test.txt" -Algorithm SHA256
```

First SHA-256 hash:

```text
A219369278E4D00C45600166C3A8C0C00B8D55634B249251060703512D408A26
```

## 7. Hash Change Experiment

The file content was modified.

Command:

```powershell
"Day 32 File Hash Investigation Updated" | Out-File "$env:USERPROFILE\Desktop\hash-test.txt"
```

The SHA-256 hash was generated again.

Second hash:

```text
8981D98150CCC124DFF5F9141AF92D148C41ECB50CEC2B3131710A566A26DAB0
```

### Observation

The first and second hashes were different because the file content had changed.

This demonstrated how SHA-256 can be used for file integrity checking.

# Practical 3 – VirusTotal Hash Investigation

## 8. First Hash Search

The first SHA-256 hash was searched in VirusTotal.

Result:

`Item not found`

### Analysis

VirusTotal did not have an existing report for the hash.

This did not prove that the file was safe or malicious.

## 9. Second Hash Search

The second SHA-256 hash was also searched.

Result:

`Item not found`

The existing report was unavailable for this hash as well.

## 10. Uploading the Test File

The locally created `hash-test.txt` file was submitted to VirusTotal for analysis.

### VirusTotal Findings

| Field | Result |
|---|---|
| File Name | hash-test.txt |
| File Size | 82 Bytes |
| File Type | text |
| Algorithm | SHA-256 |
| Detection | No security vendors flagged this file as malicious |
| Last Analysis | A moment ago |

### Security Vendor Results

- Multiple vendors returned Undetected.
- Some vendors returned Unable to process file type.
- No vendor flagged the file as malicious.

### Analysis

The uploaded text file did not receive any malicious detections.

Undetected means the vendor did not identify known malicious activity.

Unable to process file type means the vendor could not analyze that particular file format.

These results do not guarantee that every file is completely safe.

### Conclusion

Classification: No Malicious Detection Observed.

The test file was successfully analyzed by VirusTotal, and no security vendor flagged it as malicious.

# 11. Final Investigation Summary

| Investigation | Result |
|---|---|
| URL Investigation | Multiple malicious and suspicious detections |
| First Hash Search | Item not found |
| Second Hash Search | Item not found |
| Test File Upload | Successfully analyzed |
| Test File Detection | No malicious detections observed |
| Hash Change Experiment | Different hashes after content modification |

# 12. Investigation Limitations

- VirusTotal could not retrieve the investigated URL's webpage content.
- Hash searches did not initially return existing reports.
- Undetected does not guarantee complete safety.
- Some security vendors could not process the text file format.
- The test file was harmless and was not a real malware sample.

# 13. Final Learning Outcome

During this practical, I learned:

1. How to investigate suspicious URLs using VirusTotal.
2. How to generate SHA-256 hashes using PowerShell.
3. How file content changes affect hashes.
4. How to search hashes in VirusTotal.
5. What Item not found means.
6. How to submit an authorized test file for analysis.
7. How to interpret Undetected and Unable to process file type results.

## Final Conclusion

URL and file hash investigation are important SOC Analyst skills.

VirusTotal provides useful threat intelligence, but its results must be correlated with additional evidence before declaring a file or URL malicious.
