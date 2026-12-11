---
name: living-project-docs
description: Keep project documentation synchronized with code, configuration, tests, architecture, and Git history. Use this skill during implementation, refactors, bug fixes, releases, or documentation sync passes to detect documentation impact, update the smallest correct set of docs, validate consistency, and record the documentation evolution in Git without staging unrelated work.
---

# Living Project Docs

Treat project documentation as a persistent, maintained knowledge layer over the repository rather than as static prose.

The repository is the evidence. Documentation is the compiled, human-readable model of that evidence. Git is the chronological record of how both evolve.

## Goals

- Keep documentation aligned with the current project state as development happens.
- Accumulate architectural and operational knowledge instead of rediscovering it each session.
- Update existing documentation before creating duplicate pages.
- Detect contradictions, stale claims, missing references, and documentation gaps.
- Make documentation changes reviewable and traceable through Git.
- Never stage, rewrite, or commit unrelated user work.

## Mental model

Map the project into four layers:

1. **Raw sources** — code, tests, configuration, schemas, migrations, build files, API definitions, scripts, and accepted external specifications. Read these as evidence.
2. **Living docs** — README files, guides, reference docs, architecture pages, runbooks, ADRs, diagrams-as-code, and other maintained project documentation.
3. **Schema** — this skill plus repository-specific instructions such as `AGENTS.md`, `CONTRIBUTING.md`, or an optional docs configuration file.
4. **History** — Git commits. Git is the append-only timeline of what changed, replacing the need for a separate documentation activity log in most repositories.

If the repository has `docs/index.md`, maintain it as the content-oriented catalog of the documentation set.

## When to run

Run this skill at a **development checkpoint**, not after every keystroke. Typical checkpoints:

- after implementing a feature;
- after changing public behavior;
- after an architectural refactor;
- after changing configuration, environment variables, dependencies, deployment, or operations;
- after changing an API, CLI, schema, protocol, or data model;
- after fixing a bug when existing docs describe the old or incorrect behavior;
- before completing a task, commit, pull request, or release;
- when explicitly asked to sync, lint, or refresh project documentation.

Purely internal refactors, formatting changes, and test-only changes usually require no documentation change unless they expose a new contract or invalidate an existing statement.

## Repository discovery

Before editing documentation:

