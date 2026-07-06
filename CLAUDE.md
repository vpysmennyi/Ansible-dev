# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Self-contained methodology library (written in Ukrainian) for teams building
products with AI agents, scaling a "process-in-git" approach. No application
code — pure Markdown documentation. No build/lint/test commands exist or are
needed.

Two foundational ideas run through everything here:

- **process-in-the-core** — a project's process lives in git as a queue
  (`queue/`): waves → phases → tasks, decisions and rules alongside code.
- **company-in-the-code** — team knowledge and rules live in the repo; humans
  and agents read the same files (no separate "docs for humans" vs "prompt
  for AI").

## Structure

- `methodology/` — the actual methodology content, organized by stack
  (`cli-tools/`, `desktop-apps/`, `web-projects/`, `rust-projects/`,
  `python-projects/`, `php-projects/`, `node-typescript/`,
  `firmware-embedded/`, `hardware-pcb/`), plus cross-cutting sections:
  - `queue-anatomy/` — full spec of the queue structure itself (this is the
    normative reference; read `anatomy.md` before touching `queue/` in any
    project).
  - `agent-environment/` — how agents should operate: three-layer config
    (global → project → queue), operating rules (act-when-enough-info,
    no-tidying, grounded progress, owner gates), delegation, token economy,
    worktrees.
  - `other-stacks.md` — lighter-weight coverage of less-mature stack types.
  - `learning-philosophy.md` — team-onboarding stance (amplify individual
    strengths, don't force a uniform baseline).
- `queue/` — this repo's *own* process queue, per `queue-anatomy/`. Currently
  an **empty scaffold**: `RULES.md` has real content (commit/branching/security
  rules already apply), but `INDEX.md`, `SOURCES.md`, and `inventory.tsv` are
  still unfilled templates (`<slug>` placeholders, header-only TSV). Don't
  treat table rows there as real data.

## Editing this repo

- Content is Ukrainian; match the existing language when editing prose.
  Code samples, file names, and terms of art stay as-is.
- This is a methodology-*about*-methodology repo: `queue-anatomy/anatomy.md`
  is the spec that `queue/` here must itself conform to. If you change how
  `queue/` is structured, check it against that spec first.
- Update discipline (from `queue-anatomy/rules-template.md`): a change to a
  methodology file and the project lesson that motivated it land in the
  **same commit** — methodology must not drift from what's actually practiced.
- `queue/RULES.md` commit/branching rules already in force for this repo:
  Conventional Commits (`type(scope): subject`, ≤70 chars), one task = one
  commit, no AI-credit trailers, squash-merge forbidden, branch-per-phase
  (`W<N>/P<n>-<slug>`) merged directly to `main`.
- Security rules already in force: no secrets in git; no sensitive
  operational details (callsigns, real names, locations, units); fixtures
  must be anonymous (`alice`, `bob`, `acme-org`, `example.com`).
