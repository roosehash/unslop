# unslop

One set of rules that tells an AI coding agent to stop writing clichéd prose and generic, vibecoded UI. The same rules come in three formats: a `SKILL.md` for Claude Code, a Cursor rule and an `AGENTS.md` section for Codex.

The files are plain Markdown. There are no scripts to run and nothing to configure.

Made by the team behind [unslop.tools](https://unslop.tools/). Not connected to other projects named unslop.

| Agent | File | Where it goes |
|---|---|---|
| Claude Code | [`skills/unslop/SKILL.md`](skills/unslop/SKILL.md) | `~/.claude/skills/unslop/SKILL.md` |
| Cursor | [`cursor/unslop.mdc`](cursor/unslop.mdc) | `.cursor/rules/unslop.mdc` in your project |
| Codex | [`codex/AGENTS.md`](codex/AGENTS.md) | The end of `AGENTS.md` in your repo, or `~/.codex/AGENTS.md` |

## Install

**Claude Code**, for all projects:

```bash
mkdir -p ~/.claude/skills/unslop
curl -fsSL https://raw.githubusercontent.com/roosehash/unslop/main/skills/unslop/SKILL.md -o /tmp/unslop-skill.md &&
  mv -i /tmp/unslop-skill.md ~/.claude/skills/unslop/SKILL.md
```

If you already have a skill at that path, `mv -i` asks before overwriting it. Start a new session, then ask Claude to "unslop this" or type `/unslop`. Claude also loads it when the skill's description matches the task.

**Cursor**, from your project root:

```bash
mkdir -p .cursor/rules
curl -fsSL https://raw.githubusercontent.com/roosehash/unslop/main/cursor/unslop.mdc -o /tmp/unslop.mdc &&
  mv -i /tmp/unslop.mdc .cursor/rules/unslop.mdc
```

The rule sets `alwaysApply: true`, so Cursor adds it to every Agent chat in that project. It does not affect Cursor Tab.

**Codex**, from your repo root:

```bash
rules="$(curl -fsSL https://raw.githubusercontent.com/roosehash/unslop/main/codex/AGENTS.md)" &&
  printf '\n\n%s\n' "$rules" >> AGENTS.md
```

This appends to `AGENTS.md`, so run it once. If the same folder has an `AGENTS.override.md`, Codex reads that instead.

## What the rules cover

- **Writing:** 24 cliché words such as "delve" and "tapestry", the "It's not just X, it's Y" contrast, filler openers and closers, em dashes, triple adjectives, emoji and hashtag rows.
- **UI:** purple and indigo gradients, gradient text, glassmorphism, glow shadows, blur blobs, emoji buttons, pill overload, three identical cards and hype copy.

Want different modules, strictness, banned words or your own voice? Build a custom file with the [Unslop skill generator](https://unslop.tools/skill). It also has a module for code comments and naming, which is not included here.

## Before and after

The first screenshot is the hero sample from the [Unslop UI auditor](https://unslop.tools/ui), which scores 100 (15 patterns found). The second is a rewrite of it for a made-up task board app, which scores 0.

![Sample Tailwind hero with a purple gradient headline, glow button, glass cards and emoji](assets/unslop-ui-before.webp)

![The same hero rewritten with a plain headline, one dark button and a two-column feature list](assets/unslop-ui-after.webp)

The rules themselves have not been benchmarked. Agents can still miss a rule, so check the output: paste copy into the [AI slop detector](https://unslop.tools/) and components into [Unslop UI](https://unslop.tools/ui). Both run in your browser and are free.

## Limits

- The word list is English only.
- Treat each rule as a default. If purple is your brand color, delete that line from the file.
- This does not detect whether a person or a model wrote something.

## Not affiliated

Several other projects use the name "unslop". This repo is not connected to them, or to Anthropic, Cursor or OpenAI. It is maintained by the team behind [unslop.tools](https://unslop.tools/).

## License

[MIT](LICENSE)
