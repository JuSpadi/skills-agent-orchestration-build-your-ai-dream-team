# Project Pulse implementation plan

## Summary

Project Pulse is a small static dashboard for Mona's team. It shows which projects are active, who owns each one, its status, recent activity and priority. `app/index.html` uses `fetch()` to load `app/project-data.json` and turns each project into a card with the `project-card` class. Each card has a status badge and a priority marker. `app/styles.css` gives it a polished, responsive look. The VS Code launch configuration **Run Project Pulse Dashboard** serves the `app/` folder over HTTP and opens `index.html`, so you see the dashboard instead of a list of files.

There are only four files. There is no build step, no framework and no separate JavaScript file. The rendering script goes inside `app/index.html`. Nothing in this plan stages, commits or pushes. The learner handles all git operations through Copilot CLI.

## File assignments

| File | Owner | Purpose |
| --- | --- | --- |
| `app/index.html` | Coder | Page structure, the exact title "Project Pulse", a link to `styles.css`, and an inline script that fetches `project-data.json` and renders the cards |
| `app/styles.css` | Designer | All visual styling. Must include the `.dashboard` and `.project-card` selectors, `border-radius`, `box-shadow` and a responsive layout |
| `app/project-data.json` | Coder | Project data in a top-level `projects` array |
| `.vscode/launch.json` | Coder | Strict JSON with no comments. Runs the **Run Project Pulse Dashboard** configuration, serving from `${workspaceFolder}/app` and opening `index.html` |

Each agent stays inside its own files. The Designer does not edit HTML, JSON or the launch file. The Coder does not edit `app/styles.css`.

## Designer responsibilities

- Own `app/styles.css` and build a polished dashboard, not a bare HTML page.
- Style every class in the shared contract below. Do not rename anything.
- `.dashboard`: a centered page container with a max width, a clear page header and readable spacing.
- `.project-grid`: a responsive grid using `repeat(auto-fit, minmax(280px, 1fr))`. It shows one column on phones and several on wide screens.
- `.project-card`: a card with `border-radius`, `box-shadow`, padding and clear hierarchy (name, then owner, then details). Add a subtle hover or focus-within state.
- Status badges: use a separate color for each status modifier, plus a neutral fallback for unknown values. Text must have at least 4.5:1 contrast against the badge. Color must never be the only signal, because the badge text always names the status.
- Priority: show high, medium and low clearly, for example with a colored left border or a pill. Include a fallback for unknown values.
- Style the loading, empty and error message states.
- Accessibility: show a visible `:focus-visible` outline, set the base font size to 16px or larger, respect `prefers-reduced-motion`, and keep text readable when zoomed to 200%.
- Report design decisions and tradeoffs to the Orchestrator.

## Coder responsibilities

- **`app/project-data.json`**
  - Include 4–6 realistic projects in a top-level `projects` array.
  - Every project needs `name`, `owner`, `status`, `recentActivity` and `priority`.
  - Statuses come from `on-track`, `at-risk`, `blocked` and `completed`. Priorities come from `high`, `medium` and `low`.
  - An optional `summary` string holds a short description written for contributors.
- **`app/index.html`**
  - Use semantic HTML5 with `lang="en"`, `<meta name="viewport">`, `<title>Project Pulse</title>` and an `<h1>Project Pulse</h1>`.
  - Link `styles.css`.
  - Wrap the page in `<main class="dashboard">`, add a container with an `aria-live="polite"` status message, and add the `.project-grid` list.
  - An inline `<script>` calls `fetch('project-data.json')`, checks `response.ok`, parses the JSON, checks that `projects` is an array, and renders one `<li class="project-card">` per project.
  - Each card shows the name in a heading, plus the owner, status badge, `recentActivity` and priority.
  - Use `textContent` or `createElement` instead of `innerHTML` to build the cards. This keeps data from being run as HTML.
  - Handle every edge case listed below.
