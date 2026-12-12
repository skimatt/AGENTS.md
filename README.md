# AGENTS.md — AI Coding Agent Project Context Template

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/skimatt/AGENTS.md/pulls)
[![Works With](https://img.shields.io/badge/Works%20With-Cursor%20%7C%20Claude%20Code%20%7C%20Copilot%20%7C%20Antigravity-purple.svg)](#quick-start)

A modular, production-ready **`AGENTS.md` + `.docs/`** scaffold that gives AI coding agents clear project context so they build **step-by-step**, respect business rules, and stop hallucinating unrequested features.

> **Dokumentasi adalah konteks. Instruksi user adalah perintah eksekusi.**  
> *Documentation is context. User instructions are execution commands.*

---

## Why Use This Template?

When working with AI coding agents (Cursor, Claude Code, GitHub Copilot, Codex, Antigravity, Windsurf), dumping a huge prompt often causes the agent to over-engineer, break conventions, or generate an entire unreviewed app in one shot.

This template solves that by separating **project context** (`.docs/`) from **agent behavior rules** (`AGENTS.md`):

- **Zero scope creep** — Agents read context first and only implement what you explicitly ask.
- **Consistent architecture** — Enforces your database schema, RBAC roles, validation rules, and folder structure.
- **Incremental progress tracking** — Uses `.docs/11-progress.md` so every new session resumes cleanly.
- **Stack presets included** — Ready-to-use `AGENTS.md` presets for Next.js/TypeScript, Laravel/PHP, and Python/FastAPI.

---

## Repository Structure

```txt
AGENTS.md/
├── README.md
├── Templates.md                       # Detailed Indonesian guide for every doc file
├── LICENSE                            # MIT License
├── starter/                           # Copy-paste this folder into your project!
│   ├── AGENTS.md
│   └── .docs/
│       ├── 01-prd.md
│       ├── 02-business-rules.md
│       ├── 03-roles.md
│       ├── 04-sidebar-roles.md
│       ├── 05-database.md
│       ├── 06-api.md
│       ├── 07-ui.md
│       ├── 08-validation.md
│       ├── 09-security.md
│       ├── 10-structure.md
│       └── 11-progress.md
└── presets/                           # Stack-specific AGENTS.md presets
    ├── nextjs-typescript.AGENTS.md
    ├── laravel-php.AGENTS.md
    └── python-fastapi.AGENTS.md
```

---

## Quick Start

### 1. Copy the starter kit into your project

```bash
# Clone this repository
git clone https://github.com/skimatt/AGENTS.md.git /tmp/agents-template

# Copy AGENTS.md and .docs/ into your project root
cp -r /tmp/agents-template/starter/. /path/to/your-project/
```

*(On Windows PowerShell)*:
```powershell
git clone https://github.com/skimatt/AGENTS.md.git $env:TEMP\agents-template
Copy-Item -Recurse -Force "$env:TEMP\agents-template\starter\*" "C:\path\to\your-project\"
```

### 2. (Optional) Swap in a stack preset

| Stack | Preset File |
| :--- | :--- |
| **Next.js / TypeScript** | [`presets/nextjs-typescript.AGENTS.md`](presets/nextjs-typescript.AGENTS.md) |
| **Laravel / PHP** | [`presets/laravel-php.AGENTS.md`](presets/laravel-php.AGENTS.md) |
| **Python / FastAPI** | [`presets/python-fastapi.AGENTS.md`](presets/python-fastapi.AGENTS.md) |

### 3. Fill `.docs/` and work incrementally

1. Fill in `.docs/01-prd.md` through `.docs/10-structure.md` for your project.
2. Give your AI agent small, focused tasks (e.g., *"Implement authentication based on `.docs/03-roles.md` and `.docs/09-security.md`"*).
3. Have the agent update `.docs/11-progress.md` after every completed milestone.

---

## Core Workflow

```txt
Read context (.docs/) → Understand rules → Wait for user task → Implement small slice → Update 11-progress.md
```

For a complete explanation of each `.docs/` file in Bahasa Indonesia, see [`Templates.md`](Templates.md).

---

## Contributing

Contributions are welcome! Feel free to open a Pull Request to add new stack presets (Go, Flutter, Rust, Vue, Django, etc.) or improve the starter templates.

## License

Licensed under the [MIT License](LICENSE).
