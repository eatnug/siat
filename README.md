# 🌱 Siat (씨앗)

**Plant seeds, grow features.** A configurable workflow engine that turns ideas into code.

Work from your phone. Create issues, watch your seeds grow into specs and PRs. Define your own workflow, output anywhere.

## What is Siat?

**Siat** (씨앗, Korean for "seed") is a flexible automation framework. Plant a seed (idea), nurture it (workflow steps), harvest the result (code, specs, PRs).

```
🌱 SEED              🌿 GROW              🌳 HARVEST
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   INPUT     │────▶│   WORKFLOW   │────▶│   OUTPUT    │
│             │     │              │     │             │
│ • GH Issue  │     │ • Analyze    │     │ • GH PR     │
│ • Local     │     │ • Spec       │     │ • Local     │
│ • CLI       │     │ • Implement  │     │ • Notion    │
│ • Webhook   │     │ • Test       │     │ • Slack     │
└─────────────┘     └──────────────┘     └─────────────┘
```

## Quick Start

### Option 1: GitHub-based (recommended)

1. **Copy files to your repo**
   ```bash
   git clone https://github.com/YOUR_USERNAME/siat.git
   cp -r siat/.github/workflows/siat.yml YOUR_PROJECT/.github/workflows/
   cp -r siat/.siat YOUR_PROJECT/
   ```

2. **Set up secrets**
   - Go to **Settings > Secrets > Actions**
   - Add `ANTHROPIC_API_KEY`

3. **Plant a seed**
   - Create an issue describing what you want
   - Add the `siat` label
   - Watch it grow! 🌱

### Option 2: Using Claude Code

```bash
# Copy the command to your Claude Code setup
cp -r .claude ~/.claude

# In any project:
/siat-init
```

### Option 3: Local only

```bash
# Create your seed (request)
echo "Build a REST API for user management" > .siat/request.md

# Set input source to local in config
# Run via GitHub Actions workflow_dispatch
```

## Configuration

All configuration lives in `.siat/config.yml`:

### Input Sources

```yaml
input:
  source: "github-issue"  # github-issue | local | cli | webhook

  github-issue:
    trigger_label: "siat"
    trigger_command: "/siat"

  local:
    request_file: ".siat/request.md"
```

### Workflow Steps

```yaml
steps:
  - name: analyze
    description: "Understand the request"
    prompt: "Analyze this request..."
    artifacts:
      - name: analysis
        path: ".siat/artifacts/{{run.id}}/analysis.md"

  - name: spec
    description: "Create specification"
    depends_on: [analyze]
    skill: "generate-spec"
    approval:
      required: true
      method: "comment"

  - name: implement
    description: "Write the code"
    depends_on: [spec]
    wait_for_approval: spec
```

### Output Destinations

```yaml
output:
  destinations:
    - type: "github-pr"
      enabled: true
      config:
        title: "[Siat] {{input.title}}"

    - type: "local"
      enabled: true

    - type: "slack"
      enabled: false
      config:
        webhook_url: "{{env.SLACK_WEBHOOK_URL}}"

    - type: "notion"
      enabled: false
```

## Commands

| Command | Description |
|---------|-------------|
| Add `siat` label | Plant a seed (start workflow) |
| `/siat` | Start workflow via comment |
| `/siat approve` | Water the seed (approve step) |
| `/siat status` | Check growth status |
| `/siat continue` | Continue growing |

## Examples

| Config | Use Case |
|--------|----------|
| `simple-config.yml` | Minimal seed-to-PR |
| `advanced-config.yml` | Full growth cycle |
| `local-only-config.yml` | Local greenhouse |
| `quick-prototype-config.yml` | Fast sprouting |
| `spec-only-config.yml` | Seed planning only |

## Directory Structure

```
your-repo/
├── .github/workflows/
│   └── siat.yml           # GitHub Action
├── .siat/
│   ├── config.yml         # Configuration
│   ├── skills/            # Reusable prompts
│   ├── templates/         # Output templates
│   ├── specs/             # Generated specs
│   └── artifacts/         # Generated artifacts
└── .claude/commands/
    └── siat-init.md       # Init command
```

## Philosophy

Like planting seeds:
- **🌱 Plant** - Start with an idea (issue, request)
- **💧 Nurture** - Workflow steps (analyze, spec, implement)
- **🌳 Harvest** - Get results (PR, docs, notifications)

Each project can have its own growth cycle. Some seeds grow fast (quick prototypes), others need more care (enterprise workflows).

## License

MIT
