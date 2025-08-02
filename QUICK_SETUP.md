# 🚀 **Quick Setup Script - Salesforce Environments Ready!**

Since your Salesforce environments are ready, let's get you deployed today! Follow these steps in order:

## 📁 **Step 1: Create GitHub Repository (5 minutes)**

1. **Go to GitHub.com** → Click "New Repository"
2. **Repository name**: `your-salesforce-cicd` (or your project name)
3. **Private repository**: ✅ (recommended for Salesforce code)
4. **Initialize with README**: ✅
5. **Click "Create repository"**

## 💻 **Step 2: Clone and Setup Locally (5 minutes)**

```bash
# Clone your new repository
git clone https://github.com/YOUR_USERNAME/your-salesforce-cicd.git
cd your-salesforce-cicd

# Create required directory structure
mkdir -p .github/workflows
mkdir -p manifests
mkdir -p force-app/main/default/classes

# Create branches
git checkout -b preprod
git push origin preprod
git checkout main
```

## 📦 **Step 3: Copy Essential Files (5 minutes)**

Copy these files from this generic pipeline to your new repo:

```bash
# Copy the MVP workflow (simplified, no SonarQube)
cp salesforce-cicd-mvp.yml .github/workflows/

# Copy sample package files
cp manifests/package_*.xml ./manifests/

# Copy configuration files
cp sfdx-project.json .
cp package.json .
```

## 🔧 **Step 4: Create Test Apex Class (for testing)**

Create `force-app/main/default/classes/TestDeployment.cls`:
```apex
public class TestDeployment {
    public static String getVersion() {
        return 'v1.0.0';
    }
}
```

Create `force-app/main/default/classes/TestDeployment.cls-meta.xml`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ApexClass xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>63.0</apiVersion>
    <status>Active</status>
</ApexClass>
```

## 📋 **Step 5: Update Package Files**

Edit `manifests/package_development.xml`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>TestDeployment</members>
        <name>ApexClass</name>
    </types>
    <version>63.0</version>
</Package>
```

Copy the same content to `manifests/package_preprod.xml` and `manifests/package_production.xml`.

## 🔄 **Step 6: Initial Commit**

```bash
git add .
git commit -m "Initial Salesforce CI/CD setup with test class"
git push origin main
```

## 🔐 **Step 7: Add Salesforce Secrets (10 minutes)**

Now we need to connect your Salesforce environments. 

**First, tell me:**
1. **What are your 3 environment names?** (e.g., "Dev", "PreProd", "Production")
2. **Do you already have Connected Apps set up** in each environment?
3. **Do you have the JWT certificates** ready?

If not, I'll guide you through creating them next!
