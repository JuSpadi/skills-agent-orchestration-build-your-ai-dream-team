# Project Pulse final handoff

Project Pulse is a static dashboard. `app/index.html` fetches `app/project-data.json` and renders one `.project-card` per project, showing its owner, status badge, priority and recent activity. `app/styles.css` provides the styling. There is no build step and no framework.

## Agent team

| Agent | Model (from `.github/agents/*.agent.md`) | What it did in this project |
| --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Split the work into phases (contract, then data, launch and CSS in parallel, then HTML, then validation), assigned file scopes and reported results. Wrote no app code. |
| Planner | Claude Opus 5.5 (copilot) | Wrote `docs/project-pulse-plan.md`: file assignments, the Designer ↔ Coder class contract, dependencies, edge cases, validation expectations and open questions. |
| Designer | Gemini 3.7 Flash (copilot) | Wrote `app/styles.css`: responsive auto-fit grid, cards, status badges and priority markers (each with a shape cue, not just color), loading, empty and error states, `:focus-visible`, reduced motion, forced colors and print. |
| Coder | GPT-5.5 (copilot) | Wrote `app/project-data.json`, `app/index.html` (inline fetch/render script using `textContent` only) and `.vscode/launch.json`. Also ran the final validation and wrote this handoff. |

## Files

| File | Owner | Purpose |
| --- | --- | --- |
| `app/index.html` | Coder | Page markup, `<title>Project Pulse</title>`, links `styles.css`, inline script that fetches `project-data.json` and renders cards and edge-case messages |
| `app/styles.css` | Designer | All visual styling for the contract classes, responsive layout and accessibility |
| `app/project-data.json` | Coder | Five sample projects in a top-level `projects` array |
| `.vscode/launch.json` | Coder | **Run Project Pulse Dashboard** launch configuration (serves `app/` on port 5500 and opens `index.html`) |
| `docs/agent-team.md` | Orchestrator | Agent roster, models and workflow |
| `docs/project-pulse-plan.md` | Planner | Implementation plan and shared contract |
| `docs/final-handoff.md` | Coder | This handoff: validation results and next steps |

## Run it from Run and Debug

1. Open the **Run and Debug** view (Ctrl+Shift+D / Cmd+Shift+D).
2. Choose **Run Project Pulse Dashboard** from the dropdown. It's defined in `.vscode/launch.json`.
3. Press **F5** or the green play button. A terminal runs `python3 -m http.server 5500` in `${workspaceFolder}/app`.
4. When the terminal prints `Serving HTTP on 0.0.0.0 port 5500 ...`, `serverReadyAction` opens `http://localhost:5500/index.html`.

## Dashboard validation

Results from 2026-12-28. ✅ means the check passed.

- ✅ `python3 -m json.tool app/project-data.json` passes.
- ✅ `python3 -m json.tool .vscode/launch.json` passes, so the file is strict JSON with no comments.
- ✅ `app/project-data.json` has a top-level `projects` array with 5 projects. Every project has `name`, `owner`, `status`, `recentActivity` and `priority`, and every value is in the allowed lists.
- ✅ `app/index.html` contains the exact `<title>Project Pulse</title>` and `<h1>Project Pulse</h1>`, references `styles.css` and `project-data.json`, uses `project-card`, renders `status`, `recentActivity` and `priority`, and contains no `innerHTML`.
- ✅ `app/styles.css` has `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, `repeat(auto-fit, …)` and `@media`, a `[hidden]` rule and `:focus-visible`.
- ✅ All 29 classes that `index.html` assigns (static and rendered, including every `--unknown` modifier) have a selector in `styles.css`.
- ✅ `.vscode/launch.json`:
  - name is "Run Project Pulse Dashboard"
  - type is `node-terminal`
  - cwd is `${workspaceFolder}/app`
  - command is `python3 -m http.server 5500`
  - `uriFormat` is `http://localhost:%s/index.html`
  - `action` is `openExternally`
