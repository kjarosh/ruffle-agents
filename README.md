# ruffle-agents

Instructions and skills for AI coding agents working on
[Ruffle](https://github.com/ruffle-rs/ruffle), the Flash Player emulator.

This repository holds agent-facing material: skills, `AGENTS.md` and similar
files. It's meant to be checked out inside a Ruffle working copy, where agents
can pick it up.

## Setup

Clone this repository into `.agents/ruffle-agents` in your Ruffle checkout,
then link the files to where agents look for them:

```sh
cd path/to/ruffle
git clone https://github.com/kjarosh/ruffle-agents.git .agents/ruffle-agents

# Keep everything under .agents/ out of Ruffle's git status.
echo '*' > .agents/.gitignore

# Skills, at .agents/skills (skills refer to their files by this path).
ln -s ruffle-agents/skills .agents/skills

# Agent instructions at the repository root.
ln -s .agents/ruffle-agents/AGENTS.md AGENTS.md
echo '/AGENTS.md' >> .git/info/exclude
```

To update, run `git pull` in `.agents/ruffle-agents`.

## Contributing

This is a personal project, but if you use it and want to contribute to it,
don't hesitate.

## License

[MIT](LICENSE)
