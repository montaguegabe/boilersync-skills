# BoilerSync Skills

Vercel Skills repository for BoilerSync.

## Development install

If you edit these skills, link them instead of copying them so Codex and Claude Code pick up changes immediately:

```bash
scripts/install-dev.sh                      # link every skill in this repo
scripts/install-dev.sh boilersync           # link one skill
boilersync skills install --dev             # same, run from the BoilerSync CLI
```

The script symlinks each skill into `~/.agents/skills` (read by Codex) and adds a relative link in `~/.claude/skills` (read by Claude Code). Re-run it after adding a skill. Set `AGENTS_SKILLS_DIR` or `CLAUDE_SKILLS_DIR` to use other directories.

## Install with `vercel-labs/skills`

Everyone else installs a copy with the skills.sh installer, or with `boilersync skills install`:

```bash
# List available skills
npx skills add montaguegabe/boilersync-skills --list

# Install the BoilerSync skill
npx skills add montaguegabe/boilersync-skills --skill boilersync
```

Optional flags:

- `-g` to install globally
- `-a claude-code` (or other agent names) to target specific agents

## Included Skills

- `boilersync` - BoilerSync template authoring and CLI lifecycle guidance
- `updating-high-prio-projects` - Workflow for updating prioritized BoilerSync downstream projects with pull proposals and manual review
