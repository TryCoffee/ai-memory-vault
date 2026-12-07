# AI Memory Vault

Give your AI a memory that lasts. It is a folder of plain Markdown notes that your AI reads at the start of every session and keeps up to date while you work. No database and no plugins, just files you can open in [Obsidian](https://obsidian.md).

Made for Claude Code. Any AI that can read and write files can use the notes.

## Set up

You need Obsidian and Claude Code. On Linux or macOS, with no `~/Brain` folder and no `~/my-agent/CLAUDE.md` yet:

```sh
git clone https://github.com/TryCoffee/ai-memory-vault.git
cp -r ai-memory-vault/vault-schema/vault ~/Brain
mkdir -p ~/my-agent
cp ai-memory-vault/vault-schema/CLAUDE.md ~/my-agent/
cd ~/my-agent
claude "My vault is at ~/Brain. Interview me, then fill in CLAUDE.md here and VAULT-INDEX.md in the vault."
```

In Obsidian, choose "Open folder as vault" and pick `~/Brain`. From then on, start `claude` in `~/my-agent`.

> [!WARNING]
> Fill in the copy, never the clone. Forks of this repository are public, so personal notes pushed to one are visible to everyone. To back up your vault with git, use a separate private repository.

## What you get

| File or folder | What it is for |
| --- | --- |
| `CLAUDE.md` | Who your agent is, where the vault is, and the rules it must never forget |
| `VAULT-INDEX.md` | Your profile, the map of the vault, and the full rules |
| `Active Priorities.md` | All open work in one short list |
| `Daily Notes/` | What got done, one file per day, written by the AI |
| A folder per project | A map note, a plan, a work log, known traps |
| `Resources/` | Machines, services, how-tos |
| `Me/`, `Inbox/`, `Archive/` | About you, loose ideas, finished work |

What goes where, the note fields and how a project folder grows: **[vault-schema](vault-schema/README.md)**.

## Also in this repository

- [ai-memory-vault.md](ai-memory-vault.md): the original guided setup. It also installs Obsidian, and builds a layout with numbered folders.
- [templates/](templates): the original templates for that layout.
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md): vault location, backups, cloud sync.

## License

Based on [AI Memory Vault](https://github.com/jaredrhod/ai-memory-vault), Copyright (c) 2026 Jared Rhodenizer. Changed in this fork: this README and everything in `vault-schema/`. Both the original and this version are under [CC BY-SA 4.0](LICENSE): use it, also commercially, give credit, and share your version under the same license.
