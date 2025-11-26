# SageMaker Unified Studio Authentication Setup

This document describes the authentication mechanisms for Amazon SageMaker Unified Studio (SMUS) and the required setup for AWS Identity Center (IAM Identity Center) integration.

## Overview

SageMaker Unified Studio supports two authentication methods:

1. **SSO/Identity Center (IdC-based domains)** - OAuth 2.0 flow via AWS Identity Center
2. **IAM Credential Profiles (IAM-based domains)** - AWS credential profile-based authentication

The AWS Toolkit extension automatically detects which authentication method is appropriate based on the domain configuration.

## Authentication Methods Comparison

| Feature | SSO (Identity Center) | IAM Profiles |
|---------|----------------------|--------------|
| Best for | IdC-based domains | IAM-based domains |
| Credentials | Corporate SSO credentials | IAM access keys or assumed roles |
| Token refresh | Automatic via OAuth | Manual or credential_process |
| Multi-user support | Yes | Limited |
| MFA support | Via Identity Provider | Via session tokens |

---

## Part 1: AWS Identity Center Setup (Management Console)

### Prerequisites

1. An AWS account with administrative access
2. AWS Organizations enabled (recommended for organization-level Identity Center)
3. A SageMaker Unified Studio domain

### Step 1: Enable AWS IAM Identity Center

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/)
2. Navigate to **IAM Identity Center** (formerly AWS SSO)
3. If not already enabled, click **Enable IAM Identity Center**
4. Choose your identity source:
   - **Identity Center directory** - AWS-managed directory
   - **Active Directory** - Connect to existing AD
   - **External identity provider** - SAML 2.0 IdP (Okta, Azure AD, etc.)

> **Recommendation**: Use an organization-level AWS IAM Identity Center instance for centralized identity management across your AWS organization.

### Step 2: Configure Users and Groups

#### Option A: Identity Center Directory (AWS-Managed)

1. In IAM Identity Center, navigate to **Users**
2. Click **Add user**
3. Enter user details:
   - Username (email format recommended)
   - Email address
   - First name, Last name
4. Click **Next** and optionally add to groups
5. Users receive an email with setup instructions

#### Option B: External Identity Provider (e.g., Okta)

1. In IAM Identity Center, go to **Settings** > **Identity source**
2. Click **Change identity source** > **External identity provider**
3. Download the IAM Identity Center SAML metadata file
4. In your IdP (e.g., Okta):
   - Create a new SAML 2.0 application
   - Upload or configure the IAM Identity Center metadata
   - Configure attribute mappings:
     - `email` → user email
     - `firstName` → first name
     - `lastName` → last name
5. Configure SCIM provisioning for automatic user/group sync:
   - In IAM Identity Center, enable automatic provisioning
   - Copy the SCIM endpoint URL and access token
   - Configure SCIM in your IdP

### Step 3: Configure SageMaker Unified Studio Domain

