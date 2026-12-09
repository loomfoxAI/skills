# Loomfox skills

Two agent skills that teach AI coding agents to work inside [Loomfox](https://github.com/loomfoxAI/loomfox):

| Skill | What it teaches |
|---|---|
| [`loomfox-cli`](skills/loomfox-cli/SKILL.md) | The `loomfox` command: companies, projects, workers and tasks, hiring, approvals, channels, reviewing a task's diff and merging it. |
| [`loomfox-orchestration`](skills/loomfox-orchestration/SKILL.md) | Splitting work across Loomfox workers and getting results back: dispatch, `--deps`, and coordinating by mail (`send`, `ask`, `reply`, `done`) instead of polling. |

They follow the [skills.sh](https://skills.sh) format, so they work with Claude Code, Codex, Cursor and the other agents the skills CLI supports.

## Install

The Loomfox app installs both skills for your agents during setup, and you can reinstall them from **Settings › Setup**.

To install them yourself:

```sh
npx skills add loomfoxAI/skills
```

The skills need the `loomfox` command:

```sh
cargo install loomfox
```

Or download the Mac app from the [releases](https://github.com/loomfoxAI/loomfox/releases).

## Contributing

These skills are copied from the [`skills/`](https://github.com/loomfoxAI/loomfox/tree/main/skills) folder of the main Loomfox repository, which is where they are written and tested. Please open issues and pull requests there.

## License

Licensed under either of [Apache License 2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT), at your option.

Copyright (c) 2026 Digital Native, CO. The Loomfox name, logo and fox illustrations are trademarks of Digital Native, CO and are not covered by the code license; see [TRADEMARKS.md](https://github.com/loomfoxAI/loomfox/blob/main/TRADEMARKS.md).
