# Warden 1.2.12

Notarized by Apple. A small patch for a disk that fills fast, for example while Xcode copies support files from a connected iPhone. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## When the disk fills fast
- **Biggest first.** Warden clears what frees the most first, such as iPhone support files for phones not connected, instead of starting with small caches.
- **A forecast that keeps up.** When the last hour was much faster than usual, the forecast says so: "full in about 15 minutes", not "about a day".
- **One alert, kept current.** Disk alerts during one low-space spell are one notification that updates itself, not a new one each time.
