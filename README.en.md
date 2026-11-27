# AI PC Organizer Guide

[中文](README.md)

![License](https://img.shields.io/badge/license-CC%20BY--SA%204.0-lightgrey)
![GitHub stars](https://img.shields.io/github/stars/woshi-nailong/AI-pc-organizer-guide?style=social)
![Last commit](https://img.shields.io/github/last-commit/woshi-nailong/AI-pc-organizer-guide)

> **Not another cleanup tool — a practical handbook that puts an AI agent to work.** Direct an AI agent to organize your computer storage. Born from a real 1.5-day cleanup: 220G freed, zero accidents.

---

**Files scattered across drives, new software piling into the system drive, downloads mixed with documents, cleaned once and messy again — the problem isn't too many files, it's a chaotic storage structure.** Cleanup tools only classify files; they can't fix that. This guide teaches an AI agent to rebuild order on your computer — and keep the mess from coming back.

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

> **1.5 days · 220 GB · zero accidents**
> C drive free: 8.9G (97% full, red light) → 56G (78%)
> All-drive free ratio: from 3% minimum to ≥28% on every drive
> Zero accidents throughout (recycle-bin-first deletion, manifest confirmation, five-step closed loop)

## FAQ

**Q: I have no technical background. Can I use this?**
Yes. All you need is an AI agent and a markdown viewer. You only do three things: approve manifests, click buttons as guided, and enter passwords.

**Q: How is this different from cleanup tools?**
Cleanup tools only classify, rename, and dedupe. Uninstalling software, fixing paths, migrating data, building lasting systems — they can't do that; an AI agent can. See the comparison table above.

**Q: Does it cost money?**
This guide is free and open source (CC BY-SA 4.0). Using an AI agent itself depends on the product you choose (Claude Code, Codex, Doubao Work each have free and paid tiers).

**Q: Will the AI delete my files by mistake?**
The guide enforces red lines: recycle-bin-first deletion, manifest confirmed by you before every batch, verify before deleting sources, logged and reversible. Proven: 1.5 days, zero accidents.

**Q: Windows only?**
The methodology is universal (any OS, any AI). The pitfall list is based on Windows field experience.

## License

[CC BY-SA 4.0](LICENSE) — free to use, modify, and redistribute, with attribution and share-alike.

## Contributing

Contributions welcome: new pitfalls, scenario adaptations, or translations. Please keep the tone consistent with the main guide — methodology-first, case-validated, immediately actionable.

---

**If this guide helped you, give it a Star ⭐ and help more people escape their chaotic hard drives.**
