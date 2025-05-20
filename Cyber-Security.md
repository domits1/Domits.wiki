Cyber Security
* [Visual roadmap onboarding Cyber Security](https://roadmap.sh/cyber-security)
* [Milestone Cyber Security](https://github.com/domits1/Domits/milestone/43)
* [Presentation Cyber Security](https://docs.google.com/presentation/d/1L4n7fHJpXdMcJsxf9FtLNAone812w9VqZs2kmdwLHvI/)

**Foundational Security Pillars**
* [Identity and access management (foundational security)](https://github.com/domits1/Domits/wiki/Identity-and-Access-Management-%E2%80%90-IAM)
* [Detection and response (foundational security)](https://github.com/domits1/Domits/wiki/Detection-and-response)
* [Network and application protection (foundational security)](https://github.com/domits1/Domits/wiki/Network-and-application-protection)
* [Data protection (foundational security)](https://github.com/domits1/Domits/wiki/Data-protection)
* [Compliance (foundational security)](https://github.com/domits1/Domits/wiki/Compliance)
* [AI safety (foundational security)](https://github.com/domits1/Domits/wiki/AI-safety)

**Red Team:**
* [Offensive Security](https://github.com/domits1/Domits/issues/720)
* [Exploiting Vulnerabilities](https://github.com/domits1/Domits/issues/721)
* [Penetration Tests](https://github.com/domits1/Domits/issues/722)
* [Black Box Testing](https://github.com/domits1/Domits/issues/723)
* [Social Engineering](https://github.com/domits1/Domits/issues/724)
* [Web App Scanning](https://github.com/domits1/Domits/issues/725)

**Blue Team:**
* [Defensive Security](https://github.com/domits1/Domits/issues/726)
* [Infrastructure Protection](https://github.com/domits1/Domits/issues/727)
* [Damage Control](https://github.com/domits1/Domits/issues/728)
* [Incident Response (IR)](https://github.com/domits1/Domits/issues/729)
* [Operational Security](https://github.com/domits1/Domits/issues/730)
* [Threat Hunters](https://github.com/domits1/Domits/issues/731)
* [Digital Forensics](https://github.com/domits1/Domits/issues/732)

**Purple Team:**
* Collaborative Security
* Data Collection & Implementation
* Improvement Facilitation
* Data Analytics
* Gap Analysis
* Red vs Blue Skill Testing
* System Improvements

[**Open Web Application Security Project (OWASP)**](https://github.com/domits1/Domits/wiki/OWASP-testing)
*  A01:2021Broken Access Control
*  A02:2021 Cryptographic Failures
*  A03:2021 Injection
*  A04:2021 Insecure Design
*  A05:2021 Security Misconfiguration
*  A06:2021 Vulnerable and Outdated Components
*  A07:2021 Identification and Authentication Failures
*  A08:2021 Software and Data Integrity Failures
*  A09:2021 Security Logging and Monitoring Failures
*  A10:2021 Server-Side Request Forgery

**OWASP API Top 10**
*  API1:2023 Broken Object Level Authorization
*  API2:2023 Broken Authentication
*  API3:2023 Broken Object Property Level Authorization
*  API4:2023 Unrestricted Resource Consumption
*  API5:2023 Broken Function Level Authorization
*  API6:2023 Unrestricted Access to Sensitive Business Flows
*  API7:2023 Server Side Request Forgery
*  API8:2023 Security Misconfiguration
*  API9:2023 Improper Inventory Management
*  API10:2023 Unsafe Consumption of APIs

**OWASP Mobile Top 10**
*  M1:2024 Improper Credential Usage
*  M2:2024 Inadequate Supply Chain Security
*  M3:2024 Insecure Authentication/Authorization
*  M4:2024 Insufficient Input/Output Validation
*  M5:2024 Insecure Communication
*  M6:2024 Inadequate Privacy Controls
*  M7:2024 Insufficient Binary Protections
*  M8:2024 Security Misconfiguration
*  M9:2024 Insecure Data Storage
*  M10:2024 Insufficient Cryptography



### 1. Data Exposure and Leakage
- Risk: Storing sensitive user information (personal details, payment information, accommodation listings, etc.) in databases like DynamoDB, S3, or RDS can lead to significant data breaches if not properly secured. Unintended data exposure can happen through misconfigured access permissions on S3 buckets, DynamoDB tables, and improper use of IAM policies.
 - Mitigation:
     - Encrypt data at rest and in transit: Use AWS Key Management Service (KMS) to encrypt data stored in S3, RDS, and DynamoDB. Use HTTPS for all data transmitted between clients and servers.
     - Use IAM policies and roles: Grant least-privilege access by restricting access to specific resources only to users and roles that need it.
     - S3 Bucket Policies: Ensure S3 buckets with user or accommodation data are not publicly accessible. Use bucket policies and block public access settings to prevent accidental exposure.
     - Enable AWS Config: Use AWS Config rules to monitor and remediate insecure configurations, such as public S3 buckets or weak IAM policies.

### 2. Authentication and Authorization Flaws
  - Risk: Inadequate user authentication and authorization can allow unauthorized users to access or modify data. For example, allowing a user to modify or delete another user’s accommodation listing.
  - Mitigation:
    - Use Amazon Cognito for user authentication and authorization. Cognito provides secure user management, multifactor authentication (MFA), and integration with external identity providers (e.g., Google, Facebook).
    - Implement fine-grained access controls: Use resource-based policies to control who can access or edit specific accommodations based on user roles (owner, guest, admin).
    - Role-based access control (RBAC): Define roles and permissions in Cognito and use Lambda Authorizers to enforce access rules at the API Gateway level.
    - Use IAM and API Gateway Authorizers: Implement Cognito authorizers or custom Lambda authorizers to enforce access control on API Gateway endpoints.

### 3. Insecure Serverless Function Permissions and Misconfigurations
   - Risk: Lambda functions often have permissions to access DynamoDB, S3, or other AWS services. If Lambda has overly permissive IAM roles, it can lead to privilege escalation or unauthorized data access.
   - Mitigation:
     - Follow the Principle of Least Privilege: Restrict Lambda function roles to only the permissions they need. Avoid assigning broad roles, such as `AdministratorAccess`, to Lambda functions.
     - VPC Access Control: If Lambda functions need to access resources in a VPC (e.g., RDS), configure private subnets and VPC endpoints for secure connections without exposing resources to the internet.
     - Environment Variable Security: Store sensitive information like API keys and database passwords in AWS Secrets Manager or AWS Parameter Store instead of directly in Lambda environment variables.
     - Enable Monitoring and Logging: Use CloudWatch Logs to monitor Lambda activity and enable CloudTrail to log API calls, helping detect any unauthorized access attempts.

### 4. Weak API Security and Insufficient Rate Limiting
   - Risk: APIs exposed via API Gateway without adequate security controls can be vulnerable to abuse, including brute force, credential stuffing, or Denial-of-Service (DoS) attacks.
   - Mitigation:
     - Enable API Gateway authorization: Use Cognito authorizers or IAM-based authorization to secure API endpoints.
     - Implement Rate Limiting: Use throttling and rate limits in API Gateway to protect against excessive requests and abuse.
     - Use AWS Web Application Firewall (WAF): Configure AWS WAF with API Gateway to filter and block malicious requests based on predefined rules or patterns.
     - Implement IP Whitelisting and Geo-blocking: Restrict access based on IP addresses or geographic locations as necessary.

### 5. Access Key Management Risks
   - Risk: Improper management of AWS access keys (e.g., keys hardcoded into application code, shared among team members, or not rotated regularly) can lead to unauthorized access if the keys are compromised. Leaked keys can be exploited by attackers to gain access to critical AWS resources.
   - Mitigation:
     - Avoid Hardcoding Keys: Never hardcode access keys in application code. Use IAM roles instead, particularly for AWS services like Lambda, EC2, 
        or ECS. Assign roles to resources with only the permissions required.
     - Use AWS Secrets Manager or Parameter Store: Store sensitive credentials and rotate them automatically using AWS Secrets Manager.
     - Implement Key Rotation: Use AWS IAM’s key rotation feature to rotate access keys periodically and ensure old keys are deactivated.
     - Monitor Key Usage: Enable CloudTrail to track API calls made using access keys. Set up alerts for unusual activity, such as access from 
        unfamiliar locations.
     - Restrict Access Key Scope: Use least privilege principles when creating IAM policies associated with keys. Limit access to specific services 
        and resources.
     - Disable Unused Keys: Regularly audit access keys and deactivate those not in use.