---
name: tait-skills
description: List and explain all available skills in the Tait Skills (tait) collection, including what each skill does, when to use it, and how to invoke it across Claude Code, Antigravity, and Gemini. Use when the user asks what skills are available in tait, how to use them, or which skill fits their task.
---
# tait-skills

Give a clear, scannable breakdown of every available skill in the **Tait Skills** (`tait`) collection, what each skill does, when to use it, and how to run it.

## When to Use

- Exploring what skills are installed in the `tait` collection.
- Checking the exact slash command, required inputs, or example prompts for a skill.
- Deciding which skill (or sequence of skills) fits a task.

## Steps

### 1. Discover Available Skills

- When file access is available, scan sibling skill folders relative to this skill (`../<skill-name>/SKILL.md`) and read each skill's YAML frontmatter (`name`, `description`) plus its `When to Use` and `Output Format` sections so the catalog reflects every currently installed skill automatically.
- If local sibling files cannot be read in the current environment (for example, Gemini Web), use the **Built-In Catalog Fallback** below.

### 2. Tailor the Breakdown to the User's Request

- **General overview (default):** Present all available task skills with what each does, when to use it, what inputs to provide, and a concrete example prompt.
- **Specific skill deep dive:** If the user asks about one skill (for example, `/tait-skills slide-review`), read that skill's `SKILL.md` and summarize its inputs, steps, output format, and key gotchas.
- **Task routing:** If the user describes a goal and asks which skill to use, recommend the best match (or combination, such as framing a pitch with `data-storytelling` and then auditing the slides with `slide-review`) and offer to run it right away.

### 3. Explain How to Invoke Skills

Briefly include the invocation syntax and usage modes:

- **Slash command:**
  - **Claude Code:** `/tait:<skill-name>` (for example, `/tait:data-storytelling`, `/tait:slide-review`, `/tait:tait-skills`)
  - **Antigravity / Gemini:** `/<skill-name>` (for example, `/data-storytelling`, `/slide-review`, `/tait-skills`)
- **Automatic invocation:** Describe the task in plain language—the agent detects and loads the matching skill on demand from its description.

## Output Format

Keep the response short, scannable, and direct:

1. **Available Skills:** A concise breakdown (bulleted list or compact table) covering each skill's name, slash commands, purpose, and ideal inputs.
2. **How to Use Them:** One-line reminder of slash vs. automatic invocation, plus 1 concrete starter prompt per skill.
3. **Combining Skills (When Relevant):** A quick note on workflows that chain well (such as `data-storytelling` → `slide-review`).

## Built-In Catalog Fallback

Use this catalog only when sibling `../<skill-name>/SKILL.md` files cannot be read directly:

- **`data-storytelling`** (`/tait:data-storytelling` | `/data-storytelling`)
  - **What it does:** Turns product improvements and metrics into stakeholder-ready Three-Act data stories (plain-language X-instead-of-Y framing, Money/Market/Exposure goal alignment, and Data POV).
  - **When to use:** Executive reviews, budget meetings, roadmap or pilot pitches, and translating technical wins into business value.
  - **Provide:** The product change, target audience, supporting metrics/evidence, and your ask.
- **`slide-review`** (`/tait:slide-review` | `/slide-review`)
  - **What it does:** Audits presentation slides against the 3-Second Glance Test, one-idea focus, and five design principles (contrast, white space, strategic color, visual hierarchy & typography, and eye flow), returning concrete redesign edits.
  - **When to use:** Reviewing draft or finished decks before presenting to cut clutter and sharpen the takeaway.
  - **Provide:** A `.pptx`, `.pdf`, `.odp`, slide screenshots, HTML/Marp/Slidev source, or a text slide outline.
- **`tait-skills`** (`/tait:tait-skills` | `/tait-skills`)
  - **What it does:** Displays this catalog of available `tait` skills and how to use them.

## Gotchas

- **Do not invent unlisted skills:** Only report skills discovered in `../` or listed in the Built-In Catalog Fallback.
- **Show accurate slash commands:** Claude Code namespaces plugin skills under `/tait:<skill-name>`, whereas Antigravity and Gemini expose `/<skill-name>`.
- **Avoid raw file dumps:** Summarize clearly instead of pasting entire `SKILL.md` files unless the user explicitly asks for the full text.
