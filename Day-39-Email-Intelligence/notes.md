**# Day 39 – Email Intelligence

## 1. What is Email Intelligence?

Email Intelligence is the process of analysing email information to identify phishing, spam, malicious attachments and suspicious links.

It helps SOC Analysts investigate email-based cyberattacks.

## 2. What is Email Phishing?

Phishing is a cyberattack in which an attacker sends fraudulent messages to trick users into sharing sensitive information or performing harmful actions.

Common targets:
- Passwords
- Banking details
- OTPs
- Personal information
- Login credentials

### Types of Phishing

**Email Phishing:** Fake emails sent to many users to steal information.

**Spear Phishing:** Targeted phishing emails designed for a particular person or organisation.

**Whaling:** Phishing attacks targeting senior executives.

**Business Email Compromise (BEC):** An attacker impersonates a trusted person or organisation to trick employees into transferring money or sharing information.

## 3. Important Email Components

| Component | Meaning |
|---|---|
| From | Sender's email address |
| To | Receiver's email address |
| Subject | Email topic |
| Date | Email sent or received time |
| Reply-To | Address where replies are directed |
| Return-Path | Envelope sender used for delivery and bounce handling |
| Attachment | File attached to the email |
| Email Body | Actual message content |

## 4. What are Email Headers?

Email headers contain technical information about how an email was sent and delivered.

Important header fields:

- **From:** Shows the sender address.
- **Reply-To:** Specifies where replies will be directed.
- **Return-Path:** Shows the envelope sender address.
- **Received:** Shows the mail servers through which the email travelled.
- **Message-ID:** Unique identifier assigned to an email message.
- **Authentication-Results:** Contains email authentication results.

## 5. Email Authentication Methods

### SPF (Sender Policy Framework)

Checks whether the sending mail server is authorised to send emails for a domain.

### DKIM (DomainKeys Identified Mail)

Uses a cryptographic signature to help verify that an email was authorised by the signing domain and that signed content has not been altered.

### DMARC (Domain-based Message Authentication, Reporting and Conformance)

Uses SPF and DKIM results along with domain alignment policies to help prevent email spoofing.

### Authentication Results

| Result | Meaning |
|---|---|
| Pass | Authentication check passed |
| Fail | Authentication check failed |
| Softfail | SPF indicates a possible policy failure |
| Neutral | No definitive SPF assertion |
| None | No applicable authentication result |
| Temperror | Temporary authentication error |
| Permerror | Permanent configuration or evaluation error |

## 6. Common Phishing Indicators

1. Unknown or suspicious sender domain.
2. Mismatched sender and Reply-To addresses.
3. Urgent or threatening language.
4. Suspicious links.
5. Unexpected attachments.
6. Spelling or grammatical mistakes.
7. Requests for passwords, OTPs or financial details.
8. Failed SPF, DKIM or DMARC checks.

One indicator alone does not prove that an email is malicious.

## 7. SOC Analyst Investigation Process

1. Check the sender's email address and domain.
2. Inspect the Reply-To and Return-Path fields.
3. Review the email subject and body.
4. Inspect email headers.
5. Check SPF, DKIM and DMARC results.
6. Investigate suspicious links and attachments safely.
7. Correlate findings and classify the email.
8. Report or quarantine suspicious emails according to organisational procedures.

## 8. Email Classification

- **Benign:** Available evidence supports normal email activity.
- **Suspicious:** Warning signs indicate possible malicious activity.
- **Malicious:** Strong evidence confirms harmful activity.
- **Unknown:** Not enough information is available.

## 9. Important Security Practices

- Never click suspicious links.
- Never open unexpected attachments.
- Never share passwords, PINs or OTPs through email links.
- Report suspicious emails to the IT/SOC team.
- Do not rely on a single authentication result.
- Correlate multiple indicators before making a final decision.

## 10. Key Learning

Email Intelligence helps SOC Analysts identify phishing attempts and investigate suspicious email activity.

Email headers and authentication methods such as SPF, DKIM and DMARC provide useful evidence during email investigations.**
