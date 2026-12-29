# ToDo

## feat/c-language-support branch creation — C language convention split

### Background
User request (2026-05-19): `main` focuses on Python; create a dedicated
C language branch `feat/c-language-support` cut from `main`. Replace
Python-specific content in `CLAUDE.md` with C equivalents grounded in
the MIT CommLab Coding and Comment Style guideline.
Reference: https://mitcommlab.mit.edu/broad/commkit/coding-and-comment-style/

### Decisions (2026-05-19)
- Branch base: `main` — `git checkout -b feat/c-language-support origin/main`
  (verified HEAD = origin/main HEAD = 43a9ae6)
- Convention depth: cite MIT guideline + minimal applied rules
  (concrete brace/indent style left for later)
- Linter / formatter: `clang-format` + `cppcheck`
- File handling: remove Python-only artifacts, add C-only artifacts,
  refresh shared metadata

### Change map (CLAUDE.md)

| Area                     | main (Python)                          | C branch                                                                |
|--------------------------|----------------------------------------|-------------------------------------------------------------------------|
| §2 Naming table          | Python `lower_case` / `CamelCase`      | C: `snake_case` (func/var), `UPPER_SNAKE` (macro/const), `PascalCase` or `_t` (type) |
| §2 TODO example          | `# TODO ...` (Python)                  | `/* TODO ... */` (C)                                                    |
| §2 Documentation         | PEP 257 / Google docstring             | Doxygen `/** @brief @param @return */`                                  |
| §3 Debug example         | `debug_servo_timing.py`                | `debug_servo_timing.c`                                                  |
| §5 Testing examples      | Python (`math.pi`, def)                | C (`M_PI`, `<math.h>`, function definition)                             |
| §6 Linting               | Ruff (`ruff check`, `ruff format`)     | `clang-format --dry-run --Werror` + `cppcheck`                          |
| §8 Exceptions docstring  | Python docstring waiver                | Doxygen block waiver                                                    |
| §11.4 Commit example     | "JSON config loader in Python"         | "JSON config loader in C"                                               |
| §13 .gitignore           | "Cover both C and Python"              | "Cover C only"; drop Python section + Python sources link               |
| §16 Git Automation       | ruff-pre-commit + mirrors-clang-format | mirrors-clang-format only (drop ruff block)                             |

### File handling

| File                     | Action                                                                |
|--------------------------|-----------------------------------------------------------------------|
| `CLAUDE.md`              | Update per change map above                                           |
| `ruff.toml`              | Delete                                                                |
| `.clang-format`          | Add (BasedOnStyle: LLVM, IndentWidth: 4, ColumnLimit: 80)             |
| `README.md`              | Update to C convention (drop Ruff/Python wording)                     |
| `ToDo.md`                | Restart on this branch (this entry only; main Python history stays on main) |
| `LearnedPatterns.md`     | Keep as-is (meta workflow patterns are language-neutral)              |
| `CLAUDECowork.md`        | Keep main content as-is                                               |

