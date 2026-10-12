# Productivity-First AI Anti-Slop Setup

AI should be a tool that increases your productivity. Instead, we ended up with vibe-coding fluff, cargo cult practices, and marketing hype.

## Core Principles

1. You remain in control, not the LLM.
2. Agent-agnostic design.
3. Zero bloat, maximum productivity.


## AGENTS.md

This if the core file to your setup.

What belongs in the file is the list of things your agent trips over, not world wisdom they you ever heard.


update agents.md
make it agent gnostic

endofre scope gate (rules and hooks)


```
my-project/
├── AGENTS.md                 # Global rules (Persona, Git, Scope)
└── .agents/
    └── skills/
        └── golang-dev/       # Lowercase, hyphenated folder name
            └── SKILL.md      # The Go skill file
```



README is an architecture and biz documentation for all services.
it contains
- tech stack
- service structure
- main flows
- biz purpose
- integrations
- part of which features/flows