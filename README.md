# AI Agent Prompts Repository (`ai-agent-prompts/`)

Central manifest-driven repository of reusable coding agent prompts for **AI Agent Hub** (VS Code, Cursor, and Google Antigravity).

## Folder Structure

```text
ai-agent-prompts/
├── agents.json                               # Single source of truth for agent metadata
├── prompts/
│   ├── react-agent.md                        # React Agent prompt
│   ├── python-agent.md                       # Python Agent prompt
│   ├── react-nextjs-tailwind-python-agent.md # Full Stack Agent prompt
│   └── android-playstore-agent.md            # Android Play Store Agent prompt
├── templates/
│   ├── python-template.md                    # Shared Python architecture conventions
│   └── api-template.md                       # Shared REST API contract conventions
└── README.md
```

All `promptPath` and `supportingFiles` entries inside `agents.json` are **repository-root-relative paths** (for example: `ai-agent-prompts/prompts/react-agent.md`).

## Included Agents

| ID | Name | Category | Supporting Templates |
| :--- | :--- | :--- | :--- |
| `react-agent` | React Agent | Frontend | None |
| `python-agent` | Python Agent | Backend | `python-template.md`, `api-template.md` |
| `react-nextjs-tailwind-python-agent` | Full Stack Agent | Full Stack | `python-template.md`, `api-template.md` |
| `android-playstore-agent` | Android Play Store Agent | Mobile | None |

## Using with AI Agent Hub

1. Open **AI Agent Hub** in VS Code, Cursor, or Google Antigravity.
2. Click **Refresh**.
3. Enter the public GitHub repository URL (e.g., `https://github.com/<owner>/<repo>`).
   - The extension automatically detects the default branch (`main` / `master`), finds `ai-agent-prompts/agents.json` (or root `agents.json` for backward compatibility), downloads every enabled agent's prompt and supporting templates, displays the cards, and caches them locally.
4. Click the blue **Play** icon beside any agent name to run its complete prompt (including supporting templates).

## Adding a New Agent (No Extension Rebuild Required)

1. Create a new Markdown prompt file inside `ai-agent-prompts/prompts/`, e.g.:
   `ai-agent-prompts/prompts/devops-agent.md`
2. Add an entry to the `agents` array in `ai-agent-prompts/agents.json`:

```json
{
  "id": "devops-agent",
  "name": "DevOps Agent",
  "filename": "devops-agent.md",
  "promptPath": "ai-agent-prompts/prompts/devops-agent.md",
  "tooltip": "CI/CD, Docker, Kubernetes, and cloud automation",
  "description": "CI/CD pipelines, Docker, Kubernetes, Terraform, monitoring, and deployment debugging.",
  "category": "DevOps",
  "version": "1.0.0",
  "tags": ["devops", "docker", "ci-cd"],
  "enabled": true,
  "supportingFiles": []
}
```

3. Commit and push to GitHub.
4. Click **Refresh** in AI Agent Hub — the new agent appears automatically without rebuilding or reinstalling the VSIX.

## Updating or Disabling an Agent

- **Update prompt instructions**: Edit the `.md` file in `ai-agent-prompts/prompts/`, push to GitHub, and click **Refresh**.
- **Update templates**: Edit the `.md` file in `ai-agent-prompts/templates/`, push to GitHub, and click **Refresh**.
- **Hide an agent**: Set `"enabled": false` in `ai-agent-prompts/agents.json`, push to GitHub, and click **Refresh**.

## Manifest Validation Rules

- `schemaVersion` must be present (string or number).
- Every `id` must be unique across `agents`.
- Enabled entries require `id`, `name`, and a safe repository-relative `promptPath`.
- Relative paths containing `..`, leading `/`, backslashes, drive letters, or URL schemes are rejected.
- Invalid entries are skipped with warnings so valid agents continue loading.
