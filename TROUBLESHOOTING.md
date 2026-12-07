# Troubleshooting

## Where is my vault?

`VAULT-INDEX.md` records the full path under "Vault location". Obsidian's vault switcher also lists every vault with its path. If you followed the README, it is `~/Brain`.

## Obsidian opens a welcome screen instead of my vault

Obsidian only shows vaults it has opened before. Choose "Open folder as vault" and pick your vault folder. It remembers it from then on.

## The AI can't find or read the vault

The path is written in two places: `CLAUDE.md` in your working folder, and "Vault location" in `VAULT-INDEX.md`. If you moved the vault, update both. If reading fails only sometimes, see cloud sync below.

## The AI doesn't know who it is

Claude Code loads `CLAUDE.md` from the folder you start it in. Start `claude` in the folder that holds your `CLAUDE.md` (`~/my-agent` in the README).

## How do I back up my vault?

A vault in your home folder exists on one disk only. Any one of these is enough:

- **A backup of the whole computer:** Time Machine on a Mac includes the home folder. File History on Windows does not include a vault there until you add the folder.
- **A private git repository.** Never a fork of this one: those are public.

## My vault is in iCloud or OneDrive

That works, with two things to watch:

1. **Use one sync service per vault.** Two of them editing the same files create conflicting copies.
2. **Keep the files on the computer.** Both services can replace files with online-only placeholders, and then reading gets slow or fails offline. Right-click the vault folder and choose "Keep Downloaded" (Mac) or "Always keep on this device" (Windows).

On a Mac, programs running in the background may not be allowed to read Documents, Desktop or iCloud folders. If your AI should work while you are away, keep the vault directly in your home folder.
