# Siat Init Skill

This file documents the `/siat-init` command for initializing Siat workflow in any repository.

## Installation

To add the `/siat-init` command to your Claude Code setup:

### Option 1: Global (available in all projects)

```bash
mkdir -p ~/.claude/commands
cp .claude/commands/siat-init.md ~/.claude/commands/
```

### Option 2: Per-project (only in this repo)

The command is already available if you've cloned this repository. Just copy the `.claude` directory to any project:

```bash
cp -r .claude /path/to/your/project/
```

## Usage

In any repository with Claude Code:

```
/siat-init
```

This will:
1. Create `.github/workflows/siat.yml`
2. Create `.siat/config.yml`
3. Create spec and PR templates
4. Guide you through configuration

## What Gets Created

```
your-repo/
├── .github/
│   └── workflows/
│       └── sdd.yml          # GitHub Action
├── .siat/
│   ├── config.yml           # Workflow configuration
│   ├── specs/               # Generated specs go here
│   │   └── .gitkeep
│   └── templates/
│       ├── spec.md          # Spec template
│       └── pr.md            # PR template
```

## Customization

After initialization, edit `.siat/config.yml` to customize:

- **Workflow steps**: Add, remove, or modify steps
- **Approval flow**: Choose PR-based or comment-based approvals
- **Cost controls**: Set model, token limits, timeouts
- **Branch strategy**: Configure how branches are created

See the main README for full configuration documentation.
