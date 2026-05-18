# Claude Skills

A collection of custom skills for [Claude Code](https://claude.ai/code) that extend its capabilities with reusable, slash-command-driven workflows.

## What are skills?

Skills are prompt files placed under `.claude/skills/<skill-name>/SKILL.md`. Claude Code picks them up automatically and exposes them as `/skill-name` slash commands inside any project where this repo's skills are available.

## Skills

### `/git-commit` — Smart conventional commits

Commits all changed and untracked files **one file at a time**, following [Conventional Commits 1.0.0](https://www.conventionalcommits.org/).

#### What it does

- ✅ Reads the full diff (or file content for new files) before writing each message, so the type, scope, and description reflect the actual change.
- ✅ Infers the scope from the file path.
- ✅ Uses a bullet body when a single file contains multiple distinct changes.
- ✅ Never adds `Co-Authored-By` trailers.

## Adding more skills

Drop a new folder under `.claude/skills/` with a `SKILL.md` inside it. The filename of the folder becomes the slash command name.

```text
.claude/skills/
  git-commit/
    SKILL.md
  your-new-skill/     ←--- add here
    SKILL.md
```

## License

[MIT](LICENSE)
