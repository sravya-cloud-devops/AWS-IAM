# AWS IAM – Hands-On Project

This repository demonstrates my hands-on understanding of **AWS Identity and Access Management (IAM)** through real configuration work in the AWS Console, supported by custom policies and screenshots.

---

## Objectives
- Understand how AWS manages authentication and authorization
- Practice secure access control using IAM users, groups, roles, and policies
- Apply the principle of least privilege

---

## AWS Services Used
- AWS Identity and Access Management (IAM)

---

## Tasks Performed
- Created IAM users with individual credentials
- Created IAM groups and assigned permissions using policies
- Attached AWS managed policies and custom policies
- Created IAM roles for AWS services
- Tested least-privilege access
- Reviewed permissions using policy summaries

---

## Hands-On Evidence (Screenshots)

### IAM Users Created
![IAM Users](screenshots/iam-users.png)

### IAM Groups and Permissions
![IAM Groups](screenshots/iam-groups.png)

### Policy Attachment Verification
![IAM Policy](screenshots/iam-policy-attached.png)

### IAM Role for AWS Service
![IAM Role](screenshots/iam-role.png)

---

## Custom IAM Policy
A custom read-only EC2 policy written in JSON is included:

📄 `policies/custom-ec2-readonly-policy.json`

This policy allows viewing EC2 resources without modification access.

---

## Key IAM Concepts Practiced
- Authentication vs Authorization
- Identity-based policies
- Resource access evaluation logic
- Explicit allow vs explicit deny
- Least privilege principle

---

## What I Learned
- How IAM controls access across AWS services
- Difference between users, groups, and roles
- How policies are evaluated by AWS
- How to securely grant permissions without using root user

