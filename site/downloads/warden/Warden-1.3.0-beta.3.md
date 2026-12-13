# Warden 1.3.0 beta 3

Notarized by Apple. Everything in beta 2, plus your own service groups, calmer screens, Claude Code's keep-for setting, and help from your own AI agent. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Screens
- **Disk is a page in the sidebar.** CPU, Memory, Swap and Heat details open inside the window, with Back (⌘[).
- **Easier to read.** What a step could cost is in normal text with a warning icon; card icons are neutral, and green, orange and red mean status only.
- **Sizes and times** are written the same way everywhere, and Overview says "Reading this Mac…" until its first reading.
- **Keyboard.** Services rows can be reached with Tab and opened with Space or Return.

## Services
- **Your own groups.** New group…, then drag services in or use Move to group. Groups are listed first, here and in the menu bar.
- **Reorder from the keyboard** with Move up and Move down. Rename, move or delete a group; nothing is stopped.

## Claude Code
- **Keep conversations for** 30 days, 90 days, 6 months or 1 year (Settings → AI agents), in every Claude Code config folder. A shorter period says what it would delete first.
- **Usage limit handover.** When Claude Code hits its usage limit, Warden writes a handover from the session log and git, with no AI. The Agents page shows when the limit lifts, with Handover → Copy or Open.
- **Continue in another agent.** A notification offers Continue in… your fallback agent: it opens Terminal in the same folder with the handover ready. When the first agent's limit lifts, Hand back returns the work to it.
- **On its own, if you want.** Turn on "Continue on its own" for a folder, and Warden starts the fallback agent there by itself when the limit hits. It's off until you choose, folder by folder. Your agent can also read the handover from Warden (`get_handover`).

## Your AI agent can help
- **Let your AI ask Warden.** Settings → AI agents connects Claude Code, Codex, Cursor or Gemini CLI in one click (`warden mcp`): your agent can ask how the Mac is doing, what fills the disk and what Warden stopped. Disconnect takes it out.
- **Suggestions only.** Your AI can suggest folders to delete and explain unknown ones; they wait in the Disk view, and nothing is deleted.
- **Ask in the background** (off by default): when disk growth Warden can't explain appears, it can ask your own agent, on your plan, with Warden's tools only, at most 3 times a day. Each run is listed in Settings → AI agents.

## Disk
- **Chrome's old copies** of itself are cleared whenever Chrome is quit, not only when the disk runs short; the newest stays (Settings → Disk).

- **When the disk fills fast,** Warden clears what frees the most first (such as iPhone support files for phones not connected), not the cheapest.
- **Disk alerts name the program filling the disk** and its project folder, and offer Pause It.
- **The disk forecast uses the last hour's pace** when it's much faster: "full in about 15 minutes", not "about a day".

## Fixed (since beta 2)
- Everything in 1.2.11.
- Disk alerts during one low-space spell are one notification that updates itself, not a new one each time.
- The usage-limit check re-reads only session logs that changed, so Warden's idle CPU is back down.

## Beta

This is a beta: it goes only to Macs with Settings → Privacy → Get beta versions on, and it may be less tested than a release.

- **What to try:** make a service group and drag services into it; connect your AI agent and ask it what fills the disk; open Disk from the sidebar and use Back; when Claude Code hits its limit, try Continue in… and later Hand back.
- **Worth knowing:** Chrome's old copies are now cleared without asking while Chrome is quit (Settings → Disk turns it off). Background AI runs are off until you turn them on.
- **Known issues:** Codex and Gemini usage limits aren't spotted yet (Claude Code only).
- **Performance:** measured side by side with 1.2.11 for 15 minutes on the same Mac: CPU 0.37% of one core (1.2.11: 0.32%), memory 25 MB (24 MB), disk writes under 1 MB an hour for both.
- **Going back:** turning Get beta versions off keeps this beta until a newer release replaces it. To go back sooner, download the last release from istari-ai.dev/warden.
- **Report a problem:** with what you were doing and `warden status`.
