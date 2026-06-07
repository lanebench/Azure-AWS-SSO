# Azure-AWS-SSO

# Entra ID → AWS SSO Federation (Single Account)

Federate Microsoft Entra ID as a SAML 2.0 identity provider for AWS, allowing users synced from on-premises Active Directory to log into the AWS Management Console using their Microsoft credentials — no IAM users or AWS passwords required.

-----

## Business Problem

Organizations running Microsoft for identity (Entra ID / Active Directory) and AWS for infrastructure face a common operational challenge: managing two separate identity systems. AWS IAM users require separate credentials, separate lifecycle management, and separate MFA enrollment — all duplicating what already exists in the corporate directory.

This project eliminates that duplication by making Entra ID the single source of truth for AWS access. When an employee is offboarded in Active Directory, their AWS access is revoked automatically. When MFA is enforced in Entra, it applies to AWS too.

-----

## Architecture

```
On-Premises Active Directory (lane.homelab)
        │
        │  Entra Cloud Sync (outbound HTTPS)
        ▼
   Microsoft Entra ID
        │
        │  SAML 2.0 Assertion
        │  (signed token containing Role + Session Name claims)
        ▼
   AWS IAM (SAML Identity Provider: EntraID)
        │
        │  sts:AssumeRoleWithSAML
        ▼
   IAM Role assumed based on Entra App Role assignment
   (AWS-ReadOnly / AWS-DevOps / AWS-Admin)
```

**Key design decisions:**

- Users originate in on-prem AD and are synced to Entra ID via **Entra Cloud Sync** (outbound HTTPS — no VPN or inbound firewall rules required)
- **No IAM users are created** — all access is via federated role assumption
- IAM Roles are scoped to least privilege per persona
- In production, **Conditional Access policies** (Entra ID P1) would enforce MFA and device compliance before the SAML token is issued

-----

## Role Mapping

|Entra App Role|IAM Role      |AWS Managed Policy   |Persona                 |
|--------------|--------------|---------------------|------------------------|
|AWS-ReadOnly  |`AWS-ReadOnly`|`ReadOnlyAccess`     |Auditors, viewers       |
|AWS-DevOps    |`AWS-DevOps`  |`PowerUserAccess`    |Engineers, builders     |
|AWS-Admin     |`AWS-Admin`   |`AdministratorAccess`|Break-glass admin access|

-----

## Prerequisites

- Microsoft Entra ID tenant (free tier sufficient for this lab)
- On-premises Active Directory synced to Entra ID via Entra Cloud Sync
- AWS account
- Test users synced from on-prem AD to Entra ID

-----

## Configuration Steps

### 1. Add the AWS Enterprise Application in Entra ID

1. Entra admin center → **Applications → Enterprise Applications → New application**
1. Search for **Amazon Web Services** and select **AWS Single Account Access**
1. Click **Create**

-----

### 2. Configure SAML Settings

Inside the app → **Single sign-on → SAML**:

|Field                 |Value                               |
|----------------------|------------------------------------|
|Identifier (Entity ID)|`urn:amazon:webservices`            |
|Reply URL (ACS URL)   |`https://signin.aws.amazon.com/saml`|
|Sign on URL           |*(leave blank)*                     |

-----

### 3. Configure Attribute Claims

Navigate to **Attributes & Claims → Edit** and add two custom claims:

**Claim 1 — Session Name:**

|Field           |Value                                                   |
|----------------|--------------------------------------------------------|
|Name            |`https://aws.amazon.com/SAML/Attributes/RoleSessionName`|
|Source          |Attribute                                               |
|Source attribute|`user.userprincipalname`                                |

**Claim 2 — Role:**

|Field           |Value                                        |
|----------------|---------------------------------------------|
|Name            |`https://aws.amazon.com/SAML/Attributes/Role`|
|Source          |Attribute                                    |
|Source attribute|`user.assignedroles`                         |

-----

### 4. Download Federation Metadata XML

**Single sign-on page → Section 3 (SAML Certificates) → Federation Metadata XML → Download**

Save this file — you will upload it to AWS in the next step.

-----

### 5. Create the IAM Identity Provider in AWS

1. AWS Console → **IAM → Identity providers → Add provider**
1. Provider type: **SAML**
1. Provider name: `EntraID`
1. Upload the Federation Metadata XML downloaded from Entra
1. Click **Add provider** and note the Provider ARN

-----

### 6. Create IAM Roles

For each role, follow this pattern:

1. **IAM → Roles → Create role**
1. Trusted entity type: **SAML 2.0 federation**
1. SAML provider: `EntraID`
1. Select: **Allow programmatic and AWS Management Console access**
1. Attach the appropriate managed policy
1. Name the role and create it

