# Maintainer Onboarding Guide

Welcome to the Coffee Code Philly maintainer team! This guide will help you get oriented and understand your new responsibilities.

## Congratulations! 🎉

You've been selected as a maintainer based on your contributions, technical expertise, and positive community interactions. We're excited to have you on the team!

---

## What Being a Maintainer Means

### Core Responsibilities

As a maintainer, you're responsible for:

1. **Code Review**: Review and provide feedback on pull requests
2. **Issue Triage**: Label, prioritize, and manage issues
3. **Community Support**: Help contributors and answer questions
4. **Technical Direction**: Guide the project's technical decisions
5. **Code Quality**: Maintain high standards for merged code
6. **Documentation**: Keep docs current and comprehensive
7. **Releases**: Plan and execute releases (where applicable)

### Time Commitment

- **Minimum**: A few hours per week
- **Typical**: 5-10 hours per week
- **Flexible**: Work when you can, communicate when busy

### Authority

You can:
- ✅ Merge pull requests (after approval)
- ✅ Close invalid issues
- ✅ Label and prioritize issues
- ✅ Request changes on PRs
- ✅ Make technical decisions within project scope
- ✅ Mentor new contributors

You cannot (without owner approval):
- ❌ Delete the repository
- ❌ Change organization settings
- ❌ Remove other maintainers
- ❌ Make breaking changes without consensus

---

## Getting Set Up

### 1. Access and Permissions

Verify you have:
- [ ] Write access to your repository
- [ ] Added to `@Coffee-Code-Philly-Accelerator/core-maintainers` team
- [ ] Access to maintainer channels (Discord/Slack)
- [ ] Email on the maintainer list

### 2. GitHub Settings

Configure your GitHub account:

**Notifications**:
- Watch your repository for all activity
- Enable email notifications for mentions
- Set up mobile notifications (optional but helpful)

**Saved Replies** (optional but useful):
```markdown
# Welcome First-Time Contributor
Thanks for your first contribution! A maintainer will review shortly.

# Request Changes
Thanks for the PR! I've requested some changes. Let me know if you have questions.

# Approve and Merge
Looks great! Thanks for your contribution.
```

### 3. Local Development

Set up your local environment:

```bash
# Clone with SSH (not HTTPS)
git clone git@github.com:Coffee-Code-Philly-Accelerator/REPO-NAME.git

# Set up upstream (if you were working from a fork)
git remote add upstream git@github.com:Coffee-Code-Philly-Accelerator/REPO-NAME.git

# Install dependencies
# (follow repository-specific instructions)
```

### 4. Review the Codebase

Take time to understand:
- Overall architecture
- Key files and directories
- Common patterns and conventions
- Test structure
- CI/CD setup
- Deployment process

---

## Daily Workflow

### Morning Routine

1. **Check notifications**: GitHub, email, chat
2. **Triage new issues**: Label and prioritize
3. **Review new PRs**: Quick assessment and assignment
4. **Respond to mentions**: Answer questions and provide guidance

### Throughout the Day

- **Review PRs**: Provide thorough, constructive feedback
- **Answer questions**: In issues, PRs, and community chat
- **Monitor CI**: Check for failing builds
- **Engage in discussions**: Participate in technical conversations

### Weekly Tasks

- **Team sync**: Attend or review maintainer meetings
- **Roadmap review**: Check progress on planned features
- **Security alerts**: Review and address Dependabot alerts
- **Metrics check**: Monitor repository health and activity

---

## Code Review Guidelines

### Review Process

1. **Initial Assessment**:
   - Does it address the issue?
   - Is it the right approach?
   - Is scope appropriate?

2. **Detailed Review**:
   - Code quality and style
   - Test coverage
   - Documentation
   - Security implications
   - Performance impact

3. **Feedback**:
   - Be specific and constructive
   - Explain the "why"
   - Suggest alternatives
   - Praise good work

4. **Decision**:
   - Approve if ready
   - Request changes if needed
   - Comment for questions/discussion

### What to Look For

**Must Fix**:
- Bugs or incorrect logic
- Security vulnerabilities
- Breaking changes without consensus
- Missing critical tests
- Violates project standards

**Should Fix**:
- Poor code organization
- Inadequate documentation
- Inconsistent style
- Missing edge case handling

**Nice to Have**:
- Minor style improvements
- Additional test coverage
- Performance optimizations
- Better naming

### Review Best Practices

✅ **Do**:
- Review within 3 days
- Be respectful and encouraging
- Ask questions to understand reasoning
- Suggest specific improvements
- Approve when satisfied

❌ **Don't**:
- Let PRs sit for weeks
- Be dismissive or rude
- Nitpick excessively
- Approve without reading
- Merge without CI passing

---

## Issue Management

### Triaging Issues

When a new issue comes in:

1. **Validate**:
   - Is it actually a bug or valid request?
   - Can you reproduce it?
   - Is it a duplicate?

2. **Label**:
   - Type: `bug`, `enhancement`, `documentation`, etc.
   - Priority: `priority:high`, `priority:medium`, `priority:low`
   - Area: `area:frontend`, `area:backend`, etc.
   - Special: `good-first-issue`, `help-wanted`

3. **Respond**:
   - Thank the reporter
   - Ask clarifying questions if needed
   - Set expectations for timeline
   - Assign if someone is working on it

