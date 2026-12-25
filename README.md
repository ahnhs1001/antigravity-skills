# Antigravity Global Skills

Portable global [Antigravity](https://antigravity.google) skills stored directly
in `~/.gemini/config/skills/` so edits stay in sync across machines without
duplicate copies.

## Included Skills

| Slash Command | Folder | Purpose |
| :--- | :--- | :--- |
| `/deslop` | `deslop/SKILL.md` | Audit and polish English submission or publication materials (papers, reports, PDFs, HTML, LaTeX, Markdown, READMEs) to remove AI-writing tells and web-dashboard bloat while preserving facts and compliance. |
| `/deslop-korean` | `deslop-korean/SKILL.md` | Korean (and Korean/English bilingual) counterpart tuned for Korean academic prose, translationese cleanup, and understated print typography. |

Invoke either skill in any Antigravity workspace with `/deslop` or
`/deslop-korean` followed by the files or deliverable you want polished.

## Publish to GitHub (First-Time Setup)

1. Create a new **empty** repository on GitHub (e.g., `antigravity-skills`; no README or `.gitignore` needed).
2. Connect and push from this folder:

   ```powershell
   git -C "$env:USERPROFILE\.gemini\config\skills" remote add origin https://github.com/ahnhs1001/antigravity-skills.git
   git -C "$env:USERPROFILE\.gemini\config\skills" push -u origin main
   ```

## Install on Another Device

Clone directly into Antigravity's global skills directory:

- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/ahnhs1001/antigravity-skills.git "$env:USERPROFILE\.gemini\config\skills"
  ```
- **macOS / Linux:**
  ```bash
  git clone https://github.com/ahnhs1001/antigravity-skills.git ~/.gemini/config/skills
  ```

*(If `~/.gemini/config/skills` already contains files, clone elsewhere and copy the skill folders in, or move the existing files aside before cloning.)*

## Sync Updates

```powershell
# Windows (PowerShell)
git -C "$env:USERPROFILE\.gemini\config\skills" pull
```

```bash
# macOS / Linux
git -C ~/.gemini/config/skills pull
```

## Adding New Skills

Create a new folder at the top level containing a `SKILL.md` file with `name` and
`description` YAML frontmatter:

```text
<skill-name>/
└── SKILL.md
```

Commit and push to share it across all devices.
