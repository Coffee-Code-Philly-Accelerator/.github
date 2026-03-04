# Code Review Process

This document explains how code reviews work in the Coffee Code Philly Accelerator organization.

## Table of Contents

1. [Why Code Review](#why-code-review)
2. [For Contributors: Submitting Code](#for-contributors-submitting-code)
3. [For Reviewers: Reviewing Code](#for-reviewers-reviewing-code)
4. [Review Guidelines](#review-guidelines)
5. [Common Feedback Patterns](#common-feedback-patterns)
6. [After the Review](#after-the-review)

---

## Why Code Review

Code review serves multiple purposes:

- **Quality**: Catch bugs and improve code quality
- **Knowledge Sharing**: Learn from each other
- **Consistency**: Maintain consistent code style
- **Mentorship**: Help contributors grow
- **Context**: Spread knowledge about the codebase
- **Security**: Identify potential security issues

---

## For Contributors: Submitting Code

### Before Requesting Review

**Self-Review Checklist**:

- [ ] Code follows project style guidelines
- [ ] All tests pass locally
- [ ] New tests added for new functionality
- [ ] Documentation updated if needed
- [ ] No debug code or commented-out code
- [ ] Commit messages are clear and descriptive
- [ ] PR description explains what and why
- [ ] Related issues are linked

### Creating a Great PR

**1. Keep PRs Small**

- **Ideal**: < 400 lines changed
- **Good**: 400-800 lines
- **Large**: > 800 lines (consider splitting)

Smaller PRs:
- Get reviewed faster
- Are easier to understand
- Have fewer bugs
- Are easier to rollback if needed

**2. Write a Clear Description**

```markdown
## What

Brief summary of changes (1-2 sentences)

## Why

Explanation of the problem being solved

## How

Overview of your approach and key decisions

## Testing

How you verified the changes work

## Screenshots

For UI changes, include before/after screenshots
```

**3. Link Related Issues**

```markdown
Fixes #123
Relates to #456
```

**4. Request Specific Feedback**

```markdown
## Questions for Reviewers

- Is this the right approach for handling authentication?
- Should I add more tests for edge cases?
- Any concerns about performance?
```

### During Review

**Responding to Feedback**:

✅ **Do**:
- Thank reviewers for their time
- Ask questions if you don't understand
- Explain your reasoning if you disagree
- Mark conversations as resolved when addressed
- Push updates promptly

❌ **Don't**:
- Take feedback personally
- Argue defensively
- Ignore comments without response
- Force push (rewrites history)
- Make unrelated changes

**Example Responses**:

**Good**:
```
Good catch! Fixed in abc123d.
```

```
I chose this approach because [reasoning].
Would you prefer [alternative]? Happy to change if so.
```

```
I don't fully understand this comment. Could you elaborate?
```

**Not Ideal**:
```
Fixed
```

```
This is fine as is
```

```
That's not how it's supposed to work
```

### Requesting Re-Review

After addressing feedback:

1. Push your changes
2. Reply to comments explaining what you changed
3. Re-request review from reviewers
4. Mark conversations as resolved

---

## For Reviewers: Reviewing Code

### Review Priorities

Review in this order:

1. **Functionality**: Does it work correctly?
2. **Security**: Are there security vulnerabilities?
3. **Performance**: Are there obvious performance issues?
4. **Design**: Is the architecture sound?
5. **Tests**: Is it adequately tested?
6. **Style**: Does it follow style guidelines?
7. **Documentation**: Is it well-documented?
8. **Polish**: Nitpicks and minor improvements

### Review Checklist

**Functionality**:
- [ ] Code does what the PR says it does
- [ ] Edge cases are handled
- [ ] Error conditions are handled properly
- [ ] No obvious bugs

**Security**:
- [ ] User input is validated and sanitized
- [ ] No SQL injection vulnerabilities
- [ ] No XSS vulnerabilities
- [ ] Secrets not hardcoded
- [ ] Authentication/authorization correct

**Design**:
- [ ] Changes fit with overall architecture
- [ ] Not over-engineered
- [ ] Follows existing patterns
- [ ] Well-organized and modular

**Tests**:
- [ ] Tests exist for new functionality
- [ ] Tests are comprehensive
- [ ] Tests are clear and maintainable
- [ ] All tests pass

**Code Quality**:
- [ ] Code is readable and clear
- [ ] Names are descriptive
- [ ] Functions are focused
- [ ] No code duplication
- [ ] Comments explain "why" not "what"

**Style**:
- [ ] Follows project style guide
- [ ] Linter passes
- [ ] Formatter applied
- [ ] Consistent with existing code

### Writing Helpful Feedback

**Be Specific**:

❌ "This is confusing"
✅ "This function name doesn't clearly indicate what it returns. Consider `get_active_users()` instead of `get_users()`"

**Be Kind**:

❌ "This is wrong"
✅ "This approach might cause issues with [scenario]. How about [alternative]?"

**Explain Why**:

❌ "Change this"
✅ "This could cause a race condition if two users update simultaneously. Consider using a transaction here."

**Distinguish Requirements from Suggestions**:

```markdown
**Required**: This will cause a SQL injection vulnerability.
Must use parameterized queries.

**Suggestion**: Consider extracting this to a helper function
for better reusability.

**Nit**: Typo in the comment: "recieve" → "receive"
```

**Use Prefixes**:

- `Required:` - Must be changed before merge
- `Suggestion:` - Consider changing, but not required
- `Question:` - Asking for clarification
- `Nit:` - Very minor, optional change
- `Praise:` - Positive feedback

### Review Templates

**Approve**:
```markdown
Great work! This looks good to me.

Minor suggestions:
- [Optional improvement 1]
- [Optional improvement 2]

But these aren't blocking - feel free to merge as-is or address them.
```

**Request Changes**:
```markdown
Thanks for the PR! Overall approach looks good, but a few things
to address before merge:

**Required**:
1. [Issue 1 with explanation]
2. [Issue 2 with explanation]

**Suggestions**:
- [Optional improvement]

Let me know if you have questions!
```

**Ask Questions**:
```markdown
This looks interesting! I have some questions to better understand:

1. Why did you choose [approach A] over [approach B]?
2. How does this handle [edge case]?
3. Should we add tests for [scenario]?
```

---

## Review Guidelines

### Timing

- **Response time**: Aim to review within 3 business days
- **Re-review time**: Aim to re-review within 1-2 business days
- **If you're busy**: Let the contributor know and offer to reassign

### Scope

**In Scope**:
- Changes in the current PR
- Related documentation
- Test coverage for changed code
- Security implications

**Out of Scope**:
- Unrelated code in the same file
- Broader refactoring (suggest separate issue)
- Style issues in existing code (unless PR touches it)

### Decision Making

**Clear Approve Cases**:
- Code works correctly
- Tests pass and cover changes
- Follows project standards
- No security issues

**Clear Request Changes Cases**:
- Bugs or incorrect logic
- Security vulnerabilities
- Breaks existing functionality
- Missing critical tests

**Gray Area**:
- Style preferences → Usually let it go if consistent with surrounding code
- Different approaches → Discuss trade-offs, contributor's choice if both valid
- Missing documentation → Depends on complexity and audience

---

## Common Feedback Patterns

### Code Organization

```python
# Instead of:
def process_user(user):
    # 100 lines of code

# Suggest:
def process_user(user):
    validate_user(user)
    user_data = prepare_user_data(user)
    save_user(user_data)
    send_notification(user)
```

### Error Handling

```python
# Instead of:
result = external_api.call()
process(result)

# Suggest:
try:
    result = external_api.call()
    process(result)
except APIError as e:
    logger.error(f"API call failed: {e}")
    raise
```

### Naming

```python
# Instead of:
def get_data(x):

# Suggest:
def get_active_users_by_region(region_id):
```

### Security

```python
# Instead of:
query = f"SELECT * FROM users WHERE id = {user_id}"

# Suggest:
query = "SELECT * FROM users WHERE id = %s"
cursor.execute(query, (user_id,))
```

---

## After the Review

### For Contributors

**After Approval**:
1. Thank your reviewers
2. Address any optional suggestions (or note you'll defer them)
3. Squash commits if needed
4. Wait for CI to pass
5. A maintainer will merge

**If Changes Requested**:
1. Address the feedback
2. Push updates
3. Reply to comments
4. Re-request review

### For Reviewers

**After Approval**:
- Maintainers will merge
- No need to follow up unless tagged

**After Changes Requested**:
- Watch for contributor updates
- Re-review promptly when notified
- Approve when satisfied

---

## Review Metrics

We don't strictly enforce these, but they're good targets:

- **Time to first review**: < 3 business days
- **Time to re-review**: < 2 business days
- **Number of review rounds**: < 3 ideally
- **Time to merge (small PR)**: < 1 week
- **Time to merge (large PR)**: < 2 weeks

---

## Difficult Situations

### Disagreements

If you disagree with review feedback:

1. **Understand the concern**: Ask for clarification
2. **Explain your reasoning**: Share your perspective
3. **Propose alternatives**: Offer compromise solutions
4. **Escalate if needed**: Bring in another maintainer
5. **Accept the decision**: Maintainers have final say

### Stalled Reviews

If your PR isn't getting reviewed:

1. **Wait 3 days** before following up
2. **Ping reviewers politely** in the PR
3. **Ask in community chat** if no response
4. **Email maintainers** if urgent

### Toxic Behavior

If someone is rude or unprofessional:

1. **Don't engage**: Stay professional yourself
2. **Document it**: Screenshot if needed
3. **Report it**: Email coffeecodephl@gmail.com
4. **Block user**: If harassment continues

---

## Resources

- [Contributing Guidelines](../.github/CONTRIBUTING.md)
- [Code of Conduct](../.github/CODE_OF_CONDUCT.md)
- [Getting Started](getting-started.md)

---

## Questions?

Ask in our [community chat](https://phillycodes.rsvp) or email coffeecodephl@gmail.com.

---

**Happy reviewing!** ☕️
