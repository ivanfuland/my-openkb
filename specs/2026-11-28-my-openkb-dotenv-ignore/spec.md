---
spec: 2026-11-28-my-openkb-dotenv-ignore
version: "1.0"
---
# Spec: Ignore `.env*` while preserving `.env.example` in `my-openkb`

## Goal
Update root `.gitignore` in `my-openkb` so all private dotenv variants (`.env`, `.env.local`, `.envrc`, nested `.env*`) are ignored while tracked `.env.example` remains visible, bringing `/home/ivan/my-home/bin/myhome-project-check` to 0 FAILs on `main`.

## Scope
- Root `.gitignore` only: replace `.env` with `.env*` followed by `!.env.example`.
- Do not modify `.no-mistakes.yaml`, `.github/workflows/`, `AGENTS.md`, or any Python source files.
