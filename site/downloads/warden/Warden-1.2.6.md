# Warden 1.2.6

Notarized by Apple. Warden now acts before the Mac freezes or the disk fills, instead of only warning. This release also brings 1.2.3–1.2.5, which weren't released on their own. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Keeps the Mac from freezing
- **A runaway program is paused.** When the Mac is close to freezing, Warden pauses a program holding 40% of memory that's still growing. Nothing in it is lost, and it stays paused until you choose Resume or Stop. Warden warns 15 seconds first, unless there's no time.
- **Never paused:** Warden's own services, servers, and a program that has finished growing, such as a model that just loaded.
- **Room for swap.** macOS keeps swap on the disk. With memory tight and too little disk left, Warden deletes build output and caches it judged rebuildable until there's room again.
- **Heavy services wait.** `warden start` holds an on-demand service while the Mac is close to freezing, and for 30 minutes after a near miss. `--force` starts it anyway.
- **Last resort.** If the Mac is close to freezing and memory pressure is critical or there's no room for swap, Warden warns, then stops the biggest on-demand service after 15 seconds.

## Fewer false alarms
- **Warning pressure is only an early sign.** It no longer counts as "close to freezing" just because swap is growing, which happens whenever a big program loads.
- **Critical pressure counts once it lasts 30 seconds.** Short bursts don't.
- **New:** swap growing fast enough to fill the disk within 5 minutes counts as close to freezing.

## A disk that fills fast is cleared early
- **Warden doesn't wait for a nearly full disk.** With under 25 GB free and the disk on course to fill within a day, it deletes rebuildable build output and leftover copies early. Anything written in the last 30 minutes is kept, so a running build isn't broken.
- **Rust build output counts.** A `target` folder next to a Cargo.toml is treated as build output.
