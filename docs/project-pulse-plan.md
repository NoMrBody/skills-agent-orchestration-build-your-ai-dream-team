# Project Pulse implementation plan

## Goal

Build a lightweight static dashboard that lets contributors see active projects, owners, status, recent activity, priority or risk, and a short summary. It should open as a polished Project Pulse UI, rather than a server directory listing, from the VS Code **Run Project Pulse Dashboard** configuration.

Repository evidence: `.github/project-pulse-brief.md` defines the UI and data requirements; `.github/steps/3-step.md` and `.github/workflows/3-step.yml` define the expected app files and concrete content checks. The repository has no existing app framework or dependency manifest, so keep this a small static app with no added dependencies. Existing `.vscode/tasks.json` is the folder-open Copilot CLI task; leave it unchanged and add a separate launch configuration.

## File ownership and responsibilities

| Owner | Files | Responsibility |
| --- | --- | --- |
| Designer | `app/styles.css` | Establish the visual hierarchy, responsive project-card layout, readable spacing and contrast, accessible focus/contrast treatment, and clear status/priority badges. Include deterministic `.dashboard` and `.project-card` hooks, with rounded corners and shadows. Coordinate class names and responsive behavior with Coder before implementation. |
| Coder | `app/index.html` | Create the semantic page titled **Project Pulse**, reference `styles.css` and `project-data.json`, and render one visible `.project-card` per project. Show name, owner, status, recent activity, priority/risk, and the contributor-friendly summary. Handle loading and invalid/unavailable data with a clear message. |
| Coder | `app/project-data.json` | Supply a top-level `projects` array with multiple representative projects. Each entry has `name`, `owner`, `status`, `recentActivity`, and `priority`, plus the brief-requested short summary. Keep status and priority values consistent with the UI labels. |
| Coder | `.vscode/launch.json` | Add strict JSON for **Run Project Pulse Dashboard**. Run `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`; use a server-ready action to open `http://localhost:%s/index.html`, not the app directory root. |

The Orchestrator coordinates the phases, confirms the HTML/data/CSS contract, keeps file scopes separate, and validates the integrated result. Designer owns visual decisions and the stylesheet; Coder owns markup, data, and launch support. Coder should not edit the stylesheet, and Designer should not edit the other assigned files, except when the Orchestrator explicitly coordinates a handoff to resolve an integration issue.

## Ordered phases and dependencies

1. **Agree on the UI/data contract — Orchestrator, Designer, and Coder.** Confirm the card content, field names, CSS hooks, loading/error states, and status/priority presentation against the brief and workflow expectations. No files need to be created in this phase.
2. **Implement independent foundations — Designer and Coder in parallel.** Designer creates `app/styles.css`. Coder creates `app/project-data.json` and `.vscode/launch.json`; these have no dependency on the stylesheet or each other. Keep each agent within the file ownership above.
3. **Implement the page — Coder, after the contract is agreed and data shape is known.** Create `app/index.html` to consume the agreed JSON schema and use Designer's class-name contract. This phase depends on phase 1 and the agreed data/CSS interfaces, not on all styling details being finished.
4. **Integrate and validate — Orchestrator with Designer and Coder as needed.** Check all files together, correct any contract mismatch through explicit handoff, and perform the preview and checks below. Do not have both agents edit the same file concurrently.

### Parallel work decisions

- **Can run in parallel:** after agreeing the interface contract, Designer's stylesheet, Coder's JSON data, and Coder's launch configuration are independent. Coder can prepare the data and launch configuration while Designer styles the page.
- **Must be sequential:** agree on CSS/data interfaces before implementation; create page markup after the data schema and class hooks are settled; integration and browser verification after all four files exist.
- **Avoid overlap:** `app/styles.css` belongs to Designer; `app/index.html`, `app/project-data.json`, and `.vscode/launch.json` belong to Coder. Orchestrator reviews but does not silently take over either scope.

## Validation expectations

1. Confirm all four assigned files exist and the `app/` page displays the dashboard rather than a directory listing.
2. Parse both JSON files with `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`.
3. Check `app/index.html` has the exact title **Project Pulse**, references `styles.css` and `project-data.json`, renders project cards with the `project-card` class, and displays status, recent activity, and priority from project data. Confirm owners and summaries are visible too.
4. Check `app/styles.css` includes `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`, and provides responsive layout and legible status/priority treatments.
5. Check every data entry has `name`, `owner`, `status`, `recentActivity`, and `priority`, with a non-empty contributor-friendly summary.
6. Check the launch configuration is strict JSON, is named **Run Project Pulse Dashboard**, serves from `${workspaceFolder}/app` using `python3 -m http.server 5500`, and opens `http://localhost:%s/index.html`.
7. In VS Code Run and Debug, start **Run Project Pulse Dashboard** and verify that the browser opens the rendered dashboard and project cards. Stop the preview server afterward.
8. The repository's Step 3 workflow checks the required file paths, selectors, data keys, launch name, and JSON syntax. These checks complement but do not replace the browser preview. `scripts/validate-exercise.sh` is a broader exercise/template validator; run it only if appropriate to the learner's full exercise state.

## Risks and edge cases

- A browser page opened directly from disk may block fetching JSON; verify through the configured local HTTP server.
- Ensure launch serving uses the `app/` working directory and the URL ends in `index.html`, otherwise the browser may show a directory listing.
- Handle empty, malformed, or unavailable project data accessibly and without a blank dashboard.
- Keep status/priority legible without relying on color alone, and ensure the card layout works on narrow screens.
- No framework or package dependency is currently present or needed; do not introduce one for this static dashboard.

## Open questions

- The brief does not prescribe project examples, status/priority vocabularies, or a specific visual theme. Designer and Coder should agree on small, representative sample data and consistent labels during the contract phase.
