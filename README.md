# Tait Skills (`tait`)

A multi-platform plugin and reusable collection of AI skills distilled from talks, articles, frameworks, and notes—supporting **Claude Code** (`/tait:<skill-name>`), **Google Antigravity** (`/<skill-name>`), and **Gemini** (Gemini CLI and Gemini Web) from a single shared `skills/` directory. Source material is synthesized in Gemini / NotebookLM, then authored, versioned, and tested here in GitHub.

## Skills Index

| Skill | Claude Code | Antigravity / Gemini | Summary | Source |
| :--- | :--- | :--- | :--- | :--- |
| [data-storytelling](./skills/data-storytelling/SKILL.md) | `/tait:data-storytelling` | `/data-storytelling` | Turn product improvements and supporting data into persuasive stakeholder data stories for budget meetings, executive reviews, and buy-in pitches. | [Why Proving Your Product Got Better Isn't Enough to Secure Buy-In — Duarte, Inc.](https://www.youtube.com/watch?v=8ULC4yjslZs) |
| [slide-review](./skills/slide-review/SKILL.md) | `/tait:slide-review` | `/slide-review` | Review presentation slides and decks against the 3-second Glance Test, single-idea focus, and five core design principles (contrast, white space, color, hierarchy, and eye flow). | [5 CRITICAL Slide Design Principles Top Presenters Always Use — Duarte, Inc.](https://www.youtube.com/watch?v=ZtUfK_H1Zrc) |
| [tait-skills](./skills/tait-skills/SKILL.md) | `/tait:tait-skills` | `/tait-skills` | List and explain all available skills in this collection, what they do, and how to use them. | Built-in index |

## Installation & Usage

### Claude Code

**From GitHub:**

```bash
claude plugin marketplace add Dav-id/tait-skills
claude plugin install tait@tait-skills
```

**Local live-linked install:**

```bash
claude plugin marketplace add X:\Source\tait-skills
claude plugin install tait@tait-skills
```

Invoke skills with the `/tait:` namespace prefix (for example, `/tait:data-storytelling`).

### Google Antigravity

**Antigravity CLI:**

```bash
agy plugin install https://github.com/Dav-id/tait-skills
```

**Local live-linked install (Antigravity App):**

Link this repository into your global Antigravity plugins directory so edits take effect immediately across all workspaces:

**Windows (PowerShell):**

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.gemini\config\plugins\tait" -Target "X:\Source\tait-skills"
```

**macOS / Linux:**

```bash
ln -s /path/to/tait-skills ~/.gemini/config/plugins/tait
```

Invoke skills via `/<skill-name>` (for example, `/data-storytelling`) or let Antigravity load them automatically from natural-language prompts. In the Antigravity UI, these skills are grouped under the **Tait Skills** (`tait`) plugin in **Plugins > Installed**.

### Gemini

**Gemini CLI (Extension — full collection with updates):**

```bash
gemini extensions install https://github.com/Dav-id/tait-skills --auto-update
```

Local live-link for development:

```bash
gemini extensions link X:\Source\tait-skills
```

*(Or install skills only without the extension: `gemini skills install https://github.com/Dav-id/tait-skills.git`.)*

**Gemini Web / App (`gemini.google.com`):**

1. Open [gemini.google.com](https://gemini.google.com) → **Menu → Customize → Skills**.
2. Add/import a skill and upload `skills/<skill-name>/SKILL.md` (or a `.zip` of the skill folder if it includes `references/` or `assets/`).
3. Review the parsed metadata and save.

## Repository Structure

```text
tait-skills/
├── .antigravity-plugin/
│   └── plugin.json
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── assets/
│   └── logo.svg
├── gemini-extension.json
├── README.md
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

## Adding a New Skill

1. Create `skills/<skill-name>/SKILL.md` with a lowercase `kebab-case` folder name matching the YAML frontmatter `name` and a clear third-person `description`.
2. Add optional `references/`, `scripts/`, or `examples/` subfolders inside the skill directory as needed.
3. Update the **Skills Index** table in `README.md` and the **Built-In Catalog Fallback** in `skills/tait-skills/SKILL.md` (and keep `version` in sync across `.antigravity-plugin/plugin.json`, `.claude-plugin/plugin.json`, and `gemini-extension.json` when releasing).
4. Validate with `claude plugin validate --strict .`, then commit and push to `Dav-id/tait-skills`.
