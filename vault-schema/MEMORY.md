<!-- Optional. Claude Code keeps its own memory next to your vault. This file replaces it with a pointer, so there is only one memory.

It goes in Claude Code's folder for your working directory, not in the vault:

    ~/.claude/projects/<your working directory, with dashes for slashes>/memory/MEMORY.md

The memory/ part matters: one folder higher, the file is ignored without an error. If a MEMORY.md is already there, move what it holds into the vault first. To check that it works, start a new session and ask "what does your MEMORY.md say?" -->

There is no separate memory layer here. The single source of truth is the Obsidian vault, located at:

    [FILL IN: your vault's full path, e.g. /home/you/Brain]

Read the vault from there at the start of every session. Sources of truth, in load order:
- CLAUDE.md (in the working folder you run Claude Code from, NOT in the vault): boot config, startup sequence and the rules that can't lapse.
- VAULT-INDEX.md (at the vault root): profile, full rules, the system map.
- Everything else lives in its contextual home in the vault.

To remember something, write it to its place in the vault, never here.
