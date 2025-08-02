# 📚 **How the Workflows Work Together**

## 🎯 **Understanding Your Pipeline Structure**

You now have **4 GitHub Actions workflows** that work together but serve different purposes:

### **1. 🚀 Main Pipeline** (`salesforce-cicd.yml`)
- **Trigger**: AUTOMATIC (on pushes and PRs)
- **Purpose**: Your daily development workflow
- **What it does**:
  ```
  🔄 Push to main → Validates in Production → Creates auto-PR to preprod
  🔄 PR to preprod → Deploys to PreProd sandbox 
  🔄 PR to feature/* → Deploys to Dev sandbox
  ```

### **2. 🚨 Emergency Deployment** (`emergency-deployment.yml`)  
- **Trigger**: MANUAL (workflow_dispatch)
- **Purpose**: Critical hotfixes that can't wait for normal process
- **What it does**:
  ```
  🚨 Manual trigger → Direct deployment to any environment
  🚨 Requires approval for production
  🚨 Audit trail with justification
  ```

### **3. 🔄 Environment Promotion** (`environment-promotion.yml`)
- **Trigger**: MANUAL (workflow_dispatch)
- **Purpose**: Copy exact metadata from one env to another
- **What it does**:
  ```
  📥 Retrieve metadata from Source env
  📤 Deploy exact copy to Target env
  🔍 Can validate-only or do full deployment
  ```

### **4. 🔄 Rollback Deployment** (`rollback-deployment.yml`)
- **Trigger**: MANUAL (workflow_dispatch)  
- **Purpose**: Undo problematic deployments
- **What it does**:
  ```
  🔄 Destructive changes (remove components)
  🔄 Deploy previous package version
  🔄 Rollback to specific git commit
  ```

## 🎮 **How to Use Each Workflow**

### **Daily Development (Automatic)**
1. **Developer workflow**:
   ```bash
   git checkout -b feature/new-feature
   # Make changes
   git push origin feature/new-feature
   # Create PR to preprod → Triggers automatic deployment to Dev
   ```

2. **Production deployment**:
   ```bash
   git checkout main
   git merge feature/new-feature
   git push origin main
   # → Automatically validates in Production
   # → Creates auto-PR to preprod branch
   ```

### **Emergency Situations (Manual)**
1. **Go to GitHub**: Repository → Actions → "🚨 Emergency Deployment"
2. **Click "Run workflow"**
3. **Fill in**:
   - Environment: `production` 
   - Package: `package_main.xml`
   - Reason: "Critical security patch"
4. **Requires approval** (configured in GitHub environments)

### **Environment Promotion (Manual)**
1. **Go to GitHub**: Repository → Actions → "🔄 Environment Promotion"  
2. **Click "Run workflow"**
3. **Fill in**:
   - Source: `development`
   - Target: `preprod` 
   - Type: `full_deployment`

### **Rollback (Manual)**
1. **Go to GitHub**: Repository → Actions → "🔄 Rollback Deployment"
2. **Click "Run workflow"**
3. **Fill in**:
   - Environment: `production`
   - Type: `previous_package`
   - Reason: "Rollback due to critical bug"

## 🏗️ **Your 3-Environment Flow**

```mermaid
graph LR
    A[👨‍💻 Developer] --> B[📝 Feature Branch]
    B --> C[🔀 PR to preprod]
    C --> D[🧪 Dev Sandbox]
    
    D --> E[✅ Merge to preprod]
    E --> F[🏗️ PreProd Sandbox]
    
    F --> G[✅ Merge to main]
    G --> H[🔍 Production Validation]
    H --> I[🚀 Production Deploy]
    
    J[🚨 Emergency] -.-> I
    K[🔄 Promotion] -.-> F
    K -.-> I
    L[🔄 Rollback] -.-> D
    L -.-> F  
    L -.-> I
```

## 📋 **Required Setup for Your 3 Environments**

### **1. GitHub Secrets** (Add these in repository settings)
```bash
# Development Sandbox
SF_DEVELOPMENT_CLIENT_ID=your_dev_connected_app_id
SF_DEVELOPMENT_PRIVATE_KEY=your_dev_base64_private_key  
SF_DEVELOPMENT_USERNAME=admin@yourcompany.com.dev
SF_DEVELOPMENT_INSTANCE_URL=https://test.salesforce.com

# PreProd Sandbox (when ready)
SF_PREPROD_CLIENT_ID=your_preprod_connected_app_id
SF_PREPROD_PRIVATE_KEY=your_preprod_base64_private_key
SF_PREPROD_USERNAME=admin@yourcompany.com.preprod  
SF_PREPROD_INSTANCE_URL=https://test.salesforce.com

# Production
SF_PRODUCTION_CLIENT_ID=your_prod_connected_app_id
SF_PRODUCTION_PRIVATE_KEY=your_prod_base64_private_key
SF_PRODUCTION_USERNAME=admin@yourcompany.com
SF_PRODUCTION_INSTANCE_URL=https://login.salesforce.com
```

### **2. Package Files** (Create these in `/manifests/`)
```
manifests/
├── package_main.xml          # Full production deployment
├── package_preprod.xml       # PreProd-specific components
├── package_development.xml   # Dev-specific components
└── package_feature_*.xml     # Feature branch packages
```

### **3. Branch Structure**
```
main           ← Production branch (protected)
preprod        ← PreProd branch (protected)  
feature/*      ← Development branches
```

## 🧪 **Testing the Setup**

### **Phase 1: With Dev Sandbox Only**
1. **Test feature deployment**:
   ```bash
   git checkout -b feature/test-deployment
   # Add some test metadata
   git push origin feature/test-deployment
   # Create PR → Should deploy to Dev
   ```

### **Phase 2: When PreProd is Ready**
1. **Test preprod deployment**:
   ```bash
   # Merge feature to preprod branch
   git checkout preprod
   git merge feature/test-deployment
   git push origin preprod
   # Should deploy to PreProd sandbox
   ```

### **Phase 3: Production Validation**
1. **Test production validation**:
   ```bash
   git checkout main
   git merge preprod
   git push origin main  
   # Should validate (not deploy) to Production
   # Should create auto-PR to preprod
   ```

## ❓ **Common Questions**

**Q: Do the new workflows automatically run?**
A: No! Only `salesforce-cicd.yml` runs automatically. The other 3 are manual workflows you trigger when needed.

**Q: How do I trigger manual workflows?**  
A: GitHub → Repository → Actions → Select workflow → "Run workflow" button

**Q: Can I test without connecting to Production?**
A: Yes! Start with just Dev sandbox. The workflows will fail gracefully for missing environments.

**Q: What if my PreProd isn't ready?**
A: The pipeline will skip PreProd steps until you add the secrets. Focus on Dev → Production flow first.

**Q: How do I know if deployments worked?**
A: Check the Actions tab in GitHub. Each workflow shows detailed logs and sends notifications.
