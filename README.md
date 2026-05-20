# copilot-skills

A standalone repository containing only GitHub Copilot instructions, prompt files, and skills — no source code. Designed to be shared across multiple projects without duplicating configuration.

---

## What's in this repo

| Path | Purpose |
|------|---------|
| `.github/copilot-instructions.md` | Global behavioural rules applied to every Copilot chat session in a connected workspace |
| `.github/prompts/` | Reusable prompt files surfaced as `/` slash commands in Copilot Chat |
| `.github/skills/` | On-demand skills loaded by Copilot when a task matches the skill's description |
| `.vscode/settings.json` | Template VS Code settings with `chat.agentSkillsLocations` pre-configured |

### Prompt files

| File | Purpose |
|------|---------|
| `refactor.prompt.md` | Refactor selected code for readability, performance, and best practices |
| `write-tests.prompt.md` | Generate unit and integration tests for selected code |
| `code-review.prompt.md` | Review code for bugs, security issues, and style violations |
| `explain.prompt.md` | Explain selected code to a junior developer |

### Skills

| Skill | Description |
|-------|-------------|
| `ui-animations` | Apply smooth, purposeful animations — Framer Motion (React), GSAP (vanilla JS) |
| `theming` | Enforce design tokens, CSS custom properties, dark mode |
| `best-libraries` | Select actively maintained, well-typed, best-in-class libraries |
| `accessibility` | Audit and fix WCAG 2.1 AA compliance |
| `performance` | Identify and resolve rendering, bundle, and network performance issues |

---

## Connecting to VS Code via `chat.agentSkillsLocations`

`chat.agentSkillsLocations` tells Copilot Chat to load skills and prompts from additional directories outside of the current workspace.

### Option A — Workspace settings (per project)

Add to the target project's `.vscode/settings.json`:

```json
{
  "chat.agentSkillsLocations": [
    "D:/path/to/copilot-skills"
  ]
}
```

Copilot will load all skills from `.github/skills/` inside each listed location.

### Option B — User settings (all workspaces on this machine)

Open **File → Preferences → Settings** (`Ctrl+,`), search for `chat.agentSkillsLocations`, and add the path to this repository. This makes the skills available in every workspace without per-project configuration.

### Option C — Symlink into the personal skills directory (see below)

---

## Symlinking to `~/.copilot/skills/`

Copilot also loads skills from `~/.copilot/skills/<skill-name>/` on your local machine. You can symlink individual skill folders so they are available globally without VS Code settings.

### Windows (PowerShell — run as Administrator)

```powershell
# Symlink the whole skills directory
$source = "D:\path\to\copilot-skills\.github\skills"
$target = "$env:USERPROFILE\.copilot\skills"

# Create target parent if it does not exist
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.copilot" | Out-Null

# Symlink each skill folder individually
Get-ChildItem $source -Directory | ForEach-Object {
    $link = Join-Path $target $_.Name
    if (-not (Test-Path $link)) {
        New-Item -ItemType Junction -Path $link -Target $_.FullName
        Write-Host "Linked: $($_.Name)"
    }
}
```

> On Windows, `mklink /J` (directory junction) does not require Administrator privileges for local paths:
> ```cmd
> mklink /J "%USERPROFILE%\.copilot\skills\ui-animations" "D:\path\to\copilot-skills\.github\skills\ui-animations"
> ```

### macOS / Linux

```bash
SKILLS_SRC="$HOME/path/to/copilot-skills/.github/skills"
SKILLS_DST="$HOME/.copilot/skills"

mkdir -p "$SKILLS_DST"

for skill_dir in "$SKILLS_SRC"/*/; do
    skill_name=$(basename "$skill_dir")
    ln -sf "$skill_dir" "$SKILLS_DST/$skill_name"
    echo "Linked: $skill_name"
done
```

After symlinking, verify with:
```bash
ls -la ~/.copilot/skills/
```

---

## Adding a new skill

1. Create a new folder under `.github/skills/<your-skill-name>/`.
   - The folder name must be lowercase alphanumeric with hyphens only (e.g. `api-design`).

2. Create `SKILL.md` inside that folder with the following frontmatter and body:

```markdown
---
name: your-skill-name        # Must match the folder name exactly
description: "What this skill does and when Copilot should invoke it. Be keyword-rich — this is how the model discovers the skill. Max 1024 chars."
---

# Your Skill Title

## When to Use
- Bullet points describing trigger scenarios

## Procedure
1. Step one
2. Step two
3. Step three

## Key Principles
1. Most important rule
2. Second rule
```

3. If the skill needs reference documents or scripts, place them in subfolders:
```
.github/skills/your-skill-name/
├── SKILL.md
├── references/
│   └── example-patterns.md
└── scripts/
    └── scaffold.js
```
   Reference them from `SKILL.md` using relative paths: `[example patterns](./references/example-patterns.md)`.

4. Reload the VS Code window (`Ctrl+Shift+P` → **Developer: Reload Window**) for the skill to be picked up.

5. If you are using the symlink approach, symlink the new folder:
```bash
ln -sf "$HOME/path/to/copilot-skills/.github/skills/your-skill-name" "$HOME/.copilot/skills/your-skill-name"
```

---

## Adding a new prompt file

1. Create `.github/prompts/<name>.prompt.md` with YAML frontmatter:

```markdown
---
name: My Prompt
description: "What this prompt does — shown in the slash command picker."
agent: agent
tools: [codebase]
---

Your prompt instructions here.
```

2. The prompt will appear as `/my-prompt` in Copilot Chat after a window reload.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Skills not appearing as `/` commands | Verify `chat.agentSkillsLocations` points to the repo root (the folder containing `.github/`) |
| `copilot-instructions.md` not applying | The file must be at `.github/copilot-instructions.md` in the workspace root, not in a linked skills location |
| Skill not auto-loading | Check that the `name:` field in frontmatter matches the folder name exactly |
| Symlink not working on Windows | Run PowerShell as Administrator, or use a directory junction (`mklink /J`) instead |
