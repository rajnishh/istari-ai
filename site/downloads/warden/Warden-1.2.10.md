# Warden 1.2.10

Notarized by Apple. A small patch for a Mac that's about to freeze from memory. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Near a freeze
- **Warn, then pause the biggest grower.** When memory is close to freezing, or swap is on course to fill the disk within 30 minutes, the program growing the most gets a warning with Don't Pause, then is paused. Resume is one tap.
- **Never what you're using.** Warden never pauses the app in front, a database or container engine (Postgres, Redis, Docker, OrbStack…), or anything on your Never pause list.
- **Pausing off means warn only.** With pausing turned off, Warden warns once a spell, with a Pause it button.
