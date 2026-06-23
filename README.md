# Requirement Analysis Skill

> **Deterministic · Pre-development planning · Works before you write a line of code**
> Works with **GitHub Copilot**, **Claude Code**, and **Cursor**

A polyglot agent skill that answers the question every engineer asks
*before* opening an editor:
*"I want to add/change X — which file(s) do I touch, exactly where, what
pattern should I follow, and what security/compliance/formatting rules
apply?"*

---

## Why This Skill Exists

LLMs are great at writing code once you tell them where. They're much
less reliable at *finding* where — especially in a large, unfamiliar
codebase, where a guess can mean editing the wrong service, missing the
existing convention, or skipping a security control that every other
endpoint already has.

| Property | Description |
|----------|-------------|
| **Deterministic** | Same requirement text + same repo state → same file ranking, every time. No randomness. |
| **Explainable** | Every candidate file lists *why* it was selected (path/symbol/content matches). |
| **Actionable** | Points at the exact function/class/route/line to change or add near. |
| **Security & compliance aware** | Generates a checklist from the type of change (API, DB, UI, config) and domain (auth, payments, PII, external integrations). |
| **Style aware** | Detects the repo's formatter/linter and samples the target file's existing indent/quote/line-ending style. |
| **Polyglot** | Python, JavaScript/TypeScript, Java, C#, Go. |
| **No external dependencies** | Pure Python standard library. |

---

## How It Complements `change-impact-analysis-skill`

```
  Requirement Analysis Skill                Change Impact Analysis Skill
  ──────────────────────────                ────────────────────────────
  "I want to add X"                         "I already changed these files"
        │                                            │
        ▼                                            ▼
  Which file(s)? Where exactly?             What breaks? What's the risk?
  What pattern? What security/             What tests are needed? Who
  compliance/formatting rules?             owns the affected code?
        │                                            │
        ▼                                            ▼
   implementation_plan.md                     impact_report.md
                                              deployment_checklist.md
```

Use this skill **before** writing code, then
[`change-impact-analysis-skill`](../change-impact-analysis-skill/README.md)
**after**, to assess the blast radius of what you wrote.

---

## Folder Structure

```
requirement-analysis/
├── assets/
│   ├── architecture-diagram.svg    ← Pipeline diagram
│   └── requirements.txt            ← Python dependencies (none — stdlib only)
│
├── references/
│   ├── requirement-mapping.md      ← Action/target-type/domain dictionaries & scoring formula
│   └── security-compliance-rules.md ← Full security/compliance rule table
│
├── scripts/
│   ├── requirement_analysis_skill.py  ← CLI entry point / orchestrator
│   └── engine/
│       ├── __init__.py
│       ├── requirement_parser.py      ← Free text -> structured intent
│       ├── codebase_indexer.py        ← AST/regex-based file + symbol index
│       ├── location_resolver.py       ← Deterministic candidate scoring/ranking
│       ├── pattern_finder.py          ← Finds an existing implementation as a template
│       ├── security_compliance_checker.py ← Rule-table-based checklist
│       ├── formatting_analyzer.py     ← Detects formatter/linter + code style
│       └── plan_generator.py          ← Markdown + JSON output
│
├── templates/
│   └── implementation_plan.md      ← Report template
│
├── DOCUMENTATION.md                 ← Complete technical documentation
├── INSTALL.md                       ← Setup and installation guide
├── README.md                        ← This file
└── SKILL.md                         ← Agent skill definition
```

---

## Requirements

| Tool | Version | Required |
|------|---------|----------|
| Python | 3.8+ | Yes |
| Git | any | No — this skill does not use git at all |

No third-party packages. No API key.

---

## Setup — Claude Code

### Step 1 — Copy the skill into your project

```
your-project/
└── .claude/
    └── skills/
        └── requirement-analysis/   ← paste this folder here
```

Claude Code auto-discovers skills under `.claude/skills/<name>/SKILL.md` —
no slash command registration needed.

