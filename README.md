# Codex Skills

Personal skills for Codex.

## Available skills

- [`claude-delegate`](./claude-delegate/SKILL.md) — use Claude Code as a second-opinion, review, or interactive delegation layer while keeping Codex responsible for validation and final claims.

## Install

Copy the skill folder into your Codex skills directory:

```powershell
git clone https://github.com/abdullabostani/codex-skills.git
Copy-Item -Recurse -Force .\codex-skills\claude-delegate "$HOME\.codex\skills\claude-delegate"
```

