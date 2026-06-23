# How to Install & Use This Skill

## What You Get

An AI agent skill for the **Planning / Pre-development** phase of the
SDLC. Given a free-text feature or change request, it deterministically
produces:

| Output | Description |
|--------|-------------|
| **Files To Update** | Ranked list of existing files to change, with match reasons |
| **Exact Locations** | Function/class/route/line to modify or add near |
| **New File Suggestion** | If no existing file fits, a suggested path + naming convention |
| **Pattern To Follow** | An existing implementation of the same kind, as a template |
| **Security & Compliance Checklist** | Rule-based checklist for the type of change |
| **Formatting & Linting** | Detected formatter/linter + existing code style of target files |

No API key required. The host AI (Claude / Copilot / Cursor) is the
narrative engine; the Python script does all deterministic analysis.

---

## Requirements

| Tool | Version | Required |
|------|---------|----------|
| Python | 3.8+ | Yes |
| Git | any | No |

No third-party packages.

---

## Installation (one-time, ~1 minute)

### Step 1 — Copy the skill folder into your project

For **Claude Code**:
```
your-project/
└── .claude/
    └── skills/
        └── requirement-analysis/   ← paste this folder here
```

For **GitHub Copilot**:
```
your-project/
└── .github/
    └── skills/
        └── requirement-analysis/   ← paste this folder here
```

For **Cursor**, use `.cursor/skills/requirement-analysis/`.

If the parent directory doesn't exist, create it.

### Step 2 — Verify Python is installed

```bash
python --version
# Should print Python 3.8 or higher
```

### Step 3 — Done. Ask your AI assistant to plan a change.

---

## Usage

Ask any of these (or similar) in your AI assistant's chat:

```
I want to add a "remember me" checkbox to the login form
Where should I implement rate limiting on the /api/orders endpoint?
What files do I need to change to add a discount_code field to orders?
Plan the changes needed to fix the expired-token bug in auth
Add a dark mode toggle to the settings page
```

The assistant will:
- Ask where to save output (or use the default `./requirement-analysis-output/`)
- Run the Python analysis engine
- Read the JSON result and present a narrative plan
- Write `implementation_plan.md` and `requirement_analysis.json` to your
  chosen location

---

## Where Output Files Land

Default output: `./requirement-analysis-output/` inside your project root

```
your-project/
└── requirement-analysis-output/
    ├── implementation_plan.md      ← open this first
    └── requirement_analysis.json   ← machine-readable
```

You can also say:
- **"don't save, just show me"** → JSON-only mode, nothing written
- **"save to ./reports"** → writes to a custom path

---

## Running Without an AI Agent (CLI)

```bash
# Default output location
python .github/skills/requirement-analysis/scripts/requirement_analysis_skill.py \
  --requirement "Add a discount_code field to the Order model and expose it on the orders API"

# Custom repo path and output
python .github/skills/requirement-analysis/scripts/requirement_analysis_skill.py \
  --repo-path /path/to/repo \
  --requirement "Fix the login endpoint to reject expired tokens" \
  --output /tmp/plan

# JSON-only (stdout)
python .github/skills/requirement-analysis/scripts/requirement_analysis_skill.py \
  --requirement "Add a dark mode toggle to the settings page" --json-only

# Return more candidate files
python .github/skills/requirement-analysis/scripts/requirement_analysis_skill.py \
  --requirement "Add rate limiting to all public API endpoints" --top-n 10
```

---

## Sharing With Your Team

- Commit the `requirement-analysis/` folder to `.claude/skills/` (or
  `.github/skills/` / `.cursor/skills/`)
- Every developer gets the skill automatically on pull
- No additional setup for team members who already have Python 3.8+
