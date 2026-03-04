# Release Process

This document describes how to plan, prepare, and execute releases for Coffee Code Philly projects.

## Table of Contents

1. [Release Types](#release-types)
2. [Versioning](#versioning)
3. [Release Cadence](#release-cadence)
4. [Release Planning](#release-planning)
5. [Pre-Release Checklist](#pre-release-checklist)
6. [Release Steps](#release-steps)
7. [Post-Release](#post-release)
8. [Hotfix Process](#hotfix-process)
9. [Rollback Procedure](#rollback-procedure)

---

## Release Types

### Feature Releases

**What**: New features, enhancements, and non-critical bug fixes

**When**: Regular cadence (see Release Cadence)

**Version**: Minor or Major version bump

**Process**: Full release process (this document)

### Patch Releases

**What**: Bug fixes only, no new features

**When**: As needed for important bug fixes

**Version**: Patch version bump

**Process**: Abbreviated release process

### Hotfixes

**What**: Critical security or bug fixes

**When**: Immediately upon discovery

**Version**: Patch version bump

**Process**: Fast-tracked (see Hotfix Process)

---

## Versioning

We follow [Semantic Versioning 2.0.0](https://semver.org/):

### Format: MAJOR.MINOR.PATCH

**MAJOR** (X.0.0):
- Breaking changes
- Incompatible API changes
- Major architectural changes
- Requires user action to upgrade

**MINOR** (0.X.0):
- New features (backward compatible)
- Deprecated features (still working)
- Substantial new functionality
- No breaking changes

**PATCH** (0.0.X):
- Bug fixes
- Security patches
- Documentation updates
- No new features

### Pre-Release Versions

For testing before official release:

- **Alpha**: `1.2.0-alpha.1` - Internal testing
- **Beta**: `1.2.0-beta.1` - Public testing
- **Release Candidate**: `1.2.0-rc.1` - Final testing

### Examples

```
1.0.0 → 1.0.1  # Bug fix
1.0.1 → 1.1.0  # New feature
1.1.0 → 2.0.0  # Breaking change
1.1.0 → 1.1.1-beta.1  # Beta release
```

---

## Release Cadence

### Recommended Schedule

**Feature Releases**:
- Frequency: Every 2-4 weeks
- Day: Tuesday or Wednesday (avoid Fridays!)
- Time: Morning (allows time to monitor)

**Patch Releases**:
- As needed when bugs are fixed
- Same day/time guidelines as feature releases

**Hotfixes**:
- Immediately when critical issues arise
- Any day/time as required

### Planning Timeline

```
Week 1-2: Development
Week 3: Code freeze, testing
Week 4: Release preparation
Week 4 (Tuesday): Release day
```

---

## Release Planning

### 1. Create Release Milestone

In GitHub:
1. Go to Issues → Milestones
2. Create new milestone: `v1.2.0`
3. Set due date
4. Add description

### 2. Identify What's Included

**Review**:
- Merged PRs since last release
- Closed issues
- Open PRs close to completion
- Open blockers

**Document**:
- New features
- Bug fixes
- Breaking changes
- Deprecations
- Known issues

### 3. Assign Issues to Milestone

Tag all relevant issues and PRs with the release milestone.

### 4. Communicate Timeline

Post in:
- Maintainer chat
- GitHub Discussions
- Community channels

---

## Pre-Release Checklist

### Code Preparation

- [ ] All planned features merged
- [ ] All tests passing
- [ ] No open critical bugs
- [ ] Security scan passed
- [ ] Dependencies up to date
- [ ] Code freeze in effect

### Version Updates

- [ ] Update version in `package.json` (Node.js)
- [ ] Update version in `setup.py` or `pyproject.toml` (Python)
- [ ] Update version in `__init__.py` (Python)
- [ ] Update version in documentation
- [ ] Update version in API responses

### Documentation

- [ ] CHANGELOG.md updated
- [ ] README.md reviewed and updated
- [ ] API documentation updated
- [ ] Migration guide (if breaking changes)
- [ ] Update installation instructions

### Testing

- [ ] Full test suite passes
- [ ] Manual testing completed
- [ ] Smoke tests on staging
- [ ] Cross-browser testing (if applicable)
- [ ] Mobile testing (if applicable)
- [ ] Performance testing (if applicable)
- [ ] Accessibility testing (if applicable)

### Infrastructure

- [ ] Staging environment matches production
- [ ] Database migrations tested
- [ ] Rollback plan prepared
- [ ] Monitoring configured
- [ ] Alerts set up

---

## Release Steps

### Step 1: Create Release Branch

```bash
# Create and checkout release branch
git checkout develop
git pull origin develop
git checkout -b release/v1.2.0

# Push to remote
git push origin release/v1.2.0
```

### Step 2: Update Version Numbers

Update version in all relevant files:

```bash
# Example for Node.js
npm version 1.2.0 --no-git-tag-version

# Example for Python
# Edit setup.py, __init__.py, etc.
```

### Step 3: Update CHANGELOG

```markdown
# Changelog

## [1.2.0] - 2026-03-15

### Added
- New user dashboard with activity feed
- Export data feature
- Dark mode support

### Changed
- Improved search performance
- Updated UI components for consistency

### Fixed
- Login redirect loop
- Mobile menu not closing
- Email notification timing

### Security
- Updated dependencies with security patches

### Breaking Changes
- API endpoints now require authentication
- Old session tokens will be invalidated

## [1.1.0] - 2026-02-01
...
```

### Step 4: Commit Changes

```bash
git add .
git commit -m "Prepare release v1.2.0

- Update version numbers
- Update CHANGELOG
- Update documentation
"
git push origin release/v1.2.0
```

### Step 5: Create Pull Request

1. Create PR from `release/v1.2.0` to `main`
2. Title: "Release v1.2.0"
3. Include release notes in description
4. Tag for review

### Step 6: Deploy to Staging

```bash
# Deploy release branch to staging
# (Process varies by project)
git push staging release/v1.2.0
```

### Step 7: Test on Staging

- [ ] Smoke tests
- [ ] Feature testing
- [ ] Regression testing
- [ ] Performance check

### Step 8: Merge to Main

Once approved and tested:

```bash
# Merge PR via GitHub
# or via command line:
git checkout main
git merge release/v1.2.0 --no-ff
git push origin main
```

### Step 9: Create Git Tag

```bash
git tag -a v1.2.0 -m "Release version 1.2.0"
git push origin v1.2.0
```

### Step 10: Create GitHub Release

1. Go to Releases → Draft a new release
2. Tag: `v1.2.0`
3. Title: `v1.2.0 - Brief Description`
4. Description: Copy from CHANGELOG
5. Attach binaries if applicable
6. Click "Publish release"

### Step 11: Deploy to Production

```bash
# Deploy main branch to production
# (Process varies by project)
git push production main
```

### Step 12: Merge Back to Develop

```bash
git checkout develop
git merge main --no-ff
git push origin develop
```

### Step 13: Delete Release Branch

```bash
git branch -d release/v1.2.0
git push origin --delete release/v1.2.0
```

---

## Post-Release

### Immediate Actions

**Monitor**:
- [ ] Check application logs
- [ ] Monitor error tracking (Sentry, etc.)
- [ ] Watch server metrics
- [ ] Check user reports

**Communicate**:
- [ ] Post in community channels
- [ ] Tweet/social media announcement
- [ ] Email notification (if applicable)
- [ ] Update status page

### First 24 Hours

- Monitor for critical issues
- Be available to address problems
- Prepare hotfix if needed

### First Week

- Address non-critical issues
- Plan next release
- Gather feedback
- Update documentation based on questions

### Post-Mortem (if issues)

If there were problems:
1. Document what went wrong
2. Identify root causes
3. Plan preventive measures
4. Update release process

---

## Hotfix Process

For critical production issues:

### Step 1: Create Hotfix Branch

```bash
git checkout main
git checkout -b hotfix/v1.2.1
```

### Step 2: Fix the Issue

```bash
# Make minimal changes to fix the issue
# Add tests
git add .
git commit -m "Fix: Critical bug description"
```

### Step 3: Test

Test thoroughly but quickly:
- Unit tests
- Integration tests
- Manual verification

### Step 4: Update Version

```bash
# Bump patch version
npm version patch --no-git-tag-version
# Update CHANGELOG
```

### Step 5: Fast-Track Review

- Create PR to `main`
- Tag for urgent review
- Get at least one approval
- Bypass normal waiting period

### Step 6: Deploy

```bash
# Merge to main
git checkout main
git merge hotfix/v1.2.1 --no-ff

# Tag
git tag -a v1.2.1 -m "Hotfix: Brief description"

# Push
git push origin main
git push origin v1.2.1

# Deploy
git push production main
```

### Step 7: Merge Back

```bash
# Merge to develop
git checkout develop
git merge main
git push origin develop

# Delete hotfix branch
git branch -d hotfix/v1.2.1
git push origin --delete hotfix/v1.2.1
```

---

## Rollback Procedure

If a release causes critical issues:

### Option 1: Revert Commit

```bash
# Revert the merge commit
git revert -m 1 <merge-commit-hash>
git push origin main
git push production main
```

### Option 2: Redeploy Previous Version

```bash
# Checkout previous tag
git checkout v1.1.0

# Deploy
git push production HEAD:main --force
```

### Option 3: Database Rollback

If database migrations involved:
1. Revert code (above)
2. Rollback database migration
3. Verify data integrity
4. Test thoroughly

### After Rollback

1. Communicate to users
2. Identify root cause
3. Fix issues in develop
4. Plan new release

---

## Release Checklist Template

Copy this for each release:

```markdown
## Release v1.2.0 Checklist

### Pre-Release
- [ ] All PRs merged
- [ ] Tests passing
- [ ] Security scan clean
- [ ] CHANGELOG updated
- [ ] Version numbers updated
- [ ] Documentation updated

### Release
- [ ] Release branch created
- [ ] PR to main created
- [ ] Staging deployment successful
- [ ] Staging tests passed
- [ ] PR approved
- [ ] Merged to main
- [ ] Tag created
- [ ] GitHub release published

### Post-Release
- [ ] Production deployment successful
- [ ] Monitoring shows no errors
- [ ] Announcement posted
- [ ] Merged back to develop
- [ ] Release branch deleted

### 24-Hour Check
- [ ] No critical issues
- [ ] User feedback positive
- [ ] Performance normal
```

---

## Tools and Automation

### Useful Scripts

```bash
# Create release branch
./scripts/create-release.sh v1.2.0

# Update version everywhere
./scripts/bump-version.sh 1.2.0

# Generate changelog
./scripts/generate-changelog.sh v1.1.0 v1.2.0

# Deploy to staging
./scripts/deploy-staging.sh

# Deploy to production
./scripts/deploy-production.sh
```

### GitHub Actions

Consider automating:
- Version bumping
- Changelog generation
- Deployment to staging
- Deployment to production
- Release note generation

---

## Resources

- [Semantic Versioning](https://semver.org/)
- [Keep a Changelog](https://keepachangelog.com/)
- [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github)
- [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)

---

## Questions?

- Ask in maintainer chat
- Email coffeecodephl@gmail.com
- Reference this document in discussions

---

**Remember**: It's better to delay a release than to rush and cause problems!
