# skills

Personal [Claude Code](https://claude.com/claude-code) skills.

## dependabot-manager

Clears the open Dependabot PRs in the current GitHub repo while respecting CI:
merges the green ones, enables auto-merge for those still building, runs the
project's own linter/formatter autofix to clear lint-only failures, asks
Dependabot to rebase conflicts, and reports whatever stays blocked.

Trigger it with something like **"manage dependabot"**.

### Install

Copy the folder into your skills directory:

```bash
cp -r dependabot-manager ~/.claude/skills/
```

…or install the packaged bundle `dependabot-manager.skill` from your Claude
Code client.

> Requires the GitHub CLI (`gh`) authenticated for the repo you run it in.
