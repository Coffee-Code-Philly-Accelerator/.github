# .github Repository

This repository contains organization-wide default files, templates, workflows, and governance documentation for the **Coffee Code Philly Accelerator** GitHub organization.

## 📋 What's Here

This repository serves as the central configuration and documentation hub for all Coffee Code Philly projects.

### Community Health Files

Located in `.github/`, these files provide defaults for all repositories in the organization:

- **[CODE_OF_CONDUCT.md](.github/CODE_OF_CONDUCT.md)** - Our community standards and enforcement
- **[CONTRIBUTING.md](.github/CONTRIBUTING.md)** - How to contribute to our projects
- **[SECURITY.md](.github/SECURITY.md)** - Security policy and vulnerability reporting
- **[SUPPORT.md](.github/SUPPORT.md)** - Where to get help and support
- **[GOVERNANCE.md](.github/GOVERNANCE.md)** - Organization structure and decision-making
- **[CODEOWNERS](.github/CODEOWNERS)** - Code ownership and review assignments

### Templates

**Issue Templates** (`.github/ISSUE_TEMPLATE/`):
- [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) - Report bugs
- [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md) - Suggest features
- [Documentation](.github/ISSUE_TEMPLATE/documentation.md) - Improve docs
- [Config](.github/ISSUE_TEMPLATE/config.yml) - Template chooser configuration

**Pull Request Template**:
- [Pull Request Template](.github/pull_request_template.md) - Standard PR format

### GitHub Actions Workflows

Located in `.github/workflows/`, these provide reusable CI/CD pipelines:

- **[ci-python.yml](.github/workflows/ci-python.yml)** - Python testing and linting
- **[ci-node.yml](.github/workflows/ci-node.yml)** - Node.js testing and linting
- **[security-scan.yml](.github/workflows/security-scan.yml)** - Security scanning and analysis
- **[label-sync.yml](.github/workflows/label-sync.yml)** - Synchronize issue labels
- **[welcome.yml](.github/workflows/welcome.yml)** - Welcome first-time contributors

### Documentation

Comprehensive guides for contributors and maintainers:

**For Contributors**:
- [Getting Started](docs/getting-started.md) - Your first contribution
- [Development Setup](docs/development-setup.md) - Setting up your environment
- [Code Review Process](docs/review-process.md) - How code review works
- [FAQ](docs/faq.md) - Frequently asked questions

**For Maintainers**:
- [Maintainer Onboarding](docs/maintainers/onboarding.md) - New maintainer guide
- [Release Process](docs/maintainers/release-process.md) - How to release
- [Security Response](docs/maintainers/security-response.md) - Handling security issues

**Technical**:
- [Architecture Overview](docs/architecture.md) - System architecture and tech stack

### Organization Profile

Located in `profile/`:
- [README.md](profile/README.md) - Public organization profile page

---

## 🚀 Quick Start

### For New Contributors

