[← Back to the README](../README.md)

# Install

## Claude Code

Install as a plugin from this repo's marketplace. Inside a session:

```text
/plugin marketplace add Dancan254/spring-boot-skills
/plugin install spring-boot-skills@dancan254
```

Or from your shell: `claude plugin marketplace add Dancan254/spring-boot-skills`, then
`claude plugin install spring-boot-skills@dancan254`. Skills are namespaced under the plugin, e.g.
`spring-boot-skills:spring-scaffold`. Run `/reload-plugins` if a session was already open.

Without the plugin, copy or symlink the skill folders into `~/.claude/skills/` (user) or
`.claude/skills/` (project).

## Codex

Codex scans `.agents/skills/` in every directory from the working directory up to the repo root,
and `~/.agents/skills/` for the user ([official docs](https://developers.openai.com/codex/skills)).
Symlink each skill folder into the user directory — Codex follows symlinked skill folders:

```bash
cd /path/to/spring-boot-skills
mkdir -p ~/.agents/skills
for d in skills/*/; do
  ln -s "$PWD/$d" ~/.agents/skills/"$(basename "$d")"
done
```

Verify the install inside Codex: run `/skills` to list them, or invoke one explicitly with
`$spring-scaffold`. Codex detects new skills automatically; restart if one doesn't appear.

The root `plugin.json` is the portable Agent Plugins manifest — the route OpenAI recommends for
distributing skills beyond a single machine.

## Kimi Code CLI

Install as a plugin. These are slash commands inside Kimi Code CLI:

```text
/plugins install https://github.com/Dancan254/spring-boot-skills
```

Then `/reload` or start a new session (`/new`). `.kimi-plugin/plugin.json` declares
`"skills": "./skills/"`, so every skill registers automatically.

Kimi also scans `.kimi-code/skills/` or `.agents/skills/` in the project, and `~/.kimi-code/skills/`
or `~/.agents/skills/` for the user (`$KIMI_CODE_HOME` overrides `~/.kimi-code`). The Codex symlink
loop above into `~/.agents/skills/` covers both Codex and Kimi at once.
