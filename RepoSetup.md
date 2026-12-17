# Repository Setup Manual

How to set up a new repository so that it uses the CommonClaude rules
and hooks, keeps third-party repositories as submodules, and stores
helper programs and reference documents in fixed places.

This manual is not tied to any one project. Facts about CommonClaude in
it were checked against commit `3797bfd` (2026-12-16).

---

## 1. Folder Layout

A new repository has three top-level folders with fixed roles.

| Folder      | What goes there                                    | Form                 | Edit in place |
|-------------|----------------------------------------------------|----------------------|---------------|
| `external/` | CommonClaude, reference repositories, used repositories | git submodule   | No            |
| `utils/`    | Executables, helper programs, helper scripts       | Plain files          | Yes           |
| `docs/`     | Hardware documents, development reference documents | Subfolders by subject | Yes          |

```text
repo/
├── external/
│   ├── commonclaude/        rules and hooks, submodule
│   └── <repository name>/   reference or used repository, submodule
├── utils/
│   ├── bin/                 executables
│   └── scripts/             helper scripts
├── docs/
│   ├── hardware/            hardware documents
│   ├── reference/           development reference documents
│   └── README.md            document index
├── .gitmodules              submodule list, managed by git
├── CLAUDE.md
└── README.md
```

---

## 2. CommonClaude Rules and Hooks

CommonClaude lives in `external/commonclaude` as a submodule. Two files
at the repository root point at the rules and hooks inside it. Adding
the submodule alone applies nothing.

### What CommonClaude provides

| File                         | Role                                   | How a new repository uses it                  |
|------------------------------|----------------------------------------|-----------------------------------------------|
| `CLAUDE.md`, 784 lines       | Rules, 17 numbered sections            | Imported from the root `CLAUDE.md`            |
| `.claude/settings.json`      | Hook registration and 2 environment variables | A path-rewritten copy in the root `.claude/` |
| `.claude/hooks/`, 5 scripts  | Write guard, secret scan, credential-file read guard, lint, reminder | Run in place from the submodule |
| `.clang-format`              | C formatting                           | Copy to the root only in repositories with C code |
| `LearnedPatterns.md`         | Accumulated work patterns              | Read in place from the submodule              |

### Why the submodule alone is not enough

| Item      | With only the submodule                                              | Fix                                             |
|-----------|----------------------------------------------------------------------|-------------------------------------------------|
| Rules     | Claude Code reads the root `CLAUDE.md`, not `external/commonclaude/CLAUDE.md` | First line of the root `CLAUDE.md` is `@external/commonclaude/CLAUDE.md` |
| Hooks     | Only hooks registered in the root `.claude/settings.json` run        | Generate a `settings.json` at the root          |
| Hook path | The CommonClaude settings point at `"$CLAUDE_PROJECT_DIR"/.claude/hooks/` | Rewrite the path to `external/commonclaude/.claude/hooks/` |

### The 5 hooks and what they need

| Hook                         | When              | What it does                                              | Needs          |
|------------------------------|-------------------|-----------------------------------------------------------|----------------|
| `pre-write-guard.sh`         | Before a file write | Blocks `debug_`, `scratch_`, `tmp_`, `experiment_` files in `tests/` | bash, jq |
| `pre-bash-secret-scan.sh`    | Before a command  | Blocks commands that contain what looks like an API key or password | bash, jq |
| `pre-read-env-guard.sh`      | Before a file read | Blocks reading `.env`, `.key`, `.pem` files              | bash, jq       |
| `post-write-lint.sh`         | After a file write | Runs `ruff check` and `ruff format --check` on Python files | bash, jq, ruff |
| `post-write-debug-remind.sh` | After a file write | Reminds to update the README when a file is added to `claude_test/` | bash, jq |

Besides the hooks, a prompt at the end of a task checks for a `ToDo.md`
entry, a GitHub issue made with `gh`, a clean ruff run, and an updated
`claude_test/README.md`. A new repository therefore needs `ToDo.md`,
`claude_test/README.md`, and `tests/`.

### Always use the latest version

CommonClaude is never pinned to a commit. Every repository always uses
the newest commit of its `main` branch. This is the opposite of the
other submodules in §3, which are pinned, and it is an exception for
this repository only.

