# Governance

This document describes the governance structure and processes for the Coffee Code Philly Accelerator organization.

## Mission & Values

### Mission
To build and support a thriving Philadelphia tech community through open collaboration, learning, and inclusive project development.

### Core Values
- **Openness**: Transparent decision-making and welcoming contribution
- **Inclusivity**: Creating space for builders of all backgrounds and skill levels
- **Collaboration**: Working together to achieve more than we could alone
- **Learning**: Continuous growth and knowledge sharing
- **Community**: Prioritizing relationships and mutual support

## Organization Structure

### Roles and Responsibilities

#### Organization Owners
- **Responsibilities**:
  - Overall strategic direction
  - Organization-level settings and security
  - Team and repository creation/archival
  - Financial and legal decisions
  - Code of Conduct enforcement (final appeals)
  - Adding/removing organization members

- **Selection**: Appointed by existing owners based on sustained contribution and community trust

#### Core Maintainers
- **Responsibilities**:
  - Day-to-day repository maintenance
  - Code review and merge approval
  - Issue triage and management
  - Release planning and execution
  - Mentoring contributors
  - Enforcing contribution guidelines

- **Selection**: Nominated by existing maintainers, approved by owners after demonstration of:
  - Sustained high-quality contributions
  - Good judgment in code review
  - Positive community interaction
  - Technical expertise in relevant areas

#### Community Managers
- **Responsibilities**:
  - Moderating discussions and community channels
  - Organizing events and meetups
  - Onboarding new contributors
  - Maintaining documentation
  - Managing social media and communications
  - First-line Code of Conduct enforcement

- **Selection**: Volunteer-based, with approval from owners

#### Contributors
- **Responsibilities**:
  - Submit code, documentation, or design contributions
  - Participate constructively in discussions
  - Follow project guidelines and Code of Conduct
  - Help other community members

- **How to Become**: Anyone can contribute! See [CONTRIBUTING.md](CONTRIBUTING.md)

### Teams

The organization uses GitHub teams to manage permissions:

```
@Coffee-Code-Philly-Accelerator/
├── owners (Admin access)
├── core-maintainers (Maintain access to most repos)
├── community-managers (Triage access)
├── project-leads (Maintain access to specific repos)
└── contributors (Read access, repo-specific write access)
```

## Decision Making

### Decision-Making Model: Consensus-Seeking

We follow a consensus-seeking decision-making model:

1. **Proposal**: Anyone can propose changes via issues, discussions, or PRs
2. **Discussion**: Community discusses openly
3. **Consensus Building**: Aim for broad agreement
4. **Decision**: Maintainers make final call if consensus unclear
5. **Appeal**: Escalate to owners if needed

### Decision Levels

#### Individual Contributor Decisions
Contributors can independently:
- Fix bugs that don't change behavior
- Improve documentation
- Add tests
- Refactor code (with tests passing)

**Merge Authority**: Self-merge after CI passes (if write access) or request review

#### Maintainer Decisions
Maintainers can decide on:
- Feature implementations within project scope
- PR acceptance/rejection
- Issue prioritization
- Release timing
- Contributor permissions for their repositories

**Process**: At least one approving maintainer review required

#### Organization-Level Decisions
Owners decide on:
- New repositories or archiving
- Organization-wide policies
- Team structure changes
- Security and compliance policies
- Budget/sponsorship (if applicable)

**Process**: Discussion in owners channel, majority agreement required

### Voting (When Necessary)

If consensus cannot be reached:

- **Quorum**: 60% of relevant group must participate
- **Threshold**:
  - Simple majority (>50%) for routine decisions
  - Supermajority (>66%) for significant changes
  - Unanimous (100%) for ownership changes or Code of Conduct
- **Timeline**: Minimum 7 days for voting period

## Repository Ownership

### Repository Lifecycle

1. **Creation**
   - Proposed via organization discussion
   - Approved by owners
   - Initial maintainer(s) assigned
   - Repository created with templates and protection rules

2. **Active Maintenance**
   - Regular commits and PR reviews
   - Issues triaged within 2 weeks
   - Security updates applied promptly
   - Releases as appropriate

3. **Maintenance Mode**
   - No active development
   - Critical bugs still fixed
   - Security updates still applied
   - Clearly marked in README

4. **Archival**
   - No maintenance or development
   - Repository marked read-only
   - Clear notice in README about status
   - Can be unarchived if interest returns

### Becoming a Repository Maintainer

**Criteria:**
- 5+ merged PRs to the repository
- Demonstrated understanding of the codebase
- Positive community interactions
- Reliable and responsive
- Commitment to ongoing maintenance

**Process:**
1. Self-nominate or be nominated by existing maintainer
2. Discussion among current maintainers
3. Trial period with triage access (1-3 months)
4. Full maintainer access granted after successful trial

### Stepping Down

Maintainers can step down at any time:
- Notify other maintainers
- Transfer ownership of in-progress work
- Access removed gracefully
- Always welcome to return

## Conflict Resolution

### Minor Conflicts
- Resolve through respectful discussion
- Bring in additional maintainers if needed
- Use community channels for mediation

### Code of Conduct Violations
See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for enforcement process:

1. Warning for minor/first-time violations
2. Temporary ban for repeated/serious violations
3. Permanent ban for severe/persistent violations

**Appeals**: Email coffeecodephl@gmail.com

### Technical Disagreements
1. State positions clearly with rationale
2. Seek additional input from community
3. Maintainers make final technical decisions
4. Can be reopened with new information

### Governance Disputes
1. Attempt resolution at lowest appropriate level
2. Escalate to owners if needed
3. Owners make final determination
4. Document outcome and rationale

## Amendments to Governance

This governance document can be amended:

**Process:**
1. Propose changes via PR to this file
2. Discussion period (minimum 14 days)
3. Supermajority (>66%) approval from owners
4. Changes take effect 7 days after merge (grace period)

**Emergency Changes:**
- For urgent security/legal issues
- Owners can fast-track with unanimous approval
- Must be reviewed within 30 days

## Communication Channels

### Public Channels
- **GitHub**: Issues, PRs, Discussions (primary for project work)
- **Community Chat**: Discord/Slack (real-time community interaction)
- **Website**: [phillycodes.rsvp](https://phillycodes.rsvp) (events and information)

### Private Channels
- **Owners Channel**: Strategic discussions, sensitive matters
- **Maintainers Channel**: Coordination, repository decisions
- **Security Email**: coffeecodephl@gmail.com (vulnerabilities, CoC violations)

### Communication Guidelines
- Default to public channels when possible
- Use private channels only for sensitive matters
- Document decisions in public spaces
- Keep community informed of major changes

## Transparency

We commit to:
- Public decision-making whenever possible
- Documented rationale for major decisions
- Regular updates to the community
- Open financial records (if/when applicable)
- Accessible governance processes

## Annual Review

This governance structure will be reviewed annually:
- Assess effectiveness
- Gather community feedback
- Propose improvements
- Update as organization evolves

**Next Review Date**: January 2027

## Questions or Feedback

Have questions about governance?
- Open a [GitHub Discussion](../../discussions)
- Ask in community channels
- Email coffeecodephl@gmail.com

Want to propose governance changes?
- Open a PR to this file
- Discuss in community channels
- Bring to next community meeting

---

**Version**: 1.0
**Last Updated**: March 3, 2026
**Status**: Active

This governance structure is a living document and will evolve as our community grows.

**Together, we build something great.** ☕️
