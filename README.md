# skills-monorepo-init

[![skills.sh](https://skills.sh/b/kinpoe-ray/skills-monorepo-init)](https://skills.sh/kinpoe-ray/skills-monorepo-init)

An Agent Skill that helps you initialize a **single-source-of-truth Agent Skills monorepo** on a new machine — whether you are onboarding a new device to an existing skills repo, or scaffolding a brand-new monorepo from scratch.

## Why a Skills Monorepo?

- **Edit once, link everywhere**: Maintain your skills in one Git repo and symlink them to `~/.claude/skills` (Claude Code) and `~/.agents/skills` (Codex / compatible CLIs).
- **Per-device filtering**: Use a gitignored `config/device-profile.local.json` to control which skills install on `personal` vs `office` or `macos` vs `windows`.
- **Safe by default**: Preview every change before applying (`--apply`), keep secrets in gitignored `.env`, and never overwrite externally-managed skills.
- **Start simple, grow on demand**: Begin with a single-device setup in 5 minutes, and add multi-device filtering or third-party vendor management (`vendors.d/` + `vendor-override.conf`) whenever you need it.

## Install

```bash
npx skills add kinpoe-ray/skills-monorepo-init
```

Or copy this folder into `~/.agents/skills/skills-monorepo-init` (and `~/.claude/skills/skills-monorepo-init`).

## Usage

Ask your AI coding agent:

> "Help me initialize a skills monorepo on this device."

The agent will ask a few plain questions (existing repo vs. new repo, single-device vs. multi-device, whether to manage third-party skill repos) and set everything up with a dry-run preview before creating symlinks.
