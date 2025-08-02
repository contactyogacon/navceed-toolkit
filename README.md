# 🚀 Generic Salesforce CI/CD Pipeline

A comprehensive, portable Salesforce CI/CD pipeline using GitHub Actions that incorporates enterprise-grade best practices for multi-environment deployments.

## 🌟 Key Features

### ✅ **Multi-Environment Support**
- **Development** → **PreProd** → **Production**
- Environment-specific authentication and configuration
- Automatic environment detection based on branch patterns

### ✅ **Smart Deployment Logic**
- **Production**: Validation-only with comprehensive testing
- **PreProd**: Full deployment with local tests
- **Development**: Fast deployment with minimal testing

### ✅ **Package Management**
- Branch-based package.xml naming convention: `package_{branch_name}.xml`
- Automatic manifest validation before deployment
- Consistent metadata packaging across environments

### ✅ **Quality Gates**
- Apex test execution with coverage reporting
- SonarQube integration for code quality analysis
- Deployment blocking on test failures

### ✅ **Automated Workflows**
- Auto-PR creation: `main` → `preprod` after successful production validation
- Branch protection with required PR approvals
- Automated environment promotion workflows

### ✅ **Enterprise Notifications**
- Rich Slack notifications with deployment details and quick links
- PR comments with deployment status and logs
- Failure notifications with debugging information

## 🏗️ Architecture Overview

```mermaid
graph TD
    A[Developer Push] --> B{Branch Detection}
    B -->|feature branch → staging| C[Staging Deployment]
    B -->|main branch push| D[Production Validation]
    B -->|PR to preprod| E[PreProd Deployment]
    
    C --> F[Run Tests & Coverage]
    D --> G[Run Tests & Validation Only]
    E --> F
    
    F --> H[SonarQube Analysis]
    G --> H
    
    H --> I{Quality Gates Pass?}
    I -->|Yes| J[Deploy/Validate to Salesforce]
    I -->|No| K[Block Deployment]
    
    J --> L[Send Success Notifications]
    J --> M[Create Auto-PR if Main]
    K --> N[Send Failure Notifications]
```

## 🚀 Quick Start

### 1. **Repository Setup**

```bash
# Create your Salesforce DX project
mkdir my-salesforce-project
cd my-salesforce-project
git init

# Copy the pipeline files
curl -o .github/workflows/salesforce-cicd.yml https://raw.githubusercontent.com/your-org/generic-salesforce-cicd/main/.github/workflows/salesforce-cicd.yml
```

### 2. **Required Repository Structure**

```
your-salesforce-project/
├── .github/
│   └── workflows/
│       └── salesforce-cicd.yml
├── force-app/
│   └── main/
│       └── default/
│           ├── classes/
│           ├── triggers/
│           └── lwc/
├── manifests/
│   ├── package_feature_branch_name.xml
│   ├── package_main.xml
│   └── package_staging.xml
├── sfdx-project.json
└── README.md
```

### 3. **GitHub Secrets Configuration**

Add these secrets to your GitHub repository (`Settings` → `Secrets and variables` → `Actions`):

#### **Development Environment**
```
SF_DEVELOPMENT_CLIENT_ID=your_connected_app_client_id
SF_DEVELOPMENT_PRIVATE_KEY=your_base64_encoded_private_key
SF_DEVELOPMENT_USERNAME=admin@yourcompany.com.dev
SF_DEVELOPMENT_INSTANCE_URL=https://test.salesforce.com
```

#### **Staging Environment**
```
SF_STAGING_CLIENT_ID=your_connected_app_client_id
SF_STAGING_PRIVATE_KEY=your_base64_encoded_private_key
SF_STAGING_USERNAME=admin@yourcompany.com.staging
SF_STAGING_INSTANCE_URL=https://test.salesforce.com
```

#### **Production Environment**
```
SF_PRODUCTION_CLIENT_ID=your_connected_app_client_id
SF_PRODUCTION_PRIVATE_KEY=your_base64_encoded_private_key
SF_PRODUCTION_USERNAME=admin@yourcompany.com
SF_PRODUCTION_INSTANCE_URL=https://login.salesforce.com
```

