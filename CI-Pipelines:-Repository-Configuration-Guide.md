1. What is a CI Pipeline Repository?
A CI (Continuous Integration) pipeline repository is a centralized location to store configuration files for automating tasks like building, testing, and deploying code. Tools like GitHub Actions, GitLab CI/CD, Jenkins, or Azure DevOps support such configurations.

2. Setting Up a CI Pipeline Repository
Step 1: Create a Repository
Platform: Use GitHub, GitLab, or Azure DevOps.
Naming: Name the repository appropriately, e.g., ci-pipelines.
Structure:
ci-pipelines/
  ├── .github/
  │    └── workflows/      # GitHub Actions workflows
  ├── .gitlab-ci.yml       # GitLab CI/CD configuration
  ├── Jenkinsfile          # Jenkins pipeline file
  ├── azure-pipelines.yml  # Azure DevOps configuration
