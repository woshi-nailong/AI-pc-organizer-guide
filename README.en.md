# AI PC Organizer Guide

[中文](README.md)

> A practical handbook for directing AI agents to organize computer storage. Born from a real 1.5-day cleanup: C drive from 97% full to 78% healthy, ~220G freed, zero accidents.

---

## Why an AI Agent Instead of Auto-Organizing Tools?

| Capability | AI agent (Claude Code, Codex, Doubao Work) | Auto-organizing tools |
|---|---|---|
| Uninstall software and clean leftover registry entries, empty folders, startup items | ✅ | ❌ Only classify / rename / dedupe |
| Fix path-change fallout: broken shortcuts, stale config paths, broken images in notes | ✅ Scans and fixes each one | ❌ Moving files creates the breakage |
| Migrate data: copy → verify → delete source; chat data via in-app migration | ✅ | ❌ |
| Build lasting systems: drive roles, staging rules, monthly checks — no re-mess | ✅ | ❌ |
| Safety: manifest-first, recycle-bin deletion, verify-before-delete, reversible logs | ✅ | ❌ Acts without asking |

**An honest boundary**: for the narrow case of "sorting scattered files by content", dedicated tools (e.g. [FileOrganizer](https://github.com/dff-ai/FileOrganizer)) can serve as a monthly-inspection aid. But the bulk of a real cleanup — uninstalling, path fixing, migration, building systems — is beyond them.

---

## What Will You Get?

| Before | After |
|---|---|
| A messy disk: files scattered everywhere, system drive in the red, no idea where the space went | **A disk with clear roles**: C for system, D for software, E for bulk data, F for assets — everything in its place |
| Aimless placement: downloads anywhere, software defaulting to C, nothing ever cleaned | **Clear storage rules and systems**: staging area for downloads, new software always to the software drive, monthly inspections |
| Cleaned once, messy again in months | **Cleanup plus lasting rules** — the mess doesn't come back |

---

## Usage

**You do not need to read this guide word by word.** Feed the AI agent both the **main guide ([AI整理电脑存储指南.md](AI整理电脑存储指南.md)) and the pitfall list ([技术坑清单.md](技术坑清单.md))** — knowing the pitfalls upfront saves it from repeating them. Once trained, ask it to execute step by step.

**All you need is two things:**
1. An **AI agent** (Claude Code, OpenAI Codex, Doubao Work, etc. Note: a plain chat assistant is not an agent — you need one that can actually execute operations, like Codex or Doubao Work)
2. A **markdown viewer** (any text editor, VS Code, Obsidian)

Starter prompt:

> Please read the following two documents (the guide and the pitfall list) and follow the workflow, red lines, and role division strictly. Start with a read-only inventory and report. Do not touch any files.

---

## Contents

| File | Description |
|---|---|
| [AI整理电脑存储指南.md](AI整理电脑存储指南.md) | Main guide: red lines, five phases (inventory → plan → delete → migrate → build systems), human-AI role division, acceptance criteria, decision checklist |
| [技术坑清单.md](技术坑清单.md) | Pitfall list: 20 battle-tested pitfalls (encoding, recycle-bin metadata, system protection, software licenses, verification) |
| [借鉴样例/](借鉴样例/) | Real-machine samples (anonymized): staging-area CLAUDE.md, permission config, four-drive structure doc — copy the structure to get started |
| [README.md](README.md) | 中文版说明 (Chinese version) |
| [LICENSE](LICENSE) | CC BY-SA 4.0 license |

## Proven Numbers

- C drive free: 8.9G (97% full, red light) → 56G (78%)
- Total freed: ≈ 220 GB
- All-drive free ratio: from 3% minimum to ≥28% on every drive
- Zero accidents throughout (recycle-bin-first deletion, manifest confirmation, five-step closed loop)

## License

[CC BY-SA 4.0](LICENSE) — free to use, modify, and redistribute, with attribution and share-alike.

## Contributing

Contributions welcome: new pitfalls, scenario adaptations, or translations. Please keep the tone consistent with the main guide — methodology-first, case-validated, immediately actionable.
