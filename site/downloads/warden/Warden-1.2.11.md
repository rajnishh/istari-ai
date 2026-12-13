# Warden 1.2.11

Notarized by Apple. A small patch that stops clearing room on the disk from repeating itself. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Calmer clearing
- **Never clears over the line.** Keeping free space doesn't start when there's already enough, and over the line it goes on only while a step still frees something.
- **Backs off.** A step that frees nothing waits 2 hours, then longer each time (up to a day). One that can't run right now waits a few minutes, then longer.
- **pnpm isn't stuck.** A running `pnpm run dev` or `pnpm start` no longer counts as an install, so the pnpm store step isn't held forever.
- **Fewer disk checks.** Under the line, the disk is measured again at most hourly, and only while there's still something to clear.
- **Pause means pause.** Pause Automatic Actions also ends the free-space heads-ups and starts no clearing step.
