# GH-900: GitHub Foundations Certification

> **Certification:** GH-900 GitHub Foundations  
> **Audience:** Developers, IT Professionals, System Administrators, DevOps Engineers, Project Managers, Security Teams, and anyone using GitHub for collaboration.  
> **Official Source:** Microsoft Learn GitHub Foundations Learning Paths and Study Guide. 【1-797053】【2-9c8656】

---

# Overview

The **GH-900 GitHub Foundations** certification validates foundational knowledge of GitHub, Git, collaboration workflows, project management, security, and modern software development practices.

Unlike advanced GitHub certifications focused on administration, automation, or security, GH-900 establishes the baseline understanding required to participate effectively in development projects and collaborate using GitHub.

According to Microsoft Learn, the exam is designed for:

- Developers
- Non-developers
- IT Administrators
- DevOps Engineers
- Solution Architects
- Anyone seeking GitHub proficiency

The certification focuses on real-world GitHub usage rather than deep programming expertise. 【1-797053】【2-9c8656】

---

# Why GH-900 Matters

Modern organizations increasingly use GitHub for:

- Source code management
- Infrastructure as Code (IaC)
- Documentation management
- CI/CD automation
- Security scanning
- Project tracking
- Enterprise collaboration

GitHub has evolved from a code repository into a complete software development platform.

GH-900 demonstrates that you understand how teams collaborate, track work, automate deployments, and secure software using GitHub. 【1-797053】【2-9c8656】

---

# Skills Measured

Microsoft Learn identifies several major exam domains. 【2-9c8656】

## 1. Understand Git and GitHub Basics

Topics include:

- Version control concepts
- Distributed source control
- Git fundamentals
- GitHub fundamentals
- Commits
- Repositories
- Branches
- Forks
- Cloning repositories

### Real-World Scenario

Your company maintains PowerShell automation scripts used to provision Azure resources.

**Without version control:**

- Scripts are overwritten
- Changes are lost
- No audit trail exists
- Multiple administrators create conflicts

**Using GitHub:**

- Every change is tracked
- Previous versions can be restored
- Collaboration becomes structured
- Changes are reviewed before release

---

## 2. Work with GitHub Repositories

Topics include:

- Repository creation
- Cloning repositories
- Branching strategies
- Commits
- Pull Requests
- Tags
- Releases

### Real-World Scenario

An enterprise infrastructure team manages deployment templates for Azure environments.

```text
infrastructure/
├── bicep/
├── terraform/
├── powershell/
└── documentation/
```

Engineers work in separate branches and submit Pull Requests before production deployment.

Benefits include:

- Controlled releases
- Reduced deployment risk
- Auditability
- Collaboration across teams

---

# Git Fundamentals

## Repository

A repository contains:

- Files and folders
- Commit history
- Branches
- Documentation
- Configuration data

### Example

```bash
git clone https://github.com/company/project.git
```

Think of a repository as a shared workspace that contains both the project and its complete history.

---

## Commit

A commit represents a snapshot of changes at a specific point in time.

### Example

```bash
git commit -m "Fix authentication issue"
```

Each commit contains:

- Unique identifier
- Author information
- Timestamp
- Description of changes

### Real-World Scenario

A security administrator updates an authentication policy.

Before:

```yaml
MFA: Disabled
```

After:

```yaml
MFA: Enabled
```

The commit permanently records:

- Who made the change
- When it occurred
- Why it was implemented

---

## Branches

Branches allow teams to work independently without affecting production.

### Common Branches

```text
main
develop
feature/*
hotfix/*
```

### Real-World Scenario

A SaaS application is running in production.

Developers create a new branch:

```text
feature/customer-dashboard
```

Work proceeds independently until development is complete.

The change is then:

1. Submitted through a Pull Request
2. Reviewed
3. Approved
4. Merged into the main branch

---

# Collaboration with GitHub

Collaboration is a major GH-900 exam topic. 【2-9c8656】

## Pull Requests

Pull Requests (PRs) enable peer review before code reaches production.

### Workflow

```text
Feature Branch
      ↓
Pull Request
      ↓
Code Review
      ↓
Approval
      ↓
Merge
```

### Real-World Scenario

An IT Operations team develops automation scripts for Microsoft 365 license assignments.

Before deployment:

- Security validates permissions
- Operations validates functionality
- Infrastructure validates standards

Only approved changes move into production.

---

## Issues

Issues track work and facilitate project management.

### Common Examples

- Bug reports
- Feature requests
- Security findings
- Documentation updates
- Technical debt

### Example

```text
#145
Azure VM deployment fails when subnet exceeds /24
```

Issue details may include:

- Description
- Screenshots
- Assigned engineer
- Priority
- Resolution status

---

## Discussions

GitHub Discussions supports collaboration and knowledge sharing.

Common uses include:

- Product feedback
- Architecture reviews
- Technical questions
- Team collaboration

### Real-World Scenario

A cloud engineering team debates:

> Should we standardize on Terraform or Bicep?

Instead of using email threads, the discussion remains visible and searchable inside GitHub.

---

# Modern Development Practices

Microsoft Learn places significant emphasis on modern development workflows within GitHub. 【1-797053】【2-9c8656】

## GitHub Actions

