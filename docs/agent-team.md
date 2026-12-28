# Agent team

This team of custom agents builds Mona's Project Pulse dashboard. I'm using GitHub Copilot CLI in a Codespace to orchestrate the work: the Orchestrator delegates to the specialist agents, and the learner controls all git operations through Copilot CLI prompts.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks requests into tasks, runs phases, assigns file scopes, and reports results. It coordinates but does not implement. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repo and docs, then produces plans with file assignments, dependencies, edge cases, and open questions. It does not write code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements code, fixes bugs, and builds the runnable app. It creates `.vscode/launch.json` (with `cwd` set to `${workspaceFolder}/app`) when assigned. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Handles UI/UX, accessibility, and visual design. It produces a polished dashboard with `.dashboard` and `.project-card` hooks. | `.github/agents/designer.agent.md` |

Workflow: the Orchestrator gets a plan from the Planner, splits it into phases, runs non-overlapping tasks in parallel, and runs overlapping or dependent tasks in sequence. Specialists stay within their assigned files and never stage, commit, or push.
