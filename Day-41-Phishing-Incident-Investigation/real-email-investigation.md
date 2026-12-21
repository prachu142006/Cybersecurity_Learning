# Real-World Email Investigation – Broxer Jobs

## 1. Investigation Overview

**Email Subject:** New: make your resume free on your phone

**Sender:** jobs@alerts.broxer.com

**Recipient:** Employee Gmail account

**Date:** December 4, 2026

**Email Provider:** Gmail

**Initial Status:** Marked as Spam by Gmail.

**Investigation Objective:** Determine whether the promotional email is legitimate, suspicious or malicious.

## 2. Email Header Investigation

| Field | Observed Result |
|---|---|
| From | jobs@alerts.broxer.com |
| Mailed-by | alerts.broxer.com |
| Signed-by | alerts.broxer.com |
| SPF | PASS |
| DKIM | PASS |
| DMARC | PASS |
| TLS | Standard Encryption |
| Message-ID Domain | alerts.broxer.com |

### Analysis

- SPF passed, indicating the sending IP was authorised under the relevant SPF policy.
- DKIM passed, indicating successful email signature verification.
- DMARC passed, indicating successful authentication and alignment.
- Sender, mailed-by and signed-by domains were consistent.

**Finding:** No email authentication failure was observed.

## 3. URL Investigation – Link 1

**Purpose:** Broxer Resume Builder App

**Investigated URL:**

https://broxer.com/get-app?app=resume&from=email_launch

**Tool:** VirusTotal

| Field | Result |
|---|---|
| Detection Ratio | 1/93 |
| Fortinet | Phishing |
| alphaMountain.ai | Suspicious |
| Gridinsoft | Suspicious |
| Google Safe Browsing | Clean |
| HTTP Status | 200 |
| Domain | broxer.com |
| Reported IP | 142.251.157.7 |
| Content Type | text/html |
| Redirect Destination | Google Play Store |
| Trackers | Present |
| External Resources | Present |

**Redirect Destination:**

Google Play Store – Broxer Resume App.

### Analysis

The URL redirected to a Google Play Store app listing. Most listed security vendors showed Clean results, but three vendors displayed warning classifications.

## 4. URL Investigation – Link 2

**Purpose:** Broxer Jobs App

**Investigated URL:**

https://broxer.com/get-app?app=candidate&from=email_launch

**Tool:** VirusTotal

| Field | Result |
|---|---|
| Detection Ratio | 1/93 |
| Fortinet | Phishing |
| alphaMountain.ai | Suspicious |
| Gridinsoft | Suspicious |
| Google Safe Browsing | Clean |
| HTTP Status | 200 |
| Domain | broxer.com |
| Reported IP | 142.251.154.7 |
| Content Type | text/html |
| Redirect Destination | Google Play Store |
| Trackers | Present |
| External Resources | Present |

**Redirect Destination:**

Google Play Store – Broxer Jobs App.

### Analysis

The second URL showed a similar detection pattern and redirected to a Google Play Store app listing.

## 5. Comparison of Both URLs

| Investigation | Resume App | Jobs App |
|---|---|---|
| Detection Ratio | 1/93 | 1/93 |
| Fortinet | Phishing | Phishing |
| alphaMountain.ai | Suspicious | Suspicious |
| Gridinsoft | Suspicious | Suspicious |
| Google Safe Browsing | Clean | Clean |
| HTTP Status | 200 | 200 |
| Redirect | Google Play | Google Play |

## 6. Positive Indicators

1. SPF, DKIM and DMARC passed.
2. Sender and signing domains were consistent.
3. Both URLs used the broxer.com domain.
4. Both URLs redirected to Google Play Store listings.
5. Most listed security vendors showed Clean results.
6. No credential or OTP request was visible in the email content.
7. No suspicious attachment was observed.

## 7. Warning Indicators

1. Fortinet classified both URLs as Phishing.
2. alphaMountain.ai classified both URLs as Suspicious.
3. Gridinsoft classified both URLs as Suspicious.
4. Gmail placed the email in the Spam folder.

These warnings require further verification and should not be ignored.

## 8. Final SOC Assessment

**Classification:** Likely Legitimate Promotional Email – Low Confidence Security Concern.

### Reasoning

Email authentication passed, sender information was consistent, and both URLs redirected to Google Play Store listings.

However, three security vendors reported phishing or suspicious classifications.

Therefore, the email should not be declared completely safe without further verification of the app publisher, domain ownership and security vendor warnings.

## 9. Investigation Tools

- Gmail – Email header analysis.
- VirusTotal – URL reputation investigation.
- Google Safe Browsing – URL safety information.

## 10. Learning Outcomes

- Investigated a real promotional email.
- Analysed email authentication results.
- Examined sender and signing domains.
- Investigated two URLs using VirusTotal.
- Compared security vendor verdicts.
- Analysed URL redirects and HTTP responses.
- Practised evidence-based SOC classification.
