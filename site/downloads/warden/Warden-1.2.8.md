# Warden 1.2.8

Notarized by Apple. A safety patch for a disk that keeps filling up. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Room on the disk, step by step
- **Under 10 GB really free, Warden clears what comes back by itself**, cheapest first, until 12 GB is free again: build output that grew lately, caches, unused pnpm packages, Gradle's cache, Docker's build cache, Xcode's DerivedData, finished worktrees' packages, iPhone support files for phones not connected, simulators unused for 14 days, merged worktrees.
- **Busy tools are left alone.** Gradle's cache waits while Gradle builds, DerivedData while Xcode builds, the pnpm store while pnpm installs.
- **No wasted work.** A step that freed almost nothing waits 2 hours, unless the disk fills 2 GB more. Single steps can be turned off with `care.ladderNever`.

## Safer clearing
- **AI models are never cleared on their own.** Nothing inside Hugging Face, Ollama, LM Studio, torch, whisper or any `models` folder is deleted without you, not even a folder inside it.
- **Honest sizes.** A `node_modules` of pnpm clones counts as about 0 GB and is no longer deleted for nothing; leftover copies count only what they hold on their own.
- **Nothing dropped.** Clear or Remove asked while another clear-up runs is done right after.

## Status
- `warden status` and Siri say the worst problem (like "Only 6.3 GB free on disk") instead of "doing fine".
