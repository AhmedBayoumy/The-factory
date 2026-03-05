# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

This repository contains the build specification for **Agent Factory** — a folder of markdown files (no runtime, no dependencies) that helps users design and scaffold token-efficient AI agent projects. The spec is in `agent-factory-spec.md`.

**To build the project, read `agent-factory-spec.md` in full, then generate all files it describes.**

## How to Build

The spec defines the complete output in sequential phases (Section 12). Build in this order:

1. Create the folder structure from Section 3
2. `START_HERE.md` — the interactive entry point (Section 4)
3. `phases/01-discovery.md` — structured interview (Section 7)
4. `phases/02-architecture.md` — tool-chain design (Section 8)
5. `phases/03-scaffold.md` — file generation engine (Section 9)
6. `phases/04-review.md` — quality check (Section 10)
7. `knowledge/` — tool selection framework, token patterns, platform adapters, integration patterns (Section 6)
8. `templates/` — fill-in templates for claude.md, copilot-instructions, prompt tasks, scripts, state files
9. `examples/` — two complete working examples: `azure-compliance-checker/` and `jira-sprint-analyzer/` (Section 11)
10. `docs/` — README, how-it-works, design-philosophy, contributing

## Architecture of the Output

The factory's output is a **generated solution folder** with this structure:

```
my-solution/
├── claude.md                   ← Project instructions for the AI tool
├── prompts/XX-task-name.md     ← One prompt per task (self-contained)
├── scripts/                    ← Actual executable scripts (bash/python/ps1)
├── state/                      ← session-notes.md, progress-tracker.md, raw/, processed/
├── skills/                     ← Reusable context blocks referenced by prompts
├── config/tool-decisions.md    ← Rationale for CLI vs script vs MCP vs LLM choices
└── docs/RUNBOOK.md + ARCHITECTURE.md
```

## Core Design Principles (from the spec)

**Token hierarchy** — enforced in all generated prompts and architecture decisions:
1. CLI commands → file (zero tokens)
2. Script → processed file (minimal tokens)
3. MCP (only for interactive/real-time needs)
4. LLM reasoning (reserved for judgment, analysis, creativity)

**Prompt files** must be self-contained, start with data-fetching commands, and end with a state update step.

**Scripts** must be actual executable code (not pseudocode), with error handling and comments, in the language matching the user's OS (bash for mac/linux, PowerShell for Windows).

**Platform support**: All generated solutions must work in Claude CLI (`claude.md`), VS Code Copilot (`.github/copilot-instructions.md`), Copilot CLI, and Claude Desktop.

## Additional Constraints (from spec Sections 4, 7, 8, 9, 14)

**Confirmation gates (mandatory, not optional):**
- After discovery summary → factory pauses and asks YES/NO before architecture begins
- After architecture review table → factory pauses and asks YES/NO before any files are generated

**Subfolder output (mandatory):**
- Environment detection (Section 4.2) captures the solution folder name
- Scaffold phase Step 0 creates `./[solution-name]/` before any files are written
- No files are ever generated outside that folder

**Best practice guidance (Section 14):**
- If the user's design drifts from the token hierarchy (e.g., piping raw API output to LLM, single monolithic prompts, using MCP for something scriptable), the factory must intervene with a brief advisory and offer the better pattern before proceeding

## Quality Bar (from Section 13)

A build is complete when:
- `START_HERE.md` can be pasted into Claude CLI or Copilot to run the full discovery → architecture → scaffold flow
- All generated scripts in examples/ are executable, not pseudocode
- Both examples (azure-compliance-checker, jira-sprint-analyzer) are fully populated
- `tool-decisions.md` exists in every example and explains each tool choice
- Confirmation gates appear at correct points in discovery and architecture phases
- All example files are inside their respective solution subfolders
