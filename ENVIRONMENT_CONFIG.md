# 📋 Environment Configuration Template

This file contains the configuration templates for different environments in your Salesforce CI/CD pipeline.

## 🔧 GitHub Environment Setup

### 1. Create GitHub Environments

Navigate to your repository: `Settings` → `Environments` → `New environment`

Create the following environments with appropriate protection rules:

#### **Production Environment**
- **Name**: `production`
- **Protection Rules**:
  - ✅ Required reviewers: 2+ senior developers
  - ✅ Wait timer: 5 minutes
  - ✅ Deployment branches: `main` only
  - ✅ Prevent administrators from bypassing: Yes

#### **PreProd Environment** 
- **Name**: `preprod`
- **Protection Rules**:
  - ✅ Required reviewers: 1+ developer
  - ✅ Wait timer: 2 minutes
  - ✅ Deployment branches: `preprod`, `main`

#### **Staging Environment**
- **Name**: `staging` 
- **Protection Rules**:
  - ✅ Required reviewers: 1+ developer
  - ✅ Deployment branches: `staging`, `main`

#### **Development Environment**
- **Name**: `development`
- **Protection Rules**: None (auto-deploy)

### 2. Emergency Deployment Environments

#### **Emergency Production**
- **Name**: `emergency-production`
- **Protection Rules**:
  - ✅ Required reviewers: 3+ senior developers/managers
  - ✅ Wait timer: 10 minutes
  - ✅ Deployment branches: Any (emergency only)

#### **Emergency Staging**
- **Name**: `emergency-staging`
- **Protection Rules**:
  - ✅ Required reviewers: 1+ senior developer
  - ✅ Wait timer: 2 minutes

### 3. Rollback Environments

#### **Rollback Production**
- **Name**: `rollback-production`
- **Protection Rules**:
  - ✅ Required reviewers: 2+ senior developers
  - ✅ Wait timer: 5 minutes

## 🔐 Secrets Configuration

### Required Secrets per Environment

Add these secrets to your repository (`Settings` → `Secrets and variables` → `Actions`):

```bash
# Development Environment
SF_DEVELOPMENT_CLIENT_ID=3MVG9...your_connected_app_client_id
SF_DEVELOPMENT_PRIVATE_KEY=LS0tLS1...base64_encoded_private_key
SF_DEVELOPMENT_USERNAME=admin@yourcompany.com.dev
SF_DEVELOPMENT_INSTANCE_URL=https://test.salesforce.com

# Staging Environment  
SF_STAGING_CLIENT_ID=3MVG9...your_connected_app_client_id
SF_STAGING_PRIVATE_KEY=LS0tLS1...base64_encoded_private_key
SF_STAGING_USERNAME=admin@yourcompany.com.staging
SF_STAGING_INSTANCE_URL=https://test.salesforce.com

# PreProd Environment
SF_PREPROD_CLIENT_ID=3MVG9...your_connected_app_client_id
SF_PREPROD_PRIVATE_KEY=LS0tLS1...base64_encoded_private_key
SF_PREPROD_USERNAME=admin@yourcompany.com.preprod
SF_PREPROD_INSTANCE_URL=https://test.salesforce.com

# Production Environment
SF_PRODUCTION_CLIENT_ID=3MVG9...your_connected_app_client_id
SF_PRODUCTION_PRIVATE_KEY=LS0tLS1...base64_encoded_private_key
SF_PRODUCTION_USERNAME=admin@yourcompany.com
SF_PRODUCTION_INSTANCE_URL=https://login.salesforce.com

# Notification Secrets
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX
SLACK_CHANNEL=#salesforce-deployments
SLACK_EMERGENCY_CHANNEL=#salesforce-emergency

# Code Quality
SONAR_TOKEN=squ_...your_sonarqube_token
SONAR_HOST_URL=https://sonarqube.yourcompany.com
```

## 🔑 Connected App Setup

### 1. Create Connected App in Salesforce

For each environment, create a Connected App:

1. **Setup** → **App Manager** → **New Connected App**
2. **Connected App Name**: `GitHub Actions CI/CD`
3. **API Name**: `GitHub_Actions_CICD`
4. **Contact Email**: your-devops@company.com
5. **Enable OAuth Settings**: ✅
6. **Callback URL**: `http://localhost:1717/OauthRedirect`
7. **Selected OAuth Scopes**:
   - `Access and manage your data (api)`
   - `Perform requests on your behalf at any time (refresh_token, offline_access)`
   - `Access your basic information (id, profile, email, address, phone)`

