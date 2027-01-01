# Day 51 – Cloud Security Fundamentals

## 1. What is Cloud Computing?

Cloud computing means using computing resources such as servers, storage, databases and applications over the internet instead of maintaining physical infrastructure.

Examples of cloud providers:
- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud

### Benefits
- No need to purchase physical servers.
- Flexible resources.
- Access services through the internet.
- Pay according to usage.

## 2. Cloud Deployment Models

### Public Cloud
Cloud infrastructure is provided by a third-party provider and shared by multiple customers.

Example: AWS and Microsoft Azure.

### Private Cloud
Cloud infrastructure is dedicated to a single organization.

Example: A bank using its own private cloud infrastructure.

### Hybrid Cloud
Combination of public cloud and private cloud.

Example: A company stores sensitive information in a private cloud and hosts its public website in a public cloud.

### Community Cloud
Cloud infrastructure shared by organizations with similar requirements.

Example: Healthcare organizations sharing cloud infrastructure.

## 3. Cloud Service Models

### IaaS – Infrastructure as a Service
Provides virtual machines, storage and networking.

Example: AWS EC2 and Azure Virtual Machines.

### PaaS – Platform as a Service
Provides a platform for developing and deploying applications without managing the underlying infrastructure.

Example: Google App Engine and Azure App Service.

### SaaS – Software as a Service
Provides ready-to-use software through the internet.

Examples:
- Gmail
- Microsoft 365
- Google Drive

## 4. Shared Responsibility Model

Cloud security responsibilities are shared between the cloud provider and the customer.

### Cloud Provider Responsibility
- Physical data centre security.
- Physical servers.
- Networking hardware.
- Infrastructure maintenance.

### Customer Responsibility
- User accounts.
- Passwords and authentication.
- Access permissions.
- Data security.
- Cloud resource configurations.

Example: If a company makes its cloud database publicly accessible due to incorrect configuration, it is primarily the customer's configuration responsibility.

## 5. Common Cloud Security Risks

### Misconfiguration
Incorrect cloud security settings.

### Account Compromise
An attacker gains unauthorized access to a cloud account.

### Weak Authentication
Weak passwords or disabled MFA.

### Data Exposure
Sensitive information becomes accessible to unauthorized users.

### Excessive Permissions
A user receives more permissions than required.

### Privilege Escalation
An attacker gains higher privileges, such as administrator access.

## 6. Cloud Monitoring for SOC Analysts

SOC Analysts monitor cloud activities to identify suspicious behaviour.

Important activities:
- Successful and failed logins.
- Suspicious IP addresses.
- MFA changes.
- Unauthorized permission changes.
- Unusual data downloads.
- Cloud configuration changes.

## 7. Important Cloud Logs

### AWS CloudTrail
Records AWS account activities and API calls.

### Azure Activity Log
Records activities related to Azure resources.

### Microsoft Entra ID Sign-in Logs
Records user authentication and sign-in activities.

### Google Cloud Audit Logs
Records administrative and resource activities in Google Cloud.

## 8. SOC Analyst Responsibilities

A SOC Analyst should:

1. Investigate suspicious cloud logins.
2. Identify unusual source IP addresses.
3. Verify unauthorized permission changes.
4. Monitor unusual data access and downloads.
5. Correlate events to build an investigation timeline.
6. Escalate suspected account compromises.
7. Preserve evidence and follow incident response procedures.

## 9. Important Learning

- Cloud computing provides computing resources over the internet.
- IaaS provides infrastructure.
- PaaS provides an application development platform.
- SaaS provides ready-to-use software.
- Cloud security follows a shared responsibility model.
- Suspicious cloud activity must be investigated using multiple pieces of evidence.

## Conclusion

Cloud security is important for SOC Analysts because organizations store sensitive information and run business applications in cloud environments. Monitoring authentication, permissions, configurations and data access helps identify potential security incidents.