### Step 2 — Verify Python

```bash
python --version   # needs 3.8+
```

### Step 3 — Ask Claude

```
I want to add a discount_code field to the Order model and expose it on the orders API
Where should I implement dark mode for the settings page?
What files do I need to change to add 2FA to login?
Plan the changes needed to fix the expired-token bug in the auth endpoint
```

Claude reads `SKILL.md`, runs the engine, and presents the plan with its
own narrative on top.

---

## Setup — GitHub Copilot

### Step 1 — Copy the skill into your project

```
your-project/
└── .github/
    └── skills/
        └── requirement-analysis/   ← paste this folder here
```

### Step 2 — Open Copilot Chat and trigger

Open GitHub Copilot Chat (`Ctrl+Alt+I` / `Cmd+Alt+I`) and type any of the
trigger phrases above. Copilot reads the `description:` field in
`SKILL.md` to recognise your intent and follows the workflow.

---

## Setup — Cursor

Copy the folder to `.cursor/skills/requirement-analysis/` (or wherever
your Cursor version discovers skills/rules) and reference `SKILL.md` the
same way.

---

## CLI Usage (no AI agent required)

```bash
# Write implementation_plan.md + requirement_analysis.json to
# ./requirement-analysis-output/
python .github/skills/requirement-analysis/scripts/requirement_analysis_skill.py \
  --requirement "Add a discount_code field to the Order model and expose it on the orders API"

# Custom repo path and output directory
python .github/skills/requirement-analysis/scripts/requirement_analysis_skill.py \
  --repo-path /path/to/repo \
  --requirement "Fix the login endpoint to reject expired tokens" \
  --output ./reports/

# JSON only (stdout) — pipe into other tooling
python .github/skills/requirement-analysis/scripts/requirement_analysis_skill.py \
  --requirement "Add a dark mode toggle to the settings page" --json-only

# Limit/expand number of candidate files returned (default 5)
python .github/skills/requirement-analysis/scripts/requirement_analysis_skill.py \
  --requirement "Add rate limiting to all public API endpoints" --top-n 10
```

---

## Where Output Files Land

Default output: `./requirement-analysis-output/` inside your project root

```
your-project/
└── requirement-analysis-output/
    ├── implementation_plan.md      ← open this first
    └── requirement_analysis.json   ← machine-readable
```

---

## Example Output (excerpt)

```markdown
## Parsed Intent

| Field | Value |
|-------|-------|
| Action | `add` |
| Target type(s) | `database`, `api_endpoint` |
| Entities | `discount_code`, `Order` |
| Domain tag(s) | `financial_critical` |

## Files To Update

### 1. `src/models/order.py` (score: 28, type: `database`)

**What to do:** Add the new logic near existing related symbol(s):
Order (class @ line 12).

### 2. `src/api/orders.py` (score: 21, type: `api_endpoint`)

**What to do:** Add a new route/endpoint handler in this file
(api_endpoint), following its existing conventions.

## Security & Compliance Checklist

### Security
- [ ] Validate and sanitize all input parameters... _(ref: OWASP ASVS V5)_

### Compliance
- [ ] Never store raw payment card data... _(ref: PCI-DSS)_
- [ ] Write an audit-log entry for every financial state change.
```

---

## CI/CD Use

This skill is designed for interactive planning, not gating — but the
JSON output is stable enough to script against, e.g. to auto-generate a
checklist comment on an issue/PR before implementation begins:

```bash
python .github/skills/requirement-analysis/scripts/requirement_analysis_skill.py \
  --requirement "$ISSUE_BODY" --json-only \
  | jq '.security_compliance'
```

---

## Sharing With Your Team

- Commit the `requirement-analysis/` folder to `.claude/skills/` (or
  `.github/skills/` / `.cursor/skills/`)
- Every developer gets the skill automatically on pull
- No additional setup beyond Python 3.8+
