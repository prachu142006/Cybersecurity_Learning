# Day 25 – Practical: Phishing Email Investigation

## Objective
Investigate a suspicious phishing email and identify security indicators using email headers, authentication results and endpoint investigation concepts.

## Practical 1: Identify Phishing Indicators

Sample email:

From: security@microsoft.com

Reply-To: support@micros0ft-login.com

Subject: Your Account Will Be Blocked!

URL: http://micros0ft-login-verification.com

### Observations

1. The Reply-To domain contains a spelling mistake.
2. The letter `o` is replaced by the number `0`.
3. The email uses urgent account verification language.
4. The URL contains a suspicious domain.

### Result
The email contains multiple phishing indicators and requires investigation.

## Practical 2: Email Authentication Analysis

Sample authentication results:

SPF: PASS  
DKIM: PASS  
DMARC: FAIL

### Investigation

- SPF PASS: Sending server passed SPF authentication.
- DKIM PASS: Digital signature verification passed.
- DMARC FAIL: DMARC authentication or domain alignment requirements failed.

### Result
The email remains suspicious even though SPF and DKIM passed.

## Practical 3: URL and Attachment Investigation

Sample URL:

http://micros0ft-account-verify.com

Sample attachment:

Account_Verification.docm

### Investigation Points

- Check domain spelling and reputation.
- Analyse URL redirects using approved security tools.
- Check attachment reputation and SHA256 hash.
- Determine whether the document was opened.
- Check whether macros executed.
- Investigate suspicious child processes.

### Result
The URL and attachment require further investigation. Their presence alone does not confirm malware.

## Practical 4: Endpoint Investigation

Important Sysmon Event IDs:

### Event ID 1 – Process Creation
Investigate whether opening the document launched suspicious processes.

Example:

WINWORD.EXE → powershell.exe → cmd.exe

This process chain is suspicious and requires investigation.

### Event ID 3 – Network Connection
Check whether a suspicious process established connections to external IP addresses or domains.

### Event ID 11 – File Creation
Check whether suspicious files were created during the investigation.

## Practical 5: Complete Investigation Scenario

### Alert Details

From: support@microsoft-security.com

Reply-To: verify@micros0ft-login.com

Subject: URGENT! Account Suspension Warning

URL: http://micros0ft-account-verify.com

Attachment: Account_Verification.docm

Authentication:
- SPF: PASS
- DKIM: PASS
- DMARC: FAIL

User Activity:
- Email received: YES
- Link clicked: YES
- Credentials entered: NO
- Attachment downloaded: YES
- Attachment executed: UNKNOWN

### Findings

1. Sender and Reply-To domains are suspicious.
2. The domain uses typosquatting.
3. The subject creates urgency.
4. The URL is suspicious.
5. A macro-enabled Word document was downloaded.
6. DMARC authentication failed.
7. Attachment execution has not been established.

### Recommended Actions

1. Report the incident to the security team.
2. Quarantine the suspicious email.
3. Preserve the attachment for investigation.
4. Check its hash and reputation.
5. Investigate process creation and network activity.
6. Isolate the endpoint if compromise is suspected, following organizational policy.
7. Escalate findings to the Incident Response Team.

## Conclusion

The investigated email contains multiple phishing indicators. The activity is classified as suspicious because the attachment was downloaded but its execution and malicious behaviour have not been confirmed.
