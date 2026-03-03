# Continuous Integration / Deployment in Practice

---

## Contents

- Agile and DevOps
- CI/CD and the importance of automation
- CI/CD in practice

---

## Before Agile: Predictive Planning

- Requirements frozen upfront
- Plan → Build → Long delay → Deploy
- Yearly "heroic" development efforts to deploy big and complex releases

---

## The Agile Manifesto's First Principle

> Our highest priority is to satisfy the customer through early and continuous delivery of valuable software.

This means **adaptive planning**:
- **Valuable**: Meets the customer's expectations and improves the product
- **Continuous**: Deliver small feature increments often throughout the life of the product

---

## DevOps

DevOps integrates software development and operations to improve collaboration and automate processes, aiming to build, test, and release software faster and more reliably.

- Increase transparency, trust and collaboration within a team
- Increase time spent on solving new problems
- Provide feedback to team members to avoid mistakes
- Allow teams to continuously learn and improve

---

## Automation

Automated workflows running from version-controlled codebases are the technical foundation of modern DevOps.

- Automate **build, tests and deployment** to dev, stage, prod
- Automate **infrastructure provisioning** and database migrations
- Automate **documentation generation** and everything else

**The rule: "If it hurts, do it more often!"**

---

## Continuous Integration — A Must-Have for Efficient Teams

- Developers can pull the main branch with confidence
- Protect the main branch at all costs — any commit on main should be deployable to production at any time
- Developers integrate changes into the main branch frequently
- Automated checks run for every change
- Changes should be kept small to lower risk and reduce debugging complexity

---

## A Good CI Pipeline

- Runs in "minutes" so developers don't have enough time to "switch context"
- Runs unit tests and code quality/formatting checks (linting)
- Displays results in a clear UI that allows peer review
- Tools: GitHub Actions, GitLab CI, Jenkins, CircleCI, and many more

---

## CI/CD In Practice: How It Works

- The workflow is triggered by a **git event** (push, pull request)
- The workflow executes on a **virtual machine** (Linux, macOS, Windows) or inside a Docker container
- Example: A GitHub Actions workflow that runs unit tests and measures code coverage of a Lambda function inside a simulated Lambda environment

---

## Continuous Deployment

- Automate deployment to production and production-like test environments of small incremental changes
- Deploy from main branch (or release branch) to a desired environment (dev, qa, prod)
- Not every change to main is deployed, but main should always be deployable — this is **continuous delivery**
- CD may include more expensive tests: automated acceptance tests, load testing, etc.

---

## Self-Hosted vs Provider-Hosted Runners

**Self-hosted runners:**
- Run inside your VPC with access to internal resources
- Run on a machine you control and can customize
- You pay for the infrastructure

**Provider-hosted runners:**
- Run in the provider's infrastructure, need permissions to modify your cloud resources
- Run on a standardized environment controlled by the provider
- Billed by the provider

---

## Benefits of CI/CD

- **Reduce deployment risk**: Small changes mean easy rollback in case of fire
- **Sense of progress**: Requires definition of done, like "ready for deployment to production"
- **User feedback**: Users know what they want once they can use it

---

## Don't Forget About Infrastructure

- Historically CI/CD has been associated with application development
- With modern tooling and movements like **GitOps**, CI/CD practices also apply to infrastructure provisioning
- **Infrastructure as Code (IaC)**, Git and CI/CD to test, integrate and deploy cloud-native infrastructure
- Git repository containing IaC is the only source of truth for how each environment is provisioned

---

## Example 1: Mobile App CI/CD (Flutter)

**Tenure Health** — Building and deploying a cross-platform mobile app using GitHub Actions

- Flutter is a big dependency — use community GitHub Actions from the marketplace to install it
- Demonstrates real-world mobile CI/CD pipeline

---

## Pull Request Workflow

For PRs, we only test and lint (no build/deploy needed):

- Triggered when a PR is modified or main branch is updated
- Run tests on Linux (cheaper)
- Install and cache Flutter
- Set environment variables
- Check for code formatting issues
- Run tests
- Upload test coverage results to Codecov

---

## Building and Signing the App

- Manually building, signing, and uploading to Apple TestFlight or Google Play Console is tedious
- **Fastlane**: An automation tool for iOS and Android apps — build and deploy from CI/CD
- Fastlane handles: Apple developer credentials, keychain setup, code signing certificates, Flutter build, and upload to TestFlight or Firebase App Distribution

---

## Deployment Workflow

- Triggered when a version tag is pushed
- Runs tests first, then builds and deploys on Linux (Android) and macOS (iOS)
- Parses tag name to extract environment (dev, stage, prod), version and build number
- Runs Fastlane to build, sign and upload the app
- Sends a message to the team's Slack channel on completion

---

## The Workflow in Action

- Success! Build is available for iOS testers who are automatically notified
- **Side note — UI Tests**: Can use Firebase Test Lab to run app on a wide range of devices and OS versions, returning video, performance metrics, and test logs

---

## Example 2: Containerized App on AWS

**Legacy Windows .NET desktop application** being migrated to Linux containers on AWS ECS

- Team uses very little automation: no linting, tests not run in months, hard to know what's deployed where
- Team uses Git Flow (not ideal for Continuous Integration)
- Company restrictions: BitBucket, Jenkins, SonarQube

---

## Git Flow vs Trunk-Based Development

- Git Flow uses long-lived feature branches — not ideal for continuous integration
- Trunk-based development encourages frequent merges to main
- Moving from Git Flow to trunk-based development is a big cultural change

---

## Bringing Improvements to the Pipelines

- Pull request diff analysis with SonarQube
- BitBucket build status reporting
- SonarQube analysis reports for code quality visibility

---

## A Long Journey Ahead

- Moving from Git Flow to trunk-based development takes time
- The company has a long way to go in development culture:
  - High tech debt
  - Poor testing culture
  - Poor code quality
  - Too many manual steps
  - Long build times
- **Continuous Integration is not just about tooling — it also means implementing DevOps best practices and culture**

---

## Exercise

1. Fork the React.js demo counter-app into your personal GitHub account
2. Configure your repo for GitHub Pages (Settings → Pages → select gh-pages branch)
3. Create a `.github/workflows/deploy.yml` GitHub Action workflow
4. Complete the workflow to: run on every push, use Ubuntu runner, checkout code, install Node.js, install NPM packages, build the project, deploy to GitHub Pages
5. Commit and iterate until all steps pass
6. Make a visible change to the app and verify it automatically deploys
