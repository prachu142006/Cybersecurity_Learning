# Day 51 – Cloud Security Fundamentals Practical

## Objective

To understand cloud security concepts, identify common cloud security risks and practise investigating suspicious cloud activities from a SOC Analyst perspective.

## Practical 1: Identify Cloud Deployment Models

Studied four cloud deployment models:

1. Public Cloud
2. Private Cloud
3. Hybrid Cloud
4. Community Cloud

### Observations

- Public Cloud: Infrastructure shared by multiple customers.
- Private Cloud: Infrastructure dedicated to one organization.
- Hybrid Cloud: Combination of public and private cloud.
- Community Cloud: Infrastructure shared by organizations with similar requirements.

## Practical 2: Identify Cloud Service Models

Studied three cloud service models:

| Model | Example |
|---|---|
| IaaS | AWS EC2 |
| PaaS | Google App Engine |
| SaaS | Gmail |

### Observation

Different service models provide different levels of infrastructure and application management.

## Practical 3: Shared Responsibility Model

### Scenario

A company stores its database on AWS. Due to incorrect access configuration, the database becomes publicly accessible.

### Investigation

Identified that cloud providers manage the underlying infrastructure, while customers are responsible for configuring access to their cloud resources.

### Finding

Incorrect database access configuration is primarily the customer's responsibility.

## Practical 4: Identify Cloud Security Risks

Studied the following risks:

1. Misconfiguration
2. Account Compromise
3. Weak Authentication
4. Data Exposure
5. Excessive Permissions
6. Privilege Escalation

### Observation

Incorrect permissions and weak authentication can increase the risk of unauthorized cloud access.

## Practical 5: Cloud Security Monitoring

Studied important cloud monitoring services:

- AWS CloudTrail
- Azure Activity Log
- Microsoft Entra ID Sign-in Logs
- Google Cloud Audit Logs

### Observation

These logs help SOC Analysts investigate authentication activity, administrative changes and resource access.

## Practical 6: Cloud Security Incident Investigation

### Scenario

A company observes the following suspicious activities:

1. Employee account login from an unknown IP address.
2. Successful login without MFA.
3. Administrator permissions granted to the account.
4. Large amounts of company data downloaded.

### Investigation Steps

1. Identify the affected user account.
2. Verify the source IP address.
3. Investigate who granted administrator permissions.
4. Check the timestamps of login and permission changes.
5. Identify what data was downloaded.
6. Verify whether the activities were authorized.
7. Escalate the incident if unauthorized activity is confirmed.

### Findings

The observed activities indicate possible:

- Cloud Account Compromise
- Privilege Escalation
- Data Exfiltration

### Initial Priority

HIGH

The combination of suspicious authentication, privilege changes and large data downloads requires urgent investigation.

**Note:** Suspicious activity should not automatically be treated as confirmed compromise. Additional evidence and user verification are required.

## Final Learning Outcomes

- Understood cloud computing fundamentals.
- Identified cloud deployment and service models.
- Understood the Shared Responsibility Model.
- Identified common cloud security risks.
- Learned about important cloud audit logs.
- Practised investigating a simulated cloud security incident.

## Conclusion

Cloud security monitoring is an important responsibility of SOC Analysts. Authentication logs, permission changes, IP addresses and data access activities provide useful evidence during cloud security investigations.
