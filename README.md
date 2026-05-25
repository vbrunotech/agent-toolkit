# Agent Toolkit

A curated collection of skills, commands, plugins, and workflows for AI agents.
Framework-agnostic — works with any AI agent that can read a skill directory and execute shell scripts or code.

## What's in this toolkit

| Type | Description |
|---|---|
| **Skills** | Self-contained units of capability the agent loads and invokes |
| **Commands** | Reusable shell or script commands the agent can run |
| **Plugins** | Extensions that add new tools or integrations to the agent |
| **Workflows** | Multi-step automation sequences combining skills and commands |

## Skills

| Skill | Description |
|---|---|
| [`ai-trending-news`](skills/ai-trending-news/) | Fetch, rank, and summarize the top 10 trending AI news stories |
| [`github-trending`](skills/github-trending/) | Fetch top trending GitHub repositories for a given time range |
| [`openclaw-backup-restore`](skills/openclaw-backup-restore/) | Backup and restore a complete OpenClaw installation as a portable archive |

## How skills work

Each skill lives in its own directory under `skills/` and follows a standard structure:

```
skills/<skill-name>/
├── SKILL.md          — instructions and metadata the agent reads
├── README.md         — human-readable documentation
├── scripts/          — executable scripts the agent can invoke
└── references/       — supporting data, configs, or policy files
```

The agent reads `SKILL.md` to understand what the skill does, when to use it, and how to invoke
the scripts. Skills are self-contained — no shared dependencies between them.

## Compatibility

Skills in this toolkit are designed to be compatible with any AI agent framework that supports:

- Reading a markdown skill/instruction file
- Executing shell scripts (`bash`) or language runtimes (`python`, `node`)
- File system access to the skill directory

Tested with: **OpenClaw**, **Claude Code**, **Codex**

## Adding a skill

1. Create a directory under `skills/<your-skill-name>/`
2. Add a `SKILL.md` with frontmatter (`name`, `description`, `metadata`) and instructions
3. Add scripts under `scripts/` and any reference data under `references/`
4. Add a `README.md` for human readers
5. List the skill in this README

## License

Apache-2.0
