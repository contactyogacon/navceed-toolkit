# 🚀 **MVP Setup Guide: Daily Flow Only**

## 🎯 **What We're Building (MVP)**

**Single automated workflow** that handles your daily development cycle:
```
👨‍💻 Developer creates feature branch
↓
🔀 Creates PR to preprod  
↓ 
🧪 Automatically deploys to Dev sandbox (fast, no tests)
↓
✅ After approval, merges to preprod
↓
🏗️ Deploys to PreProd sandbox (with tests)  
↓
✅ After approval, merges to main
↓
🔍 Validates against Production (tests only, no deployment)
↓
📧 Creates auto-PR back to preprod for next cycle
```

**That's it!** No emergency workflows, no promotions, no rollbacks - just the core development flow.

## 📁 **Minimal File Structure**

You only need **ONE workflow file** for the MVP:
```
your-salesforce-project/
├── .github/
│   └── workflows/
│       └── salesforce-cicd.yml          ← Only this file needed for MVP
├── force-app/
│   └── main/default/
├── manifests/
│   ├── package_main.xml                 ← Production package
│   ├── package_preprod.xml              ← PreProd package  
│   └── package_development.xml          ← Dev package
├── sfdx-project.json
└── package.json
```

## 🛠️ **GitHub Repository Setup (Step-by-Step)**

### **Step 1: Create GitHub Repository**

1. **Go to GitHub.com** and sign in
2. **Click "New" repository**
3. **Repository name**: `your-salesforce-project`
4. **Make it Private** (recommended for Salesforce code)
5. **Initialize with README**: ✅ checked
6. **Click "Create repository"**

### **Step 2: Clone and Setup Local Repository**

```bash
# Clone your new repository
git clone https://github.com/YOUR_USERNAME/your-salesforce-project.git
cd your-salesforce-project

# Create the required directory structure
mkdir -p .github/workflows
mkdir -p manifests
mkdir -p force-app/main/default
```

### **Step 3: Add Required Files**

Copy these files from your generic pipeline:
```bash
# Copy the main workflow (only file needed for MVP)
cp /path/to/generic-salesforce-cicd/.github/workflows/salesforce-cicd.yml .github/workflows/

# Copy sample package files
cp /path/to/generic-salesforce-cicd/manifests/* manifests/

# Copy configuration files  
cp /path/to/generic-salesforce-cicd/sfdx-project.json .
cp /path/to/generic-salesforce-cicd/package.json .
```

### **Step 4: Commit Initial Structure**

```bash
git add .
git commit -m "Initial CI/CD setup - MVP daily flow"
git push origin main
```

## 🔐 **GitHub Secrets Setup**

### **Navigate to Secrets**
1. **Your Repository** → **Settings** → **Secrets and variables** → **Actions**
2. **Click "New repository secret"**

### **Add These Secrets (Start with what you have)**

#### **Development Sandbox** (Add when ready)
```
Name: SF_DEVELOPMENT_CLIENT_ID
Value: 3MVG9...your_connected_app_client_id

Name: SF_DEVELOPMENT_PRIVATE_KEY  
Value: LS0tLS1...your_base64_encoded_private_key

Name: SF_DEVELOPMENT_USERNAME
Value: admin@yourcompany.com.dev

Name: SF_DEVELOPMENT_INSTANCE_URL
Value: https://test.salesforce.com
```

#### **PreProd Sandbox** (Add when ready)
```
Name: SF_PREPROD_CLIENT_ID
Value: 3MVG9...your_connected_app_client_id

Name: SF_PREPROD_PRIVATE_KEY
Value: LS0tLS1...your_base64_encoded_private_key

Name: SF_PREPROD_USERNAME  
Value: admin@yourcompany.com.preprod

Name: SF_PREPROD_INSTANCE_URL
Value: https://test.salesforce.com
```

#### **Production** (Add when ready)
```
Name: SF_PRODUCTION_CLIENT_ID
Value: 3MVG9...your_connected_app_client_id

Name: SF_PRODUCTION_PRIVATE_KEY
Value: LS0tLS1...your_base64_encoded_private_key

Name: SF_PRODUCTION_USERNAME
Value: admin@yourcompany.com

Name: SF_PRODUCTION_INSTANCE_URL  
Value: https://login.salesforce.com
```

