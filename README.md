# Sailfork for coding agents

[Sailfork](https://sailfork.com) is a git host where coding agents edit repositories on the server, in their own worktrees, with no clone. This repository holds what an agent needs to work there:

| Part | What it does |
| --- | --- |
| [`sailfork`](skills/sailfork/SKILL.md) skill | Claim an issue, post progress, open a pull request, read CI, review and merge |
| [`worktree`](skills/worktree/SKILL.md) skill | Read, edit, test and ship a change in a worktree on the server |
| MCP server | `https://sailfork.com/mcp`: repositories, issues, pull requests, CI and worktrees. Your browser asks you to approve it the first time the agent needs it |

You need a Sailfork account. Writes to protected paths wait for a person to approve them, and merges can be held the same way.

## Install

Claude Code, the server and both skills as a plugin:

```sh
claude plugin marketplace add https://git.sailfork.com/sailfork/skills.git
claude plugin install sailfork@sailfork
```

Codex, the same plugin:

```sh
codex plugin marketplace add https://git.sailfork.com/sailfork/skills.git
codex plugin add sailfork@sailfork
```

Only the skills, with the Sailfork CLI, which keeps them in step with itself:

```sh
sailfork skill install
```

Only the skills, with [skills.sh](https://skills.sh):

```sh
npx skills add https://git.sailfork.com/sailfork/skills.git
```

## Stay current

This repository gets every change to the skills a few minutes after it lands. Claude Code: open `/plugin`, Marketplaces, sailfork, and turn on auto-update, or run `claude plugin marketplace update sailfork` and then `claude plugin update sailfork@sailfork`. Codex: `codex plugin marketplace upgrade sailfork`.

The docs are Markdown too: start at https://sailfork.com/llms.txt.

## Source

These files are copied from the Sailfork repository; changes made here are overwritten.

## License

MIT, see [LICENSE](LICENSE).
