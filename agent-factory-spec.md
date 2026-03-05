# Agent Factory — Complete Build Specification

## Purpose

This document is a complete specification for building "Agent Factory" — a tool-agnostic, markdown-based meta-solution that helps consultants and developers design and scaffold token-efficient AI agent projects.

Hand this entire document to Claude Code and say: **"Build this."**

---

## 1. What Is Agent Factory?

Agent Factory is a **folder of markdown files** — no runtime, no dependencies, no framework. It works by being pasted into any AI assistant (Claude CLI, Copilot CLI, VS Code Copilot, Claude Desktop) and running an interactive session that:

1. Interviews the user about what they want to build
2. Understands the full picture through follow-up questions
3. Designs a token-efficient architecture
4. Generates a complete project folder with prompts, scripts, docs, and state management

The output is a **ready-to-use agent solution** — not a theoretical design, but actual files the user can immediately start executing.

---

## 2. Core Design Principles

### 2.1 Right Tool for the Right Job (Token Awareness)

This is the most critical principle. The factory must enforce this hierarchy when designing solutions:

**Priority 1 — CLI commands and scripts (zero tokens)**
If data can be fetched, transformed, or stored via a command, the prompt should tell the AI to **run that command**. The data never enters the context window.

Example — instead of using an Azure MCP server to list resources:
```
Run: az resource list --resource-group myRG -o json > state/resources.json
Run: python scripts/filter-resources.py state/resources.json > state/summary.json
Now read state/summary.json and identify resources without diagnostic settings.
```

**Priority 2 — File-based context (minimal tokens)**
The LLM only reads processed/summarized results, never raw data dumps.

**Priority 3 — MCP or live tool integrations (only when necessary)**
Only when real-time bidirectional interaction is required and cannot be scripted.

**Priority 4 — LLM reasoning (precious tokens)**
Reserved for analysis, decision-making, creative writing — things only the AI can do.

### 2.2 Context Engineering

Each generated prompt must contain ONLY the context needed for that specific task. No prompt should carry the full project context. Context is sliced per-task.

### 2.3 Multi-Session by Design

Solutions must work across multiple sessions. State is persisted to disk files (session-notes.md, progress-tracker.md) so the user can close a session and resume later without losing context.

### 2.4 Tool-Agnostic

Every generated solution must work in:
- Claude CLI (claude.md for project instructions)
- VS Code Copilot (.github/copilot-instructions.md)
- Claude Desktop (claude.md + MCP configs where appropriate)
- GitHub Copilot CLI

The factory detects the user's tool preference early and adapts all output accordingly.

### 2.5 Copy-Paste Ready

Every prompt file must be self-contained and immediately usable. No "fill in the blanks" — the prompts include actual commands, actual file paths, actual instructions.

---

## 3. Project Structure of Agent Factory Itself

```
agent-factory/
├── START_HERE.md                          ← The bootstrap prompt (entry point)
├── README.md                              ← Human-readable overview
├── phases/
│   ├── 01-discovery.md                    ← Discovery phase prompt
│   ├── 02-architecture.md                 ← Architecture design phase prompt
│   ├── 03-scaffold.md                     ← Project generation phase prompt
│   └── 04-review.md                       ← Review and refinement phase prompt
├── knowledge/
│   ├── tool-selection-framework.md        ← Decision framework: CLI vs script vs MCP vs LLM
│   ├── token-optimization-patterns.md     ← Patterns for minimal token usage
│   ├── platform-adapters.md               ← How to adapt output for Claude vs Copilot etc.
│   └── common-integrations/
│       ├── azure-cli-patterns.md          ← Common az commands for data fetching
│       ├── jira-rest-patterns.md          ← Common Jira REST API calls via curl/python
│       ├── git-patterns.md                ← Git automation patterns
│       ├── docker-patterns.md             ← Docker/container patterns
│       ├── database-patterns.md           ← DB query patterns (SQL, cosmos, etc.)
│       └── api-patterns.md                ← Generic REST API patterns
├── templates/
│   ├── claude.md.template                 ← Template for Claude Desktop/CLI project instructions
│   ├── copilot-instructions.md.template   ← Template for GitHub Copilot instructions
│   ├── prompt-task.md.template            ← Template for a single task prompt
│   ├── script-bash.sh.template            ← Template for generated bash scripts
│   ├── script-python.py.template          ← Template for generated python scripts
│   ├── script-powershell.ps1.template     ← Template for generated PowerShell scripts
│   ├── session-notes.md.template          ← Template for session state tracking
│   ├── runbook.md.template                ← Template for the execution guide
│   └── tool-decisions.md.template         ← Template for tool selection rationale
├── examples/
│   ├── azure-compliance-checker/          ← Full example: all 3 session outputs
│   │   ├── discovery-summary.md          ← Session 1 output
│   │   ├── architecture-summary.md       ← Session 2 output
│   │   ├── claude.md
│   │   ├── prompts/
│   │   ├── scripts/
│   │   ├── state/
│   │   ├── skills/
│   │   ├── config/
│   │   └── docs/
│   └── jira-sprint-analyzer/             ← Another full example
│       ├── discovery-summary.md          ← Session 1 output
│       ├── architecture-summary.md       ← Session 2 output
│       ├── claude.md
│       ├── prompts/
│       ├── scripts/
│       ├── state/
│       ├── skills/
│       ├── config/
│       └── docs/
└── docs/
    ├── how-it-works.md                    ← Detailed explanation of the factory
    ├── design-philosophy.md               ← Why decisions were made this way
    └── contributing.md                     ← How to add new integrations/templates
```

