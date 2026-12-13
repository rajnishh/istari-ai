# Warden 1.3.0 beta 4

Notarized by Apple. Everything in beta 3, plus Codex usage-limit handovers, side tasks your agent can hand to another agent, Ask Cursor, a Disk view by kind with one-click clears, and calmer screens. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Agents
- **Codex's usage limit is spotted too.** Warden writes a handover, shows the notice and offers Continue in… Claude Code or your fallback agent, the same as for Claude Code.
- **Works with Istari.** Where Istari's hooks are set up in an agent, Warden leaves that agent's limits to Istari and only writes the handover.
- **Side tasks** (off by default, Settings → AI agents): your agent can hand a read-only question to another agent through `warden mcp`. Up to 3 at once, 5 minutes each, 20 a day.
- **Side tasks that change files** (a second switch, also off): the other agent works in its own git worktree and branch for up to 15 minutes, and your agent gets a diff to apply or drop. Nothing is applied unless it fits cleanly. Cursor does read-only side tasks only.
- **Ask Cursor.** With only Cursor's app installed, disk growth Warden can't explain gets a notification; Ask Cursor copies the question and opens Cursor.

## Disk
- **Where the space goes, by kind.** The Disk view opens with one bar: worktrees, AI models, phone tools, apps' files, caches.
- **Apps' big files nothing used for 14 days** (the Claude app's VM, Codex's runtime) can go to the Trash in one click.
- **Trim** for pnpm, uv and Go caches runs the tool's own clean command.
- **Leftovers of an uninstalled app** (Docker Desktop's old disk) are pointed out.
- **Disk Insight names the worktree that grew**, not the folder that holds all worktrees.
- **Docker and OrbStack:** Warden listens for container changes instead of asking every minute.

## Screens
- **AI Agents:** Claude Code sessions in temporary folders are one line, with Archive and Move to Trash.
- **Calmer Services page.** "Not in a project", folder names with the full path on hover, Stop all in each group's menu, and no "Active" pills.
- **Docker's button** says how much build cache it clears. Worktree text is shorter.

## Fixed (since beta 3)
- Everything in 1.2.12.
- "The disk is filling fast" is said only while free space is actually falling, and never without a program's name.
- Under 3 GB free, a merged worktree made earlier in the day can be cleared if nothing was built, changed or run in it in the last hour.
- The Side tasks footer in Settings lines up with the others.

## Beta

This is a beta: it goes only to Macs with Settings → Privacy → Get beta versions on, and it may be less tested than a release.

- **What to try:** open Disk and look at the bar by kind; turn on side tasks and ask your agent to have another agent check something; when Codex hits its limit, try Continue in…; look at the Services page.
- **Worth knowing:** side tasks are off until you turn them on, and change mode needs its own second switch.
- **Known issues:** Gemini CLI's usage limit isn't spotted yet. Codex limit detection and Cursor's read-only mode haven't been tried on a Mac with those tools yet; please report what you see.
- **Performance:** measured side by side with 1.2.11 for 15 minutes on the same Mac: CPU 0.11% of one core (1.2.11: 0.08%), memory 19 MB (18 MB), disk writes under 1 MB an hour for both, and fewer wakeups.
- **Going back:** turning Get beta versions off keeps this beta until a newer release replaces it. To go back sooner, download the last release from istari-ai.dev/warden.
- **Report a problem:** with what you were doing and `warden status`.
