# Exercises: Security (IAM and KMS)

## Exercise 1: Create IAM Role
**Difficulty:** Easy
**Task:** Create basic IAM role with trust policy.
**Steps:**
- Create role: myapp-role
- Add trust policy for EC2 service
- Verify AssumeRolePolicyDocument
- **Success Criteria:** Role visible in AWS Console, trust policy correct

## Exercise 2: Attach IAM Policy
**Difficulty:** Easy
**Task:** Create and attach policy to role.
**Steps:**
- Create inline policy allowing S3 read access
- Attach to role from Exercise 1
- Specify resource: specific bucket only
- Verify permissions in AWS Console
- **Success Criteria:** Policy attached, allows ListBucket action

## Exercise 3: Create Instance Profile
**Difficulty:** Easy
**Task:** Link IAM role to EC2 instances.
**Steps:**
- Create aws_iam_instance_profile
- Attach role from Exercise 1
- Use in EC2 resource: iam_instance_profile
- Test EC2 can access S3 bucket
- **Success Criteria:** EC2 assumes role, S3 access works

## Exercise 4: Use Policy Document
**Difficulty:** Easy
**Task:** Use data source for policy definition.
**Steps:**
- Use aws_iam_policy_document data source
- Define allow statement for S3:GetObject
- Specify resource ARNs
- Convert to JSON with jsonencode()
- Attach to role
- **Success Criteria:** Policy is identical to inline policy

## Exercise 5: Least Privilege Policy
**Difficulty:** Medium
**Task:** Create restricted policy with conditions.
**Steps:**
- Create policy allowing S3 access only to specific bucket
- Add condition: IP address restriction
- Add condition: Time-based access
- Add condition: MFA required
- **Success Criteria:** All conditions apply, policy most restrictive

## Exercise 6: Create KMS Key
**Difficulty:** Medium
**Task:** Create customer-managed KMS key.
**Steps:**
- Create aws_kms_key with rotation enabled
- Set deletion window to 10 days
- Add aws_kms_alias (easy-to-remember name)
- Output key ID and ARN
- **Success Criteria:** Key active, rotation scheduled

## Exercise 7: Grant KMS Access
**Difficulty:** Medium
**Task:** Allow specific role to use KMS key.
**Steps:**
- Create KMS key policy allowing role access
- Specify actions: Decrypt, GenerateDataKey
- Add condition: ViaService = S3
- Attach to key from Exercise 6
- Test role can encrypt/decrypt
- **Success Criteria:** Role can use KMS with conditions

## Exercise 8: Cross-Account IAM Role
**Difficulty:** Medium
**Task:** Allow other AWS account to assume role.
**Steps:**
- Create role allowing other account to assume
- Set trust relationship to external account ARN
- Add MFA requirement for assumption
- Create external user/role scenario
- Test assume role process
- **Success Criteria:** Other account can assume role with MFA

## Exercise 9: Create IAM User with MFA
**Difficulty:** Medium
**Task:** Create IAM user with multi-factor authentication.
**Steps:**
- Create aws_iam_user
- Create aws_iam_user_login_profile
- Require password change on first login
- Attach policy allowing specific actions
- Enable virtual MFA device
- **Success Criteria:** User can login with MFA requirement

## Exercise 10: IAM Module for Applications
**Difficulty:** Medium
**Task:** Create reusable module for app IAM setup.
**Steps:**
- Create modules/app_iam with variables
- Module creates: role, instance profile, KMS key
- Support multiple apps (web, api, worker)
- Include CloudTrail for audit logging
- Call module 3 times for 3 app tiers
- **Success Criteria:** All 3 apps have secure IAM + KMS setup
