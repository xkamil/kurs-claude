# Claude Code for Everyone — Cheat Sheet

---

## Lesson 1.1 — Introduction
- Claude Code is a general assistant, not just a coding tool
- You only need one command: `claude`
- Learning by doing, not watching videos
- Claude can open websites and apps: just ask

---

## Lesson 1.2 — File Exploration
- Use Claude to explore and summarize unfamiliar file structures
- View files visually in an editor (IntelliJ, Cursor, Nimbalyst) alongside the terminal
- Claude can create files — they appear instantly in your editor
- Workflow: **files + editor + Claude in terminal**, all working together

---

## Lesson 1.3 — Working with Files
Reference files with `@filename` or `@folder/`

| Scenario | How |
|----------|-----|
| Extract from one file | `read @file and extract X into a new file` |
| Synthesize a folder | `look at @folder/ and find themes across all files` |
| Apply a template | `create X using @content-file following format in @template-file` |
| Analyze an image | paste image with Ctrl+V and ask for review |
| Web research | `search the web for X` |

---

## Lesson 1.4 — Commands & Navigation

| Feature | How |
|---------|-----|
| See all commands | type `/` |
| Switch models | `/model` |
| Start fresh | `/clear` |
| Resume session | `/resume` |
| Save context | `/compact` |
| Stop Claude mid-task | `Escape` |
| Undo recent actions | `Escape × 2` |
| Switch input mode | `Shift+Tab` (Edit → Auto → Plan) |
| Deep thinking | add "think harder" or "ultrathink" to your prompt |
| Full speed mode | launch with `claude --dangerously-skip-permissions` |

**Custom commands** live in `.claude/commands/` — restart Claude to load new ones, then `/resume`

---

## Lesson 1.5 — Agents
Agents = **temporary workers** spun up for parallel tasks, then gone

**Use agents when:** many similar independent tasks (10 files, 5 vendors, 20 articles)  
**Don't use agents when:** sequential work where steps depend on each other

```
Ask me to use agents to analyze all files in @folder/ and synthesize findings
```

---

## Lesson 1.6 — Custom Sub-agents
Sub-agents = **permanent team members** with defined personalities, always available

- Live in `.claude/agents/` as markdown files
- Create new ones with `/agents`
- Call them by asking Claude to have a specific agent review something

**Course sub-agents:**
- **(ಠ_ಠ) Exec** — ROI & business impact
- **(◠‿◠) Product Designer** — UX & emotional experience  
- **(•‿•) Barista Lead** — ground-level, what customers actually say

**Agents vs Sub-agents:**
- Agents = volume (parallel processing)
- Sub-agents = wisdom (diverse perspectives)

---

## Key Concepts Running Through Everything

| Concept | One-liner |
|---------|-----------|
| `@` symbol | reference any file or folder in your prompt |
| Templates | save a format as a file, Claude always follows it |
| Agents | parallel processing for similar tasks |
| Sub-agents | persistent advisors with different viewpoints |
| `/resume` | never lose your conversation after restarting |
| `ultrathink` | maximum reasoning for complex decisions |
