# Requirement Analysis Skill — Technical Documentation

This document describes the internal architecture, every engine module,
the deterministic algorithms used, the CLI interface, and the JSON/Markdown
output formats.

---

## 1. Overview

```
Free-text requirement
        │
        ▼
┌───────────────────┐
│ RequirementParser  │  → RequirementIntent (action, target_types, entities, domain_tags)
└────────┬───────────┘
         │
┌────────▼───────────┐
│ CodebaseIndexer     │  → List[FileIndex] (per-file language, module_type, symbols, path tokens)
└────────┬───────────┘
         │
┌────────▼───────────┐
│ LocationResolver    │  → ranked candidate files + exact symbol/line suggestions
└────────┬───────────┘
         │
┌────────▼───────────┐
│ PatternFinder       │  → existing implementation to use as a template (action == "add" only)
└────────┬───────────┘
         │
┌────────▼───────────┐
│ SecurityCompliance  │  → deduped, sorted checklist
│ Checker             │
└────────┬───────────┘
         │
┌────────▼───────────┐
│ FormattingAnalyzer  │  → detected formatter/linter configs + per-file style sample
└────────┬───────────┘
         │
┌────────▼───────────┐
│ PlanGenerator       │  → implementation_plan.md + requirement_analysis.json
└─────────────────────┘
```

Every stage is pure Python standard library, deterministic, and runs
entirely offline. There is no LLM call anywhere in the engine — the host
AI agent (Claude / Copilot / Cursor) only reads the final output and adds
narrative.

---

## 2. CLI — `scripts/requirement_analysis_skill.py`

### Arguments

| Flag | Default | Description |
|------|---------|-------------|
| `--repo-path` | `.` | Root of the repository to analyze |
| `--requirement` | *(required)* | Free-text description of the feature/change |
| `--top-n` | `5` | Maximum number of candidate files returned |
| `--output` | `<repo-root>/requirement-analysis-output/` | Output directory for markdown + JSON |
| `--json-only` | off | Print JSON to stdout, write nothing to disk |

### Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | `--repo-path` does not exist |

### Pipeline phases (printed as `[n/6]` when not `--json-only`)

1. **Parsing requirement** — `RequirementParser.parse()`
2. **Indexing codebase** — `CodebaseIndexer.build()`
3. **Resolving target file(s) and location(s)** — `LocationResolver.resolve()`
4. **Finding implementation pattern** — `PatternFinder.find()`
5. **Building security & compliance checklist** — `SecurityComplianceChecker.check()`
6. **Analysing formatting & linting setup** — `FormattingAnalyzer.analyze()`

---

## 3. `engine/requirement_parser.py`

Converts free text into a `RequirementIntent`:

```python
@dataclass
class RequirementIntent:
    raw_text: str
    action: str                  # "add" | "modify" | "remove" | "fix"
    target_types: List[str]      # subset of api_endpoint/database/service/ui_component/config/test
    entities: List[str]          # extracted identifier/name candidates
    domain_tags: List[str]       # subset of security_sensitive/financial_critical/pii_data/external_integration
```

### 3.1 Action classification

`_ACTION_PATTERNS` is an ordered list of `(action, [regex, ...])` pairs
covering `fix`, `remove`, `add`, `modify`. **All** patterns across **all**
categories are matched against the lowercased text; the action whose
matching pattern has the **earliest start position** (`re.search().start()`)
wins. Default is `"modify"` if nothing matches.

