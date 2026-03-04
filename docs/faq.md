# Frequently Asked Questions (FAQ)

Common questions about contributing to Coffee Code Philly Accelerator projects.

## Table of Contents

- [General Questions](#general-questions)
- [Getting Started](#getting-started)
- [Contributing](#contributing)
- [Technical Questions](#technical-questions)
- [Community & Events](#community--events)
- [Becoming a Maintainer](#becoming-a-maintainer)

---

## General Questions

### What is Coffee Code Philly Accelerator?

Coffee Code Philly is a Philadelphia-based tech community organization focused on building projects together, learning, and growing the local tech ecosystem. We hold regular meetups, hackathons, and collaborative coding sessions.

### Is this beginner-friendly?

Absolutely! We welcome contributors of all skill levels. Look for issues labeled `good-first-issue` to get started.

### Do I need to live in Philadelphia?

Not at all! While our events are in Philadelphia, our GitHub projects are open to contributors anywhere. Remote collaboration is welcome and encouraged.

### Is there a cost to participate?

No! Everything is free and open source. We're a community-driven organization.

### What kinds of projects do you build?

We build tools and platforms that support our community and the Philadelphia tech ecosystem:
- Event management platforms
- Community resources (cafe finder, etc.)
- Infrastructure and tooling
- Marketing and outreach materials

---

## Getting Started

### How do I get started contributing?

1. Visit [phillycodes.rsvp](https://phillycodes.rsvp) to learn about events
2. Read our [Getting Started Guide](getting-started.md)
3. Browse repos and find an issue labeled `good-first-issue`
4. Comment on the issue expressing interest
5. Follow the setup instructions and make your first PR

### What skills do I need?

It depends on what you want to work on:
- **Developers**: Python, JavaScript, HTML/CSS, etc.
- **Designers**: UI/UX, graphic design
- **Writers**: Documentation, blogging
- **Community**: Event organizing, mentorship

### I've never contributed to open source. Can you help?

Yes! We're here to help you learn. Read our [Contributing Guide](../.github/CONTRIBUTING.md) and don't hesitate to ask questions in our community chat or on GitHub.

### Do I need to know Git/GitHub?

Basic Git knowledge is helpful but not required. We have guides to help you learn, and our community can help you through your first contribution.

**Resources**:
- [GitHub Hello World Tutorial](https://guides.github.com/activities/hello-world/)
- [Git Handbook](https://guides.github.com/introduction/git-handbook/)
- Ask for help in our community chat!

---

## Contributing

### How do I find something to work on?

**Browse by label**:
- [`good-first-issue`](https://github.com/search?q=org%3ACoffee-Code-Philly-Accelerator+label%3Agood-first-issue+state%3Aopen&type=issues) - Great for beginners
- [`help-wanted`](https://github.com/search?q=org%3ACoffee-Code-Philly-Accelerator+label%3Ahelp-wanted+state%3Aopen&type=issues) - Issues needing contributors
- [`documentation`](https://github.com/search?q=org%3ACoffee-Code-Philly-Accelerator+label%3Adocumentation+state%3Aopen&type=issues) - Doc improvements

**Browse by topic**:
- Check individual repository issues
- Look at project boards
- Ask what needs help in community chat

### Can I suggest a new feature or project?

Yes! Open an issue or discussion in the relevant repository. For larger ideas:
1. Describe the problem you're trying to solve
2. Explain your proposed solution
3. Consider alternatives
4. Be open to feedback

### How long does it take to get a PR reviewed?

Typically 3-7 days. We're all volunteers, so please be patient. If it's been more than a week, feel free to politely ping the reviewers or ask in community chat.

### What if I can't finish what I started?

Life happens! Just let us know:
1. Comment on the issue that you need to step away
2. We'll reassign it or offer help
3. No judgment - you can always come back later

### Can I work on multiple issues at once?

Yes, but please finish one before starting another. It's better to complete one contribution than to have several in-progress.

### My PR was rejected. What should I do?

Don't be discouraged! This happens to everyone. Reasons might include:
- Doesn't align with project direction
- Duplicate of existing work
- Needs significant changes

Ask for feedback and learn from it. You can always try another issue.

### How should I format my commit messages?

Use clear, concise commit messages:

**Good**:
- `Add user authentication feature`
- `Fix button alignment on mobile`
- `Update installation instructions`

**Not Ideal**:
- `Fixed stuff`
- `Updates`
- `WIP`

See [Conventional Commits](https://www.conventionalcommits.org/) for more guidance.

---

## Technical Questions

### What programming languages do you use?

It varies by project, but commonly:
- **Python** - Backend, scripting
- **JavaScript/TypeScript** - Frontend, Node.js
- **HTML/CSS** - Markup and styling
- **SQL** - Databases

### Do I need to know all these technologies?

No! Pick a project that uses technologies you know or want to learn. You can contribute to just one area.

### What development environment should I use?

Whatever you're comfortable with! Common choices:
- VS Code (recommended for beginners)
- PyCharm / WebStorm
- Sublime Text
- Vim / Neovim

See our [Development Setup Guide](development-setup.md) for details.

### How do I run tests?

Check the repository's README for specific instructions. Generally:

**Python**:
```bash
pytest
```

**Node.js**:
```bash
npm test
```

### What if the tests fail?

1. Make sure you followed the setup instructions
2. Check if your changes broke something
3. Ask for help in the PR or community chat
4. Tag a maintainer if you're stuck

### Do I need to write tests for my changes?

**For new features**: Yes, please add tests.
**For bug fixes**: Add regression tests if possible.
**For documentation**: No tests needed.

### Can I refactor code I see that needs improvement?

Focus on the issue you're working on. If you see broader improvements needed:
1. Finish your current PR
2. Open a separate issue for the refactoring
3. Discuss with maintainers before starting

---

## Community & Events

### Where can I chat with the community?

- **Discord/Slack**: Links on [phillycodes.rsvp](https://phillycodes.rsvp)
- **GitHub Discussions**: In each repository
- **In Person**: At Coffee & Code events

### When are Coffee & Code sessions?

Check [phillycodes.rsvp](https://phillycodes.rsvp) for the latest schedule. We typically meet weekly or bi-weekly.

### What happens at Coffee & Code sessions?

- Work on projects together
- Get help with contributions
- Learn new skills
- Network with other developers
- Drink coffee!

### Are the events beginner-friendly?

Yes! All skill levels are welcome. We often have mentors available to help newcomers.

### Can I present or lead a workshop?

Absolutely! We love community-led sessions. Reach out to coffeecodephl@gmail.com with your idea.

### How can I stay updated on events?

- Follow us on [social media links TBD]
- Check [phillycodes.rsvp](https://phillycodes.rsvp) regularly
- Join our Discord/Slack for announcements
- Subscribe to our mailing list (if available)

---

## Becoming a Maintainer

### How do I become a maintainer?

Requirements:
- 5+ merged PRs to a repository
- Demonstrated code quality and judgment
- Positive community interactions
- Commitment to ongoing maintenance

Process:
1. Self-nominate or be nominated
2. Current maintainers discuss
3. Trial period with triage access (1-3 months)
4. Full maintainer access after successful trial

See [GOVERNANCE.md](../.github/GOVERNANCE.md) for details.

### What do maintainers do?

- Review and merge pull requests
- Triage and label issues
- Guide technical direction
- Mentor contributors
- Maintain documentation
- Plan releases

### How much time commitment is required?

It varies, but expect:
- **Minimum**: A few hours per week
- **Typical**: 5-10 hours per week
- **Active projects**: More during releases or events

It's okay to have busy periods - just communicate with the team.

### Can I step down as a maintainer?

Yes, anytime! Just let the team know. You're always welcome to return later.

### What's the path beyond maintainer?

- **Core Maintainer**: Maintain multiple repositories
- **Team Lead**: Lead a specific project or area
- **Organization Owner**: Overall strategic direction

---

## Troubleshooting

### My question isn't answered here

Try these resources:

1. **Search existing issues**: Someone may have asked before
2. **GitHub Discussions**: Ask in the relevant repository
3. **Community chat**: Discord/Slack (links on phillycodes.rsvp)
4. **Email**: coffeecodephl@gmail.com

### I'm stuck on a technical issue

1. Read the repository README thoroughly
2. Check the [Development Setup Guide](development-setup.md)
3. Search for similar issues
4. Ask in your PR or open an issue
5. Request help in community chat

### I'm not getting responses

- Be patient - we're all volunteers
- Wait at least 3 days before following up
- Make sure you've provided enough detail
- Try community chat or email if urgent

### Someone was rude to me

We're sorry! That's not acceptable. Please:
1. Don't engage
2. Report it to coffeecodephl@gmail.com
3. Include screenshots if available
4. We take Code of Conduct violations seriously

---

## Resources

### Documentation
- [Getting Started](getting-started.md)
- [Development Setup](development-setup.md)
- [Contributing Guidelines](../.github/CONTRIBUTING.md)
- [Code Review Process](review-process.md)
- [Architecture Overview](architecture.md)

### External Resources
- [GitHub Docs](https://docs.github.com)
- [Git Handbook](https://guides.github.com/introduction/git-handbook/)
- [Open Source Guide](https://opensource.guide/)

### Contact
- **Website**: [phillycodes.rsvp](https://phillycodes.rsvp)
- **Email**: coffeecodephl@gmail.com
- **Chat**: Discord/Slack (links on website)

---

## Still Have Questions?

Don't see your question here? Ask us!

- Open a [GitHub Discussion](https://github.com/orgs/Coffee-Code-Philly-Accelerator/discussions)
- Ask in community chat
- Email coffeecodephl@gmail.com

**We're here to help!** ☕️

---

**Last Updated**: March 3, 2026
