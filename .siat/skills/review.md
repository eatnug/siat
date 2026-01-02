# Code Review Skill

Review code changes for quality, correctness, and alignment with specifications.

## Instructions

When reviewing code:

1. **Check Correctness**
   - Does it do what the spec says?
   - Are there logic errors?
   - Are edge cases handled?

2. **Assess Quality**
   - Is the code readable?
   - Does it follow project conventions?
   - Is it maintainable?

3. **Verify Security**
   - Any injection vulnerabilities?
   - Proper input validation?
   - Secure handling of sensitive data?

4. **Evaluate Performance**
   - Any obvious bottlenecks?
   - Efficient algorithms?
   - Appropriate resource usage?

5. **Confirm Testing**
   - Are there adequate tests?
   - Do tests cover edge cases?
   - Are tests meaningful?

## Output Format

```markdown
# Code Review: {title}

## Summary
Overall assessment: APPROVED / NEEDS CHANGES / REJECTED

## Strengths
- What was done well

## Issues
### Critical
Must fix before merge

### Major
Should fix before merge

### Minor
Nice to fix

### Suggestions
Optional improvements

## Checklist
- [ ] Meets spec requirements
- [ ] Follows coding standards
- [ ] Has adequate tests
- [ ] No security issues
- [ ] Performance acceptable

## Verdict
Final recommendation with reasoning
```