1. **Read** the [Code of Conduct](.github/CODE_OF_CONDUCT.md)
2. **Review** the [Contributing Guidelines](.github/CONTRIBUTING.md)
3. **Follow** the [Getting Started Guide](docs/getting-started.md)
4. **Find** an issue labeled [`good-first-issue`](https://github.com/search?q=org%3ACoffee-Code-Philly-Accelerator+label%3Agood-first-issue+state%3Aopen&type=issues)
5. **Join** our community at [phillycodes.rsvp](https://phillycodes.rsvp)

### For Maintainers

1. **Read** the [Governance Document](.github/GOVERNANCE.md)
2. **Review** the [Maintainer Onboarding](docs/maintainers/onboarding.md)
3. **Understand** the [Release Process](docs/maintainers/release-process.md)
4. **Know** the [Security Response](docs/maintainers/security-response.md) procedures

---

## 📁 Repository Structure

```
.github/
├── .github/                    # Community health files
│   ├── CODE_OF_CONDUCT.md
│   ├── CONTRIBUTING.md
│   ├── GOVERNANCE.md
│   ├── SECURITY.md
│   ├── SUPPORT.md
│   ├── CODEOWNERS
│   ├── labels.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── feature_request.md
│   │   ├── documentation.md
│   │   └── config.yml
│   ├── pull_request_template.md
│   └── workflows/
│       ├── ci-python.yml
│       ├── ci-node.yml
│       ├── security-scan.yml
│       ├── label-sync.yml
│       └── welcome.yml
├── docs/                       # Documentation
│   ├── getting-started.md
│   ├── development-setup.md
│   ├── review-process.md
│   ├── architecture.md
│   ├── faq.md
│   └── maintainers/
│       ├── onboarding.md
│       ├── release-process.md
│       └── security-response.md
├── profile/                    # Organization profile
│   └── README.md
└── README.md                   # This file
```

---

## 🎯 How This Works

### Organization Defaults

Files in the `.github/.github/` directory serve as **organization-wide defaults**:

- If a repository doesn't have its own `CONTRIBUTING.md`, the one from this repo is used
- Same applies for all community health files
- Issue and PR templates are inherited by all repos
- Workflows can be referenced from other repositories

### Repository-Specific Overrides

Individual repositories can override these defaults by:
- Creating their own versions of these files
- Customizing templates for specific needs
- Adding repository-specific documentation

---

## 🔄 Maintaining This Repository

### Updating Community Files

When updating community health files:

1. Open a PR with proposed changes
2. Discuss with maintainers and community
3. Get approval from organization owners
4. Merge and changes take effect organization-wide

### Adding New Templates

To add a new issue or PR template:

1. Create the template file in the appropriate directory
2. Update this README
3. Test with a sample issue/PR
4. Announce to maintainers

### Updating Workflows

When modifying GitHub Actions workflows:

1. Test in a feature branch first
2. Verify it works with actual repositories
3. Review for security implications
4. Document any changes in commit message

### Updating Documentation

Keep documentation current:

1. Review quarterly for accuracy
2. Update based on community feedback
3. Add examples and clarifications as needed
4. Ensure consistency across all docs

---

## 🤝 Contributing to This Repository

### Who Can Contribute

- **Everyone** can suggest improvements via issues
- **Maintainers** can submit PRs
- **Organization Owners** approve governance changes

### What to Contribute

**Encouraged**:
- Improving clarity of documentation
- Fixing typos and broken links
- Adding helpful examples
- Updating outdated information
- Suggesting new templates or workflows

**Requires Discussion**:
- Changing governance structure
- Modifying Code of Conduct
- Changing security policies
- Adding required workflows

### How to Contribute

1. Open an issue to discuss larger changes
2. Fork this repository
3. Create a branch: `git checkout -b improve-docs`
4. Make your changes
5. Submit a PR following the template
6. Tag relevant maintainers for review

---

## 📊 Impact

These defaults affect **all repositories** in the Coffee Code Philly Accelerator organization:

### Active Repositories (4)
- [phillycodes.rsvp](https://github.com/Coffee-Code-Philly-Accelerator/phillycodes.rsvp)
- [cafeandcowork](https://github.com/Coffee-Code-Philly-Accelerator/cafeandcowork)
- [CCP-Digital-Marketing](https://github.com/Coffee-Code-Philly-Accelerator/CCP-Digital-Marketing)
- [codecoffee-infrastructure](https://github.com/Coffee-Code-Philly-Accelerator/codecoffee-infrastructure)

### All Repositories (8 total)
Every repository benefits from these defaults unless they provide their own overrides.

---

## 🔐 Security

This repository contains organization governance and configuration:

- No secrets or credentials are stored here
- All content is public
- Security policies are documented in [SECURITY.md](.github/SECURITY.md)
- Report security concerns to coffeecodephl@gmail.com

---

## 📚 Additional Resources

### Internal Links
- [Organization Profile](https://github.com/Coffee-Code-Philly-Accelerator)
- [All Repositories](https://github.com/orgs/Coffee-Code-Philly-Accelerator/repositories)
- [GitHub Discussions](https://github.com/orgs/Coffee-Code-Philly-Accelerator/discussions)

### External Links
- [Community Website](https://phillycodes.rsvp)
- [Email Us](mailto:coffeecodephl@gmail.com)

### GitHub Documentation
- [About .github repositories](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [Issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests)
- [GitHub Actions](https://docs.github.com/en/actions)

---

## 📞 Questions or Feedback?

- **General Questions**: Open an issue or discussion
- **Governance**: Email coffeecodephl@gmail.com
- **Security**: Follow [Security Policy](.github/SECURITY.md)
- **Community**: Join us on [phillycodes.rsvp](https://phillycodes.rsvp)

---

## 📜 License

Documentation and configuration files in this repository are available under the [MIT License](LICENSE).

Individual project repositories may use different licenses - check each repository's LICENSE file.

---

## 🙏 Acknowledgments

This repository structure and documentation is inspired by best practices from:
- GitHub's own .github repositories
- Large open source organizations
- Community feedback and contributions

**Thank you to all contributors who help maintain and improve our community standards!** ☕️

---

<div align="center">

**Built with ☕ in Philadelphia**

[Join Us](https://phillycodes.rsvp) • [Contribute](.github/CONTRIBUTING.md) • [Get Support](.github/SUPPORT.md)

*Coffee Code Philly Accelerator*

</div>
