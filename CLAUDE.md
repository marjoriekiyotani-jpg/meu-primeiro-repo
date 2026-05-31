# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a learning repository ("Meu Primeiro Repositório" / "My First Repository") created
to practice the GitHub workflow: commits, branches, and Pull Requests. It currently contains
only `README.md` (written in Portuguese) — there is no application code, build system, test
suite, or package manifest.

The primary language for documentation and commit messages in this repo is **Portuguese**.
Match the existing language when editing `README.md` or writing commit messages.

## Repository State

- `README.md` — the only content file. Describes the project's purpose and a contribution
  guide.
- No build, lint, run, or test commands exist. Do not invent or assume a toolchain; if a task
  implies one is needed, confirm with the user first.

## Workflow Conventions

The README documents the intended contribution flow (and `git log` confirms it has been
followed in practice):

1. Create a branch for the change.
2. Commit the changes.
3. Open a Pull Request describing what changed.

History shows feature branches merged into `main` via PR (e.g. `corrige-readme` → PR #1),
so prefer this branch-and-PR pattern over committing directly to `main`.
