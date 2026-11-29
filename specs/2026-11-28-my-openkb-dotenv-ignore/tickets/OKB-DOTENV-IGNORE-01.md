---
ticket: OKB-DOTENV-IGNORE-01
title: "Replace .env with .env* and !.env.example in root .gitignore"
work_nature: implementation
project: my-openkb
execution_kind: ship
spec: 2026-11-28-my-openkb-dotenv-ignore
spec_version: "1.0"
deliverables:
  - "Root .gitignore replaces .env with .env* and !.env.example so private dotenv variants are ignored while tracked .env.example remains visible."
  - "/home/ivan/my-home/bin/myhome-project-check reports PASS dotenv-ignore and exits 0 with zero FAIL findings."
evidence:
  - "/home/ivan/my-home/bin/myhome-project-check \"$PWD\""
  - "git check-ignore -v .env .env.local .envrc sub/.env.production.local"
acceptance:
  - command: "/home/ivan/my-home/bin/myhome-project-check \"$PWD\""
    expect: "exit code 0 with PASS dotenv-ignore and zero FAIL findings"
  - command: "git check-ignore -q .env.example; echo $?"
    expect: "1 (.env.example is not ignored)"
allowed_paths:
  - ".gitignore"
blocked_by: []
discovered_from: ""
supersedes: []
recommended_model: litellm-local-gpt/deepseek-flash-oq4e
recommended_effort: "off"
rework_budget: 2
---
# OKB-DOTENV-IGNORE-01: Update `.gitignore` to `.env*` with `!.env.example`

## Task
1. In root `.gitignore`, replace the `.env` line with:
   ```gitignore
   .env*
   !.env.example
   ```
2. Verify:
   - `git check-ignore -v .env .env.local .envrc sub/.env.production.local` ignores all four paths via `.gitignore`.
   - `git check-ignore -q .env.example` returns exit code 1 (tracked `.env.example` stays unignored).
   - `/home/ivan/my-home/bin/myhome-project-check "$PWD"` exits 0 with `PASS dotenv-ignore` and zero `FAIL` findings.
3. Commit strictly `.gitignore` without AI co-author trailers and hand off to the Assignment owner.