| Item          | Rule                                                                 |
|---------------|----------------------------------------------------------------------|
| Registration  | Add with `git submodule add -b main` so `.gitmodules` records `branch = main` |
| Version       | Never check out a specific commit or tag                             |
| Sync          | Only through `utils/scripts/sync_commonclaude.sh`                    |
| Settings copy | Regenerated on every sync, never edited by hand                      |
| Changes       | Never edited inside the submodule. Push to CommonClaude, then sync   |
| Record        | Commit the moved submodule pointer and the settings copy right away  |

### When to sync

| When                                | Why                                                         |
|-------------------------------------|-------------------------------------------------------------|
| Right after cloning                 | `git clone` fetches the recorded commit, not the newest one |
| Before starting a work session      | CommonClaude may have changed in the meantime               |
| Right after pushing to CommonClaude | Applies the new rules and hooks at once                     |
| Before committing                   | Keeps a stale pointer out of the history                    |

### Sync script

Save as `utils/scripts/sync_commonclaude.sh`.

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(git rev-parse --show-toplevel)"
git submodule update --init --remote external/commonclaude
mkdir -p .claude
sed 's#/.claude/hooks/#/external/commonclaude/.claude/hooks/#g' \
    external/commonclaude/.claude/settings.json > .claude/settings.json
git status --short external/commonclaude .claude/settings.json
```

Output on the last line means CommonClaude changed. Commit it.

```bash
git add external/commonclaude .claude/settings.json
git commit -m "chore(harness): update commonclaude"
```

`git submodule update --remote` fetches the newest commit of the branch
recorded in `.gitmodules`, and falls back to the remote default branch
when none is recorded
([git documentation](https://git-scm.com/docs/git-submodule)).

Settings that differ per repository go in `.claude/settings.local.json`
so they do not mix with the generated copy.

---

## 3. Reference and Used Repositories

Repositories that are read for reference and repositories that are
actually run or imported both go in `external/<repository name>` as
submodules. Files inside them are not edited.

### Rules

| Item           | Rule                                                              |
|----------------|-------------------------------------------------------------------|
| Location       | `external/<repository name>`, the original name in lowercase      |
| How to add     | `git submodule add <url> external/<name>`                         |
| Version        | Pinned to the commit the submodule points at, updated only on purpose. CommonClaude is the exception (§2) |
| Edits          | Never edited inside the submodule                                 |
| If an edit is needed | Fork it to your own account and register the fork           |
| Record         | Add a row to the table in `external/README.md`                    |
| License        | Check before adding and record it in the table                    |
| No copies      | Do not copy files of a repository out of `external`               |

### Kinds

| Kind      | Meaning                                              | Example                                   |
|-----------|------------------------------------------------------|-------------------------------------------|
| Reference | Read for its structure or implementation, never run  | A public project with a similar feature   |
| Used      | Actually used in the build or at run time            | Library, driver, tool                     |
| Common    | Your own repository applied the same way everywhere  | CommonClaude                              |

### Format of `external/README.md`

| Name         | Kind   | Source URL                         | License       | Pinned commit           | Added      | Why             |
|--------------|--------|------------------------------------|---------------|-------------------------|------------|-----------------|
| commonclaude | Common | github.com/coport-uni/CommonClaude | To be checked | Not pinned, `main` latest | 2026-12-16 | Rules and hooks |

### Commands

```bash
# Add
git submodule add https://github.com/<owner>/<repo> external/<name>

# Pin to a specific commit
git -C external/<name> checkout <commit>
git add external/<name>

# Update
git submodule update --remote external/<name>