|Role Name     |Policy               |
|--------------|---------------------|
|`AWS-ReadOnly`|`ReadOnlyAccess`     |
|`AWS-DevOps`  |`PowerUserAccess`    |
|`AWS-Admin`   |`AdministratorAccess`|

Note the ARN of each role and the identity provider ARN — you will need all four values in the next step.

-----

### 7. Define App Roles in the App Registration

> This step is required — the Enterprise App role selector will be greyed out until App Roles are defined in the underlying App Registration.

1. Entra ID → **App Registrations → All Applications**
1. Open the app registration matching your Enterprise App
1. Click **App roles → Create app role** for each role:

|Field               |Value                                                                                  |
|--------------------|---------------------------------------------------------------------------------------|
|Display name        |`AWS-ReadOnly` (repeat for each)                                                       |
|Allowed member types|Users/Groups                                                                           |
|Value               |`arn:aws:iam::ACCOUNTID:saml-provider/EntraID,arn:aws:iam::ACCOUNTID:role/AWS-ReadOnly`|
|Description         |Role description                                                                       |
|Enable              |✅                                                                                      |


> ⚠️ **Critical:** The Value field must follow the format `ProviderARN,RoleARN` — Provider ARN **first**, Role ARN **second**, comma-separated, no spaces. Reversing the order causes an “invalid SAML response” error at login.

-----

### 8. Assign Users to the Enterprise App

1. Enterprise App → **Users and Groups → Add user/group**
1. Select a test user
1. Select the matching App Role from the dropdown
1. Click **Assign**

Repeat for each user/role combination.

-----

## Testing

1. Open a private/incognito browser window
1. Navigate to `https://myapps.microsoft.com`
1. Sign in as a test user
1. Click the **Amazon Web Services** tile
1. You should land directly in the AWS Console under the assumed IAM Role

**Validate least privilege:**

- ReadOnly user: can view resources, cannot create or modify
- DevOps user: can create infrastructure, cannot manage IAM
- Admin user: full access

**Verify session identity:**

- Top right of the AWS Console shows the assumed role name and the user’s UPN as the session name
- AWS CloudTrail logs will show the UPN as the session identity — fully traceable back to the individual

-----

## Troubleshooting

### “Invalid SAML response” error on AWS login

**Most likely cause:** App Role value has the ARN order reversed.

AWS requires: `ProviderARN,RoleARN`

❌ Wrong: `arn:aws:iam::123:role/AWS-ReadOnly,arn:aws:iam::123:saml-provider/EntraID`  
✅ Correct: `arn:aws:iam::123:saml-provider/EntraID,arn:aws:iam::123:role/AWS-ReadOnly`

Fix the App Role value in **App Registrations → App roles**, then re-test.

-----

### Role dropdown is greyed out / shows “Default Access” when assigning users

**Cause:** App Roles have not been defined in the App Registration.

The Enterprise App and the App Registration are separate objects. App Roles must be created in **App Registrations → App roles** before they appear as selectable options in the Enterprise App user assignment flow.

-----

### User sees the app tile but gets an error before reaching AWS

Check that the user is assigned to the Enterprise App with a valid App Role (not Default Access). Also verify the App Role value matches the exact ARN format above.

-----

## Production Considerations

This lab uses individual user assignments and per-user MFA due to Entra free tier limitations. In a production environment:

- **Group-based assignment** (Entra ID P1): Entra security groups map to IAM Roles. User access is managed by adding/removing group membership — no per-user app assignments required.
- **Conditional Access** (Entra ID P1): Policies enforce MFA, device compliance, and location restrictions before the SAML token is issued. This means AWS inherits the full Entra zero-trust posture automatically.
- **Entra PIM** (Entra ID P2): The Admin role would be eligible-only, requiring just-in-time activation with approval and time limits — no standing admin access.
- **Routable UPN suffix**: On-prem AD users should have a routable UPN suffix (e.g., `@contoso.com`) so CloudTrail session names are meaningful and traceable.

-----

## Cost

|Resource                 |Cost  |
|-------------------------|------|
|Entra ID Enterprise App  |Free  |
|AWS IAM Identity Provider|Free  |
|AWS IAM Roles            |Free  |
|**Total**                |**$0**|

No teardown required — IAM resources carry no ongoing cost.

-----

## Related Projects

- [Azure Hybrid File Sync](https://github.com/lanebench/azure-hybrid-file-sync) — Connecting on-prem file servers to Azure Files via Azure File Sync
- [AWS Cost Alerter](https://github.com/lanebench/aws-cost-alerter) — Serverless cost monitoring with Python Lambda, Terraform, and SNS