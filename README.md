# SDLC, a spec-driven multi-agent pipeline for Claude Code

Design notes for a personal project. The plugin itself is private. This page explains how it works, what I designed and what the agents do. A live walkthrough is available on request.

## What it is

SDLC is a Claude Code plugin that takes an app idea through brainstorm, design, planning, build, review and acceptance testing. One orchestrator routes the work across 16 role agents. Claude agents write the code. I designed the pipeline, its roles and its gates. I answer the questions, approve each phase at its gate, and test every release by hand before I accept it.

I used it to build two small public web apps, Splity Tab and Streaky Habit (links at the end).

## What "done" means

A module is done only when it looks right and works right. The frontend and backend are both real, the screens match the approved design, the QA scenarios pass, and the code review and security checks pass. The real app has to work from a cold start, with no demo data and the main flow driven by real input. The credential and privacy gates have to be green, and a change ledger records what closed. An app that boots but does nothing is not done.

## How a job moves through it

```mermaid
flowchart LR
    A[Brainstorm] --> B[Design] --> C[Plan] --> D[Build]
    D --> E{Checks}
    E -- findings --> F[Solvers]
    F -- one re-check --> E
    E -- pass --> G[Release gates] --> H[Review] --> I[Acceptance] --> J[Seal]
```

| Phase | What happens | Who decides |
|---|---|---|
| Brainstorm | An agent questions me one question at a time, with a recommended answer for each, walks every branch, then writes a product spec | I approve the spec |
| Design | Three directions for the key screen, a locked design system, then every screen and state as approved HTML that later checks compare against | I pick and approve |
| Plan | A planner splits the app into modules, each with a spec and test scenarios, including one module that owns the real wiring and the cold start. A plan checker blocks the plan until every requirement is covered | The gate passes or blocks |
| Build | Builders write each module from its spec, nothing the spec does not ask for, one commit per task | The orchestrator routes |
| Check and fix | Checkers test the running app and review the code, then report. Solvers diagnose and patch, with up to three real attempts per finding. After one solver round and one re-check, anything still blocking comes to me and the rest goes into the change ledger | The orchestrator routes, I rule on blockers |
| Release gates | A screenshot match against the approved design, a cold-boot live test with evidence captured, a credential gate and a privacy gate before any commit, and a final regression run across all modules | Each gate passes or blocks |
| Review | An agent drives the finished app as a user and compares it with the product spec and the module specs | Deviations go back for fixing |
| Acceptance | A tester agent pre-runs every case. Then I work through a test sheet one case at a time and record pass, fail or blocked with a note. The agent's verdict sits beside mine, never in place of it. A green tester row only proves the script runs, never that the feature works | I decide whether to seal or fix |
| Seal | Only on my explicit word. The credential and privacy gates run again over the history, the version is tagged, and its folder becomes read-only | I seal |

## The roles

| Group | Agents | What they do |
|---|---|---|
| Orchestrator | One router | Routes the work and picks the model and effort for each task by its complexity. It stays under 40% of its context and never writes app code |
| Planning | Researcher, planner, plan checker | Check feasibility, write module specs, block a weak plan |
| Building | Backend developer, frontend developer | Build one module from its spec |
| Checking | QA tester, code reviewer, security auditor, fidelity tester, compliance auditor, acceptance tester | Report findings. Their instructions say never fix |
| Fixing | Dev solver, security solver | Diagnose and patch what the checkers found |
| Product | Customer persona panel, product-market fit synthesizer | Used on startup ideas, with opinion kept apart from verified facts |
| Handover | Explainer | Walks a module's code the way a senior developer hands it over, with an honest quality read |

Every agent hands over to a fresh copy at about 40% of its context, with 50% as a hard ceiling.

## Why checkers do not fix

A checker that also fixes ends up grading its own work. So checkers report, solvers patch, and the same checks run again. One solver round and one re-check is the limit. Anything still blocking comes to me instead of looping.

## State and handoffs

Run state lives in a STATE file plus handoff notes. Claude Code hooks back the state up before the context is compacted and put it back at the next session start, so a stopped run resumes without asking settled questions again.

## What it produced

- **Splity Tab**, a bill splitter for Malaysian restaurant bills with service charge and SST. The checks compared 600,000 random bills against an independent reference.
- **Streaky Habit**, a daily habit tracker. My acceptance test caught a Windows layout bug that every headless check had missed.

## What I did and what the agents did

- I designed the pipeline, the phases, the roles and the gates.
- I answered the brainstorm questions, approved each phase at its gate, and tested and accepted each release by hand.
- Claude agents wrote the app code and the test code.
- Some roles started from the open-source GSD framework (credits below).

## Known limits

- "Report only" is an instruction in each checker's role. The checkers can still write files and run commands, because they save reports and start the app.
- Acceptance testing is manual, and it is the slowest step.
- It is a personal tool with one user so far.

## Credits

- **GSD (Get Shit Done)** by Lex Christopherson, MIT. The researcher, planner and plan checker started as forks of GSD's agents, and its executor, code-review fixer, secure phase and UI fidelity checker informed the dev solver, security solver and fidelity tester. The general shape of the plan and execute phases also comes from GSD. https://github.com/gsd-build/get-shit-done
- **grill-me** by Matt Pocock, MIT. The brainstorm's questioning discipline was copied from it and adapted. https://github.com/mattpocock/skills
- **superpowers** by Jesse Vincent, MIT. The "evidence before claims" rule adapts its verification-before-completion skill. https://github.com/obra/superpowers

"Claude" and "Claude Code" are Anthropic's names. SDLC is a personal project and is not affiliated with or endorsed by Anthropic.

## Links

- Splity Tab, https://github.com/SoftDevDanial/splity-tab, live at https://softdevdanial.github.io/splity-tab
- Streaky Habit, https://github.com/SoftDevDanial/streaky-habit, live at https://softdevdanial.github.io/streaky-habit
- Contact, https://www.linkedin.com/in/mohd-danial-saufi
