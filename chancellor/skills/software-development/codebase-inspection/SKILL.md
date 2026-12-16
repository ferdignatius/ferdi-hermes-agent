---
name: codebase-inspection
description: "Use when auditing repos. Verify baseline and scope."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [LOC, Code Analysis, pygount, Codebase, Metrics, Repository]
    related_skills: [github]
---

# Codebase Inspection

Audit what a checkout actually does before proposing changes. Use `pygount` only when size or composition is part of the deliverable.

## Pre-implementation audit and PRD

1. Pin the local baseline: `git status --short --branch`, `git log -1 --format='%h %s'`, `git remote get-url origin`, and `git ls-files`. If the user supplies a checkout and remote URL, verify their relationship and audit the actual checkout; do not substitute a remote README for local behavior. Preserve unrelated changes.
2. Compare requirements and README with entrypoints, config examples, deployment manifests, and tests. Inventory effective behavior, security controls, data/credential locations, and external contracts. Flag discrepancies as decisions rather than silently treating docs or accidental behavior as the spec. Run the declared test command if it can run without production credentials or side effects; record the result separately from untested live integrations and unmeasured performance.
3. Draft a repo-local Markdown PRD when requested: problem and operator flow, scope/non-goals, V1 behavior to preserve, proposed defaults and trade-offs, migration/rollback, and observable acceptance criteria. Cite the files behind load-bearing claims; label proposed architecture, unverified compatibility, and measured baselines separately. Keep code unchanged when the request stops at brainstorming or documentation.
4. Separate product approval from rewrite approval. Name the smallest alternative that meets the product need, and gate engine changes on a bounded parity/compatibility spike and a like-for-like baseline. Compare equivalent workload and topology; disclose when the incumbent needs multiple processes to serve the same load. Cover state persistence, isolation, and uncertain delivery outcomes where applicable. Make the go/no-go and pilot rollback conditions explicit; do not run the spike before approval when the brief reserves that decision.

## Size and composition with pygount

## When to Use

- User asks for LOC (lines of code) count
- User wants a language breakdown of a repo
- User asks about codebase size or composition
- User wants code-vs-comment ratios
- General "how big is this repo" questions

### Prerequisite for metrics only

If `pygount` is needed and absent, install it in an isolated environment (`python -m pip install pygount` inside a virtual environment). Do not install it for a behavior-only audit.

## 1. Basic Summary (Most Common)

Get a full language breakdown with file counts, code lines, and comment lines:

```bash
cd /path/to/repo
pygount --format=summary \
  --folders-to-skip=".git,node_modules,venv,.venv,__pycache__,.cache,dist,build,.next,.tox,.eggs,*.egg-info" \
  .
```

**IMPORTANT:** Always use `--folders-to-skip` to exclude dependency/build directories, otherwise pygount will crawl them and take a very long time or hang.

## 2. Common Folder Exclusions

Adjust based on the project type:

```bash
# Python projects
--folders-to-skip=".git,venv,.venv,__pycache__,.cache,dist,build,.tox,.eggs,.mypy_cache"

# JavaScript/TypeScript projects
--folders-to-skip=".git,node_modules,dist,build,.next,.cache,.turbo,coverage"

# General catch-all
--folders-to-skip=".git,node_modules,venv,.venv,__pycache__,.cache,dist,build,.next,.tox,vendor,third_party"
```

## 3. Filter by Specific Language

```bash
# Only count Python files
pygount --suffix=py --format=summary .

# Only count Python and YAML
pygount --suffix=py,yaml,yml --format=summary .
```

## 4. Detailed File-by-File Output

```bash
# Default format shows per-file breakdown
pygount --folders-to-skip=".git,node_modules,venv" .

# Sort by code lines (pipe through sort)
pygount --folders-to-skip=".git,node_modules,venv" . | sort -t$'\t' -k1 -nr | head -20
```

## 5. Output Formats

```bash
# Summary table (default recommendation)
pygount --format=summary .

# JSON output for programmatic use
pygount --format=json .

# Pipe-friendly: Language, file count, code, docs, empty, string
pygount --format=summary . 2>/dev/null
```

## 6. Interpreting Results

The summary table columns:
- **Language** — detected programming language
- **Files** — number of files of that language
- **Code** — lines of actual code (executable/declarative)
- **Comment** — lines that are comments or documentation
- **%** — percentage of total

Special pseudo-languages:
- `__empty__` — empty files
- `__binary__` — binary files (images, compiled, etc.)
- `__generated__` — auto-generated files (detected heuristically)
- `__duplicate__` — files with identical content
- `__unknown__` — unrecognized file types

## Pitfalls

1. **Always exclude .git, node_modules, venv** — without `--folders-to-skip`, pygount will crawl everything and may take minutes or hang on large dependency trees.
2. **Markdown shows 0 code lines** — pygount classifies all Markdown content as comments, not code. This is expected behavior.
3. **JSON files show low code counts** — pygount may count JSON lines conservatively. For accurate JSON line counts, use `wc -l` directly.
4. **Large monorepos** — for very large repos, consider using `--suffix` to target specific languages rather than scanning everything.
