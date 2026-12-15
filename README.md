

# 🚀 GitHub Actions – DevOps Automation & CI

<p align="center">
  <img src="https://skillicons.dev/icons?i=githubactions,python,bash,linux,ubuntu,git,github" alt="Technology Stack" />
</p>

<p align="center">
  <img src="https://github.com/HiruniNisansala0122/github-actions-demo/actions/workflows/main.yml/badge.svg" alt="Bash Automation" />
  <img src="https://github.com/HiruniNisansala0122/github-actions-demo/actions/workflows/python-ci.yml/badge.svg" alt="Python CI" />
</p>

---

## 📖 Project Overview

This repository demonstrates practical DevOps automation
and Continuous Integration (CI) using GitHub Actions.

It contains two hands-on projects that demonstrate Bash
script automation and automated Python unit testing
using GitHub-hosted Ubuntu runners.

The main objective is to understand how automated
workflows improve software quality and development
efficiency.

---

## 🎯 Project Objectives

- Understand GitHub Actions fundamentals.
- Automate Bash script execution.
- Implement Continuous Integration (CI).
- Perform automated Python unit testing.
- Understand YAML workflow configuration.
- Monitor workflow execution and results.
- Integrate software testing into the development process.

---

## 💻 Technology Stack

| Technology | Purpose |
|------------|---------|
| GitHub Actions | Workflow automation |
| Python 3.12 | Application development |
| Bash | Shell scripting |
| Ubuntu Linux | Workflow execution environment |
| YAML | Workflow configuration |
| unittest | Automated unit testing |
| Git | Version control |
| GitHub | Source code hosting |

---

## 🏗️ CI Workflow Architecture

```mermaid
flowchart TD
    A[Push or Pull Request to Main] --> B[GitHub Actions]
    B --> C[Bash Automation]
    B --> D[Python CI]
    C --> E[Execute Bash Script]
    D --> F[Set Up Python 3.12]
    F --> G[Run Unit Tests]
    E --> H[Workflow Results]
    G --> H
    H --> I[Success or Failure]
```

---

# 📌 Project 01 – Bash Automation

## Overview

This project demonstrates how to automatically execute
a Bash script using GitHub Actions.

The workflow is triggered whenever code is pushed to
the main branch or a pull request targets the main branch.

### Features

- Automated Bash script execution.
- GitHub-hosted Ubuntu runner.
- Push and pull request triggers.
- Automated workflow monitoring.

### Bash Script

**File:** `hello.sh`

```bash
#!/bin/bash

echo "Welcome to GitHub Actions Demo!"
echo "DevOps Project is running successfully."
echo "GitHub Actions automation test completed!"
```

### Expected Output

```text
Welcome to GitHub Actions Demo!
DevOps Project is running successfully.
GitHub Actions automation test completed!
```

### Workflow Configuration

| Property | Value |
|----------|-------|
| Workflow | GitHub Actions Demo |
| Configuration | main.yml |
| Runner | ubuntu-latest |
| Trigger | Push and Pull Request to main |
| Execution | bash hello.sh |

[View Bash Workflow](.github/workflows/main.yml)

---

# 📌 Project 02 – Python Continuous Integration

## Overview

This project demonstrates Continuous Integration
using Python and GitHub Actions.

Automated unit tests are executed whenever code is
pushed or a pull request is created or updated.

### Features

- Python application development.
- Automated unit testing.
- Python environment configuration.
- Continuous Integration pipeline.
- Automated test result reporting.

### Python Application

**File:** `app.py`

The application contains 
