# Warden 1.3.0 beta 2

Notarized by Apple. The first public beta of 1.3.0 (beta 1 was never released): keeping room on the disk, calmer memory and CPU handling, and saving a worktree's context before it's tidied. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Disk: keep room free
- **Keep at least this much free.** Settings → Disk → Free space: 10, 20, 30, 50 GB or your own amount. Warden clears to stay over it, one step at a time, and each step can be turned off there.
- **What's next, in order.** Overview → Disk lists what Warden would clear next and what each frees.
- **Asks before pausing.** When every step has run and it's still short, Warden asks before pausing the program writing the most. Under the 3 GB floor it pauses it on its own; Resume is one tap. Databases, container engines, apps, servers and sessions are never paused for the disk.
- **A sensible default.** Unless you choose, Warden keeps 10 GB or about 5% of a bigger disk free, plus room for swap as it grows.
- **No busy loops.** Clearing never starts while you're over the line, a step that frees nothing waits (2 hours, then longer), and the disk is measured again at most hourly. Caches, Docker's build cache and simulators are cleared only when their own settings allow it, and Pause Automatic Actions stops it all.

## Memory, CPU and heat
- **CPU alone never stops anything.** Busy programs go to background priority quietly, never the app in front.
- **Heat is advice.** Said only after 3 minutes of macOS calling it serious.
- **Leaks and big apps.** A background program growing like a leak gets a 2-minute warning, then is paused. A big app growing while memory is tight gets a Quit It suggestion; Warden never quits it.
- **Restart to free memory.** An idle app holding swapped memory gets "Restart X to free N GB". Idle Gradle and Kotlin daemons stop after 30 idle minutes while swap is in use.
- **Fewer alerts.** Each memory, swap, heat and disk alert is said once a spell, with what was done.

## Save context before tidying
- **Nothing lost.** Before removing a merged worktree or archiving a session, Warden saves its context (repo, branch, PR, sessions, plan and handover files, uncommitted notes) in its `kept` folder on this Mac.
- **Your own keepers.** Settings → Disk → Save context before tidying: add a command, an MCP tool or a URL to send it to as well. A keeper that doesn't confirm holds the removal, and Test sends it a real saved bundle. Warden comes with none.

## Updates
- **Get beta versions.** Settings → Privacy. Off by default; it's the same update check to the same address.
- **Never back to an older version.** Turning betas off keeps the beta until a newer release comes.

## Fixed (since 1.2.10)
- **Heat** is mentioned only after 3 minutes of macOS calling it serious.
- **Docker or OrbStack** stopped by a full disk starts again only once there's room.
- **A running `pnpm run dev`** no longer counts as pnpm installing, so its store can be cleared.

## Beta

This is a beta: it goes only to Macs with Settings → Privacy → Get beta versions on, and it may be less tested than a release.

- **What to try:** keep-free on a disk that fills up, and a day of normal work with memory tight. Check that nothing you're using gets paused.
- **Worth knowing:** when free space drops under your line, Warden clears things that rebuild themselves (build output, the pnpm store, Gradle caches, DerivedData, iPhone support files, finished worktrees). This is on by default. Turn off Settings → Disk → "Clear what comes back by itself to keep it", or each item on its own, to stop it; Pause Automatic Actions stops all of it.
- **Known issues:** more 1.3.0 work (Docker events, Disk view by kind, memory early steps, more) comes in later betas.
- **Performance:** side by side with 1.2.10 for 15 minutes on the same Mac, it used the same CPU (5.2% of a core, counting its disk checks), the same memory (21 MB) and slightly fewer disk writes and wakeups.
- **Going back:** turning Get beta versions off keeps this beta until a newer release replaces it. To go back sooner, download the last release from istari-ai.dev/warden.
- **Report a problem:** with what you were doing and `warden status`.
