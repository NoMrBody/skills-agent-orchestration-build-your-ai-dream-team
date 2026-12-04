# Agent team

## Custom agent team

- **Orchestrator** - Coordinates the Planner, Coder, and Designer, splits the work into phases, assigns explicit file scopes, and verifies the integrated dashboard. Uses **Claude Opus 5.5 (copilot)**. Definition: `.github/agents/orchestrator.agent.md`.
- **Planner** - Researches the repository and requirements, identifies dependencies and edge cases, and produces an implementation plan for the team. Uses **Claude Opus 5.5 (copilot)**. Definition: `.github/agents/planner.agent.md`.
- **Designer** - Owns Project Pulse UI/UX, accessibility, responsive layout, visual hierarchy, status badges, project cards, and deterministic design hooks. Uses **Gemini 3.7 Flash (copilot)**. Definition: `.github/agents/designer.agent.md`.
- **Coder** - Implements the planned dashboard code and runnable-app support, with clear structure and validation, including the assigned launch configuration when needed. Uses **GPT-5.5 (copilot)**. Definition: `.github/agents/coder.agent.md`.

I will use GitHub Copilot CLI in a Codespace to orchestrate this team and its work on Mona's Project Pulse dashboard.