4. **Follow Up**:
   - Close if resolved
   - Update if status changes
   - Mark stale after 60 days of inactivity

### Common Issue Types

**Bug Reports**:
- Verify reproduction steps
- Check if it's a real bug
- Determine severity
- Assign priority

**Feature Requests**:
- Evaluate alignment with project goals
- Consider scope and complexity
- Discuss with other maintainers
- Get community input

**Questions**:
- Answer directly if simple
- Point to documentation
- Suggest moving to Discussions if appropriate

**Invalid Issues**:
- Politely explain why it's invalid
- Suggest alternatives
- Close with explanation

---

## Working with Contributors

### Encouraging New Contributors

- **Be welcoming**: First impressions matter
- **Be patient**: Remember when you were learning
- **Be helpful**: Offer guidance, not just criticism
- **Be responsive**: Quick feedback keeps momentum

### Mentoring

Good mentorship includes:
- Explaining context and reasoning
- Suggesting learning resources
- Pairing on complex features
- Celebrating successes

### Handling Difficult Situations

**Stuck Contributors**:
- Offer to pair program
- Break down into smaller steps
- Provide code examples
- Offer to take over if necessary

**Low-Quality PRs**:
- Provide specific, actionable feedback
- Link to style guides and examples
- Be patient and encouraging
- Close if abandoned after multiple attempts

**Disagreements**:
- Stay professional
- Focus on technical merits
- Seek consensus or third opinion
- Escalate to owners if needed

---

## Technical Decisions

### When You Can Decide

- Implementation details within approved scope
- Code organization and structure
- Test approaches
- Documentation improvements
- Bug fixes

### When to Get Consensus

- New features or major changes
- Breaking changes
- Dependency updates (major versions)
- Architecture changes
- Security-related changes

### Decision-Making Process

1. **Propose**: Create an issue or discussion
2. **Discuss**: Get input from maintainers and community
3. **Decide**: Reach consensus or vote if needed
4. **Document**: Record decision and reasoning
5. **Implement**: Execute the decision

---

## Release Management

### Release Process

1. **Plan**:
   - Review completed features
   - Check open PRs
   - Identify blockers
   - Set target date

2. **Prepare**:
   - Update version number
   - Update CHANGELOG
   - Run full test suite
   - Test deployment process

3. **Release**:
   - Merge to main
   - Tag release
   - Deploy to production
   - Publish release notes

4. **Follow-Up**:
   - Monitor for issues
   - Respond to bug reports
   - Communicate to community

### Versioning

Follow [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

### Hotfixes

For critical production issues:
1. Create hotfix branch from `main`
2. Fix the issue
3. Test thoroughly
4. Fast-track review
5. Deploy immediately
6. Merge back to `develop`

---

## Communication

### Internal Communication

**Maintainer Chat**:
- Quick questions
- Coordination
- Urgent issues

**GitHub Issues/PRs**:
- Technical discussions
- Feature planning
- Code review

**Email**:
- Sensitive matters
- Organization-level discussions

### External Communication

**GitHub**:
- Public issues and PRs
- Discussions
- Release notes

**Community Chat**:
- Support questions
- General discussion
- Event coordination

**Social Media** (if applicable):
- Announce releases
- Celebrate contributions
- Share updates

---

## Tools and Resources

### Essential Tools

- **GitHub CLI**: `gh` for command-line operations
- **GitHub Desktop**: GUI if you prefer
- **Code Editor**: With good Git integration
- **Terminal**: For Git commands

### Useful Scripts

```bash
# Check out PR locally
gh pr checkout PR_NUMBER

# List open PRs
gh pr list

# List issues needing triage
gh issue list --label "needs-triage"

# View CI status
gh pr checks
```

### Resources

- [GitHub Maintainer Docs](https://docs.github.com/en/repositories)
- [Code Review Best Practices](https://google.github.io/eng-practices/review/)
- [Semantic Versioning](https://semver.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)

---

## Self-Care and Sustainability

### Avoiding Burnout

- **Set boundaries**: You don't have to be always available
- **Take breaks**: Step away when needed
- **Communicate**: Let team know when you're busy
- **Share load**: Delegate and collaborate
- **Say no**: Not everything needs to be in the project

### When You Need Time Off

1. Post in maintainer chat
2. Set GitHub status (optional)
3. Ask others to cover if needed
4. Take your break guilt-free
5. Come back when ready

---

## Next Steps

### First Week

- [ ] Verify all access and permissions
- [ ] Review open issues and PRs
- [ ] Introduce yourself in maintainer chat
- [ ] Shadow other maintainers
- [ ] Do your first code review

### First Month

- [ ] Review 10+ PRs
- [ ] Triage 20+ issues
- [ ] Participate in maintainer discussions
- [ ] Help onboard a new contributor
- [ ] Understand the release process

### First Quarter

- [ ] Lead a feature or release
- [ ] Mentor a contributor
- [ ] Propose a technical improvement
- [ ] Help recruit new maintainers

---

## Questions?

Your fellow maintainers are here to help:

- Ask in maintainer chat
- Tag experienced maintainers on GitHub
- Email coffeecodephl@gmail.com
- Schedule a 1:1 with another maintainer

---

**Welcome to the team!** ☕️

We're glad you're here and excited to work with you.
