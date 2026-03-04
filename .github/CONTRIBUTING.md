# Contributing to Coffee Code Philly Accelerator

Thank you for your interest in contributing to our community! We're excited to have you here. This document provides guidelines for contributing to any repository in the Coffee-Code-Philly-Accelerator organization.

## Table of Contents

- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Workflow](#development-workflow)
- [Code Style Guidelines](#code-style-guidelines)
- [Testing Requirements](#testing-requirements)
- [Pull Request Process](#pull-request-process)
- [Community Guidelines](#community-guidelines)

## Getting Started

1. **Join Our Community**
   - Visit [phillycodes.rsvp](https://phillycodes.rsvp) to learn about upcoming events
   - Join our Discord/Slack (check SUPPORT.md for links)
   - Attend a Coffee & Code session to meet the community

2. **Find an Issue to Work On**
   - Browse issues labeled `good-first-issue` for beginner-friendly tasks
   - Look for `help-wanted` labels for issues that need contributors
   - Comment on an issue to express interest before starting work

3. **Set Up Your Development Environment**
   - Fork the repository you want to contribute to
   - Clone your fork locally
   - Follow repository-specific setup instructions in the README

## How to Contribute

### Reporting Bugs

When filing a bug report, please include:
- A clear, descriptive title
- Steps to reproduce the issue
- Expected vs actual behavior
- Screenshots or error messages if applicable
- Your environment (OS, browser, version, etc.)

### Suggesting Features

We love new ideas! When proposing a feature:
- Check if it's already been suggested in existing issues
- Clearly describe the problem you're trying to solve
- Explain your proposed solution
- Consider potential alternatives
- Be open to feedback and discussion

### Improving Documentation

Documentation improvements are always welcome:
- Fix typos or clarify existing docs
- Add examples or tutorials
- Update outdated information
- Translate documentation to other languages

## Development Workflow

1. **Fork and Clone**
   ```bash
   # Fork the repo on GitHub, then:
   git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
   cd REPO-NAME
   git remote add upstream https://github.com/Coffee-Code-Philly-Accelerator/REPO-NAME.git
   ```

2. **Create a Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/bug-description
   ```

   Branch naming conventions:
   - `feature/` - New features
   - `fix/` - Bug fixes
   - `docs/` - Documentation updates
   - `refactor/` - Code refactoring
   - `test/` - Test additions or changes

3. **Make Your Changes**
   - Write clear, concise commit messages
   - Keep commits focused and atomic
   - Test your changes locally

4. **Stay Up to Date**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

5. **Push to Your Fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Open a Pull Request**
   - Go to the original repository on GitHub
   - Click "New Pull Request"
   - Select your fork and branch
   - Fill out the PR template completely

## Code Style Guidelines

### General Principles
- Write clear, self-documenting code
- Follow the existing code style in the project
- Keep functions small and focused
- Use meaningful variable and function names
- Comment complex logic, not obvious code

### Language-Specific Guidelines

**Python:**
- Follow [PEP 8](https://pep8.org/) style guide
- Use `black` for formatting
- Use `ruff` or `flake8` for linting
- Add type hints where appropriate
- Maximum line length: 88 characters (Black default)

**JavaScript/TypeScript:**
- Use ESLint with project configuration
- Prefer `const` over `let`, avoid `var`
- Use meaningful variable names
- Add JSDoc comments for functions
- Use async/await over promises when possible

**HTML/CSS:**
- Use semantic HTML5 elements
- Follow BEM naming convention for CSS classes
- Ensure accessibility (ARIA labels, alt text, etc.)
- Write mobile-first, responsive styles

## Testing Requirements

- **All new features must include tests**
- **Bug fixes should include regression tests**
- Aim for meaningful test coverage, not just high percentages
- Run the full test suite before submitting a PR

### Running Tests

```bash
# Python
pytest

# Node.js
npm test

# Check coverage
npm run coverage
```

## Pull Request Process

1. **Before Submitting**
   - [ ] Code follows style guidelines
   - [ ] All tests pass locally
   - [ ] New tests added for new functionality
   - [ ] Documentation updated if needed
   - [ ] Commits are clear and well-organized
   - [ ] Branch is up to date with main

2. **PR Requirements**
   - Fill out the entire PR template
   - Link related issues (use "Fixes #123" or "Relates to #456")
   - Add screenshots for UI changes
   - Request review from maintainers
   - Respond to review feedback promptly

3. **Review Process**
   - At least one approving review required
   - All CI checks must pass
   - All conversations must be resolved
   - Maintainers may request changes or ask questions

4. **After Approval**
   - A maintainer will merge your PR
   - Delete your feature branch
   - Celebrate your contribution! 🎉

## Community Guidelines

### Communication

- Be respectful and constructive in all interactions
- Assume positive intent
- Provide helpful, actionable feedback
- Ask questions when you're unsure
- Help others when you can

### Time Expectations

- We're a community of volunteers
- Maintainers will review PRs as time allows
- Don't expect immediate responses
- Be patient and understanding

### Recognition

- All contributors are recognized in our community
- Significant contributions may lead to maintainer status
- We celebrate all contributions, big and small

## Questions?

- Check our [FAQ](docs/faq.md)
- Ask in our community channels (see SUPPORT.md)
- Open a discussion on GitHub
- Email us at coffeecodephl@gmail.com

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (typically MIT).

---

**Thank you for making Coffee Code Philly better!** ☕️
