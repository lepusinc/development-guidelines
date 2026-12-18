# LEPUS Development Guidelines

[![version](https://img.shields.io/github/v/release/lepusinc/development-guidelines?label=version)](https://github.com/lepusinc/development-guidelines/releases/latest) [![CI](https://github.com/lepusinc/development-guidelines/actions/workflows/ci.yml/badge.svg)](https://github.com/lepusinc/development-guidelines/actions/workflows/ci.yml)

🇺🇸 **English** | 🇯🇵 [Japanese](README.ja.md)

This repository contains the **development guidelines and best practices** of the Lepus Engineering Team.  
It defines our principles for code review, pull requests, testing, and collaboration.

---

## 📖 Documentation Index

- [Review Policy](docs/en/REVIEW_POLICY.md)
  - [PR Size Guidelines](docs/en/REVIEW_POLICY.md#pr-size-guidelines)
  - [Review Mindset](docs/en/REVIEW_POLICY.md#-review-mindset)
  - [Quick Checklist](docs/en/REVIEW_POLICY.md#-quick-checklist)
  - [Level Decision Guide](docs/en/REVIEW_POLICY.md#-level-decision-guide)
  - [RACI Matrix](docs/en/REVIEW_POLICY.md#-raci-matrix)
- [Issue Guidelines](docs/en/ISSUE.md)
- [Pull Request Guidelines](docs/en/PULL_REQUEST.md)
- [Git Workflow Guidelines](docs/en/GIT_WORKFLOW.md)
- [Third-Party Package Selection Guidelines](docs/en/DEPENDENCIES_GUIDELINES.md)
  - [Objectives](docs/en/DEPENDENCIES_GUIDELINES.md#objectives)
  - [Trustworthiness](docs/en/DEPENDENCIES_GUIDELINES.md#1-trustworthiness-popularity--ecosystem-trust)
  - [Security & Compliance](docs/en/DEPENDENCIES_GUIDELINES.md#2-security--compliance)
  - [Code Quality](docs/en/DEPENDENCIES_GUIDELINES.md#3-code-quality)
  - [Project Sustainability](docs/en/DEPENDENCIES_GUIDELINES.md#4-project-sustainability)
  - [License Compliance](docs/en/DEPENDENCIES_GUIDELINES.md#5-license-compliance)
  - [Evaluation Process](docs/en/DEPENDENCIES_GUIDELINES.md#6-evaluation-process)
  - [Ongoing Review](docs/en/DEPENDENCIES_GUIDELINES.md#7-ongoing-review)
  - [Exception Rules](docs/en/DEPENDENCIES_GUIDELINES.md#8-exception-rules)
- [Domain Model (Entities)](docs/en/DOMAIN_MODEL.md)
- [Domain Logic (Load, Process, Save)](docs/en/DOMAIN_LOGIC.md)
- [Repository](docs/en/REPOSITORY.md)
- [Class Design](docs/en/CLASS_DESIGN.md)
- [Concurrency Control](docs/en/CONCURRENCY.md)
- [Frontend Script](docs/en/FRONTEND_SCRIPT.md)

### Pull request templates

Pull request templates are maintained in lepusinc/.github to ensure consistency across all repositories.

- <https://github.com/lepusinc/.github/tree/main/.github/PULL_REQUEST_TEMPLATE>

### Testing Guidelines

- [Testing Guidelines](docs/en/testing/README.md)
  - [Unit Test](docs/en/testing/UNIT_TEST.md)
  - [Feature Test](docs/en/testing/FEATURE_TEST.md)
  - [E2E Test](docs/en/testing/E2E_TEST.md)
  - [Validation Testing](docs/en/testing/VALIDATION.md)
  - [Authorization Testing](docs/en/testing/AUTHORIZATION.md)

### Framework-specific Guidelines

- [Laravel Guidelines](docs/en/laravel/README.md)
  - [Migration](docs/en/laravel/MIGRATION.md)
  - [Exception Handling / Logging](docs/en/laravel/EXCEPTION_HANDLING.md)
  - [Eloquent Model](docs/en/laravel/ELOQUENT.md)
  - [Routing](docs/en/laravel/ROUTING.md)
  - [Authorization](docs/en/laravel/AUTHORIZATION.md)
  - [Service](docs/en/laravel/SERVICE.md)
  - [View (Display)](docs/en/laravel/VIEW.md)
  - [Package Development](docs/en/laravel/PACKAGE.md)

---

## 🏗️ Scope

These guidelines cover:

- Code review responsibilities and principles
- Pull Request templates and workflows
- Testing and evidence requirements
- Communication mindset for effective collaboration

---

## 📂 Directory Structure

```text
.
├── docs/
│   ├── en/               # English documentation
│   └── ja/               # Japanese documentation
├── LICENSE               # Repository license
├── README.md             # This file
└── README.ja.md          # Japanese README
```

---

## 🤝 Contribution

Suggestions for improvement are always welcome.  
Please open a Pull Request against the `main` branch.

⚠️ **Note:** External contributions (PRs from outside the Lepus Group) are **not accepted**.  
For details, see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 📜 License

This repository is licensed under the [MIT License](LICENSE).

---

© Lepus Group – Engineering Team
