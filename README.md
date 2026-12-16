# Agent Skills

Reusable skills for Antigravity, Claude Code, and Codex.

## Available Skills

- [ghcr-deploy](./skills/ghcr-deploy/SKILL.md): Publish Docker images to GitHub Container Registry (`ghcr.io`) from `main`, build PR preview images (`:pr<number>`) with a manual `preview` label, guide one-time GitHub setup, and prepare Linux and Windows `docker run` commands.

## Install

Clone this repository, then link its skills into your agent tool.

### Antigravity (Linux / macOS)

```bash
ln -sfn /path/to/skills/skills/ghcr-deploy ~/.gemini/config/skills/ghcr-deploy
```

Or add the folder to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    { "path": "/path/to/skills/skills" }
  ]
}
```

### Claude Code (Linux / macOS)

```bash
mkdir -p ~/.claude/skills
ln -sfn /path/to/skills/skills/ghcr-deploy ~/.claude/skills/ghcr-deploy
```

### Windows (PowerShell)

Create a directory junction so Windows requires no administrator elevation:

```powershell
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills" | Out-Null
New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\ghcr-deploy" -Target "C:\path\to\skills\skills\ghcr-deploy"
```

Replace `.gemini\config\skills` with `.claude\skills` for Claude Code.
