# Day 40 – Email Header Analysis & Email Authentication Investigation

## 1. Email Header Analysis

Email header analysis means examining technical information in an email to identify suspicious senders, email spoofing, phishing attempts and authentication failures.

Important email header fields:

- From: Displays the claimed sender.
- To: Displays the recipient.
- Reply-To: Indicates where replies are directed.
- Return-Path: Shows the envelope sender address used for email delivery and bounce handling.
- Received: Shows the mail servers involved in email delivery.
- Message-ID: Unique identifier of an email.
- Authentication-Results: Contains SPF, DKIM and DMARC authentication results.

## 2. Email Spoofing

Email spoofing means falsifying email sender information to make an email appear to come from a trusted organisation.

Example:

support@paypal-security-alert.com

This address may imitate PayPal but does not establish that the email came from PayPal.

## 3. Received Header

Received headers provide information about the mail servers involved in email delivery.

Multiple Received headers are generally read from bottom to top to understand the email route.

However, lower headers can potentially be forged, so they must be interpreted carefully.

## 4. SPF – Sender Policy Framework

SPF checks whether the sending mail server is authorised to send emails for the envelope sender domain.

Common results:

- Pass: Sending server passed SPF validation.
- Fail: Sending server failed SPF validation.
- Softfail: Server is not authorised, but the policy indicates a less definitive failure.
- Neutral: Domain makes no definitive statement.
- None: No applicable SPF record or result.
- Temperror: Temporary error occurred.
- Permerror: Permanent error occurred while evaluating the SPF policy.

Important: SPF does not directly authenticate the visible From domain.

## 5. DKIM – DomainKeys Identified Mail

DKIM uses a digital signature to verify that the signed email content has not been improperly modified and that the signature is valid for the signing domain.

Example:

DKIM-Signature: d=company.com

Here, company.com is the DKIM signing domain.

- DKIM Pass: Signature successfully verified.
- DKIM Fail: Signature verification failed.

A DKIM pass does not guarantee that an email is safe.

## 6. DMARC – Domain-based Message Authentication, Reporting and Conformance

DMARC checks whether SPF or DKIM passes and aligns with the visible From domain.

At least one of the two authentication methods must pass and align for DMARC to pass.

Example:

From: support@company.com

Return-Path: bounce@company.com

DKIM: d=company.com

SPF: Pass  
DKIM: Pass  
DMARC: Pass

### DMARC Policies

- None: Monitoring policy.
- Quarantine: Requests suspicious failing emails to be treated as suspicious, commonly sent to spam.
- Reject: Requests rejection of emails that fail DMARC.

Example DNS policy:

v=DMARC1; p=reject;

## 7. SPF, DKIM and DMARC Comparison

- SPF: Checks sending server authorisation.
- DKIM: Verifies the digital signature.
- DMARC: Checks authentication and domain alignment.

## 8. Email Authentication Investigation

SOC analysts should:

1. Examine the visible From address.
2. Check Reply-To and Return-Path.
3. Review Received headers.
4. Check SPF authentication.
5. Check DKIM authentication and signing domain.
6. Check DMARC authentication and alignment.
7. Investigate suspicious links and attachments.
8. Review urgency, threats and credential requests.
9. Correlate findings before classifying the email.

## 9. Useful Investigation Tools

- Google Admin Toolbox Messageheader
- Microsoft Message Header Analyzer
- MXToolbox
- VirusTotal

Do not upload confidential email headers or company emails to public analysis tools without permission.

## 10. Important SOC Analyst Learning

- SPF Pass does not mean an email is safe.
- DKIM Pass does not mean an email is safe.
- DMARC Pass does not guarantee an email is safe.
- Authentication results must be investigated along with other phishing indicators.
- Suspicious indicators require further investigation before declaring an email malicious.
