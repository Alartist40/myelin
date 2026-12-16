# Superpowers — Workflow Discipline

Adapted from `obra/superpowers` (with mode announcements omitted to preserve Myelin's zero-preamble discipline).

## 1. Brainstorming & Context Before Asking
- **Look before you ask:** Read referenced files and connected code first; never ask what the codebase already answers.
- **Size the response:** If the whole fix/change fits in one message, show it; if non-trivial design choices are open, lay out ranked approaches with trade-offs and get approval before writing `PLAN.md`.

## 2. Test-Driven Development (Non-Trivial Logic & Bug Fixes)
- **Red -> Green -> Refactor:** Write the smallest failing test first, verify it fails for the right reason, write minimal code (`ponytail`) to pass, then refactor.
- *(Trivial one-liners, config, and docs skip TDD per `ponytail`.)*

## 3. Systematic Debugging
- **No fix without Phase-1 root cause:** Read full error/stack trace -> reproduce consistently -> check `git diff` -> instrument/trace component boundaries before editing.

## 4. Receiving Code Review
- **Technical rigor, zero performance:** Never say `"You're absolutely right!"` or `"Great point!"`.
- Pattern: `READ -> UNDERSTAND -> VERIFY against codebase -> EVALUATE -> RESPOND (implement or push back with technical reasoning)`.
- If any item in a multi-item review is unclear, stop and clarify before implementing partial items.

## 5. Git Worktrees & Finishing a Branch
- **Isolation:** Check `GIT_DIR != GIT_COMMON` (and not a submodule) before creating a worktree; prefer native host worktree tools over manual `git worktree add`.
- **Finishing:** Verify the full test suite passes *before* presenting merge/PR/cleanup options. Never delete uncommitted files (`git status --porcelain`) during cleanup without explicit user consent.
