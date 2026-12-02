# SOC Investigation Report – Phishing Email

## 1. Incident Overview

**Incident Type:** Potential Phishing Attack  
**Investigation Area:** Email Security  
**Severity:** Requires assessment  
**Preliminary Classification:** Suspicious Activity

## 2. Alert Details

A suspicious email was identified with the following details:

| Field | Value |
|---|---|
| From | support@microsoft-security.com |
| Reply-To | verify@micros0ft-login.com |
| Subject | URGENT! Account Suspension Warning |
| URL | http://micros0ft-account-verify.com |
| Attachment | Account_Verification.docm |

## 3. Authentication Results

| Mechanism | Result |
|---|---|
| SPF | PASS |
| DKIM | PASS |
| DMARC | FAIL |

### Analysis

SPF and DKIM passed, but DMARC failed.

Possible explanation: SPF or DKIM authenticated domains did not align with the visible From domain.

This requires further verification using the complete email headers.

## 4. Suspicious Indicators

1. Suspicious Reply-To domain.
2. Typosquatting using `micros0ft`.
3. Urgent account suspension warning.
4. Suspicious verification URL.
5. Unexpected macro-enabled Word attachment.
6. DMARC authentication failure.

## 5. User Activity

| Activity | Status |
|---|---|
| Email received | Yes |
| Link clicked | Yes |
| Credentials entered | No |
| Attachment downloaded | Yes |
| Attachment executed | Unknown |

## 6. Endpoint Investigation Plan

The following Sysmon events should be investigated:

- Event ID 1: Identify suspicious process creation.
- Event ID 3: Identify suspicious network connections.
- Event ID 11: Investigate file creation.

Special attention should be given to Microsoft Word launching PowerShell, CMD or other unexpected processes.

## 7. Recommended Containment

1. Report the incident to the security team.
2. Quarantine the email.
3. Preserve the attachment as evidence.
4. Analyse the attachment hash and reputation.
5. Verify whether the attachment executed.
6. Isolate the endpoint if compromise is suspected.
7. Block confirmed malicious indicators according to organizational policy.
8. Escalate the investigation to the Incident Response Team.

## 8. Final Preliminary Assessment

**Classification: Suspicious Activity – Further Investigation Required**

### Reasoning

The email contains multiple phishing indicators, and the user downloaded the attachment.

However, attachment execution and malicious behaviour have not been confirmed.

Therefore, the available evidence does not justify classifying this as a confirmed malware incident.

## 9. Investigation Limitations

- Actual email headers were not collected.
- Attachment hash and reputation were not verified.
- Attachment execution status remains unknown.
- No actual endpoint evidence was collected for this simulated scenario.

## 10. Conclusion

The email demonstrates characteristics of a potential phishing attack.

Further email, attachment and endpoint investigation is necessary to determine whether the system was compromised.

The case should remain open until sufficient evidence is collected and reviewed.
