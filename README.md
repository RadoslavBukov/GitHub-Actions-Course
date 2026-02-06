# GitHub Actions - The Complete Guide

A comprehensive course repository covering GitHub Actions from fundamentals to advanced topics. This course teaches you how to automate workflows, run tests, build applications, and deploy to production using GitHub Actions.

## 📚 Course Overview

This repository contains practical examples and projects for the "GitHub Actions - The Complete Guide" course. Each module includes starting projects for hands-on practice and finished projects with complete solutions.

## 🎯 What You'll Learn

- **GitHub Actions Fundamentals** - Create your first workflow and understand the basics
- **Workflow Events & Triggers** - Automate workflows based on repository events
- **Artifacts & Outputs** - Build and pass data between workflow jobs
- **Environment Variables & Secrets** - Manage configuration and sensitive data securely
- **Execution Flow Control** - Master job dependencies and conditional execution
- **Docker & Containers** - Use Docker to containerize applications in workflows
- **Custom Actions** - Build reusable custom actions for your workflows
- **Security Best Practices** - Implement secure workflows and handle permissions properly

## 📁 Repository Structure

```
Code/
├── 02 Basics/                          # Getting started with GitHub Actions
│   ├── 01 First Workflow/              # Your first workflow setup
│   ├── 02 Starting Project/            # Basic workflow project
│   ├── 03 Finished Project/            # Completed basic example
│   ├── 04 Practice Project (Start)/    # Practice exercises
│   └── 05 Practice Project (Finished)/ # Solution to practice exercises
├── 03 Events/                          # Repository and webhook events
│   ├── 01 Starting Project/
│   └── 02 Finished Project/
├── 04 Artifacts & Outputs/             # Working with artifacts and outputs
│   ├── 01 Starting Project/
│   ├── 02 Extra Files/
│   └── 03 Finished Project/
├── 05 Environment Variables & Secrets/ # Configuration and secrets management
│   ├── 01 Starting Project/            # Node.js with Playwright tests
│   └── 02 Finished Project/
├── 06 Execution Flow/                  # Job dependencies and workflow control
│   ├── 01 Starting Project/
│   └── 02 Finished Project/
├── 07 Containers/                      # Docker integration with GitHub Actions
│   ├── 01 Starting Project/
│   └── 02 Finished Project/
├── 08 Custom Actions/                  # Building reusable custom actions
│   ├── 01 Starting Project/
│   ├── 02 Docker Code/
│   └── 03 Finished Project/
├── 09 Security/                        # Security best practices
│   ├── 01 Starting Project/
│   └── 02 Finished Project/
└── ZZ Git & GitHub Refresher/         # Git and GitHub basics review
    ├── 01 Starting Project/
    ├── 02 Updated Project/
    ├── 03 Extra Files/
    ├── 04 Updated Files/
    └── 05 Finished/

Slides/  # Course presentation materials
```

## 🚀 Getting Started

### Prerequisites
- Git and GitHub account
- Basic understanding of terminal/command line
- Node.js and npm (for JavaScript-based projects)
- Docker (for container-related modules)
- Text editor or IDE (e.g., VS Code)

### Exploring the Course

1. **Start with Basics** - Begin in the `02 Basics` folder to understand workflow structure
2. **Follow the Pattern** - Each module follows a "Starting Project" → "Finished Project" format
   - Use "Starting Project" for hands-on practice
   - Reference "Finished Project" to see complete solutions
3. **Read Workflows** - Check the `.github/workflows/` directory to see how workflows are configured

### Example Workflow

The projects use modern web technologies:
- **Framework**: React with Vite
- **Testing**: Vitest for JavaScript tests
- **Backend**: Node.js with Express (some modules)
- **E2E Testing**: Playwright (for integration tests)

## 📖 Module Descriptions

### Module 02: Basics
Introduction to GitHub Actions workflows, jobs, and steps. Create your first automated workflow and understand core concepts.

### Module 03: Events
Learn about different trigger events (push, pull_request, schedule, manual dispatch, etc.) and how to configure workflows to run based on repository activity.

### Module 04: Artifacts & Outputs
Discover how to generate artifacts during workflow execution, store build outputs, and pass data between jobs using outputs.

### Module 05: Environment Variables & Secrets
Master configuration management by using environment variables and GitHub secrets to store sensitive information like API keys and credentials.

### Module 06: Execution Flow
Control workflow execution with job dependencies, conditional steps, and matrix strategies. Learn to optimize job execution flow.

### Module 07: Containers
Integrate Docker with GitHub Actions to containerize applications and use pre-built container images in your workflows.

### Module 08: Custom Actions
Build reusable custom actions to share workflow logic across repositories and create actions that solve your specific automation needs.

### Module 09: Security
Implement security best practices including permission management, secure secret handling, and workflow security considerations.

### ZZ: Git & GitHub Refresher
Review essential Git and GitHub concepts before diving into actions and workflows.

## 🔧 Workflow Features Covered

- ✅ Workflow syntax and structure (`.yml`)
- ✅ Jobs, steps, and actions
- ✅ Event triggers (push, pull_request, schedule, workflow_dispatch)
- ✅ Matrix builds and parallel execution
- ✅ Conditional execution and status checks
- ✅ Caching dependencies
- ✅ Artifacts and outputs
- ✅ Environment variables and secrets
- ✅ Docker container jobs
- ✅ Custom action development
- ✅ Permissions and security

## 📚 Technologies Used

- **GitHub Actions** - CI/CD platform
- **Node.js** - JavaScript runtime
- **React** - UI library
- **Vite** - Build tool
- **Vitest** - Testing framework
- **Playwright** - E2E testing
- **Docker** - Containerization
- **Express.js** - Web framework (backend modules)

## 📝 How to Use This Repository

1. **For Learning**: Work through each module in order, starting with "Starting Project" folders
2. **For Reference**: Use "Finished Project" folders as solutions and reference implementations
3. **For Practice**: Complete practice projects in Module 02 before moving forward
4. **For Experimentation**: Fork individual projects and modify workflows to test your understanding

## 💡 Tips for Success

- Create a GitHub repository to practice with real workflows
- Test workflows on actual repository events
- Review GitHub Actions documentation: https://docs.github.com/en/actions
- Check workflow execution logs in the Actions tab of your repository
- Use `act` tool locally to test workflows before pushing: https://github.com/nektos/act

## 📖 Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Actions Marketplace](https://github.com/marketplace?type=actions)
- [Workflow Syntax Reference](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [GitHub Actions Best Practices](https://docs.github.com/en/actions/guides)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**Happy Learning!** 🎉 Start with the Basics module and progress through each section to master GitHub Actions.
