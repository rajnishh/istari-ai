# Warden 1.3.0 beta 5

Notarized by Apple. Everything in beta 4, plus a clearer "What Warden may clear" list, context saved for every AI tool, and gentler handling when memory starts to fill. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Disk
- **What Warden may clear, in three groups:** caches, copies the Mac makes again, and your work. Each step shows what it could free now and when it last cleared.
- **Tools this Mac doesn't have** sit under "Not on this Mac"; their switches are kept.
- **A greyed step says why** it's off, with a link to the setting.
- **Clear now…** shows what each step would free, then clears the ones you tick.
- **Rebuildable caches** are listed under Caches and Docker, each with its own switch.
- **Clearing never touches a project a program is working in** (a build, an install), nor a folder written in the last 15 minutes.

## Save context before tidying
- **Every AI tool:** Codex, Gemini CLI and Cursor sessions too, with AGENTS.md, GEMINI.md, .cursor rules and plans, and .codex and .gemini notes.
- **Your own file patterns** can be added; keys and .env files are never copied.
- **`warden keep [folder]`** and the MCP tool keep_context let any agent save its work before removing it.
- **Opt-in session-end hooks** for Claude Code, Codex, Gemini CLI and Cursor; Settings shows what's added and takes it out again.
- **Removed without Warden?** Worktrees and sessions removed by hand or by an agent get what's left saved on the next disk round.
- Nothing is saved or sent to keepers twice unless it changed.

## Memory
- **At the first sign of memory filling up,** apps you haven't used for 30 minutes go to background priority, unused longest first. Each is back to normal when you bring it to the front (Settings → Memory).
- **"To free more, quit …"** names apps unused for a while, biggest first, with how long.

## Beta

This is a beta: it goes only to Macs with Settings → Privacy → Get beta versions on, and it may be less tested than a release.

- **What to try:** Settings → Disk: look at the three groups and their sizes, follow a greyed step's link, and try Clear now…. Turn on a session-end hook in Save context before tidying and check the kept folder after a session ends.
- **Known issues:** the pnpm store and simulators don't show a size in the list yet. Codex, Gemini CLI and Cursor hooks haven't been tried on a Mac with those tools yet; please report what you see.
- **Performance:** the full test suite passes (662 tests). Side-by-side speed figures against 1.2.12 come after this build.
- **Going back:** turning Get beta versions off keeps this beta until a newer release replaces it. To go back sooner, download the last release from istari-ai.dev/warden.
- **Report a problem:** with what you were doing and `warden status`.