- ✅ The real server banner, `Serving HTTP on 0.0.0.0 port 5500 (http://0.0.0.0:5500/) ...`, matches the pattern `Serving HTTP on .* port ([0-9]+)`, which captures `5500`.
- ✅ Runtime on port 5500: `/index.html` returns 200, contains "Project Pulse" and no "Directory listing". `/styles.css` and `/project-data.json` both return 200. The server was stopped afterwards.
- ✅ Render check (headless with jsdom, using real data fetched over HTTP):
  - **Real data:** 5 cards with on-track, at-risk, blocked and completed badges and high, medium and low priorities. The message is cleared and no console errors appear.
  - **Empty `projects`:** shows "No projects to show yet." and hides the grid.
  - **Errors:** a 404, invalid JSON, a missing `projects` array and a network failure each show the error message with `.dashboard-message--error` and `role="alert"`, plus one `console.error`.
  - **Unknown values:** status "On Hold" gets `status-badge--unknown` and keeps its text. Priority "urgent" gets `priority--unknown`. "At Risk" normalizes to `at-risk`.
  - **Missing fields:** a project with no fields shows "Untitled project" and "Unknown". Non-object entries are skipped. HTML in data is rendered as plain text.
- ✅ `git status --short` showed only `docs/final-handoff.md` as new.
- ⚠️ Not checked: a real browser (color contrast in practice, 200% zoom, keyboard pass) and `bash scripts/validate-exercise.sh`.

### Review notes (inconsistencies with the plan)

None of these break anything:

- `index.html` uses four helper classes that aren't in the shared contract: `dashboard-subtitle`, `project-card__label`, `project-card__meta` and `project-card__meta-item`. `styles.css` styles all four.
- The badge and priority CSS uses `text-transform: capitalize`, so an unknown value like "on hold" displays as "On Hold". The text in the DOM stays exactly as written in the data.
- `.project-card:focus-within` is styled, but cards contain nothing focusable, so that state never shows.
- The plan says "only four files". The docs files are extra but sit outside `app/`.

## Learner handoff

**Run and view:** In Run and Debug, start **Run Project Pulse Dashboard**. The dashboard opens at `http://localhost:5500/index.html`. Alternatively, run `cd app && python3 -m http.server 5500` in a terminal and open that URL. Don't open `index.html` straight from disk, because browsers block `fetch()` on `file://` pages and you'll see the error message.

**Stop the server:** Press the red **Stop** button (Shift+F5) in the debug toolbar, or press Ctrl+C in the terminal that is running the server.

**Known limitations:**

- Port 5500 must be free. If another server is already using it, the launch fails, so stop the old run first.
- In Codespaces, `openExternally` uses Codespaces port forwarding, so the page opens at a forwarded URL rather than literal `localhost`.
- `node-terminal` needs VS Code's built-in JavaScript debugger. If that debugger is disabled, the launch configuration won't run.
- When you copy text from a card, labels and values have no space between them (for example "OwnerMona Lisa"). They look separate on screen only because of CSS.

**Open questions from the plan:**

- **Status set:** Are `on-track`, `at-risk`, `blocked` and `completed` the right statuses for Mona's team?
- **Priority vs risk:** Should `priority` also stand for risk, or should there be a separate risk field?
- **Recent activity format:** Should `recentActivity` stay free text, or become a date plus a note so it can be sorted or shown as "3 days ago"?
- **Data source:** Is sample data acceptable, or should the projects come from real repos?
- **Launch fallback:** If the JavaScript debugger is unavailable, should the launch fall back to `debugpy`? That needs the Python extension, which isn't in `.devcontainer/devcontainer.json`.
- **Opening in Codespaces:** Should the dashboard open in VS Code's Simple Browser instead of through `openExternally`?

**Suggested next steps:**

1. Check the dashboard in a real browser: DevTools console, 320px width, 200% zoom and keyboard navigation.
2. Answer the open questions above with Mona's team, then update the data and allowed values.
3. Add a visually hidden separator or `: ` after each label so copied text and screen readers read "Owner: Mona Lisa".
4. Optionally, run `bash scripts/validate-exercise.sh`. It checks the exercise template, not the dashboard.

**Git:** The learner controls all git operations, including staging, committing and pushing, through Copilot CLI prompts. Agents never stage, commit or push on their own. Earlier commits for docs/agent-team.md, docs/project-pulse-plan.md and the dashboard files were made only when the learner explicitly asked. This handoff file is not committed yet.