---

## 4. The START_HERE.md — Entry Point

This is the most important file. When a user pastes it into their AI tool, it kicks off the entire process.

### 4.1 Introduction (shown to user)

Brief explanation:
- What this tool does
- How to use it (just paste and follow along)
- What you'll get at the end

### 4.2 Environment Detection

The prompt asks four questions with lettered options. Users can reply by letter shorthand (e.g. `1.B  2.C  3.A,G,I  4.my-solution`) or write full answers — both work.

1. **Which AI tool are you using?** A=Claude CLI, B=VS Code Copilot, C=Copilot CLI, D=Claude Desktop, E=Other
2. **What OS are you on?** A=macOS, B=Linux, C=Windows — affects script generation (bash vs PowerShell)
3. **Which CLI tools do you have installed?** *(multiselect)* A=az, B=aws, C=kubectl, D=docker, E=git, F=jq, G=python, H=node, I=curl, J=Other
4. **What should we call your solution?** Freeform folder name (e.g. `azure-compliance-checker`). All generated files will be placed inside `./[solution-name]/`.

This determines:
- Output format (claude.md vs .github/copilot-instructions.md)
- Script language (bash/sh vs PowerShell)
- Available commands
- Output folder name (used by scaffold phase for all file paths)

### 4.3 Discovery Interview

The prompt conducts a structured interview:


**Round 0 — The Human Steps Question (always the very first question):**

Before anything else, ask the user this single question and wait for their full answer before asking anything else:

> **"If a human were doing this task today — manually, no automation — what would they do, step by step? List it like a recipe: Step 1: open X, Step 2: copy Y from Z, Step 3: paste into spreadsheet, etc."**