### 2. Generate JWT Private Key

```bash
# Generate private key
openssl genrsa -out server.key 2048

# Generate certificate
openssl req -new -x509 -key server.key -out server.crt -days 365

# Base64 encode the private key
base64 server.key | tr -d '\n'
```

### 3. Upload Certificate to Connected App

1. **Setup** → **App Manager** → Edit your Connected App
2. **Manage** → **Edit Policies**
3. **Permitted Users**: Admin approved users are pre-authorized
4. **IP Relaxation**: Relax IP restrictions
5. **Upload Certificate**: Upload `server.crt`

### 4. Create Permission Set

```bash
# Create permission set for CI/CD user
Name: CI_CD_Deployment_User
Description: Permissions for CI/CD automation user

# Assign permissions:
- Modify All Data
- View All Data  
- Deploy Change Sets
- Customize Application
- Manage Users
```

## 📦 Branch Strategy

### Branch Protection Rules

Configure branch protection in GitHub (`Settings` → `Branches`):

#### **Main Branch**
- ✅ Require a pull request before merging
- ✅ Require approvals: 2
- ✅ Dismiss stale PR approvals when new commits are pushed
- ✅ Require status checks to pass before merging
- ✅ Require branches to be up to date before merging
- ✅ Require conversation resolution before merging
- ✅ Include administrators

#### **Staging Branch**
- ✅ Require a pull request before merging
- ✅ Require approvals: 1
- ✅ Require status checks to pass before merging

#### **PreProd Branch**
- ✅ Require a pull request before merging
- ✅ Require approvals: 1
- ✅ Require status checks to pass before merging

### Package Manifest Strategy

Create these package files in `manifests/` directory:

```
manifests/
├── package_main.xml          # Full deployment (production)
├── package_staging.xml       # Staging-specific components
├── package_preprod.xml       # PreProd-specific components  
├── package_development.xml   # Development components
└── package_feature_*.xml     # Feature-specific packages
```

## 🚨 Emergency Procedures

### Emergency Deployment Checklist

1. **Assessment**:
   - [ ] Severity level confirmed (P0, P1, P2)
   - [ ] Business impact documented
   - [ ] Stakeholders notified

2. **Approval**:
   - [ ] Emergency deployment request approved
   - [ ] Required approvers available
   - [ ] Rollback plan prepared

3. **Execution**:
   - [ ] Use emergency deployment workflow
   - [ ] Monitor deployment progress
   - [ ] Validate changes in target environment

4. **Post-Deployment**:
   - [ ] Verify issue resolution
   - [ ] Update incident tracking
   - [ ] Schedule proper deployment for next cycle

### Rollback Procedures

1. **Immediate Rollback**:
   - Use rollback workflow with `destructive_changes` option
   - Deploy previous known-good package

2. **Git-based Rollback**:
   - Identify last known-good commit
   - Use rollback workflow with `git_revision` option

3. **Manual Rollback**:
   - Create destructive changes package
   - Deploy through emergency workflow

## 📊 Monitoring and Alerting

### Slack Integration

Configure Slack channels:
- `#salesforce-deployments`: General deployment notifications
- `#salesforce-emergency`: Emergency and critical alerts
- `#salesforce-failures`: Failed deployment alerts

### Deployment Metrics

Track these metrics for CI/CD health:
- Deployment frequency
- Deployment success rate
- Mean time to deployment (MTTD)
- Mean time to recovery (MTTR)
- Test coverage percentage

## 🔄 Maintenance

### Weekly Tasks
- [ ] Review failed deployments
- [ ] Update package manifests
- [ ] Check secret expiration dates
- [ ] Validate environment configurations

### Monthly Tasks  
- [ ] Rotate JWT certificates
- [ ] Review and update branch protection rules
- [ ] Audit user permissions
- [ ] Update documentation

### Quarterly Tasks
- [ ] Review and update emergency procedures
- [ ] Conduct disaster recovery testing
- [ ] Update CI/CD pipeline dependencies
- [ ] Security audit of secrets and permissions