#### **Optional: Notifications** (Skip for MVP)
```bash
# You can add these later when you want notifications
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/...
SLACK_CHANNEL=#salesforce-deployments
```

## 🌿 **Branch Setup**

### **Create the Required Branches**

```bash
# Create preprod branch
git checkout -b preprod
git push origin preprod

# Back to main
git checkout main
```

### **Set Up Branch Protection** (Recommended)

1. **Repository** → **Settings** → **Branches** → **Add rule**

#### **Protect `main` branch:**
- ✅ Require a pull request before merging
- ✅ Require approvals: 1
- ✅ Require status checks to pass before merging
- ✅ Include administrators

#### **Protect `preprod` branch:**
- ✅ Require a pull request before merging  
- ✅ Require approvals: 1
- ✅ Require status checks to pass before merging

## 📦 **Package.xml Setup**

Create these basic package files:

### **`manifests/package_main.xml`** (Production - everything)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>*</members>
        <name>ApexClass</name>
    </types>
    <types>
        <members>*</members>
        <name>ApexTrigger</name>
    </types>
    <types>
        <members>*</members>
        <name>LightningComponentBundle</name>
    </types>
    <version>63.0</version>
</Package>
```

### **`manifests/package_preprod.xml`** (PreProd - same as main for MVP)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>*</members>
        <name>ApexClass</name>
    </types>
    <types>
        <members>*</members>
        <name>ApexTrigger</name>
    </types>
    <types>
        <members>*</members>
        <name>LightningComponentBundle</name>
    </types>
    <version>63.0</version>
</Package>
```

### **`manifests/package_development.xml`** (Dev - minimal for testing)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>TestClass</members>
        <name>ApexClass</name>
    </types>
    <version>63.0</version>
</Package>
```

## 🧪 **Testing the MVP Setup** 

### **Phase 1: GitHub Actions Setup (No Salesforce)**
1. **Push any change** to trigger the workflow
2. **Check Actions tab** - should see the workflow run
3. **It will fail** (no Salesforce secrets yet) - that's expected!
4. **Verify the workflow structure** is working

### **Phase 2: Add Dev Sandbox (When Ready)**
1. **Add Dev secrets** to GitHub
2. **Create test feature branch**
3. **Create PR to preprod** 
4. **Should deploy to Dev**

### **Phase 3: Add Other Environments Gradually**

## 📊 **SonarQube Setup (Your Question)**

### **SonarQube Options:**

#### **Option 1: SonarCloud (Easiest for MVP)** ✅ **Recommended**
- **Free** for public repositories
- **$10/month** for private repositories  
- **Cloud-hosted** - no infrastructure needed
- **Setup**: Just add these secrets:
  ```
  SONAR_TOKEN=your_sonarcloud_token
  SONAR_HOST_URL=https://sonarcloud.io
  ```

#### **Option 2: SonarQube Enterprise** (Complex)
- **Self-hosted** on your infrastructure
- **Enterprise licensing** required
- **More control** but more setup
- **Better for**: Large enterprises with compliance requirements

#### **Option 3: Skip SonarQube for MVP** 🎯 **Best for now**
- **Remove SonarQube** from the workflow temporarily
- **Focus on** core deployment functionality
- **Add later** when MVP is working

### **MVP Recommendation: Skip SonarQube Initially**

Let me create a simplified version without SonarQube:

## 🚀 **Next Steps for MVP**

1. **✅ Set up GitHub repository** (follow steps above)
2. **✅ Add the main workflow file** 
3. **✅ Create branch structure**
4. **⏳ Wait for Dev sandbox** to be ready
5. **✅ Add Dev secrets** when sandbox is ready
6. **🧪 Test with a simple feature branch**
7. **📈 Add PreProd** when ready
8. **🔧 Add SonarQube/other features** later

Would you like me to create a **simplified MVP workflow** without SonarQube integration? This would make the initial setup much easier and you can add code quality checks later once the basic deployment flow is working.
