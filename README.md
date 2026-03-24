# AWS IAM Policies Lab

This repository contains beginner-level AWS IAM JSON policies created while learning AWS Identity and Access Management (IAM).

The goal of this project is to demonstrate how IAM policies control access to AWS resources using the principle of least privilege.

These policies were tested in a personal AWS lab environment.

---

# IAM Policies

# 1. S3 Read Only
Allows users to view objects in S3 buckets without modifying them.

# 2. Deny S3 Delete
Prevents users from deleting objects from S3 buckets.

# 3. EC2 Describe Only
Allows viewing EC2 resources without making changes.

# 4. EC2 Start/Stop Policy
Allows users to start and stop EC2 instances without full administrative permissions.

# 5. Full Admin Access
Allows full access to the admin.

# 6. Switch From User To IAM Role
Allows IAM users to assume specific roles using sts:AssumeRole.

# 7. User Role Trust Policy
Allows a specific IAM user to assume a role. Must attach trust relationship policy on the role, without
this user cannot switch to the role. 

# 8. VPC Read Only

Allows viewing:

- VPCs
- Subnets
- Route tables
- Security groups

# 9. Cloudwatch Read Only

Allows viewing CloudWatch metrics, logs, and alarms.

# 10. Allow Access to Specific S3 Bucket
Restricts S3 access to a single bucket.

# 11. EC2 Trust Policy
Allows EC2 instances to assume an IAM role.

# 12. Cross Account Policy
Allows only intended role/user from other account to assume the role. 

*** for security purpose please don't allow administrator access so that external user don't have full 
control over your aws account and only intended and trusted role or the user can gain access.
Also user must be authorized to perform sts:AssumeRole in the source account. Both must exist

# 13. IAM User Self Management
Allows IAM users to:

- Change their password
- View their account details


# INTERMEDIATE POLICIES

This repository demonstrates the following IAM concepts:

-Least Privilege Access
-Multi-Factor Authentication (MFA) Enforcement
-Tag-Based Access Control (ABAC basics)
-Region-Based Restrictions
-IP-Based Access Control
-Permission Boundaries
-IAM PassRole Restrictions
-Resource-Level Permissions (S3, EC2)
-Protection of Security Services (CloudTrail & Config)

# 1.MFA for Sensitive Actions
Denies critical AWS actions unless multi-factor authentication (MFA) is enabled.

# 2.Self-Manage Credentials
Allows users to securely manage their own passwords, access keys, and MFA devices.

# 3.S3 Prefix-Based Access Control
Restricts users to access only their designated folder within a shared S3 bucket.

# 4.EC2 Region Restriction
Limits EC2 operations to a specific AWS region to enforce geographical control.

# 5.Protect CloudTrail and Config
Prevents disabling or modifying AWS logging and auditing services.

# 6.Billing Read-Only Access
Grants read-only access to billing, cost, and usage information.

# 7.IAM PassRole Restriction
Restricts which IAM roles can be passed to AWS services like EC2 or Lambda.

# 8.EC2 Tag-Based Access Control
Allows actions only on EC2 resources with specific tags (e.g., environment-based access).

# 9.Permission Boundary Policy
Limits the maximum permissions that can be assigned to IAM users or roles.

# 10.IP-Based Access Restriction
Denies access to AWS resources unless requests originate from approved IP ranges.



# Security Principles Demonstrated
This repository follows AWS security best practices.

Principle of Least Privilege
-Users receive only the permissions required for their tasks.

Explicit Deny
-Certain actions are explicitly denied to prevent accidental misuse.

Resource-Level Permissions
Access can be limited to specific:
-S3 buckets
-EC2 instances
-folders
-IAM roles

Role-Based Access
-Instead of giving users permanent permissions, users assume roles when needed.


# Tools Used:

-AWS Management Console
-AWS IAM
-VS Code
-Git
-GitHub

# Disclaimer

These IAM policies are for educational and portrolio purposes only. They should be carefully reviewed and tested before being used in any production environment.


