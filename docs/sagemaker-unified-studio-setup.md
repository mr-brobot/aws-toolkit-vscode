# SageMaker Unified Studio (SMUS) Setup Guide

## Overview

This guide provides comprehensive instructions for setting up AWS resources to support SageMaker Unified Studio sign-in with AWS Toolkit for Visual Studio Code using AWS Identity Center (IdC).

## Table of Contents

- [Prerequisites](#prerequisites)
- [Architecture Overview](#architecture-overview)
- [AWS Resource Setup](#aws-resource-setup)
  - [1. AWS Identity Center Configuration](#1-aws-identity-center-configuration)
  - [2. SageMaker Unified Studio Domain Setup](#2-sagemaker-unified-studio-domain-setup)
  - [3. DataZone Configuration](#3-datazone-configuration)
  - [4. IAM Roles and Permissions](#4-iam-roles-and-permissions)
- [Authentication Flow](#authentication-flow)
- [Credential Hierarchy](#credential-hierarchy)
- [VS Code Extension Usage](#vs-code-extension-usage)
- [Troubleshooting](#troubleshooting)
- [Security Considerations](#security-considerations)

---

## Prerequisites

Before setting up SageMaker Unified Studio integration, ensure you have:

- **AWS Account**: An active AWS account with administrative access
- **AWS Identity Center**: Enabled in your AWS Organization
- **VS Code**: Visual Studio Code installed with AWS Toolkit extension
- **Permissions**: Ability to create and configure:
  - IAM roles and policies
  - SageMaker domains and spaces
  - DataZone domains and projects
  - Identity Center applications

---

## Architecture Overview

SageMaker Unified Studio authentication uses a hierarchical credential model:

```
AWS Identity Center (SSO)
    ↓ (OAuth 2.0 / OIDC)
SSO Access Token
    ↓ (via /sso/redeem-token)
Domain Execution Role (DER) Credentials
    ↓ (via DataZone GetEnvironmentCredentials)
Project Role Credentials
    ↓ (for specific connections)
Connection Credentials
```

### Key Components

1. **AWS Identity Center**: Central authentication service providing SSO access tokens
2. **DataZone Domain**: Provides the SMUS domain URL and SSO integration
3. **Domain Execution Role (DER)**: AWS credentials scoped to the SMUS domain
4. **Project Roles**: AWS credentials scoped to individual DataZone projects
5. **Connection Credentials**: AWS credentials scoped to specific data connections

---

## AWS Resource Setup

### 1. AWS Identity Center Configuration

#### 1.1 Enable AWS Identity Center

If not already enabled:

1. Navigate to **AWS Identity Center** console
2. Choose your preferred **Region** (e.g., `us-east-1`)
3. Click **Enable** to activate Identity Center for your organization
4. Note the **Identity Center Instance ARN** (format: `arn:aws:sso:::instance/ssoins-xxxxxxxxxx`)

#### 1.2 Create or Configure Users

1. In Identity Center console, go to **Users**
2. Either:
   - **Add users manually**, or
   - **Connect to external identity provider** (e.g., Active Directory, Okta)
3. Assign users to appropriate groups for access management

#### 1.3 Identity Center Application Configuration

The SMUS domain will automatically create an OAuth application in Identity Center when configured. This application:
- Uses scope: `datazone:domain:access`
- Handles OAuth 2.0 / OIDC authentication flow
- Provides SSO access tokens for credential exchange

**No manual application creation is needed** - DataZone handles this automatically.

---

### 2. SageMaker Unified Studio Domain Setup

#### 2.1 Create SMUS Domain

1. Navigate to **Amazon DataZone** console
2. Click **Create domain**
3. Configure domain settings:
   - **Domain name**: Choose a descriptive name
   - **Authentication method**: Select **AWS IAM Identity Center**
   - **Identity Center instance**: Select your Identity Center instance
   - **Region**: Choose your preferred region (must match IdC region)

4. The domain creation will:
   - Generate a **Domain ID** (format: `dzd_xxxxxxxxxxxx` or `dzd-xxxxxxxxxxxx`)
   - Create a **Domain URL** (format: `https://dzd_<id>.sagemaker.<region>.on.aws`)
   - Register an OAuth application in Identity Center automatically
   - Create a **Domain Execution Role** for API access

5. **Note the Domain URL** - users will need this for VS Code sign-in

#### 2.2 Domain Execution Role (DER)

The Domain Execution Role is automatically created during domain setup. Verify it has:

**Trust Policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "datazone.amazonaws.com"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "<your-account-id>"
        },
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:datazone:<region>:<account-id>:domain/<domain-id>"
        }
      }
    }
  ]
}
```

**Required Permissions** (minimum):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "datazone:GetDomain",
        "datazone:ListProjects",
        "datazone:GetProject",
        "datazone:ListEnvironments",
        "datazone:GetEnvironment",
        "datazone:GetEnvironmentCredentials",
        "sagemaker:DescribeDomain",
        "sagemaker:ListSpaces",
        "sagemaker:DescribeSpace"
      ],
      "Resource": "*"
    }
  ]
}
```

---

### 3. DataZone Configuration

#### 3.1 Create DataZone Projects

Projects are the organizational units for data access and compute resources.

1. In DataZone console, go to your domain
2. Click **Create project**
3. Configure:
   - **Project name**: Descriptive name for the project
   - **Description**: Purpose and scope
   - **Project owner**: Identity Center user or group
4. Click **Create project**

#### 3.2 Project Environment Setup

Each project needs an **Environment** with associated AWS account credentials.

1. Navigate to your project
2. Go to **Environments** tab
3. Click **Create environment**
4. Configure:
   - **Environment name**: e.g., "Development", "Production"
   - **AWS account**: Select the AWS account for resources
   - **Region**: Choose the region for resources
   - **Environment role**: IAM role for the environment (see below)

#### 3.3 Project Environment Role

The environment role provides AWS credentials for the project. Create an IAM role with:

**Trust Policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "datazone.amazonaws.com"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "<your-account-id>"
        },
        "ForAllValues:StringEquals": {
          "aws:TagKeys": [
            "datazone:projectId",
            "datazone:environmentId"
          ]
        }
      }
    }
  ]
}
```

**Permissions** (example for S3 and Glue access):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket",
        "s3:GetBucketLocation",
        "glue:GetDatabase",
        "glue:GetDatabases",
        "glue:GetTable",
        "glue:GetTables",
        "glue:GetPartition",
        "glue:GetPartitions",
        "athena:StartQueryExecution",
        "athena:GetQueryResults",
        "athena:GetQueryExecution",
        "redshift-data:ExecuteStatement",
        "redshift-data:DescribeStatement",
        "redshift-data:GetStatementResult"
      ],
      "Resource": "*"
    }
  ]
}
```

**Customize permissions** based on your data sources and services.

---

### 4. IAM Roles and Permissions

#### 4.1 SageMaker Space Execution Role

For remote SageMaker space connections, create an execution role:

**Trust Policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "sagemaker.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Required Permissions**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sagemaker:*",
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket",
        "ecr:GetAuthorizationToken",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer",
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

#### 4.2 User Permissions

Identity Center users need permissions to access SMUS resources. Assign the following via Permission Sets:

**Minimum Required Permissions**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "datazone:GetDomain",
        "datazone:ListProjects",
        "datazone:GetProject",
        "datazone:ListProjectMemberships",
        "sagemaker:DescribeDomain",
        "sagemaker:ListSpaces",
        "sagemaker:DescribeSpace",
        "sagemaker:CreatePresignedDomainUrl",
        "sso:Authenticate",
        "sso:GetRoleCredentials"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## Authentication Flow

The VS Code extension implements the following authentication flow:

### 1. Initial Sign-In

```
User provides Domain URL
    ↓
Extension calls DataZone /sso/login endpoint
    ↓
Response contains SSO redirect URL with client_id
    ↓
Extension extracts SSO Instance ID from client_id ARN
    ↓
Creates SSO profile with:
    - startUrl: https://identitycenter.amazonaws.com/<instance-id>
    - ssoRegion: <domain-region>
    - scopes: ["datazone:domain:access"]
    ↓
Browser-based OAuth flow initiates
    ↓
User authenticates via Identity Center
    ↓
Extension receives SSO Access Token
    ↓
Connection established
```

### 2. Project Selection

After successful sign-in:
```
Extension calls DataZone APIs using DER credentials
    ↓
Lists available projects for the user
    ↓
User selects a project
    ↓
Extension fetches project environment credentials
    ↓
Project credentials cached (10-minute expiry)
    ↓
Ready for data and compute operations
```

### 3. Credential Refresh

All credentials are cached with 10-minute expiry:

```
DER Credentials:
    - Cached for 10 minutes
    - Refreshed via /sso/redeem-token endpoint
    - Requires valid SSO access token

Project Credentials:
    - Cached for 10 minutes
    - Refreshed via DataZone GetEnvironmentCredentials API
    - Requires valid DER credentials
    - Proactive refresh for SSH connections (5-minute buffer)

Connection Credentials:
    - Cached for 10 minutes
    - Refreshed on demand
```

---

## Credential Hierarchy

Understanding the credential hierarchy is important for troubleshooting:

### Level 1: SSO Access Token

- **Source**: AWS Identity Center via OAuth 2.0
- **Scope**: `datazone:domain:access`
- **Lifetime**: Managed by Identity Center (typically 8 hours)
- **Usage**: Exchange for DER credentials
- **Refresh**: Handled automatically by AWS SDK

### Level 2: Domain Execution Role (DER) Credentials

- **Source**: SMUS `/sso/redeem-token` endpoint
- **Input**: SSO Access Token
- **Format**: AWS credentials (AccessKeyId, SecretAccessKey, SessionToken)
- **Lifetime**: 10 minutes (cached)
- **Usage**:
  - DataZone API calls
  - STS GetCallerIdentity for account ID
  - Base credentials for project credentials
- **Cached**: Yes (10-minute expiry)

### Level 3: Project Role Credentials

- **Source**: DataZone `GetEnvironmentCredentials` API
- **Input**: DER credentials + Project ID
- **Format**: AWS credentials (AccessKeyId, SecretAccessKey, SessionToken)
- **Lifetime**: 10 minutes (cached)
- **Usage**:
  - Access project resources (S3, Glue, Athena, Redshift, etc.)
  - Remote SageMaker space connections
  - Data catalog operations
- **Cached**: Yes (10-minute expiry)
- **Proactive Refresh**: For SSH connections (refreshed 5 minutes before expiry)

### Level 4: Connection Credentials

- **Source**: SMUS connection-specific APIs
- **Input**: Project credentials + Connection ID
- **Format**: AWS credentials
- **Lifetime**: 10 minutes (cached)
- **Usage**: Access specific data connections (e.g., Redshift, Athena)
- **Cached**: Yes (10-minute expiry)

---

## VS Code Extension Usage

### First-Time Setup

1. **Install AWS Toolkit Extension**
   - Open VS Code
   - Go to Extensions (`Ctrl+Shift+X` or `Cmd+Shift+X`)
   - Search for "AWS Toolkit"
   - Click Install

2. **Sign In to SMUS**
   - Open AWS Explorer panel
   - Expand "SageMaker Unified Studio" section
   - Click "Connect to SageMaker Unified Studio"
   - Enter your **Domain URL** (format: `https://dzd_<id>.sagemaker.<region>.on.aws`)
   - Browser window opens for Identity Center authentication
   - Sign in with your Identity Center credentials
   - Grant permissions when prompted

3. **Select Project**
   - After successful sign-in, project picker appears
   - Select your DataZone project from the list
   - Click OK

4. **Access Resources**
   - Explore data connections, compute resources, and environments
   - Use the AWS Explorer to navigate resources
   - Connect to SageMaker spaces for remote development

### Switching Projects

To switch between projects:

1. Open Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`)
2. Type "SageMaker Unified Studio: Switch Project"
3. Select the desired project
4. New project credentials will be fetched automatically

### Remote Space Connections

The extension supports deeplink-based connections to SageMaker spaces:

1. **From SMUS Console**:
   - Navigate to your space in SMUS console
   - Click "Open in VS Code" or similar action
   - Deeplink URL is constructed with session parameters
   - Extension handles the connection automatically

2. **Deeplink URL Format**:
   ```
   vscode://amazonwebservices.aws-toolkit-vscode/connect/smus
     ?connection_identifier=<space-arn>
     &domain=<domain-id>
     &user_profile=<profile-name>
     &session=<ssm-session-id>
     &ws_url=<websocket-url>
     &token=<auth-token>
     &app_type=<JupyterLab|CodeEditor>
     &smus_domain_id=<datazone-domain-id>
     &smus_project_id=<project-id>
     &smus_domain_region=<region>
     &smus_domain_account_id=<account-id>
     &smus_project_account_id=<project-account-id>
   ```

3. **Remote Environment**:
   - Extension establishes SSH connection via SSM
   - Opens remote VS Code session
   - Project credentials are automatically refreshed every 10 minutes
   - Proactive refresh (5-minute buffer) prevents credential expiration

### Environment Modes

The extension operates in two modes:

#### Local VS Code Mode
- **Environment**: Your local machine
- **Authentication**: Full sign-in flow required
- **Credential Source**: SSO → DER → Project credentials
- **Use Case**: Remote exploration and connection to SMUS resources

#### SMUS Space Environment Mode
- **Environment**: Inside a SageMaker space (remote)
- **Authentication**: No sign-in required (uses resource metadata)
- **Credential Source**: Pre-configured in `~/.aws/config` as `DomainExecutionRoleCreds` profile
- **Metadata File**: `/opt/ml/metadata/resource-metadata.json`
- **Use Case**: Working directly in SMUS space with automatic credential access

---

## Troubleshooting

### Common Issues

#### 1. "Invalid domain URL format" Error

**Symptoms**: Error when entering domain URL

**Causes**:
- Domain URL doesn't follow expected format
- Missing `https://` prefix
- Invalid domain ID format

**Solutions**:
- Verify URL format: `https://dzd_<id>.sagemaker.<region>.on.aws`
- Ensure domain ID starts with `dzd_` or `dzd-`
- Copy URL directly from DataZone console

#### 2. "Failed to connect to SageMaker Unified Studio" Error

**Symptoms**: Connection fails after entering domain URL

**Causes**:
- DataZone domain not accessible
- Identity Center not properly configured
- Network connectivity issues
- CORS or firewall blocking `/sso/login` endpoint

**Solutions**:
- Verify DataZone domain is active and healthy
- Check Identity Center configuration
- Test domain URL in browser: `https://<domain-url>/sso/login`
- Check network/proxy settings
- Review CloudWatch logs for API errors

#### 3. "Failed to redeem access token" Error

**Symptoms**: Error during credential exchange

**Causes**:
- SSO access token expired
- Domain Execution Role misconfigured
- `/sso/redeem-token` endpoint failure

**Solutions**:
- Re-authenticate to get fresh SSO token
- Verify DER IAM role trust policy and permissions
- Check CloudWatch logs for API errors
- Test token redemption directly via API

#### 4. "No active SMUS connection available" Error

**Symptoms**: Operations fail with connection error

**Causes**:
- Session expired
- User signed out
- Connection invalidated

**Solutions**:
- Click "Connect to SageMaker Unified Studio" again
- Re-enter domain URL
- Check Identity Center session validity

#### 5. "Failed to get project credentials" Error

**Symptoms**: Cannot access project resources

**Causes**:
- Project environment not configured
- Environment role lacks permissions
- DER credentials expired or invalid
- User not a member of the project

**Solutions**:
- Verify project environment is created and active
- Check environment role permissions
- Verify user has project membership in DataZone
- Re-authenticate to refresh credentials
- Check DataZone API CloudWatch logs

#### 6. Credentials Expire During SSH Session

**Symptoms**: Operations fail after ~10 minutes in remote space

**Causes**:
- Credential refresh not working
- Network interruption during refresh

**Solutions**:
- Extension should auto-refresh (5-min buffer before expiry)
- Check logs: "SMUS Project: Refreshing credentials"
- Manually disconnect and reconnect if needed
- File bug report if proactive refresh fails

#### 7. "Invalid Grant Exception" During Project Credential Fetch

**Symptoms**: Project credentials fail with InvalidGrantException

**Causes**:
- SSO refresh token expired
- Identity Center session invalidated

**Solutions**:
- Re-authenticate completely (sign out and sign in)
- Check Identity Center session settings
- Verify OAuth application configuration in IdC

### Logging and Diagnostics

Enable detailed logging for troubleshooting:

1. **Open Output Panel**:
   - Go to View → Output
   - Select "AWS Toolkit" from dropdown

2. **Enable Debug Logging**:
   - Open VS Code Settings
   - Search for "AWS Toolkit Log Level"
   - Set to "Debug" or "Verbose"

3. **Key Log Patterns**:
   ```
   SMUS: Connecting to domain <domain-id>
   SMUS Auth: Getting SSO instance info
   SMUS: Created new connection <conn-id>
   SMUS DER: Getting DER credentials
   SMUS Project: Getting credentials for project <project-id>
   SMUS Project: Refreshing credentials
   ```

4. **Check CloudWatch Logs**:
   - DataZone API calls → CloudWatch Logs
   - Log group: `/aws/datazone/<domain-id>`
   - Filter for errors: `ERROR` or `Exception`

### Network Troubleshooting

If experiencing connectivity issues:

1. **Test Endpoints**:
   ```bash
   # Test DataZone login endpoint
   curl -X POST https://<domain-url>/sso/login \
     -H "Content-Type: application/json" \
     -d '{"domainId": "<domain-id>"}'

   # Should return redirect URL
   ```

2. **Check Proxy Settings**:
   - VS Code Settings → Proxy
   - Ensure proxy allows `*.sagemaker.*.on.aws` and `*.datazone.amazonaws.com`

3. **Verify DNS Resolution**:
   ```bash
   nslookup <domain-id>.sagemaker.<region>.on.aws
   ```

4. **Test Identity Center**:
   - Navigate to `https://identitycenter.amazonaws.com/<instance-id>`
   - Verify login works in browser

---

## Security Considerations

### Best Practices

1. **Least Privilege Principle**
   - Grant minimum required permissions to IAM roles
   - Use DataZone project memberships to control access
   - Regularly audit role permissions

2. **Credential Rotation**
   - All credentials are short-lived (10-minute max)
   - SSO tokens managed by Identity Center
   - No long-term credentials stored

3. **Network Security**
   - All API calls use HTTPS/TLS
   - OAuth redirects are validated
   - CORS policies restrict access

4. **Token Storage**
   - SSO tokens stored securely by AWS SDK
   - Credentials cached in memory only
   - No credentials written to disk (except temporary mapping file for SSH)

5. **MFA Enforcement**
   - Configure MFA in Identity Center
   - Enforce MFA for all users accessing SMUS
   - Use adaptive authentication policies

6. **Monitoring**
   - Enable CloudTrail logging for all DataZone API calls
   - Monitor Identity Center sign-in events
   - Set up alerts for unusual access patterns

### Security Checklist

- [ ] AWS Identity Center has MFA enabled
- [ ] IAM roles follow least privilege principle
- [ ] Project environments have restrictive resource policies
- [ ] CloudTrail logging is enabled for DataZone
- [ ] Identity Center access logs are monitored
- [ ] Domain Execution Role has appropriate trust policy
- [ ] Environment roles have session tags enforced
- [ ] Network security groups restrict unnecessary access
- [ ] Regular access reviews are conducted
- [ ] Credentials are never logged or exposed

---

## Additional Resources

### AWS Documentation

- [AWS Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/)
- [Amazon DataZone](https://docs.aws.amazon.com/datazone/latest/userguide/)
- [SageMaker Unified Studio](https://docs.aws.amazon.com/sagemaker/latest/dg/unified-studio.html)
- [IAM Roles for DataZone](https://docs.aws.amazon.com/datazone/latest/userguide/security_iam_service-with-iam.html)

### AWS Toolkit Documentation

- [AWS Toolkit for Visual Studio Code](https://docs.aws.amazon.com/toolkit-for-vscode/)
- [Connecting to AWS](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/connect.html)

### Support

- **GitHub Issues**: [aws-toolkit-vscode](https://github.com/aws/aws-toolkit-vscode/issues)
- **AWS Support**: Contact AWS Support for account-specific issues
- **Community**: AWS Developer Forums

---

## Appendix: API Endpoints

The extension uses the following DataZone/SMUS API endpoints:

### 1. SSO Login
- **Endpoint**: `POST https://<domain-url>/sso/login`
- **Purpose**: Get SSO instance information
- **Request**:
  ```json
  {
    "domainId": "dzd_xxxxx"
  }
  ```
- **Response**:
  ```json
  {
    "redirectUrl": "https://identitycenter.amazonaws.com/..."
  }
  ```

### 2. Redeem Token
- **Endpoint**: `POST https://<domain-url>/sso/redeem-token`
- **Purpose**: Exchange SSO access token for DER credentials
- **Request**:
  ```json
  {
    "domainId": "dzd_xxxxx",
    "accessToken": "<sso-access-token>"
  }
  ```
- **Response**:
  ```json
  {
    "credentials": {
      "accessKeyId": "ASIA...",
      "secretAccessKey": "...",
      "sessionToken": "...",
      "expiration": "1234567890"
    }
  }
  ```

### 3. DataZone APIs
- **GetEnvironmentCredentials**: Fetch project credentials
- **ListProjects**: List available projects
- **GetProject**: Get project details
- **ListEnvironments**: List project environments
- **GetEnvironment**: Get environment details

All DataZone APIs use DER credentials for authentication.

---

## Changelog

### Version 1.0 (Initial)
- Comprehensive setup documentation for SMUS with Identity Center
- Authentication flow diagrams
- Credential hierarchy explanation
- Troubleshooting guide
- Security best practices