### Work items
- [x] User confirmation of this ToDo content (2026-05-19)
- [x] GitHub issue registered (#25)
- [x] `git checkout -b feat/c-language-support origin/main` (HEAD = 43a9ae6)
- [x] Verify branch reflects latest `origin/main` (HEAD/diff check)
- [x] Record this ToDo entry in `ToDo.md`
- [x] Edit `CLAUDE.md`: §2 Naming table, TODO example, Documentation
- [x] Edit `CLAUDE.md`: §3 debug example extension
- [x] Edit `CLAUDE.md`: §5 Testing examples (Python → C)
- [x] Edit `CLAUDE.md`: §6 Linting (Ruff → clang-format + cppcheck)
- [x] Edit `CLAUDE.md`: §8 Exceptions wording (docstring → Doxygen)
- [x] Edit `CLAUDE.md`: §11.4 commit example
- [x] Edit `CLAUDE.md`: §13 .gitignore template (drop Python section)
- [x] Edit `CLAUDE.md`: §16 pre-commit config (drop ruff block)
- [x] Delete `ruff.toml`
- [x] Add `.clang-format`
- [x] Update `README.md`
- [ ] Commit with Conventional Commits format
- [ ] Push branch to remote
- [ ] Open PR via `gh pr create`
- [ ] Update / close GitHub issue #25

### Follow-up (out of scope for this task)
- `.claude/hooks/post-write-lint.sh` still invokes `ruff` on Python files.
  Rewire it to call `clang-format --dry-run --Werror` and `cppcheck`
  on `*.c` / `*.h` writes. README §Automated Enforcement already reflects
  the target behavior; the script change is deferred to a separate task.

---

## 2026-07-29 — Verification Gate: no git operation before the work is verified

**Issue**: #29 · **Branch**: `docs/verification-gate`

The ruleset said how to move work through git, never when work has
earned the right to enter it. Requested by the operator after hardware
changes reached `main` without ever having run on the bench.

### Work items
- [x] Register GitHub issue (#29)
- [x] `git checkout -b docs/verification-gate origin/main`
- [x] Record this ToDo entry in `ToDo.md`
- [x] `CLAUDE.md` §5.1: new Verification Gate (mandatory; hardware needs
      a real run with the operator present; 7 rules)
- [x] `CLAUDE.md` §5.2: renumber the existing test-quality rules
- [x] `CLAUDE.md` §4 Workflow: verification is a step before the first
      commit; merge gated on a clean Testing section
- [x] `CLAUDE.md` §8: the gate is explicitly **not** waivable
- [x] `CLAUDE.md` §12.1 principles + §15.2 PR template
- [x] `README.md`: Verification Gate summary, sections renumbered
- [ ] Verify cross-references, commit, push, open PR
- [ ] Merge and close #29

---

## 2026-09-28 — Hook path guards fail on Windows checkouts

**Issue**: #31 · **Branch**: `fix/windows-hook-paths`

Found while verifying the harness of a downstream project on a Windows
11 host (Claude Code in Git Bash). Claude Code passes tool file paths
as `C:\...\tests\debug_x.py`, while `pre-write-guard.sh` and
`post-write-debug-remind.sh` match `*/tests/*` and `*/claude_test/*`
with forward-slash globs, so the guards never fire on Windows.

### Work items
- [x] Record this ToDo entry in `ToDo.md`
- [x] `git checkout -b fix/windows-hook-paths origin/main` (HEAD = ca42b88)
- [x] Normalise `file_path` backslashes to `/` in `pre-write-guard.sh`,
      `post-write-debug-remind.sh`, `pre-read-env-guard.sh` before the
      path checks
- [x] Verify each hook with both a backslash and a forward-slash
      payload (block and pass cases); output in the PR Testing section
- [ ] Register GitHub issue, commit, push, open PR
- [x] `LearnedPatterns.md` §5 entry for Windows hook paths (E4)

---

## 2026-12-11 — No file deletion; one-minute README goal

**Issue**: #33 · **Branch**: `docs/no-file-deletion`

Requested by the operator: forbid file-deletion commands in every
project (a glob-selected `rmtree` once destroyed a research folder),
and make every root README explain what the repository is and how to
use it within one minute.

### Work items
- [x] Register GitHub issue (#33)
- [x] `git checkout -b docs/no-file-deletion origin/main` (HEAD = 4390147)
- [x] Record this ToDo entry in `ToDo.md`
- [x] `CLAUDE.md` §1.1: No File Deletion
- [x] `CLAUDE.md` §2: Project README (Quick Start commands, demo media,
      plain language for readers outside the field)
- [x] Commit, push, open PR, merge (merge approved by the operator in chat)

---

## 2026-12-16 — CAD hardware inventory and print-first fastening

**Issue**: #35 · **Branch**: `docs/cad-hardware-inventory`

Requested by the operator after the D435i camera mount CAD task: the
design needed fasteners the plan never listed (M4 nuts), and nothing
recorded which hardware the operator owns. Future CAD work in any
project must start from the owned hardware.

### Work items
- [x] Register GitHub issue (#35)
- [x] `git checkout -b docs/cad-hardware-inventory origin/main` (HEAD = 2c26eb9)
- [x] Record this ToDo entry in `ToDo.md`
- [x] Add `ClaudeHardware.xlsx`: owned-hardware inventory (type, name,
      spec, link mandatory); 5 items entered, no per-project quantities
- [x] `ClaudeFusion.md` §1.1: read the inventory first, design with
      owned hardware, ask the operator when a required part is missing
- [x] `ClaudeFusion.md` §1.2: hardware usage plan in the confirmed plan
- [x] `ClaudeFusion.md` §1.5: print quantity and hardware usage tables
      in every result that delivers print files
- [x] `ClaudeFusion.md` §3.6: print-first fastening
- [x] Sync `ClaudeFusion.md` with the Claude project copy (§1.2 visual
      plan rules, §1.4 Fusion cloud backup)
- [x] Verify the workbook contents and the document references
- [x] Commit, push, open PR #36, merge (merge approved by the operator in chat)

---

## 2026-12-16 — H005 SEMS bolt dimensions in the hardware inventory

**Issue**: #37 · **Branch**: `docs/hardware-h005-dimensions`

The operator edited `ClaudeHardware.xlsx` to add the size of the HITC
SEMS bolt M6x15 (H005), which the product page does not state. The
uploaded file left "hex key 4" in the tool cell of H004 (spring nut);
the operator confirmed in chat that it belongs to H005.

### Work items
- [x] Register GitHub issue (#37)
- [x] `git checkout -b docs/hardware-h005-dimensions origin/main` (HEAD = 1456cea)
- [x] Record this ToDo entry in `ToDo.md`
- [x] H005: head/outer diameter 13, head height 9.1, tool hex key 4
      (operator-entered values); H004 tool cell back to none
- [x] H005 note: state that the three values are operator-entered
- [x] Verify the workbook by reading it back
- [x] Commit, push, open PR, merge (requested by the operator in chat)

---

## 2026-12-16 — Repository setup manual

**Issue**: #39 · **Branch**: `docs/repo-setup-manual`

The operator asked in chat for the repository setup manual, drafted in
Korean as a Claude doc, to be rewritten in English and uploaded to this
repository. It covers CommonClaude as an always-latest submodule under
`external/`, other repositories as pinned submodules, `utils/` for
executables, and `docs/` sorted by subject.

### Work items
- [x] Register GitHub issue (#39)
- [x] `git checkout -b docs/repo-setup-manual origin/main` (HEAD = 3797bfd)
- [x] Record this ToDo entry in `ToDo.md`
- [x] Write `RepoSetup.md` in English
- [x] Link it from the References section of `README.md`
- [x] Verify: run §6 steps 1 to 5 and 7 and §7 checks 1 to 6 and 11 in
      an empty repository; checks 7 to 10 need a live Claude Code
      session and are marked NOT VERIFIED in the manual
- [x] Commit, push, open PR #40 (merge left to the operator)

---

## 2026-12-17 — Windows toolchain patterns from the kakaotalk-ax fork

**Issue**: #43 · **Branch**: `docs/windows-toolchain-patterns`

The operator asked in chat to record three traps met while setting up
the `coport-uni/kakaotalk-ax` fork, a Rust project on a Windows 11
host, with these rules: the Git Bash `link` that hides the MSVC linker,
case-insensitive PowerShell variables, and the exit status of
`rustfmt --check` on standard input.

### Work items
- [x] Register GitHub issue (#43)
- [x] `git checkout -b docs/windows-toolchain-patterns origin/main` (HEAD = b5731d5)
- [x] Record this ToDo entry in `ToDo.md`
- [x] Add Q3 and Q4 to §3 and E5 to §5 of `LearnedPatterns.md`, update its header
- [x] Verify: reproduce each claim on the Windows 11 host
- [x] Commit, push, open PR #44 (merge left to the operator)

---

## 2026-12-23 — Print orientation checks; sync ClaudeFusion.md

**Issue**: #45 · **Branch**: `docs/fusion-orientation-sync`

Printing the D435i mount bracket (P1) showed that the design followed
the spec's print orientation without question: it needs supports under
three ribs, and its teardrops only work in that orientation. The
operator printed it base-down and the teardrops pointed sideways. The
operator asked to record the missed check and to bring this repository
in line with the Claude project copy of `ClaudeFusion.md`.

### Work items
- [x] Register GitHub issue (#45)
- [x] `git checkout -b docs/fusion-orientation-sync origin/main` (HEAD = b229afc)
- [x] Record this ToDo entry in `ToDo.md`
- [x] §3.1: orientation rules and the D435i P1 case
- [x] §3.7: P1 teardrop orientation note and planned revision
- [x] Sync §1.0, §1.3, §3.6, §3.8, §3.9 from the project copy (the
      operator approved publishing §1.0, which names the workstation
      and its local save path, to this public repository)
- [x] Verify structure and the figures added in §3.1
- [x] Commit, push, open PR, merge (requested by the operator in chat)

---

## 2026-12-29 — Warping countermeasure rules in ClaudeFusion.md

**Issue**: #47 · **Branch**: `docs/fusion-warping-rules`

While planning a 200 x 200 mm ABS-GF mounting plate for the FR5 on
3030 profiles, the operator asked what evidence the proposed warping
countermeasures had. Two of them had a checkable source: shortening
the longest in-plane dimension, and corner discs (mouse ears). The
operator asked in chat to record those two in `ClaudeFusion.md`, to
open a PR and merge it, and to model the discs in CAD.

### Work items
- [x] Register GitHub issue (#47)
- [x] `git checkout -b docs/fusion-warping-rules origin/main` (HEAD = 90ff915)
- [x] Record this ToDo entry in `ToDo.md`
- [x] §3.10: two rules, their sources, the measures left out, and the
      FR5 plate as a planned (not yet printed) case
- [x] Verify each claim against its source
- [x] Commit, push, open PR, merge (requested by the operator in chat)
