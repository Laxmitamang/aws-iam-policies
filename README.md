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
Allows a specific IAM user to assume a role.
