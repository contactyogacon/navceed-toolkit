# Navceed Configuration Guide

This directory contains configuration files for the Navceed CI/CD pipeline.

## ⚙️ Current Configuration

### 🌿 **Branch Validation**
- `divergence_threshold`: Max commits a feature branch can be ahead of main (default: 450)
- Prevents deployment of branches created from wrong base (preprod vs main)

### 📊 **Code Quality** 
- `coverage_threshold`: Minimum code coverage percentage required (default: 80%)
- Enforces quality gates before deployment

##  **Making Configuration Changes**

1. **Edit** `.navceed/config.yml`
2. **Test** changes in feature branch first
3. **Document** reasons in commit message
4. **Create PR** for team review

## 📊 **Recommended Values by Project Stage**

| Project Stage | Divergence Threshold | Coverage Threshold |
|---------------|---------------------|--------------------|
| **Startup**   | 50-100              | 70-75%             |
| **Growing**   | 150-300             | 75-80%             |
| **Mature**    | 300-500             | 80-85%             |
| **Enterprise**| 450-1000            | 80-90%             |