1. Navigate to [Amazon SageMaker Management Console](https://console.aws.amazon.com/sagemaker)
2. Select **Unified Studio** from the left navigation
3. Choose your domain or create a new one

#### For Existing Domain:

1. Go to the domain's details page
2. Navigate to **User management** tab
3. Click **Configure SSO user access**

#### Choose Authentication Method:

**IAM Identity Center:**
1. Select **IAM Identity Center** as the authentication method
2. Verify your domain is connected to IAM Identity Center
3. Choose user assignment method:
   - **Require assignments** - Only assigned users/groups can access
   - **Do not require assignments** - All authorized IdC users can access
4. Assign users or groups to the domain

**SAML (External IdP):**
1. Select **SAML** as the authentication method
2. Enter the Identity Provider SSO URL
3. Upload or configure the IdP metadata

### Step 4: Assign Users to the Domain

1. In the domain's **User management** tab
2. Click **Assign users and groups**
3. Select users or groups from IAM Identity Center
4. Choose their role/permissions in the domain
5. Click **Assign**

> **Important**: IAM roles cannot log in to Amazon SageMaker Unified Studio directly. Ensure you have SSO users or IAM users assigned as owners.

---

## Part 2: Local AWS Configuration Setup

### SSO Configuration for AWS CLI and Toolkit

The AWS Toolkit uses the same configuration files as the AWS CLI. Configure SSO profiles in `~/.aws/config`.

### Option A: Interactive Configuration (Recommended)

Run the AWS CLI SSO configuration wizard:

```bash
aws configure sso
```

Follow the prompts:
1. **SSO session name**: A name for this SSO session (e.g., `my-sso`)
2. **SSO start URL**: Your IAM Identity Center start URL
   - Find this in IAM Identity Center > Settings > Identity source
   - Format: `https://your-instance.awsapps.com/start` or `https://your-subdomain.awsapps.com/start`
3. **SSO region**: The region where IAM Identity Center is configured (e.g., `us-east-1`)
4. **SSO registration scopes**: Press Enter for default, or specify `sso:account:access`
5. A browser window opens for authentication
6. Select the AWS account and role to use
7. Choose a profile name and default region

### Option B: Manual Configuration

#### Modern SSO Session Format (Recommended)

Edit `~/.aws/config`:

```ini
# SSO Session configuration (shared across profiles)
[sso-session my-sso]
sso_start_url = https://my-org.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access

# Profile using the SSO session
[profile my-sagemaker-profile]
sso_session = my-sso
sso_account_id = 123456789012
sso_role_name = PowerUserAccess
region = us-west-2
output = json
```

#### Legacy SSO Format (Still Supported)

```ini
[profile my-sagemaker-profile]
sso_start_url = https://my-org.awsapps.com/start
sso_region = us-east-1
sso_account_id = 123456789012
sso_role_name = PowerUserAccess
region = us-west-2
output = json
```

### Configuration Parameters Explained

| Parameter | Description | Example |
|-----------|-------------|---------|
| `sso_start_url` | IAM Identity Center portal URL | `https://my-org.awsapps.com/start` |
| `sso_region` | Region where Identity Center is hosted | `us-east-1` |
| `sso_account_id` | AWS account ID to access | `123456789012` |
| `sso_role_name` | IAM role to assume via SSO | `PowerUserAccess` |
| `region` | Default AWS region for commands | `us-west-2` |
| `sso_registration_scopes` | OAuth scopes for SSO session | `sso:account:access` |

### Logging In via SSO

After configuration, authenticate:

```bash
# Login with a specific profile
aws sso login --profile my-sagemaker-profile

# Or login with an SSO session (logs in for all profiles using that session)
aws sso login --sso-session my-sso
```

A browser window opens for authentication. After successful login, credentials are cached locally.

### Verifying Configuration

```bash
# Test your credentials
aws sts get-caller-identity --profile my-sagemaker-profile

# Expected output:
# {
#     "UserId": "AROAXXXXXXXXXXXXXXXXX:username@example.com",
#     "Account": "123456789012",
#     "Arn": "arn:aws:sts::123456789012:assumed-role/PowerUserAccess/username@example.com"
# }
```

---

## Part 3: IAM Credential Profile Setup (For IAM-Based Domains)

If your SageMaker Unified Studio domain uses IAM-based authentication instead of Identity Center, configure IAM credentials.

### Basic IAM Profile

Edit `~/.aws/credentials`:

```ini
[my-iam-profile]
aws_access_key_id = AKIAIOSFODNN7EXAMPLE
aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

Edit `~/.aws/config`:

```ini
[profile my-iam-profile]
region = us-west-2
output = json
```

### Assumed Role Profile

For assuming a role with MFA:

```ini
[profile my-assumed-role]
role_arn = arn:aws:iam::123456789012:role/MySageMakerRole
source_profile = my-iam-profile
mfa_serial = arn:aws:iam::123456789012:mfa/my-mfa-device
region = us-west-2
```

### Temporary Session Credentials

For temporary credentials (e.g., from `aws sts get-session-token`):

```ini
[my-temp-profile]
aws_access_key_id = ASIAIOSFODNN7EXAMPLE
aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
aws_session_token = FwoGZXIvYXdzEBY...
```

---

## Part 4: Using Authentication in VS Code AWS Toolkit

### Connecting to SageMaker Unified Studio

1. Open VS Code with AWS Toolkit installed
2. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
3. Type "SageMaker" and select **AWS: Sign in to SageMaker Unified Studio**
4. Choose your authentication method:
   - **IAM Identity Center** - For IdC-based domains
   - **IAM Credential** - For IAM-based domains

### For Identity Center Authentication:

1. Enter your SageMaker Unified Studio domain URL
   - Format: `https://dzd_xxxxxxxxx.sagemaker.<region>.on.aws`
2. A browser window opens for SSO authentication
3. Complete the authentication in your browser
4. Return to VS Code - you should be connected

### For IAM Profile Authentication:

1. Select an existing profile from `~/.aws/credentials`
2. Choose the AWS region
3. The extension discovers your IAM-based domain automatically
4. Select a project to work with

---

## Authentication Flow Details

### SSO Authentication Flow (Technical Details)

1. **Domain URL Input**: User provides the SMUS domain URL
2. **SSO Discovery**: Extension calls `POST /sso/login` on the domain URL
3. **Redirect URL Parsing**: Extract SSO instance info from redirect URL:
   - SSO Instance ID (e.g., `ssoins-xxxxxxxxxxxxxxxx`)
   - Client ID (application ARN)
4. **OAuth Registration**: Register OAuth client with scope `datazone:domain:access`
5. **Browser Authentication**: User authenticates via browser
6. **Token Exchange**: Exchange authorization code for access token
7. **DER Credentials**: Exchange SSO token for Domain Execution Role (DER) credentials via `POST /sso/redeem-token`

### Credential Hierarchy

```
SSO Access Token
    └── Domain Execution Role (DER) Credentials [10 min expiry]
            └── Project Role Credentials [10 min expiry]
                    └── Connection Credentials [10 min expiry]
```

### IAM Authentication Flow

1. **Profile Selection**: User selects AWS credential profile
2. **Credential Validation**: Extension validates credentials via STS GetCallerIdentity
3. **Domain Discovery**: Extension calls DataZone ListDomains API to find IAM-based domains
4. **Connection Storage**: Profile association stored in extension state

---

## Troubleshooting

### Common Issues

#### "Invalid domain URL format"
- Ensure URL starts with `https://`
- URL must contain `sagemaker` and `on.aws`
- Domain ID should start with `dzd_` or `dzd-`

#### "SSO session expired"
- Run `aws sso login --profile <profile-name>` to refresh
- For Toolkit: Sign out and sign in again

#### "Profile not found"
- Verify profile exists in `~/.aws/credentials` or `~/.aws/config`
- Profile names are case-sensitive

#### "IAM domain not found"
- Ensure the IAM profile has permissions to list DataZone domains
- Verify the region is correct for your domain

#### "Access denied"
- Verify user/group is assigned to the domain in IAM Identity Center
- Check IAM permissions for DataZone and SageMaker access

### Required IAM Permissions

For IAM-based authentication, the profile needs these minimum permissions:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "datazone:ListDomains",
                "datazone:GetDomain",
                "datazone:ListProjects",
                "datazone:GetProject",
                "datazone:GetEnvironment",
                "datazone:GetEnvironmentCredentials"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "sagemaker:*"
            ],
            "Resource": "*"
        }
    ]
}
```

---

## Additional Resources

- [AWS IAM Identity Center User Guide](https://docs.aws.amazon.com/singlesignon/latest/userguide/)
- [SageMaker Unified Studio Admin Guide](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/adminguide/)
- [SageMaker Unified Studio User Guide](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/)
- [AWS CLI SSO Configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
- [Federate access with IAM Identity Center and Okta](https://aws.amazon.com/blogs/big-data/federate-access-to-sagemaker-unified-studio-with-aws-iam-identity-center-and-okta/)