1. Read repository-level instructions such as `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, and local README files that apply to the changed area.
2. Discover the documentation structure. Prefer existing conventions over inventing new ones.
3. Inspect Git status and identify which changes belong to the current task.
4. Determine the evidence range:
   - active uncommitted task: inspect the task-owned working-tree/staged diff against `HEAD`;
   - sync after a completed commit: inspect that commit;
   - branch/PR sync: inspect the merge-base-to-`HEAD` diff when a reliable base branch is known.
5. Read relevant existing docs before deciding what to change.

Useful Git commands include:

```bash
git status --short
git diff --name-status
git diff --cached --name-status
git diff
git diff --cached
git log -n 10 --oneline --decorate
git show --stat --oneline HEAD
```

Do not assume that every dirty file belongs to the current task.

## Classify documentation before changing it

Documentation can be **descriptive** or **normative**.

### Descriptive docs

These describe the current implementation and should normally track verified repository behavior:

- README usage sections;
- API/CLI reference;
- configuration reference;
- development setup;
- operational runbooks;
- deployment instructions;
- current architecture overviews;
- examples and tutorials.

When verified implementation changes invalidate these docs, update them.

### Normative docs

These define intent, constraints, or decisions and must not be silently rewritten merely because implementation drifted:

- product or technical specifications;
- accepted ADRs;
- compatibility contracts;
- security requirements;
- protocol requirements;
- migration guarantees.

If code conflicts with a normative document, report the mismatch. Update the normative document only when the current task explicitly changes the decision/specification or there is clear evidence that a superseding decision has been accepted.

When uncertain whether a document is normative, preserve it and surface the conflict rather than rewriting history.

## Documentation impact analysis

For each meaningful code/config change, classify its documentation impact.

| Change | Typical documentation impact |
| --- | --- |
| Public API or SDK | reference, examples, migration notes, README if entry-point usage changes |
| CLI command/flag/output | CLI reference, examples, scripts/runbooks that consume it |
| Config/env var/default | configuration reference, deployment/setup docs, examples |
| Data model/schema/migration | schema/data docs, migration guide, architecture if boundaries changed |
| Dependency/platform/runtime | setup docs, compatibility/support matrix, deployment docs |
| Architecture/module boundary | architecture docs; ADR when a durable design decision changed |
| Auth/security/permissions | security model, configuration, operations, migration notes |
| Build/release/deploy | contributor docs, release process, runbooks |
| User-visible behavior | guides, examples, troubleshooting, reference |
| Bug fix | update docs only where they encoded the buggy/old behavior or where a warning/workaround is no longer needed |
| Internal refactor | usually no docs change; update architecture only when the conceptual model changed |
| Test-only change | usually no docs change unless tests establish or clarify a contract |

The goal is the **smallest complete documentation patch**, not maximum documentation churn.

## Update workflow

### 1. Build a change model

Summarize internally:

- what changed;
- which externally meaningful contracts changed;
- which assumptions no longer hold;
- which existing docs mention the affected concepts;
- whether the change is descriptive or normative;
- which docs must change, may change, or must not change.

Use repository evidence. Do not invent behavior that is not supported by code, tests, configuration, accepted decisions, or explicit user instructions.

### 2. Search before creating

Before adding a new page:

- search README files and the docs tree for the concept;
- update the canonical existing page when one exists;
- add cross-references instead of duplicating explanations;
- create a new page only when the concept has enough independent value to deserve one.

If `docs/index.md` exists, use it to locate canonical pages and update it when pages are added, removed, renamed, or materially repurposed.

### 3. Edit for current truth

For descriptive docs:

- remove or revise stale claims;
- update commands, examples, names, defaults, paths, and outputs;
- update diagrams-as-code when the represented architecture changed;
- preserve useful historical context only when it helps migration or understanding;
- prefer stable conceptual explanations over copying implementation details that will churn frequently.

For normative docs:

- preserve accepted historical decisions;
- add a new ADR or superseding section when the decision itself changes;
- link the new decision to the superseded one when the repository uses ADRs.

### 4. Cross-reference

When a change affects multiple pages:

- keep one canonical explanation;
- link other pages to it;
- update inbound references when pages move or are renamed;
- avoid several slightly different descriptions of the same behavior.

### 5. Lint the affected documentation

Check at least:

- contradictions between edited pages;
- stale names, paths, commands, flags, API signatures, or defaults;
- broken local Markdown links where practical;
- orphaned pages introduced by moves/renames;
- references to removed modules/features;
- examples that no longer match current behavior;
- duplicated explanations that should point to a canonical page;
- normative-vs-implementation drift.

Use repository-provided documentation checks when available. Do not install new dependencies merely to lint docs unless the user or project instructions authorize it.

### 6. Review the documentation diff

Before committing:

```bash
git diff -- <doc-paths>
```

Confirm that every changed sentence is justified by the current task and that no unrelated documentation edits are included.

## Git protocol

Git safety is non-negotiable.

### Never do automatically

- `git add -A` or `git add .` in a dirty repository;
- `git reset --hard`;
- `git clean`;
- history rewriting;
- force-push;
- amending someone else's commit;
- committing unrelated working-tree changes;
- resolving merge conflicts by guessing.

### Staging

Stage explicit paths owned by the current task:

```bash
git add docs/path-a.md README.md
```

If the agent also owns code changes for the same atomic task and repository instructions permit it, code and docs may be committed together. Otherwise stage only the documentation files created or modified by this skill.

Always inspect the staged diff before commit:

```bash
git diff --cached --stat
git diff --cached
```

### Commit strategy

Choose the strategy that preserves atomic history:

**A. Same atomic commit** — preferred when the agent owns the implementation and documentation for the same task. Commit code, tests, and docs together.

**B. Documentation follow-up commit** — preferred when the implementation is already committed or when this skill is invoked as a separate synchronization pass. Commit only docs and reference the source change when useful.

**C. No commit** — use when repository instructions forbid autonomous commits, a conflict exists, ownership is ambiguous, or the documentation cannot be made correct from available evidence. Leave the patch reviewable and clearly report why no commit was created.

### Commit messages

Follow the repository's established commit convention. If none is evident, use concise messages such as:

```text
docs: sync configuration reference with runtime changes
docs: update API guide for pagination changes
docs: record worker queue architecture decision
docs: refresh deployment runbook after service split
```

For a docs-only follow-up to a specific implementation commit, optionally include in the commit body:

```text
Source-Commit: <sha>
```

Do not claim a commit succeeded until Git confirms it.

### Post-commit verification

After committing:

```bash
git status --short
git log -1 --oneline
```

Verify that:

- intended documentation changes are committed;
- unrelated files remain untouched/uncommitted;
- no accidental files were added;
- the working tree state is understood.

## ADR rules

Create or update an ADR only for durable decisions such as:

- selecting/replacing a major dependency or platform;
- changing service/module boundaries;
- changing persistence, messaging, caching, auth, or deployment architecture;
- adopting a compatibility-breaking contract;
- choosing a strategy where alternatives and tradeoffs matter.

Do not create ADRs for routine implementation details.

When replacing an accepted decision, prefer a new ADR that marks the previous decision as superseded rather than rewriting the old record.

## README discipline

Keep the root README optimized for orientation and first successful use. Do not turn it into the entire knowledge base.

Move deep material into focused docs and link to it when:

- a section becomes operationally detailed;
- architecture requires more than a concise overview;
- configuration has many options;
- API/CLI reference becomes large;
- troubleshooting grows beyond common cases.

## Optional repository conventions

When the project benefits from a structured docs layer, prefer an existing layout. If none exists, a reasonable starting point is:

```text
docs/
├── index.md
├── architecture/
├── decisions/
├── guides/
├── reference/
└── operations/
```

This is a default, not a requirement. Do not reorganize an established documentation tree without explicit justification.

An optional repository-specific config may define items such as:

```yaml
docs_root: docs
index: docs/index.md
base_branch: main
commit_strategy: auto
normative_paths:
  - docs/specs/**
  - docs/decisions/**
ignore_paths:
  - vendor/**
  - generated/**
```

Repository instructions take precedence over defaults in this skill.

## Completion report

At the end of the task, report concisely:

- which documentation was updated and why;
- any contradictions or gaps found;
- validation/lint performed;
- whether changes were committed;
- commit SHA/message when a commit was created;
- any remaining documentation risk that could not be resolved from repository evidence.

Do not dump every file read or every command executed.

## Quality gate

A documentation sync is complete only when:

- the relevant current behavior is documented;
- obsolete claims affected by the task are removed or corrected;
- normative documents were not silently rewritten to hide implementation drift;
- cross-references remain coherent;
- the docs diff contains no unrelated changes;
- repository-provided checks pass, or failures are reported;
- Git staging contains only intended files;
- the resulting commit strategy preserves a clear relationship between implementation and documentation.

## Failure modes to avoid

- Updating only the README while deeper docs remain stale.
- Generating a new page for every task instead of maintaining canonical pages.
- Treating code as permission to rewrite product/specification intent.
- Copying large code fragments into docs that will immediately drift.
- Writing documentation from commit-message wording without verifying the actual diff.
- Creating noisy docs commits for changes with no documentation impact.
- Mixing unrelated user edits into an automated commit.
- Using Git history as a substitute for current documentation, or current documentation as a substitute for decision history.

## Guiding principle

Development changes the project's reality. This skill keeps the project's documented model of that reality synchronized, connected, reviewable, and historically traceable.
