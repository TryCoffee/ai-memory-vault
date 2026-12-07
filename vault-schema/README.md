# Vault schema

The reference for the starter vault: what goes where, the note fields, and how a project grows. To set it up, follow the [main README](../README.md#set-up).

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
    example-job.md           One note per recurring task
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
| A task you do again and again | A Job note: steps, quality checks, lessons. In the project folder or `Resources/` |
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
- The agent comes with a different personality: warm, direct, no filler, and it pushes back when you are about to make a mistake. You give it a name, and you can change the rest.
- You choose during setup whether the AI asks before it edits code. Vault notes, and pushing or installing work you approved, never need a second yes.
- The starter vault is a folder you can copy, with an example project, runbook and Job. It replaces the original setup script.

## Optional: one memory instead of two

Claude Code also keeps its own memory, outside the vault: short notes it writes itself, with an index that loads in every session. Left alone, it grows into a second memory that you don't see in Obsidian and that is not backed up with your vault. Pick one:

### Keep those notes, but inside the vault

Create `~/my-agent/.claude/settings.json` with this, or add the line if the file exists:

```json
{
  "autoMemoryDirectory": "~/Brain/Resources/Claude Memory"
}
```

Start a new session in `~/my-agent` and tell your agent: "Your own memory is now in Resources/Claude Memory. Add it to the vault map and the Resources index."

- If Claude Code has already saved notes, move them from `~/.claude/projects/<your working directory, with dashes for slashes>/memory/` into the new folder.
- If you rename or move the folder, change the path in the setting too. Otherwise the notes stop loading.
- The setting belongs to one computer. On a second one with the same vault, create the same file there.

### Or switch them off with a pointer

[MEMORY.md](MEMORY.md) replaces the index with one instruction: read the vault, write everything there. The file says where it goes.

## License

Adapted from AI Memory Vault by Jared Rhodenizer, [CC BY-SA 4.0](../LICENSE). Credit and terms: [main README](../README.md#license).