GitHub Actions automates repetitive tasks and software delivery processes.

### Example Workflow

```yaml
name: Build

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest
```

### Common Uses

- Build automation
- Testing
- Security validation
- Compliance checks
- Deployments

### Real-World Scenario

A company deploys a web application.

```text
Code Commit
     ↓
Build
     ↓
Automated Tests
     ↓
Security Scan
     ↓
Deploy
```

Automation improves consistency, reliability, and speed.

---

## GitHub Codespaces

Codespaces provides cloud-hosted development environments.

### Benefits

- Consistent environments
- Faster onboarding
- Reduced setup time
- Browser-based development

### Real-World Scenario

A new engineer joins the organization.

Traditional onboarding may require:

- Software installation
- SDK configuration
- Dependency troubleshooting

Using Codespaces:

```text
Open Repository
Click Create Codespace
Start Developing
```

Productivity begins within minutes.

---

# Project Management with GitHub

GitHub includes built-in project planning and tracking capabilities.

## Features

- Kanban boards
- Backlogs
- Sprint planning
- Roadmaps

### Example Workflow

| Status | Description |
|----------|-------------|
| Backlog | Work identified |
| Ready | Approved for development |
| In Progress | Actively being worked |
| Testing | Validation and QA |
| Done | Completed and released |

### Real-World Scenario

A product team manages software releases through GitHub Projects, providing visibility to developers, managers, and stakeholders.

---

# Security, Privacy, and Administration

Security fundamentals are an important GH-900 exam area. 【2-9c8656】

## Authentication

GitHub supports:

- Username and password
- Personal Access Tokens (PATs)
- Single Sign-On (SSO)
- Multi-Factor Authentication (MFA)

### Real-World Scenario

An enterprise administrator mandates MFA across GitHub.

Benefits include:

- Reduced account compromise risk
- Improved compliance
- Stronger identity protection

---

## Repository Visibility

### Public Repositories

Visible to everyone.

Best for:

- Open source projects
- Community collaboration
- Public documentation

### Private Repositories

Accessible only to authorized users.

Best for:

- Internal tools
- Proprietary applications
- Corporate source code

---

## Security Features

GitHub provides:

- Dependabot
- Secret Scanning
- Code Scanning
- Vulnerability Alerts

### Real-World Scenario

A developer accidentally commits a cloud API key.

GitHub Secret Scanning detects the secret and generates an alert.

This helps prevent:

- Credential exposure
- Unauthorized access
- Potential security incidents

---

# GitHub Community

GitHub enables organizations to participate in one of the world's largest software communities.

Benefits include:

- Open source contributions
- Knowledge sharing
- Collaboration
- Innovation

### Real-World Scenario

A company needs Terraform modules for Azure deployments.

Instead of building from scratch:

1. Search GitHub
2. Evaluate community projects
3. Contribute improvements
4. Reuse proven solutions

This reduces development time and project costs.

---

# GH-900 Study Strategy

## Phase 1: Learn Git Fundamentals

Master:

- Repository
- Commit
- Clone
- Branch
- Merge
- Fork

---

## Phase 2: Understand Collaboration

Focus on:

- Pull Requests
- Issues
- Reviews
- Discussions

---

## Phase 3: Learn GitHub Platform Features

Study:

- GitHub Actions
- Codespaces
- Projects
- Releases

---

## Phase 4: Learn Security Concepts

Understand:

- Authentication
- MFA
- Repository permissions
- Secret Scanning
- Dependabot

---

# Real-World Corporate Use Case

Imagine you are a System Administrator supporting an enterprise GitHub environment.

Your organization uses GitHub for:

- PowerShell automation
- Azure Infrastructure as Code
- Security baselines
- Documentation
- CI/CD pipelines

Daily responsibilities may include:

1. Managing repositories
2. Reviewing Pull Requests
3. Tracking Issues
4. Monitoring security alerts
5. Supporting GitHub Actions
6. Maintaining access controls

These activities align directly with GH-900 exam objectives.

---

# Exam Readiness Checklist

Before scheduling the GH-900 exam, ensure you can confidently explain:

- What Git is
- What GitHub is
- Difference between Clone and Fork
- What a Commit represents
- Why Branches exist
- Purpose of Pull Requests
- High-level GitHub Actions workflows
- How Issues support project management
- How GitHub Projects organize work
- GitHub security fundamentals
- Benefits of the GitHub ecosystem

---

# Official Microsoft Learn Resources

## Certification Page

- [GitHub Foundations Certification](https://learn.microsoft.com/en-us/credentials/certifications/github-foundations/)

## Official Study Guide

- [Study Guide for Exam GH-900: GitHub Foundations](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-900)

## Learning Paths

### GitHub Foundations Part 1

Focus areas:

- Git fundamentals
- GitHub repositories
- Collaboration

### GitHub Foundations Part 2

Focus areas:

- Projects
- Security
- Modern development practices
- GitHub ecosystem

---

# Sources

| Source | Description |
|----------|-------------|
| Microsoft Learn | GitHub Foundations Certification Overview |
| Microsoft Learn | GH-900 Study Guide |
| Microsoft Learn | GitHub Foundations Learning Paths |

Source References: 【1-797053】【2-9c8656】
