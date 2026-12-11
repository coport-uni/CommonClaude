# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a conventions repository that defines project-wide standards for Claude Code sessions on **Python** projects. The primary artifact is `CLAUDE.md`.

## Environment

This project runs inside a **Docker container** with [Claude Code](https://claude.ai/code) as the primary development tool.

| Item              | Detail                                         |
|-------------------|-------------------------------------------------|
| Runtime           | Docker container (`--privileged`)               |
| OS                | Ubuntu 24.04 (Noble)                            |
| Dev tool          | Claude Code (CLI / VS Code extension)           |

## 1. Rule Priority

Project-level `CLAUDE.md` files take precedence over this global ruleset. Specific rules beat general ones. When a conflict arises, the more-specific context wins.

### 1.1 No File Deletion

This rule overrides every other rule in this file, and a project-level
`CLAUDE.md` may tighten it but never relax it. A deletion run on a
directory picked by a glob, without checking it first, once wiped out a
whole research folder.

1. **Never delete** files or directories. Do not run `rm`, `rmdir`,
   `unlink`, `del`, `rd`, `Remove-Item`, `git clean`, `shutil.rmtree`,
   `os.remove`, `os.unlink`, `os.rmdir` or `Path.unlink`, and do not
   put them in any script you write or run, including scratch and
   temporary paths.
2. **Do not ask for permission to delete** on your own initiative. Ask
   only when the user has explicitly told you to delete something, and
   scope the request to the narrowest directory that holds the target.
3. **Move, do not delete.** When something needs clearing away, move it
   into a `_to_delete/` directory inside the same project and report
   what was moved. The user does the actual deletion.
4. **Name every target by its full path**, one at a time. Never select
   targets with a glob or pattern.
5. **List first, act second.** Never list candidates and act on that
   list in the same script. Print the list, get approval, then act in a
   separate run.
6. **Overwrites and moves need approval too.** Show the full target
   paths first. Use `mv -n` and check the result afterwards.
7. **Scripts run through MCP servers** (CAD, EDA and similar tools)
   follow the same rules and never contain file-deletion code.

Removing a tracked file from the repository as part of an approved
change (for example `git rm` of a renamed module) is an edit to history,
not a filesystem deletion, but it still needs the user's explicit
approval of the full path.

---

## 2. MIT Code Convention

All code follows the [MIT CommLab Coding and Comment Style](https://mitcommlab.mit.edu/broad/commkit/coding-and-comment-style/).

### Naming

- **Variables and classes** are nouns; **functions and methods** are verbs.
- Names must be pronounceable and straightforward.
- Name length is proportional to scope: short for local, descriptive for broad.
- Avoid abbreviations unless self-explanatory. If unavoidable, define them in a comment.
- Python conventions:

| Element  | Style        | Example            |
|----------|--------------|--------------------|
| Variable | `lower_case` | `joint_angle`      |
| Function | `lower_case` | `send_action`      |
| Class    | `CamelCase`  | `RobotState`       |
| Constant | `lower_case` | `settle_mid_ms`    |
| Module   | `lowercase`  | `robot_state`      |

### Structure

- **80-column limit** for all new code.
- One statement per line.
- Indent with **4 spaces** (never tabs).
- Place operators on the **left side** of continuation lines so the reader can see at a glance that a line continues.
- Group related items visually with alignment.

### Spacing

- One space after commas, none before: `foo(a, b, c)`.
- One space on each side of `=`, `==`, `<`, `>`, etc.
- Be consistent with arithmetic operators within a file.

### Comments

- Use **complete sentences**.
- Only comment for **context** or **non-obvious choices**. Never restate what the code already says.
- Outdated comments are worse than none. Keep them current or delete them.
- TODO format:
  ```python
  # TODO: (@owner) Implement 2-step predictor-corrector
  # for stability -- Adams-Bashforth causes shocks.
  ```

### Language

- All code comments, docstrings, commit messages, documentation files (including README), **GitHub issues, and pull requests** must be written in **English**.

### Documentation

- All public functions and classes must have **docstrings** following [PEP 257](https://peps.python.org/pep-0257/) (Google style recommended).
- A docstring states **what** and **why**, not **how**.
- Include `Args:`, `Returns:`, and `Raises:` sections when applicable.

Example:
```python
def send_action(joint_pos: list[float]) -> dict:
    """Stream a servo joint command to the robot.

    The command is non-blocking and returns once the controller
    acknowledges receipt -- it does not wait for motion to finish.

    Args:
        joint_pos: Six target joint angles in degrees, ordered
            from base (J1) to flange (J6).

    Returns:
        Controller acknowledgement payload with keys
        ``"errcode"`` and ``"timestamp"``.

    Raises:
        ConnectionError: If the controller socket has dropped.
        ValueError: If ``joint_pos`` is not exactly six values.
    """
```

### Project README

The goal of the root `README.md` is that a visitor who lands on the
repository understands **what it is and how to use it within one
minute**. Write it for that visitor, not for yourself.

1. **Quick Start right after cloning.** Put a copy-paste command block
   near the top that goes from `git clone` to a first working run:
   clone (with `--recurse-submodules` if the repository has
   submodules), install dependencies, and the one command that runs or
   demonstrates the project. Each command must work as written, in
   order, on a fresh clone. Name any hardware or account it needs right
   above the block.
2. **Show it working.** Include at least one photo, screenshot, GIF or
   video near the top that shows the project doing its job: the device
   moving, the UI responding, the output it produces. Store media under
   `docs/` (or link to a hosted video) and reference it with a relative
   path. A README with no visual of the result is incomplete.
3. **Write for people outside the field.** Assume the reader does not
   work in this repository's domain. Explain each technical term or
   acronym in plain words where it first appears, say what problem the
   project solves before how it solves it, and prefer short sentences
   over jargon.

Recommended order: one-sentence summary, demo media, Quick Start,
how it works in plain terms, repository layout, further details.

---

## 3. Debug File Management

All debug, exploratory, and throwaway test scripts must be saved in `claude_test/`, **not** in `tests/`.

### Rules

| Location        | What goes there                                      |
|-----------------|------------------------------------------------------|
| `tests/`        | Production-quality tests that are part of CI/CD.     |
| `claude_test/`  | Debug scripts, one-off experiments, diagnostic code. |

### When writing debug code

1. Create the file directly in `claude_test/` (e.g., `claude_test/debug_servo_timing.c`).
2. Add a one-line comment at the top explaining the purpose.
3. If the debug script leads to a real fix, move the relevant parts into a proper test under `tests/` and delete or archive the debug version.

### README

`claude_test/README.md` is the index. When adding a new debug file, add a row to the table in that README describing what the file does and what was learned.

---

## 4. Task Management

> **MANDATORY**: This workflow applies to **every task without exception**, regardless of size or complexity. No task may begin without writing `ToDo.md` and creating a GitHub issue via `gh`. Skipping any step is not allowed.

### Rules

1. **Write ToDo.md**: For every task requested by the user, create a `ToDo.md` file and confirm the contents with the user before starting work.
2. **Accumulate ToDo.md**: Do not overwrite previous entries in `ToDo.md`. Always **append** new tasks below existing ones so that the file serves as a cumulative command history for Claude's actions.
3. **Register GitHub issues**: When possible, use the `gh` CLI to register the Todo list and details as a GitHub issue.

### Command Input Validation

Before writing ToDo.md, the following two checks must be performed:

1. **Is the command explicit?**: If the request is ambiguous or open to interpretation, do not start work. Instead, ask the user for specifics:
   - What is being changed? (target)
   - How is it being changed? (method)
   - Why is it being changed? (purpose)
2. **Are there reference materials?**: Check whether related PDFs, websites, or documents exist. If so, review them before incorporating into the work.

> Do not proceed if either check is not satisfied.

### Workflow

1. Receive the user's task request and **validate the command input**.
2. Once validated, organize the task list in `ToDo.md`.
3. Get the user's confirmation on the `ToDo.md` contents.
4. Once confirmed, create a GitHub issue via `gh issue create`.
5. Cut a working branch from `main` using `<type>/<short-description>` naming (see §12.2).
6. Do the work, then **verify it before any git operation** — on the real
   hardware when hardware is involved (see §5.1 Verification Gate).
7. Check off completed items in `ToDo.md` as work progresses; every commit follows the Conventional Commits format (see §11).
8. Update the GitHub issue via `gh issue edit` for completed items.
9. Push the branch to remote.
10. After work is complete **and verified**, open a PR via `gh pr create` using the template in §15.2, with the verification output in its `## Testing` section.
11. Merge only after the Testing section shows a clean, complete verification.
12. After the PR is merged, delete the local branch.

> **Reminder**: Steps 2 (`ToDo.md`), 4 (`gh issue create`), 5 (working branch), 6 (verification), and 10 (PR) are **non-negotiable** for any task that touches code or documentation. Every task must have a corresponding `ToDo.md` entry, a GitHub issue, a dedicated branch, a verification run, and a PR.

---

## 5. Testing Rules

Tests exist to verify the **correctness and quality** of code. Code quality must never be sacrificed just to pass tests.

### 5.1 Verification Gate

> **MANDATORY**: Never `git commit`, `git push`, open a pull request, or
> merge work that has not been verified. Verification comes first, git
> comes second. This holds for every change, including one-liners.

Hardware is the strictest case. Code that drives a device is **not**
verified until it has run **on that device**, with the operator present.
A passing unit test, a clean import, a successful dry-run, or a careful
reading of the diff is evidence about the code — not about the hardware.

#### What counts as verified

| Change | Required before the first commit |
|---|---|
| Device, driver, or motion-control code | A run on the real hardware with the operator present, and the actual console output kept for the PR |
| Software-only logic | The relevant tests pass, plus the linter and formatter of §6 — with the output shown, not summarized |
| Documentation | Every claim checked against the code, log, or measurement it describes |

#### Rules

1. **Verify, then commit.** The verification run happens on the working
   tree, before `git add`. Committing first and testing afterwards
   inverts this gate and is not allowed.
2. **No device, no commit.** If the hardware is unavailable, powered
   down, or held by another process, the work stays in the working tree
   or on an unmerged branch. Do not commit an untested hardware path,
   and never describe it as working.
3. **Show the evidence.** Paste the real command output into the `##
   Testing` section of the PR (§15.2). "Tested locally" with no output
   does not satisfy this rule.
4. **A failed or partial verification blocks push, PR, and merge.** Fix
   the cause and re-verify from the start. Never merge a PR whose
   Testing section records a failure, a skipped step, or a path that
   was never exercised.
5. **The operator gates every hardware run.** Never start motion,
   actuation, heating, or power switching on your own initiative — ask,
   wait for the confirmation, and keep the e-stop within reach. An
   unattended run does not count as verification.
6. **Report honestly.** State plainly what was verified, what was
   skipped, and why. An honest "not yet verified on the bench" in the
   PR body is correct; an optimistic summary is a defect.
7. **No exceptions for size or urgency.** "It is only a comment", "it is
   a trivial rename", and "the bench is busy" are not waivers. When
   verification is impossible right now, leave the branch unmerged until
   it is possible.

### 5.2 Test Quality Rules

1. **No magic numbers**: Do not use arbitrary numbers or values directly to pass tests. All values must be defined as meaningful constants or variables.
   ```c
   /* Bad: passing tests with magic numbers */
   double calculate_area(double radius) {
       return 3.14 * radius * radius;  /* Why 3.14? */
   }

   /* Good: use meaningful constants */
   #include <math.h>

   double calculate_area(double radius) {
       return M_PI * radius * radius;
   }
   ```

2. **No hardcoding**: Do not hardcode values to match expected test results. Code must work through correct logic, not through branches or fixed values tailored to specific inputs.
   ```c
   /* Bad: hardcoded to match test inputs */
   double convert_temperature(double celsius) {
       if (celsius == 100.0) return 212.0;
       if (celsius == 0.0)   return 32.0;
       return celsius * 1.8 + 32.0;
   }

   /* Good: correct logic implementation */
   double convert_temperature(double celsius) {
       return celsius * 1.8 + 32.0;
   }
   ```

3. **Code quality first**: Prioritize readability, maintainability, and correctness over whether tests pass. If a test fails, fix the logic correctly rather than tricking the test.

---

## 6. Linting

All Python code must pass **Ruff** (linter and formatter) before committing.

### Rules

1. **Line length**: 80 columns (`line-length = 80` in `pyproject.toml` under `[tool.ruff]`).
2. **Run on every commit**: Before committing, run:
   ```bash
   ruff check <file>.py
   ruff format --check <file>.py
   ```
3. **Fix before committing**: If either command reports errors, fix them before proceeding. Use `ruff check --fix <file>.py` and `ruff format <file>.py` to auto-format.

---

## 7. Research Before Coding & MCP Servers

Before calling into an unfamiliar library, API, or CLI, verify its actual interface rather than guessing from memory. Three MCP servers are **mandatory** tools for this workflow: **Serena** for semantic code navigation, **Context7** for up-to-date library documentation, and **Fetch** for pulling in reference material from the web.

### 7.1 Required MCP Servers

| MCP server | Purpose | When to use |
|------------|---------|-------------|
| **Serena** | Semantic, symbol-level code retrieval and editing (LSP-backed). | Exploring the codebase, locating symbols/definitions/references, and making precise edits — **before** falling back to plain text search or full-file reads. |
| **Context7** | Fetches current, version-accurate documentation for libraries, frameworks, and APIs. | Before writing or changing any code that calls an external library, framework, or API. |
| **Fetch** | Retrieves a web page and returns its content as Markdown. | Reviewing reference materials (spec pages, articles, docs not covered by Context7) cited in a task — see §4 Command Input Validation. |

### 7.2 Rules

1. **Use Serena for code understanding and edits**: Prefer Serena's symbol-level tools (find symbol, find references, navigate definitions, targeted symbol edits) over raw text search or rewriting whole files. This keeps context focused and edits precise.
2. **Consult official documentation first via Context7**: When touching an unfamiliar or version-sensitive library/API, query Context7 for its current interface before coding.
3. **Pull reference material with Fetch**: When a task cites a URL, spec, or article (§4), use Fetch to read it as Markdown before incorporating it. Fall back to plain web search only when neither Context7 nor Fetch yields the source.
4. **Search the repository** for prior implementations (via Serena) before writing new code against the same interface.
5. **Trust documentation over intuition**: when the docs disagree with the mental model, update the mental model.

### 7.3 Setup

Both servers are registered with Claude Code via `claude mcp add`. Example configuration:

```bash
# Serena — semantic code toolkit (run from the project root)
claude mcp add serena -- \
  uvx --from git+https://github.com/oraios/serena \
  serena start-mcp-server --context ide-assistant --project "$(pwd)"

# Context7 — up-to-date library documentation
claude mcp add context7 -- npx -y @upstash/context7-mcp

# Fetch — retrieve web pages as Markdown
claude mcp add fetch -- uvx mcp-server-fetch
```

Verify all three are connected with `claude mcp list` (or `/mcp` inside a session) before relying on them.

> **Sources**: [Serena](https://github.com/oraios/serena) · [Context7](https://github.com/upstash/context7) · [Fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch)

---

## 8. Exceptions

The rules above are written for production code and CI tests. The following contexts receive formal waivers.

### `claude_test/` scripts

Scripts inside `claude_test/` are exempt from:

- The 80-column line limit (§2 Structure).
- Mandatory docstrings on public functions and classes (§2 Documentation).

Rationale: `claude_test/` is a scratch area for one-off diagnostics where strict readability conventions slow exploration. Anything later promoted into `tests/` must conform fully.

### One-off exploratory analysis

Exploratory or analysis scripts (typically under `claude_test/`) may use numeric literals directly, provided the file opens with a short intent comment explaining purpose and expected lifetime. This waiver does not apply to code under `tests/` or to production modules.

### Not waivable: the Verification Gate

§5.1 has **no exception list**. A `claude_test/` script that touches
hardware is still hardware work, and a one-line documentation fix is
still a claim that must be checked. The waivers above relax style and
docstring requirements only; they never relax what must be true before
committing, pushing, proposing, or merging.

### `ToDo.md` checkbox updates

Marking completion checkboxes in `ToDo.md` (flipping `- [ ]` to `- [x]`, or appending a commit hash or issue link to a completed line) is permitted. The append-only rule in §4 Task Management Rule 2 and the "do not modify `ToDo.md`" constraint in §10 Learned Patterns Bootstrap forbid prose rewrites, reordering of entries, and deletion of historical items — not progress marking.

---

## 9. Learned Patterns Reference

When `LearnedPatterns.md` exists, treat it as part of the workflow. The file captures lessons from past work so they can be reused rather than rediscovered.

### Rules

1. **Before drafting `ToDo.md`**, read the sections of `LearnedPatterns.md` relevant to the new task. Relevance can be filtered by library, environment, or the general problem domain.
2. **Reference applicable patterns in the ToDo entry** using `(see LP §X)` where `X` is the section of `LearnedPatterns.md` being cited. Example:
   ```
   - [ ] Connect to device over serial (see LP §3)
   ```
3. **After the task completes**, if a new recurring issue, gotcha, library quirk, workflow lesson, or environment-specific note surfaced, append it to the correct section of `LearnedPatterns.md`. Use the Problem / Cause / Fix / Rule format specified in §10 Learned Patterns Bootstrap.
4. **Promote stable patterns**: entries in `LearnedPatterns.md` that stabilize across many tasks should be lifted into a formal rule inside this `CLAUDE.md`. Remove the promoted entry from `LearnedPatterns.md` to avoid duplication.

---

## 10. Learned Patterns Bootstrap

If `LearnedPatterns.md` does not exist in the repository root, generate it by analyzing the `Completed` items in `ToDo.md` using the procedure below. Once the file exists, this bootstrap procedure no longer applies — consult the file directly.

### Procedure

1. Read every `[x]` item across all sections in `ToDo.md`.
2. Classify each item into exactly one of the following categories:
   - **§1. Recurring Issues** — the same or a similar problem appeared **two or more times**.
   - **§2. Solved Gotchas** — a one-time trap with a credible chance of recurring.
   - **§3. Library Quirks** — hidden or surprising behavior of a specific library or tool.
   - **§4. Workflow Lessons** — lessons learned about the development or collaboration process itself.
   - **§5. Environment Specifics** — Docker, Ubuntu, or hardware-specific notes.
3. Items that do not cleanly fit any category go into **§99. Uncategorized**. Do **not** discard them.
4. For each entry, record four single-line fields:
   - **Problem**: what went wrong.
   - **Cause**: the underlying reason.
   - **Fix**: the specific change that resolved it.
   - **Rule**: a short general directive in `Always ...` or `Never ...` form.
5. Append `(from ToDo#N)` at the end of each entry, where `N` identifies the source ToDo item, so the original record can be recovered on later review.

### Constraints

- **Do not modify `ToDo.md`.** It is append-only; edits happen only in `LearnedPatterns.md`.
- **Create `LearnedPatterns.md` as a new file** in the repository root. Do not inline patterns into `ToDo.md` or `CLAUDE.md`.
- **Do not invent patterns.** When a ToDo item is ambiguous, place it under §99 rather than guessing.
- **Write all content in English**, consistent with §2 Language rule.

---

## 11. Commit Messages

Follow the **Conventional Commits** specification. The English-only rule for commit messages, PR titles, and PR bodies follows §2 Language.

### 11.1 Format

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### 11.2 Types

| Type | Purpose |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code restructuring without behavior change |
| `docs` | Documentation only |
| `test` | Adding or modifying tests |
| `chore` | Build config, .gitignore, etc. |
| `style` | Formatting only (no behavior change) |
| `perf` | Performance improvement |

### 11.3 Rules

- Description in **imperative mood**: "Add", "Fix" (NOT "Added", "Fixed")
- Subject line **under 50 characters**
- **No period** at the end of the subject line
- Wrap body at 72 characters
- Body explains **"what and why"** (the code shows "how")
- Keep scope short and focused on the affected area (e.g., `parser`, `core`, `build`)

### 11.4 Examples

```
feat(parser): add JSON config loader

Adds JSON format support alongside the existing INI files.
Uses only the Python standard library — no external dependencies.
```

```
fix(core): prevent off-by-one in tokenize()
```

```
chore(build): update pyproject.toml for new module
```

### 11.5 Breaking Changes

Mark backward-incompatible changes with `!` or a footer:

```
feat(api)!: change return type of parse() to dict

BREAKING CHANGE: parse() previously returned a tuple;
it now returns a dict.
```

> **Source**: [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)

---

## 12. Branching Strategy

Adopt **GitHub Flow** — a lightweight single-main-branch strategy.

### 12.1 Principles

- `main` is **always in a deployable state** — which is why only
  **verified** work reaches it (§5.1 Verification Gate)
- Work happens on **separate branches** cut from `main`
- Changes are merged into `main` via **Pull Requests**
- **Commit, push, PR, and merge only after the work is verified.** An
  unverified branch may exist locally; it may not be pushed, proposed,
  or merged
- **Delete branches after merging**
- **Open PRs even when working solo** (for self-review and history tracking)
- **Prefer the `gh` CLI over raw `git` whenever possible.** Use `gh` for any GitHub-side operation (issues, PRs, reviews, releases, repo inspection — e.g. `gh issue create`, `gh pr create`, `gh pr merge`, `gh release create`). Reserve plain `git` for local version control that `gh` does not cover (staging, commits, local branches). This keeps the workflow consistent with §4 Task Management, which already drives issues and PRs through `gh`.

### 12.2 Branch Naming

```
<type>/<short-description>
```

Examples:
- `feature/csv-parser`
- `feature/python-bindings`
- `fix/memory-leak-in-loader`
- `fix/issue-42`
- `refactor/error-handling`
- `docs/api-reference`

### 12.3 Standard Workflow

```bash
# 1. Get latest main
git checkout main
git pull origin main

# 2. Create a working branch
git checkout -b feature/csv-parser

# 3. Work and commit
git add .
git commit -m "feat(parser): add CSV reader"

# 4. Push to remote
git push origin feature/csv-parser

# 5. Open a PR on GitHub → review → merge

# 6. Clean up locally after merge
git checkout main
git pull origin main
git branch -d feature/csv-parser
```

> **Source**: [GitHub Flow Documentation](https://docs.github.com/en/get-started/using-github/github-flow)

---

## 13. .gitignore

Cover Python build/cache artifacts plus standard editor and OS files. Use GitHub's official Python template as a base.

### 13.1 Base Template

```gitignore
# ===== Python =====
__pycache__/
*.py[cod]
*$py.class
*.egg-info/
*.egg
.eggs/
build/
dist/
.pytest_cache/
.ruff_cache/
.mypy_cache/
.coverage
htmlcov/
.tox/

# ===== Virtual environments =====
.venv/
venv/
env/

# ===== Editor / OS =====
.vscode/
.idea/
*.swp
*.swo
.DS_Store
Thumbs.db

# ===== Secrets =====
.env
.env.local
*.key
*.pem
```

### 13.2 Global .gitignore

Keep OS/editor-specific files in a personal `~/.gitignore_global`:

```bash
git config --global core.excludesfile ~/.gitignore_global
```

> **Source**: [GitHub Official .gitignore Template (Python)](https://github.com/github/gitignore/blob/main/Python.gitignore)

---

## 14. Versioning

Follow **Semantic Versioning (SemVer)**.

### 14.1 Format

```
MAJOR.MINOR.PATCH
```

| Component | When to increment |
|---|---|
| **MAJOR** | Backward-incompatible changes |
| **MINOR** | Backward-compatible new features |
| **PATCH** | Backward-compatible bug fixes |

### 14.2 Mapping to Conventional Commits

- `fix:` → **PATCH** bump
- `feat:` → **MINOR** bump
- `BREAKING CHANGE` → **MAJOR** bump

### 14.3 Tagging

```bash
# Create an annotated tag (recommended)
git tag -a v0.1.0 -m "Initial release"

# Push the tag
git push origin v0.1.0

# Push all tags
git push origin --tags
```

### 14.4 Initial Development

- `0.y.z` is for initial development — the public API is considered unstable
- The first stable release should be `1.0.0`

> **Source**: [Semantic Versioning 2.0.0](https://semver.org/)

---

## 15. Pull Request Guidelines

### 15.1 Title

Use the same Conventional Commits format as commit messages:

```
feat(parser): add JSON config loader
```

### 15.2 Description Template

```markdown
## Changes
- Brief summary of what changed

## Why
- Motivation behind the change

## Testing
- How the change was verified: the exact commands run and their real
  output. For hardware, state the device, the date, and that the
  operator was present (§5.1). Write "NOT VERIFIED" explicitly if a
  path could not be exercised — such a PR must not be merged.

## Related Issues
Closes #42
```

### 15.3 Size

- Keep PRs **under 400 lines** when possible (for effective review)
- Split large changes into multiple PRs

---

## 16. Git Automation (Optional)

Use **pre-commit** for automated style checks and formatting.

### 16.1 Installation

```bash
pip install pre-commit
```

### 16.2 Example `.pre-commit-config.yaml`

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files

  # Python
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
```

### 16.3 Enable Hooks

```bash
pre-commit install
```

Checks and formatting will now run automatically on `git commit`.

> **Source**: [pre-commit Documentation](https://pre-commit.com/)

---

## 17. References (Git Convention)

### Primary Sources (Specifications / Official Docs)

| Item | URL |
|---|---|
| Conventional Commits | https://www.conventionalcommits.org/ |
| GitHub Flow | https://docs.github.com/en/get-started/using-github/github-flow |
| Semantic Versioning | https://semver.org/ |
| GitHub .gitignore Templates | https://github.com/github/gitignore |
| pre-commit | https://pre-commit.com/ |

### Learning Resources

| Resource | URL |
|---|---|
| Pro Git (free book) | https://git-scm.com/book/en/v2 |
| MIT Missing Semester — Version Control | https://missing.csail.mit.edu/2020/version-control/ |
| Oh Shit, Git!?! (recovery guide) | https://ohshitgit.com/ |
| Learn Git Branching (interactive) | https://learngitbranching.js.org/ |

### Commit Message Writing Guides

| Resource | URL |
|---|---|
| Tim Pope, "A Note About Git Commit Messages" | https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html |
| Chris Beams, "How to Write a Git Commit Message" | https://cbea.ms/git-commit/ |
