# Why Git is Essential
Git is the industry standard for version control in modern web development, used by virtually every professional development team worldwide. It provides critical capabilities that are essential for maintaining code quality and team collaboration:

# Key Benefits:
* Change Tracking: Complete history of every code modification with the ability to revert to any previous version
* Team Collaboration: Multiple developers can work on the same project simultaneously without conflicts
* Backup and Recovery: Distributed nature ensures code is never lost, with copies stored locally and remotely
* Branching and Merging: Isolated development environments for features and experiments
* Code Integrity: Verification that code hasn't been corrupted or tampered with
* Professional Standard: Expected by clients, collaborators, and the entire web development industry

Without version control, teams face risks of lost work, conflicting changes, and inability to track bugs or revert problematic updates. Git has become as fundamental to web development as code editors themselves.
GitHub Organization Setup

# Organization Configuration
* GitHub Organization named "WingspanRPM"
* Use company email domain for organization account
* All repositories hosted under organization (not individual accounts)
* Professional appearance and centralized management for client work

# Team Structure and Permissions

## Organization Teams:
Owners: Team lead with admin access to all repositories
Developers: Development team with write access

## Access Management:
* New developers join "Developers" team for automatic repository access
* Two-factor authentication recommended for all team members
* Client access is not provided - communication through staging environments and project management tools

# Repository Structure

## Organization Repositories Structure
Each client website will have its own dedicated repository under the Wingspan organization:

    Wingspan Organization
    ├── wingspan-starter-theme (template repository)
    ├── client-alpha-website
    ├── client-beta-website  
    ├── client-gamma-website
    └── ...

## Client Repository Structure:
    client-name-website/
    ├── wp-content/themes/client-theme/
    ├── .github/workflows/
    └── .gitignore

# Branching Strategy

## Simplified Git Flow:
* **main** - Production-ready code
* **develop** - Integration branch for new features
* **feature/*** - Individual features and client work

## Team Workflow:
* Direct commits to develop for small changes
* Feature branches for larger features or client-specific work
* Pull requests required for merging to main
* Code reviews encouraged for quality control

## Branch Protection and Security
* Restrict direct pushes to main branch
* Require pull requests for all changes
* Include administrators in restrictions
* Status checks from GitHub Actions

# Security Best Practices:
* Enable dependency vulnerability alerts
* Set organization base permissions to "None"
* Use repository secrets for deployment credentials
* Regular security updates for dependencies

# Essential .gitignore Configuration
    # WordPress core files
    /wp-admin/
    /wp-includes/
    /xmlrpc.php
    
    # Configuration files
    wp-config.php
    .htaccess

    # Uploads and cache
    /wp-content/uploads/
    ***
    
    /wp-content/cache/
    /wp-content/w3tc-config/
    
    # Plugins (not tracked)
    /wp-content/plugins/
    
    # Node modules and build files
    node_modules/
    /wp-content/themes/*/dist/
    /wp-content/themes/*/node_modules/
    *.log
    
    # Vite build files
    /wp-content/themes/*/dist/
    .vite/
    
    # Environment files
    .env
    .env.local