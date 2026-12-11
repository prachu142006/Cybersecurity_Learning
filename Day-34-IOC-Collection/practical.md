# Day 34 – IOC Collection Practical

## 1. Objective

The objective of this practical was to understand how to identify, collect and organise Indicators of Compromise (IOCs) using threat intelligence sources and security logs.

The existing TI-001 investigation was used as a reference.

## 2. Tools Used

- VirusTotal
- AbuseIPDB
- Splunk

## 3. IOC Identification

The following indicators were identified during the TI-001 investigation.

| IOC Type | Indicator | Source |
|---|---|---|
| Domain | `buxumekazumpartners.sbs` | VirusTotal |
| URL | `http://buxumekazumpartners.sbs/` | VirusTotal |
| IP Address | `8.8.8.8` | VirusTotal |
| Historical IP | `140.57.212.44` | VirusTotal |
| Historical IP | `82.29.54.115` | VirusTotal |
| Historical IP | `172.67.198.252` | VirusTotal |
| Historical IP | `104.21.50.11` | VirusTotal |

## 4. IOC Analysis

### 4.1 Domain

- Domain: `buxumekazumpartners.sbs`
- VirusTotal detection: 9/92 malicious
- DGA tag was present.
- Classification: Suspicious

### 4.2 URL

- URL: `http://buxumekazumpartners.sbs/`
- VirusTotal reported malicious and suspicious detections.
- Classification: Suspicious

### 4.3 IP Address

- IP: `8.8.8.8`
- VirusTotal detection: 1/92
- Associated organization: Google LLC
- AbuseIPDB confidence score: 0%
- Total AbuseIPDB reports: 582
- Whitelist status: Whitelisted IP

Classification: Low Risk / Further Investigation based on context.

### 4.4 Historical IP Addresses

The following historical IP associations were identified:

- `140.57.212.44`
- `82.29.54.115`
- `172.67.198.252`
- `104.21.50.11`

These are historical associations with the investigated domain. They should not automatically be classified as malicious.

## 5. IOC Inventory Fields

An IOC Inventory should contain the following information:

| Field | Purpose |
|---|---|
| IOC Type | Identifies the indicator category |
| Indicator | Stores the actual indicator |
| Source | Records where it was discovered |
| Detection | Stores reputation or detection results |
| Collection Date | Records when it was collected |
| Status | Stores the investigation classification |
| Confidence Level | Records analyst confidence |
| Remarks | Stores additional observations |

## 6. Important Investigation Observations

1. Multiple types of IOCs can be collected during one investigation.
2. VirusTotal detection results provide reputation information.
3. Historical IP associations do not prove malicious activity.
4. Shared infrastructure such as Google Public DNS requires additional context.
5. Splunk logs can help correlate indicators with endpoint activity.

## 7. Final Assessment

IOC collection helps organise potential threat indicators for further investigation.

The collected indicators must be validated using threat intelligence sources and endpoint or network logs before making a final security decision.

**Important:** An IOC is an indicator for investigation, not automatic proof of compromise.

## 8. Conclusion

This practical demonstrated how to identify different IOC types, collect indicators from threat intelligence sources and maintain their details in an organised inventory.

These skills are useful for SOC monitoring, threat hunting and incident response.