- **`.vscode/launch.json`**
  - Strict JSON with no comments and no trailing commas.
  - The configuration name is exactly `Run Project Pulse Dashboard`.
  - Use `"type": "node-terminal"`. It ships with VS Code's built-in JavaScript debugger, so no extra extension is needed.
  - Set `"request": "launch"`, `"command": "python3 -m http.server 5500"` and `"cwd": "${workspaceFolder}/app"`.
  - Add a `serverReadyAction`:
    - `"pattern": "Serving HTTP on .* port ([0-9]+)"`
    - `"uriFormat": "http://localhost:%s/index.html"`
    - `"action": "openExternally"`
- Report what changed, what was validated and any remaining risk.

## Shared contract (Designer ↔ Coder)

Both agents build against this contract at the same time. Neither may change it without going back through the Orchestrator.

| Hook | Element (Coder) | Meaning (Designer) |
| --- | --- | --- |
| `.dashboard` | `<main>` wrapper | Page container |
| `.dashboard-header` | `<header>` holding the `h1` and subtitle | Page title area |
| `.dashboard-message` | Status or message container | Loading, empty and error text |
| `.dashboard-message--error` | Modifier on the message container | Error styling |
| `.project-grid` | `<ul>` holding the cards | Responsive grid |
| `.project-card` | `<li>` for each project | Card |
| `.project-card__name` | `<h2>` | Project name |
| `.project-card__owner` | `<p>` | Owner |
| `.project-card__activity` | `<p>` | Recent activity |
| `.project-card__summary` | `<p>` (optional) | Summary |
| `.status-badge` + `.status-badge--{on-track\|at-risk\|blocked\|completed\|unknown}` | `<span>` | Status badge |
| `.priority` + `.priority--{high\|medium\|low\|unknown}` | `<span>`; the card also gets `.project-card--priority-{value}` | Priority marker |

## Ordered implementation steps

1. **Orchestrator publishes the contract.** It shares the class table above, the JSON schema and the allowed status and priority values with both agents.
2. **Phase A (in parallel):**
   - 2a. Coder writes `app/project-data.json`.
   - 2b. Coder writes `.vscode/launch.json`.
   - 2c. Designer writes `app/styles.css`.
3. **Phase B:** Coder writes `app/index.html`, including the markup and fetch/render script, based on the contract and the finished data file.
4. **Phase C (integration validation):** Run the checks below, open the dashboard with the launch configuration, and fix anything that breaks the contract. Fixes go back to whoever owns the file.
5. **Report:** The Orchestrator summarizes the work. The learner handles git.

## Dependencies

- `app/index.html` depends on `app/project-data.json`. The render script needs the final field names (`name`, `owner`, `status`, `recentActivity`, `priority`) and the allowed values to map them to the badge and priority modifier classes.
- `app/index.html` and `app/styles.css` depend on the shared contract, not on each other's finished files. If either agent changes a class name, the other has to repeat their work. That is why the contract is fixed in Step 1.
- Loading the data:
  - `index.html` calls `fetch('project-data.json')` with a relative path, so both files must sit together in `app/`.
  - Browsers block `fetch()` for pages opened directly from disk (`file://`).
  - The dashboard must therefore be served over HTTP. `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app` does this.
  - `serverReadyAction` opens `http://localhost:%s/index.html`, not the folder root, so no directory listing appears.
- `.vscode/launch.json` depends only on the file names `app/` and `index.html` existing when it runs, not on what's in them.
- Validation (Phase C) depends on all four files being finished.

## Parallel work decisions

- **Run in parallel (Phase A):** `app/styles.css` (Designer), `app/project-data.json` (Coder) and `.vscode/launch.json` (Coder). The files don't overlap, and the only link between CSS and HTML is the contract decided in Step 1. Neither JSON file depends on the other.
- **Run in sequence:**
  - `app/index.html` comes after `app/project-data.json` because the script depends on the data shape and values. It can overlap with the Designer's CSS work because of the contract.
  - Integration validation comes after all files are done.
  - Any fix that touches a contract class name goes through the Orchestrator, and both owners update their files one after the other, not at the same time.
- **Optional shortcut:** If the Coder writes the data file first in the same session, Phase B can start while the Designer is still finishing the CSS.

## Edge cases

