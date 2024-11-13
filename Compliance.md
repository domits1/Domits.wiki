Regulatory Compliance
* [Milestone Regulatory Compliance](https://github.com/domits1/Domits/milestone/49)
* [Main issue Regulatory Compliance (KYC Screening)](https://github.com/domits1/Domits/issues/761)
* [Presentation Regulatory Compliance](https://docs.google.com/presentation/d/1Hdz2NfSG54aEEqh9-kG0SPFINGpmcAAuvlndVzZBCBQ/)


## Security Hub Compliance

Using AWS Security Hub for compliance is centered around continuous monitoring, assessment, and reporting of AWS resources against predefined compliance standards. Here’s an in-depth look at how AWS Security Hub helps organizations manage compliance effectively and how you can utilize it to ensure our AWS environment meets regulatory and security best practice requirements.

#### 1. Enabled Compliance Standards for Continuous Monitoring
Prebuilt Compliance Frameworks: AWS Security Hub offers a variety of prebuilt compliance frameworks such as CIS AWS Foundations Benchmark, PCI DSS, AWS Foundational Security Best Practices, and more. These standards have controls that assess AWS resources, configurations, and policies to ensure they align with specific compliance requirements.

Automatic Scanning and Control Checks: After enabling a compliance standard in Security Hub, it continuously scans your AWS environment for any deviations from the required controls. Each control is mapped to specific AWS resources and evaluates if the configuration adheres to the standard. This scanning is automatic and frequent, ensuring compliance status is always current.

#### 2. Reviewing Compliance Findings
Consolidated Compliance Dashboard: Security Hub’s compliance dashboard gives an aggregated view of findings for each compliance standard enabled. It shows which controls are passing, which are failing, and where potential compliance risks exist. This centralized view enables compliance teams to quickly assess overall compliance posture and pinpoint areas of concern.

Drill-Down on Specific Findings: For each failing control, Security Hub provides detailed findings that describe the specific compliance issue, the affected resources, and recommendations for remediation. This level of detail is crucial for understanding exactly what needs to be fixed and why, which is particularly important when auditing resources or preparing for compliance audits.

#### 3. Customizing and Prioritizing Compliance Controls
Selective Enabling of Controls: Not all controls may be relevant to every organization, depending on industry, risk tolerance, and regulatory requirements. Security Hub allows us to enable or disable specific controls within a standard to customize the compliance assessment based on what is most relevant for us.

Severity-Based Prioritization: Compliance findings are categorized by severity level, which helps compliance teams prioritize high-risk findings over less critical issues. For example, a critical finding, such as unrestricted access to sensitive resources, can be addressed immediately, while low-risk findings might be managed as part of routine maintenance.

#### 4. Automated Remediation and Workflow Integration
Automated Remediation with AWS Lambda: To support compliance efforts, AWS Security Hub integrates with AWS Lambda to automate responses for certain compliance issues. For example, if a finding reveals non-compliant public access on an S3 bucket, a Lambda function can be triggered to remove that access, thereby remediating the compliance issue automatically.

Integration with AWS Systems Manager and Step Functions: Security Hub findings can be routed to AWS Systems Manager for tracking and resolution or orchestrated through AWS Step Functions to create workflows for more complex compliance management tasks. This allows for structured and repeatable remediation processes.

Ticketing Integration for Compliance Workflow: Security Hub can integrate with ticketing and workflow tools like Jira and ServiceNow, which helps compliance teams track findings as part of their regular workflow. Each finding can generate a ticket, making it easier for teams to assign, track, and verify remediation work in a way that aligns with audit and compliance processes.

#### 5. Compliance Reporting and Audit Preparation
Automated Compliance Reports: Security Hub generates reports on the status of compliance with various standards, which can be used to demonstrate compliance to internal and external auditors. These reports are downloadable and include detailed findings, summaries of compliant vs. non-compliant resources, and status updates for each control.

Evidence Collection and Retention: Each finding in Security Hub provides detailed records that can be used as evidence of compliance or non-compliance during an audit. This documentation is essential for organizations that need to prove compliance or demonstrate that issues were identified and remediated.

In Summary:
Using AWS Security Hub for compliance offers a comprehensive, automated approach to continuously monitor and assess your AWS environment against industry standards. By adding automated remediation, integration with workflow tools, and centralized reporting, compliance teams can streamline compliance efforts, quickly address non-compliant configurations, and maintain a strong compliance posture across complex cloud environments.