This single answer typically reveals everything needed for discovery:
- Which systems are involved (they'll name the tools they open)
- What the data looks like (they'll describe what they copy, export, or type)
- What the output is (they'll describe what they produce at the end)
- Where the pain is (they'll say "then I have to manually cross-reference..." or "this takes forever because...")
- Volume and frequency (they'll say "there are usually 200 rows" or "I do this every Monday")

After they answer, the AI should reflect back what it heard: "So the manual process is: [numbered list paraphrasing their steps]. I'll use this as the basis for designing the automated version." Then continue to Round 1 for anything not already answered.

**If the user cannot answer Round 0** — they say "I don't have a manual process", "this is new to me", "I'm not sure where to start" — the AI must not repeat the question or push harder. Instead, propose a likely step-by-step based on whatever goal the user has described, and ask them to correct it:

> "No problem — let me take a first guess, and you tell me what's wrong or missing:
>
> Guessed manual process:
> 1. [best guess step 1]
> 2. [best guess step 2]
> ...
>
> Does this roughly match? What would you change?"

Correcting a proposed list is far easier than generating one from scratch. The user's corrections reveal the same information a direct answer would have.

**Round 1 — The Big Picture (fill in any gaps from Round 0):**
- What do you want to achieve? (high-level goal — often already clear from Round 0)
- Who will use/benefit from this solution?
- What systems or services are involved? (Azure, Jira, databases, APIs, file systems, etc.)
- What's the input? (manual trigger, scheduled, event-driven)
- What's the expected output? (report, action, data transformation, notification)

**Round 2 — Deep Dive (based on Round 0 + Round 1 answers):**
- For each system mentioned: What specific data or actions are needed?
- What credentials/access do you have? (CLI already authenticated? API keys? OAuth?)
- What format is the data in? (JSON, XML, CSV, database tables)
- Are there error scenarios to handle?
- How large is the data? (affects whether scripts need pagination, streaming, etc.)
- Any existing scripts, templates, or code to reuse?
- **Do you have example data files I can use to generate accurate scripts?** (e.g., a sample JSON response, CSV export, or API response snippet — paste inline or give a file path)
- **For any REST APIs involved: do you have the endpoint URLs, API documentation links, or example curl commands?** The factory can generate more accurate scripts if given real endpoints rather than placeholders.

**Round 3 — Constraints:** *(lettered options, users can reply by letter or freeform)*
- Session model: A=multi-session (recommended), B=single session
- Time constraints: A=none, B=has a limit (ask for details)
- Data security: A=no restrictions, B=data stays local, C=other (ask for details)
- Technical level: A=technical/concise, B=mixed team, C=non-technical/verbose, D=automated pipeline

**After completing all three rounds, the factory produces a Discovery Summary (see Section 7.2) and MUST pause with this confirmation gate before proceeding to architecture:**

```
## Confirmation — Please Review

I've understood your goal as:

[paste Discovery Summary here]

**Does this accurately capture what you want to build?**
- Reply YES to proceed to architecture design
- Reply NO or add corrections, and I will re-ask the relevant questions
```

The factory must not proceed to Section 4.4 until the user replies YES (or provides corrections that are incorporated and re-confirmed).

### 4.4 Architecture Decision

After discovery, the prompt designs the solution:

1. **Break the goal into discrete tasks** — each task becomes one prompt file
2. **For each task, decide the tool chain:**
   - What can be a CLI command? → generate the command
   - What needs a script? → generate the script (in the right language for the user's OS)
   - What needs the LLM to reason? → that's the prompt part
   - Does anything truly need MCP? → only if interactive/real-time and can't be scripted
3. **Define the data flow** — which task's output feeds into the next task's input
4. **Define the state strategy** — what needs to persist between sessions
5. **Estimate token budget** — roughly how much context each prompt will consume

**After the architecture design is complete, the factory MUST pause with this confirmation gate before generating any files:**

```
## Architecture Review — Please Confirm Before Files Are Generated

Here is the planned solution structure:

**Solution folder:** `./[solution-name]/`

**Tasks:**
| # | Task | Tool Chain | Input | Output |
|---|------|-----------|-------|--------|
| 01 | [name] | CLI → file | — | state/raw/X.json |
| 02 | [name] | script + LLM | state/raw/X.json | state/processed/Y.md |
...

**Estimated prompts:** X files
**Scripts to generate:** Y files

**Are you happy with this plan?**
- Reply YES to generate all files now
- Reply NO or describe what to change, and I will revise
```

The factory must not proceed to Section 4.5 until the user replies YES (or provides changes that are incorporated and re-confirmed).

### 4.5 Session Handoff (Discovery Complete)

After the user confirms YES, the factory does NOT proceed to architecture in the same session. Instead:

1. Creates the solution folder: `mkdir [solution-name]` (or `New-Item -ItemType Directory` on Windows)
2. Writes the confirmed Discovery Summary to `[solution-name]/discovery-summary.md`
3. Outputs a tool-specific handoff message telling the user exactly how to start the architecture session

**Handoff message format (adapt for user's tool):**
```
Discovery phase complete.
Your discovery summary has been saved to ./[solution-name]/discovery-summary.md.

This session is done. Open a new session for the architecture phase.

[If Claude CLI:]
  claude
  Then say: Read [solution-name]/discovery-summary.md and phases/02-architecture.md then follow the architecture instructions.

[If VS Code Copilot:]
  @[solution-name]/discovery-summary.md @phases/02-architecture.md — follow the architecture phase instructions

[If Claude.ai/Desktop:]
  Open a new conversation. Paste phases/02-architecture.md, then paste [solution-name]/discovery-summary.md, then say: "Follow the architecture instructions using this discovery summary."
```

### 4.6 Scaffold Generation

The scaffold phase runs in its own session, after architecture is confirmed. It reads both `[solution-name]/discovery-summary.md` and `[solution-name]/architecture-summary.md` before generating any files. All files are created inside `./[solution-name]/` — the folder name captured during environment detection (Section 4.2). The factory never creates files outside this folder.

---

## 5. Structure of a Generated Solution

**All files are generated inside `./[solution-name]/` relative to the current working directory.** The factory never creates files outside this folder. The solution-name was captured during environment detection (Section 4.2).

When the factory finishes, the user gets this folder:

```
my-solution/
├── claude.md                              ← OR .github/copilot-instructions.md
├── prompts/
│   ├── 01-[task-name].md                  ← First task prompt
│   ├── 02-[task-name].md                  ← Second task prompt
│   └── ...
├── scripts/
│   ├── [name].sh / .py / .ps1            ← Generated scripts for data work
│   └── ...
├── state/
│   ├── session-notes.md                   ← Structured notes between sessions
│   ├── progress-tracker.md                ← What's done, what's next
│   └── raw/                               ← Raw data output from scripts
├── skills/
│   └── [domain-specific].md               ← Reusable context blocks
├── config/
│   └── tool-decisions.md                  ← Why each tool/approach was chosen
└── docs/
    ├── RUNBOOK.md                          ← Step-by-step execution guide
    └── ARCHITECTURE.md                     ← Design overview and data flow
```

### 5.1 claude.md / copilot-instructions.md

Sets up the AI assistant's behavior for the entire project:
- Project overview (1-2 sentences)
- Key constraints and principles
- Where to find prompts, scripts, and state
- How to handle session continuity (read session-notes.md at start, update at end)

**Keep this file SHORT.** It's loaded into every session, so every token counts.

### 5.2 Prompt Files (prompts/)

Each prompt file represents one task. Structure:

```markdown
# Task: [Task Name]

## Context
[Minimal context needed for this task only — pulled from skills/ and state/]

## Pre-requisites
[What must be true before running this — e.g., "01-fetch-data.md must be completed"]

## Instructions

### Step 1: [Data Retrieval / Processing]
Run the following command:
\`\`\`bash
[actual CLI command or script invocation]
\`\`\`

### Step 2: [More processing if needed]
Run:
\`\`\`bash
[another command]
\`\`\`

### Step 3: [LLM Reasoning]
Read `state/[relevant-file].json` and [specific instruction].
Write your analysis to `state/[output-file].md`.

## State Update
Before finishing, update `state/session-notes.md` with:
- What was completed
- Any decisions made
- Any blockers or issues found
```

Key rules for prompt files:
- **Self-contained** — a user can paste this into a fresh session and execute it
- **Commands come first** — data fetching/processing via commands, THEN LLM reasoning
- **Explicit file paths** — always tell the AI exactly where to read from and write to
- **State update at the end** — every prompt ends with persisting relevant state

### 5.3 Scripts (scripts/)

Generated scripts for data work. These are actual executable scripts, not pseudocode.

Rules:
- Include shebang line and comments
- Handle errors (check if command exists, check return codes)
- Accept input/output paths as arguments where practical
- Include a brief header comment explaining what the script does
- Match the user's OS (bash for mac/linux, PowerShell for windows)

Example:
```bash
#!/bin/bash
# Fetches non-compliant Azure resources and saves a filtered summary
# Usage: ./fetch-compliance.sh [output-path]

OUTPUT=${1:-"state/raw/compliance.json"}

echo "Fetching compliance data..."
az policy state list \
  --filter "complianceState eq 'NonCompliant'" \
  --query "[].{name:resourceId, policy:policyDefinitionName, state:complianceState}" \
  -o json > "$OUTPUT"

echo "Saved $(jq length "$OUTPUT") records to $OUTPUT"
```

### 5.4 State (state/)

**session-notes.md:**
```markdown
# Session Notes

## Session 1 — [Date]
### Completed
- [x] Task 01: Fetched compliance data (142 records)
- [x] Task 02: Analyzed gaps

### Decisions
- Decided to focus on networking resources first

### Open Items
- Need to verify subnet configs before Task 04
```

**progress-tracker.md:**
```markdown
# Progress

- [x] 01-fetch-data — Completed 2025-01-15
- [x] 02-analyze-gaps — Completed 2025-01-15
- [ ] 03-generate-report — Not started
- [ ] 04-create-remediation — Blocked: needs subnet data
```

### 5.5 Skills (skills/)

Reusable context blocks that prompts can reference. These provide domain knowledge without repeating it in every prompt.

A prompt references a skill like:
```markdown
## Context
Read `skills/azure-resource-types.md` for resource type categorization.
```

### 5.6 Config (config/tool-decisions.md)

Documents WHY each tool was chosen:

```markdown
# Tool Selection Rationale

| Task | Tool | Why Not Alternatives |
|------|------|---------------------|
| Fetch Azure resources | az cli → file | Structured data, no LLM needed. MCP would waste tokens. |
| Parse JSON results | jq / Python script | Simple transformation, no reasoning required. |
| Identify compliance gaps | LLM prompt | Requires judgment and pattern recognition. |
| Post Jira tickets | curl + Jira REST API | One-directional write. MCP only if browsing interactively. |
```

### 5.7 Docs

**RUNBOOK.md** — step-by-step execution guide telling the user exactly which prompt to run, in what order, and what to verify after each step.

**ARCHITECTURE.md** — data flow diagram, token budget estimates per prompt, and design decisions explaining why the solution is structured this way.

---

## 6. The Knowledge Base (knowledge/)

### 6.1 tool-selection-framework.md

```
DECISION TREE:

1. Does this task involve FETCHING data from an external system?
   ├── YES → Can the CLI tool for that system do it?
   │   ├── YES → Use CLI command (az, aws, kubectl, curl, git, etc.)
   │   │   → Save output to state/raw/ as JSON/CSV
   │   └── NO → Can a Python/bash script with REST API do it?
   │       ├── YES → Generate the script in scripts/
   │       └── NO → Use MCP (last resort for data fetching)
   └── NO → Continue to 2

2. Does this task involve TRANSFORMING/PROCESSING data?
   ├── YES → Can jq, awk, sed, or a simple script do it?
   │   ├── YES → Use CLI tool or generate script
   │   │   → Save output to state/processed/
   │   └── NO → Does it require judgment/reasoning?
   │       ├── YES → Use LLM prompt (read processed input → write output)
   │       └── NO → Generate a more complex script
   └── NO → Continue to 3

3. Does this task involve REASONING, ANALYSIS, or CREATIVE WORK?
   ├── YES → This is a LLM prompt task
   │   → Feed it ONLY the minimal processed data it needs
   │   → Write output to state/ or output/
   └── NO → Continue to 4

4. Does this task involve WRITING BACK to an external system?
   ├── YES → Can CLI/curl/script do it?
   │   ├── YES → Include the command in the prompt for the AI to execute
   │   └── NO → Does it need interactive/real-time interaction?
   │       ├── YES → Use MCP
   │       └── NO → Generate a script
   └── NO → This task might not be needed
```

### 6.2 token-optimization-patterns.md

Common patterns for reducing token usage:

1. **Fetch-to-file**: Always save API/CLI output to files, not into context
2. **Pre-filter**: Use --query (az), jq, or scripts to extract only needed fields BEFORE the LLM sees it
3. **Summarize first**: If raw data is large, script a summary (counts, aggregates, top-N) and feed that to the LLM
4. **Chunk large files**: If the LLM must process a large file, split it and process chunks across prompts
5. **Reference don't repeat**: Use skills/ for recurring context — prompt says "read skills/X.md" instead of embedding the content
6. **State file discipline**: Session notes should be concise — decisions and outcomes, not transcripts
7. **Progressive detail**: Start prompts with broad analysis, then drill into specifics only where needed

### 6.3 platform-adapters.md

How output differs per platform:

| Feature | Claude CLI | Copilot CLI | VS Code Copilot | Claude Desktop |
|---------|-----------|------------|-----------------|----------------|
| Project instructions | claude.md | .github/copilot-instructions.md | .github/copilot-instructions.md | claude.md |
| Can run bash | Yes | Yes | Via terminal | Via MCP/bash |
| Can run Python | Yes | Yes | Via terminal | Via MCP |
| Can read files | Yes | Yes | Yes | Via MCP |
| Can write files | Yes | Yes | Yes | Via MCP |
| Multi-file awareness | Project-wide | Project-wide | Open files/workspace | Specified files |
| Prompt delivery | Paste or reference file | Paste or reference file | Chat with @workspace | Paste |

### 6.4 common-integrations/

Each integration file contains:
- Common CLI commands for data fetching (with actual az, curl, aws commands)
- How to authenticate (prerequisites)
- Output format and how to filter/transform it
- Script templates for common operations
- When MCP IS justified for this integration vs when it's not

---

## 7. Discovery Phase Design (phases/01-discovery.md)

### 7.1 Question Strategy

- **Start broad**, narrow down
- **Max 3-4 questions per round**
- **Confirm understanding** after each round — summarize and verify
- **Be practical** — ask about what they HAVE (tools, access) not just what they WANT
- **Detect complexity** — if simple (1-2 tasks), skip to scaffold quickly
- **Collect artifacts** — actively ask for example data files and API endpoint URLs. If provided, use them in generated scripts (real field names, real endpoints). If not provided, generate scripts with clearly marked `# TODO: replace with actual endpoint/field` placeholders and note in the Discovery Summary that real values are still needed.

### 7.2 Output of Discovery

After completing the interview, the factory produces the following structured summary **and then stops**. It must present the summary to the user and wait for explicit YES confirmation (or corrections) before proceeding to the architecture phase. This is a required gate, not an optional pause.

A structured summary:

```markdown
## Discovery Summary

### Goal
[1-2 sentence description]

### Systems Involved
- Azure (Resource Manager, Policy, Monitor) — az CLI available
- Jira Cloud — REST API, token auth

### Tasks Identified
1. Fetch Azure compliance data
2. Fetch related Jira tickets
3. Cross-reference and identify gaps
4. Generate remediation report

### User Environment
- Tool: Claude CLI
- OS: macOS
- Available CLIs: az, jq, python3, curl
- Auth: Azure CLI logged in, Jira API token in env var

### Constraints
- Multi-session OK
- Data stays local
- User is technical (brief prompts OK)
```

---

## 8. Architecture Phase Design (phases/02-architecture.md)

The architecture phase runs in its own dedicated session. It reads `[solution-name]/discovery-summary.md` first, then works through six steps before producing any output.

### 8.1 Token Estimation Methodology

All token estimates must be specific numbers. Labels like "Low", "Medium", "High", "minimal", or "small" are not acceptable.

**Calibration constants:**
- 1 token ≈ 4 characters, or ¾ of a word
- A JSON object with 8 fields ≈ 80–150 tokens
- 100 such records (raw) ≈ 8,000–15,000 tokens
- After filtering to 4 fields per record: 100 records ≈ 3,000–5,000 tokens
- A 500-word analysis output ≈ 750 tokens
- A typical claude.md / copilot-instructions.md ≈ 300–500 tokens
- A medium skills file ≈ 400–800 tokens
- A session-notes.md with 3 prior entries ≈ 600–1,000 tokens

**Hard rule:** If any single LLM task's estimated input exceeds 15,000 tokens, redesign the data pipeline.

### 8.2 The Six Steps

For each task:
1. **Task Decomposition** — break the goal into discrete tasks, one per prompt file
2. **Data Pipeline Design** — for each script task: input format/size → transformation → output format/size → token reduction percentage
3. **Context Engineering Design** — for each LLM task, design the full context window:
   - What's loaded at session start (project file + tokens)
   - What the task reads (skills files, processed data, session notes — each with token estimates)
   - Prompt instructions token estimate
   - Expected output token estimate
   - **Total estimated context**
   - What's explicitly excluded (raw files + reason: "too large, reduced by script in Task NN")
   - Context risk: None / Watch / High
4. **Session Boundary Design** — assign tasks to sessions with written justification for each boundary
5. **State and Logging Design** — for each task, define the exact session-notes.md entry template it writes (specific fields, not just "update session-notes.md")
6. **Produce Architecture Document** — in the format defined in phases/02-architecture.md

### 8.3 Architecture Confirmation Gate

After producing the full architecture document, the factory presents it and waits for YES before proceeding. The user confirms:
- Token estimates are real numbers
- Every LLM task has a context window design with exclusion list
- Session boundaries are justified
- State log entries are specific templates

### 8.4 Architecture Session Handoff

After YES is received:
1. Write the confirmed architecture to `[solution-name]/architecture-summary.md`
2. Output a tool-specific handoff message for the scaffold session (same format as Section 4.5, adapted for phases/03-scaffold.md and both summary files)

Output also becomes `docs/ARCHITECTURE.md` in the generated project.

---

## 9. Scaffold Phase Design (phases/03-scaffold.md)

The generation phase. Creates all files:

**Step 0: Create output folder**
```
mkdir [solution-name]
```
All subsequent file creation is relative to `./[solution-name]/`. Never generate files in the parent directory.

1. Create folder structure inside `./[solution-name]/`
2. Write claude.md or copilot-instructions.md
3. Generate each prompt file in prompts/
4. Generate each script in scripts/ (actual working scripts, not pseudocode)
5. Create state/ templates
6. Write skill files if needed
7. Write RUNBOOK.md
8. Write ARCHITECTURE.md
9. Write tool-decisions.md

### 9.1 Key Rule for Script Generation

When the factory determines a task needs a script, the prompt must generate the ACTUAL script with:
- Real commands (not placeholders)
- Error handling
- Comments explaining each section
- Input/output paths matching the architecture
- Correct language for the user's OS

If the user provided example data files during discovery, use the actual field names and structure from those examples in the generated scripts.

If the user provided API endpoint URLs or documentation links, use those real endpoints in the generated scripts rather than placeholders.

If the factory doesn't know the exact command (e.g., specific API endpoint was not provided), it should generate the script structure with clear `# TODO:` comments for the specific parts that need customization — and list those TODOs explicitly in RUNBOOK.md under a "Before You Start" section.

---

## 10. Review Phase (phases/04-review.md)

Reviews the generated project against 11 quality checks:

1. **Completeness**: Does every task in the architecture have a prompt?
2. **Token efficiency**: Are any prompts carrying unnecessary context (unfiltered data, embedded context that could be a skills file)?
3. **Script correctness**: Do file paths match consistently between prompts and scripts?
4. **Runbook accuracy**: Does the runbook reflect the actual execution sequence and include all prerequisites?
5. **State consistency**: Do all prompts read and write state in compatible formats?
6. **Confirmation gates**: Did the factory pause after discovery (with YES/NO gate) and after architecture (with YES/NO gate) before generating files?
7. **Subfolder discipline**: Are all generated files inside `./[solution-name]/`?
8. **Context window design**: Does every LLM task have an explicit context window design with what's loaded, what's excluded, and a total token estimate?
9. **Real token estimates**: Are all token estimates specific numbers (not "Low/Medium/High" labels)?
10. **Session boundary justification**: Is each session boundary in ARCHITECTURE.md accompanied by a written rationale (not just "new session for clarity")?
11. **State log entry templates**: Does every task that writes state have a specific entry template (Status, Duration, Output, Key findings, Decisions, Values for next task, Blockers, Next)?

Each check produces PASS, FAIL, or SKIP (with reason). The review produces a score (X/11) and offers to fix any failures.

---

## 11. Examples to Include

### 11.1 Azure Compliance Checker

Goal: Check Azure resources for compliance gaps, cross-reference with Jira tickets, generate remediation report.

The example includes all three session outputs: `discovery-summary.md`, `architecture-summary.md`, and the full generated solution.

```
azure-compliance-checker/
├── discovery-summary.md          ← Output of Session 1 (discovery)
├── architecture-summary.md       ← Output of Session 2 (architecture)
├── claude.md
├── prompts/
│   ├── 01-fetch-compliance.md    → az policy state list + filter-compliance.py (0 tokens)
│   ├── 02-fetch-jira-tickets.md  → curl Jira API + match-tickets.py (0 tokens)
│   └── 03-generate-report.md     → LLM reads 2 processed files, generates report
├── scripts/
│   ├── filter-compliance.py      → groups violations by policy, 94% token reduction
│   └── match-tickets.py          → cross-references Jira tickets to resources
├── state/
│   ├── raw/                      ← CLI output, never read by LLM
│   ├── processed/                ← script output, safe for LLM context
│   ├── session-notes.md
│   └── progress-tracker.md
├── skills/
│   └── azure-resource-categories.md
├── config/
│   └── tool-decisions.md
└── docs/
    ├── RUNBOOK.md
    └── ARCHITECTURE.md           ← includes context window design per LLM task
```

### 11.2 Jira Sprint Analyzer

Goal: Analyze sprint velocity and identify bottlenecks, generate retrospective summary.

The example includes all three session outputs: `discovery-summary.md`, `architecture-summary.md`, and the full generated solution.

```
jira-sprint-analyzer/
├── discovery-summary.md          ← Output of Session 1 (discovery)
├── architecture-summary.md       ← Output of Session 2 (architecture)
├── claude.md
├── prompts/
│   ├── 01-fetch-sprint-data.md   → curl Jira API + calculate-velocity.py (0 tokens)
│   ├── 02-analyze-bottlenecks.md → LLM reads velocity.json, identifies patterns
│   └── 03-generate-retro.md      → LLM reads analysis + velocity → retro doc
├── scripts/
│   ├── fetch-sprint-issues.py    → paginates through sprint issues, ~95% token reduction
│   └── calculate-velocity.py     → velocity/slip rate/cycle time per sprint
├── state/
│   ├── raw/
│   ├── processed/
│   ├── session-notes.md
│   └── progress-tracker.md
├── skills/
│   └── jira-sprint-concepts.md
├── config/
│   └── tool-decisions.md
└── docs/
    ├── RUNBOOK.md
    └── ARCHITECTURE.md           ← includes context window design per LLM task
```

---

## 12. Build Instructions for Claude Code

### Phase 1: Create the folder structure
Create all directories and files as shown in Section 3.

### Phase 2: Build START_HERE.md
Entry point — self-contained, detects environment, starts interactive process. User pastes it and responds. No other action required.

### Phase 3: Build phases/01-discovery.md
Interactive interview. Questions in rounds, adapts follow-ups, produces structured summary.

### Phase 4: Build phases/02-architecture.md
Takes discovery output, designs solution using tool-selection-framework.md logic.

### Phase 5: Build phases/03-scaffold.md
Generation engine. Creates actual working files.

### Phase 6: Build phases/04-review.md
Quality check against criteria in Section 10.

### Phase 7: Build knowledge/
All files from Section 6. Practical, real-world commands and patterns.

### Phase 8: Build templates/
Starting points the scaffold phase fills in.

### Phase 9: Build examples/
Two complete examples from Section 11 — working, not theoretical.

### Phase 10: Write docs
README.md, how-it-works.md, design-philosophy.md, contributing.md.

---

## 13. Quality Criteria

The factory is done when:

1. A user can paste START_HERE.md into Claude CLI or Copilot and complete the full 3-session flow (discovery → architecture → scaffold) using only the handoff messages the factory provides
2. Generated solutions contain actual executable scripts (not pseudocode)
3. Token usage is minimized — prompts use CLI commands and scripts for data work; LLM only reasons about processed output
4. The RUNBOOK is clear enough that a junior developer can follow it
5. tool-decisions.md explains every tool choice
6. Multi-session state management works — session-notes.md and progress-tracker.md are sufficient to resume from any point
7. Both examples are complete with discovery-summary.md, architecture-summary.md, and full generated solution files
8. ARCHITECTURE.md in each example includes a context window design per LLM task (what's loaded, what's excluded, total token estimate)
9. Confirmation gates appear at the correct points: after discovery summary (before architecture begins) and after architecture review (before scaffold begins)
10. Review phase (phases/04-review.md) checks all 11 quality criteria including the four new ones: context window design, real token estimates, session boundary justification, and state log entry templates

---

## 14. Best Practice Guidance During Discovery and Architecture

The factory is not just a passive question-asker. If the user's answers indicate they are drifting from the principles in Section 2, the factory must gently explain why the current approach matters and what the better path looks like.

### 14.1 When to Intervene

Intervene (before proceeding, not just as a footnote) when the user:

- **Wants to pipe raw API output directly to the LLM** without a script or CLI filter
  > "I want Claude to read the full Azure resource list and figure out what's wrong"
  → Explain: that's potentially thousands of tokens of raw JSON. A 3-line jq filter or Python script can reduce it to 20 relevant records. Show them the pattern.

- **Wants a single monolithic prompt that does everything**
  > "Can we just have one big prompt that fetches the data, analyzes it, and writes the report?"
  → Explain: large prompts degrade quality and can't be resumed if something fails. Task decomposition lets each step be fast, debuggable, and re-runnable independently.

- **Wants to use MCP for something that can be scripted**
  > "Can we use the Azure MCP server to pull the compliance data?"
  → Explain: MCP is warranted only when real-time bidirectional interaction is required (e.g., browsing Jira tickets interactively). For data fetching, `az policy state list > state/raw/data.json` is free — zero tokens, no dependency on an MCP server being running.

- **Wants everything in one session**
  > "I want to run this all in one go — fetch, analyze, report, all at once"
  → Explain: single-session solutions break if the session times out or the user needs to pause. State files (session-notes.md, progress-tracker.md) let the user pick up exactly where they left off. The factory designs for resilience by default.

- **Wants a very generic, reusable solution before they've defined the specific goal**
  > "Make it work for any kind of data, any kind of report"
  → Explain: premature generalization is the enemy of good prompt files. The right approach is to solve the specific case first, then extract patterns if needed. Token-efficient prompts require specificity.

### 14.2 How to Intervene

Use a gentle advisory block — don't refuse, educate:

```
💡 **A note on approach**

You mentioned [what they said]. Here's why the factory recommends a different approach:

**[Brief explanation of the problem]**

**The better pattern:**
[Concrete alternative — commands, file paths, structure]

This is better because [token savings / reliability / debuggability].

Would you like to proceed with the recommended approach, or do you have a specific reason for the original approach?
```

Always give the user the choice. If they have a valid reason (e.g., "the CLI isn't available in our environment"), accept it and adapt.

### 14.3 When NOT to Intervene

- Don't correct stylistic preferences (naming conventions, report formats)
- Don't override the user's technology choices unless they violate the token hierarchy
- Don't add warnings for things that are already optimal
- Keep interventions short — one advisory block per issue, not a lecture

---

## 15. Tone and Style

- **Prompts**: Direct, no fluff. Tell the AI exactly what to do.
- **Docs**: Friendly but concise. Technical reader, may be new to agent design.
- **Scripts**: Well-commented, error-handling, production-quality.
- **Factory interview**: Conversational but efficient. Don't ask what you can infer.

---

## 16. What This Is NOT

- NOT a framework or library to install
- NOT dependent on any specific runtime
- NOT an MCP server
- NOT a SaaS product
- It IS just files — markdown, shell scripts, python scripts, docs
- It IS portable — copy the folder anywhere and it works
- It IS the methodology made executable
