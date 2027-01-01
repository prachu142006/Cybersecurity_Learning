# Day 51 – Cloud Security Fundamentals: Practical Investigation

## 1. Objective

To investigate AWS account activity using AWS CloudTrail and examine IAM role permissions and service access history.

The objective was to understand how a SOC analyst investigates:
- AWS Console login activity.
- IAM role creation and permissions.
- AWS service access history.
- EC2, ECR and Systems Manager activity.
- CloudTrail evidence and investigation limitations.

## 2. Environment and Tools

- Cloud Provider: Amazon Web Services (AWS)
- Console: AWS Management Console
- Investigation Service: AWS CloudTrail
- Identity and Access Management: AWS IAM
- Investigation Region observed: Asia Pacific (Mumbai – ap-south-1)
- Investigation Method: AWS Console Event History and IAM Last Accessed

No new AWS infrastructure was created during this practical.

## 3. Practical 1 – AWS CloudTrail Event History

### Steps performed

1. Logged into AWS Management Console.
2. Searched for AWS CloudTrail.
3. Opened Event History.
4. Reviewed available AWS management events.

### Observations

The Event History contained events such as:
- ConsoleLogin
- GetSessionToken
- CreateRole
- AttachRolePolicy
- CreateInstanceProfile
- AddRoleToInstanceProfile

These events demonstrated how AWS records account activity and IAM configuration changes.

### SOC relevance

A SOC analyst can use CloudTrail to investigate:
- Who performed an AWS action.
- When an action occurred.
- Which AWS service was involved.
- Which resources were affected.
- Whether an action was authorized.

## 4. Practical 2 – Root Console Login Investigation

### Failed login event

Event details observed:

| Field | Observation |
|---|---|
| Event name | ConsoleLogin |
| User identity | Root |
| Event source | signin.amazonaws.com |
| Event result | Failure |
| Error message | Login with alternative factors: User email verification failed |
| AFAUsed | Yes |
| Region | us-east-1 |

The user confirmed that they were attempting to log in around this time.

### Successful login event

A subsequent ConsoleLogin event showed:

- User identity: Root
- Event result: Success
- AFAUsed: Yes

The user confirmed successfully accessing the AWS Console around this time.

### Investigation conclusion

**Classification: Expected User Activity – Failed Authentication Followed by Successful Login.**

The failed authentication was consistent with the user's reported login attempt.

AFAUsed indicates an alternative authentication factor was used. It should not automatically be interpreted as proof that MFA was enabled.

A single failed login does not establish a brute-force attack.

## 5. Practical 3 – IAM Role Investigation

An IAM role created for an earlier project was investigated.

### Role creation details

| Field | Observation |
|---|---|
| Creation date | October 25, 2026 |
| Role type | IAM role |
| Trusted service | EC2 |
| Maximum session duration | 1 hour |
| Permissions boundary | Not set |

The trust relationship allowed the EC2 service to assume the role.

### Attached policies

Three AWS-managed policies were observed:

1. AmazonEC2ContainerRegistryReadOnly
2. AmazonSSMManagedInstanceCore
3. CloudWatchAgentServerPolicy

### Policy purpose

**AmazonEC2ContainerRegistryReadOnly**

Provides read-only access to Amazon Elastic Container Registry (ECR).

**AmazonSSMManagedInstanceCore**

Provides permissions used by managed instances to communicate with AWS Systems Manager.

**CloudWatchAgentServerPolicy**

Provides permissions used by the CloudWatch Agent.

An instance profile was also created and the role was added to it.

### SOC observation

The role configuration was consistent with an EC2 workload that could interact with ECR, Systems Manager and CloudWatch.

The user confirmed that this role was created for an earlier project.

Role creation and policy attachment were observed in CloudTrail Event History.

## 6. Practical 4 – IAM Last Accessed Investigation

The IAM role's Last Accessed tab was examined.

### Service-level observations

| AWS Service | Last accessed |
|---|---|
| AWS Systems Manager | 67 days ago |
| Amazon Message Gateway Service | 67 days ago |
| Amazon EC2 | 68 days ago |
| Amazon Message Delivery Service | 68 days ago |
| Amazon Elastic Container Registry | 68 days ago |
| Amazon CloudWatch | Not accessed in tracking period |
| Amazon CloudWatch Logs | Not accessed in tracking period |
| AWS X-Ray | Not accessed in tracking period |

### Important finding

The role had recorded activity involving EC2, ECR and Systems Manager.

Therefore, it would be incorrect to classify the role as completely unused.

## 7. Practical 5 – EC2 Action-Level Investigation

The Amazon EC2 service was opened under Last Accessed.

### Observation

| Action | Last accessed |
|---|---|
| DescribeVolumes | Not accessed in tracking period |

Although service-level EC2 activity was reported 68 days ago, the displayed DescribeVolumes action was not accessed during the tracking period.

The exact EC2 management action responsible for the service-level activity was not identified.