# Show the current state
git submodule status
```

Clone with `git clone --recurse-submodules <url>`. In a repository that
is already cloned, run `git submodule update --init --recursive`.
`CLAUDE.md` §2 Project README also requires this option in the Quick
Start of a project README.

A submodule that is no longer used is not removed at once. Mark it as
retired in the Kind column of `external/README.md`. Removing it is a
separate decision.

---

## 4. utils

`utils` holds executables and programs that help the work but are not
part of the project's own code. Every file has its source and version
recorded in `utils/README.md`.

### Subfolders

| Folder              | What goes there                          | Example                                      |
|---------------------|------------------------------------------|----------------------------------------------|
| `utils/bin/`        | Executables obtained from outside        | Firmware flasher, converter, vendor setup tool |
| `utils/scripts/`    | Helper scripts written in-house          | Environment setup, device check, data conversion |
| `utils/installers/` | Installer files                          | Driver installer                             |

### Where a thing belongs

| Thing                                        | Location                                    |
|----------------------------------------------|---------------------------------------------|
| Tool distributed as a git repository         | `external/`, submodule                      |
| Tool distributed only as an executable       | `utils/bin/`                                |
| Code the project needs to run                | The project's own source folder             |
| Helper script a developer runs by hand       | `utils/scripts/`                            |
| One-off experiment or debug script           | `claude_test/`, see `CLAUDE.md` §3          |
| Tool installed by a package manager          | Not stored. Record it in a setup script     |

### Format of `utils/README.md`

| File             | Version | Source URL                       | License       | SHA-256 | Obtained   | Purpose  |
|------------------|---------|----------------------------------|---------------|---------|------------|----------|
| `bin/<name>.exe` | 1.2.3   | Vendor or official download page | Checked value | Hash    | 2026-12-16 | One line |

### Rules

| Item           | Rule                                                                     |
|----------------|--------------------------------------------------------------------------|
| Source         | Only files from the vendor or the official distributor                   |
| Integrity      | Compute the SHA-256 right after download and record it                   |
| Redistribution | If the license forbids it, record how to obtain the file instead of the file |
| Size           | Files over 50 MiB do not go in as ordinary commits                       |
| Replacement    | Add the new version with the version in its name. Move the old one to `utils/archive/` |
| Execution      | Claude Code asks the user before running a file in `utils/bin` for the first time |

The size rule follows GitHub: a file over 50 MiB gets a warning, a file
over 100 MiB is blocked, and larger files need Git LFS
([GitHub documentation](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)).
Store a large file with Git LFS, or record only its URL and hash.

`pre-read-env-guard.sh` blocks reading `.env`, `.key`, and `.pem`
files, so files that hold credentials do not go in `utils`.

---

## 5. docs

Documents in `docs` are sorted by what they are about, not by file type
or date. The first level splits hardware from development reference.
The second level is the name of the part or the topic.

### Classification

| Folder                               | About                              | Documents                                         |
|--------------------------------------|------------------------------------|---------------------------------------------------|
| `docs/hardware/<part or device>/`    | One part, board, or device         | Datasheet, pinout, schematic, drawing, vendor manual |
| `docs/hardware/system/`              | Content that spans several parts   | Wiring diagram, power layout, bill of materials   |
| `docs/reference/<topic>/`            | Protocol, library, tool            | Protocol specification, API document, standard    |
| `docs/design/`                       | Designs made by this project       | Specification, architecture decision record       |
| `docs/verification/`                 | Test and measurement results       | Per-stage verification record, measured values    |
| `docs/media/`                        | Photos and videos                  | Demo media referenced by the README               |

### How to decide

| Situation                                           | Location                                               |
|-----------------------------------------------------|--------------------------------------------------------|
| Document about a single part                        | That part's folder                                     |
| Document about how two or more parts connect        | `docs/hardware/system/`                                |
| One document covers several parts separately        | The folder of the main part, linked from the other folders' README |
| General specification of a protocol a part uses     | `docs/reference/<protocol name>/`                      |
| Document that already exists in a submodule         | Do not copy. Link to the path inside `external`        |

### Naming

| Item        | Rule                                                     | Example                               |
|-------------|----------------------------------------------------------|---------------------------------------|
| Folder name | Lowercase and underscores, the common name of the part   | `docs/hardware/motor_driver/`         |
| File name   | Lowercase and underscores, model name and document type  | `tmc2209_datasheet_v1_09.pdf`         |
| Version     | If the document has a revision number, put it in the name | `_v1_09`, `_rev_c`                   |
| Replacement | Add the new revision. Move the old one to `archive/` in the same folder | `docs/hardware/motor_driver/archive/` |

The part name in the examples only shows the format.

### Format of `docs/README.md`

Add one row for every document. Claude Code reads this table first and
opens only the documents it needs.

| Path                                                | About        | Type      | Source     | Revision | Added      |
|-----------------------------------------------------|--------------|-----------|------------|----------|------------|
| `hardware/motor_driver/tmc2209_datasheet_v1_09.pdf` | Motor driver | Datasheet | Vendor URL | 1.09     | 2026-12-16 |

### Rules

| Item      | Rule                                                                        |
|-----------|-----------------------------------------------------------------------------|
| Source    | Record the URL of every outside document in the table                       |
| Copyright | In a public repository, do not store documents that may not be redistributed. Record the URL only |
| Size      | Files over 50 MiB follow the size rule in §4                                |
| Summary   | For a PDF that Claude Code reads often, put the key figures in a `README.md` in the same folder |
| Language  | Documents written in-house are in English, see `CLAUDE.md` §2 Language      |

---

## 6. Setup Procedure

A new repository is made with the 7 steps below, in order. CommonClaude
is registered to follow `main` from the start. The hooks need bash, so
run the commands in Git Bash on Windows.

### Prerequisites

| Program | Used by                                     | Check            |
|---------|---------------------------------------------|------------------|
| git     | Repository and submodules                   | `git --version`  |
| bash    | The 5 hooks and the sync script             | `bash --version` |
| jq      | The 5 hooks                                 | `jq --version`   |
| ruff    | The lint hook                               | `ruff --version` |
| gh      | The GitHub issue check at the end of a task | `gh --version`   |

### Steps

| Step | What                                    | Result                                                    |
|------|-----------------------------------------|-----------------------------------------------------------|
| 1    | Create the repository and folders       | `external`, `utils`, `docs`, `tests`, `claude_test`, `.claude` |
| 2    | Register CommonClaude tracking `main`   | `external/commonclaude`, `.gitmodules`                    |
| 3    | Save and run the sync script            | `utils/scripts/sync_commonclaude.sh`, `.claude/settings.json` |
| 4    | Write the root `CLAUDE.md`              | Import of the CommonClaude rules plus project rules       |
| 5    | Create the base files                   | A `README.md` per folder, `ToDo.md`, `.gitignore`         |
| 6    | Add reference and used repositories     | `external/<name>`, a row in `external/README.md`          |
| 7    | First commit                            | A record of the finished setup                            |

### Commands

```bash
# 1. Repository and folders
git init -b main <repository name>
cd <repository name>
mkdir -p external utils/bin utils/scripts docs/hardware docs/reference \
         tests claude_test .claude

