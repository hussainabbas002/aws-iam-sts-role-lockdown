# AWS IAM & STS: Role Assumption Lockdown

This lab demonstrates how to restrict `sts:AssumeRole` access using an IAM **Trust Policy** with identity (`aws:PrincipalArn`), confused-deputy protection (`sts:ExternalId`), and multi-factor authentication (`aws:MultiFactorAuthPresent`) conditions.

## Architecture Diagram
![Architecture Diagram](images/architecture-diagram.png)

## Workflow
1. Created IAM user group and user (`hussain-sec-user`) and attached an MFA device.
2. Granted `sts:AssumeRole` permission on the target role (`hussain-Prod-LockedRole`).
3. Configured the role trust policy to enforce `aws:PrincipalArn`, `sts:ExternalId`, and `aws:MultiFactorAuthPresent: "true"`.
4. Tested `sts:AssumeRole` via AWS CLI / CloudShell for both allowed and denied cases.

## Testing (`sts:AssumeRole`)

### Successful Assumption
```bash
aws sts assume-role \
  --role-arn arn:aws:iam::<ACCOUNT_ID>:role/hussain-Prod-LockedRole \
  --role-session-name hussain-success-test \
  --external-id <EXTERNAL_ID>