#### **Optional: Notifications**
```
SLACK_WEBHOOK_URL=your_slack_webhook_url
SLACK_CHANNEL=#salesforce-deployments
SONAR_TOKEN=your_sonarqube_token
SONAR_HOST_URL=https://sonarqube.yourcompany.com
```

## 🎯 **Quick Start Options**

### **Option 1: MVP Setup (Recommended for First Time)** 🚀
Perfect for getting started quickly and learning GitHub Actions:

1. **📋 Follow the [MVP Setup Guide](MVP_SETUP_GUIDE.md)** 
2. **📁 Use only `salesforce-cicd-mvp.yml`** (simplified workflow)
3. **🚫 Skip** SonarQube integration initially
4. **🚫 Skip** emergency/rollback workflows initially  
5. **✅ Focus** on core deployment flow

### **Option 2: Full Enterprise Setup** 🏢
For teams ready to implement all features immediately:

1. **📋 Follow the [Full Setup Guide](ENVIRONMENT_CONFIG.md)**
2. **📁 Use all workflow files** 
3. **✅ Include** SonarQube integration
4. **✅ Include** emergency/rollback workflows
5. **✅ Setup** GitHub environments with approval gates

---

## 📦 Package.xml Management

### **Naming Convention**
The pipeline uses a branch-based naming convention for package.xml files:

- `manifests/package_{branch_name}.xml`

### **Examples**
```
feature/user-management → manifests/package_feature_user-management.xml
main → manifests/package_main.xml
staging → manifests/package_staging.xml
```

### **Sample Package.xml**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>AccountTrigger</members>
        <name>ApexTrigger</name>
    </types>
    <types>
        <members>AccountTriggerHandler</members>
        <members>EmailUtility</members>
        <name>ApexClass</name>
    </types>
    <types>
        <members>Account</members>
        <name>CustomObject</name>
    </types>
    <version>63.0</version>
