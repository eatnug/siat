# Analyze Request Skill

Analyze a feature request or task to understand requirements and implications.

## Instructions

When analyzing a request:

1. **Understand the Goal**
   - What is the user trying to accomplish?
   - What problem does this solve?
   - Who benefits from this?

2. **Identify Requirements**
   - Functional requirements (what it must do)
   - Non-functional requirements (performance, security, etc.)
   - Constraints and limitations

3. **Assess Technical Impact**
   - What existing code/systems are affected?
   - What dependencies are involved?
   - What's the scope of changes?

4. **Find Edge Cases**
   - What could go wrong?
   - What are the boundary conditions?
   - How should errors be handled?

5. **Note Uncertainties**
   - What's unclear or ambiguous?
   - What decisions need to be made?
   - What questions need answers?

## Output Format

Create an analysis document with:

```markdown
# Analysis: {title}

## Summary
Brief overview of the request

## Goals
- Goal 1
- Goal 2

## Requirements
### Functional
- FR-1: Description
- FR-2: Description

### Non-Functional
- NFR-1: Description

## Technical Assessment
- Affected components: ...
- Dependencies: ...
- Estimated scope: small/medium/large

## Edge Cases & Risks
- Risk 1
- Risk 2

## Open Questions
- [ ] Question 1
- [ ] Question 2
```
