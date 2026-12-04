# MoFaCTS Config Repo Agent Guide

## Purpose
- Repository: `C:\dev\mofacts_config`
- Holds MoFaCTS configuration and content definitions, including TDF-related structures consumed by application code.
- Store all TDF lesson packages in this canonical repository. Keep editable TDF/stimulus JSON and supporting source files in lesson folders, and put upload ZIP files directly at `C:\dev\mofacts_config`, not inside the lesson folders. Authoring work directories are not the canonical package store.
- This repository is passive storage. It has no active role in the application and requires no manifest, repository-wide content validation, or pre-commit/pre-push content checks.
- MoFaCTS owns content validation when files are uploaded into the application. Run local content validators, audits, or review utilities only when the user explicitly requests those checks; storing, converting, committing, or pushing files does not authorize them.
- Stored generators and other utilities are invoked only for explicitly requested work. Do not add automatic validation calls, hooks, watchers, or CI jobs to this repository.

## Repo Selection Rule
- Do not assume the current working directory is the correct repo for the task.
- Choose the repo based on feature ownership first, then use the current directory only if it matches that ownership.
- For runtime behavior, UI rendering, themes, transitions, Svelte components, state machines, or application logic, switch to `C:\dev\MoFaCTS` and prefer `mofacts/`.
- Stay in this repo when the task is about configuration content, TDF definitions, schemas, payload values, or sync workflows.
- When a task spans repos, start in the primary owning repo and inspect sibling repos for compatibility as needed.

## Sibling Repositories In This Workspace
- `C:\dev\MoFaCTS` (main application code)
- `C:\dev\MoFaCTS.wiki` (documentation)

## When To Inspect Siblings
- If config fields, names, schemas, payload structures, or required values change, inspect `mofacts` to verify runtime compatibility.
- If TDF field names or required structures change, confirm the application still expects the same definitions.
- If config behavior or setup expectations change, inspect `mofacts.wiki` for required doc updates.

## Cross-Repo Coordination Is Expected
- Do not assume this repo is self-contained.
- Application code and configuration definitions must evolve together.
- If a file is necessary to complete the task correctly, work in it even if it was not part of the initially expected file set.
- Do not comment on unrelated local diffs, pre-existing modified files, or surprising worktree state unless they materially conflict with the task or create real risk.

## Deployment Server Roles
- Staging2 is the agent testing and qualification server. Production promotion goes directly from qualified staging2 to production.
- Regular staging is the user preview server. Update it or run agent tests there only when explicitly requested; a production request does not authorize either.
- Follow the current MoFaCTS root agent guide. Earlier two-staging-server release sequences were superseded by the user on 2026-12-04.

## Commit And Push Procedure
- Config content does not contain live API keys. Use the normal Git commit and push workflow.
