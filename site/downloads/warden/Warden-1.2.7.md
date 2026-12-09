# Warden 1.2.7

Notarized by Apple. A small patch that makes more disk space easy to free. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Cursor's checkpoints
- **Quit & Clear.** While Cursor is open, the Disk view offers Quit & Clear. Warden asks Cursor to quit as you would (save first if it asks), then clears its checkpoints. Nothing is forced.
- **Cleared as soon as Cursor quits.** With App checkpoints set to clear automatically, they no longer wait hours for Warden's next disk check.
- **Cleared when space runs short.** When the disk is filling fast or too full for swap, checkpoints of a closed app go along with rebuildable build output, unless App checkpoints is Off. Your files are never touched.

## iPhone support files
- **Support files for an iPhone Xcode hasn't used for 14 days** can be deleted from the Disk view, and the low-space alert names them. If you debug on that iPhone again, Xcode copies them again first.
