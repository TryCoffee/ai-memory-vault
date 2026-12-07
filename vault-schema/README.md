# Vault schema

A ready-to-copy layout for an AI memory vault. It is a variant of [Jared Rhodenizer's AI Memory Vault](https://github.com/jaredrhod/ai-memory-vault), changed by daily use across several projects and machines. It holds structure, templates and rules only, no personal notes.

Use this if you want the finished layout now. Use Jared's [build script](../ai-memory-vault.md) if you want a guided interview that also installs Obsidian.

## Set it up

You need [Obsidian](https://obsidian.md) and Claude Code. On Linux or macOS, with no `~/Brain` folder and no `~/my-agent/CLAUDE.md` yet:

```sh
git clone https://github.com/TryCoffee/ai-memory-vault.git
cp -r ai-memory-vault/vault-schema/vault ~/Brain
mkdir -p ~/my-agent
cp ai-memory-vault/vault-schema/CLAUDE.md ~/my-agent/
cd ~/my-agent
claude "My vault is at ~/Brain. Interview me, then fill in CLAUDE.md here and VAULT-INDEX.md in the vault."
```

Then in Obsidian choose "Open folder as vault" and pick `~/Brain`. From then on, start `claude` in `~/my-agent`.

> [!WARNING]
> Fill in the copy, never the clone. A fork of a public repository is public, so a filled-in vault pushed there is visible to everyone. To back up your vault with git, use a separate private repository.

## The layout

```
~/my-agent/
  CLAUDE.md                  Who the agent is, where the vault is, the rules that can't lapse

~/Brain/
  VAULT-INDEX.md             Your profile + the map of the vault + the full rules
  Active Priorities.md       All open work, every project, one note
  Daily Notes/
    Daily Note Template.md
    2026-01-31.md            One file per day, flat
  Example Project/
    Example Project MOC.md   The project's map: what it is, current state, every note
    Example Project Work Log.md
    example-project-plan.md
    example-project-gotchas.md
  Me/
    About Me.md
  Inbox/                     Ideas with no home yet
  Resources/
    Resources.md             Index of the folder
    example-service-runbook.md
  Archive/                   Finished projects
```

`CLAUDE.md` stays outside the vault: Claude Code loads it by itself from the folder you start in, and the vault stays plain notes that any AI can read.

`Active Priorities.md` sits at the root, not in a project, because it covers all of them and is read at the start of every session. Obsidian lists folders before files, so it shows up below the folders. Bookmark it if you want it at hand.

## What goes where

| You have | It goes in |
| --- | --- |
| Something still to do | `Active Priorities.md`, one or two lines and a link |
| What happened today | Today's daily note |
| How a project's state changed over time | The project's work log |
| How something works, or why it was decided | A note in the project folder, listed in its MOC |
| A trap that will come up again | The project's gotchas note |
| A machine, a service, a small project | One note in `Resources/`, listed in `Resources.md` |
| An idea you have not started | `Inbox/` |
| A rule the AI must never forget | `CLAUDE.md` |
| A password or key | Your password manager. The note gets the entry's name only |

A fact has one home. Everything else links to it.

## Note fields

Every note starts with these three:

```yaml
---
status: active
project: example-project
type: reference
---
```

| Field | Values |
| --- | --- |
| `status` | `active`, `completed`, `parked`, `idea`, `archived` |
| `project` | your project slugs, plus `personal` and `meta` |
| `type` | `index` (a map), `reference` (looked up), `guide` (followed step by step), `plan`, `log` (dated) |

The AI fills them in itself. `description`, `aliases`, `tags` and `created` are optional.

## How a project grows

1. **An idea:** one note in `Inbox/`.
2. **Started, small:** one note in `Resources/`, or a folder with a MOC and a plan.
3. **History piles up:** add `<Project> Work Log.md` and move the history there.
4. **About 15 notes:** group them in topic subfolders. The MOC stays at the top with one heading per subfolder. Links keep working, because Obsidian finds notes by name.
5. **Finished:** move it to `Archive/` and set `status: archived`.

## What differs from the original

- Folders have plain names instead of numbers (`Daily Notes/`, not `01 - Daily Notes/`).
- Daily notes are flat, with no month subfolders.
- Project indexes are named `<Project> MOC.md`, and there are rules for work logs, subfolders and note names.
- Active Priorities has strict rules: short items, no history, closed items deleted, a size limit.
- VAULT-INDEX has an optional Devices section for people who work on several machines.
- The agent's identity is blank, not Jarvis.
- The starter vault is a folder you can copy, with an example project and an example runbook.

Jared's "Jobs" (one master note per recurring task) work here unchanged: see section 4.7 of the [build script](../ai-memory-vault.md). His [`MEMORY.md` redirect](../templates/MEMORY.md) does too, if you want Claude Code's own memory to point at the vault.

## License

Adapted from AI Memory Vault, copyright (c) 2026 Jared Rhodenizer, under [CC BY-SA 4.0](../LICENSE). This version is under the same license: use it, change it, credit him, and share your version the same way.
