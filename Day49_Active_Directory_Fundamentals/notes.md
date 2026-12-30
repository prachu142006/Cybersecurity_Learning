# Day 49 – Active Directory Fundamentals

## 1. What is Active Directory?

Active Directory (AD) is a Microsoft directory service used to centrally manage users, computers, groups and resources in an organization.

It helps administrators manage authentication, permissions and security policies.

## 2. Important Active Directory Components

### Domain
A domain is a logical structure that contains users, computers and other resources managed centrally.

Example: company.local

### Domain Controller (DC)
A Domain Controller is a Windows Server running Active Directory Domain Services (AD DS).

Its responsibilities include:
- User authentication.
- Managing domain accounts.
- Managing computers and groups.
- Applying security policies.

### AD DS
Active Directory Domain Services is the directory service that stores and manages information about domain objects.

### NTDS.dit
NTDS.dit is the main Active Directory database file. It stores directory information such as users, groups and computers.

### Forest
A forest is the highest-level logical structure in Active Directory. It can contain one or multiple domains.

## 3. LDAP

LDAP stands for Lightweight Directory Access Protocol.

It is used to access and manage directory information.

Common ports:
- LDAP: 389
- LDAPS: 636

## 4. Kerberos Authentication

Kerberos is a network authentication protocol used in Active Directory environments.

Important components:
- KDC: Key Distribution Center.
- TGT: Ticket Granting Ticket.
- TGS: Ticket Granting Service.
- Service Ticket: Used to access a particular service.
- SPN: Service Principal Name.

Simplified authentication process:

1. User requests authentication.
2. Domain Controller verifies the user.
3. User receives a Ticket Granting Ticket.
4. User requests a service ticket.
5. The service verifies the ticket and checks access permissions.

## 5. Active Directory Objects

### Users
Represent individual accounts.

### Groups
Organize users and help assign permissions to multiple accounts.

### Organizational Units (OU)
Organize AD objects and help administrators apply Group Policies.

## 6. Important Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4720 | User account created |
| 4722 | User account enabled |
| 4724 | Password reset attempt |
| 4726 | User account deleted |
| 4732 | Member added to local security group |
| 4733 | Member removed from local security group |
| 4728 | Member added to global security group |
| 4735 | Security-enabled local group changed |
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |
| 4770 | Kerberos service ticket renewed |
| 4771 | Kerberos pre-authentication failed |

## 7. SOC Analyst Importance

A SOC Analyst monitors Active Directory activity to identify:

- Unauthorized account creation.
- Suspicious group membership changes.
- Unexpected administrator privileges.
- Suspicious authentication attempts.
- Kerberos-related attacks.
- Unauthorized access to domain resources.

## 8. Important Security Concepts

### UAC
User Account Control helps control administrative privileges in Windows.

### Integrity Levels
- Medium: Normal application execution.
- High: Elevated administrative execution.

### Local Account vs Domain Account
A local account belongs to an individual computer, whereas a domain account is centrally managed through Active Directory.

## Conclusion

Active Directory is an important part of enterprise security. Understanding its architecture, authentication mechanisms, users, groups and security events helps SOC Analysts investigate account-related threats and unauthorized access.