- **Empty data:** `projects` is `[]`. Show "No projects to show yet." in `.dashboard-message`, with no empty grid.
- **Missing fields:** Show "Unknown" for a missing `owner`, `status` or `priority`. Show "No recent activity" for a missing `recentActivity`. Show "Untitled project" for a missing `name`. Skip the card only if the entry isn't an object at all.
- **Fetch failure:**
  - This covers network errors, responses that aren't OK (for example 404), and invalid JSON.
  - Show an error message with `.dashboard-message--error` and `role="alert"`, mentioning that the page must be served over HTTP.
  - Log the details with `console.error`.
- **Wrong data shape:** If `projects` is missing or isn't an array, treat it as an error and show the error message.
- **Unknown status or priority values:**
  - Lowercase the value and replace spaces with hyphens, so "At Risk" becomes `at-risk`.
  - If the result isn't in the allowed list, use the `--unknown` modifier and still show the original text.
- **Long text:** Wrap long names and activity text (`overflow-wrap: anywhere`) so they don't break the card layout.
- **Unsafe content:** Insert all data with `textContent`, never as HTML.
- **Port 5500 already in use:** The server fails to start. Stop the other process or close the previous run before relaunching.

## Validation expectations

- **`app/project-data.json`**
  - `python3 -m json.tool app/project-data.json` succeeds.
  - It has a top-level `projects` array, and every project has `name`, `owner`, `status`, `recentActivity` and `priority`.
- **`.vscode/launch.json`**
  - `python3 -m json.tool .vscode/launch.json` succeeds, which also proves it has no comments.
  - It contains `Run Project Pulse Dashboard`, `${workspaceFolder}/app`, `python3 -m http.server 5500` and `http://localhost:%s/index.html`.
- **`app/styles.css`**
  - Contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow` and at least one `@media` query or auto-fit grid.
  - Has styles for every status and priority modifier, including `--unknown`.
  - Has a `:focus-visible` rule.
- **`app/index.html`**
  - Contains `Project Pulse` in both the `<title>` and the `<h1>`, plus `styles.css`, `project-data.json` and `project-card`.
  - The script references `status`, `recentActivity` and `priority`.
- **Runtime**
  - Run **Run Project Pulse Dashboard** from Run and Debug.
  - The browser should open `/index.html`, not a directory listing, and show one card per project with a badge and priority.
  - DevTools should show no console errors.
  - Stop the server when done.
- **Edge-case checks** (use a temporary local edit and restore it afterwards, or a DevTools override):
  - Empty `projects` shows the empty message.
  - An unknown status shows the neutral badge.
  - Renaming the data file shows the error message.
- **Accessibility basics**
  - The page has `lang`, one `h1` and headings in order.
  - Cards are in a list, and the message area has `aria-live`.
  - Badge text has at least 4.5:1 contrast.
  - The page works with the keyboard and focus is visible.
  - The layout holds at 320px wide and at 200% zoom.
- **Optional:** `bash scripts/validate-exercise.sh`.
  - It checks the exercise template, not the dashboard.
  - It is expected to report "Learner answer files are tracked" once these files are committed. That failure is not a dashboard problem.

## Open questions

- **Status set:** Are `on-track`, `at-risk`, `blocked` and `completed` the right statuses for Mona's team, or does the team use different ones?
- **Priority vs risk:** Should `priority` (high, medium, low) also stand for risk, or should there be a separate risk field? The brief says "priority or risk level". This plan uses `priority` only.
- **Recent activity format:** Should `recentActivity` be free text, or a date plus a note (for example to sort or show "3 days ago")? This plan uses free text.
- **Data source:** Is sample data acceptable, or should the projects come from real repos?
- **Launch extension:** `node-terminal` relies on VS Code's built-in JavaScript debugger. If it's disabled in the Codespace, should the fallback be a Python (`debugpy`) launch type instead? That would need the Python extension, which isn't in `.devcontainer/devcontainer.json`.
- **Opening in Codespaces:** `openExternally` goes through Codespaces port forwarding. Should the dashboard open in VS Code's built-in Simple Browser instead (`"action": "debugWithChrome"` is not an option here)?
