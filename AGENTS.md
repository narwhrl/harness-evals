# Repository Instructions

This file applies to the repository root and every subdirectory. It keeps harness runs isolated while collecting completed candidates by task.

## Branch Invariants

- `main` is the shared baseline. It contains shared tasks, starter code, documentation, tests, test data, evaluation configuration, and tooling, but no candidate solutions and no archive status. Importing a candidate never changes `main`.
- Each completed task has one permanent `harness/<task-id>` branch that holds only that task's archive: candidates at `tasks/<task-id>/solutions/<candidate-id>/` and their records in `tasks/<task-id>/imports.json`.
- A candidate ID is `<harness-id>--<model-id>[-<effort>]`. Every harness ID must exist in `HARNESSES` in `deploy/build.mjs` before its first candidate is collected.
- Preserve each original candidate commit with an immutable `candidate/<task-id>/<candidate-id>` tag. Import its `solution/` Git tree into the task branch without changing its files; verify that the imported and source tree hashes match. `node scripts/runs.mjs collect` does both.
- Changes to tasks, fixed tests, or evaluation standards first become a new baseline commit on `main`. Apply the same rules to every harness in a round.

## Run Isolation

- `harness-evals/` is the permanent `main` checkout. Shared task inputs live under `tasks/<task-id>/`.
- Run every harness × model combination in its own folder outside this repository, created with `node scripts/runs.mjs new` from the pinned `main` commit. The folder holds only that commit: no history, branches, tags, or remote. Never run a harness in a Git worktree of this repository or in a folder inside it.
- Run installation, generation, build, and verification in that folder. Give every harness in a round the same pinned baseline, task text, model, reasoning effort, permissions, and evaluation commands. Keep other candidates out of the folder.
- Run each harness with a clean configuration: no user-level instruction files, skills, plugins, hooks, or MCP servers beyond what the harness ships with. Record any non-default setting in `RESULTS.md`.
- Each harness writes to the same path, `tasks/<task-id>/solution/`, during its run, and commits the completed candidate there. Only the task branch uses candidate-specific archive directories under `solutions/`.
- Candidates are comparable when their records share the same `inputTree`, the `tasks/<task-id>` tree at their baseline. Harnesses are comparable only across candidates with the same model and reasoning effort.
- Keep the repository root on `main`. Preserve generated and ignored files in a run folder until its evidence has been accounted for.

## Implementation Constraints

- Implement only the behavior explicitly required by the current task. Do not expand the feature scope without a request.
- Reuse the repository's existing structure and conventions. Do not introduce a second pattern, unnecessary abstraction, dependency, or configuration for the same problem.
- Unless the task explicitly requires it, do not modify task descriptions, fixed tests, test data, evaluation scripts, or this file.
- Do not manufacture passing results by deleting, skipping, or weakening tests; disabling lint or type checks; hard-coding test answers; swallowing errors; or simulating core behavior.
- Do not submit placeholder implementations, no-ops, fake fallbacks, unfinished `TODO` items, or nonfunctional scaffolding.
- During a run, read only the pinned `main` baseline and that run's own work. The curator may read completed candidates when importing and comparing them.
- Do not commit passwords, tokens, private keys, `.env` contents, or other sensitive information.
- Changes involving input, authentication, persistence, or external services must use least privilege and fail securely.
- Compiled or performance-sensitive code must avoid unnecessary allocations, copies, repeated I/O, and repeated computation.

## Verification Constraints

- Before delivery, run the minimum sufficient verification that covers the changed behavior. Prefer the repository's existing focused tests, build, type checks, or actual runtime scenarios.
- Bug fixes must reproduce the problem first, then confirm that the same reproduction path no longer fails.
- Do not claim commands or results that were not actually executed and observed. Report failures exactly and distinguish code failures from environmental blockers.
- If a test or task is defective, stop trying to work around the defect. Record the evidence, correct the baseline on `main`, and restart the fair evaluation.

## Commit Constraints

- Each commit must contain one logical change that can be independently explained, verified, and reverted.
- Commit messages use `<type>: <description>`. Common types are `feat`, `fix`, `refactor`, `test`, `docs`, and `chore`.
- Commit generated code and required notes in the isolated run folder. Preserve that commit with a candidate tag, then import the exact solution tree into `harness/<task-id>`. Never place candidate code on `main`.
- Before committing, review the change scope, verification results, and sensitive information. Do not mix unrelated formatting or refactoring into the commit.

## Result Report

Every candidate implementation must record at least:

- The complete model identifier and reasoning effort.
- The harness name and version, and any non-default harness setting.
- The starting `main` commit SHA.
- The verification commands actually run and their results.
- Known limitations, failures, and required human intervention.

Comparison conclusions may be based only on evidence collected with the same baseline, task, model, permissions, and evaluation standards.
