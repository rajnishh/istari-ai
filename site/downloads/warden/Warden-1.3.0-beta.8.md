# Warden 1.3.0 beta 8

Notarized by Apple. Everything in beta 6, plus a switch for restarting idle build helpers and calmer, more accurate disk alerts. (Beta 7 was never released.) The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Memory
- **Restart idle build helpers** has its own switch (Settings → Memory). With it on, idle Gradle and Kotlin daemons are stopped after 30 idle minutes while swap is in use; they start again on the next build.

## Disk
- **Under 3 GB free, one alert per low-disk spell** that updates itself, not a new one every 10 minutes.
- **"Xcode is copying support files from a connected iPhone"** is said only of Xcode and Apple's device tools, never of a Dart or Flutter build.
- **When a program wrote far more than free space fell,** the alert says first how much free space really fell.

## Beta

This is a beta: it goes only to Macs with Settings → Privacy → Get beta versions on, and it may be less tested than a release.

- **What to try:** Settings → Memory → Restart idle build helpers; during a big build, check that the disk alert names the right program and the real drop in free space.
- **Known issues:** the pnpm store and simulators don't show a size in the clear list yet.
- **Performance:** the full test suite passes.
- **Going back:** turning Get beta versions off keeps this beta until a newer release replaces it. To go back sooner, download the last release from istari-ai.dev/warden.
- **Report a problem:** with what you were doing and `warden status`.