This earliest-position rule (rather than "first category that matches
anywhere") avoids misclassification when a later word in the sentence
happens to match a different category's keyword — e.g. *"Add a risk
factor for deprecated dependencies"* opens with "Add" (→ `add`) even
though "deprecated" elsewhere would match the `remove` pattern.

### 3.2 Target type detection

`_TARGET_TYPE_KEYWORDS` maps each of `api_endpoint`, `database`, `service`,
`ui_component`, `config`, `test` to a keyword list. **Every** type whose
keyword list has at least one substring hit in the lowercased text is
included — `target_types` can have 0, 1, or many entries, in dict
insertion order.

### 3.3 Domain tag detection

`_DOMAIN_KEYWORDS` maps `security_sensitive`, `financial_critical`,
`pii_data`, `external_integration` to keyword lists, same substring-match
rule as target types. Used by both `LocationResolver` (domain-token path
matching) and `SecurityComplianceChecker` (extra checklist rules).

### 3.4 Entity extraction — `_extract_entities()`

Five regex passes over the **original-case** text, results unioned into a
sorted set:

| Pattern | Example match |
|---------|----------------|
| Quoted strings | `'discount_code'`, `"OrderService"` |
| File-path-like tokens | `src/api/users.py` |
| PascalCase identifiers | `OrderService`, `UserController` |
| snake_case identifiers | `discount_code`, `user_id` |
| Backtick-wrapped tokens | `` `Order` ``, `` `cart.total` `` |

---

## 4. `engine/codebase_indexer.py`

Walks the repo once, building a `List[FileIndex]`:

```python
@dataclass
class Symbol:
    name: str
    kind: str          # "function" | "class" | "method" | "route"
    line: int
    detail: str = ""    # e.g. "GET /api/orders" for routes

@dataclass
class FileIndex:
    path: str                 # repo-relative, forward slashes
    language: str             # python/javascript/typescript/java/csharp/go/other
    module_type: str          # see 4.2
    symbols: List[Symbol]
    path_tokens: Set[str]
    line_count: int
```

### 4.1 Walking

`os.walk()`, skipping any directory in `IGNORE_DIRS` (node_modules, .git,
__pycache__, venv, dist, build, migrations, vendor,
`change-impact-output`, `requirement-analysis-output`, etc.) or starting
with `.`. Only files with an extension in `LANGUAGE_MAP`
(`.py .js .ts .jsx .tsx .java .cs .go`) **or** `.yaml .yml .json .env .sql
.md`, or named `Dockerfile`, are indexed.

### 4.2 Module-type classification — `_detect_module_type()`

Checked in this fixed precedence order (first match wins):

1. **test** — path matches `_TEST_PATH_PATTERNS` (`tests/`, `__tests__/`,
   `*.test.*`, `*.spec.*`, `test_*.py`, `*_test.go|py`)
2. **database** — path matches `_DB_PATH_PATTERNS` (`migration`, `*.sql`,
   `models?/`, `entities?/`, `schema.*`, `repository/`)
3. **config** — path matches `_CONFIG_PATH_PATTERNS` (`config*.{ext}`,
   `config(s)?/`, `.env*`, `Dockerfile`, `docker-compose`, `k8s/`, `helm/`)
4. **ui_component** — path matches `_UI_PATH_PATTERNS` (`.jsx/.tsx/.vue/.svelte`,
   `components?/`, `pages?/`, `views?/`)
5. **api_endpoint** — file content matches `_API_CONTENT_PATTERNS`
   (Spring `@*Mapping`, Flask/FastAPI `@app.get/post/...`, Express
   `router.get/post/...`, ASP.NET `[Http*]`, Go `http.ResponseWriter`,
   `@RestController`/`@Controller`)
6. Path-keyword heuristics:
   - contains `controller|handler|endpoint|route|resource` → **api_endpoint**
   - contains `service|usecase|interactor|business` → **service**
   - contains `util|helper|common|shared|lib|core` → **library**
7. Any recognized language → **module**
8. Otherwise → **other**

This precedence is identical to `change-impact-analysis-skill`'s
`impact_analyzer.py`, so both skills agree on a file's role.

### 4.3 Symbol extraction — `_extract_symbols()`

Dispatches by language:

- **Python** (`_extract_python_symbols`): `ast.parse()` + `ast.walk()`.
  `FunctionDef`/`AsyncFunctionDef` → `"function"`, unless a decorator's
  source (via `ast.get_source_segment`) matches `_ROUTE_PATTERNS`, in
  which case → `"route"` with `detail="METHOD /path"`. `ClassDef` →
  `"class"`. Files with syntax errors yield no symbols (no crash).

- **JS/TS** (`_extract_js_symbols`): line-by-line regex —
  `function name(`, `class Name`, `const/let/var name = (...) =>`, plus
  `_ROUTE_PATTERNS` for Express-style `router.get('/path', ...)`.

- **Java** (`_extract_java_symbols`): line-by-line regex — class
  declarations, Spring `@*Mapping` routes, and method signatures
  (`(public|private|protected) ... name(`), excluding control-flow
  keywords.

- **C#** (`_extract_csharp_symbols`): same idea — `class Name`, ASP.NET
  `[HttpGet("path")]` routes, and method signatures.

- **Go** (`_extract_go_symbols`): `func name(...)` → `"function"` (or
  `"route"` if the line contains `http.ResponseWriter`), and
  `type Name struct` → `"class"`.

### 4.4 `_ROUTE_PATTERNS`

Four regexes, each capturing `(HTTP method, route path)`:

| Framework | Pattern |
|-----------|---------|
| Flask/FastAPI | `@app.get/post/put/delete/patch("...")` |
| Express | `router.get/post/put/delete/patch('...')` |
| Spring | `@GetMapping/@PostMapping/...("...")` |
| ASP.NET | `[HttpGet("...")]` etc. |

### 4.5 Path tokenization — `_tokenize_path()`

For each path segment (split on `/` or `\`), generates lowercase tokens
for:
- the whole segment (minus extension on the final segment)
- sub-words split on `_`, `-`, `.`
- camelCase/PascalCase sub-words via `re.findall(r'[A-Z]?[a-z0-9]+|[A-Z]+(?=[A-Z]|$)', part)`

E.g. `src/api/OrderController.py` → tokens include `src`, `api`,
`ordercontroller`, `order`, `controller`.

---

## 5. `engine/location_resolver.py`

The core ranking engine. `resolve(intent, file_indexes, top_n=5)` returns:

```python
{
    "candidates": [
        {
            "path": str,
            "module_type": str,
            "score": int,
            "match_reasons": List[str],
            "matched_symbols": List[{"name","kind","line","detail"}],
            "suggestion": str,
        },
        ...
    ],
    "new_file_suggestion": Optional[Dict],   # see 5.4
}
```

### 5.1 Entity variants — `_entity_variants(entity)`

For each extracted entity, generates a lowercase variant set so that
`discount_code`, `discountCode`, `DiscountCode`, and `discount-code` all
match each other. Splits on `[_\-\s]+|(?=[A-Z])`, then produces:
`snake_case`, `kebab-case`, `joined` (no separators), `camelCase`,
`PascalCase`, plus the raw lowercased entity itself.

### 5.2 Scoring — `_score_file(fi, intent, entity_variants)`

Pure additive scoring, no early termination beyond `score > 0` gating the
content-match pass. Constants:

| Signal | Score |
|--------|-------|
| Path token exact match (variant ∈ `path_tokens`) | **+10** |
| Path token partial match (substring either direction, variant len ≥ 3) | **+5** |
| Symbol name exact match (lowercased symbol name ∈ variants) | **+15** |
| Symbol name partial match (variant substring of symbol name, len ≥ 3) | **+8** |
| File's `module_type` ∈ `intent.target_types` | **+6** |
| Domain tag keyword (joined, no spaces) present in `path_tokens` | **+4** per matching tag |
| Content match bonus (only if `score > 0` already) | **+3 per distinct entity hit, capped at +9** |

Symbol matches are deduplicated via `matched_symbol_keys = {f"{kind}:{name}:{line}"}`
— each symbol counted at most once even if multiple entity variants hit it.

`_content_match_score()` reads the file once (`errors="ignore"`),
lowercases it, and for each entity's variant set checks whether **any**
variant (len ≥ 3) is a substring; counts how many distinct entities hit,
multiplies by 3, caps at 9.

### 5.3 Ranking and suggestion text

- Candidates with `score <= 0` are dropped.
- Sort key: `(-score, path)` — highest score first, alphabetical path as
  deterministic tie-break.
- Top `top_n` candidates get a `suggestion` string via `_build_suggestion()`:

  - **Has matched symbols** (up to 3, sorted by line):
    - `action == "add"` → *"Add the new logic near existing related symbol(s): ..."*
    - `action in ("modify","fix")` → *"Modify the following symbol(s): ..."*
    - `action == "remove"` → *"Remove/clean up the following symbol(s): ..."*
    - else → *"Review symbol(s): ..."*

  - **No matched symbols, `action == "add"`** — looks up `_ADD_HINT[module_type]`
    (e.g. `database` → *"add a new model field, class, or migration"*,
    `api_endpoint` → *"add a new route/endpoint handler"*) and produces
    *"No exact symbol match — {hint} in this file ({module_type}), following
    its existing conventions."* Falls back to *"update this file"* for
    unmapped types (e.g. `other`).

  - **No matched symbols, other actions** — *"No exact symbol match —
    review/update this {module_type} file for the referenced behavior."*

### 5.4 New file suggestion — `_suggest_new_file()`

Triggered when `candidates` is empty **or** `candidates[0].score < MIN_CONFIDENT_SCORE` (6).

1. Returns `None` if `intent.target_types` is empty.
2. Returns `None` if no file in the repo has `module_type == intent.target_types[0]`
   (an intentional "honest" limitation — the skill will not invent a
   convention for a module type that doesn't exist anywhere in the repo,
   e.g. suggesting an "api_endpoint" file in a pure CLI tool repo).
3. Otherwise: finds the most common parent directory among files of that
   module type (`Counter`, `most_common(1)`).
4. Within that directory, finds the most common filename suffix pattern
   (regex `([A-Z][a-z0-9]+|_[a-z0-9]+)$` on the stem, e.g. `Controller`,
   `_service`) and the most common file extension.
5. Builds `suggested_filename` from the first extracted entity
   (alphanumeric/underscore only) + suffix + extension.

Returns:
```python
{
    "folder": str,
    "suggested_filename": str,
    "suggested_path": str,             # "folder/filename" or just "filename" if folder == "."
    "module_type": str,
    "naming_convention_example": str,  # an existing file in that folder
    "note": str,
}
```

---

## 6. `engine/pattern_finder.py`

`find(intent, file_indexes)` returns `None` unless `intent.action == "add"`
**and** `intent.target_types` is non-empty.

`_TEMPLATE_KIND` maps target type → desired symbol kind:

| target_type | desired symbol kind |
|--------------|---------------------|
| api_endpoint | route |
| database | class |
| service | function |
| ui_component | function |

Iterates `file_indexes` sorted by path; for files whose `module_type`
matches `intent.target_types[0]`, collects every symbol of the desired
kind. Returns the **first** match (deterministic by sorted path order):

```python
{
    "reference_file": str,
    "reference_symbol": {"name","kind","line","detail"},
    "note": "Follow this existing {kind} as a structural template for the new {target_type}: {name} in {file}:{line}.",
}
```

Returns `None` if `target_type` has no `_TEMPLATE_KIND` entry (e.g.
`config`, `test`) or no matching symbols exist anywhere.

---

## 7. `engine/security_compliance_checker.py`

`check(intent)` returns a deduplicated, sorted `List[{"category","item","reference"?}]`.

`category` is one of `"security"`, `"compliance"`, `"standard"`.

### Rule sources (all unioned, dedup by `(category, item)`)

1. `_TARGET_TYPE_RULES[ttype]` for every `ttype in intent.target_types` —
   covers `api_endpoint`, `database`, `service`, `ui_component`, `config`, `test`.
2. `_DOMAIN_TAG_RULES[tag]` for every `tag in intent.domain_tags` — covers
   `security_sensitive`, `financial_critical`, `pii_data`, `external_integration`.
3. `_ACTION_RULES[intent.action]` — only `remove` and `fix` have extra rules.
4. `_BASELINE_RULES` — always included: add/update unit tests, run
   formatter/linter, update docs/changelog.

### Final ordering

`sort(key=lambda r: (order[category], item_text))` where
`order = {"security": 0, "compliance": 1, "standard": 2}`.

See [`references/security-compliance-rules.md`](references/security-compliance-rules.md)
for the full table with every rule and reference citation.

---

## 8. `engine/formatting_analyzer.py`

`analyze(candidate_paths)` returns:

```python
{
    "detected_tools": [{"config_file": str, "tool": str, "command": str}, ...],
    "candidate_file_styles": {path: {"indent": str, "quote_style": str, "line_ending": str}, ...},
}
```

### 8.1 Tool detection — `_detect_tools()`

`_CONFIG_PATTERNS` is an ordered list of `(glob, tool_name, fix_command)`.
For each pattern, `repo_path.glob(pattern)` — first match (sorted) wins.
Detects: `pyproject.toml` (Black/isort/Ruff), `setup.cfg`/`.flake8`/`.pylintrc`
(Python), `.prettierrc*`/`.eslintrc*` (JS/TS), `checkstyle.xml` (Java),
`.editorconfig`, `.golangci.yml` (Go), `*.csproj` (dotnet-format),
`rustfmt.toml` (Rust), `.rubocop.yml` (Ruby).

### 8.2 Style sampling — `_sample_style(rel_path)`

For each candidate file:

- **Indent**: counts lines starting with a tab vs. two-space indent. If
  tabs > two-space-starts → `"tabs"`. Else, counts non-zero indent levels
  that are a multiple of 2 but not 4; if that's > 30% of all indented
  lines → `"spaces:2"`, else `"spaces:4"`.
- **Quote style**: counts `'` vs `"` occurrences in the whole file —
  `"single"` if more single quotes, `"double"` if more (or equal/zero →
  `"n/a"` if both zero).
- **Line ending**: `"CRLF"` if `\r\n` appears anywhere, else `"LF"`.

Files that can't be read return `{"indent": "unknown", "quote_style":
"unknown", "line_ending": "unknown"}`.

---

## 9. `engine/plan_generator.py`

### `generate_markdown(result)` → `implementation_plan.md`

Sections, in order:
1. **Header** — generated timestamp, repo path
2. **Requirement** — blockquote of `intent.raw_text`
3. **Parsed Intent** — table of action/target types/entities/domain tags
4. **Files To Update** — one `###` subsection per candidate:
   - `What to do` (the `suggestion` string)
   - table of `matched_symbols` (if any)
   - collapsible `<details>` block listing `match_reasons`
5. **New File Suggestion** (only if `new_file_suggestion` is non-null)
6. **Pattern To Follow** — reference file/symbol, or fallback text if `pattern is None`
7. **Security & Compliance Checklist** — grouped `###` subsections per
   category (Security/Compliance/Standard), checkbox list, `_(ref: ...)_`
   suffix when a reference is present
8. **Formatting & Linting** — detected-tools table + candidate-file-styles table
9. **Next Steps** — 4 fixed numbered steps, last one points at
   `change-impact-analysis-skill`
10. Footer — `_Plan generated by **Requirement Analysis Skill v1.0.0**_`

### `generate_json(result)` → `requirement_analysis.json`

`json.dumps(result, indent=2, default=str)` — the full `result` dict
assembled in `main()`:

```python
{
    "repo_path": str,
    "intent": vars(intent),       # RequirementIntent as dict
    "location": {...},            # from LocationResolver.resolve()
    "pattern": {...} | None,      # from PatternFinder.find()
    "security_compliance": [...], # from SecurityComplianceChecker.check()
    "formatting": {...},          # from FormattingAnalyzer.analyze()
}
```

---

## 10. Determinism Guarantees

Given the same `--requirement` text and the same repository file
contents/paths, the engine produces **byte-identical** `implementation_plan.md`
and `requirement_analysis.json` (modulo the `Generated:` timestamp line)
across runs and machines:

- No randomness, no network calls, no LLM calls.
- All dict/set iteration that affects output order is explicitly sorted
  (`sorted()`, `Counter.most_common()`, or stable `(-score, path)` sort keys).
- File walking order does not affect the final ranking — scores are
  computed independently per file and the result list is fully re-sorted.

---

## 11. Known v1 Limitations

- `new_file_suggestion` returns `None` if the repo has zero files of the
  requested `module_type` — by design (no fabricated conventions), but
  means very small or unconventional repos may get no suggestion at all
  for some target types.
- Entity extraction is regex-based; multi-word natural-language entity
  names (e.g. "the user's shipping address") are not extracted — quote
  them or use identifier-style names (`shipping_address`) for best results.
- `PatternFinder` only runs for `action == "add"` with at least one
  `target_type` that has a `_TEMPLATE_KIND` mapping (`api_endpoint`,
  `database`, `service`, `ui_component`).
- Content-match scoring reads each scoring-positive file in full; on
  very large repos with many low-score matches this adds I/O, though it
  is still well under a second for typical project sizes.
