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


