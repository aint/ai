---
name: golang-dev
description: Trigger this skill when creating, refactoring, linting, building, or testing Go (.go) code, or adjusting go.mod.
globs: **/*.go
alwaysApply: true
---

# Golang Development Skill

## 1. Core Language Rules
- This project utilizes Go 1.2x.
- If this project uses Uber FX do not write `nil` checks for auto-injected dependencies.
- Code must be idiomatic, leveraging standard library packages wherever possible.

## 2. Exclusion Zones
- **CRITICAL:** Completely ignore the `/vendor` directory. Do not search, index, read, or reference files within it. If a tool suggests editing a file in `/vendor`, abort immediately.

## 3. Verification & Definition of Done
- A task involving Go code is only considered complete ("Done") when the following command sequence runs in the terminal and returns a `0` exit code:
```bash
go build -mod=mod . && go test ./... && golangci-lint run
```
- If any step fails, do not proceed. Refer back to the Escalation Rules in `AGENTS.md`.
