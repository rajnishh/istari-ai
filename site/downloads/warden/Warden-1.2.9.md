# Warden 1.2.9

Notarized by Apple. A small patch that makes clearing room on the disk calmer. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Calmer clearing
- **One notification per low-disk spell.** When Warden clears room, you hear once when it's done ("Freed 6.2 GB of caches and build files; 14 GB free"), not once per step.
- **A heads-up before bigger things go.** Unused simulators and merged worktrees get a notice 30 minutes before Warden removes them, with Keep. If nobody answers, they go.
- **"May freeze" only when it's true.** A low disk says the Mac may freeze only under the 3 GB floor, or when memory is close to freezing too.
