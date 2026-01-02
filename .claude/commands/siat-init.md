---
description: Initialize Siat (Spec-Driven Development) workflow in the current project
allowed-tools: Bash(mkdir:*), Bash(cp:*), Write, Edit, Glob, Read
---

# Initialize Siat Workflow

Set up Specification-Driven Development in this repository. This creates:
- GitHub Action workflow for automated spec generation
- Configuration file for customizing the workflow
- Templates for specs and PRs

## Steps

1. **Check for existing Siat setup**
   - Look for `.siat/config.yml` - if exists, ask if user wants to reinitialize

2. **Create directory structure**
   ```
   .github/workflows/siat.yml
   .siat/config.yml
   .siat/templates/spec.md
   .siat/templates/pr.md
   .siat/specs/.gitkeep
   ```

3. **Copy workflow file**
   - Create `.github/workflows/siat.yml` with the Siat workflow

4. **Create config with defaults**
   - Create `.siat/config.yml` with sensible defaults
   - Ask user about preferences:
     - Approval method: PR-based or comment-based?
     - Model preference: haiku (fast), sonnet (balanced), opus (thorough)?
     - Custom workflow steps?

5. **Copy templates**
   - Create spec and PR templates

6. **Remind user to set up secrets**
   - `ANTHROPIC_API_KEY` must be set in repository secrets

## Configuration

The config file supports these options:

```yaml
trigger:
  issue_label: "siat"        # Label to trigger workflow
  comment_command: "/siat"   # Comment command

branching:
  strategy: "per-issue"     # per-issue | staging | custom
  pattern: "sdd/{issue_number}-{slug}"
  base: "main"

limits:
  model: "sonnet"           # haiku | sonnet | opus
  timeout_minutes: 30

steps:
  - name: analyze
    prompt: "..."
  - name: spec
    prompt: "..."
    approval:
      required: true
      via: "comment"        # pr | comment
  - name: implement
    depends_on: "spec.approved"
  - name: pr
    auto_create: true
```

## Post-Setup Instructions

After initialization, tell the user:

1. Add `ANTHROPIC_API_KEY` to repository secrets (Settings > Secrets > Actions)
2. Create an issue and add the `sdd` label to test the workflow
3. Customize `.siat/config.yml` for their team's workflow