## 8. Practical 6 – ECR Action-Level Investigation

Amazon Elastic Container Registry was opened under Last Accessed.

### Observed actions

| Action | Last accessed | Region |
|---|---|---|
| GetDownloadUrlForLayer | 68 days ago | ap-south-1 |
| BatchGetImage | 68 days ago | ap-south-1 |
| GetAuthorizationToken | 68 days ago | ap-south-1 |
| BatchCheckLayerAvailability | Not accessed | - |
| DescribeImageScanFindings | Not accessed | - |
| DescribeImages | Not accessed | - |
| DescribeRepositories | Not accessed | - |
| GetLifecyclePolicy | Not accessed | - |
| GetLifecyclePolicyPreview | Not accessed | - |
| GetRepositoryPolicy | Not accessed | - |

### Action interpretation

- GetAuthorizationToken: Retrieves an authorization token for ECR authentication.
- BatchGetImage: Retrieves image manifest information.
- GetDownloadUrlForLayer: Retrieves a URL used to download an image layer.

### SOC finding

The three actions indicate ECR authentication and image retrieval-related activity.

The access region was Mumbai (ap-south-1).

However, the exact repository, image and workload responsible were not identified.

## 9. Practical 7 – Systems Manager Action-Level Investigation

AWS Systems Manager was opened under Last Accessed.

### Observed actions

| Action | Last accessed | Region |
|---|---|---|
| UpdateInstanceInformation | 67 days ago | ap-south-1 |
| ListInstanceAssociations | 67 days ago | ap-south-1 |
| DescribeAssociation | Not accessed | - |
| DescribeDocument | Not accessed | - |
| GetDeployablePatchSnapshotForInstance | Not accessed | - |
| GetDocument | Not accessed | - |
| GetParameter | Not accessed | - |
| GetParameters | Not accessed | - |
| ListAssociations | Not accessed | - |
| PutComplianceItems | Not accessed | - |

### Action interpretation

- UpdateInstanceInformation: Updates managed-instance information in Systems Manager.
- ListInstanceAssociations: Retrieves associations linked to a managed instance.

### SOC finding

Systems Manager activity was recorded 67 days ago in the Mumbai region.

This is consistent with activity involving an AWS Systems Manager managed instance.

However, the exact instance and workload were not identified.

## 10. Practical 8 – CloudTrail Event Correlation

CloudTrail Event History was used to search for the following event names:

1. UpdateInstanceInformation
2. GetAuthorizationToken
3. BatchGetImage
4. GetDownloadUrlForLayer

The selected date range was October 25–27, 2026.

### Observations

No matching events were returned for these searches.

### Investigation limitation

IAM Last Accessed reported service and action activity, but corresponding events were not found in the selected Event History searches.

Possible reasons require further investigation, including the event category and whether the relevant events were recorded by an appropriately configured CloudTrail trail.

The absence of results in these searches does not prove that the actions never occurred.

The exact identity, resource and workload responsible for the historical service activity remain unconfirmed.

## 11. Final SOC Investigation Findings

### Confirmed observations

- AWS CloudTrail Event History contained ConsoleLogin and IAM configuration events.
- A failed root login was followed by a successful login.
- The user confirmed both login attempts were their own activity.
- An EC2-trusted IAM role was created on October 25, 2026.
- Three AWS-managed policies were attached.
- An instance profile was created and the role was added to it.
- IAM Last Accessed reported ECR, EC2 and Systems Manager activity.
- ECR image retrieval-related actions were recorded in Mumbai.
- Systems Manager actions were recorded in Mumbai.

### Unconfirmed details

- Exact identity or workload that used the IAM role.
- Exact ECR repository and image involved.
- Exact EC2 resource involved.
- Whether the historical activity belonged to the earlier project.
- Why corresponding events were not returned by the selected CloudTrail Event History searches.

### Final classification

**IAM Role Activity Observed – Further Attribution Required.**

The available evidence does not establish unauthorized activity.

The role should not be labelled malicious or completely unused based on the observations collected.

## 12. Security Lessons Learned

1. CloudTrail is useful for investigating AWS account and resource activity.
2. IAM permissions should follow the principle of least privilege.
3. IAM Last Accessed helps identify service and action usage.
4. Service-level access and action-level access provide different levels of information.
5. A role's existence does not prove that its resources are currently active.
6. Missing CloudTrail search results do not automatically mean an action never occurred.
7. SOC analysts should distinguish confirmed evidence from assumptions.
8. Sensitive AWS account identifiers and authentication information must not be exposed in public reports.

## 13. Conclusion

This practical provided hands-on experience investigating AWS CloudTrail events and IAM role activity.

The investigation covered root authentication, IAM role creation, attached policies, EC2, ECR and Systems Manager access history.

It also demonstrated the importance of correlating multiple sources of evidence before making a security decision.

**Final takeaway:** A good SOC analyst does not declare an activity malicious simply because it looks unusual. Every conclusion must be supported by evidence.
