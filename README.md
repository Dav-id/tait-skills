# Tait Skills (`tait`)

An Antigravity plugin and reusable collection of AI skills distilled from talks, articles, frameworks, and notes. Source material is synthesized in Gemini / NotebookLM, then authored, versioned, and tested here in Antigravity and GitHub.

## Skills Index

| Skill | Slash Command | Summary | Source |
| :--- | :--- | :--- | :--- |
| [data-storytelling](./skills/data-storytelling/SKILL.md) | `/data-storytelling` | Turn product improvements and supporting data into persuasive stakeholder data stories for budget meetings, executive reviews, and buy-in pitches. | [Why Proving Your Product Got Better Isn't Enough to Secure Buy-In — Duarte, Inc.](https://www.youtube.com/watch?v=8ULC4yjslZs) |

## Installation & Usage

### Antigravity CLI

```bash
agy plugin install https://github.com/Dav-id/tait-skills
```

### Local Live-Linked Install (Antigravity App)

Link this repository into your global Antigravity plugins directory so edits take effect immediately across all workspaces:

**Windows (PowerShell):**

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.gemini\config\plugins\tait" -Target "X:\Source\tait-skills"
```

**macOS / Linux:**

```bash
ln -s /path/to/tait-skills ~/.gemini/config/plugins/tait
```

### Invoking Skills

- **Explicit slash command:** Type `/<skill-name>` in chat (for example, `/data-storytelling`).
- **Autonomous invocation:** Describe the task naturally; Antigravity loads the matching skill automatically based on its `description`.

In the Antigravity UI, these skills are grouped under the **Tait Skills** (`tait`) plugin in **Plugins > Installed**.

## Repository Structure

```text
tait-skills/
├── plugin.json
├── README.md
├── assets/
│   └── logo.svg
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

## Adding a New Skill

1. Create `skills/<skill-name>/SKILL.md` with a lowercase `kebab-case` folder name matching the YAML frontmatter `name` and a clear third-person `description`.
2. Put bulky docs, scripts, or sample outputs in optional `references/`, `scripts/`, or `examples/` subfolders inside the skill directory.
3. Add the skill to the **Skills Index** table in `README.md` (and update `version` / `suggestedPrompts` in `plugin.json` when appropriate).
4. Commit and push to `Dav-id/tait-skills` (changes take effect immediately in Antigravity when locally linked).