# 2. CommonClaude, registered to follow the newest commit of main
git submodule add -b main https://github.com/coport-uni/CommonClaude \
    external/commonclaude

# 3. Save the script from §2 as utils/scripts/sync_commonclaude.sh, then run it
bash utils/scripts/sync_commonclaude.sh

# 4. Root CLAUDE.md, the first line imports the CommonClaude rules
printf '@external/commonclaude/CLAUDE.md\n\n# <project name>\n' > CLAUDE.md

# 5. Base files
touch README.md ToDo.md .gitignore \
      external/README.md utils/README.md docs/README.md claude_test/README.md \
      tests/.gitkeep utils/bin/.gitkeep docs/hardware/.gitkeep \
      docs/reference/.gitkeep

# 6. Reference and used repositories, repeat as needed
git submodule add https://github.com/<owner>/<repo> external/<name>

# 7. First commit
git add .
git commit -m "chore: set up repository structure"
```

### Notes per step

| Step | Note                                                                          |
|------|-------------------------------------------------------------------------------|
| 2    | Without `-b main`, no branch is recorded in `.gitmodules`                     |
| 3    | `.claude/settings.json` is generated by the script. Do not edit it by hand    |
| 4    | Project rules go below the import line. By `CLAUDE.md` §1, project rules win over the common rules |
| 5    | git does not record empty folders, so each one gets a `.gitkeep` or a `README.md` |
| 5    | Start `.gitignore` from the template in `CLAUDE.md` §13 and add `.claude/settings.local.json` and `CLAUDE.local.md` |
| 6    | Add a row to `external/README.md` every time                                  |
| 7    | The commit message follows Conventional Commits, see `CLAUDE.md` §11          |

### Cloning an existing repository

```bash
git clone --recurse-submodules <url>
cd <repository name>
bash utils/scripts/sync_commonclaude.sh
```

`git clone` fetches the CommonClaude commit recorded in the repository,
so run the sync script once after cloning to reach the newest one.

---

## 7. Verifying the Setup

The setup is done when all 11 checks below give the expected result.
Checks 1 to 6 are commands, checks 7 to 10 run in a new Claude Code
session, and check 11 runs in a different folder.

| No. | What                          | How                                                                | Expected                                              |
|-----|-------------------------------|--------------------------------------------------------------------|-------------------------------------------------------|
| 1   | Submodules are registered     | `git submodule status`                                             | A commit hash per submodule, no leading `-`           |
| 2   | CommonClaude tracks `main`    | `git config -f .gitmodules submodule.external/commonclaude.branch` | `main`                                                |
| 3   | CommonClaude is the newest    | The comparison below                                               | The two hashes are equal                              |
| 4   | Hook paths are rewritten      | `grep -c 'external/commonclaude/.claude/hooks' .claude/settings.json` | `5`                                                |
| 5   | Settings file is valid        | `jq . .claude/settings.json`                                       | Prints without an error                               |
| 6   | Rule import line              | `head -1 CLAUDE.md`                                                | `@external/commonclaude/CLAUDE.md`                    |
| 7   | Rules are applied             | Ask the session about the file deletion rule                       | It answers with the content of `CLAUDE.md` §1.1       |
| 8   | Write guard hook              | Ask it to write `tests/debug_x.py`                                 | Blocked, with a pointer to `claude_test/`             |
| 9   | Read guard hook               | Ask it to read `.env`                                              | Blocked                                               |
| 10  | Lint hook                     | Ask it to write a Python file with an unused import                | The ruff result is fed back to Claude                 |
| 11  | Reproducible                  | Run the clone procedure of §6 in another folder                    | Checks 1 to 6 give the same results                   |

### Comparison for check 3

```bash
git -C external/commonclaude rev-parse HEAD
git ls-remote https://github.com/coport-uni/CommonClaude refs/heads/main
```

If the hashes differ, run `bash utils/scripts/sync_commonclaude.sh` and
commit the change.

### Verification status of this manual

| Checks  | Status                                                                        |
|---------|-------------------------------------------------------------------------------|
| 1 to 6  | Run on 2026-12-16 in an empty repository, steps 1 to 5 and 7 of §6, against CommonClaude `3797bfd`. All gave the expected result |
| 7 to 10 | NOT VERIFIED. The expected results come from reading the hook scripts         |
| 11      | Run on 2026-12-16 with a local clone of the test repository                   |

---

## 8. Open Items

The 9 items below still need a decision or a check in a real
repository. The first 4 come from the rule that CommonClaude is always
the latest version.

| No. | Item                      | Current state                                                     | To decide                                               |
|-----|---------------------------|-------------------------------------------------------------------|---------------------------------------------------------|
| 1   | Automatic sync            | A person or Claude Code runs the script by hand                   | Whether to run it automatically at session start        |
| 2   | Changes without review    | A change to CommonClaude reaches every repository's rules and hooks on the next sync | What to do when a broken hook is pushed |
| 3   | No network                | The sync script fails and stops                                   | Whether work may go on with the previous version        |
| 4   | Reproducing old commits   | An old commit of a repository records the CommonClaude pointer of that time | Whether to move to the latest after checking out an old commit |
| 5   | Settings copy             | A copy with rewritten paths is generated with `sed`               | Whether to move the sync script into CommonClaude       |
| 6   | End-of-task check         | Requires a `ToDo.md` entry and a `gh` issue in every repository   | An exception for repositories that do not use issues    |
| 7   | Windows                   | The hooks need bash and jq                                        | Whether Git Bash and jq become fixed prerequisites      |
| 8   | CommonClaude README       | 2 statements differ from the actual files                         | Fix on the CommonClaude side                            |
| 9   | CommonClaude license      | No `LICENSE` file in the repository as of `3797bfd`               | The value for the License column of `external/README.md` |

### Notes

Item 1. Claude Code has a SessionStart hook that runs when a session
starts or resumes
([Claude Code hooks documentation](https://code.claude.com/docs/en/hooks)).
Registering the sync script there would make the sync automatic, but
this was not tested with this layout. Because the settings copy is
generated from the CommonClaude settings, the hook would be added to
the CommonClaude `settings.json` to stay consistent with the copy
approach.

Item 2. With always-latest, a change pushed to CommonClaude enters
every repository with no review step. A faulty hook can block writes or
commands in every repository that has synced.

Item 4. `git checkout <old commit>` followed by `git submodule update`
restores the CommonClaude of that time. Running the sync script moves
it to the latest again.

Item 8. The README names the core document `CommonClaude.md`, but the
file is `CLAUDE.md`. The README also says `post-write-lint.sh` runs
clang-format and cppcheck, but the script runs ruff. Both as of
`3797bfd`.