</Package>
```

## 🔄 Workflow Triggers

### **Automatic Triggers**

| Event | Branch | Action |
|-------|--------|---------|
| Push | `main` | Production validation + Auto-PR to preprod |
| PR | `preprod` | Deploy to preprod with tests |
| PR | `feature/*` | Deploy to development (fast) |

### **Manual Triggers**

#### 🚨 Emergency Deployment
- **Workflow**: `emergency-deployment.yml`
- **Use Case**: Critical production hotfixes
- **Features**:
  - Multi-environment support with approval gates
  - Optional test bypassing (non-production only)
  - Emergency-specific notifications
  - Audit trail with justification

#### 🔄 Environment Promotion  
- **Workflow**: `environment-promotion.yml`
- **Use Case**: Promote metadata between environments
- **Features**:
  - Retrieve from source → Deploy to target
  - Validation-only or full deployment options
  - Automatic promotion path validation
  - Artifact-based metadata transfer

#### 🔄 Rollback Deployment
- **Workflow**: `rollback-deployment.yml` 
- **Use Case**: Quick rollback of problematic deployments
- **Features**:
  - Multiple rollback methods (destructive, package, git revision)
  - Environment-specific approval requirements
  - Emergency notification channels

### **Repository Dispatch Events**
- Custom automation triggers via API
- Integration with external systems (JIRA, ServiceNow)

## 🧪 Testing Strategy

### **Test Levels by Environment**

| Environment | Test Level | Description |
|-------------|------------|-------------|
| Development | `NoTestRun` | Fast deployment for development |
| PreProd | `RunLocalTests` | Run all local tests |
| Production | `RunLocalTests` | Validation only with comprehensive testing |

### **Coverage Requirements**
- Minimum 75% code coverage for production deployments
- Coverage reports generated in SonarQube-compatible format
- Failed tests block deployment automatically

## 🔧 Customization Guide

### **1. Environment Customization**

Modify the environment detection logic in the workflow:

```yaml
# In .github/workflows/salesforce-cicd.yml
# Update the environment detection step
- name: 📋 Environment Detection Logic
  id: env-detection
  run: |
    # Add your custom branch → environment mapping
    if [[ "${{ github.base_ref }}" == "uat" ]]; then
      TARGET_ENV="uat"
      TEST_LEVEL="RunLocalTests"
    fi
```

### **2. Test Level Customization**

```yaml
# Custom test levels for specific branches
if [[ "$SOURCE_BRANCH" == "hotfix"* ]]; then
  TEST_LEVEL="RunSpecifiedTests"
  SPECIFIC_TESTS="HotfixTestClass"
fi
```

### **3. Notification Customization**

```yaml
# Add Microsoft Teams, Email, or other notification providers
- name: 📧 Email Notification
  uses: dawidd6/action-send-mail@v3
  with:
    server_address: smtp.yourcompany.com
    to: salesforce-team@yourcompany.com
    subject: "Salesforce Deployment: ${{ needs.detect-environment.outputs.target-env }}"
```

## 🛡️ Security Best Practices

### **1. Secret Management**
- Use GitHub encrypted secrets for all credentials
- Rotate JWT certificates regularly
- Use environment-specific service accounts

### **2. Branch Protection**
```yaml
# Recommended branch protection rules
main:
  - Require PR reviews (2+ approvers)
  - Require status checks (CI/CD pipeline)
  - Restrict force pushes
  - Require linear history

staging:
  - Require PR reviews (1+ approver)  
  - Require status checks
  - Allow force pushes for emergency fixes
```

### **3. RBAC and Permissions**
- Limit production deployment permissions
- Use least-privilege service accounts in Salesforce
- Audit deployment logs regularly

## 📊 Monitoring & Observability

### **1. Deployment Metrics**
- Track deployment frequency and success rates
- Monitor test coverage trends
- Alert on failed deployments

### **2. Slack Integration**
Rich notifications include:
- Deployment status and environment
- Direct links to GitHub Actions logs
- Deploy ID for Salesforce tracking
- Package details and test results

### **3. SonarQube Integration**
- Code quality metrics and trends
- Security vulnerability scanning
- Technical debt tracking

## 🚨 Troubleshooting

### **Common Issues**

#### **1. Package.xml Not Found**
```bash
Error: Package manifest (manifests/package_feature_branch.xml) not found!
```
**Solution**: Ensure your package.xml follows the naming convention: `package_{branch_name}.xml`

#### **2. JWT Authentication Failure**
```bash
Error: JWT token exchange failed
```
**Solution**: 
- Verify client ID and private key are correct
- Ensure connected app is configured properly
- Check username format matches your Salesforce org

#### **3. Test Failures**
```bash
Error: Tests failed with coverage below threshold
```
**Solution**:
- Check test classes are included in your package.xml
- Verify test data setup is correct
- Review failing test logs in the GitHub Actions output

## 🤝 Contributing

### **Adding New Features**
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Make your changes and test thoroughly
4. Submit a pull request with detailed description

### **Reporting Issues**
- Use GitHub Issues with detailed reproduction steps
- Include workflow logs and error messages
- Tag with appropriate labels (bug, enhancement, documentation)

## 📚 Additional Resources

### **Configuration Guides**
- 📋 [Environment Configuration Guide](ENVIRONMENT_CONFIG.md) - Detailed setup instructions for GitHub environments, secrets, and Salesforce Connected Apps
- 🔒 [Security Best Practices](SECURITY.md) - Comprehensive security guidelines and compliance requirements
- 🚀 [Setup Instructions](SETUP.md) - Step-by-step installation and configuration guide

### **Workflow Documentation**
- 🚨 **Emergency Deployment**: Use `.github/workflows/emergency-deployment.yml` for critical hotfixes with approval gates
- 🔄 **Environment Promotion**: Use `.github/workflows/environment-promotion.yml` for promoting changes between environments  
- 🔄 **Rollback Deployment**: Use `.github/workflows/rollback-deployment.yml` for quick rollback of problematic deployments

### **Enterprise Patterns**
This pipeline incorporates patterns from enterprise Salesforce CI/CD platforms:
- **Concord/Looper**: Multi-environment promotion workflows
- **Jenkins Pipeline**: Approval gates and manual intervention points
- **Azure DevOps**: Environment-specific deployment strategies
- **GitLab CI**: Branch-based package management

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**🚀 Built with ❤️ for the Salesforce Community**

*Inspired by enterprise-grade CI/CD practices and optimized for developer productivity.*
